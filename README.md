# Azure VNet peering lab

Lab template for NextWork's **Part 6: Connect Azure VNets with Peering**.

It deploys two separate virtual networks in one resource group, with no peering between them:

- `vnet-nextwork-lab` (`10.20.0.0/16`), subnet `snet-web` (`10.20.1.0/24`), VM `vm-1` at `10.20.1.4`, outbound through NAT gateway `nat-nextwork-outbound`
- `vnet-nextwork-spoke` (`10.30.0.0/16`), subnet `snet-spoke` (`10.30.1.0/24`), VM `vm-spoke` at `10.30.1.4`

Both VMs run Ubuntu 24.04 on `Standard_D2s_v7` and have no public IP.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FNik-1019%2Fazure-vnet-peering-lab%2Fmain%2Fazuredeploy.json)

The VMs and NAT gateway are billed while they exist. Delete the resource group when you finish.
