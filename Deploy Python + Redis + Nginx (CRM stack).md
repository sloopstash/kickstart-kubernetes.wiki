## Modify hosts
### Windows
```bash
# Modify hosts configuration.
$ notepad C:\Windows\System32\drivers\etc\hosts
```

```text
192.168.101.61  app.crm.sloopstash.stg app-static.crm.sloopstash.stg
192.168.101.61  app.crm.sloopstash.qaa app-static.crm.sloopstash.qaa
192.168.101.61  app.crm.sloopstash.qab app-static.crm.sloopstash.qab
```

### Mac and Linux
```bash
# Modify hosts configuration.
$ sudo nano /etc/hosts
```

```text
192.168.101.61  app.crm.sloopstash.stg app-static.crm.sloopstash.stg
192.168.101.61  app.crm.sloopstash.qaa app-static.crm.sloopstash.qaa
192.168.101.61  app.crm.sloopstash.qab app-static.crm.sloopstash.qab
```


## Configure environment variables
### Supported environment variables
```ini
# Allowed values for $ENVIRONMENT variable.
* stg
* qaa
* qab

# Available files containing environment variables.
* STG.env
* QAA.env
* QAB.env
```

### Set environment variables
```bash
# Store environment variables.
$ export ENVIRONMENT=stg

# Switch to Kubernetes starter-kit directory.
$ cd /opt/kickstart-kubernetes

# Store Kubernetes variables as environment variables.
$ source var/STG.env
```


## Bootstrap CRM stack environment
### Kubernetes
```bash
# Switch to Kubernetes starter-kit directory.
$ cd /opt/kickstart-kubernetes

# Add labels to Kubernetes node.
$ kubectl label nodes sloopstash-k8s-mtr-1 type=on-premise provider=host service=virtualbox region=local availability_zone=local-a
$ kubectl label nodes sloopstash-k8s-wkr-1 type=on-premise provider=host service=virtualbox region=local availability_zone=local-b node-role.kubernetes.io/worker=worker
$ kubectl label nodes sloopstash-k8s-wkr-2 type=on-premise provider=host service=virtualbox region=local availability_zone=local-c node-role.kubernetes.io/worker=worker

# Create Kubernetes namespace.
$ kubectl create namespace sloopstash-${ENVIRONMENT}-crm

# Create directories for Kubernetes persistent-volumes on worker nodes.
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/crm/redis/0/data
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/crm/redis/0/log
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/crm/app/log
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/crm/nginx/log
$ sudo chmod -R ugo+rwx /mnt/sloopstash

# Create Kubernetes persistent-volume.
$ envsubst < persistent-volume/crm/redis.yml | kubectl apply -f -
$ envsubst < persistent-volume/crm/app.yml | kubectl apply -f -
$ envsubst < persistent-volume/crm/nginx.yml | kubectl apply -f -

# Create Kubernetes persistent-volume-claim.
$ envsubst < persistent-volume-claim/crm/app.yml | kubectl apply -f - -n sloopstash-${ENVIRONMENT}-crm
$ envsubst < persistent-volume-claim/crm/nginx.yml | kubectl apply -f - -n sloopstash-${ENVIRONMENT}-crm

# Create Kubernetes config-map.
$ kubectl create configmap redis \
--from-file=workload/redis/${CRM_REDIS_VERSION}/conf/ \
--from-file=supervisor-server=workload/supervisor/conf/server.conf \
-n sloopstash-${ENVIRONMENT}-crm
$ kubectl create configmap app \
--from-file=supervisor-server=workload/supervisor/conf/server.conf \
--from-file=app-supervisor=stack/crm/app/conf/supervisor.ini \
-n sloopstash-${ENVIRONMENT}-crm
$ kubectl create configmap nginx \
--from-file=workload/nginx/${CRM_NGINX_VERSION}/conf/ \
--from-file=supervisor-server=workload/supervisor/conf/server.conf \
--from-file=nginx-app=stack/crm/nginx/conf/app.conf \
-n sloopstash-${ENVIRONMENT}-crm

# Create Kubernetes service.
$ kubectl apply -f service/crm/redis.yml -n sloopstash-${ENVIRONMENT}-crm
$ kubectl apply -f service/crm/app.yml -n sloopstash-${ENVIRONMENT}-crm
$ envsubst < service/crm/nginx.yml | kubectl apply -f - -n sloopstash-${ENVIRONMENT}-crm

# Create Kubernetes stateful-set.
$ envsubst < stateful-set/crm/redis.yml | kubectl apply -f - -n sloopstash-${ENVIRONMENT}-crm

# Create Kubernetes deployment.
$ envsubst < deployment/crm/app.yml | kubectl apply -f - -n sloopstash-${ENVIRONMENT}-crm
$ envsubst < deployment/crm/nginx.yml | kubectl apply -f - -n sloopstash-${ENVIRONMENT}-crm
```

- STG environment: [http://app.crm.sloopstash.stg:30001/dashboard](http://app.crm.sloopstash.stg:30001/dashboard)
- QAA environment: [http://app.crm.sloopstash.qaa:30002/dashboard](http://app.crm.sloopstash.qaa:30002/dashboard)
- QAB environment: [http://app.crm.sloopstash.qab:30003/dashboard](http://app.crm.sloopstash.qab:30003/dashboard)


## Manage CRM stack environments
### Kubernetes
```bash
# Switch to Kubernetes starter-kit directory.
$ cd /opt/kickstart-kubernetes

# List resources under Kubernetes namespace.
$ kubectl get pvc,cm,sts,deploy,rs,ds,po,svc,ep,ing -o wide -n sloopstash-${ENVIRONMENT}-crm

# Delete Kubernetes namespace.
$ kubectl delete namespace sloopstash-${ENVIRONMENT}-crm

# Delete Kubernetes persistent-volume using template.
$ envsubst < persistent-volume/crm/redis.yml | kubectl delete -f -
$ envsubst < persistent-volume/crm/app.yml | kubectl delete -f -
$ envsubst < persistent-volume/crm/nginx.yml | kubectl delete -f -
```

