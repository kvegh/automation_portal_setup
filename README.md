# Automation Portal Setup

Deploying **Ansible automation portal** (Red Hat Ansible Automation Platform 2.7)
as a self-service front end for AAP job templates.

Step 1 of this project — the content of this README — is to settle on the
simplest deployment method. Playbooks come after that.

## AAP project label

The user-selected Controller project label is **`automation_portal`** (decision
recorded on 2026-12-13 CET). Use it on this project's owned job templates,
workflow job templates, inventories and schedules when those objects exist. SCM
Project objects themselves do not support these labels.

The deployment-method study, cloud-init templates and manual procedure remain the
current content. Ansible deployment and AAP-side prerequisite automation remain
pending.

This documentation selects the name only: it creates no AAP objects, does not
deploy this project and does not claim that a live label has been applied. See
[the decision history](design_decisions_history.md) for the scope and retained
limitations.

## What automation portal is

The self-service catalog layer on top of AAP. It synchronizes job templates,
users and teams from an AAP instance over the API, presents them as a catalog
with RBAC-filtered navigation, and authenticates users against AAP through
OAuth 2.0. 2.7 also makes the execution environment builder generally
available inside the portal.

It is a separate deployment. It is not installed by the AAP installer and does
not run on the AAP node.

## Deployment options in 2.7

| Option | Format | Needs | Notes |
|---|---|---|---|
| **RHEL appliance on KVM/QEMU** | QCOW2 | A RHEL 9 KVM host | `virt-install --import` plus a cloud-init ISO. Self-configuring on first boot. |
| RHEL appliance on OpenShift Virtualization | QCOW2 | OCP 4.x + OpenShift Virtualization operator, `virtctl`, RWO storage class | Same appliance, delivered as a `VirtualMachine` resource; cloud-init comes from a Secret. |
| RHEL appliance on VMware vSphere | VMDK | ESXi + vCenter | Stream-optimized VMDK; cloud-init via ISO or `guestinfo.userdata`. |
| Helm chart on OpenShift | container images | OCP cluster, Helm, plug-in registry or OCI delivery | The pre-appliance method. Most moving parts: project, secrets, plug-in delivery mode, version tags, route. |

There is no RPM install path — RPM was removed in 2.7 — and no containerized
installer path on an existing AAP node.

## Decision: RHEL appliance on KVM

**The QCOW2 appliance on the existing KVM host, configured by cloud-init.**

Reasons:

- Everything needed is in the image. Container images, PostgreSQL and the
  plug-ins all ship inside it, so first boot needs no registry access.
- First boot is the whole install. Four cloud-init fields (AAP URL, API token,
  OAuth client ID, OAuth client secret) plus an SSH key, and the portal comes
  up configured. No Helm values, no secrets objects, no plug-in registry.
- It reuses the KVM host that already hosts this environment's VMs. No
  OpenShift cluster to keep alive, and no dependency on a cluster whose tokens
  expire.
- Built on RHEL 9 image mode (bootc), so upgrades are atomic and roll back.

The OpenShift Helm chart stays the right answer for a cluster-native
deployment, and the OCP Virtualization variant for a cluster that already runs
VMs. Neither is simpler to stand up here.

## Sizing

| Resource | Minimum | Recommended |
|---|---|---|
| vCPU | 4 | 6 |
| Memory | 16 GB | 24 GB |
| Disk | 40 GB | 60 GB |
| Architecture | x86_64 | — |

The recommended figures include headroom for the built-in PostgreSQL. The
built-in database is for evaluation and small environments; production should
use an external PostgreSQL, which also removes the `postgres.service`
container from the appliance.

> **Open:** this host already runs the AAP, Zabbix and target VMs. Confirm
> free memory on the KVM host before committing to 16 GB, and decide between
> minimum and recommended sizing. See [TODO.md](TODO.md).

## Ports

| Direction | Port | Purpose |
|---|---|---|
| Inbound | 443 | Portal UI (configurable via `network.port`) |
| Inbound | 22 | SSH administration |
| Outbound | 443 | AAP API — job template and identity sync |
| Outbound | 443 | `registry.redhat.io` — upgrades only |

PostgreSQL 5432 stays on the internal container network and is never exposed.

## Prerequisites

1. **The QCOW2 image.** Red Hat Customer Portal → Downloads → Ansible
   Automation Platform. x86_64 only.
2. **An AAP 2.5+ instance** with administrator access.
3. **An OAuth application** in AAP: *Access Management → OAuth Applications →
   Create OAuth Application*.
   - Name: `automation-portal`
   - Authorization grant type: **Authorization code**
   - Client type: **Confidential**
   - Redirect URIs: a placeholder such as `https://placeholder.example.com` —
     the real value is only known once the VM has an address.

   Record the client ID and client secret.
4. **An AAP API token** with **Write** scope, from an administrator account:
   *Access Management → Users → \<admin\> → Tokens → Create Token*.
5. **An SSH key pair.** The appliance has no default password, the `admin`
   account is locked and console login is disabled — a key is the only way in.
6. Optional: GitHub or GitLab personal access tokens, if the portal should
   discover content from private repositories.

## Procedure

Templates for both cloud-init files are in [`cloud-init/`](cloud-init/).
Fill in the placeholders; never commit the filled-in copies in cleartext.

```bash
    # Validate before building the ISO
    python3 -c "import yaml; yaml.safe_load(open('user-data'))"
    python3 -c "import yaml; yaml.safe_load(open('meta-data'))"
```

On the KVM host:

```bash
    sudo dnf install -y qemu-kvm libvirt virt-install genisoimage
    sudo systemctl enable --now libvirtd

    export LIBVIRT_DEFAULT_URI=qemu:///system
    export VM_NAME="automation-portal"
    export VM_MEMORY=16384          # 24576 for the recommended sizing
    export VM_CPUS=4                # 6 for the recommended sizing
    export WORK_DIR="$HOME/portal-deploy"
    export IMAGE_DIR="/var/lib/libvirt/images"

    # cloud-init is delivered as a small ISO labelled cidata
    cd "$WORK_DIR"
    genisoimage -output cloud-init.iso -volid cidata -joliet -rock \
        user-data meta-data

    sudo cp /path/to/portal-appliance.qcow2 "$IMAGE_DIR/${VM_NAME}.qcow2"
    sudo virt-install \
        --name "$VM_NAME" \
        --memory "$VM_MEMORY" \
        --vcpus "$VM_CPUS" \
        --disk "$IMAGE_DIR/${VM_NAME}.qcow2" \
        --disk "$WORK_DIR/cloud-init.iso,device=cdrom" \
        --osinfo rhel9-unknown \
        --network default \
        --noautoconsole \
        --import

    # First-boot configuration takes 1-3 minutes
    sudo virsh domifaddr "$VM_NAME"
```

`--network default` and `$IMAGE_DIR` are the values from the product
documentation. Adapt both to the conventions of the host you deploy on — this
environment uses a dedicated internal libvirt network and its own image
directory.

Then, post-install:

1. Update the OAuth application's redirect URI in AAP to
   `https://<portal-address>/api/auth/rhaap/handler/frame`.
2. Verify on the appliance: `sudo ansible-portal status` — `portal.service`,
   `postgres.service` and `devtools.service` must all be `active (running)`.
3. Browse to `https://<portal-address>`, click **Sign in with RHAAP**, and
   authenticate with AAP credentials. The catalog should list synchronized job
   templates. If it is empty, the API token lacks job template access.

To remove an evaluation deployment:

```bash
    sudo virsh destroy "$VM_NAME"
    sudo virsh undefine "$VM_NAME" --remove-all-storage
```

## Operating the appliance

- Configuration lives in `/etc/portal/configs/app-config/`.
  `app-config.yaml` holds infrastructure settings and is not normally touched;
  `app-config.production.yaml` holds AAP connection, OAuth, SCM and catalog
  sync settings and is the file to edit day to day. Changes apply on
  `sudo systemctl restart portal`, which takes about 60 seconds and also
  restarts `postgres` and `devtools`.
- The CLI is `ansible-portal`: `status`, `backup`, `restore`,
  `registry-login`, plus configuration and secret management.
- SSL certificates are self-signed, generated at first boot into
  `/etc/portal/ssl/`. Replace them for anything beyond evaluation.
- Cloud-init runs once per instance ID. To reapply, change `instance-id` in
  `meta-data`, rebuild the ISO, reattach it and reboot.

## Next steps

See [TODO.md](TODO.md).

## References

Ansible Automation Platform 2.7 documentation, *Install* guide:
"Deploy Ansible automation portal RHEL appliance", "Prerequisites for
deploying Ansible automation portal on RHEL", "Install Ansible automation
portal on Red Hat Enterprise Linux KVM/QEMU", "Connect and verify Ansible
automation portal", "Cloud-init reference", "Portal CLI commands reference".
