# Coraza WAF lab on OpenShift Local

Create a harmless header rule in Coraza Rules Studio and observe it at an Istio ingress gateway. Two URLs lead to the same echo service. The direct URL is a control for this local exercise. The protected URL goes through Envoy, where Coraza evaluates the policy.

## 1. Prepare the cluster

On Windows or macOS, install OpenShift Local and the oc CLI for your operating system and CPU, Git and Helm 3. On macOS, choose the bundle for your processor. Set up and start CRC with the OpenShift preset and sign in to the local cluster as an administrator. On an existing cluster, start with the checks below. Run commands from the root of this repository, one line at a time.

```sh
oc whoami --show-server
oc version
oc get csv -n openshift-operators
oc get crd gatewayclasses.gateway.networking.k8s.io
oc get istio
```

The lab was provisioned on OpenShift Local 5.0.0, Kubernetes 1.36.5, with Red Hat OpenShift Service Mesh 3 operator 3.5.1. On a fresh cluster, install **Red Hat OpenShift Service Mesh 3** from the console operator catalog and wait for its installation to succeed. Its Istio API and the Kubernetes Gateway API must both be available. The lab creates the default Istio control plane using version v1.31.4. If you already manage a default control plane, inspect its version and gateway class before reusing it. Applying the mesh stage updates that shared resource.

## 2. Establish two working paths

```sh
oc apply -k baseline
oc rollout status deployment/echo -n coraza-waf-lab
oc apply -k mesh
oc rollout status deployment/istiod -n istio-system
oc get gatewayclass istio
oc apply -k gateway
oc wait --for=condition=Programmed gateway.gateway.networking.k8s.io/coraza-gateway -n coraza-waf-lab --timeout=180s
oc get route -n coraza-waf-lab
```

If istiod is still being created, wait for the deployment to appear before repeating its rollout check. Use the hostnames printed by the last command if your app domain differs. The following examples use macOS `curl`. In Windows PowerShell, use `curl.exe` with the same arguments. The proxy exclusion applies only to these test requests.

```sh
curl --noproxy "*" -i http://echo-coraza-waf-lab.apps-crc.testing/
curl --noproxy "*" -i -H "X-Lab-Block: yes" http://protected-coraza-waf-lab.apps-crc.testing/
```

Both should return 200 and `hello-world`. The protected response should also show `server: istio-envoy`. Routing through Envoy establishes the baseline for testing enforcement.

## 3. Install the Coraza Kubernetes Operator

Use the chart from the upstream Git tag. Clone it next to this repository. On repeat runs, reuse that checkout. The explicit image tag selects the released controller. The namespace option lets Helm create the namespace once.

```sh
git clone --branch v0.5.0 --depth 1 https://github.com/networking-incubator/coraza-kubernetes-operator.git ../coraza-operator-v0.5.0
helm upgrade --install coraza ../coraza-operator-v0.5.0/charts/coraza-kubernetes-operator --namespace coraza-system --create-namespace --set createNamespace=false --set openshift.enabled=true --set istio.revision=default --set-string image.tag=v0.5.0
oc rollout status deployment/coraza-coraza-kubernetes-operator -n coraza-system
oc apply -n coraza-waf-lab -f policy/starter.yaml
oc get engine,ruleSet -n coraza-waf-lab -o yaml
```

The starter contains a RuleSource that turns the engine on, a RuleSet referencing that source, and an Engine targeting the lab gateway. Check their status conditions and repeat the protected request. The starter should allow it.

## 4. Author the policy

Run the editor in the lab namespace and forward its port to your laptop. Leave the forwarding terminal open while using the GUI. Run subsequent oc commands in a second terminal.

```sh
oc apply -f studio/deployment.yaml
oc rollout status deployment/rules-studio -n coraza-waf-lab
oc port-forward -n coraza-waf-lab deployment/rules-studio 8080:8080
```

1. Open http://localhost:8080 and import `policy/starter.yaml`. Select the rule set named **lab**.
2. Create a virtual patch with identifier **lab-header** and summary **Block marked lab requests**. Choose a header value condition, enter **X-Lab-Block**, select **equals**, and enter **yes**. Choose the deny action with status **403**.
3. Preview the generated SecLang. Look for `REQUEST_HEADERS:X-Lab-Block`, `@streq yes`, and `phase:1`. Phase 1 inspects request headers before forwarding to echo.
4. Export the new RuleSource and updated RuleSet. Save the download as `policy/my-export.yaml` and apply it with the lab namespace. To reproduce the exercise with the supplied reference, substitute `policy/reference.yaml`. That file was generated with the Studio project's virtual-patch builder and YAML export functions at commit `fde953b41133b092e5f19d2ac78918791fc59955`.

```sh
oc apply -n coraza-waf-lab -f policy/my-export.yaml
oc get rulesource,ruleset,engine -n coraza-waf-lab
```

## 5. Test, then reverse the change

The gateway polls for changes every 30 seconds in the tested setup. Allow a full polling cycle after applying or resetting the rule. Run all three requests.

```sh
curl --noproxy "*" -i http://protected-coraza-waf-lab.apps-crc.testing/
curl --noproxy "*" -i -H "X-Lab-Block: yes" http://protected-coraza-waf-lab.apps-crc.testing/
curl --noproxy "*" -i -H "X-Lab-Block: yes" http://echo-coraza-waf-lab.apps-crc.testing/
```

Expected results in order are **200, 403, 200**. A 503 or a timeout is a failed test. Inspect `oc describe engine lab -n coraza-waf-lab`, the operator logs in `coraza-system`, and the gateway logs in `coraza-waf-lab` before attributing a response to the rule.

```sh
oc apply -n coraza-waf-lab -f policy/starter.yaml
```

Repeat the marked request on the protected URL. It should return 200 once the gateway loads the starter RuleSet. The generated source can remain in the namespace because the starter RuleSet no longer references it. To repeat, apply the export again.

## Cleanup and Git

Stop port forwarding with Ctrl+C. To remove the dedicated exercise namespace and everything inside it, run `oc delete namespace coraza-waf-lab`. The Service Mesh and Coraza installations are shared cluster resources. Only on a dedicated cluster where you intend to remove them, use `helm uninstall coraza -n coraza-system` and remove the lab-created Istio instance with `oc delete istio default`.

To publish this local repository later, create an empty remote, run `git remote add origin YOUR_REMOTE_URL`, then `git push -u origin main`. On another computer, clone that remote, enter its directory, and start at step 1.

