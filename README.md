# openshift-day2

Day-2 configuration for OpenShift clusters, to install common operators and get
the cluster from an freshly installed state to a consumable state.

Ansible manages bootstrap and critical infrastructure, including the Dell SNO
pod limit. The sibling [openshift-infra](https://github.com/tkiss28/openshift-infra)
GitOps repo manages the Argo CD controller's memory settings.

## Prerequisites

- `oc` CLI installed and logged in to the target cluster
  (`oc login -u kubeadmin ...`) before running the playbook.
- `htpasswd` binary installed on the Ansible host (`apache2-utils` on Debian/
  Ubuntu or `httpd-tools` on Fedora/RHEL). OpenShift requires its `$2y$` bcrypt
  hashes; Python passlib's `$2b$` hashes are not accepted by the HTPasswd IDP.
- Ansible and its Python dependencies in a virtual environment (from this
  directory):
  ```
  python3 -m venv .venv
  . .venv/bin/activate
  python -m pip install -r requirements.txt
  ansible-galaxy collection install -r requirements.yml
  ```
  Run the playbook with the virtual environment active. The local tasks use the
  same Python interpreter as `ansible-playbook`, so installing `kubernetes` only
  in a different Python environment will not work.

## Optional manual steps

### Add any further SSH keys (manual)

If additional people or machines need SSH access to the OpenShift, add their
public keys for the `core` user through an OpenShift MachineConfig.

```
oc get machineconfig
oc edit machineconfig 99-master-ssh
```

### Wipe the storage disk (manual, destructive)

This is required if the node has more disks and LVM storage was used on it
before. Confirm `/dev/nvme0n1` is the **data disk, not the OS disk**, and that
`vg1` belongs only to it (see `lvms_device_paths` and `lvms_vg_name` in
`group_vars/all.yml`). Then, before running `lvm`:

```sh
$NODE=<node>
oc debug node/$NODE -- chroot /host sh -c 'vgchange -an vg1 && wipefs -fa /dev/nvme0n1'
```

Deactivating the old VG clears its live LVM mappings; `wipefs` clears the disk
signatures.

## Running the playbook

Prepare `secrets.yml` with an HTPasswd username and password, a Cloudflare API
token, and an email address you control for the Let's Encrypt ACME account:

```
cp -n secrets.yml.example secrets.yml
# if secrets.yml already exists, keep its credentials and add any missing entries
# edit secrets.yml with your HTPasswd username/password, token and email
```

Create the Cloudflare token under **Account API Tokens** and scope it to the
public DNS zone containing the cluster's ingress domain, with **Zone → DNS →
Edit** and **Zone → Zone → Read** permissions. The email address is not secret,
but is the ACME account contact; do not use `noreply@redhat.com`. cert-manager
discovers the default ingress domain from OpenShift, so you do not need to enter
the certificate DNS names yourself. Check that this domain belongs to your
Cloudflare-managed zone before running:

```
oc get ingresscontroller default -n openshift-ingress-operator -o jsonpath='{.status.domain}'
```

Review the settings in `group_vars/all.yml` if the devices listed there match
the actual hardware.

```
vi group_vars/all.yml
```

Run the default day-2 tasks:

```
ansible-playbook -i localhost, playbook.yml
```

OpenShift GitOps, NooBaa, MetalLB, and multicluster engine are opt-in. A
default run skips them and leaves any existing installations untouched.

To run tasks selectively `--tags` or `--skip-tags` can be used:

| Operator / feature                  | Tag                  | What it configures                                                                                                                                      |
| ----------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cluster readiness check             | `readiness` (always) | Checks all ClusterOperators are Available, not Progressing, and not Degraded before any tasks run; at most 30 seconds per condition (90 seconds total). |
| Local HTPasswd admin                | `auth`               | Creates the user, grants `cluster-admin`, and waits for the OAuth rollout if the identity provider changes.                                             |
| cert-manager + Let's Encrypt        | `cert-manager`       | Installs the operator, issues a certificate for the default ingress domain and its wildcard via Cloudflare DNS-01, then configures the default router.  |
| LVM Storage                         | `lvm`                | Installs the operator and creates an `LVMCluster` on the configured disk(s); wipe them manually first.                                                  |
| Master node pod limit               | `podlimit`           | Sets `maxPods` to 500 and disables the per-core cap on master nodes; waits for the new limit to take effect.                                               |
| OpenShift Virtualization (KubeVirt) | `kubevirt`           | Installs NMState and Virtualization, then maps `br-ex` to `localnet1` for an untagged external VM network.                                              |
| KubeVirt smoke test                 | `kubevirt-smoketest` | Recreates a dedicated Fedora test VM, its untagged LAN attachment, and an LVM test disk on normal runs.                                                 |
| OpenShift GitOps                    | `gitops` (opt-in)    | Installs the operator and prepares its default Argo CD instance for the demo.                                                                           |
| NooBaa object storage               | `noobaa` (opt-in)    | Installs ODF's standalone object gateway on LVM PVCs, without Ceph OSDs or raw-disk changes.                                                            |
| MetalLB                             | `metallb` (opt-in)   | Installs MetalLB and advertises a reserved LAN address pool over Layer 2.                                                                                |
| Multicluster engine / HyperShift    | `mce` (opt-in)       | Installs standalone multicluster engine and waits for its default HyperShift add-on on `local-cluster`.                                                   |

The default router certificate covers the console and routes under the default
ingress domain that do not specify their own certificate. It does **not**
replace the API server certificate, internal cluster certificates, or custom
route certificates. The router changes only after cert-manager reports the new
certificate Ready; first setting the default certificate rolls the router, while
later renewals hot-reload the secret. After a change, the role waits for the
router deployment to roll out and for all ClusterOperators to report Available,
not Progressing, and not Degraded. It does not restart the ingress operator
manually.

The `podlimit` role runs by default before Virtualization. Applying a kubelet
change through the Machine Config Operator can reboot the Dell SNO and
interrupt its API. Use a maintenance window when the limit needs to change.
Use `--skip-tags podlimit` on clusters where you do not want this setting.

The `gitops` role grants the default Argo CD application-controller
`cluster-admin` to deploy ssc-demo's cluster-scoped resources. Run only with
trusted GitOps repositories.

It also adds `htpasswd_username` to the OpenShift `cluster-admins` group,
preserving existing members. The default Argo CD SSO policy maps this group to
Argo CD's admin role; a direct Kubernetes `cluster-admin` binding alone does not
grant Argo CD access. Log out of Argo CD and back in after a membership change
to refresh the SSO group claims.

The `noobaa` role reuses the existing `openshift-storage` OperatorGroup and the
configured LVMS StorageClass. Run it before ssc-demo, leaving the demo's
`components.odf.enabled` off; its ODF chart deploys Ceph instead. This
single-node setup has no storage or database node redundancy and is outside
ODF's documented three-node prerequisite.

Each tagged section lives in `roles/<role>/tasks/main.yml`; the readiness check
runs first from `playbook.yml`.

For example:

```
# Fresh install without OpenShift Virtualization or its smoke test
ansible-playbook -i localhost, playbook.yml --skip-tags kubevirt

# Apply only the master node pod limit
ansible-playbook -i localhost, playbook.yml --tags podlimit

# Install NMState and Virtualization (including the bridge mapping)
ansible-playbook -i localhost, playbook.yml --tags kubevirt

# Install OpenShift GitOps
ansible-playbook -i localhost, playbook.yml --tags gitops

# Install NooBaa after LVM Storage is ready
ansible-playbook -i localhost, playbook.yml --tags noobaa

# Repair an operator on an unhealthy cluster without the readiness check
ansible-playbook -i localhost, playbook.yml --tags kubevirt --skip-tags readiness
```

## Hosted control planes on the Dell SNO

This is a **lab-only** setup. The [OpenShift 4.21 support matrix](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/hosted_control_planes/preparing-to-deploy-hosted-control-planes)
excludes single-node management clusters. The host, guest control plane, and
KubeVirt worker VMs share one machine, so there is no node failover. Local
LVMS storage does not provide the shared RWX storage needed for live migration.

1. Confirm the current `oc` context points to the Dell SNO and that OpenShift
   Virtualization and the default LVMS StorageClass are ready. These roles do
   not reinstall them. The `mce` role uses `stable-2.11` for OpenShift 4.21;
   do not use it to install a second MCE on an existing RHACM or MCE hub.
2. Set `metallb_l2_addresses` in `group_vars/all.yml` to unused IP ranges or
   CIDRs on the node's LAN. Reserve them outside DHCP and exclude existing
   host IPs and VIPs. The pool is not restricted to HyperShift services.

   ```yaml
   metallb_l2_addresses:
     - 192.0.2.40-192.0.2.49  # Example only; replace with your reserved LAN range.
   ```

3. Install MetalLB and MCE without rerunning KubeVirt or its smoke test:

   ```sh
   ansible-playbook -i localhost, playbook.yml --tags metallb,mce
   ```

These roles prepare the management cluster; they do not create a hosted
cluster, change the management router's wildcard-route policy, or configure
DNS. Before creating a guest, follow Red Hat's [KubeVirt hosted cluster guide](https://docs.redhat.com/en/documentation/red_hat_openshift/4.21/deploy-deploying_hosted_control_planes_on_openshift_virtualization_intro)
for wildcard routes and ingress DNS. Use `hcp create cluster kubevirt` with a
valid OpenShift pull-secret file, a compatible release image, and
`--etcd-storage-class lvms-vg1` (or your configured LVMS class).

## KubeVirt smoke test

The smoke test follows `kubevirt` in `playbook.yml` and runs by default.
After `kubevirt` and `lvm` are ready, it can also run alone. Skipping `kubevirt`
skips the smoke test too:

```sh
ansible-playbook -i localhost, playbook.yml --tags kubevirt-smoketest
```

**The smoke test deletes the entire `kubevirt-smoke` namespace first.** Use it
only for this test; do not put other workloads or data there. The playbook reads
all `core` SSH public keys from MachineConfig `99-master-ssh` and gives their
holders SSH access to the test VM. Optionally set `smoke_vm_password` in the
gitignored `secrets.yml` for **console-only** password login (requires `openssl`
on the Ansible host); SSH password authentication stays disabled. If there are
neither keys nor a password, it fails before deleting anything.

The test leaves a Fedora VM running with an untagged LAN attachment and a blank
LVM-backed disk. It needs access to `quay.io/containerdisks/fedora:latest` and
DHCP on the LAN. Check the VM's LAN IP (reported by the guest agent if present,
otherwise from your DHCP leases or VM console); the playbook prints it when
reported. Then ping or SSH as `fedora` using a private key matching one in
`99-master-ssh`. `Running` and a bound disk do not by themselves prove that LAN
connectivity works. The VM's boot disk is temporary; its blank test disk is on
`lvms-vg1`.

```sh
oc -n kubevirt-smoke get vmi fedora -o jsonpath='{.status.interfaces[?(@.name=="lan")].ipAddresses}'
# If the LAN address is not reported, use the VM console (requires virtctl):
virtctl console -n kubevirt-smoke fedora
# From your LAN, after finding the address:
ssh -i ~/.ssh/<matching-private-key> fedora@<lan-ip>
# When finished (or if a run was interrupted):
oc delete namespace kubevirt-smoke
```
