az network vnet list --resource-group ABCDS-Dev --query "[].{Name: name, Subnet: subnets[0].name}"

az network vnet subnet update --name aks-sn --vnet-name vnet-ABCDS-Dev --resource-group ABCDS-Dev --service-endpoints Microsoft.ContainerRegistry

az network vnet subnet show --name aks-sn --vnet-name vnet-ABCDS-Dev --resource-group ABCDS-Dev --query "id" --output tsv

/subscriptions/4178878f-1b2d-4833-a645-4f5c9c10e8d7/resourceGroups/ABCDS-Dev/providers/Microsoft.Network/virtualNetworks/vnet-ABCDS-Dev/subnets/aks-sn