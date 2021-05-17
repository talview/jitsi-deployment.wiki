
Base [Architecture](https://github.com/talview/jitsi-deployment/blob/master/docs/architecture/architecture.md) 

## Upstream diffs

* Adding support for longer strings for secrets - [#5549004](https://github.com/talview/jitsi-deployment/commit/5549004cb3aff72d1c819a1f19e1e87a92c09e38)
* Fixes `HPA` pod metric `averageValue` [#82d0270](https://github.com/talview/jitsi-deployment/commit/82d02708f41b4a07529df1866a4b0db32e756ecc)
* Updates `ImagePullPolicy` to `IfNotPresent` [#ca34602](https://github.com/talview/jitsi-deployment/commit/ca3460213439bc3e476651f40bcb4584824b804d)
* Removes Sync Pod Name `DecoratorController` and hook [#3d79bb7](https://github.com/talview/jitsi-deployment/commit/3d79bb7f63fdc7401d479e51bec718c38e2df83d)  - _Optional_

## Patches specific to talview/ labs  [#eb688ab](https://github.com/talview/jitsi-deployment/commit/eb688ab4649ee2602e6e776f333c654d60db6ff9)  

* Disable big-blue-button related config files in the project
* Set `XMPP` domain and other project domains to `*.labs.talview.com` (Can change to any other base)
* Disables HA-Proxy Ingress, Labs already has `cert-manager`, `nginx-ingress` setup so don't need to setup the ha-proxy ingress ( still need Ha proxy to route traffic )


## Setup Sequence
1. Initialize a new/existing cluster (2x8 cores ) should be more than sufficient for dev) . Resource limits in production overlay is currently actually for dev (change 2000m -> 8000m for  prod)
2. The nodes need to be labeled with topology zone [1] with setup multi-zone clusters [2], Annotating nodes with actual separate regions are not required , DO does not allow setting this, Simply labeling the node with region topology key works

```shell
   kubectl label node node-name topology.kubernetes.io/zone=ZONE_2
   kubectl label node node-name topology.kubernetes.io/zone=ZONE_1
```
3. Generate passwords using `gen-passwords.sh` - [#1ce624a](https://github.com/talview/jitsi-deployment/commit/1ce624a)
4. Run `secrets.sh .env production`
5. Setup the base ingress/ routing / logging/ monitoring controlling panes . There are some limitations for `linkerd` working with `DecoratorContoller`, keep any sidecar config to minimum .
7. Setup `base/ops/metacontroller` using `kustomize` [3], `MetaController` add-on is automatically installed as part of the `kustomize` build ( project uses `GCP/metacontroller:0.4.0` current mainline is `metacontroller/metacontroller:1.5.8` ) use from project only
8. Setup `overlays/production` using `kustomize` [3]
9. Setup `base/ops/loadbalancer` using `kustomize` [3]
10. The final setup should include services for each JVB with `NodePorts` generated automatically by `metacontroller`
11. Route traffic via the ingress to `haproxy` svc. 

## Notes: 
1. Currently UDP workflow is setup this way, TCP setup patches require update from version `4548-1` to `5142-1` to setup `JVB_TCP_HARVESTER_DISABLED` correctly
2. `DOCKER_HOST_ADDRESS` doesn't work as status.hostIP will give the private IP address of the node usually depending on the provider setup may need to be set manually to public IP of `LoadBalancer`
3. Mixed traffic routing is available in alpha behind a flag from 1.20+ [kubernetes#1435](https://github.com/kubernetes/enhancements/issues/1435)
4. Setting up behind NAT the same svc endpoint need not be used for both UDP/TCP. Limitation for one type of protocol is only in `LoadBalancer` service. NodePorts can use fixed public IP for Azure LB configured for Egress with `AKS` for UDP TCP can be either that or a separate IP
5. Azure has IP prefix Support now [4]. Single Range can be used for easier firewall management for customers.
 

***


## References 
1. https://kubernetes.io/docs/reference/labels-annotations-taints/#topologykubernetesiozone
2. https://docs.microsoft.com/en-us/azure/aks/availability-zones
3. `kustomize build . | kubectl apply -f -`  Dump the build output and review all resources before doing applying, if the config is not understood fully shouldn't be used.
4. https://docs.microsoft.com/en-us/azure/virtual-network/public-ip-address-prefix#why-create-a-public-ip-address-prefix