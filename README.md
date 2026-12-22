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

## Troubleshooting GHCR DNS failures on local kind

If `kubectl describe pod -n default -l app=myapi` shows
`lookup ghcr.io on 172.18.0.1:53: server misbehaving`, the node failed to
resolve the registry name before authentication. Compare the host and node
after changing networks or VPNs.

```sh
getent hosts ghcr.io
docker exec kind-control-plane getent hosts ghcr.io
```

When the host resolved GHCR but the node could not, restarting Docker fixed
this on our Arch Linux workstation. Stale DNS is one possible cause. This
can affect Docker networking outside kind too.

Restarting Docker can interrupt **all local containers**, including the
cluster. When it is safe to interrupt them, run the following and wait for
the node to be ready before checking the pod events again.

```sh
sudo systemctl restart docker
kubectl get nodes
kubectl -n default describe pod -l app=myapi
```

Kubernetes retries failed pulls automatically. Check for a successful pull
or a new error. A registry authorization error needs a separate fix.
