# Design decisions history

## Reconstructed deployment-method baseline — 2026-10-06 16:35:30 CEST

Commit `8a2f0ca5365e4bea665dd30f0fcaa3b1a6c989bd` (`Define the simplest
automation portal deployment: RHEL appliance on KVM`) introduced the deployment
method, generic cloud-init templates and manual procedure. Its README selects
the RHEL appliance on KVM and explains the tradeoff against OpenShift-based
options: reuse the existing virtualization capability and avoid a separate
cluster and Helm/plugin setup. These reasons are documented source content;
the available history does not independently reconstruct the original user
approval or prove an appliance deployment. Ansible automation remains pending.

## Select the project label — 2026-12-13 10:38:52 CET

The user explicitly selected **`automation_portal`** while standardizing the AAP
project inventory, then requested that each project keep its own documentation.
The approved label-bearing object scope is job templates, workflow job templates,
inventories and schedules; SCM Project objects themselves do not expose Controller
label associations. The name follows the selected lowercase/underscore convention
and replaces the earlier unselected project-label proposal wherever applicable. No
existing project-owned Controller label definition was found in the inspected
source.

This naming decision does not authorize an appliance deployment, capacity
selection, credential choice or implementation of the pending automation.

The deployment-method study, cloud-init templates and manual procedure remain the
current content. Ansible deployment and AAP-side prerequisite automation remain
pending.

Outcome: README and this history record the selected name and actual scope. This
is documentation only, with no executable/configuration implementation commit,
version change, live AAP write, deployment or new test claim. The exact
user-message time is unavailable; the heading records documentation time. Existing
holds and pending decisions remain.
