az network vnet list --resource-group ABCDS-Dev --query "[].{Name: name, Subnet: subnets[0].name}"
az network vnet subnet update --name aks-sn --vnet-name vnet-ABCDS-Dev --resource-group ABCDS-Dev --service-endpoints Microsoft.ContainerRegistry
az network vnet subnet show --name aks-sn --vnet-name vnet-ABCDS-Dev --resource-group ABCDS-Dev --query "id" --output tsv
/subscriptions/4178878f-1b2d-4833-a645-4f5c9c10e8d7/resourceGroups/ABCDS-Dev/providers/Microsoft.Network/virtualNetworks/vnet-ABCDS-Dev/subnets/aks-sn

**Links associated with the ACR**
abcds-dev-dns-e3efbd7b.hcp.eastus.azmk8s.io
crabcdsdevprfe4l4g5zqrc.azurecr.io
https://kv-abcdsdev.vault.azure.net/secrets/openjdk-demo/be816099f9624f469e4c0096782cdfb1 https://kv-abcdsdev.vault.azure.net/secrets/openjdk-demo/ee5fff4af4d3451d8f5330d17e5427af
https://kv-abcdsdev.vault.azure.net/secrets/openjdk-demo/be816099f9624f469e4c0096782cdfb1 
https://kv-abcdsdev.vault.azure.net/secrets/openjdk-demo/ee5fff4af4d3451d8f5330d17e5427af

Tiller/Helm needs to be installed the Nodes of the cluster