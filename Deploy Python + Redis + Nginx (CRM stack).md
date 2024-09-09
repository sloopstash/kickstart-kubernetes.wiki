## Modify hosts
### Windows
```bash
# Modify hosts configuration.
$ notepad C:\Windows\System32\drivers\etc\hosts
```

```text
192.168.101.61  app.crm.sloopstash.qaa app-static.crm.sloopstash.qaa
192.168.101.61  app.crm.sloopstash.qab app-static.crm.sloopstash.qab
192.168.101.61  app.crm.sloopstash.stg app-static.crm.sloopstash.stg
```

### Mac and Linux
```bash
# Modify hosts configuration.
$ sudo nano /etc/hosts
```

```text
192.168.101.61  app.crm.sloopstash.qaa app-static.crm.sloopstash.qaa
192.168.101.61  app.crm.sloopstash.qab app-static.crm.sloopstash.qab
192.168.101.61  app.crm.sloopstash.stg app-static.crm.sloopstash.stg
```


## Configure environment variables
### Supported environment variables
```ini
# Allowed values for $ENVIRONMENT variable.
* dev
* qaa
* qab
```

### Set environment variables
```bash
# Store environment variables.
$ export ENVIRONMENT=dev
```


## Bootstrap CRM stack environment
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Provision OCI containers for CRM stack workloads using Docker compose.
$ sudo docker compose -f compose/crm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-crm up -d
```

- DEV environment: http://app.crm.sloopstash.dv:8001/dashboard
- QAA environment: http://app.crm.sloopstash.qaa:8002/dashboard
- QAB environment: http://app.crm.sloopstash.qab:8003/dashboard


## Manage CRM stack environments
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop OCI containers of CRM stack workloads using Docker compose.
$ sudo docker compose -f compose/crm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-crm down

# Restart OCI containers of CRM stack workloads using Docker compose.
$ sudo docker compose -f compose/crm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-crm restart
```

