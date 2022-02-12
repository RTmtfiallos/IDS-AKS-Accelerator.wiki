# Azure Policy - PSRule for Azure

Link to MS Site for details on every Pillar, resource, and rules that I have embedded into the build process, check-in process, as well as ongoing schedule validations.

### [PSRule for Azure Reference](https://azure.github.io/PSRule.Rules.Azure/en/rules/module/)

## What is PSRule for Azure?
PSRule for Azure is a pre-built set of tests and documentation to help you configure Azure solutions. These tests allow you to check your Infrastructure as Code (IaC) before or after deployment to Azure. PSRule for Azure includes tests that check how IaC is written and how Azure resources are configured.

## Why use PSRule for Azure?#
PSRule for Azure helps you identify changes to improve the quality of solutions deployed on Azure. PSRule for Azure uses the principles of the Azure Well-Architected Framework (WAF) to:

* Suggest changes — you can use to improve the quality of your solution.
* Link to documentation — to learn how this applies to your environment.
* Demonstrate — how you can implement the change with examples.


I've integrated the following code into the core Bicep files as well the GitHub actions and workflows.

      # PSRule does this cool thing where it traverse the parameter file through to the arm template
      # PSRule performs IaC recommendations of the template.
      # https://azure.github.io/PSRule.Rules.Azure/
      - name: PSRule - Analyze Azure parameter file
        uses: Microsoft/ps-rule@main
        continue-on-error: true #Setting this whilst PSRule gets bedded in, in this project
        with:
          modules: 'PSRule.Rules.Azure'
          inputType: repository
          inputPath: "${{ env.ParamFilePath }}"
          baseline: 'Azure.GA_2021_09'
          prerelease: true


* There are currently 268 rules, seen below
* The rules are applied to the configuration as well as the deployment and the infrastructure
* Every time a Bicep or Yaml file is committed to the repository it automatically triggers all rules being re-applied and then validated

# Features

## Framework aligned

PSRule for Azure is aligned to the [Azure Well-Architected Framework (WAF)][2].
Tests called _rules_ check the configuration of Azure resources against WAF principles.
Rules exist across five (5) WAF pillars:

>- Cost Optimization
>- Operational Excellence
>- Performance Efficiency
>- Reliability
>- Security

To help you align your Infrastructure as Code (IaC) to WAF principles, PSRule for Azure includes documentation.
Included are examples, references to WAF and product documentation.
This allows you to explore and learn the context of each WAF principle.

  [1]: https://microsoft.github.io/PSRule/
  [2]: https://docs.microsoft.com/azure/architecture/framework/

## Ready to go

PSRule for Azure includes over 250 rules for validating resources against configuration recommendations.
Rules automatically detect and analyze resources from Azure IaC artifacts.
This allows you to quickly light up unit testing of Azure resources from templates and Bicep deployments.

Use the built-in rules to start enforcing testing quickly.
Then layer on your own rules as your organization's requirements mature.
Custom rules can be implemented quickly and work side-by-side with built-in rules.

As new built-in rules are added and improved, download the latest version to start using them.

!!! Tip
    For detailed information on building custom rules see:

    - [Enforcing custom tags][3].

  [3]: customization/enforce-custom-tags.md

## DevOps integrated

Azure resources can be validated throughout their lifecycle to support a DevOps culture.
From as early as authoring an ARM template, resources can be validated offline before deployment.

Pre-flight validation can be integrated into a continuous integration (CI) pipeline as unit tests to:

- **Shift-left** &mdash; Identify configuration issues and provide fast feedback in PRs.
- **Quality gates** &mdash; Implement quality gates between environments such as development, test, and production.
- **Monitor continuously** &mdash; Perform ongoing checks for configuration optimization opportunities.

## Cross-platform

PSRule for Azure uses modern PowerShell libraries at its core,
allowing it to go anywhere PowerShell can go.
PSRule for Azure runs on MacOS, Linux, and Windows.

PowerShell makes it easy to integrate PSRule into popular CI systems.
Run natively or in a container depending on your platform.
PSRule has native extensions for:

- [Azure Pipelines (Azure DevOps)][4]
- [GitHub Actions][5]
- [Visual Studio Code][6]

Additionally, PSRule for Azure can be installed locally or within Azure Cloud Shell.
For installation options see [installation][7].

  [4]: https://marketplace.visualstudio.com/items?itemName=bewhite.ps-rule
  [5]: https://github.com/marketplace/actions/psrule
  [6]: https://marketplace.visualstudio.com/items?itemName=bewhite.psrule-vscode
  [7]: install-instructions.md

*[ARM]: Azure Resource Manager
*[WAF]: Well-Architected Framework
*[IaC]: Infrastructure as Code
*[CI]: Continuous Integration
*[PRs]: Pull Requests

[ignore-rule]: https://github.com/microsoft/PSRule/blob/main/docs/features.md#how-do-i-ignore-a-rule
[ps-rule-configure]: https://github.com/microsoft/PSRule/blob/main/docs/features.md#how-do-i-configure-psrule
[ps-rule-faq]: https://github.com/microsoft/PSRule/blob/main/docs/features.md#frequently-asked-questions-faq
[add-custom-rule]: https://github.com/microsoft/PSRule/blob/main/docs/features.md#how-do-i-layer-on-custom-rules-on-top-of-an-existing-module

## Testing Bicep modules
Bicep allows you to separate out complex details into separate files called modules. To expand resources, any parameters must be resolved.

Two types of parameters exist, required (also called mandatory) and optional. An optional parameter is any parameter with a default value. Required parameters do not have a default value and must be specified.PSRule for Azure includes the following rules organized by resource type.

