# opencloud

OpenCloud for Devs — single-file universal RPM Linux provisioner ([RPM-Setup/opencloud-rpm-setup.yaml](RPM-Setup/opencloud-rpm-setup.yaml)) for Bare Metal, VMs, and WSL2.

## Bootstrap (HTTPS Clone)

Clone the public repository over HTTPS (avoids SSH key / host fingerprint issues on fresh or recreated hosts/WSL2 instances):

```bash
git clone https://github.com/RandomBroisbad/opencloud.git
cd opencloud
```

## Usage

Run locally as a single file in one command across Bare Metal, VMs, Cloud VMs, and WSL2:

```bash
ansible-playbook -i localhost, -c local RPM-Setup/opencloud-rpm-setup.yaml --ask-become-pass
source ~/.bashrc
```

*(Running `source ~/.bashrc` activates your current shell session for both Kubernetes and Docker without requiring `sudo`.)*

*(On a brand-new WSL2 distro without `systemd` active yet, the first run configures `/etc/wsl.conf`; run `wsl --shutdown` from Windows and re-run the same command once to start systemd services and Kubernetes.)*

Dry-run (`--check --diff`):

```bash
ansible-playbook -i localhost, -c local RPM-Setup/opencloud-rpm-setup.yaml --ask-become-pass --check --diff
```

Filter by domain tags (`code`, `kvm`, `kube`, `observability`, `plugins`):

```bash
ansible-playbook -i localhost, -c local RPM-Setup/opencloud-rpm-setup.yaml --ask-become-pass --tags kube
```

## Endpoints & Tokens

- **Prometheus**: `http://<host>:19090`
- **Grafana**: `http://<host>:3000` (or NodePort `30534`) — out-of-the-box `admin` / `admin` on first boot (prompts to set a new password on first login). To wipe an existing Grafana PVC back to out-of-the-box defaults:
  ```bash
  ansible-playbook -i localhost, -c local RPM-Setup/opencloud-rpm-setup.yaml -K --tags observability -e grafana_reset_state=true
  ```
- **Headlamp**: `http://<host>:4466`
  Generate a short-lived token on demand when signing in (no static token Secret is stored in the cluster):
  ```bash
  kubectl create token headlamp-admin -n kube-system
  ```
- **Cockpit**: `https://<host>:9090` — sign in with your non-`root` system user (`root` is disabled via `/etc/cockpit/disallowed-users`; includes `cockpit-machines` for KVM/VM management).
