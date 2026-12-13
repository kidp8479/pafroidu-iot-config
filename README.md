# pafroidu-iot-config

Configuration repository of part 3 of the 42 project Inception of Things.
Argo CD, running in a K3d cluster, watches this repository (branch `main`)
and deploys its manifests into the namespace `dev`.

| File              | Content                                                                 |
| ----------------- | ----------------------------------------------------------------------- |
| `deployment.yaml` | Deployment of `wil42/playground` (one pod) and its Service on port 8888 |

Argo CD only applies the YAML files: this README is ignored.

## Change the version of the app

```bash
sed -i 's/wil42\/playground\:v1/wil42\/playground\:v2/g' deployment.yaml
git commit -am "v2" && git push
```

Argo CD sees the new commit within a few minutes (or at once with Refresh
in its UI) and replaces the pod: `curl http://localhost:8888/` then answers
`{"status":"ok", "message": "v2"}`. Switch back to v1 the same way.

The cluster, Argo CD and the `Application` that points to this repository
are set up by the `p3/` folder of the project repository
(42-Inception-of-Things): see its `p3/README.md`.
