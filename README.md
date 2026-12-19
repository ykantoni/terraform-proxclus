# terraform-proxclus

Talos Linux Kubernetes cluster on Proxmox VE, split into three independently
applied Terraform stacks, each its own repo included here as a git submodule.

## Layout

- `terraform-proxclus-vm-infra/` — Proxmox VMs, VM templates, Talos image
  schematics, Proxmox host config, OpenBao
- `terraform-proxclus-k8s-infra/` — Talos bootstrap, Cilium, Longhorn,
  metrics-server, Prometheus, GPU Operator, External Secrets; reads vm-infra's outputs through
  `terraform_remote_state`
- `terraform-proxclus-k8s-apps/` — applications (ollama, open-webui,
  postgres), as ArgoCD `Application`s; k8s-infra's ArgoCD syncs them from
  GitHub, no Terraform involved
- `troubleshooting-agents/` — LangGraph troubleshooting agents (Talos,
  Ollama, NVIDIA GPU, Proxmox host) with a small React GUI, independent of
  Terraform entirely; see `troubleshooting-agents/README.md`

| Stack     | State file (`/home/yurick/terraform/state/`) |
| --------- | -------------------------------------------- |
| vm-infra  | `vm-infra.tfstate`                           |
| k8s-infra | `k8s-infra.tfstate`                          |
| k8s-apps  | none; ArgoCD reconciles from Git             |

## Usage

Prerequisites on the Proxmox host: OpenTofu or Terraform, `just`, `kubectl`, and
Docker with Compose (`sudo apt install docker-compose`), with your user in the
`docker` group.

```bash
git clone --recurse-submodules git@github.com:ykantoni/terraform-proxclus.git
just init       # install providers
just t-create   # build Proxmox templates 9000/9001 (once)
just apply      # vm-infra, then k8s-infra; the first run sets up OpenBao,
                # prints its unseal key and admin password, and waits for Enter
just bao-login  # if the 1-hour session from that setup has expired
just bao-k8s    # after every rebuild: trust the new cluster
just generate   # writes ~/talosconfig and ~/.kube/config
```

Secrets live in [OpenBao](terraform-proxclus-vm-infra/openbao/README.md), outside
the cluster. After a host restart, run `just bao-unseal`.

Recipes run [OpenTofu](https://opentofu.org/) by default. To use Terraform,
set `TF=terraform` or pass `just tf=terraform <recipe>`. After changing tools,
run `just switch` once (with the new tool selected): it re-initializes both
stacks and, going to Terraform, rewrites the provider addresses tofu recorded
in state. Skipping that makes Terraform install those providers unpinned,
ignoring `versions.tf`. Docs that say `terraform apply` mean either tool.

`just destroy` runs in reverse: k8s-infra, then vm-infra. Apps deploy
themselves: k8s-infra's ArgoCD watches `terraform-proxclus-k8s-apps` on
GitHub, so push to its `main` to change them; see its README.
