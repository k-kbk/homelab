# homelab

Single-node Proxmox VE homelab. The Proxmox host is `pve.lab.bokyeom.com`.

| Guest | Type | Role |
| --- | --- | --- |
| `ops` | LXC | Ansible controller and Git client |
| `proxy` | LXC | Caddy reverse proxy |
| `dns` | LXC | Blocky DNS |
| `vpn` | LXC | Tailscale subnet router |

The Caddy, Blocky, and Tailscale playbooks target `proxy`, `dns`, and `vpn` respectively. Caddy serves `pve.lab.bokyeom.com` as its only hostname, and Blocky resolves it to `proxy`. Caddy connects to the Proxmox address from Ansible Vault on port 8006 and verifies the upstream certificate for `pve.lab.bokyeom.com`.

## Apply the infrastructure playbooks

Create the guests on the Proxmox node first and make `/dev/net/tun` available inside `vpn`. In `ansible/vars/vault.yaml`, set the Proxmox management address under `ip.pve` and set the guest addresses under `ops`, `proxy`, `dns`, and `vpn` in the `ip` map.

On `ops`, set up Ansible, its SSH key, and the Vault password. Place the Proxmox CA at `/etc/pki/tls/certs/proxmox-ca.pem` on `ops` so Ansible can copy it to `proxy`. On `proxy`, set `CF_API_TOKEN` in `/etc/caddy/cloudflare.env` before running the Caddy playbook.

```sh
cd ansible
ansible-playbook playbooks/ops.yaml playbooks/caddy.yaml playbooks/blocky.yaml playbooks/tailscale.yaml
```

Point LAN and tailnet DNS at `dns` and approve the subnet route advertised by `vpn` in Tailscale. Run the k3s playbooks separately when you resume k3s work.
