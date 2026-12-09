# homelab

Single-node Proxmox VE homelab. The Proxmox host is `pve.lab.bokyeom.com`.

| Guest | Type | Role |
| --- | --- | --- |
| `ops` | VM | Caddy reverse proxy, Ansible controller, and Git client |
| `dns` | LXC | Blocky DNS |
| `tailscale-router` | LXC | Tailscale subnet router |

Blocky resolves `pve.lab.bokyeom.com` to `ops` so browsers reach Caddy. Caddy connects to the Proxmox address from Ansible Vault on port 8006 and verifies the upstream certificate for `pve.lab.bokyeom.com`.

## Apply the infrastructure playbooks

Create the guests on the Proxmox node first and make `/dev/net/tun` available inside `tailscale-router`. In `ansible/vars/vault.yaml`, set the Proxmox management address under `ip.pve` and keep the guest addresses under `ops`, `dns`, and `tailscale-router` in the `ip` map.

On `ops`, set up Ansible and the Vault password. Install the Proxmox CA at `/etc/pki/tls/certs/proxmox-ca.pem` and set `CF_API_TOKEN` in `/etc/caddy/cloudflare.env` before running the Caddy playbook.

```sh
cd ansible
ansible-playbook playbooks/ops.yaml playbooks/caddy.yaml playbooks/blocky.yaml playbooks/tailscale.yaml
```

Point LAN and tailnet DNS at `dns` and approve the subnet route advertised by `tailscale-router` in Tailscale. Run the k3s playbooks separately when you resume k3s work.
