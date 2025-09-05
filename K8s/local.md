
## Tools

- k9s
- k3d
- kubectl
- helm

## Local with k3d

```sh
k3d cluster create mir-local-dev --kubeconfig-update-default --kubeconfig-switch-context -p "8081:80@loadbalancer"
k3d cluster create --config
```

```yaml
apiVersion: k3d.io/v1alpha3
kind: Simple
name: mir-local-dev
servers: 1
agents: 0
options:
  kubeconfig:
    updateDefaultKubeconfig: true
    switchCurrentContext: true
registries:
  #create:
  #  name: mir-registry
  config: |
    mirrors:
      "mir.registry.github":
        endpoint:
          - http://ghcr.io
    configs:
      mir.registry.github:
        auth:
          username: maxthom
          password: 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
```
