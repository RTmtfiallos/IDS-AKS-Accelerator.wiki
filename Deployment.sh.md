# AKS Deployment

1. Go to the [RT AKS Deploy Helper](https://rtmtfiallos.github.io/IDS-AKS-Accelerator/helper/public/) and configure all options for the AKS environment you want to deploy
2. Copy everything from the Provision Environment (CLI) tab
3. Paste into a text file and save it as `deployment.sh`
4. Open Cloud Shell in the Azure portal (BASH)
5. Drag-and-Drop `deployment.sh` onto the Cloud Shell window to transfer it
6. From Cloud Shell type the following:
   ```
   bash ./deployment.sh
   ```
7. It will show as Running...
   
   ![](assets/20220216_054324_running.png)

8. Monitor the deployment from the resource group that is created via the Azure portal
