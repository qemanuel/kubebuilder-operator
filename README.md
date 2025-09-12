# kubebuilder-operator

## Develop
- Init Kubebuilder project: <br>
`kubebuilder init --domain tutorial.kubebuilder.io --repo github.com/qemanuel/kubebuilder-operator`
- Add API to Kubebuilder project: <br>
`kubebuilder create api --group batch --version v1 --kind CronJob`
- Add admission webhook to Kubebuilder project: <br>
`kubebuilder create webhook --group batch --version v1 --kind CronJob --defaulting --programmatic-validation`
- Generate CRDs and manifests: <br>
`make manifests`
- Run the controllers locally: <br>
`ENABLE_WEBHOOKS=false make run`
- Build controllers OCI artifact locally: <br>
`make docker-build IMG=kubebuilder/cronjob:test`
- Install CRDs in the cluster, without deploying the controller: <br>
`make install`
- Deploy the controllers in the cluster: <br>
`make deploy IMG=kubebuilder/cronjob:test`

## Setup KinD cluster
- Create KinD cluster from config file: <br>
`kind create cluster --config hack/kind.yaml`
- Load local OCI artifact to KinD cluster: <br>
`kind load docker-image kubeuilder/cronjob:test`
- Install Cert-Manager (required for admission Webhooks): <br>
`helm install cert-manager oci://quay.io/jetstack/charts/cert-manager --version v1.18.2 -n cert-manager --create-namespace --set crds.enabled=true`

## Cleanup
- Undeploy controllers from cluster: <br>
`make undeploy`
- Uninstall CRDs from cluster: <br>
`make uninstall`
- Uninstall Cert Manager: <br>
`helm uninstall -n cert-manager cert-manager`
- Delete KinD cluster: <br>
`kind delete cluster`