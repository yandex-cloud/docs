```mermaid
---
config:
  flowchart:
    defaultRenderer: elk
---
flowchart BT
    baremetal.editor --> baremetal.admin
    baremetal.viewer --> baremetal.user
    baremetal.user --> baremetal.editor
    baremetal.viewer --> baremetal.operator
    baremetal.operator --> baremetal.editor
    baremetal.auditor --> baremetal.viewer
```
