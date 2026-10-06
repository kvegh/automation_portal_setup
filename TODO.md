# TODO

Step 1 — settling on a deployment method — is done; see
[README.md](README.md). Open items follow.

## Before the first deployment

- [ ] **Confirm free memory on the KVM host.** The appliance wants 16 GB
      minimum, 24 GB recommended, on a host that already runs several VMs.
      This has not been measured. If headroom is short, the options are the
      minimum sizing, an external PostgreSQL to drop the built-in database
      container, or shutting an idle VM during demos.

- [ ] **Confirm free disk.** 40 GB minimum, 60 GB recommended, on top of the
      QCOW2 image staged for the copy.

- [ ] **Obtain the QCOW2 image** from the Customer Portal and record its
      version, so the appliance version and the AAP version stay in step.

## Deployment

- [ ] **Decide how the portal is exposed.** Internal IP only, or a hostname
      through the reverse proxy. A hostname means `network.base_url` must be
      set in cloud-init, a DNS record and certificate are needed, and the
      OAuth redirect URI uses the hostname rather than the VM IP.

- [ ] **Check whether `aap.check_ssl` has to be `false`.** It depends on
      which certificate the portal sees on the AAP endpoint it is pointed at
      — the publicly trusted one or the installer-generated internal CA.
      Prefer trusting the CA on the appliance over disabling the check.

- [ ] **Replace the self-signed appliance certificate.** Generated at first
      boot into `/etc/portal/ssl/`. Fine for a first run, not for a demo
      behind a public hostname.

- [ ] **Handle the API token's lifetime.** The catalog sync depends on it, so
      an expiring token means a portal that silently stops updating.

## Automation

- [ ] **Write the deployment playbook.** Everything in the README is manual
      today. Shape: render `user-data` from vaulted variables, build the ISO,
      copy the image, `virt-install --import`, wait for an address, then
      patch the OAuth redirect URI in AAP.

- [ ] **Automate the AAP-side prerequisites** — the OAuth application and the
      API token — rather than clicking them. Same pattern as the equivalent
      work for the orchestrator project.

- [ ] **Add a teardown playbook** (`virsh destroy` / `undefine
      --remove-all-storage`), so repeated evaluation runs are cheap.

- [ ] **Decide whether an AAP project and job template are needed here.**
      Only if AAP itself should run these playbooks.

## Later

- [ ] **Set up RBAC in the portal.** 2.7 added RBAC-driven navigation —
      which roles see Templates, History, EE definitions, collections, Git
      repositories and sync actions.

- [ ] **Tune catalog synchronization.** Filter by survey status or by label,
      or exclude templates by label, instead of publishing everything.

- [ ] **Try the execution environment builder.** GA in 2.7: define EEs in the
      web UI, push definitions to Git, build through GitHub Actions. Needs
      the `integrations` section configured.

- [ ] **Exercise `ansible-portal backup` / `restore`** before relying on the
      appliance for anything.

- [ ] **Test the bootc upgrade and rollback path** on a throwaway deployment.
