# prometheus
## how to install and run node exporter with password via tls
* install
```
$ export NODE_EXPORTER_VERSION="1.6.1"
$ export NODE_EXPORTER_USER="node_exporter"
$ export BIN_DIRECTORY="/usr/local/bin"

$ wget https://github.com/prometheus/node_exporter/releases/download/v${NODE_EXPORTER_VERSION}/node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64.tar.gz
$ tar -xf node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64.tar.gz
$ cp node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64/node_exporter ${BIN_DIRECTORY}/
$ chown ${NODE_EXPORTER_USER}:${NODE_EXPORTER_USER} ${BIN_DIRECTORY}/node_exporter
$ rm -rf node_exporter-${NODE_EXPORTER_VERSION}.linux-amd64*
$ mkdir /etc/node-exporter

```

* configuration

```
openssl req -new -newkey rsa:2048 -days 365 -nodes -x509 -keyout node_exporter.key -out node_exporter.crt -subj "/C=CN/ST=AH/L=HF/O=Home/CN=localhost" -addext "subjectAltName = DNS:localhost"
mv node_exporter.* /etc/node-exporter/
```

* generate password

```
$ apt install apache2-utils
$ htpasswd -nBC 10 "" | tr -d ':\n'; echo
```
* create a config file of node-exporter
```
$ vim /etc/node-exporter/config.yml
tls_server_config:
  cert_file: node_exporter.crt
  key_file: node_exporter.key
basic_auth_users:
  prometheus: <the-output-value-of-htpasswd>
```