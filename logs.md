# Logging
Katana exports logs in both local host machine and remote log server

## Local Host
### Container Logs
Run the script `sudo ./katana-container-logs.sh` to view the logs of the container which contains the Slice Manager Application
> Note that it needs root privileges
### Katana application
Run the script `sudo ./katana-logs.sh` to view the logs of the katana logs only.

## Remote log server
Edit the file [docker-compose.yaml](https://github.com/medianetlab/katana/blob/master/katana-mngr/docker-compose.yaml) in the katana-mngr directory. Uncomment the logging part, replacing the IP, port and protocol of the remote log server (e.g. Graylog).
```
logging:
  driver: syslog
  options:
    syslog-address: "<udp/tcp>://<remote_server_IP>:<port>"
    tag: "Katana_SliceManagerr"
    syslog-format: "rfc5424"

```
