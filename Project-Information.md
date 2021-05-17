# Installation  
Base [Architecture](https://github.com/talview/jitsi-deployment/blob/master/docs/architecture/architecture.md) 

## Upstream diffs

* Adding support for longer strings for secrets - [5549004](https://github.com/talview/jitsi-deployment/commit/5549004cb3aff72d1c819a1f19e1e87a92c09e38)
* Fixes `HPA` pod metric `averageValue` [2] 
* Updates `ImagePullPolicy` to `IfNotPresent` [3] 
* Removes Sync Pod Name `DecoratorController` and hook [4] - Optional

## Patches specific to talview/ labs [5] which do the following
* Disable big-blue-button related config files in the project
* Set `XMPP` domain and other project domains to `*.labs.talview.com` (Can change to any other base)
* Disables HA-Proxy Ingress, Labs already has `cert-manager`, `nginx-ingress` setup so don't need to setup the ha-proxy ingress ( still need Ha proxy to route traffic )

In addition to standard k8s cluster, The nodes need to be labeled with topology keys [7] for zone or setup multi-zone clusters [6] or change the topology selector to something else for `nodeAffinitiy`

## Setup Sequence
* Initialize a new/existing cluster (2x8 cores ) should be more than sufficient for dev) . Resource limits in production overlay is currently actually for dev (change 2000m -> 8000m for  prod)
* Annotate nodes actual separate regions are not required , DO does not allow setting this, I simply label the node with region topology key
* Generate passwords using `gen-passwords.sh` [9], 
* Run `secrets.sh .env production`
* Setup your base ingress/ routing / logging/ monitoring controlling panes ( There are some limitations for `linkerd` working with `DecoratorContoller`, keep any sidecar config to minimum )
* Setup `base/ops/metacontroller` using `kustomize` [8], `MetaController` add-on is automatically installed as part of the `kustomize` build ( project uses `GCP/metacontroller:0.4.0` current mainline is `metacontroller/metacontroller:1.5.8` ) use from project only
* Setup `overlays/production` using `kustomize` [8]
* Setup `base/ops/loadbalancer` using `kustomize` [8]
* Your final setup should include services for each JVB with `NodePorts` generated automatically by `metacontroller`
* Route traffic via your ingress to `haproxy` svc. 

## Notes: 
 Currently UDP workflow is setup this way, TCP setup patches require update from version `4548-1` to `5142-1` to setup `JVB_TCP_HARVESTER_DISABLED` correctly

## References 
* [1] https://github.com/hpi-schul-cloud/jitsi-deployment/pull/36
* [2] https://github.com/hpi-schul-cloud/jitsi-deployment/pull/38
* [3] https://github.com/hpi-schul-cloud/jitsi-deployment/pull/39
* [4] https://github.com/hpi-schul-cloud/jitsi-deployment/pull/40
* [5] https://github.com/talview/jitsi-deployment/commit/eb688ab4649ee2602e6e776f333c654d60db6ff9
* [6] https://docs.microsoft.com/en-us/azure/aks/availability-zones
* [7] `kubectl label node node-name topology.kubernetes.io/zone=ZONE_2`  and `kubectl label node node-name topology.kubernetes.io/zone=ZONE_1`
* [8] `kustomize build . | kubectl apply -f -`  Dump the build output and review all resources before doing applying, if you don't understand a config fully you should not use it.
* [9] https://github.com/talview/jitsi-deployment/commit/1ce624a