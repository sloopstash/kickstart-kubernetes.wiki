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


## Bootstrap Data Lake stack (Hadoop cluster) environment
### Kubernetes
```bash
# Switch to Kubernetes starter-kit directory.
$ cd /opt/kickstart-kubernetes

# Add labels to Kubernetes node.
$ kubectl label nodes sloopstash-k8s-mtr-1 type=on-premise provider=host service=virtualbox region=local availability_zone=local-a
$ kubectl label nodes sloopstash-k8s-wkr-1 type=on-premise provider=host service=virtualbox region=local availability_zone=local-b node-role.kubernetes.io/worker=worker
$ kubectl label nodes sloopstash-k8s-wkr-2 type=on-premise provider=host service=virtualbox region=local availability_zone=local-c node-role.kubernetes.io/worker=worker

# Create Kubernetes namespace.
$ kubectl create namespace sloopstash-${ENVIRONMENT}-data-lake-s1

# Create directories for Kubernetes persistent-volumes on worker nodes.
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/name/0/data
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/name/0/log
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/name/0/tmp
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/data/0/data
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/data/0/log
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/data/0/tmp
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/data/1/data
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/data/1/log
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/data/1/tmp
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/data/2/data
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/data/2/log
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/data-lake/hadoop/data/2/tmp
$ sudo chmod -R ugo+rwx /mnt/sloopstash

# Create Kubernetes persistent-volume.
$ envsubst < persistent-volume/data-lake/hadoop/name.yml | kubectl apply -f -
$ envsubst < persistent-volume/data-lake/hadoop/data.yml | kubectl apply -f -

# Create Kubernetes config-map.
$ kubectl create configmap hadoop-name \
--from-file=workload/hadoop/${DATA_LAKE_HADOOP_VERSION}/name/conf/ \
--from-file=workload/hadoop/${DATA_LAKE_HADOOP_VERSION}/name/script/ \
--from-file=supervisor-server=workload/supervisor/conf/server.conf \
-n sloopstash-${ENVIRONMENT}-data-lake-s1
$ kubectl create configmap hadoop-data \
--from-file=workload/hadoop/${DATA_LAKE_HADOOP_VERSION}/data/conf/ \
--from-file=workload/hadoop/${DATA_LAKE_HADOOP_VERSION}/data/script/ \
--from-file=supervisor-server=workload/supervisor/conf/server.conf \
-n sloopstash-${ENVIRONMENT}-data-lake-s1

# Create Kubernetes service.
$ kubectl apply -f service/data-lake/hadoop.yml -n sloopstash-${ENVIRONMENT}-data-lake-s1

# Create Kubernetes stateful-set.
$ envsubst < stateful-set/data-lake/hadoop/name.yml | kubectl apply -f - -n sloopstash-${ENVIRONMENT}-data-lake-s1
$ envsubst < stateful-set/data-lake/hadoop/data.yml | kubectl apply -f - -n sloopstash-${ENVIRONMENT}-data-lake-s1
```

### Hadoop
#### Verify Hadoop cluster
```bash
# Access Bash shell of existing OCI container running Hadoop name node 0.
$ kubectl exec -ti -n sloopstash-${ENVIRONMENT}-data-lake-s1 hadoop-name-0 -c main -- /bin/bash

# List Hadoop data nodes.
$ hdfs dfsadmin -report

# Exit shell.
$ exit
```

#### Write data to HDFS filesystem
```bash
# Access Bash shell of existing OCI container running Hadoop data node 0.
$ kubectl exec -ti -n sloopstash-${ENVIRONMENT}-data-lake-s1 hadoop-data-0 -c main -- /bin/bash

# Write data to HDFS filesystem.
$ hdfs dfs -mkdir -p /nginx/log/14-07-2024
$ touch access.log
$ echo "[14-07-2024 10:50:23] 14.1.1.1 app.crm.sloopstash.dv GET /dashboard HTTP/1.1 200 http://app.crm.sloopstash.dv/dashboard 950 - Mozilla Firefox - 0.034" > access.log
$ hdfs dfs -put -f access.log /nginx/log/14-07-2024

# Exit shell.
$ exit
```

#### Read data from HDFS filesystem
```bash
# Access Bash shell of existing OCI container running Hadoop data node 1.
$ kubectl exec -ti -n sloopstash-${ENVIRONMENT}-data-lake-s1 hadoop-data-1 -c main -- /bin/bash

# Read data from HDFS filesystem.
$ hdfs dfs -ls -R /
$ hdfs dfs -cat /nginx/log/14-07-2024/access.log

# Exit shell.
$ exit
```


## Manage Data Lake stack (Hadoop cluster) environments
### Kubernetes
```bash
# Switch to Kubernetes starter-kit directory.
$ cd /opt/kickstart-kubernetes

# List resources under Kubernetes namespace.
$ kubectl get pvc,cm,sts,deploy,rs,ds,po,svc,ep,ing -o wide -n sloopstash-${ENVIRONMENT}-data-lake-s1

# Delete Kubernetes namespace.
$ kubectl delete namespace sloopstash-${ENVIRONMENT}-data-lake-s1

# Delete Kubernetes persistent-volume using template.
$ envsubst < persistent-volume/data-lake/hadoop/name.yml | kubectl delete -f -
$ envsubst < persistent-volume/data-lake/hadoop/data.yml | kubectl delete -f -
```

