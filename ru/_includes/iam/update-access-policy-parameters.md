В параметре пути `resourceId` (`resource_id` в gRPC API) укажите идентификатор ресурса, для которого создана политика. В объекте `accessPolicyBinding` (`access_policy_binding` в gRPC API) передайте:

* `accessPolicyTemplateId` (`access_policy_template_id` в gRPC API) — идентификатор [шаблона политики с параметрами](../../iam/concepts/access-control/access-policies.md#customizable).
* `parameters` — новые значения параметров в виде пар «имя — значение». Имена параметров зависят от шаблона.
