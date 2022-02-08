# Azure Policy - PSRule for Azure

I've integrated the following code into the core Bicep files as well the GitHub actions and workflows.

`      # PSRule does this cool thing where it traverse the parameter file through to the arm template`
      `# PSRule performs IaC recommendations of the template.`
      `# https://azure.github.io/PSRule.Rules.Azure/`
      `- name: PSRule - Analyze Azure parameter file`
        `uses: Microsoft/ps-rule@main`
        `continue-on-error: true #Setting this whilst PSRule gets bedded in, in this project`
        `with:`
          `modules: 'PSRule.Rules.Azure'`
          `inputType: repository`
          `inputPath: "${{ env.ParamFilePath }}"`
          `baseline: 'Azure.GA_2021_09'`
          `prerelease: true`

* There are currently 268 rules, seen below
* The rules are applied to the configuration as well as the deployment and the infrastructure
* Every time a Bicep or Yaml file is committed to the repository it automatically triggers all rules being re-applied and then validated