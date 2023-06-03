```
kubectl create secret generic sopstest --from-literal=sops=hello -o yaml --dry-run=client > sops-test-secret.yml
```

```
cat age.agekey | kubectl create secret generic sops-age --namespace=flux-system --from-file=age.agekey=/dev/stdin
```