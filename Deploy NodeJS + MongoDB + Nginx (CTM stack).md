## Modify hosts
### Windows
```bash
# Modify hosts configuration.
$ notepad C:\Windows\System32\drivers\etc\hosts
```

```text
192.168.101.61  app.ctm.sloopstash.qaa app-static.ctm.sloopstash.qaa
192.168.101.61  app.ctm.sloopstash.qab app-static.ctm.sloopstash.qab
192.168.101.61  app.ctm.sloopstash.stg app-static.ctm.sloopstash.stg
```

### Mac and Linux
```bash
# Modify hosts configuration.
$ sudo nano /etc/hosts
```

```text
192.168.101.61  app.ctm.sloopstash.qaa app-static.ctm.sloopstash.qaa
192.168.101.61  app.ctm.sloopstash.qab app-static.ctm.sloopstash.qab
192.168.101.61  app.ctm.sloopstash.stg app-static.ctm.sloopstash.stg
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


## Bootstrap CTM stack environment
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Provision OCI containers for CTM stack workloads using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-ctm up -d
```

- DEV environment: http://app.ctm.sloopstash.dv:8001/dashboard
- QAA environment: http://app.ctm.sloopstash.qaa:8002/dashboard
- QAB environment: http://app.ctm.sloopstash.qab:8003/dashboard


## Manage CTM stack environments
### Docker
```bash
# Switch to Docker starter-kit directory.
$ cd /opt/kickstart-docker

# Stop OCI containers of CTM stack workloads using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-ctm down

# Restart OCI containers of CTM stack workloads using Docker compose.
$ sudo docker compose -f compose/ctm.yml --env-file compose/${ENVIRONMENT^^}.env -p sloopstash-${ENVIRONMENT}-ctm restart
```

