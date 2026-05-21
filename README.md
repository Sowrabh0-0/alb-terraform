# Azure Application Gateway WAF_v2 Terraform

This project provisions a West US Azure setup for two frontend applications:

- `organic.pronunt.com` -> `Msocial123/organic-ghee`
- `fitness.pronunt.com` -> `Msocial123/Fitness_Tracker`

The design uses one VNet, two subnets, private backend VMs running nginx, a NAT Gateway for outbound package/GitHub access, and an Azure Application Gateway WAF_v2 public entry point.

## Architecture

- Resource group in `westus`
- VNet `10.20.0.0/16`
- Subnet `snet-alb` for Application Gateway WAF_v2
- Subnet `snet-backend` for two Ubuntu VMs
- One VM per frontend app
- Cloud-init installs nginx, git, Node.js 20, and local MongoDB, clones the app repo, installs dependencies, and runs each app as a systemd Node.js service.
- Application Gateway host-based routing:
  - `organic.pronunt.com`
  - `fitness.pronunt.com`

## VM SKU Selection With Azure CLI

Run `scripts/write-vm-sku-auto-tfvars.ps1` before `terraform plan` to select an available VM size from Azure CLI. The script uses:

```powershell
az vm list-skus --location westus --resource-type virtualMachines --all
```

It selects the first available size from this preference list:

- `Standard_B2s`
- `Standard_B2ms`
- `Standard_D2s_v5`
- `Standard_D2as_v5`
- `Standard_D2s_v4`

You must be logged into Azure CLI first:

```powershell
az login
.\scripts\write-vm-sku-auto-tfvars.ps1
```

To bypass SKU lookup, set `vm_size` in `terraform.tfvars`. The default is `Standard_B2s`.

## Usage

```powershell
Copy-Item terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars and set either password or SSH-key authentication.

terraform init
terraform fmt -recursive
.\scripts\write-vm-sku-auto-tfvars.ps1
terraform validate
terraform plan
terraform apply
```

After apply, Terraform outputs the Application Gateway public IP and DNS A records to create:

```powershell
terraform output application_gateway_public_ip
terraform output dns_a_records
```

## Notes

- Backend VMs do not receive public IPs.
- Backend VMs support either password or SSH-key authentication through `authentication_type`.
- Inbound SSH is disabled unless `ssh_source_address_prefix` is set.
- The WAF runs in `Prevention` mode using OWASP `3.2`.
- The Application Gateway listeners are HTTP on port 80 with hostnames. Add certificates and HTTPS listeners for production.
