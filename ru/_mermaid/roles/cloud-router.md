```mermaid
flowchart BT
    cloud-router.auditor --> cloud-router.viewer
    cloud-router.viewer --> cloud-router.prefixEditor
    cloud-router.viewer --> cloud-router.policyEditor
    cloud-router.prefixEditor --> cloud-router.editor
    cloud-router.policyEditor --> cloud-router.editor
    cloud-router.editor --> cloud-router.admin
```
