# Apply Ingress Controllers

1. Using [WinSCP](https://winscp.net/eng/download.php), Copy `dremio-ingress.yaml` and `dremio-ingress-31010.yaml` to the linux bastion VM
2. Type the following commands:

   ```
   kubectl get services -n dremio
   ```
3. Take note of the Dremio service name and validate in both YAML files that the defined service name matches
4. Type the following commands:

   ```
   kubectl apply -f ./dremio-ingress.yaml
   kubectl apply -f ./dremio-ingress-31010.yaml
   ```
5. Wait approximately 1-2 minutes and then validate that Azure App Gateway has been configured via the Azure portal UI
