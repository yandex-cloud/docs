---
title: Справочник ролей {{ yandex-cloud }}
description: В статье приведен полный справочник и описание ролей, действующих в сервисах {{ yandex-cloud }}.
alternate:
  - href: ru/iam/roles-reference.md
    type: text/markdown
    title: Markdown version
---

# Справочник ролей {{ yandex-cloud }}


{% note warning %}

{% include [access-control-vs-roles-notice](../_includes/iam/access-control-vs-roles-notice.md) %}

{% endnote %}

## Примитивные роли {#primitive-roles}

На диаграмме показано, какие примитивные роли есть в {{ yandex-cloud }} и как они наследуют разрешения друг друга. Например, в роль `editor` входят все разрешения роли `viewer`. После диаграммы дано описание каждой роли.

![image](../_assets/iam/security/primitive-roles-hierarchy.svg)

{% include [roles-primitive](../_includes/roles-primitive.md) %}


## Служебные роли {#auxiliary-roles}

#### quota-manager.viewer {#quota-manager-viewer}

{% include [quota-manager.viewer](../_roles/quota-manager/viewer.md) %}

#### quota-manager.requestOperator {#quota-manager-requestoperator}

{% include [quota-manager.requestOperator](../_roles/quota-manager/requestOperator.md) %}


## Сервисы искусственного интеллекта {#ai-services}

#### ai.auditor {#ai-auditor}

{% include [ai-auditor](../_roles/ai/auditor.md) %}

#### ai.viewer {#ai-viewer}

{% include [ai-viewer](../_roles/ai/viewer.md) %}

#### ai.editor {#ai-editor}

{% include [ai-editor](../_roles/ai/editor.md) %}

#### ai.admin {#ai-admin}

{% include [ai-admin](../_roles/ai/admin.md) %}


## Партнерская программа {{ yandex-cloud }} {#partner-program}

#### billing.accounts.owner {#billing-accounts-owner}

{% include [billing.accounts.owner](../_roles/billing/accounts/owner.md) %}

#### billing.accounts.viewer {#billing-accounts-viewer}

{% include [billing.accounts.viewer](../_roles/billing/accounts/viewer.md) %}

#### billing.accounts.accountant {#billing-accounts-accountant}

{% include [billing.accounts.accountant](../_roles/billing/accounts/accountant.md) %}

#### billing.accounts.editor {#billing-accounts-editor}

{% include [billing.accounts.editor](../_roles/billing/accounts/editor.md) %}

#### billing.accounts.varWithoutDiscounts {#billing-accounts-var-without-discounts}

{% include [billing.accounts.varwithoutdiscounts](../_roles/billing/accounts/varWithoutDiscounts.md) %}

#### billing.accounts.admin {#billing-accounts-admin}

{% include [billing.accounts.admin](../_roles/billing/accounts/admin.md) %}

#### billing.accounts.partnerViewer {#billing-accounts-partnerViewer}

{% include [billing.accounts.partnerViewer](../_roles/billing/accounts/partnerViewer.md) %}

#### billing.accounts.piiPartnerViewer {#billing-accounts-piiPartnerViewer}

{% include [billing.accounts.piiPartnerViewer](../_roles/billing/accounts/piiPartnerViewer.md) %}

#### billing.accounts.partnerEditor {#billing-accounts-partnerEditor}

{% include [billing.accounts.partnerEditor](../_roles/billing/accounts/partnerEditor.md) %}

#### billing.accounts.piiPartnerEditor {#billing-accounts-piiPartnerEditor}

{% include [billing.accounts.piiPartnerEditor](../_roles/billing/accounts/piiPartnerEditor.md) %}

#### billing.accounts.partnerAdmin {#billing-accounts-partnerAdmin}

{% include [billing.accounts.partnerAdmin](../_roles/billing/accounts/partnerAdmin.md) %}

#### billing.usagerecords.admin {#billing-usagerecords-admin}

{% include [billing.usagerecords.admin](../_roles/billing/usagerecords/admin.md) %}

Подробнее в [Управление доступом в партнерской программе {{ yandex-cloud }}](../partner/security/index.md).


## {{ metastore-full-name }} {#metastore-roles}

#### managed-metastore.maintenanceTask.viewer {#managed-metastore-maintenanceTask-viewer}

{% include [managed-metastore.maintenanceTask.viewer](../_roles/managed-metastore/maintenanceTask/viewer.md) %}

#### managed-metastore.maintenanceTask.editor {#managed-metastore-maintenanceTask-editor}

{% include [managed-metastore.maintenanceTask.editor](../_roles/managed-metastore/maintenanceTask/editor.md) %}

#### managed-metastore.auditor {#managed-metastore-auditor}

{% include [managed-metastore.auditor](../_roles/managed-metastore/auditor.md) %}

#### managed-metastore.viewer {#managed-metastore-viewer}

{% include [managed-metastore.viewer](../_roles/managed-metastore/viewer.md) %}


#### managed-metastore.operator {#managed-metastore-operator}

{% include [managed-metastore.operator](../_roles/managed-metastore/operator.md) %}


#### managed-metastore.editor {#managed-metastore-editor}

{% include [managed-metastore.editor](../_roles/managed-metastore/editor.md) %}

#### managed-metastore.admin {#managed-metastore-admin}

{% include [managed-metastore.admin](../_roles/managed-metastore/admin.md) %}

#### managed-metastore.integrationProvider {#managed-metastore-integrationProvider}

{% include [managed-metastore.integrationProvider](../_roles/managed-metastore/integrationProvider.md) %}

Подробнее в [{#T}](../metadata-hub/security/metastore-roles.md).


## {{ ai-studio-full-name }} {#fm-roles}

#### ai.playground.user {#ai-playground-user}

{% include [ai-playground-user](../_roles/ai/playground/user.md) %}

#### ai.languageModels.user {#languageModels-user}

{% include [yandexgpt-user](../_roles/ai/languageModels/user.md) %}

#### ai.imageGeneration.user {#imageGeneration-user}

{% include [yandexart-user](../_roles/ai/imageGeneration/user.md) %}

#### ai.assistants.auditor {#ai-assistants-auditor}

{% include [assistants-auditor](../_roles/ai/assistants/auditor.md) %}

#### ai.assistants.viewer {#ai-assistants-viewer}

{% include [assistants-viewer](../_roles/ai/assistants/viewer.md) %}

#### ai.assistants.editor {#ai-assistants-editor}

{% include [assistants-editor](../_roles/ai/assistants/editor.md) %}

#### ai.assistants.admin {#ai-assistants-admin}

{% include [assistants-admin](../_roles/ai/assistants/admin.md) %}

#### ai.canvasAgents.auditor {#ai-canvasagents-auditor}

{% include [ai.canvasAgents.auditor](../_roles/ai/canvasAgents/auditor.md) %}

#### ai.canvasAgents.viewer {#ai-canvasagents-viewer}

{% include [ai.canvasAgents.viewer](../_roles/ai/canvasAgents/viewer.md) %}

#### ai.canvasAgents.editor {#ai-canvasagents-editor}

{% include [ai.canvasAgents.editor](../_roles/ai/canvasAgents/editor.md) %}

#### ai.canvasAgents.admin {#ai-canvasagents-admin}

{% include [ai.canvasAgents.admin](../_roles/ai/canvasAgents/admin.md) %}

#### ai.agentChannels.auditor {#ai-agentchannels-auditor}

{% include [ai.agentChannels.auditor](../_roles/ai/agentChannels/auditor.md) %}

#### ai.agentChannels.viewer {#ai-agentchannels-viewer}

{% include [ai.agentChannels.viewer](../_roles/ai/agentChannels/viewer.md) %}

#### ai.agentChannels.editor {#ai-agentchannels-editor}

{% include [ai.agentChannels.editor](../_roles/ai/agentChannels/editor.md) %}

#### ai.agentChannels.admin {#ai-agentchannels-admin}

{% include [ai.agentChannels.admin](../_roles/ai/agentChannels/admin.md) %}

#### ai.datasets.auditor {#ai-datasets-auditor}

{% include [ai-datasets-auditor](../_roles/ai/datasets/auditor.md) %}

#### ai.datasets.viewer {#ai-datasets-viewer}

{% include [ai-datasets-viewer](../_roles/ai/datasets/viewer.md) %}

#### ai.datasets.user {#ai-datasets-user}

{% include [ai-datasets-user](../_roles/ai/datasets/user.md) %}

#### ai.datasets.editor {#ai-datasets-editor}

{% include [ai-datasets-editor](../_roles/ai/datasets/editor.md) %}

#### ai.datasets.admin {#ai-datasets-admin}

{% include [ai-datasets-admin](../_roles/ai/datasets/admin.md) %}

#### ai.models.auditor {#ai-models-auditor}

{% include [ai-models-auditor](../_roles/ai/models/auditor.md) %}

#### ai.models.viewer {#ai-models-viewer}

{% include [ai-models-viewer](../_roles/ai/models/viewer.md) %}

#### ai.models.user {#ai-models-user}

{% include [ai-models-user](../_roles/ai/models/user.md) %}

#### ai.models.editor {#ai-models-editor}

{% include [ai-models-editor](../_roles/ai/models/editor.md) %}

#### ai.models.admin {#ai-models-admin}

{% include [ai-models-admin](../_roles/ai/models/admin.md) %}

#### ai.guardrails.auditor {#ai-guardrails-auditor}

{% include [ai.guardrails.auditor](../_roles/ai/guardrails/auditor.md) %}

#### ai.guardrails.viewer {#ai-guardrails-viewer}

{% include [ai.guardrails.viewer](../_roles/ai/guardrails/viewer.md) %}

#### ai.guardrails.user {#ai-guardrails-user}

{% include [ai.guardrails.user](../_roles/ai/guardrails/user.md) %}

#### ai.guardrails.editor {#ai-guardrails-editor}

{% include [ai.guardrails.editor](../_roles/ai/guardrails/editor.md) %}

#### ai.guardrails.admin {#ai-guardrails-admin}

{% include [ai.guardrails.admin](../_roles/ai/guardrails/admin.md) %}

#### serverless.mcpGateways.auditor {#serverless-mcpGateways-auditor}

{% include [serverless-mcpGateways-auditor](../_roles/serverless/mcpGateways/auditor.md) %}

#### serverless.mcpGateways.viewer {#serverless-mcpGateways-viewer}

{% include [serverless-mcpGateways-viewer](../_roles/serverless/mcpGateways/viewer.md) %}

#### serverless.mcpGateways.invoker {#serverless-mcpGateways-invoker}

{% include [serverless-mcpGateways-invoker](../_roles/serverless/mcpGateways/invoker.md) %}

#### serverless.mcpGateways.anonymousInvoker {#serverless-mcpGateways-anonymousInvoker}

{% include [serverless-mcpGateways-anonymousInvoker](../_roles/serverless/mcpGateways/anonymousInvoker.md) %}

#### serverless.mcpGateways.editor {#serverless-mcpGateways-editor}

{% include [serverless-mcpGateways-editor](../_roles/serverless/mcpGateways/editor.md) %}

#### serverless.mcpGateways.admin {#serverless-mcpGateways-admin}

{% include [serverless-mcpGateways-admin](../_roles/serverless/mcpGateways/admin.md) %}

#### serverless.workflows.auditor {#serverless-workflows-auditor}

{% include [serverless.workflows.auditor](../_roles/serverless/workflows/auditor.md) %}

#### serverless.workflows.viewer {#serverless-workflows-viewer}

{% include [serverless.workflows.viewer](../_roles/serverless/workflows/viewer.md) %}

#### serverless.workflows.executor {#serverless-workflows-executor}

{% include [serverless.workflows.executor](../_roles/serverless/workflows/executor.md) %}

#### serverless.workflows.editor {#serverless-workflows-editor}

{% include [serverless.workflows.editor](../_roles/serverless/workflows/editor.md) %}

#### serverless.workflows.admin {#serverless-workflows-admin}

{% include [serverless.workflows.admin](../_roles/serverless/workflows/admin.md) %}

#### ai.subscriptions.auditor {#ai-subscriptions-auditor}

{% include [ai.subscriptions.auditor](../_roles/ai/subscriptions/auditor.md) %}

#### ai.subscriptions.viewer {#ai-subscriptions-viewer}

{% include [ai.subscriptions.viewer](../_roles/ai/subscriptions/viewer.md) %}

#### ai.subscriptions.user {#ai-subscriptions-user}

{% include [ai.subscriptions.user](../_roles/ai/subscriptions/user.md) %}

#### ai.subscriptions.consumer {#ai-subscriptions-consumer}

{% include [ai.subscriptions.consumer](../_roles/ai/subscriptions/consumer.md) %}

#### ai.subscriptions.editor {#ai-subscriptions-editor}

{% include [ai.subscriptions.editor](../_roles/ai/subscriptions/editor.md) %}

#### ai.subscriptions.admin {#ai-subscriptions-admin}

{% include [ai.subscriptions.admin](../_roles/ai/subscriptions/admin.md) %}

#### ai.workRuntimes.auditor {#ai-workRuntimes-auditor}

{% include [ai.workRuntimes.auditor](../_roles/ai/workRuntimes/auditor.md) %}

#### ai.workRuntimes.viewer {#ai-workRuntimes-viewer}

{% include [ai.workRuntimes.viewer](../_roles/ai/workRuntimes/viewer.md) %}

#### ai.workRuntimes.user {#ai-workRuntimes-user}

{% include [ai.workRuntimes.user](../_roles/ai/workRuntimes/user.md) %}

#### ai.workRuntimes.editor {#ai-workRuntimes-editor}

{% include [ai.workRuntimes.editor](../_roles/ai/workRuntimes/editor.md) %}

#### ai.workRuntimes.admin {#ai-workRuntimes-admin}

{% include [ai.workRuntimes.admin](../_roles/ai/workRuntimes/admin.md) %}

#### ai.workProfiles.auditor {#ai-workProfiles-auditor}

{% include [ai.workProfiles.auditor](../_roles/ai/workProfiles/auditor.md) %}

#### ai.workProfiles.viewer {#ai-workProfiles-viewer}

{% include [ai.workProfiles.viewer](../_roles/ai/workProfiles/viewer.md) %}

#### ai.workProfiles.user {#ai-workProfiles-user}

{% include [ai.workProfiles.user](../_roles/ai/workProfiles/user.md) %}

#### ai.workProfiles.editor {#ai-workProfiles-editor}

{% include [ai.workProfiles.editor](../_roles/ai/workProfiles/editor.md) %}

#### ai.workProfiles.admin {#ai-workProfiles-admin}

{% include [ai.workProfiles.admin](../_roles/ai/workProfiles/admin.md) %}

#### search-api.webSearch.user {#search-api-webSearch-user}

{% include [search-api-webSearch-user](../_roles/search-api/webSearch/user.md) %}

Подробнее в [Управление доступом в {{ ai-studio-full-name }}]({{ link-docs-ai }}ai-studio/security/index).


## {{ api-gw-full-name }} {#api-gateway-roles}

#### api-gateway.auditor {#api-gateway-auditor}

{% include [api-gateway.auditor](../_roles/api-gateway/auditor.md) %}

#### api-gateway.viewer {#api-gateway-viewer}

{% include [api-gateway.viewer](../_roles/api-gateway/viewer.md) %}

#### api-gateway.editor {#api-gateway-editor}

{% include [api-gateway.editor](../_roles/api-gateway/editor.md) %}

#### api-gateway.websocketWriter {#api-gateway-websocketwriter}

{% include [api-gateway.websocketWriter](../_roles/api-gateway/websocketWriter.md) %}

#### api-gateway.websocketBroadcaster {#api-gateway-websocketBroadcaster}

{% include [api-gateway.websocketBroadcaster](../_roles/api-gateway/websocketBroadcaster.md) %}

#### api-gateway.admin {#api-gateway-admin}

{% include [api-gateway.admin](../_roles/api-gateway/admin.md) %}

Подробнее в [{#T}](../api-gateway/security/index.md).


## {{ alb-full-name }} {#alb-roles}

#### alb.auditor {#alb-auditor}

{% include [alb.auditor](../_roles/alb/auditor.md) %}

#### alb.viewer {#alb-viewer}

{% include [alb.viewer](../_roles/alb/viewer.md) %}

#### alb.user {#alb-user}

{% include [alb.user](../_roles/alb/user.md) %}

#### alb.editor {#alb-editor}

{% include [alb.editor](../_roles/alb/editor.md) %}

#### alb.admin {#alb-admin}

{% include [alb.admin](../_roles/alb/admin.md) %}

Подробнее в [{#T}](../application-load-balancer/security/index.md).


## {{ at-full-name }} {#at-roles}

#### audit-trails.auditor {#at-auditor}

{% include [audit-trails.auditor](../_roles/audit-trails/auditor.md) %}

#### audit-trails.viewer {#at-viewer}

{% include [audit-trails.viewer](../_roles/audit-trails/viewer.md) %}

#### audit-trails.editor {#at-editor}

{% include [audit-trails.editor](../_roles/audit-trails/editor.md) %}

#### audit-trails.admin {#at-admin}

{% include [audit-trails.admin](../_roles/audit-trails/admin.md) %}

Подробнее в [{#T}](../audit-trails/security/index.md).


## {{ baremetal-full-name }} {#baremetal-roles}

#### baremetal.auditor {#baremetal-auditor}

{% include [baremetal-auditor](../_roles/baremetal/auditor.md) %}

#### baremetal.viewer {#baremetal-viewer}

{% include [baremetal-viewer](../_roles/baremetal/viewer.md) %}

#### baremetal.user {#baremetal-user}

{% include [baremetal-user](../_roles/baremetal/user.md) %}

#### baremetal.operator {#baremetal-operator}

{% include [baremetal-operator](../_roles/baremetal/operator.md) %}

#### baremetal.editor {#baremetal-editor}

{% include [baremetal-editor](../_roles/baremetal/editor.md) %}

{% note info %}

Роль `baremetal.editor` включает разрешения роли [backup.user](../backup/security/index.md#backup-user), позволяющие подключать серверы к сервису [{{ backup-full-name }}](../backup/index.yaml), а также привязывать и отвязывать их от [политик резервного копирования](../backup/concepts/policy.md).

{% include [denyActivation-iam-policy-pre-notice](../_includes/backup/denyActivation-iam-policy-pre-notice.md) %}

{% endnote %}

#### baremetal.admin {#baremetal-admin}

{% include [baremetal-admin](../_roles/baremetal/admin.md) %}

{% note info %}

Роль `baremetal.admin` включает разрешения роли [backup.user](../backup/security/index.md#backup-user), позволяющие подключать серверы к сервису [{{ backup-full-name }}](../backup/index.yaml), а также привязывать и отвязывать их от [политик резервного копирования](../backup/concepts/policy.md).

{% include [denyActivation-iam-policy-pre-notice](../_includes/backup/denyActivation-iam-policy-pre-notice.md) %}

{% endnote %}

Подробнее в [{#T}](../baremetal/security/index.md).


## {{ certificate-manager-full-name }} {#certificate-manager-roles}

#### certificate-manager.auditor {#certificate-manager-auditor}

{% include [certificate-manager.auditor](../_roles/certificate-manager/auditor.md) %}

#### certificate-manager.viewer {#certificate-manager-viewer}

{% include [certificate-manager.viewer](../_roles/certificate-manager/viewer.md) %}

#### certificate-manager.editor {#certificate-manager-editor}

{% include [certificate-manager.editor](../_roles/certificate-manager/editor.md) %}

#### certificate-manager.admin {#certificate-manager-admin}

{% include [certificate-manager.admin](../_roles/certificate-manager/admin.md) %}

#### certificate-manager.certificates.downloader {#certificate-manager-certificates-downloader}

{% include [certificate-manager.certificates.downloader](../_roles/certificate-manager/certificates/downloader.md) %}

Подробнее в [{#T}](../certificate-manager/security/index.md).


## {{ cloud-apps-full-name }} {#cloud-apps-roles}

#### cloudapps.auditor {#cloudapps-auditor}

{% include [cloudapps.auditor](../_roles/cloudapps/auditor.md) %}

#### cloudapps.viewer {#cloudapps-viewer}

{% include [cloudapps.viewer](../_roles/cloudapps/viewer.md) %}

#### cloudapps.editor {#cloudapps-editor}

{% include [cloudapps.editor](../_roles/cloudapps/editor.md) %}

#### cloudapps.admin {#cloudapps-admin}

{% include [cloudapps.admin](../_roles/cloudapps/admin.md) %}

Подробнее в [{#T}](../cloud-apps/security/index.md).


## {{ backup-full-name }} {#backup-roles}

#### backup.auditor {#backup-auditor}

{% include [backup.auditor](../_roles/backup/auditor.md) %}

#### backup.viewer {#backup-viewer}

{% include [backup.viewer](../_roles/backup/viewer.md) %}

#### backup.user {#backup-user}

{% include [backup.user](../_roles/backup/user.md) %}

#### backup.editor {#backup-editor}

{% include [backup.editor](../_roles/backup/editor.md) %}

#### backup.admin {#backup-admin}

{% include [backup.admin](../_roles/backup/admin.md) %}

Подробнее в [{#T}](../backup/security/index.md).


## {{ billing-name }} {#billing-roles}

#### billing.accounts.member {#billing-accounts-member}

{% include [billing.accounts.member](../_roles/billing/accounts/member.md) %}

#### billing.accounts.owner {#billing-accounts-owner}

{% include [billing.accounts.owner](../_roles/billing/accounts/owner.md) %}

#### billing.accounts.viewer {#billing-accounts-viewer}

{% include [billing.accounts.viewer](../_roles/billing/accounts/viewer.md) %}

#### billing.accounts.accountant {#billing-accounts-accountant}

{% include [billing.accounts.accountant](../_roles/billing/accounts/accountant.md) %}

#### billing.accounts.editor {#billing-accounts-editor}

{% include [billing.accounts.editor](../_roles/billing/accounts/editor.md) %}

#### billing.accounts.admin {#billing-accounts-admin}

{% include [billing.accounts.admin](../_roles/billing/accounts/admin.md) %}

#### billing.accounts.varWithoutDiscounts {#billing-accounts-var-without-discounts}

{% include [billing.accounts.varwithoutdiscounts](../_roles/billing/accounts/varWithoutDiscounts.md) %}

#### billing.partners.editor {#billing-partners-editor}

{% include [billing.partners.editor](../_roles/billing/partners/editor.md) %}

Подробнее в [{#T}](../billing/security/index.md).


## {{ cdn-full-name }} {#cdn-roles}

#### cdn.viewer {#cdn-viewer}

{% include [cdn-viewer](../_roles/cdn/viewer.md) %}

#### cdn.editor {#cdn-editor}

{% include [cdn-editor](../_roles/cdn/editor.md) %}

#### cdn.admin {#cdn-admin}

{% include [cdn-admin](../_roles/cdn/admin.md) %}

Подробнее в [{#T}](../cdn/security/index.md).


## {{ ycdr-full-name }} {#ycdr-roles}

#### ycdr.admin {#ycdr-admin}

{% include [ycdr.admin](../_roles/ycdr/admin.md) %}


## {{ dns-full-name }} {#dns-roles}

#### dns.auditor {#dns-auditor}

{% include [roles-dns-auditor](../_roles/dns/auditor.md) %}

#### dns.viewer {#dns-viewer}

{% include [roles-dns-viewer](../_roles/dns/viewer.md) %}

#### dns.editor {#dns-editor}

{% include [roles-dns-editor](../_roles/dns/editor.md) %}

#### dns.firewallUser {#dns-firewallUser}

{% include [dns.firewallUser](../_roles/dns/firewallUser.md) %}

#### dns.firewallEditor {#dns-firewallEditor}

{% include [dns.firewallEditor](../_roles/dns/firewallEditor.md) %}

#### dns.admin {#dns-admin}

{% include [roles-dns-admin](../_roles/dns/admin.md) %}

Подробнее в [{#T}](../dns/security/index.md).


## {{ sf-full-name }} {#functions-roles}

#### functions.auditor {#functions-auditor}

{% include [functions.auditor](../_roles/functions/auditor.md) %}

#### functions.viewer {#functions-viewer}

{% include [functions.viewer](../_roles/functions/viewer.md) %}

#### functions.functionInvoker {#functions-functionInvoker}

{% include [functions.functionInvoker](../_roles/functions/functionInvoker.md) %}

#### functions.editor {#functions-editor}

{% include [functions.editor](../_roles/functions/editor.md) %}

#### functions.mdbProxiesUser {#functions-mdbProxiesUser}

{% include [functions.mdbProxiesUser](../_roles/functions/mdbProxiesUser.md) %}

#### functions.admin {#functions-admin}

{% include [functions.admin](../_roles/functions/admin.md) %}

Подробнее в [{#T}](../functions/security/index.md).


## {{ interconnect-full-name }} {#interconnect-roles}

#### cic.auditor {#cic-auditor}

{% include [cic.auditor](../_roles/cic/auditor.md) %}

#### cic.viewer {#cic-viewer}

{% include [cic.viewer](../_roles/cic/viewer.md) %}

#### cic.user {#cic-user}

{% include [cic.user](../_roles/cic/user.md) %}

#### cic.editor {#cic-editor}

{% include [cic.editor](../_roles/cic/editor.md) %}

#### cic.admin {#cic-admin}

{% include [cic.admin](../_roles/cic/admin.md) %}

#### cic.secretViewer {#cic-secretviewer}

{% include [cic.secretViewer](../_roles/cic/secretViewer.md) %}

#### cic.secretEditor {#cic-secreteditor}

{% include [cic.secretEditor](../_roles/cic/secretEditor.md) %}

Подробнее в [{#T}](../interconnect/security/index.md).


## {{ marketplace-full-name }} {#marketplace-roles}

### Роли партнера {#marketplace-partner-roles}

#### marketplace.meteringAgent {#marketplace-meteringagent}

{% include [marketplace.meteringAgent](../_roles/marketplace/meteringAgent.md) %}

#### license-manager.saasSubscriptionSupervisor {#license-manager-saasSubscriptionSupervisor}

{% include [license-manager.saasSubscriptionSupervisor](../_roles/license-manager/saasSubscriptionSupervisor.md) %}

#### marketplace.productInstances.saasSupervisor {#marketplace-productInstances-saasSupervisor}

{% include [marketplace.productInstances.saasSupervisor](../_roles/marketplace/productInstances/saasSupervisor.md) %}

#### marketplace.product.creator {#marketplace-product-creator}

{% include [marketplace.product.creator](../_roles/marketplace/product/creator.md) %}

#### marketplace.product.admin {#marketplace-product-admin}

{% include [marketplace.product.admin](../_roles/marketplace/product/admin.md) %}

#### marketplace.publishers.reportViewer {#marketplace-publishers-reportViewer}

{% include [marketplace.publishers.reportViewer](../_roles/marketplace/publishers/reportViewer.md) %}

#### marketplace.publishers.viewer {#marketplace-publishers-viewer}

{% include [marketplace.publishers.viewer](../_roles/marketplace/publishers/viewer.md) %}

#### marketplace.publishers.editor {#marketplace-publishers-editor}

{% include [marketplace.publishers.editor](../_roles/marketplace/publishers/editor.md) %}

#### marketplace.publishers.admin {#marketplace-publishers-admin}

{% include [marketplace.publishers.admin](../_roles/marketplace/publishers/admin.md) %}

#### marketplace.publishers.owner {#marketplace-publishers-owner}

{% include [marketplace.publishers.owner](../_roles/marketplace/publishers/owner.md) %}

#### marketplace.publishers.member {#marketplace-publishers-member}

{% include [marketplace.publishers.member](../_roles/marketplace/publishers/member.md) %}

Подробнее в [{#T}](../marketplace/security/partners.md).


### Роли пользователя {#marketplace-user-roles}

#### license-manager.auditor {#license-manager-auditor}

{% include [license-manager.auditor](../_roles/license-manager/auditor.md) %}

#### license-manager.viewer {#license-manager-viewer}

{% include [license-manager.viewer](../_roles/license-manager/viewer.md) %}

#### license-manager.user {#license-manager-user}

{% include [license-manager.user](../_roles/license-manager/user.md) %}

#### license-manager.subscriptionAgent {#license-manager-subscriptionAgent}

{% include [license-manager.subscriptionAgent](../_roles/license-manager/subscriptionAgent.md) %}

#### marketplace.productInstances.auditor {#marketplace-productInstances-auditor}

{% include [marketplace.productInstances.auditor](../_roles/marketplace/productInstances/auditor.md) %}

#### marketplace.productInstances.viewer {#marketplace-productInstances-viewer}

{% include [marketplace.productInstances.viewer](../_roles/marketplace/productInstances/viewer.md) %}

#### marketplace.productInstances.user {#marketplace-productInstances-user}

{% include [marketplace.productInstances.user](../_roles/marketplace/productInstances/user.md) %}

#### marketplace.productInstances.editor {#marketplace-productInstances-editor}

{% include [marketplace.productInstances.editor](../_roles/marketplace/productInstances/editor.md) %}

#### marketplace.productInstances.admin {#marketplace-productInstances-admin}

{% include [marketplace.productInstances.admin](../_roles/marketplace/productInstances/admin.md) %}

Подробнее в [{#T}](../marketplace/security/index.md).


## {{ cns-full-name }} {#cns-roles}

#### notifications.auditor {#notifications-auditor}

{% include [notifications.auditor](../_roles/notifications/auditor.md) %}

#### notifications.viewer {#notifications-viewer}

{% include [notifications.viewer](../_roles/notifications/viewer.md) %}

#### notifications.publisher {#notifications-publisher}

{% include [notifications.publisher](../_roles/notifications/publisher.md) %}

#### notifications.editor {#notifications-editor}

{% include [notifications.editor](../_roles/notifications/editor.md) %}

#### notifications.admin {#notifications-admin}

{% include [notifications.admin](../_roles/notifications/admin.md) %}

Подробнее в [{#T}](../notifications/security/index.md).


## {{ postbox-full-name }} {#postbox-roles}

#### postbox.sender {#postbox-sender}

{% include [postbox.sender](../_roles/postbox/sender.md) %}

#### postbox.auditor {#postbox-auditor}

{% include [postbox.auditor](../_roles/postbox/auditor.md) %}

#### postbox.viewer {#postbox-viewer}

{% include [postbox.viewer](../_roles/postbox/viewer.md) %}

#### postbox.editor {#postbox-editor}

{% include [postbox.editor](../_roles/postbox/editor.md) %}

#### postbox.messages.reader {#postbox-messages-reader}

{% include [postbox.messages.reader](../_roles/postbox/messages/reader.md) %}

#### postbox.statistics.reader {#postbox-statistics-reader}

{% include [postbox.statistics.reader](../_roles/postbox/statistics/reader.md) %}

#### postbox.suppressedDestinations.moderator {#postbox-suppressedDestinations-moderator}

{% include [postbox.suppressedDestinations.moderator](../_roles/postbox/suppressedDestinations/moderator.md) %}

#### postbox.admin {#postbox-admin}

{% include [postbox.admin](../_roles/postbox/admin.md) %}

Подробнее в [{#T}](../postbox/security/index.md).


## {{ cloud-registry-full-name }} {#cloud-registry-roles}

#### cloud-registry.auditor {#cloud-registry-auditor}

{% include [cloud-registry-auditor](../_roles/cloud-registry/auditor.md) %}

#### cloud-registry.viewer {#cloud-registry-viewer}

{% include [cloud-registry-viewer](../_roles/cloud-registry/viewer.md) %}

#### cloud-registry.editor {#cloud-registry-editor}

{% include [cloud-registry-editor](../_roles/cloud-registry/editor.md) %}

#### cloud-registry.admin {#cloud-registry-admin}

{% include [cloud-registry-admin](../_roles/cloud-registry/admin.md) %}

#### cloud-registry.artifacts.puller {#cloud-registry-artifacts-puller}

{% include [cloud-registry-artifacts-puller](../_roles/cloud-registry/artifacts/puller.md) %}

#### cloud-registry.artifacts.pusher {#cloud-registry-artifacts-pusher}

{% include [cloud-registry-artifacts-pusher](../_roles/cloud-registry/artifacts/pusher.md) %}

#### cloud-registry.artifacts.scanner {#cloud-registry-artifacts-scanner}

{% include [cloud-registry-artifacts-scanner](../_roles/cloud-registry/artifacts/scanner.md) %}

#### cloud-registry.registries.migrationViewer {#cloud-registry-registries-migrationViewer}

{% include [cloud-registry-registries-migrationViewer](../_roles/cloud-registry/registries/migrationViewer.md) %}

#### cloud-registry.registries.migrationRunner {#cloud-registry-registries-migrationRunner}

{% include [cloud-registry-registries-migrationRunner](../_roles/cloud-registry/registries/migrationRunner.md) %}

Подробнее в [{#T}](../cloud-registry/security/index.md).


## {{ cr-full-name }} {#cloudrouter-roles}

#### cloud-router.auditor {#cloudrouter-auditor}

{% include [cloud-router.auditor](../_roles/cloud-router/auditor.md) %}

#### cloud-router.viewer {#cloudrouter-viewer}

{% include [cloud-router.viewer](../_roles/cloud-router/viewer.md) %}

#### cloud-router.prefixEditor {#cloudrouter-prefixEditor}

{% include [cloud-router.prefixEditor](../_roles/cloud-router/prefixEditor.md) %}

#### cloud-router.policyEditor {#cloudrouter-policyEditor}

{% include [cloud-router.policyEditor](../_roles/cloud-router/policyEditor.md) %}

#### cloud-router.editor {#cloudrouter-editor}

{% include [cloud-router.editor](../_roles/cloud-router/editor.md) %}

#### cloud-router.admin {#cloudrouter-admin}

{% include [cloud-router.admin](../_roles/cloud-router/admin.md) %}

Подробнее в [{#T}](../cloud-router/security/index.md).


## {{ video-full-name }} {#video-roles}

#### video.auditor {#video-auditor}

{% include [video.auditor](../_roles/video/auditor.md) %}

#### video.viewer {#video-viewer}

{% include [video.viewer](../_roles/video/viewer.md) %}

#### video.editor {#video-editor}

{% include [video.editor](../_roles/video/editor.md) %}

#### video.admin {#video-admin}

{% include [video.admin](../_roles/video/admin.md) %}


## {{ compute-full-name }} {#compute-roles}

#### compute.auditor {#compute-auditor}

{% include [compute.auditor](../_roles/compute/auditor.md) %}

#### compute.viewer {#compute-viewer}

{% include [compute.viewer](../_roles/compute/viewer.md) %}

#### compute.editor {#compute-editor}

{% include [compute.editor](../_roles/compute/editor.md) %}

{% note info %}

Роль `compute.editor` включает разрешения роли [backup.user](../backup/security/index.md#backup-user), позволяющие подключать виртуальные машины к сервису [{{ backup-full-name }}](../backup/index.yaml), а также привязывать и отвязывать их от [политик резервного копирования](../backup/concepts/policy.md).

{% include [denyActivation-iam-policy-pre-notice](../_includes/backup/denyActivation-iam-policy-pre-notice.md) %}

{% endnote %}

#### compute.admin {#compute-admin}

{% include [compute.admin](../_roles/compute/admin.md) %}

{% note info %}

Роль `compute.admin` включает разрешения роли [backup.user](../backup/security/index.md#backup-user), позволяющие подключать виртуальные машины к сервису [{{ backup-full-name }}](../backup/index.yaml), а также привязывать и отвязывать их от [политик резервного копирования](../backup/concepts/policy.md).

{% include [denyActivation-iam-policy-pre-notice](../_includes/backup/denyActivation-iam-policy-pre-notice.md) %}

{% endnote %}

#### compute.osLogin {#compute-oslogin}

{% include [compute.oslogin](../_roles/compute/osLogin.md) %}

#### compute.osAdminLogin {#compute-osadminlogin}

{% include [compute.osadminlogin](../_roles/compute/osAdminLogin.md) %}

#### compute.disks.user {#compute-disks-user}

{% include [compute.disks.user](../_roles/compute/disks/user.md) %}

#### compute.images.user {#compute-images-user}

{% include [compute.images.user](../_roles/compute/images/user.md) %}

#### compute.operator {#compute-operator}

{% include [compute.operator](../_roles/compute/operator.md) %}

#### compute.snapshotSchedules.viewer {#compute-snapshotSchedules-viewer}

{% include [compute.snapshotSchedules.viewer](../_roles/compute/snapshotSchedules/viewer.md) %}

#### compute.snapshotSchedules.editor {#compute-snapshotSchedules-editor}

{% include [compute.snapshotSchedules.editor](../_roles/compute/snapshotSchedules/editor.md) %}

Подробнее в [{#T}](../compute/security/index.md).


## {{ connection-manager-full-name }} {#connection-manager-roles}

#### connection-manager.auditor {#connection-manager-auditor}

{% include [connection-manager.auditor](../_roles/connection-manager/auditor.md) %}

#### connection-manager.viewer {#connection-manager-viewer}

{% include [connection-manager.viewer](../_roles/connection-manager/viewer.md) %}

#### connection-manager.editor {#connection-manager-editor}

{% include [connection-manager.editor](../_roles/connection-manager/editor.md) %}

#### connection-manager.admin {#connection-manager-admin}

{% include [connection-manager.admin](../_roles/connection-manager/admin.md) %}

Подробнее в [Управление доступом в {{ connection-manager-name }}](../metadata-hub/security/index.md).


## {{ container-registry-full-name }} {#cr-roles}

#### container-registry.registries.forceDeleter {#container-registry-registries-forceDeleter}

{% include [container-registry.registries.forceDeleter](../_roles/container-registry/registries/forceDeleter.md) %}

#### container-registry.viewer {#container-registry.viewer}

{% include [container-registry.viewer](../_roles/container-registry/viewer.md) %}

#### container-registry.editor {#container-registry.editor}

{% include [container-registry.editor](../_roles/container-registry/editor.md) %}

#### container-registry.admin {#container-registry.admin}

{% include [container-registry.admin](../_roles/container-registry/admin.md) %}

#### container-registry.images.pusher {#container-registry-images-pusher}

{% include [container-registry.images.pusher](../_roles/container-registry/images/pusher.md) %}

#### container-registry.images.puller {#container-registry-images-puller}

{% include [container-registry.images.puller](../_roles/container-registry/images/puller.md) %}

#### container-registry.images.scanner {#container-registry-images-scanner}

{% include [container-registry.images.scanner](../_roles/container-registry/images/scanner.md) %}

Подробнее в [{#T}](../container-registry/security/index.md).


## {{ data-catalog-full-name }} {#data-catalog-roles}

#### data-catalog.auditor {#data-catalog-auditor}

{% include [data-catalog.auditor](../_roles/data-catalog/auditor.md) %}

#### data-catalog.viewer {#data-catalog-viewer}

{% include [data-catalog.viewer](../_roles/data-catalog/viewer.md) %}

#### data-catalog.editor {#data-catalog-editor}

{% include [data-catalog.editor](../_roles/data-catalog/editor.md) %}

#### data-catalog.admin {#data-catalog-admin}

{% include [data-catalog.admin](../_roles/data-catalog/admin.md) %}

#### data-catalog.dataSteward {#data-catalog-dataSteward}

{% include [data-catalog.dataSteward](../_roles/data-catalog/dataSteward.md) %}

#### data-catalog.dataConsumer {#data-catalog-dataConsumer}

{% include [data-catalog.dataConsumer](../_roles/data-catalog/dataConsumer.md) %}

#### data-catalog.user {#data-catalog-user}

{% include [data-catalog.user](../_roles/data-catalog/user.md) %}

#### data-catalog.catalogs.auditor {#data-catalog-catalogs-auditor}

{% include [data-catalog.catalogs.auditor](../_roles/data-catalog/catalogs/auditor.md) %}

#### data-catalog.catalogs.viewer {#data-catalog-catalogs-viewer}

{% include [data-catalog.catalogs.viewer](../_roles/data-catalog/catalogs/viewer.md) %}

#### data-catalog.catalogs.editor {#data-catalog-catalogs-editor}

{% include [data-catalog.catalogs.editor](../_roles/data-catalog/catalogs/editor.md) %}

#### data-catalog.catalogs.admin {#data-catalog-catalogs-admin}

{% include [data-catalog.catalogs.admin](../_roles/data-catalog/catalogs/admin.md) %}

#### data-catalog.assets.auditor {#data-catalog-assets-auditor}

{% include [data-catalog.assets.auditor](../_roles/data-catalog/assets/auditor.md) %}

#### data-catalog.assets.viewer {#data-catalog-assets-viewer}

{% include [data-catalog.assets.viewer](../_roles/data-catalog/catalogs/viewer.md) %}

#### data-catalog.assets.editor {#data-catalog-assets-editor}

{% include [data-catalog.assets.editor](../_roles/data-catalog/assets/editor.md) %}

#### data-catalog.assets.admin {#data-catalog-assets-admin}

{% include [data-catalog.assets.admin](../_roles/data-catalog/catalogs/admin.md) %}

#### data-catalog.classifications.auditor {#data-catalog-classifications-auditor}

{% include [data-catalog.classifications.auditor](../_roles/data-catalog/classifications/auditor.md) %}

#### data-catalog.classifications.viewer {#data-catalog-classifications-viewer}

{% include [data-catalog.classifications.viewer](../_roles/data-catalog/classifications/viewer.md) %}

#### data-catalog.classifications.editor {#data-catalog-classifications-editor}

{% include [data-catalog.classifications.editor](../_roles/data-catalog/classifications/editor.md) %}

#### data-catalog.classifications.admin {#data-catalog-classifications-admin}

{% include [data-catalog.classifications.admin](../_roles/data-catalog/classifications/admin.md) %}

#### data-catalog.classificationsTags.auditor {#data-catalog-classificationTags-auditor}

{% include [data-catalog.classificationTags.auditor](../_roles/data-catalog/classificationTags/auditor.md) %}

#### data-catalog.classificationsTags.viewer {#data-catalog-classificationTags-viewer}

{% include [data-catalog.classificationTags.viewer](../_roles/data-catalog/classificationTags/viewer.md) %}

#### data-catalog.classificationsTags.user {#data-catalog-classificationTags-user}

{% include [data-catalog.classificationTags.user](../_roles/data-catalog/classificationTags/user.md) %}

#### data-catalog.classificationsTags.editor {#data-catalog-classificationTags-editor}

{% include [data-catalog.classificationTags.editor](../_roles/data-catalog/classificationTags/editor.md) %}

#### data-catalog.classificationsTags.admin {#data-catalog-classificationTags-admin}

{% include [data-catalog.classificationTags.admin](../_roles/data-catalog/classificationTags/admin.md) %}

#### data-catalog.domains.auditor {#data-catalog-domains-auditor}

{% include [data-catalog.domains.auditor](../_roles/data-catalog/domains/auditor.md) %}

#### data-catalog.domains.viewer {#data-catalog-domains-viewer}

{% include [data-catalog.domains.viewer](../_roles/data-catalog/domains/viewer.md) %}

#### data-catalog.domains.user {#data-catalog-domains-user}

{% include [data-catalog.domains.user](../_roles/data-catalog/domains/user.md) %}

#### data-catalog.domains.editor {#data-catalog-domains-editor}

{% include [data-catalog.domains.editor](../_roles/data-catalog/domains/editor.md) %}

#### data-catalog.domains.admin {#data-catalog-domains-admin}

{% include [data-catalog.domains.admin](../_roles/data-catalog/domains/admin.md) %}

#### data-catalog.glossaries.auditor {#data-catalog-glossaries-auditor}

{% include [data-catalog.glossaries.auditor](../_roles/data-catalog/glossaries/auditor.md) %}

#### data-catalog.glossaries.viewer {#data-catalog-glossaries-viewer}

{% include [data-catalog.glossaries.viewer](../_roles/data-catalog/glossaries/viewer.md) %}

#### data-catalog.glossaries.editor {#data-catalog-glossaries-editor}

{% include [data-catalog.glossaries.editor](../_roles/data-catalog/glossaries/editor.md) %}

#### data-catalog.glossaries.admin {#data-catalog-glossaries-admin}

{% include [data-catalog.glossaries.admin](../_roles/data-catalog/glossaries/admin.md) %}

#### data-catalog.glossaryTerms.auditor {#data-catalog-glossaryTerms-auditor}

{% include [data-catalog.glossaryTerms.auditor](../_roles/data-catalog/glossaryTerms/auditor.md) %}

#### data-catalog.glossaryTerms.viewer {#data-catalog-glossaryTerms-viewer}

{% include [data-catalog.glossaryTerms.viewer](../_roles/data-catalog/glossaryTerms/viewer.md) %}

#### data-catalog.glossaryTerms.user {#data-catalog-glossaryTerms-user}

{% include [data-catalog.glossaryTerms.user](../_roles/data-catalog/glossaryTerms/user.md) %}

#### data-catalog.glossaryTerms.editor {#data-catalog-glossaryTerms-editor}

{% include [data-catalog.glossaryTerms.editor](../_roles/data-catalog/glossaryTerms/editor.md) %}

#### data-catalog.glossaryTerms.admin {#data-catalog-glossaryTerms-admin}

{% include [data-catalog.glossaryTerms.admin](../_roles/data-catalog/glossaryTerms/admin.md) %}

#### data-catalog.ingestions.auditor {#data-catalog-ingestions-auditor}

{% include [data-catalog.ingestions.auditor](../_roles/data-catalog/ingestions/auditor.md) %}

#### data-catalog.ingestions.viewer {#data-catalog-ingestions-viewer}

{% include [data-catalog.ingestions.viewer](../_roles/data-catalog/ingestions/viewer.md) %}

#### data-catalog.ingestions.editor {#data-catalog-ingestions-editor}

{% include [data-catalog.ingestions.editor](../_roles/data-catalog/ingestions/editor.md) %}

#### data-catalog.ingestions.admin {#data-catalog-ingestions-admin}

{% include [data-catalog.ingestions.admin](../_roles/data-catalog/ingestions/admin.md) %}

#### data-catalog.ingestionSources.auditor {#data-catalog-ingestionSources-auditor}

{% include [data-catalog.ingestionSources.auditor](../_roles/data-catalog/ingestionSources/auditor.md) %}

#### data-catalog.ingestionSources.viewer {#data-catalog-ingestionSources-viewer}

{% include [data-catalog.ingestionSources.viewer](../_roles/data-catalog/ingestionSources/viewer.md) %}

#### data-catalog.ingestionSources.editor {#data-catalog-ingestionSources-editor}

{% include [data-catalog.ingestionSources.editor](../_roles/data-catalog/ingestionSources/editor.md) %}

#### data-catalog.ingestionSources.admin {#data-catalog-ingestionSources-admin}

{% include [data-catalog.ingestionSources.admin](../_roles/data-catalog/ingestionSources/admin.md) %}

#### data-catalog.lineages.auditor {#data-catalog-lineages-auditor}

{% include [data-catalog.lineages.auditor](../_roles/data-catalog/lineages/auditor.md) %}

#### data-catalog.lineages.viewer {#data-catalog-lineages-viewer}

{% include [data-catalog.lineages.viewer](../_roles/data-catalog/lineages/viewer.md) %}

#### data-catalog.lineages.editor {#data-catalog-lineages-editor}

{% include [data-catalog.lineages.editor](../_roles/data-catalog/lineages/editor.md) %}

#### data-catalog.lineages.admin {#data-catalog-lineages-admin}

{% include [data-catalog.lineages.admin](../_roles/data-catalog/lineages/admin.md) %}

Подробнее в [{#T}](../metadata-hub/security/data-catalog-roles.md).


## {{ datalens-full-name }} {#datalens-roles}

#### datalens.workbooks.limitedViewer {#datalens-workbooks-limitedViewer}

{% include [datalens.workbooks.limitedViewer](../_roles/datalens/workbooks/limitedViewer.md) %}

#### datalens.workbooks.viewer {#datalens-workbooks-viewer}

{% include [datalens.workbooks.viewer](../_roles/datalens/workbooks/viewer.md) %}

#### datalens.workbooks.editor {#datalens-workbooks-editor}

{% include [datalens.workbooks.editor](../_roles/datalens/workbooks/editor.md) %}

#### datalens.workbooks.admin {#datalens-workbooks-admin}

{% include [datalens.workbooks.admin](../_roles/datalens/workbooks/admin.md) %}

#### datalens.collections.visitor {#datalens-collections-visitor}

{% include [datalens.collections.visitor](../_roles/datalens/collections/visitor.md) %}

#### datalens.collections.limitedViewer {#datalens-collections-limitedViewer}

{% include [datalens.collections.limitedViewer](../_roles/datalens/collections/limitedViewer.md) %}

#### datalens.collections.viewer {#datalens-collections-viewer}

{% include [datalens.collections.viewer](../_roles/datalens/collections/viewer.md) %}

#### datalens.collections.limitedEntryBindingCreator {#datalens-collections-limitedEntryBindingCreator}

{% include [datalens.collections.limitedEntryBindingCreator](../_roles/datalens/collections/limitedEntryBindingCreator.md) %}

#### datalens.collections.entryBindingCreator {#datalens-collections-entryBindingCreator}

{% include [datalens.collections.entryBindingCreator](../_roles/datalens/collections/entryBindingCreator.md) %}

#### datalens.collections.creator {#datalens-collections-creator}

{% include [datalens.collections.creator](../_roles/datalens/collections/creator.md) %}

#### datalens.collections.editor {#datalens-collections-editor}

{% include [datalens.collections.editor](../_roles/datalens/collections/editor.md) %}

#### datalens.collections.admin {#datalens-collections-admin}

{% include [datalens.collections.admin](../_roles/datalens/collections/admin.md) %}

#### datalens.visitor {#datalens-visitor}

{% include [datalens-visitor](../_roles/datalens/visitor.md) %}

#### datalens.creator {#datalens-creator}

{% include [datalens-creator](../_roles/datalens/creator.md) %}

#### datalens.admin {#datalens-admin}

{% include [datalens-admin](../_roles/datalens/admin.md) %}

#### datalens.instances.user {#datalens-instances-user}

{% include [datalens-instances-user](../_roles/datalens/instances/user.md) %}

#### datalens.instances.admin {#datalens-instances-admin}

{% include [datalens-instances-admin](../_roles/datalens/instances/admin.md) %}

#### datalens.metaReader {#datalens-metaReader}

{% include [datalens-metaReader](../_roles/datalens/metaReader.md) %}

Подробнее в [{#T}](../datalens/security/roles.md).


## {{ dataproc-full-name }} {#dataproc-roles}

#### dataproc.agent {#dataproc-agent}

{% include [dataproc.agent](../_roles/data-processing/agent.md) %}

#### dataproc.auditor {#dataproc-auditor}

{% include [dataproc.auditor](../_roles/data-processing/auditor.md) %}

#### dataproc.viewer {#dataproc-viewer}

{% include [dataproc.viewer](../_roles/data-processing/viewer.md) %}

#### dataproc.user {#dataproc-user}

{% include [dataproc.user](../_roles/data-processing/user.md) %}

#### dataproc.provisioner {#dataproc-provisioner}

{% include [dataproc.provisioner](../_roles/data-processing/provisioner.md) %}

#### dataproc.editor {#dataproc-editor}

{% include [dataproc.editor](../_roles/data-processing/editor.md) %}

#### dataproc.admin {#dataproc-admin}

{% include [dataproc.admin](../_roles/data-processing/admin.md) %}

Подробнее в [{#T}](../data-proc/security/index.md).


## {{ ml-platform-full-name }} {#datasphere-roles}

#### datasphere.community-projects.viewer {#datasphere-communityprojects-viewer}

{% include [datasphere.community-projects.viewer](../_roles/datasphere/community-projects/viewer.md) %}

#### datasphere.community-projects.developer {#datasphere-communityprojects-developer}

{% include [datasphere.community-projects.developer](../_roles/datasphere/community-projects/developer.md) %}

#### datasphere.community-projects.editor {#datasphere-communityprojects-editor}

{% include [datasphere.community-projects.editor](../_roles/datasphere/community-projects/editor.md) %}

#### datasphere.community-projects.admin {#datasphere-communityprojects-admin}

{% include [datasphere.community-projects.admin](../_roles/datasphere/community-projects/admin.md) %}

#### datasphere.communities.viewer {#datasphere-communities-viewer}

{% include [datasphere.communities.viewer](../_roles/datasphere/communities/viewer.md) %}

#### datasphere.communities.developer {#datasphere-communities-developer}

{% include [datasphere.communities.developer](../_roles/datasphere/communities/developer.md) %}

#### datasphere.communities.editor {#datasphere-communities-editor}

{% include [datasphere.communities.editor](../_roles/datasphere/communities/editor.md) %}

#### datasphere.communities.admin {#datasphere-communities-admin}

{% include [datasphere.communities.admin](../_roles/datasphere/communities/admin.md) %}

Подробнее в [{#T}](../datasphere/security/index.md).


## {{ yds-full-name }} {#yds-roles}

#### yds.auditor {#yds-auditor}

{% include [yds.auditor](../_roles/yds/auditor.md) %}

#### yds.viewer {#yds-viewer}

{% include [yds.viewer](../_roles/yds/viewer.md) %}

#### yds.writer {#yds-writer}

{% include [yds.writer](../_roles/yds/writer.md) %}

#### yds.editor {#yds-editor}

{% include [yds.editor](../_roles/yds/editor.md) %}

#### yds.admin {#yds-admin}

{% include [yds.admin](../_roles/yds/admin.md) %}

Подробнее в [{#T}](../data-streams/security/index.md).


## {{ data-transfer-full-name }} {#data-transfer-roles}

#### data-transfer.auditor {#data-transfer-auditor}

{% include [data-transfer.auditor](../_roles/data-transfer/auditor.md) %}

#### data-transfer.viewer {#data-transfer-viewer}

{% include [data-transfer.viewer](../_roles/data-transfer/viewer.md) %}

#### data-transfer.privateAdmin {#data-transfer-privateadmin}

{% include [data-transfer.privateadmin](../_roles/data-transfer/privateAdmin.md) %}

#### data-transfer.admin {#data-transfer-admin}

{% include [data-transfer.admin](../_roles/data-transfer/admin.md) %}

Подробнее в [{#T}](../data-transfer/security/index.md).


## {{ iam-full-name }} {#iam-roles}

#### iam.serviceAccounts.user {#iam-serviceAccounts-user}

{% include [iam.serviceAccounts.user](../_roles/iam/serviceAccounts/user.md) %}

#### iam.serviceAccounts.operator {#iam-serviceAccounts-operator}

{% include [iam.serviceAccounts.operator](../_roles/iam/serviceAccounts/operator.md) %}

#### iam.serviceAccounts.admin {#iam-serviceAccounts-admin}

{% include [iam.serviceAccounts.admin](../_roles/iam/serviceAccounts/admin.md) %}

#### iam.serviceAccounts.ephemeralAccessKeyAdmin {#iam-serviceAccounts-ephemeralAccessKeyAdmin}

{% include [iam.serviceAccounts.ephemeralAccessKeyAdmin](../_roles/iam/serviceAccounts/ephemeralAccessKeyAdmin.md) %}

#### iam.serviceAccounts.accessKeyAdmin {#iam-serviceAccounts-accessKeyAdmin}

{% include [iam.serviceAccounts.accessKeyAdmin](../_roles/iam/serviceAccounts/accessKeyAdmin.md) %}

#### iam.serviceAccounts.apiKeyAdmin {#iam-serviceAccounts-apiKeyAdmin}

{% include [iam.serviceAccounts.apiKeyAdmin](../_roles/iam/serviceAccounts/apiKeyAdmin.md) %}

#### iam.serviceAccounts.authorizedKeyAdmin {#iam-serviceAccounts-authorizedKeyAdmin}

{% include [iam.serviceAccounts.authorizedKeyAdmin](../_roles/iam/serviceAccounts/authorizedKeyAdmin.md) %}

#### iam.serviceAccounts.keyAdmin {#iam-serviceAccounts-keyAdmin}

{% include [iam.serviceAccounts.keyAdmin](../_roles/iam/serviceAccounts/keyAdmin.md) %}

#### iam.serviceAccounts.tokenCreator {#iam-serviceAccounts-tokenCreator}

{% include [iam.serviceAccounts.tokenCreator](../_roles/iam/serviceAccounts/tokenCreator.md) %}

#### iam.serviceAccounts.federatedCredentialViewer {#iam-serviceAccounts-federatedCredentialViewer}

{% include [iam.serviceAccounts.federatedCredentialViewer](../_roles/iam/serviceAccounts/federatedCredentialViewer.md) %}

#### iam.serviceAccounts.federatedCredentialEditor {#iam-serviceAccounts-federatedCredentialEditor}

{% include [iam.serviceAccounts.federatedCredentialEditor](../_roles/iam/serviceAccounts/federatedCredentialEditor.md) %}

#### iam.workloadIdentityFederations.auditor {#iam-workloadIdentityFederations-auditor}

{% include [iam.workloadIdentityFederations.auditor](../_roles/iam/workloadIdentityFederations/auditor.md) %}

#### iam.workloadIdentityFederations.viewer {#iam-workloadIdentityFederations-viewer}

{% include [iam.workloadIdentityFederations.viewer](../_roles/iam/workloadIdentityFederations/viewer.md) %}

#### iam.workloadIdentityFederations.user {#iam-workloadIdentityFederations-user}

{% include [iam.workloadIdentityFederations.user](../_roles/iam/workloadIdentityFederations/user.md) %}

#### iam.workloadIdentityFederations.editor {#iam-workloadIdentityFederations-editor}

{% include [iam.workloadIdentityFederations.editor](../_roles/iam/workloadIdentityFederations/editor.md) %}

#### iam.workloadIdentityFederations.admin {#iam-workloadIdentityFederations-admin}

{% include [iam.workloadIdentityFederations.admin](../_roles/iam/workloadIdentityFederations/admin.md) %}

#### iam.userAccounts.refreshTokenViewer {#iam-userAccounts-refreshTokenViewer}

{% include [iam.userAccounts.refreshTokenViewer](../_roles/iam/userAccounts/refreshTokenViewer.md) %}

#### iam.userAccounts.refreshTokenRevoker {#iam-userAccounts-refreshTokenRevoker}

{% include [iam.userAccounts.refreshTokenRevoker](../_roles/iam/userAccounts/refreshTokenRevoker.md) %}

#### iam.auditor {#iam-auditor}

{% include [iam.auditor](../_roles/iam/auditor.md) %}

#### iam.viewer {#iam-viewer}

{% include [iam.viewer](../_roles/iam/viewer.md) %}

#### iam.editor {#iam-editor}

{% include [iam.editor](../_roles/iam/editor.md) %}

#### iam.admin {#iam-admin}

{% include [iam.admin](../_roles/iam/admin.md) %}

Подробнее в [{#T}](../iam/security/index.md).


## {{ org-full-name }} {#organization-roles}

#### organization-manager.auditor {#organization-manager-auditor}

{% include [organizationmanager-auditor](../_roles/organization-manager/auditor.md) %}

#### organization-manager.viewer {#organization-manager-viewer}

{% include [organizationmanager-viewer](../_roles/organization-manager/viewer.md) %}

#### organization-manager.editor {#organization-manager-editor}

{% include [organizationmanager-editor](../_roles/organization-manager/editor.md) %}

#### organization-manager.admin {#organization-manager-admin}

{% include [organizationmanager-admin](../_roles/organization-manager/admin.md) %}

#### organization-manager.organizations.owner {#organization-manager-organizations-owner}

{% include [organizationmanager-organizations-owner](../_roles/organization-manager/organizations/owner.md) %}

#### organization-manager.federations.extGroupsViewer {#organization-manager-federations-extGroupsViewer}

{% include [organization-manager.federations.extGroupsViewer](../_roles/organization-manager/federations/extGroupsViewer.md) %}

#### organization-manager.federations.extGroupsManager {#organization-manager-federations-extGroupsManager}

{% include [organization-manager.federations.extGroupsManager](../_roles/organization-manager/federations/extGroupsManager.md) %}

#### organization-manager.federations.extGroupsCleaner {#organization-manager-federations-extGroupsCleaner}

{% include [organization-manager.federations.extGroupsCleaner](../_roles/organization-manager/federations/extGroupsCleaner.md) %}

#### organization-manager.federations.auditor {#organization-manager-federations-auditor}

{% include [organization-manager.federations.auditor](../_roles/organization-manager/federations/auditor.md) %}

#### organization-manager.federations.viewer {#organization-manager-federations-viewer}

{% include [organization-manager.federations.viewer](../_roles/organization-manager/federations/viewer.md) %}

#### organization-manager.federations.editor {#organization-manager-federations-editor}

{% include [organization-manager.federations.editor](../_roles/organization-manager/federations/editor.md) %}

#### organization-manager.federations.userAdmin {#organization-manager-federations-userAdmin}

{% include [organization-manager.federations.userAdmin](../_roles/organization-manager/federations/userAdmin.md) %}

#### organization-manager.federations.admin {#organization-manager-federations-admin}

{% include [organization-manager.federations.admin](../_roles/organization-manager/federations/admin.md) %}

#### organization-manager.osLogins.viewer {#organization-manager-osLogins-viewer}

{% include [organizationmanager-oslogins-viewer](../_roles/organization-manager/osLogins/viewer.md) %}

#### organization-manager.osLogins.admin {#organization-manager-osLogins-admin}

{% include [organizationmanager-oslogins-admin](../_roles/organization-manager/osLogins/admin.md) %}

#### organization-manager.groups.externalCreator {#organization-manager-groups-externalCreator}

{% include [organization-manager-groups-externalCreator](../_roles/organization-manager/groups/externalCreator.md) %}

#### organization-manager.groups.externalConverter {#organization-manager-groups-externalConverter}

{% include [organization-manager-groups-externalConverter](../_roles/organization-manager/groups/externalConverter.md) %}

#### organization-manager.groups.externalManager {#organization-manager-groups-externalManager}

{% include [organization-manager.groups.externalManager](../_roles/organization-manager/groups/externalManager.md) %}

#### organization-manager.groups.viewer {#organization-manager-groups-viewer}

{% include [organization-manager-groups-viewer](../_roles/organization-manager/groups/viewer.md) %}

#### organization-manager.groups.editor {#organization-manager-groups-editor}

{% include [organization-manager-groups-editor](../_roles/organization-manager/groups/editor.md) %}

#### organization-manager.groups.memberAdmin {#organization-manager-groups-memberAdmin}

{% include [organizationmanager-groups-memberAdmin](../_roles/organization-manager/groups/memberAdmin.md) %}

#### organization-manager.groups.admin {#organization-manager-groups-admin}

{% include [organization-manager-groups-admin](../_roles/organization-manager/groups/admin.md) %}

#### organization-manager.users.viewer {#organization-manager-users-viewer}

{% include [organizationmanager-users-viewer](../_roles/organization-manager/users/viewer.md) %}

#### organization-manager.passportUserAdmin {#organization-manager-passportUserAdmin}

{% include [organizationmanager-passportUserAdmin](../_roles/organization-manager/passportUserAdmin.md) %}

#### organization-manager.oauthApplications.auditor {#organization-manager-oauthApplications-auditor}

{% include [organizationmanager-oauthApplications-auditor](../_roles/organization-manager/oauthApplications/auditor.md) %}

#### organization-manager.oauthApplications.viewer {#organization-manager-oauthApplications-viewer}

{% include [organizationmanager-oauthApplications-viewer](../_roles/organization-manager/oauthApplications/viewer.md) %}

#### organization-manager.oauthApplications.editor {#organization-manager-oauthApplications-editor}

{% include [organizationmanager-oauthApplications-editor](../_roles/organization-manager/oauthApplications/editor.md) %}

#### organization-manager.oauthApplications.userAdmin {#organization-manager-oauthApplications-userAdmin}

{% include [organizationmanager-oauthApplications-userAdmin](../_roles/organization-manager/oauthApplications/userAdmin.md) %}

#### organization-manager.oauthApplications.admin {#organization-manager-oauthApplications-admin}

{% include [organizationmanager-oauthApplications-admin](../_roles/organization-manager/oauthApplications/admin.md) %}

#### organization-manager.samlApplications.auditor {#organization-manager-samlApplications-auditor}

{% include [organizationmanager-samlApplications-auditor](../_roles/organization-manager/samlApplications/auditor.md) %}

#### organization-manager.samlApplications.viewer {#organization-manager-samlApplications-viewer}

{% include [organizationmanager-samlApplications-viewer](../_roles/organization-manager/samlApplications/viewer.md) %}

#### organization-manager.samlApplications.editor {#organization-manager-samlApplications-editor}

{% include [organizationmanager-samlApplications-editor](../_roles/organization-manager/samlApplications/editor.md) %}

#### organization-manager.samlApplications.userAdmin {#organization-manager-samlApplications-userAdmin}

{% include [organizationmanager-samlApplications-userAdmin](../_roles/organization-manager/samlApplications/userAdmin.md) %}

#### organization-manager.samlApplications.admin {#organization-manager-samlApplications-admin}

{% include [organizationmanager-samlApplications-admin](../_roles/organization-manager/samlApplications/admin.md) %}

#### organization-manager.userpools.extGroupsViewer {#organization-manager-userpools-extGroupsViewer}

{% include [organization-manager.userpools.extGroupsViewer](../_roles/organization-manager/userpools/extGroupsViewer.md) %}

#### organization-manager.userpools.extGroupsManager {#organization-manager-userpools-extGroupsManager}

{% include [organization-manager.userpools.extGroupsManager](../_roles/organization-manager/userpools/extGroupsManager.md) %}

#### organization-manager.userpools.extGroupsCleaner {#organization-manager-userpools-extGroupsCleaner}

{% include [organization-manager.userpools.extGroupsCleaner](../_roles/organization-manager/userpools/extGroupsCleaner.md) %}

#### organization-manager.userpools.syncAgent {#organization-manager-userpools-syncAgent}

{% include [organizationmanager-userpools-syncAgent](../_roles/organization-manager/userpools/syncAgent.md) %}

#### organization-manager.userpools.auditor {#organization-manager-userpools-auditor}

{% include [organizationmanager-userpools-auditor](../_roles/organization-manager/userpools/auditor.md) %}

#### organization-manager.userpools.viewer {#organization-manager-userpools-viewer}

{% include [organizationmanager-userpools-viewer](../_roles/organization-manager/userpools/viewer.md) %}

#### organization-manager.userpools.editor {#organization-manager-userpools-editor}

{% include [organizationmanager-userpools-editor](../_roles/organization-manager/userpools/editor.md) %}

#### organization-manager.userpools.userAdmin {#organization-manager-userpools-userAdmin}

{% include [organizationmanager-userpools-userAdmin](../_roles/organization-manager/userpools/userAdmin.md) %}

#### organization-manager.userpools.admin {#organization-manager-userpools-admin}

{% include [organizationmanager-userpools-admin](../_roles/organization-manager/userpools/admin.md) %}

#### organization-manager.idpInstances.billingViewer {#organization-manager-idpInstances-billingViewer}

{% include [organization-manager.idpInstances.billingViewer](../_roles/organization-manager/idpInstances/billingViewer.md) %}

#### organization-manager.idpInstances.billingAdmin {#organization-manager-idpInstances-billingAdmin}

{% include [organization-manager.idpInstances.billingAdmin](../_roles/organization-manager/idpInstances/billingAdmin.md) %}

Подробнее в [{#T}](../organization/security/index.md).


## {{ kms-full-name }} {#kms-roles}

#### kms.keys.user {#kms-keys-user}

{% include [kms.keys.user](../_roles/kms/keys/user.md) %}

#### kms.keys.encrypter {#kms-keys-encrypter}

{% include [kms.keys.encrypter](../_roles/kms/keys/encrypter.md) %}

#### kms.keys.decrypter {#kms-keys-decrypter}

{% include [kms.keys.decrypter](../_roles/kms/keys/decrypter.md) %}

#### kms.keys.encrypterDecrypter {#kms-keys-encrypterDecrypter}

{% include [kms.keys.encrypterDecrypter](../_roles/kms/keys/encrypterDecrypter.md) %}

#### kms.asymmetricEncryptionKeys.publicKeyViewer {#kms-asymmetricEncryptionKeys-publicKeyViewer}

{% include [kms.asymmetricEncryptionKeys.publicKeyViewer](../_roles/kms/asymmetricEncryptionKeys/publicKeyViewer.md) %}

#### kms.asymmetricSignatureKeys.publicKeyViewer {#kms-asymmetricSignatureKeys-publicKeyViewer}

{% include [kms.asymmetricSignatureKeys.publicKeyViewer](../_roles/kms/asymmetricSignatureKeys/publicKeyViewer.md) %}

#### kms.asymmetricSignatureKeys.signer {#kms-asymmetricSignatureKeys-signer}

{% include [kms.asymmetricSignatureKeys.signer](../_roles/kms/asymmetricSignatureKeys/signer.md) %}

#### kms.asymmetricEncryptionKeys.decrypter {#kms-asymmetricEncryptionKeys-decrypter}

{% include [kms.asymmetricEncryptionKeys.decrypter](../_roles/kms/asymmetricEncryptionKeys/decrypter.md) %}

#### kms.auditor {#kms-auditor}

{% include [kms.auditor](../_roles/kms/auditor.md) %}

#### kms.viewer {#kms-viewer}

{% include [kms.viewer](../_roles/kms/viewer.md) %}

#### kms.editor {#kms-editor}

{% include [kms.editor](../_roles/kms/editor.md) %}

#### kms.admin {#kms-admin}

{% include [kms.admin](../_roles/kms/admin.md) %}

Подробнее в [{#T}](../kms/security/index.md).


## {{ lockbox-full-name }} {#lockbox-roles}

#### lockbox.auditor {#lockbox-auditor}

{% include [lockbox.auditor](../_roles/lockbox/auditor.md) %}

#### lockbox.viewer {#lockbox-viewer}

{% include [lockbox.viewer](../_roles/lockbox/viewer.md) %}

#### lockbox.editor {#lockbox-editor}

{% include [lockbox.editor](../_roles/lockbox/editor.md) %}

#### lockbox.admin {#lockbox-admin}

{% include [lockbox.admin](../_roles/lockbox/admin.md) %}

#### lockbox.payloadViewer {#lockbox-payloadViewer}

{% include [lockbox.payloadViewer](../_roles/lockbox/payloadViewer.md) %}

Подробнее в [{#T}](../lockbox/security/index.md).


## Управляемые базы данных {#mdb}

#### mdb.auditor {#mdb-auditor}

{% include [mdb-auditor](../_roles/mdb/auditor.md) %}

#### mdb.viewer {#mdb-viewer}

{% include [mdb-viewer](../_roles/mdb/viewer.md) %}

#### mdb.admin {#mdb-admin}

{% include [mdb-admin](../_roles/mdb/admin.md) %}

#### mdb.restorer {#mdb-restorer}

{% include [mdb-restorer](../_roles/mdb/restorer.md) %}

#### mdb.switcher {#mdb-switcher}

{% include [mdb.switcher](../_roles/mdb/switcher.md) %}

#### mdb.maintenanceTask.viewer {#mdb-maintenanceTask-viewer}

{% include [mdb.maintenanceTask.viewer](../_roles/mdb/maintenanceTask/viewer.md) %}

#### mdb.maintenanceTask.editor {#mdb-maintenanceTask-editor}

{% include [mdb.maintenanceTask.editor](../_roles/mdb/maintenanceTask/editor.md) %}


## {{ maf-full-name }} {#managed-airflow-roles}

#### managed-airflow.auditor {#managed-airflow-auditor}

{% include [managed-airflow.auditor](../_roles/managed-airflow/auditor.md) %}

#### managed-airflow.viewer {#managed-airflow-viewer}

{% include [managed-airflow.viewer](../_roles/managed-airflow/viewer.md) %}

#### managed-airflow.user {#managed-airflow-user}

{% include [managed-airflow.user](../_roles/managed-airflow/user.md) %}


#### managed-airflow.operator {#managed-airflow-operator}

{% include [managed-airflow.operator](../_roles/managed-airflow/operator.md) %}


#### managed-airflow.editor {#managed-airflow-editor}

{% include [managed-airflow.editor](../_roles/managed-airflow/editor.md) %}

#### managed-airflow.admin {#managed-airflow-admin}

{% include [managed-airflow.admin](../_roles/managed-airflow/admin.md) %}

#### managed-airflow.maintenanceTask.viewer {#managed-airflow-maintenanceTask-viewer}

{% include [managed-airflow.maintenanceTask.viewer](../_roles/managed-airflow/maintenanceTask/viewer.md) %}

#### managed-airflow.maintenanceTask.editor {#managed-airflow-maintenanceTask-editor}

{% include [managed-airflow.maintenanceTask.editor](../_roles/managed-airflow/maintenanceTask/editor.md) %}

#### managed-airflow.integrationProvider {#managed-airflow-integrationProvider}

{% include [managed-airflow.integrationProvider](../_roles/managed-airflow/integrationProvider.md) %}

Подробнее в [{#T}](../managed-airflow/security/index.md).


## {{ mkf-full-name }} {#managed-kafka-roles}

#### managed-kafka.auditor {#managed-kafka-auditor}

{% include [managed-kafka.auditor](../_roles/managed-kafka/auditor.md) %}

#### managed-kafka.viewer {#managed-kafka-viewer}

{% include [managed-kafka.viewer](../_roles/managed-kafka/viewer.md) %}


#### managed-kafka.user {#managed-kafka-user}

{% include [managed-kafka.user](../_roles/managed-kafka/user.md) %}


#### managed-kafka.operator {#managed-kafka-operator}

{% include [managed-kafka.operator](../_roles/managed-kafka/operator.md) %}


#### managed-kafka.editor {#managed-kafka-editor}

{% include [managed-kafka.editor](../_roles/managed-kafka/editor.md) %}

#### managed-kafka.admin {#managed-kafka-admin}

{% include [managed-kafka.admin](../_roles/managed-kafka/admin.md) %}

#### managed-kafka.maintenanceTask.viewer {#managed-kafka-maintenanceTask-viewer}

{% include [managed-kafka.maintenanceTask.viewer](../_roles/managed-kafka/maintenanceTask/viewer.md) %}

#### managed-kafka.maintenanceTask.editor {#managed-kafka-maintenanceTask-editor}

{% include [managed-kafka.maintenanceTask.editor](../_roles/managed-kafka/maintenanceTask/editor.md) %}

#### managed-kafka.interfaceUser {#managed-kafka-interface-user}

{% include [managed-kafka.interfaceUser](../_roles/managed-kafka/interfaceUser.md) %}

Подробнее в [{#T}](../managed-kafka/security/index.md).


## {{ msp-full-name }} {#msp-roles}

#### managed-spark.auditor {#managed-spark-auditor}

{% include [managed-spark.auditor](../_roles/managed-spark/auditor.md) %}

#### managed-spark.viewer {#managed-spark-viewer}

{% include [managed-spark.viewer](../_roles/managed-spark/viewer.md) %}

#### managed-spark.user {#managed-spark-user}

{% include [managed-spark.user](../_roles/managed-spark/user.md) %}


#### managed-spark.operator {#managed-spark-operator}

{% include [managed-spark.operator](../_roles/managed-spark/operator.md) %}


#### managed-spark.editor {#managed-spark-editor}

{% include [managed-spark.editor](../_roles/managed-spark/editor.md) %}

#### managed-spark.admin {#managed-spark-admin}

{% include [managed-spark.admin](../_roles/managed-spark/admin.md) %}

#### managed-spark.maintenanceTask.viewer {#managed-spark-maintenanceTask-viewer}

{% include [managed-spark.maintenanceTask.viewer](../_roles/managed-spark/maintenanceTask/viewer.md) %}

#### managed-spark.maintenanceTask.editor {#managed-spark-maintenanceTask-editor}

{% include [managed-spark.maintenanceTask.editor](../_roles/managed-spark/maintenanceTask/editor.md) %}

#### managed-spark.integrationProvider {#managed-spark-integrationProvider}

{% include [managed-spark.integrationProvider](../_roles/managed-spark/integrationProvider.md) %}

Подробнее в [{#T}](../managed-spark/security.md).


## {{ mch-full-name }} {#managed-clickhouse-roles}

#### managed-clickhouse.clusters.connector {#managed-clickhouse-clusters-connector}

{% include [managed-clickhouse.clusters.connector](../_roles/managed-clickhouse/clusters/connector.md) %}

#### managed-clickhouse.auditor {#managed-clickhouse-auditor}

{% include [managed-clickhouse.auditor](../_roles/managed-clickhouse/auditor.md) %}

#### managed-clickhouse.viewer {#managed-clickhouse-viewer}

{% include [managed-clickhouse.viewer](../_roles/managed-clickhouse/viewer.md) %}

#### managed-clickhouse.restorer {#managed-clickhouse-restorer}

{% include [managed-clickhouse.restorer](../_roles/managed-clickhouse/restorer.md) %}

#### managed-clickhouse.user {#managed-clickhouse-user}

{% include [managed-clickhouse.user](../_roles/managed-clickhouse/user.md) %}

#### managed-clickhouse.operator {#managed-clickhouse-operator}

{% include [managed-clickhouse.operator](../_roles/managed-clickhouse/operator.md) %}

#### managed-clickhouse.editor {#managed-clickhouse-editor}

{% include [managed-clickhouse.editor](../_roles/managed-clickhouse/editor.md) %}

#### managed-clickhouse.admin {#managed-clickhouse-admin}

{% include [managed-clickhouse.admin](../_roles/managed-clickhouse/admin.md) %}

#### managed-clickhouse.maintenanceTask.viewer {#managed-clickhouse-maintenanceTask-viewer}

{% include [managed-clickhouse.maintenanceTask.viewer](../_roles/managed-clickhouse/maintenanceTask/viewer.md) %}

#### managed-clickhouse.maintenanceTask.editor {#managed-clickhouse-maintenanceTask-editor}

{% include [managed-clickhouse.maintenanceTask.editor](../_roles/managed-clickhouse/maintenanceTask/editor.md) %}

Подробнее в [{#T}](../managed-clickhouse/security.md).


## {{ mgl-full-name }} {#managed-gitlab-roles}

#### gitlab.auditor {#gitlab-auditor}

{% include [gitlab.auditor](../_roles/gitlab/auditor.md) %}

#### gitlab.viewer {#gitlab-viewer}

{% include [gitlab.viewer](../_roles/gitlab/viewer.md) %}

#### gitlab.editor {#gitlab-editor}

{% include [gitlab.editor](../_roles/gitlab/editor.md) %}

#### gitlab.admin {#gitlab-admin}

{% include [gitlab.admin](../_roles/gitlab/admin.md) %}

Подробнее в [{#T}](../managed-gitlab/security/index.md).


## {{ mgp-full-name }} {#managed-greenplum-roles}

#### managed-greenplum.clusters.connector {#managed-greenplum-clusters-connector}

{% include [managed-greenplum.clusters.connector](../_roles/managed-greenplum/clusters/connector.md) %}

#### managed-greenplum.auditor {#managed-greenplum-auditor}

{% include [managed-greenplum.auditor](../_roles/managed-greenplum/auditor.md) %}

#### managed-greenplum.viewer {#managed-greenplum-viewer}

{% include [managed-greenplum.viewer](../_roles/managed-greenplum/viewer.md) %}

#### managed-greenplum.restorer {#managed-greenplum-restorer}

{% include [managed-greenplum.restorer](../_roles/managed-greenplum/restorer.md) %}

#### managed-greenplum.user {#managed-greenplum-user}

{% include [managed-greenplum.user](../_roles/managed-greenplum/user.md) %}

#### managed-greenplum.operator {#managed-greenplum-operator}

{% include [managed-greenplum.operator](../_roles/managed-greenplum/operator.md) %}

#### managed-greenplum.editor {#managed-greenplum-editor}

{% include [managed-greenplum.editor](../_roles/managed-greenplum/editor.md) %}

#### managed-greenplum.admin {#managed-greenplum-admin}

{% include [managed-greenplum.admin](../_roles/managed-greenplum/admin.md) %}

#### managed-greenplum.maintenanceTask.viewer {#managed-greenplum-maintenanceTask-viewer}

{% include [managed-greenplum.maintenanceTask.viewer](../_roles/managed-greenplum/maintenanceTask/viewer.md) %}

#### managed-greenplum.maintenanceTask.editor {#managed-greenplum-maintenanceTask-editor}

{% include [managed-greenplum.maintenanceTask.editor](../_roles/managed-greenplum/maintenanceTask/editor.md) %}

Подробнее в [{#T}](../managed-greenplum/security/index.md).


## {{ managed-k8s-full-name }} {#managed-kubernetes-roles}

#### k8s.viewer {#k8s-viewer}

{% include [k8s.viewer](../_roles/k8s/viewer.md) %}

#### k8s.editor {#k8s-editor}

{% include [k8s.editor](../_roles/k8s/editor.md) %}

#### k8s.admin {#k8s-admin}

{% include [k8s.admin](../_roles/k8s/admin.md) %}

#### k8s.cluster-api.viewer {#k8s-cluster-api-viewer}

{% include [k8s.cluster-api.viewer](../_roles/k8s/cluster-api/viewer.md) %}

#### k8s.cluster-api.editor {#k8s-cluster-api-editor}

{% include [k8s.cluster-api.editor](../_roles/k8s/cluster-api/editor.md) %}

#### k8s.cluster-api.admin {#k8s-cluster-api-admin}

{% include [k8s.cluster-api.admin](../_roles/k8s/cluster-api/admin.md) %}

#### k8s.cluster-api.cluster-admin {#k8s-cluster-api-cluster-admin}

{% include [k8s.cluster-api.cluster-admin](../_roles/k8s/cluster-api/cluster-admin.md) %}

#### k8s.tunnelClusters.agent {#k8s-tunnelclusters-agent}

{% include [k8s.tunnelClusters.agent](../_roles/k8s/tunnelClusters/agent.md) %}

#### k8s.clusters.agent {#k8s-clusters-agent}

{% include [k8s.clusters.agent](../_roles/k8s/clusters/agent.md) %}

Подробнее в [{#T}](../managed-kubernetes/security/index.md).


## {{ mmy-full-name }} {#managed-mysql-roles}

#### managed-mysql.clusters.connector {#managed-mysql-clusters-connector}

{% include [managed-mysql.clusters.connector](../_roles/managed-mysql/clusters/connector.md) %}

#### managed-mysql.auditor {#managed-mysql-auditor}

{% include [managed-mysql.auditor](../_roles/managed-mysql/auditor.md) %}

#### managed-mysql.viewer {#managed-mysql-viewer}

{% include [managed-mysql.viewer](../_roles/managed-mysql/viewer.md) %}

#### managed-mysql.restorer {#managed-mysql-restorer}

{% include [managed-mysql.restorer](../_roles/managed-mysql/restorer.md) %}

#### managed-mysql.user {#managed-mysql-user}

{% include [managed-mysql.user](../_roles/managed-mysql/user.md) %}

#### managed-mysql.switcher {#managed-mysql-switcher}

{% include [managed-mysql.switcher](../_roles/managed-mysql/switcher.md) %}

#### managed-mysql.operator {#managed-mysql-operator}

{% include [managed-mysql.operator](../_roles/managed-mysql/operator.md) %}

#### managed-mysql.editor {#managed-mysql-editor}

{% include [managed-mysql.editor](../_roles/managed-mysql/editor.md) %}

#### managed-mysql.admin {#managed-mysql-admin}

{% include [managed-mysql.admin](../_roles/managed-mysql/admin.md) %}

#### managed-mysql.maintenanceTask.viewer {#managed-mysql-maintenanceTask-viewer}

{% include [managed-mysql.maintenanceTask.viewer](../_roles/managed-mysql/maintenanceTask/viewer.md) %}

#### managed-mysql.maintenanceTask.editor {#managed-mysql-maintenanceTask-editor}

{% include [managed-mysql.maintenanceTask.editor](../_roles/managed-mysql/maintenanceTask/editor.md) %}

Подробнее в [{#T}](../managed-mysql/security/index.md).


## {{ mos-full-name }} {#opensearch-roles}

#### managed-opensearch.auditor {#managed-opensearch-auditor}

{% include [opensearch.auditor](../_roles/managed-opensearch/auditor.md) %}

#### managed-opensearch.viewer {#managed-opensearch-viewer}

{% include [opensearch.viewer](../_roles/managed-opensearch/viewer.md) %}

#### managed-opensearch.restorer {#managed-opensearch-restorer}

{% include [opensearch.restorer](../_roles/managed-opensearch/restorer.md) %}

#### managed-opensearch.user {#managed-opensearch-user}

{% include [managed-opensearch.user](../_roles/managed-opensearch/user.md) %}

#### managed-opensearch.operator {#managed-opensearch-operator}

{% include [managed-opensearch.operator](../_roles/managed-opensearch/operator.md) %}

#### managed-opensearch.editor {#managed-opensearch-editor}

{% include [opensearch.editor](../_roles/managed-opensearch/editor.md) %}

#### managed-opensearch.admin {#managed-opensearch-admin}

{% include [opensearch.admin](../_roles/managed-opensearch/admin.md) %}

#### managed-opensearch.maintenanceTask.viewer {#managed-opensearch-maintenanceTask-viewer}

{% include [managed-opensearch.maintenanceTask.viewer](../_roles/managed-opensearch/maintenanceTask/viewer.md) %}

#### managed-opensearch.maintenanceTask.editor {#managed-opensearch-maintenanceTask-editor}

{% include [managed-opensearch.maintenanceTask.editor](../_roles/managed-opensearch/maintenanceTask/editor.md) %}

Подробнее в [{#T}](../managed-opensearch/security/index.md).


## {{ mpg-full-name }} {#mpg-roles}

#### managed-postgresql.clusters.connector {#managed-postgresql-clusters-connector}

{% include [managed-postgresql.clusters.connector](../_roles/managed-postgresql/clusters/connector.md) %}

#### managed-postgresql.auditor {#managed-postgresql-auditor}

{% include [managed-postgresql.auditor](../_roles/managed-postgresql/auditor.md) %}

#### managed-postgresql.viewer {#managed-postgresql-viewer}

{% include [managed-postgresql.viewer](../_roles/managed-postgresql/viewer.md) %}

#### managed-postgresql.restorer {#managed-postgresql-restorer}

{% include [managed-postgresql.restorer](../_roles/managed-postgresql/restorer.md) %}

#### managed-postgresql.user {#managed-postgresql-user}

{% include [managed-postgresql.user](../_roles/managed-postgresql/user.md) %}

#### managed-postgresql.switcher {#managed-postgresql-switcher}

{% include [managed-postgresql.switcher](../_roles/managed-postgresql/switcher.md) %}

#### managed-postgresql.operator {#managed-postgresql-operator}

{% include [managed-postgresql.operator](../_roles/managed-postgresql/operator.md) %}

#### managed-postgresql.editor {#managed-postgresql-editor}

{% include [managed-postgresql.editor](../_roles/managed-postgresql/editor.md) %}

#### managed-postgresql.admin {#managed-postgresql-admin}

{% include [managed-postgresql.admin](../_roles/managed-postgresql/admin.md) %}

#### managed-postgresql.maintenanceTask.viewer {#managed-postgresql-maintenanceTask-viewer}

{% include [managed-postgresql.maintenanceTask.viewer](../_roles/managed-postgresql/maintenanceTask/viewer.md) %}

#### managed-postgresql.maintenanceTask.editor {#managed-postgresql-maintenanceTask-editor}

{% include [managed-postgresql.maintenanceTask.editor](../_roles/managed-postgresql/maintenanceTask/editor.md) %}

Подробнее в [{#T}](../managed-postgresql/security/index.md).


## {{ mspqr-full-name }} {#mspqr-roles}

#### managed-spqr.auditor {#managed-spqr-auditor}

{% include [managed-spqr.auditor](../_roles/managed-spqr/auditor.md) %}

#### managed-spqr.viewer {#managed-spqr-viewer}

{% include [managed-spqr.viewer](../_roles/managed-spqr/viewer.md) %}

#### managed-spqr.restorer {#managed-spqr-restorer}

{% include [managed-spqr.restorer](../_roles/managed-spqr/restorer.md) %}

#### managed-spqr.operator {#managed-spqr-operator}

{% include [managed-spqr.operator](../_roles/managed-spqr/operator.md) %}

#### managed-spqr.editor {#managed-spqr-editor}

{% include [managed-spqr.editor](../_roles/managed-spqr/editor.md) %}

#### managed-spqr.admin {#managed-spqr-admin}

{% include [managed-spqr.admin](../_roles/managed-spqr/admin.md) %}

#### managed-spqr.maintenanceTask.viewer {#managed-spqr-maintenanceTask-viewer}

{% include [managed-spqr.maintenanceTask.viewer](../_roles/managed-spqr/maintenanceTask/viewer.md) %}

#### managed-spqr.maintenanceTask.editor {#managed-spqr-maintenanceTask-editor}

{% include [managed-spqr.maintenanceTask.editor](../_roles/managed-spqr/maintenanceTask/editor.md) %}

Подробнее в [{#T}](../managed-spqr/security.md).


## {{ mrd-full-name }} {#mrd-roles}

#### managed-redis.clusters.connector {#managed-redis-clusters-connector}

{% include [managed-redis.clusters.connector](../_roles/managed-redis/clusters/connector.md) %}

#### managed-redis.auditor {#managed-redis-auditor}

{% include [managed-redis.auditor](../_roles/managed-redis/auditor.md) %}

#### managed-redis.viewer {#managed-redis-viewer}

{% include [managed-redis.viewer](../_roles/managed-redis/viewer.md) %}

#### managed-redis.restorer {#managed-redis-restorer}

{% include [managed-redis.restorer](../_roles/managed-redis/restorer.md) %}

#### managed-redis.user {#managed-redis-user}

{% include [managed-redis.user](../_roles/managed-redis/user.md) %}

#### managed-redis.switcher {#managed-redis-switcher}

{% include [managed-redis.switcher](../_roles/managed-redis/switcher.md) %}

#### managed-redis.operator {#managed-redis-operator}

{% include [managed-redis.operator](../_roles/managed-redis/operator.md) %}

#### managed-redis.editor {#managed-redis-editor}

{% include [managed-redis.editor](../_roles/managed-redis/editor.md) %}

#### managed-redis.admin {#managed-redis-admin}

{% include [managed-redis.admin](../_roles/managed-redis/admin.md) %}

#### managed-redis.maintenanceTask.viewer {#managed-redis-maintenanceTask-viewer}

{% include [managed-redis.maintenanceTask.viewer](../_roles/managed-redis/maintenanceTask/viewer.md) %}

#### managed-redis.maintenanceTask.editor {#managed-redis-maintenanceTask-editor}

{% include [managed-redis.maintenanceTask.editor](../_roles/managed-redis/maintenanceTask/editor.md) %}

Подробнее в [{#T}](../managed-valkey/security/index.md).


## {{ mms-full-name }} {#mms-roles}

#### managed-sqlserver.auditor {#managed-sqlserver-auditor}

{% include [managed-sqlserver.auditor](../_roles/managed-sqlserver/auditor.md) %}

#### managed-sqlserver.viewer {#managed-sqlserver-viewer}

{% include [managed-sqlserver.viewer](../_roles/managed-sqlserver/viewer.md) %}

#### managed-sqlserver.restorer {#managed-sqlserver-restorer}

{% include [managed-sqlserver-restorer](../_roles/managed-sqlserver/restorer.md) %}

#### managed-sqlserver.editor {#managed-sqlserver-editor}

{% include [managed-sqlserver.editor](../_roles/managed-sqlserver/editor.md) %}

#### managed-sqlserver.admin {#managed-sqlserver-admin}

{% include [managed-sqlserver.admin](../_roles/managed-sqlserver/admin.md) %}


## {{ mtr-full-name }} {#mtr-roles}

#### managed-trino.auditor {#managed-trino-auditor}

{% include [managed-trino.auditor](../_roles/managed-trino/auditor.md) %}

#### managed-trino.viewer {#managed-trino-viewer}

{% include [managed-trino.viewer](../_roles/managed-trino/viewer.md) %}

#### managed-trino.user {#managed-trino-user}

{% include [managed-trino.user](../_roles/managed-trino/user.md) %}


#### managed-trino.operator {#managed-trino-operator}

{% include [managed-trino.operator](../_roles/managed-trino/operator.md) %}


#### managed-trino.editor {#managed-trino-editor}

{% include [managed-trino.editor](../_roles/managed-trino/editor.md) %}

#### managed-trino.admin {#managed-trino-admin}

{% include [managed-trino.admin](../_roles/managed-trino/admin.md) %}

#### managed-trino.maintenanceTask.viewer {#managed-trino-maintenanceTask-viewer}

{% include [managed-trino.maintenanceTask.viewer](../_roles/managed-trino/maintenanceTask/viewer.md) %}

#### managed-trino.maintenanceTask.editor {#managed-trino-maintenanceTask-editor}

{% include [managed-trino.maintenanceTask.editor](../_roles/managed-trino/maintenanceTask/editor.md) %}

#### managed-trino.integrationProvider {#managed-trino-integrationProvider}

{% include [managed-trino.integrationProvider](../_roles/managed-trino/integrationProvider.md) %}

Подробнее в [{#T}](../managed-trino/security.md).


## {{ myt-full-name }} {#myt-roles}

#### managed-ytsaurus.auditor {#managed-ytsaurus-auditor}

{% include [managed-ytsaurus.auditor](../_roles/managed-ytsaurus/auditor.md) %}

#### managed-ytsaurus.viewer {#managed-ytsaurus-viewer}

{% include [managed-ytsaurus.viewer](../_roles/managed-ytsaurus/viewer.md) %}

#### managed-ytsaurus.user {#managed-ytsaurus-user}

{% include [managed-ytsaurus.user](../_roles/managed-ytsaurus/user.md) %}

#### managed-ytsaurus.editor {#managed-ytsaurus-editor}

{% include [managed-ytsaurus.editor](../_roles/managed-ytsaurus/editor.md) %}

#### managed-ytsaurus.admin {#managed-ytsaurus-admin}

{% include [managed-ytsaurus.admin](../_roles/managed-ytsaurus/admin.md) %}

Подробнее в [{#T}](../managed-ytsaurus/security/index.md).


## {{ ydb-full-name }} {#ydb-roles}

#### ydb.auditor {#ydb-auditor}

{% include [ydb.auditor](../_roles/ydb/auditor.md) %}

#### ydb.viewer {#ydb-viewer}

{% include [ydb.viewer](../_roles/ydb/viewer.md) %}

#### ydb.editor {#ydb-editor}

{% include [ydb.editor](../_roles/ydb/editor.md) %}

#### ydb.admin {#ydb-admin}

{% include [ydb.admin](../_roles/ydb/admin.md) %}

#### ydb.kafkaApi.client {#ydb-kafkaapi-client}

{% include [ydb.kafkaApi.client](../_roles/ydb/kafkaApi/client.md) %}

Подробнее в [{#T}](../ydb/security/index.md).


## {{ mmg-full-name }} {#storedoc-roles}

#### managed-mongodb.clusters.connector {#managed-mongodb-clusters-connector}

{% include [managed-mongodb.clusters.connector](../_roles/managed-mongodb/clusters/connector.md) %}

#### managed-mongodb.auditor {#managed-mongodb-auditor}

{% include [managed-mongodb.auditor](../_roles/managed-mongodb/auditor.md) %}

#### managed-mongodb.viewer {#managed-mongodb-viewer}

{% include [managed-mongodb.viewer](../_roles/managed-mongodb/viewer.md) %}

#### managed-mongodb.restorer {#managed-mongodb-restorer}

{% include [managed-mongodb.restorer](../_roles/managed-mongodb/restorer.md) %}

#### managed-mongodb.user {#managed-mongodb-user}

{% include [managed-mongodb.user](../_roles/managed-mongodb/user.md) %}

#### managed-mongodb.switcher {#managed-mongodb-switcher}

{% include [managed-mongodb.switcher](../_roles/managed-mongodb/switcher.md) %}

#### managed-mongodb.operator {#managed-mongodb-operator}

{% include [managed-mongodb.operator](../_roles/managed-mongodb/operator.md) %}

#### managed-mongodb.editor {#managed-mongodb-editor}

{% include [managed-mongodb.editor](../_roles/managed-mongodb/editor.md) %}

#### managed-mongodb.admin {#managed-mongodb-admin}

{% include [managed-mongodb.admin](../_roles/managed-mongodb/admin.md) %}

#### managed-mongodb.maintenanceTask.viewer {#managed-mongodb-maintenanceTask-viewer}

{% include [managed-mongodb.maintenanceTask.viewer](../_roles/managed-mongodb/maintenanceTask/viewer.md) %}

#### managed-mongodb.maintenanceTask.editor {#managed-mongodb-maintenanceTask-editor}

{% include [managed-mongodb.maintenanceTask.editor](../_roles/managed-mongodb/maintenanceTask/editor.md) %}

Подробнее в [{#T}](../storedoc/security/index.md).


## {{ message-queue-full-name }} {#message-queue-roles}

#### ymq.reader {#ymq-reader}

{% include [ymq.reader](../_roles/ymq/reader.md) %}

#### ymq.writer {#ymq-writer}

{% include [ymq.writer](../_roles/ymq/writer.md) %}

#### ymq.admin {#ymq-admin}

{% include [ymq.admin](../_roles/ymq/admin.md) %}

Подробнее в [{#T}](../message-queue/security/index.md).


## {{ monium-full-name }} {#monium-roles}

#### monium.alerts.viewer {#monium-alerts-viewer}

{% include [monium.alerts.viewer](../_roles/monium/alerts/viewer.md) %}

#### monium.alerts.editor {#monium-alerts-editor}

{% include [monium.alerts.editor](../_roles/monium/alerts/editor.md) %}

#### monium.channels.viewer {#monium-channels-viewer}

{% include [monium.channels.viewer](../_roles/monium/channels/viewer.md) %}

#### monium.channels.editor {#monium-channels-editor}

{% include [monium.channels.editor](../_roles/monium/channels/editor.md) %}

#### monium.contextLinks.viewer {#monium-contextlinks-viewer}

{% include [monium.contextLinks.viewer](../_roles/monium/contextLinks/viewer.md) %}

#### monium.contextLinks.editor {#monium-contextLinks-editor}

{% include [monium.contextLinks.editor](../_roles/monium/contextLinks/editor.md) %}

#### monium.quickLinks.viewer {#monium-quickLinks-viewer}

{% include [monium.quickLinks.viewer](../_roles/monium/quickLinks/viewer.md) %}

#### monium.quickLinks.editor {#monium-quickLinks-editor}

{% include [monium.quickLinks.editor](../_roles/monium/quickLinks/editor.md) %}

#### monium.dashboards.viewer {#monium-dashboards-viewer}

{% include [monium.dashboards.viewer](../_roles/monium/dashboards/viewer.md) %}

#### monium.dashboards.editor {#monium-dashboards-editor}

{% include [monium.dashboards.editor](../_roles/monium/dashboards/editor.md) %}

#### monium.escalations.viewer {#monium-escalations-viewer}

{% include [monium.escalations.viewer](../_roles/monium/escalations/viewer.md) %}

#### monium.escalations.editor {#monium-escalations-editor}

{% include [monium.escalations.editor](../_roles/monium/escalations/editor.md) %}

#### monium.escalationPolicies.viewer {#monium-escalationPolicies-viewer}

{% include [monium.escalationPolicies.viewer](../_roles/monium/escalationPolicies/viewer.md) %}

#### monium.escalationPolicies.editor {#monium-escalationPolicies-editor}

{% include [monium.escalationPolicies.editor](../_roles/monium/escalationPolicies/editor.md) %}

#### monium.logErrorLabels.viewer {#monium-logErrorLabels-viewer}

{% include [monium.logErrorLabels.viewer](../_roles/monium/logErrorLabels/viewer.md) %}

#### monium.logErrorLabels.editor {#monium-logErrorLabels-editor}

{% include [monium.logErrorLabels.editor](../_roles/monium/logErrorLabels/editor.md) %}

#### monium.mutes.viewer {#monium-mutes-viewer}

{% include [monium.mutes.viewer](../_roles/monium/mutes/viewer.md) %}

#### monium.mutes.editor {#monium-mutes-editor}

{% include [monium.mutes.editor](../_roles/monium/mutes/editor.md) %}

#### monium.serviceLevelObjectives.viewer {#monium-serviceLevelObjectives-viewer}

{% include [monium.serviceLevelObjectives.viewer](../_roles/monium/serviceLevelObjectives/viewer.md) %}

#### monium.serviceLevelObjectives.editor {#monium-serviceLevelObjectives-editor}

{% include [monium.serviceLevelObjectives.editor](../_roles/monium/serviceLevelObjectives/editor.md) %}

#### monium.shards.viewer {#monium-shards-viewer}

{% include [monium.shards.viewer](../_roles/monium/shards/viewer.md) %}

#### monium.shards.editor {#monium-shards-editor}

{% include [monium.shards.editor](../_roles/monium/shards/editor.md) %}

#### monium.metrics.reader {#monium-metrics-reader}

{% include [monium.metrics.reader](../_roles/monium/metrics/reader.md) %}

#### monium.metrics.writer {#monium-metrics-writer}

{% include [monium.metrics.writer](../_roles/monium/metrics/writer.md) %}

#### monium.logs.reader {#monium-logs-reader}

{% include [monium.logs.reader](../_roles/monium/logs/reader.md) %}

#### monium.logs.writer {#monium-logs-writer}

{% include [monium.logs.writer](../_roles/monium/logs/writer.md) %}

#### monium.traces.reader {#monium-traces-reader}

{% include [monium.traces.reader](../_roles/monium/traces/reader.md) %}

#### monium.traces.sensitiveAttributesReader {#monium-traces-sensitiveattributesreader}

{% include [monium.traces.sensitiveAttributesReader](../_roles/monium/traces/sensitiveAttributesReader.md) %}

#### monium.traces.writer {#monium-traces-writer}

{% include [monium.traces.writer](../_roles/monium/traces/writer.md) %}

#### monium.telemetry.reader {#monium-telemetry-reader}

{% include [monium.telemetry.reader](../_roles/monium/telemetry/reader.md) %}

#### monium.telemetry.writer {#monium-telemetry-writer}

{% include [monium.telemetry.writer](../_roles/monium/telemetry/writer.md) %}

#### monium.auditor {#monium-auditor}

{% include [monium.auditor](../_roles/monium/auditor.md) %}

#### monium.viewer {#monium-viewer}

{% include [monium.viewer](../_roles/monium/viewer.md) %}

#### monium.editor {#monium-editor}

{% include [monium.editor](../_roles/monium/editor.md) %}

#### monium.admin {#monium-admin}

{% include [monium.admin](../_roles/monium/admin.md) %}

Подробнее в [{#T}](../monium/security/index.md).


## {{ network-load-balancer-full-name }} {#network-load-balancer-roles}

#### load-balancer.auditor {#load-balancer-auditor}

{% include [load-balancer.auditor](../_roles/load-balancer/auditor.md) %}

#### load-balancer.viewer {#load-balancer-viewer}

{% include [loadbalancer-viewer](../_roles/load-balancer/viewer.md) %}

#### load-balancer.privateAdmin {#load-balancer-private-admin}

{% include [loadbalancer-privateadmin](../_roles/load-balancer/privateAdmin.md) %}

#### load-balancer.editor {#load-balancer-editor}

{% include [loadbalancer-editor](../_roles/load-balancer/editor.md) %}

#### load-balancer.admin {#load-balancer-admin}

{% include [loadbalancer-admin](../_roles/load-balancer/admin.md) %}

Подробнее в [{#T}](../network-load-balancer/security/index.md).


## {{ objstorage-full-name }} {#storage-roles}

#### storage.viewer {#storage-viewer}

{% include [storage-viewer](../_roles/storage/viewer.md) %}

#### storage.configViewer {#storage-config-viewer}

{% include [storage-configviewer](../_roles/storage/configViewer.md) %}

#### storage.configurer {#storage-configurer}

{% include [storage-configurer](../_roles/storage/configurer.md) %}

#### storage.uploader {#storage-uploader}

{% include [storage-uploader](../_roles/storage/uploader.md) %}

#### storage.editor {#storage-editor}

{% include [storage-editor](../_roles/storage/editor.md) %}

#### storage.admin {#storage-admin}

{% include [storage-admin](../_roles/storage/admin.md) %}

Подробнее в [{#T}](../storage/security/index.md).


## {{ resmgr-full-name }} {#resource-manager-roles}

#### resource-manager.auditor {#resource-manager-auditor}

{% include [resourcemanager-auditor](../_roles/resource-manager/auditor.md) %}

#### resource-manager.viewer {#resource-manager-viewer}

{% include [resourcemanager-viewer](../_roles/resource-manager/viewer.md) %}

#### resource-manager.editor {#resource-manager-editor}

{% include [resourcemanager-editor](../_roles/resource-manager/editor.md) %}

#### resource-manager.admin {#resource-manager-admin}

{% include [resourcemanager-admin](../_roles/resource-manager/admin.md) %}

#### resource-manager.clouds.member {#resource-manager-clouds-member}

{% include [resourcemanager-clouds-member](../_roles/resource-manager/clouds/member.md) %}

#### resource-manager.clouds.owner {#resource-manager-clouds-owner}

{% include [resourcemanager-clouds-owner](../_roles/resource-manager/clouds/owner.md) %}

Подробнее в [{#T}](../resource-manager/security/index.md).

## {{ search-api-full-name }} {#search-api-roles}

#### search-api.executor {#search-api-executor}

{% include [searchapi-executor](../_roles/search-api/executor.md) %}

#### search-api.webSearch.user {#search-api-webSearch-user}

{% include [search-api-webSearch-user](../_roles/search-api/webSearch/user.md) %}

#### search-api.auditor {#search-api-auditor}

{% include [searchapi-auditor](../_roles/search-api/auditor.md) %}

#### search-api.viewer {#search-api-viewer}

{% include [searchapi-viewer](../_roles/search-api/viewer.md) %}

#### search-api.editor {#search-api-editor}

{% include [searchapi-editor](../_roles/search-api/editor.md) %}

#### search-api.admin {#search-api-admin}

{% include [searchapi-admin](../_roles/search-api/admin.md) %}

Подробнее в [Управление доступом в {{ search-api-full-name }}]({{ link-docs-ai }}search-api/security/index).


## {{ sd-full-name }} {#security-deck-roles}

### Общие роли {{ sd-name }} {#general-sd-roles}

#### security-deck.worker {#security-deck-worker}

{% include [security-deck.worker](../_roles/security-deck/worker.md) %}

#### security-deck.auditor {#security-deck-auditor}

{% include [security-deck.auditor](../_roles/security-deck/auditor.md) %}

#### security-deck.viewer {#security-deck-viewer}

{% include [security-deck.viewer](../_roles/security-deck/viewer.md) %}

#### security-deck.editor {#security-deck-editor}

{% include [security-deck.editor](../_roles/security-deck/editor.md) %}

#### security-deck.admin {#security-deck-admin}

{% include [security-deck.admin](../_roles/security-deck/admin.md) %}

Подробнее в [Общие роли {{ sd-full-name }}](../security-deck/security/index.md).

### Сервисные роли для контроля данных ({{ dspm-name }}) {#dspm-roles}

#### dspm.worker {#dspm-worker}

{% include [dspm.worker](../_roles/dspm/worker.md) %}

#### dspm.auditor {#dspm-auditor}

{% include [dspm.auditor](../_roles/dspm/auditor.md) %}

#### dspm.viewer {#dspm-viewer}

{% include [dspm.viewer](../_roles/dspm/viewer.md) %}

#### dspm.editor {#dspm-editor}

{% include [dspm.editor](../_roles/dspm/editor.md) %}

#### dspm.admin {#dspm-admin}

{% include [dspm.admin](../_roles/dspm/admin.md) %}

Подробнее в [Управление доступом в {{ dspm-name }}](../security-deck/security/dspm-roles.md).

### Сервисные роли для модуля Контроль {{ k8s }}® ({{ kspm-name }}) {#kspm-roles}

#### kspm.worker {#kspm-worker}

{% include [kspm.worker](../_roles/kspm/worker.md) %}

#### kspm.auditor {#kspm-auditor}

{% include [kspm.auditor](../_roles/kspm/auditor.md) %}

#### kspm.viewer {#kspm-viewer}

{% include [kspm.viewer](../_roles/kspm/viewer.md) %}

#### kspm.editor {#kspm-editor}

{% include [kspm.editor](../_roles/kspm/editor.md) %}

#### kspm.admin {#kspm-admin}

{% include [kspm.admin](../_roles/kspm/admin.md) %}

Подробнее в [Управление доступом в {{ kspm-name }}](../security-deck/security/kspm-roles.md).

### Сервисные роли для модуля Контроль конфигурации ({{ cspm-name }}) {#cspm-roles}

#### cspm.worker {#cspm-worker}

{% include [cspm.worker](../_roles/cspm/worker.md) %}

#### cspm.auditor {#cspm-auditor}

{% include [cspm.auditor](../_roles/cspm/auditor.md) %}

#### cspm.viewer {#cspm-viewer}

{% include [cspm.viewer](../_roles/cspm/viewer.md) %}

#### cspm.editor {#cspm-editor}

{% include [cspm.editor](../_roles/cspm/editor.md) %}

#### cspm.admin {#cspm-admin}

{% include [cspm.admin](../_roles/cspm/admin.md) %}

Подробнее в [Управление доступом в {{ cspm-name }}](../security-deck/security/cspm-roles.md).

### Сервисные роли для модуля {{ td-full-name }} ({{ td-name }}) {#td-roles}

#### threat-detector.worker {#threat-detector-worker}

{% include [threat-detector.worker](../_roles/threat-detector/worker.md) %}

#### threat-detector.auditor {#threat-detector-auditor}

{% include [threat-detector.auditor](../_roles/threat-detector/auditor.md) %}

#### threat-detector.viewer {#threat-detector-viewer}

{% include [threat-detector.viewer](../_roles/threat-detector/viewer.md) %}

#### threat-detector.editor {#threat-detector-editor}

{% include [threat-detector.editor](../_roles/threat-detector/editor.md) %}

#### threat-detector.admin {#threat-detector-admin}

{% include [threat-detector.admin](../_roles/threat-detector/admin.md) %}

Подробнее в [Управление доступом в {{ td-name }}](../security-deck/security/td-roles.md).

### Сервисные роли для модуля {{ vuln-man-name }} ({{ vuln-man-short-name }}) {#vm-roles}

#### vulnerability-manager.auditor {#vulnerability-manager-auditor}

{% include [vulnerability-manager.auditor](../_roles/vulnerability-manager/auditor.md) %}

#### vulnerability-manager.viewer {#vulnerability-manager-viewer}

{% include [vulnerability-manager.viewer](../_roles/vulnerability-manager/viewer.md) %}

#### vulnerability-manager.editor {#vulnerability-manager-editor}

{% include [vulnerability-manager.editor](../_roles/vulnerability-manager/editor.md) %}

#### vulnerability-manager.admin {#vulnerability-manager-admin}

{% include [vulnerability-manager.admin](../_roles/vulnerability-manager/admin.md) %}

Подробнее в [Управление доступом в {{ vuln-man-short-name }}](../security-deck/security/vm-roles.md).

### Сервисные роли для анализа данных {{ atr-name }} {#access-transparency-roles}

#### access-transparency.viewer {#access-transparency-viewer}

{% include [access-transparency.viewer](../_roles/access-transparency/viewer.md) %}

#### access-transparency.editor {#access-transparency-editor}

{% include [access-transparency.editor](../_roles/access-transparency/editor.md) %}

#### access-transparency.admin {#access-transparency-admin}

{% include [access-transparency.admin](../_roles/access-transparency/admin.md) %}

#### access-transparency.billingProvider {#access-transparency-billingProvider}

{% include [access-transparency.billingProvider](../_roles/access-transparency/billingProvider.md) %}

#### access-transparency.subscriptionManager {#access-transparency-subscriptionManager}

{% include [access-transparency.subscriptionManager](../_roles/access-transparency/subscriptionManager.md) %}

Подробнее в [Управление доступом в {{ atr-name }}](../security-deck/security/access-transparency-roles.md).

### Сервисные роли для модуля {{ alerts-name }} {#alerts-roles}

#### security-deck.alertSinks.user {#security-deck-alertSinks-user}

{% include [security-deck.alertSinks.user](../_roles/security-deck/alertSinks/user.md) %}

#### security-deck.alertSinks.auditor {#security-deck-alertSinks-auditor}

{% include [security-deck.alertSinks.auditor](../_roles/security-deck/alertSinks/auditor.md) %}

#### security-deck.alertSinks.viewer {#security-deck-alertSinks-viewer}

{% include [security-deck.alertSinks.viewer](../_roles/security-deck/alertSinks/viewer.md) %}

#### security-deck.alertSinks.editor {#security-deck-alertSinks-editor}

{% include [security-deck.alertSinks.editor](../_roles/security-deck/alertSinks/editor.md) %}

#### security-deck.alertSinks.admin {#security-deck-alertSinks-admin}

{% include [security-deck.alertSinks.admin](../_roles/security-deck/alertSinks/admin.md) %}

#### soar.viewer {#soar-viewer}

{% include [soar.viewer](../_roles/soar/viewer.md) %}

#### soar.editor {#soar-editor}

{% include [soar.editor](../_roles/soar/editor.md) %}

Подробнее в [Управление доступом в модуле Алерты](../security-deck/security/alerts-roles.md).


## {{ serverless-containers-full-name }} {#serverless-containers-roles}

#### serverless-containers.auditor {#serverless-containers-auditor}

{% include [containers-auditor](../_roles/serverless-containers/auditor.md) %}

#### serverless-containers.viewer {#serverless-containers-viewer}

{% include [containers-viewer](../_roles/serverless-containers/viewer.md) %}

#### serverless-containers.editor {#serverless-containers-editor}

{% include [containers-editor](../_roles/serverless-containers/editor.md) %}

#### serverless-containers.admin {#serverless-containers-admin}

{% include [containers-admin](../_roles/serverless-containers/admin.md) %}

#### serverless-containers.containerInvoker {#serverless-containers-containerinvoker}

{% include [containers-containerinvoker](../_roles/serverless-containers/containerInvoker.md) %}

Подробнее в [{#T}](../serverless-containers/security/index.md).


## {{ yandex-siem-full-name }} {#yandex-siem-roles}

#### ycem.inspector {#ycem-inspector}

{% include [ycem.inspector](../_roles/ycem/inspector.md) %}

#### ycem.executor {#ycem-executor}

{% include [ycem.executor](../_roles/ycem/executor.md) %}

Подробнее в [{#T}](../siem/security/index.md).


## {{ captcha-full-name }} {#captcha-roles}

#### smart-captcha.auditor {#smart-captcha-auditor}

{% include [smart-captcha.auditor](../_roles/smart-captcha/auditor.md) %}

#### smart-captcha.viewer {#smart-captcha-viewer}

{% include [smartcaptcha-viewer](../_roles/smart-captcha/viewer.md) %}

#### smart-captcha.editor {#smart-captcha-editor}

{% include [smartcaptcha-editor](../_roles/smart-captcha/editor.md) %}

#### smart-captcha.admin {#smart-captcha-admin}

{% include [smartcaptcha-admin](../_roles/smart-captcha/admin.md) %}

Подробнее в [{#T}](../smartcaptcha/security/index.md).


## {{ sws-full-name }} {#sws-roles}

#### smart-web-security.auditor {#smart-web-security-auditor}

{% include [sws-auditor](../_roles/smart-web-security/auditor.md) %}

#### smart-web-security.viewer {#smart-web-security-viewer}

{% include [sws-viewer](../_roles/smart-web-security/viewer.md) %}

#### smart-web-security.user {#smart-web-security-user}

{% include [sws-user](../_roles/smart-web-security/user.md) %}

#### smart-web-security.editor {#smart-web-security-editor}

{% include [sws-editor](../_roles/smart-web-security/editor.md) %}

#### smart-web-security.admin {#smart-web-security-admin}

{% include [sws-admin](../_roles/smart-web-security/admin.md) %}

Подробнее в [{#T}](../smartwebsecurity/security/index.md).


## {{ speechkit-full-name }} {#speechkit-roles}

#### ai.speechkit-stt.user {#ai-speechkit-stt-user}

{% include [speechkit-stt-user](../_roles/ai/speechkit-stt/user.md) %}

#### ai.speechkit-tts.user {#ai-speechkit-tts-user}

{% include [speechkit-tts-user](../_roles/ai/speechkit-tts/user.md) %}

Подробнее в [Управление доступом в {{ speechkit-name }}]({{ link-docs-ai }}speechkit/security/index).


## {{ speechsense-full-name }} {#speechsense-roles}

#### speech-sense.auditor {#speechsense-auditor}

{% include [speechsense-auditor](../_roles/speech-sense/auditor.md) %}

#### speech-sense.viewer {#speechsense-viewer}

{% include [speechsense-viewer](../_roles/speech-sense/viewer.md) %}

#### speech-sense.editor {#speechsense-editor}

{% include [speechsense-editor](../_roles/speech-sense/editor.md) %}

#### speech-sense.admin {#speechsense-admin}

{% include [speechsense-admin](../_roles/speech-sense/admin.md) %}

#### speech-sense.spaces.creator {#speechsense-spaces-creator}

{% include [speechsense-spaces-creator](../_roles/speech-sense/spaces/creator.md) %}

#### speech-sense.data.viewer {#speechsense-data-viewer}

{% include [speechsense-data-viewer](../_roles/speech-sense/data/viewer.md) %}

#### speech-sense.data.editor {#speechsense-data-editor}

{% include [speechsense-data-editor](../_roles/speech-sense/data/editor.md) %}

Подробнее в [Управление доступом в {{ speechsense-name }}]({{ link-docs-ai }}speechsense/security/).


## {{ translate-full-name }} {#translate-roles}

#### ai.translate.user {#translate-user}

{% include [translate-user](../_roles/ai/translate/user.md) %}

Подробнее в [Управление доступом в {{ translate-name }}]({{ link-docs-ai }}translate/security/index).


## {{ vpc-full-name }} {#vpc-roles}

#### vpc.auditor {#vpc-auditor}

{% include [vpc.auditor](../_roles/vpc/auditor.md) %}

#### vpc.viewer {#vpc-viewer}

{% include [vpc-viewer](../_roles/vpc/viewer.md) %}

#### vpc.user {#vpc-user}

{% include [vpc-user](../_roles/vpc/user.md) %}

#### vpc.externalAddresses.user {#vpc-externalAddresses-user}

{% include [vpc.externalAddresses.user](../_roles/vpc/externalAddresses/user.md) %}

#### vpc.admin {#vpc-admin}

{% include [vpc-admin](../_roles/vpc/admin.md) %}

#### vpc.bridgeAdmin {#vpc-bridge-admin}

{% include [vpc.bridgeAdmin](../_roles/vpc/bridgeAdmin.md) %}

#### vpc.privateAdmin {#vpc-private-admin}

{% include [vpc-privateadmin](../_roles/vpc/privateAdmin.md) %}

#### vpc.publicAdmin {#vpc-public-admin}

{% include [vpc-publicadmin](../_roles/vpc/publicAdmin.md) %}

#### vpc.gateways.viewer {#vpc-gw-viewer}

{% include [vpc.gateways.viewer](../_roles/vpc/gateways/viewer.md) %}

#### vpc.gateways.user {#vpc-gw-user}

{% include [vpc-gateways-user](../_roles/vpc/gateways/user.md) %}

#### vpc.gateways.editor {#vpc-gw-editor}

{% include [vpc-gateways-editor](../_roles/vpc/gateways/editor.md) %}

#### vpc.securityGroups.user {#vpc-sg-user}

{% include [vpc.securityGroups.user](../_roles/vpc/securityGroups/user.md) %}

#### vpc.securityGroups.admin {#vpc-sg-admin}

{% include [vpc-securitygroups-admin](../_roles/vpc/securityGroups/admin.md) %}

#### vpc.privateEndpoints.viewer {#vpc-privateEndpoints-viewer}

{% include [vpc-privateEndpoints-viewer](../_roles/vpc/privateEndpoints/viewer.md) %}

#### vpc.privateEndpoints.editor {#vpc-privateEndpoints-editor}

{% include [vpc-privateEndpoints-editor](../_roles/vpc/privateEndpoints/editor.md) %}

#### vpc.privateEndpoints.admin {#vpc-privateEndpoints-admin}

{% include [vpc-privateEndpoints-admin](../_roles/vpc/privateEndpoints/admin.md) %}

Подробнее в [{#T}](../vpc/security/index.md).


## {{ vision-full-name }} {#vision-roles}

#### ai.vision.user {#vision-user}

{% include [vision-user](../_roles/ai/vision/user.md) %}

Подробнее в [Управление доступом в {{ vision-name }}]({{ link-docs-ai }}vision/security/index).


## {{ websql-full-name }} {#websql-roles}

#### websql.executedQueries.auditor {#websql-executedQueries-auditor}

{% include [websql.executedQueries.auditor](../_roles/websql/executedQueries/auditor.md) %}

#### websql.savedQueries.auditor {#websql-savedQueries-auditor}

{% include [websql.savedQueries.auditor](../_roles/websql/savedQueries/auditor.md) %}

#### websql.executedQueries.viewer {#websql-executedQueries-viewer}

{% include [websql.executedQueries.viewer](../_roles/websql/executedQueries/viewer.md) %}

#### websql.savedQueries.viewer {#websql-savedQueries-viewer}

{% include [websql.savedQueries.viewer](../_roles/websql/savedQueries/viewer.md) %}

#### websql.executedQueries.editor {#websql-executedQueries-editor}

{% include [websql.executedQueries.editor](../_roles/websql/executedQueries/editor.md) %}

#### websql.savedQueries.editor {#websql-savedQueries-editor}

{% include [websql.savedQueries.editor](../_roles/websql/savedQueries/editor.md) %}

#### websql.executedQueries.admin {#websql-executedQueries-admin}

{% include [websql.executedQueries.admin](../_roles/websql/executedQueries/admin.md) %}

#### websql.savedQueries.admin {#websql-savedQueries-admin}

{% include [websql.savedQueries.admin](../_roles/websql/savedQueries/admin.md) %}

#### websql.auditor {#websql-auditor}

{% include [websql.auditor](../_roles/websql/auditor.md) %}

#### websql.viewer {#websql-viewer}

{% include [websql.viewer](../_roles/websql/viewer.md) %}

#### websql.user {#websql-user}

{% include [websql.user](../_roles/websql/user.md) %}

#### websql.editor {#websql-editor}

{% include [websql.editor](../_roles/websql/editor.md) %}

#### websql.admin {#websql-admin}

{% include [websql.admin](../_roles/websql/admin.md) %}

Подробнее в [{#T}](../websql/security/index.md).


## {{ wiki-full-name }} {#wiki-roles}

#### wiki.viewer {#wiki-viewer}

{% include [wiki-viewer](../_roles/wiki/viewer.md) %}

#### wiki.admin {#wiki-admin}

{% include [wiki-admin](../_roles/wiki/admin.md) %}


## Устаревшие роли {#deprecated-roles}

#### audit-trails.configViewer {#at-configviewer}

{% include [audit-trails.configviewer](../_roles/audit-trails/configViewer.md) %}

#### data-sphere.admin {#data-sphere-admin}

{% include [data-sphere.admin](../_roles/data-sphere/admin.md) %}

#### data-sphere.user {#data-sphere-user}

{% include [data-sphere.user](../_roles/data-sphere/user.md) %}

#### datasphere.admin {#datasphere-admin}

{% include [datasphere.admin](../_roles/datasphere/admin.md) %}

#### datasphere.user {#datasphere-user}

{% include [datasphere.user](../_roles/datasphere/user.md) %}

#### dspm.inspector {#dspm-inspector}

{% include [dspm.inspector](../_roles/dspm/inspector.md) %}

#### iot.auditor {#iot-auditor}

{% include [iot-auditor](../_roles/iot/auditor.md) %}

#### iot.devices.writer {#iot-devices-writer}

{% include [iot-devices-writer](../_roles/iot/devices/writer.md) %}

#### iot.editor {#iot-editor}

{% include [iot-editor](../_roles/iot/editor.md) %}

#### iot.registries.writer {#iot-registries-writer}

{% include [iot-registries-writer](../_roles/iot/registries/writer.md) %}

#### iot.viewer {#iot-viewer}

{% include [iot-viewer](../_roles/iot/viewer.md) %}


#### logging.admin {#logging-admin}

{% include [logging.admin](../_roles/logging/admin.md) %}

#### logging.editor {#logging-editor}

{% include [logging.editor](../_roles/logging/editor.md) %}

#### logging.reader {#logging-reader}

{% include [logging.reader](../_roles/logging/reader.md) %}

#### logging.viewer {#logging-viewer}

{% include [logging.viewer](../_roles/logging/viewer.md) %}

#### logging.writer {#logging-writer}

{% include [logging.writer](../_roles/logging/writer.md) %}

#### mdb.dataproc.agent {#mdb-dataproc-agent}

{% include [mdb.dataproc.agent](../_roles/mdb/dataproc/agent.md) %}

#### monitoring.admin {#monitoring-admin}

{% include [monitoring.admin](../_roles/monitoring/admin.md) %}

#### monitoring.editor {#monitoring-editor}

{% include [monitoring.editor](../_roles/monitoring/editor.md) %}

#### monitoring.viewer {#monitoring-viewer}

{% include [monitoring.viewer](../_roles/monitoring/viewer.md) %}

#### search-api.admin {#search-api-admin}

{% include [searchapi-admin](../_roles/search-api/admin.md) %}

#### search-api.auditor {#search-api-auditor}

{% include [searchapi-auditor](../_roles/search-api/auditor.md) %}

#### search-api.editor {#search-api-editor}

{% include [searchapi-editor](../_roles/search-api/editor.md) %}

#### search-api.executor {#search-api-executor}

{% include [searchapi-executor](../_roles/search-api/executor.md) %}

#### search-api.viewer {#search-api-viewer}

{% include [searchapi-viewer](../_roles/search-api/viewer.md) %}

#### serverless.containers.admin {#serverless-containers-admin-deprecated}

{% include [serverless.containers.admin](../_roles/serverless/containers/admin.md) %}

#### serverless.containers.editor {#serverless-containers-editor-deprecated}

{% include [serverless.containers.editor](../_roles/serverless/containers/editor.md) %}

#### serverless.containers.invoker {#serverless-containers-invoker-deprecated}

{% include [serverless.containers.invoker](../_roles/serverless/containers/invoker.md) %}

#### serverless.containers.viewer {#serverless-containers-viewer-deprecated}

{% include [serverless.containers.viewer](../_roles/serverless/containers/viewer.md) %}

#### serverless.eventrouter.admin {#serverless-eventrouter-admin}

{% include [serverless.eventrouter.admin](../_roles/serverless/eventrouter/admin.md) %}

#### serverless.eventrouter.auditor {#serverless-eventrouter-auditor}

{% include [serverless.eventrouter.auditor](../_roles/serverless/eventrouter/auditor.md) %}

#### serverless.eventrouter.editor {#serverless-eventrouter-editor}

{% include [serverless.eventrouter.editor](../_roles/serverless/eventrouter/editor.md) %}

#### serverless.eventrouter.supplier {#serverless-eventrouter-supplier}

{% include [serverless.eventrouter.supplier](../_roles/serverless/eventrouter/supplier.md) %}

#### serverless.eventrouter.viewer {#serverless-eventrouter-viewer}

{% include [serverless.eventrouter.viewer](../_roles/serverless/eventrouter/viewer.md) %}

#### serverless.functions.admin {#serverless-functions-admin}

{% include [serverless.functions.admin](../_roles/serverless/functions/admin.md) %}

#### serverless.functions.invoker {#serverless-functions-invoker}

{% include [serverless.functions.invoker](../_roles/serverless/functions/invoker.md) %}

#### serverless.mdbProxies.user {#serverless-mdbProxies-user}

{% include [serverless.mdbProxies.user](../_roles/serverless/mdbProxies/user.md) %}

#### vdi.admin {#vdi-admin}

{% include [vdi.admin](../_roles/vdi/admin.md) %}

#### vdi.auditor {#vdi-auditor}

{% include [vdi.auditor](../_roles/vdi/auditor.md) %}

#### vdi.desktopGroups.maintainer {#vdi-desktopGroups-maintainer}

{% include [vdi.desktopGroups.maintainer](../_roles/vdi/desktopGroups/maintainer.md) %}

#### vdi.desktopGroups.user {#vdi-desktopGroups-user}

{% include [vdi.desktopGroups.user](../_roles/vdi/desktopGroups/user.md) %}

#### vdi.editor {#vdi-editor}

{% include [vdi.editor](../_roles/vdi/editor.md) %}

#### vdi.viewer {#vdi-viewer}

{% include [vdi.viewer](../_roles/vdi/viewer.md) %}

#### yq.admin {#query-admin}

{% include [query.admin](../_roles/yq/admin.md) %}

#### yq.auditor {#query-auditor}

{% include [query.auditor](../_roles/yq/auditor.md) %}

#### yq.editor {#query-editor}

{% include [query.editor](../_roles/yq/editor.md) %}

#### yq.invoker {#query-invoker}

{% include [query.invoker](../_roles/yq/invoker.md) %}

#### yq.viewer {#query-viewer}

{% include [query.viewer](../_roles/yq/viewer.md) %}

{% include [clickhouse-disclaimer](../_includes/clickhouse-disclaimer.md) %}
