# Coraza WAF lab on OpenShift Local

This lab was inspired by [Coraza Rules Studio](https://github.com/michaelalang/coraza-rules-studio) by [michaelalang](https://github.com/michaelalang). Its graphical editor generates rules in SecLang, the ModSecurity rule language supported by Coraza. The protected OpenShift Route sends requests to the Istio ingress gateway, where the Envoy proxy runs Coraza as a WebAssembly (Wasm) filter. The filter blocks requests carrying `X-Lab-Block: yes`. Envoy forwards allowed requests to the echo service. The direct Route reaches the same service for comparison.

## Prerequisites

- OpenShift Local with cluster-admin access, Gateway API v1 and a ready Service Mesh 3 Istio control plane with revision `default` and an accepted `istio` GatewayClass.
- Git, oc, Helm 3 and curl. Run commands from the repository root.
- Tested with OpenShift 5.0.0, Kubernetes 1.36.5 and Service Mesh operator 3.5.1 and Istio v1.31.4.

## 1. Deploy echo and the gateway

```sh
oc apply -k baseline
oc rollout status deployment/echo -n coraza-waf-lab
oc get gatewayclass istio
oc apply -k gateway
oc wait --for=condition=Programmed gateway.gateway.networking.k8s.io/coraza-gateway -n coraza-waf-lab --timeout=180s
oc get route -n coraza-waf-lab
```

Use the route hosts printed above if your cluster domain differs.

```sh
curl --noproxy "*" -i http://echo-coraza-waf-lab.apps-crc.testing/
curl --noproxy "*" -i -H "X-Lab-Block: yes" http://protected-coraza-waf-lab.apps-crc.testing/
```

Expect `200 hello-world` from both routes and `server: istio-envoy` on the protected route.

## 2. Install the Coraza Kubernetes Operator

Clone the pinned operator release once.

```sh
git clone --branch v0.5.0 --depth 1 https://github.com/networking-incubator/coraza-kubernetes-operator.git ../coraza-operator-v0.5.0
helm upgrade --install coraza ../coraza-operator-v0.5.0/charts/coraza-kubernetes-operator --namespace coraza-system --create-namespace --set createNamespace=false --set openshift.enabled=true --set istio.revision=default --set-string image.tag=v0.5.0
oc rollout status deployment/coraza-coraza-kubernetes-operator -n coraza-system
oc apply -n coraza-waf-lab -f policy/starter.yaml
oc get engine,ruleSet -n coraza-waf-lab -o yaml
```

The starter enables Coraza on the gateway with an empty blocking policy.

## 3. Author the policy

Keep the port-forward running while using Studio.

```sh
oc apply -f studio/deployment.yaml
oc rollout status deployment/rules-studio -n coraza-waf-lab
oc port-forward -n coraza-waf-lab deployment/rules-studio 8080:8080
```

1. Open http://localhost:8080, import `policy/starter.yaml` and select RuleSet `lab`.
2. Create virtual patch `lab-header`. Set header `X-Lab-Block` **equals** `yes`, action **deny**, HTTP **403**.
3. Preview the phase-1 SecLang rule and download the YAML as `policy/my-export.yaml`. To replay the tested policy, use [policy/reference.yaml](policy/reference.yaml), generated with the [Rules Studio builder and YAML exporter](https://github.com/michaelalang/coraza-rules-studio/tree/fde953b41133b092e5f19d2ac78918791fc59955/js).

```sh
oc apply -n coraza-waf-lab -f policy/my-export.yaml
oc get rulesource,ruleset,engine -n coraza-waf-lab
```

## 4. Test, then reverse the change

Allow 30 seconds for the gateway to reload after each policy change.

```sh
curl --noproxy "*" -i http://protected-coraza-waf-lab.apps-crc.testing/
curl --noproxy "*" -i -H "X-Lab-Block: yes" http://protected-coraza-waf-lab.apps-crc.testing/
curl --noproxy "*" -i -H "X-Lab-Block: yes" http://echo-coraza-waf-lab.apps-crc.testing/
```

Expected HTTP status codes, in order: **200, 403, 200**.

```sh
oc apply -n coraza-waf-lab -f policy/starter.yaml
```

Repeat the marked request on the protected route. Expect **200** after reload.

## Cleanup and Git

Delete the lab workloads with `oc delete namespace coraza-waf-lab`. To remove shared components on a dedicated cluster, run `helm uninstall coraza -n coraza-system`.

To publish, run `git remote add origin YOUR_REMOTE_URL` and `git push -u origin main`.
