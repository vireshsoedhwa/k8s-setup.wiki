```
kubectl create secret generic sopstest --from-literal=sops=hello -o yaml --dry-run=client > sops-test-secret.yml
```