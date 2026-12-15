```bash
kubectl patch modelgalleryconfig main --type=merge -p '{"spec":{"enabled":false}}'
kubectl wait --for=delete componentinstallation/model-gallery-main --timeout=30m
```
