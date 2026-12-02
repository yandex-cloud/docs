---
alternate:
  - href: en/stackland/cookbooks/index.md
    type: text/markdown
    title: Markdown version
---
# {{ stackland-name }} admin cookbook

{{ stackland-full-name }} is a containerization platform based on Kubernetes with integrated {{ yandex-cloud }} core components and PaaS services. This is a ready-made solution for centralized management of microservice, analytical, and AI applications on-premises.

With this series of recipes, you can install {{ stackland-name }} on your own and configure the system to work in your infrastructure.

## Design and deployment of the {{ stackland-name }} installation {#installation}

You will learn about the {{ stackland-name }} architecture, component installation, and initial configuration.

* [{{ stackland-full-name }} architecture and component roles](installation/01-architecture-and-components.md)
* [Preparing for installation](installation/02-installation-preparation.md)
* [Running the installation](installation/03-installation-launch.md)
* [Component diagnostics](installation/04-components-diagnostics.md)
* [Initial setup](installation/05-initial-setup.md)

## Onboarding a development team to the installation {#dev-team-onboarding}

You will design an access model and configure permissions for the team members.

* [Designing an access model](dev-team-onboarding/01-access-model-design.md)
* [Preparing a project and namespaces for the team](dev-team-onboarding/02-project-and-namespaces.md)
* [Setting up permissions in IAM](dev-team-onboarding/03-iam-permissions.md)
* [Setting up quotas](dev-team-onboarding/04-quotas.md)

## Policies, security, and operational constraints {#security-policies}

Learn how to enforce security policies in a {{ stackland-name }} cluster.

* [Enforcing security policies and auditing configurations](security-policies/01-security-policies-and-audit.md)

## {{ stackland-name }} updates {#updates}

You will learn how to upgrade {{ stackland-name }}, from preparing the cluster to launching and monitoring the upgrade.

* [Cluster upgrade](updates/01-cluster-update.md)
