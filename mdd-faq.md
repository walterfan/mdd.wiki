# prometheus
## how to install and run node exporter with password via tls
### 1. install 安装 node-exporter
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

### 2. generate certificate file 生成 TLS 证书和密钥

```
openssl req -new -newkey rsa:2048 -days 365 -nodes -x509 -keyout node_exporter.key -out node_exporter.crt -subj "/C=CN/ST=AH/L=HF/O=Home/CN=localhost" -addext "subjectAltName = DNS:localhost"
mv node_exporter.* /etc/node-exporter/
```

### 3. generate password 生成 HTTP basic auth 验证的密码

```
$ apt install apache2-utils
$ htpasswd -nBC 10 "" | tr -d ':\n'; echo
```

### 4. create a config file of node-exporter 创建 node-exporter 的配置文件
```
$ vim /etc/node-exporter/config.yml
tls_server_config:
  cert_file: node_exporter.crt
  key_file: node_exporter.key
basic_auth_users:
  prometheus: <the-output-value-of-htpasswd>
```

### 5. change the privilege 修改目录权限
```
chown -R ${NODE_EXPORTER_USER}:${NODE_EXPORTER_USER} /etc/node-exporter
```

### 6. create systemd unit file 创建 systemd 服务配置文件

```

$ cat > /etc/systemd/system/node_exporter.service << EOF
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target
StartLimitIntervalSec=500
StartLimitBurst=5
[Service]
User=${NODE_EXPORTER_USER}
Group=${NODE_EXPORTER_USER}
Type=simple
Restart=on-failure
RestartSec=5s
ExecStart=${BIN_DIRECTORY}/node_exporter --web.config=/etc/node-exporter/config.yml
[Install]
WantedBy=multi-user.target
EOF
```

### 7. Reload systemd and start node-exporter

```
$ systemctl daemon-reload
$ systemctl enable node_exporter
$ systemctl restart node_exporter
```

### 8. make configuration of prometheus

  - Copy the /etc/node-exporter/node_exporter.crt from the node-exporter node to prometheus-node
  - Change configuration of the /etc/prometheus/prometheus.yml as below

```
scrape_configs:
  - job_name: 'node-exporter-tls'
    scheme: https
    basic_auth:
      username: prometheus
      password: <the-plain-text-password>
    tls_config:
      ca_file: node_exporter.crt
      insecure_skip_verify: true
    static_configs:
    - targets: ['node-exporter-ip:9100']
      labels:
        instance: friendly-instance-name

```

refer to https://blog.ruanbekker.com/blog/2021/10/10/setup-basic-authentication-on-node-exporter-and-prometheus/