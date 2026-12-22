# MyApi on kind

Kubernetes pulls the image specified in `manifests/deployment.yaml` from GHCR when it is missing on the node. For a private package, configure a GHCR image pull secret in the `default` namespace and reference it in the pod spec.

Push the contents of MyApiInfra to the Git repository named in application.yaml, or change repoURL to the actual repository before applying. Argo CD needs read access to the default branch.

```sh
cd /home/hadi/test/MyApiInfra
kubectl apply -f application.yaml
```

Once Argo CD has synced the app, run the following and open http://localhost:8080.

```sh
kubectl -n default port-forward svc/myapi 8080:80
```

For a local test before publishing the Git repository, use `kubectl -n default apply -f manifests/` instead of applying application.yaml.

To deploy another version, update the commit SHA in the Deployment image tag and push the change to the GitOps repository. The volume survives pod replacement. Deleting the kind cluster removes local data.
