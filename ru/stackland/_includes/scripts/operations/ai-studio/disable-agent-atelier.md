```bash
kubectl patch agentatelierconfig main --type=merge -p '{"spec":{"enabled":false}}'
kubectl wait --for=delete componentinstallation/agent-atelier-main --timeout=30m
```
