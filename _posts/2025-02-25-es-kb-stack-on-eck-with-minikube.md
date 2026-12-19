---
title: "How to setup an ES-KB elastic stack on ECK using Minikube & docker"
date: 2025-02-25 10:34:59 +0000
gist: https://gist.github.com/mlliarm/e305d744bc116d45a75d5ef5c9d72a87
---

{% raw %}
## Contents {#contents}

- `1.` [Motivation](#motivation)
- `2.` [GCE VM (optional)](#gce-vm)
- `3.` [Docker](#docker)
- `4.` [Minikube](#minikube)
- `5.` [ECK](#eck)
- `6.` [ES-KB stack](#es-kb-stack)
- `7.` [Interact with Elasticsearch](#interact-with-elasticsearch)
- `8.` [Interract with Kibana](#interact-with-kibana)
- `9.` [Shutdown minikube cluster](#shutdown-minikube-cluster)
- `10.` [Cleanup GCE VM (optional)](#cleanup-gce-vm)
- `11.` [References](#references)

## [1. Motivation](#contents) {#motivation}

- It's faster setting up an ECK + ES-KB stack for troubleshooting ES/KB issues than creating an ECH deployment
- Once you've set it up, you keep it, and the second time you need to use it for troubleshooting takes even less time
- Saving costs from creating an ECH deployment

## [2. GCE VM](#contents) {#gce-vm}

As I want to show how to use it locally with Minikube, we won't use a GKE cluster but instead we'll install Minikube in a GCE instance able to handle an ES and a KB pod.

The process for installing it in your local pc is the same steps from `3` till `9`. 

Using a GCE VM because I want to set it up in a fresh system.

- GCE Instance type: `E2 > e2-standard-4` (4 vCPU, 2 core, 16GB RAM). Only for demonstration, for real use, you'll  probably need more vCPUs.

- OS: Debian 12
- Disk size: 30 GB

## [3. Docker](#contents) {#docker}

**Note**: users that have already Docker (or Docker Desktop) installed, skip this section straight to installing Minikube.

Upgrade OS packages:

```bash
sudo apt update && sudo apt upgrade -y
```

Install Docker engine based on your OS as per <https://docs.docker.com/engine/install/>.

Install Docker engine in Debian (our example): <https://docs.docker.com/engine/install/debian/#install-using-the-repository>

a) Setup apt repository

```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

b) Install docker

```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

c) Add your user to the 'docker' group [docs](https://docs.docker.com/engine/install/linux-postinstall/), or else you'll have issues running Minikube next:

```bash
sudo usermod -aG docker $USER && newgrp docker
```

d) Test docker by creating a container:

```bash
docker run hello-world
```

## [4. Minikube](#contents) {#minikube}

[Download](https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fbinary+download) and install Minikube as an APT package:

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube_latest_amd64.deb
sudo dpkg -i minikube_latest_amd64.deb
```

In order to create a Minikube Kubernetes cluster named `es-kb-8173` simply run:

```bash
minikube start -p es-kb-8173
```

or to specify the memory allocated for the node ([minimum requirements](https://minikube.sigs.k8s.io/docs/faq/#:~:text=Copy-,What%20is%20the%20minimum%20resource%20allocation%20necessary%20for%20a%20Knative%20setup%20using%20minikube%3F,-Please%20allocate%20sufficient)):

```bash
minikube start -p es-kb-8173 --memory 8gb
```

To view the pods without having installed `kubectl` (or [install it locally from here](https://kubernetes.io/docs/tasks/tools/#kubectl)):

```bash
alias k='minikube -p es-kb-8173 kubectl -- '
```

and you should see something like the following at this point:

```
$ k get pods -A
NAMESPACE     NAME                                 READY   STATUS    RESTARTS      AGE
kube-system   coredns-668d6bf9bc-x6zfs             1/1     Running   1 (49s ago)   63s
kube-system   etcd-es-kb-8173                      1/1     Running   0             67s
kube-system   kube-apiserver-es-kb-8173            1/1     Running   0             67s
kube-system   kube-controller-manager-es-kb-8173   1/1     Running   0             67s
kube-system   kube-proxy-px2gk                     1/1     Running   0             63s
kube-system   kube-scheduler-es-kb-8173            1/1     Running   0             67s
kube-system   storage-provisioner                  1/1     Running   1 (32s ago)   65s
```

Enable metrics server to see metrics if you do `k top pods -A`:

```bash
minikube dashboard
```

Wait for it to try to open a browser, kill that with CTRL+C and type to enable metrics server:

```bash
minikube -p es-kb-8173 addons enable metrics-server
```

Now you should see the following pods:

```
$ k get pods -A
NAMESPACE              NAME                                         READY   STATUS    RESTARTS        AGE
kube-system            coredns-668d6bf9bc-x6zfs                     1/1     Running   1 (4m33s ago)   4m47s
kube-system            etcd-es-kb-8173                              1/1     Running   0               4m51s
kube-system            kube-apiserver-es-kb-8173                    1/1     Running   0               4m51s
kube-system            kube-controller-manager-es-kb-8173           1/1     Running   0               4m51s
kube-system            kube-proxy-px2gk                             1/1     Running   0               4m47s
kube-system            kube-scheduler-es-kb-8173                    1/1     Running   0               4m51s
kube-system            metrics-server-7fbb699795-whw7c              1/1     Running   0               8s
kube-system            storage-provisioner                          1/1     Running   1 (4m16s ago)   4m49s
kubernetes-dashboard   dashboard-metrics-scraper-5d59dccf9b-j7g6m   1/1     Running   0               36s
kubernetes-dashboard   kubernetes-dashboard-7779f9b69b-mgx9t        1/1     Running   0               36s
```

Install [k9s](https://github.com/derailed/k9s) for better k8s cluster management and visualization:

a) Install [homebrew](https://brew.sh/):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**NOTE**:

Don't  miss the following instructions to setup brew on your Debian/Ubuntu:

```
- Run these commands in your terminal to add Homebrew to your PATH:
    echo >> /home/$USER/.bashrc
    echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> /home/$USER/.bashrc
    eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
- Install Homebrew's dependencies if you have sudo access:
    sudo apt-get install build-essential
  For more information, see:
    https://docs.brew.sh/Homebrew-on-Linux
- We recommend that you install GCC:
    brew install gcc
- Run brew help to get started
- Further documentation:
    https://docs.brew.sh
```

b) Install k9s

```bash
brew install derailed/k9s/k9s
```

Test it out:

```bash
k9s -A
```

should return something like:

![image](https://gist.github.com/user-attachments/assets/be5d14e0-9175-4f75-bb2f-a4d6c281668f)


## [5. ECK](#contents) {#eck}

From: <https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-deploy-eck.html>

Apply CRDs:

```bash
k create -f https://download.elastic.co/downloads/eck/2.16.1/crds.yaml
```

Apply Elastic operator:

```bash
k apply -f https://download.elastic.co/downloads/eck/2.16.1/operator.yaml
```

## [6. ES-KB stack](#contents) {#es-kb-stack}

Copy paste the following into `es-kb-8173.yaml`:

```yaml
apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: es8173
spec:
  version: 8.17.3
  nodeSets:
  - name: default
    count: 1
    config:
      node.store.allow_mmap: false
---
apiVersion: kibana.k8s.elastic.co/v1
kind: Kibana
metadata:
  name: kibana8173
spec:
  version: 8.17.3
  count: 1
  elasticsearchRef:
    name: es8173
```

Apply the ES-KB manifest:

```bash
kubectl apply -f es-kb-8173.yaml
```
After ~5 mins you should see something like in k9s:

![image](https://gist.github.com/user-attachments/assets/7fa2281f-a5af-47f3-a2a3-56c496765244)


## [7. Interact with Elasticsearch](#contents) {#interact-with-elasticsearch}

Get secrets

```bash
k get secrets
```

Get password for `elastic` user & store it in the variable `PASSWORD`. You'll use this later also to login to Kibana UI.

```bash
PASSWORD=$(k get secret es8173-es-elastic-user  -o go-template='{{.data.elastic | base64decode}}')

echo $PASSWORD
```

Open another CLI terminal or tmux subwindow and do a `k port-forward <ES-pod> 9200`:

```bash
k port-forward es8173-es-default-0 9200
```

Now you can send curl requests to your Elasticsearch cluster that runs in Minikube & ECK:

```bash
curl -u "elastic:$PASSWORD" -k -XGET "https://localhost:9200/_cluster/health" | jq
```

this should return something like:

```json
{
  "cluster_name": "es8173",
  "status": "green",
  "timed_out": false,
  "number_of_nodes": 1,
  "number_of_data_nodes": 1,
  "active_primary_shards": 30,
  "active_shards": 30,
  "relocating_shards": 0,
  "initializing_shards": 0,
  "unassigned_shards": 0,
  "unassigned_primary_shards": 0,
  "delayed_unassigned_shards": 0,
  "number_of_pending_tasks": 0,
  "number_of_in_flight_fetch": 0,
  "task_max_waiting_in_queue_millis": 0,
  "active_shards_percent_as_number": 100
}
```

Enable trial mode to access all features of Elasticsearch

```bash
curl -u "elastic:$PASSWORD" -k -XPOST "https://localhost:9200/_license/start_trial?acknowledge=true"
```

## [8. Interract with Kibana](#contents) {#interact-with-kibana}

Get the Kibana pod name

```bash
$ k get pods
NAME                             READY   STATUS    RESTARTS      AGE
es8173-es-default-0              1/1     Running   2 (27h ago)   2d
kibana8173-kb-76649fb554-g2vtp   1/1     Running   2 (27h ago)   2d
```

Port-forward Kibana port `5601`

```bash
k port-forward kibana8173-kb-76649fb554-g2vtp 5601
```

Send a curl request to Kibana

```bash
curl -u "elastic:$PASSWORD" -k -XGET "https://localhost:5601/api/status" | jq
```

<details markdown="1">
<summary>[Response]</summary>
  
```json
  {
  "name": "kibana8173",
  "uuid": "25c6b136-d9e9-4d1d-bf05-706731d2b7fc",
  "version": {
    "number": "8.17.3",
    "build_hash": "faabb4e47ac99b6f367713ef845613b7313914b8",
    "build_number": 80852,
    "build_snapshot": false,
    "build_flavor": "traditional",
    "build_date": "2025-02-28T12:10:03.510Z"
  },
  "status": {
    "overall": {
      "level": "available",
      "summary": "All services and plugins are available"
    },
    "core": {
      "elasticsearch": {
        "level": "available",
        "summary": "Elasticsearch is available",
        "meta": {
          "warningNodes": [],
          "incompatibleNodes": []
        }
      },
      "savedObjects": {
        "level": "available",
        "summary": "SavedObjects service has completed migrations and is available",
        "meta": {
          "migratedIndices": {
            "migrated": 0,
            "skipped": 0,
            "patched": 7
          }
        }
      }
    },
    "plugins": {
      "alerting": {
        "level": "available",
        "summary": "Alerting is (probably) ready",
        "reported": true
      },
      "triggersActionsUi": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "transform": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "stackConnectors": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "integrationAssistant": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "stackAlerts": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "ruleRegistry": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "cases": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "timelines": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "sessionView": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "kubernetesSecurity": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "threatIntelligence": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "observabilityShared": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "observabilityAiAssistantManagement": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "metricsDataAccess": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "logsShared": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "upgradeAssistant": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "inventory": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "aiops": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "discover": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "reporting": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "canvas": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "ml": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "searchPlayground": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "searchInferenceEndpoints": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "searchAssistant": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "elasticAssistant": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "logsExplorer": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "osquery": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "indexManagement": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "rollup": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "remoteClusters": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "crossClusterReplication": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "indexLifecycleManagement": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "esql": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "enterpriseSearch": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "datasetQuality": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "dataQuality": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "cloudSecurityPosture": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "cloudDefend": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "securitySolution": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "securitySolutionEss": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "exploratoryView": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "observability": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "uptime": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "slo": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "synthetics": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "observabilityLogsExplorer": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "observabilityOnboarding": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "observabilityAIAssistantApp": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "discoverEnhanced": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "links": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "infra": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "monitoring": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "logstash": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "apm": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "ux": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "fleet": {
        "level": "available",
        "summary": "Fleet is available",
        "reported": true
      },
      "urlForwarding": {
        "level": "available",
        "summary": "All services are available"
      },
      "unifiedHistogram": {
        "level": "available",
        "summary": "All services are available"
      },
      "uiActions": {
        "level": "available",
        "summary": "All services are available"
      },
      "translations": {
        "level": "available",
        "summary": "All services are available"
      },
      "share": {
        "level": "available",
        "summary": "All services are available"
      },
      "searchConnectors": {
        "level": "available",
        "summary": "All services are available"
      },
      "screenshotMode": {
        "level": "available",
        "summary": "All services are available"
      },
      "savedObjectsFinder": {
        "level": "available",
        "summary": "All services are available"
      },
      "runtimeFields": {
        "level": "available",
        "summary": "All services are available"
      },
      "noDataPage": {
        "level": "available",
        "summary": "All services are available"
      },
      "monitoringCollection": {
        "level": "available",
        "summary": "All services are available"
      },
      "licenseApiGuard": {
        "level": "available",
        "summary": "All services are available"
      },
      "kibanaUtils": {
        "level": "available",
        "summary": "All services are available"
      },
      "kibanaReact": {
        "level": "available",
        "summary": "All services are available"
      },
      "ftrApis": {
        "level": "available",
        "summary": "All services are available"
      },
      "fieldsMetadata": {
        "level": "available",
        "summary": "All services are available"
      },
      "fieldFormats": {
        "level": "available",
        "summary": "All services are available"
      },
      "expressions": {
        "level": "available",
        "summary": "All services are available"
      },
      "esUiShared": {
        "level": "available",
        "summary": "All services are available"
      },
      "entitiesDataAccess": {
        "level": "available",
        "summary": "All services are available"
      },
      "discoverShared": {
        "level": "available",
        "summary": "All services are available"
      },
      "customIntegrations": {
        "level": "available",
        "summary": "All services are available"
      },
      "bfetch": {
        "level": "available",
        "summary": "All services are available"
      },
      "devTools": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "inspector": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "usageCollection": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "telemetryCollectionManager": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "telemetryCollectionXpack": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "kibanaUsageCollection": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "contentManagement": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "cloud": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "newsfeed": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "productDocBase": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "mapsEms": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "globalSearch": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "globalSearchProviders": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "features": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "guidedOnboarding": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "banners": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "customBranding": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "screenshotting": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "dataViews": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "home": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "searchprofiler": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "painlessLab": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "management": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "spaces": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "security": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "telemetry": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "licenseManagement": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "snapshotRestore": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "lists": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "files": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "filesManagement": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "encryptedSavedObjects": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "entityManager": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "cloudLinks": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "eventLog": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "actions": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "observabilityAIAssistant": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "notifications": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "inference": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "llmTasks": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "cloudDataMigration": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "aiAssistantManagementSelection": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "advancedSettings": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "telemetryManagementSection": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "grokdebugger": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "console": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "searchNotebooks": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "data": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "unifiedDocViewer": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "savedObjects": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "savedObjectsTaggingOss": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "savedObjectsTagging": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "globalSearchBar": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "savedObjectsManagement": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "unifiedSearch": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "navigation": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "graph": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "presentationPanel": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "embeddable": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "uiActionsEnhanced": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "urlDrilldown": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "embeddableEnhanced": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "imageEmbeddable": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "savedSearch": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "presentationUtil": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionShape": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionRevealImage": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionRepeatImage": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionMetric": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionImage": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionError": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "controls": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "logsDataAccess": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "fileUpload": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "ingestPipelines": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "esqlDataGrid": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "ecsDataQualityDashboard": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "dataViewFieldEditor": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "dataViewEditor": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "kibanaOverview": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "dataViewManagement": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "charts": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "watcher": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visualizations": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeXy": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeVislib": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeVega": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeTimeseries": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeTimelion": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeTagcloud": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeTable": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeMetric": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeMarkdown": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeHeatmap": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visDefaultEditor": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "inputControlVis": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionTagcloud": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionPartitionVis": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypePie": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionMetricVis": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionLegacyMetricVis": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionHeatmap": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionGauge": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "visTypeGauge": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "eventAnnotation": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "expressionXY": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "lens": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "maps": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "dataVisualizer": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "eventAnnotationListing": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "dashboard": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "dashboardEnhanced": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "apmDataAccess": {
        "level": "available",
        "summary": "All services and plugins are available"
      },
      "licensing": {
        "level": "available",
        "summary": "License fetched",
        "reported": true
      },
      "taskManager": {
        "level": "available",
        "summary": "Task Manager is healthy",
        "reported": true
      }
    }
  },
  "metrics": {
    "last_updated": "2025-03-20T16:15:05.222Z",
    "collection_interval_in_millis": 5000,
    "os": {
      "platform": "linux",
      "platformRelease": "linux-6.1.0-31-cloud-amd64",
      "load": {
        "1m": 1.18,
        "5m": 1.46,
        "15m": 1.67
      },
      "memory": {
        "total_in_bytes": 16779567104,
        "free_in_bytes": 12703596544,
        "used_in_bytes": 4075970560
      },
      "uptime_in_millis": 175761870,
      "distro": "Ubuntu",
      "distroRelease": "Ubuntu-20.04",
      "cpu": {
        "cfs_quota_micros": -1,
        "cfs_period_micros": 100000,
        "control_group": "/",
        "stat": {
          "number_of_elapsed_periods": 0,
          "number_of_times_throttled": 0,
          "time_throttled_nanos": 0
        }
      },
      "cpuacct": {
        "control_group": "/",
        "usage_nanos": 134161438
      },
      "cgroup_memory": {
        "current_in_bytes": 714838016,
        "swap_current_in_bytes": 0
      }
    },
    "process": {
      "memory": {
        "heap": {
          "total_in_bytes": 471994368,
          "used_in_bytes": 414800208,
          "size_limit": 549453824
        },
        "resident_set_size_in_bytes": 583495680,
        "array_buffers_in_bytes": 1331772,
        "external_in_bytes": 4990637
      },
      "pid": 7,
      "event_loop_delay": 19.562495,
      "event_loop_delay_histogram": {
        "min": 9.13408,
        "max": 19.562495,
        "mean": 10.162451291242363,
        "exceeds": 0,
        "stddev": 0.6434511584204016,
        "fromTimestamp": "2025-03-20T16:15:00.223Z",
        "lastUpdatedAt": "2025-03-20T16:15:05.220Z",
        "percentiles": {
          "50": 9.969663,
          "75": 10.625023,
          "95": 10.936319,
          "99": 11.059199
        }
      },
      "event_loop_utilization": {
        "active": 314.19086800003424,
        "idle": 4683.427044000011,
        "utilization": 0.062868125081274
      },
      "uptime_in_millis": 682302.325369
    },
    "processes": [
      {
        "memory": {
          "heap": {
            "total_in_bytes": 471994368,
            "used_in_bytes": 414800208,
            "size_limit": 549453824
          },
          "resident_set_size_in_bytes": 583495680,
          "array_buffers_in_bytes": 1331772,
          "external_in_bytes": 4990637
        },
        "pid": 7,
        "event_loop_delay": 19.562495,
        "event_loop_delay_histogram": {
          "min": 9.13408,
          "max": 19.562495,
          "mean": 10.162451291242363,
          "exceeds": 0,
          "stddev": 0.6434511584204016,
          "fromTimestamp": "2025-03-20T16:15:00.223Z",
          "lastUpdatedAt": "2025-03-20T16:15:05.220Z",
          "percentiles": {
            "50": 9.969663,
            "75": 10.625023,
            "95": 10.936319,
            "99": 11.059199
          }
        },
        "event_loop_utilization": {
          "active": 314.19086800003424,
          "idle": 4683.427044000011,
          "utilization": 0.062868125081274
        },
        "uptime_in_millis": 682302.325369
      }
    ],
    "response_times": {
      "avg_in_millis": 19,
      "max_in_millis": 19
    },
    "concurrent_connections": 0,
    "requests": {
      "disconnects": 0,
      "total": 1,
      "statusCodes": {
        "200": 1
      },
      "status_codes": {
        "200": 1
      }
    },
    "elasticsearch_client": {
      "totalActiveSockets": 0,
      "totalIdleSockets": 5,
      "totalQueuedRequests": 0
    }
  }
}

```
  
</details>

Login to Kibana by going to <https://localhost:5601> in your browser (**for LOCAL installations !**):

- Username: elastic
- Password: the one from `$PASSWORD`

Do requests from Dev Tools

## [9. Shutdown minikube cluster](#contents) {#shutdown-minikube-cluster}

```bash
minikube stop -p es-kb-8173
```

Congrats ! Now you have a working ECK + ES-KB stack on your local system ready for customer reproductions !

## [10. Cleanup GCE VM](#contents) {#cleanup-gce-vm}

Simply delete the GCE VM from the GCP Cloud Console UI

## [11. References](#contents) {#references}

- <https://docs.docker.com/engine/install/>
- <https://docs.docker.com/engine/install/debian/#install-using-the-repository>
- <https://docs.docker.com/engine/install/linux-postinstall/>
- <https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fbinary+download>
- <https://github.com/derailed/k9s>
- <https://brew.sh/>
- <https://www.elastic.co/guide/en/cloud-on-k8s/current/k8s-deploy-eck.html>
- <https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections>
{% endraw %}
