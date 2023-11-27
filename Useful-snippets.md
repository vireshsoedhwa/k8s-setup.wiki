```
kubectl create secret generic sopstest --from-literal=sops=hello -o yaml --dry-run=client > sops-test-secret.yml
```

```
cat age.agekey | kubectl create secret generic sops-age --namespace=flux-system --from-file=age.agekey=/dev/stdin
```

```
flux bootstrap github \
  --components source-controller,kustomize-controller,helm-controller,notification-controller \
  --components-extra=image-reflector-controller,image-automation-controller \
  --owner=$GITHUB_USER \
  --repository=fleet-infra \
  --branch=main \
  --path=clusters/tankk8s \
  --read-write-key \
  --personal \
  --interval 24h 
```

```
sops -e --encrypted-regex '^(data|stringData)$' --age <age pubkey> -i test.yaml
```