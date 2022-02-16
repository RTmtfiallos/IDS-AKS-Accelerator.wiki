# Apply Ingress Controllers

1. Using [WinSCP](https://winscp.net/eng/download.php), Copy `dremio-ingress.yaml` , `dremio-ingress-31010.yaml` and `dremio-ingress-443.yaml` to the linux bastion VM
2. Type the following commands:

   ```
   kubectl get services -n dremio
   ```
3. Take note of the Dremio service name and validate in all YAML files that the defined service name matches
   ![](assets/20220216_060136_dremio-ingress.png)
4. Type the following commands:

   ```
   kubectl apply -f ./dremio-ingress.yaml
   kubectl apply -f ./dremio-ingress-31010.yaml
   kubectl apply -f ./dremio-ingress-443.yaml
   ```
5. Wait approximately 1-2 minutes and then validate that Azure App Gateway has been configured with three (3) listeners via the Azure portal UI
