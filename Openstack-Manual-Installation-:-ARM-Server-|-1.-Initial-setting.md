# Openstack initial setting
## 1. Controller Node - V-raptor
### 1) Network Setting
```bash
$ vi /etc/netplan/01-netcfg.yaml

network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      addresses:
        - 192.168.0.2/24
        - 192.168.1.2/24
      gateway4: 192.168.0.1
      nameservers:
        addresses: [8.8.8.8]

$ netplan apply
```
### 2) Host 구성 
```bash
$ vi /etc/hosts

192.168.1.2 controller
192.168.1.3 compute
```
### 3) NTP 설치 및 설정
- 노드 사이의 시간을 동기화 시기키 위해 설정
```bash
$ apt install chrony

$ vi /etc/chrony/chrony.conf

allow 192.168.1.0/24

$ service chrony restart
```
- Check
```bash
$ chronyc sources
```
> apt install 명령어 실행 시<br>
> ```bash
> E: Could not get lock /var/lib/dpkg/lock-frontend - open (11: Resource temporarily unavailable)
> E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), is another process using it?
> ```
> 위의 문구가 뜨면서 apt 관련 명령어가 실행 안됨<br><br>
> 해결책<br>
> 1. 물리머신 재시작<br><br>
> 2. 다음 명령어 입력<br>
> ```bash
> $ sudo killall apt apt-get
> $ sudo rm /var/lib/apt/lists/lock
> $ sudo rm /var/cache/apt/archives/lock
> $ sudo rm /var/lib/dpkg/lock*
> $ sudo dpkg --configure -a 
> $ sudo apt update
> ```
### 4) Openstack 패키지 설치
- 오픈스택 리포지토리 활성화
```bash
$ apt install python3-pip -y

$ update-alternatives --install /usr/bin/python python /usr/bin/python3.6 1

$ update-alternatives --config python

$ sudo -H pip3 install --upgrade pip

$ apt install software-properties-common

# stein 저장소 활성화
$ add-apt-repository cloud-archive:stein

$ apt update && apt dist-upgrade

$ apt install python3-openstackclient
```
> apt update && apt dist-upgrade 명령어 실행시<br>
> ```bash
> dpkg: error processing package grub-efi-arm64 (--configure):
>  installed grub-efi-arm64 package post-installation script subprocess returned error exit status 128
> Errors were encountered while processing:
>  grub-efi-arm64
> E: Sub-process /usr/bin/dpkg returned an error code (1)
> ```
> 위의 문구가 뜸<br><br>
> 해결책<br>
> ```bash
> $ sudo apt-get purge grub\*
> $ sudo apt install grub-common
> $ sudo apt install grub2-common
> $ sudo update-grub
> ```
### 5) MariaDB 설치 및 설정
- openstack 서비스들의 정보를 저장할 SQL 데이터베이스 설치
```bash
$ sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'
$ sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] https://ftp.harukasan.org/mariadb/repo/10.5/ubuntu bionic main'
$ apt install mariadb-server python-pymysql

$ vi /etc/mysql/mariadb.conf.d/99-openstack.cnf
[mysqld]
bind-address = 192.168.1.2

default-storage-engine = innodb
innodb_file_per_table
max_connections = 4096
collation-server = utf8_general_ci
character-set-server = utf8

$ service mysql restart

$ mysql_secure_installation
> mysql의 root 패스워드 설정 및 다른설정 초기화
```
### 6) Rabbitmq 설치 및 설정
- 서비스 간 작업과 상태 정보에 대한 상호 교환 및 조정을 위해 message queue 설치
```bash
$ apt install rabbitmq-server

$ rabbitmqctl add_user openstack dkagh1.
#rabbitmq 사용자 추가

$ rabbitmqctl set_permissions openstack ".*" ".*" ".*"
# rabbitmq 사용자 권한 설정
```
### 7) Memcached 설치 및 설정
- 서비스를 위한 Identity 서비스 인증 메커니즘에서는 토큰을 캐싱하기 위해 Memcached 설치
```bash
$ apt install memcached python-memcache

$ vi /etc/memcached.conf

-l 192.168.1.2

$ service memcached restart
```
### 8) Etcd 설치 및 설정
- 분산 키 잠금, 구성 저장 등을 위한 키 값 저장소인 Etcd 설치
> etcd를 apt install etcd로 설치 실행시 
> ```bash
>    Loaded: loaded (/lib/systemd/system/etcd.service; disabled; vendor preset: enabled)
>    Active: failed (Result: exit-code) since Sat 2020-09-12 22:19:10 KST; 33ms ago
>      Docs: https://github.com/coreos/etcd
>            man:etcd
>   Process: 1571 ExecStart=/usr/bin/etcd $DAEMON_ARGS (code=exited, status=1/FAILURE)
>  Main PID: 1571 (code=exited, status=1/FAILURE)
> 
> Sep 12 22:19:09 ubuntu1804 systemd[1]: Starting etcd - highly-available key value store...
> Sep 12 22:19:10 ubuntu1804 etcd[1571]: etcd on unsupported platform without ETCD_UNSUPPORTED_ARCH=arm64 set.
> Sep 12 22:19:10 ubuntu1804 systemd[1]: etcd.service: Main process exited, code=exited, status=1/FAILURE
> Sep 12 22:19:10 ubuntu1804 systemd[1]: etcd.service: Failed with result 'exit-code'.
> Sep 12 22:19:10 ubuntu1804 systemd[1]: Failed to start etcd - highly-available key value store.
> dpkg: error processing package etcd-server (--configure):
>  installed etcd-server package post-installation script subprocess returned error exit status 1
> dpkg: dependency problems prevent configuration of etcd:
>  etcd depends on etcd-server; however:
>   Package etcd-server is not configured yet.
> 
> dpkg: error processing package etcd (--configure):
>  dependency problems - leaving unconfigured
> No apport report written because the error message indicates its a followup error from a previous failure.
>       Errors were encountered while processing:
>  etcd-server
>  etcd
> E: Sub-process /usr/bin/dpkg returned an error code (1)
> ```
> etcd 서비스 설치 실패함 ( etcd 서비스 실행 불가능)<br>
> 원인 : 지금 연결되어있는 리포지토리의 etcd는 amd64기반<br>
> 해결책 : arm64기반 etcd를 설치
<br><br>
- arm64기반 etcd 설치
```bash
$ groupadd --system etcd

$ useradd --home-dir "/var/lib/etcd" \
      --system \
      --shell /bin/false \
      -g etcd \
      etcd

$ mkdir -p /etc/etcd
$ chown etcd:etcd /etc/etcd
$ mkdir -p /var/lib/etcd
$ chown etcd:etcd /var/lib/etcd

$ wget https://github.com/etcd-io/etcd/releases/download/v3.4.1/etcd-v3.4.1-linux-arm64.tar.gz
$ tar -xvf etcd-v3.4.1-linux-arm64.tar.gz
$ sudo cp etcd-v3.4.1-linux-arm64/etcd* /usr/bin/
```
>apt, wget명령어 사용시 오류가 날때
>````bash
> sudo rm /var/lib/dpkg/info/*
> sudo dpkg --configure -a
> apt-get update

```bash
$ vi /etc/etcd/etcd.conf.yml

name: controller
data-dir: /var/lib/etcd
initial-cluster-state: 'new'
initial-cluster-token: 'etcd-cluster-01'
initial-cluster: controller=http://192.168.1.2:2380
initial-advertise-peer-urls: http://192.168.1.2:2380
advertise-client-urls: http://192.168.1.2:2379
listen-peer-urls: http://0.0.0.0:2380
listen-client-urls: http://192.168.1.2:2379


$ vi /lib/systemd/system/etcd.service

[Unit]
Description=etcd - highly-available key value store
Documentation=https://github.com/coreos/etcd
Documentation=man:etcd
After=network.target
Wants=network-online.target

[Service]
Environment=DAEMON_ARGS=
Environment=ETCD_NAME=%H
Environment=ETCD_DATA_DIR=/var/lib/etcd/default
Environment="ETCD_UNSUPPORTED_ARCH=arm64"
EnvironmentFile=-/etc/default/%p
Type=notify
User=etcd
PermissionsStartOnly=true
#ExecStart=/bin/sh -c "GOMAXPROCS=$(nproc) /usr/bin/etcd $DAEMON_ARGS"
#ExecStart=/usr/bin/etcd $DAEMON_ARGS
ExecStart=/usr/bin/etcd --config-file /etc/etcd/etcd.conf.yml
Restart=on-abnormal
#RestartSec=10s
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
Alias=etcd2.service


$ systemctl daemon-reload
$ systemctl enable etcd
$ systemctl restart etcd
```
[참고링크 1](https://docs.openstack.org/ko_KR/install-guide/environment-etcd-obs.html) <br>
[참고링크 2](https://techspertadvice.com/creating-a-highly-available-aarch64-arm64-etcd-cluster-on-raspberry-pi/)

## Compute Node
```bash
$ vi /etc/netplan/50-cloud-init.yaml

network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      addresses:
        - 192.168.0.3/24
        - 192.168.1.3/24
      gateway4: 192.168.0.1
      nameservers:
        addresses: [8.8.8.8]

$ netplan apply
```
### 2) Host 구성 
```bash
$ vi /etc/hosts

192.168.1.2 Controller
192.168.1.3 compute
```
### 3) NTP 설치 및 설정
노드 사이의 시간을 동기화 시기키 위해 설정
```bash
$ apt install chrony

#나머지 ntp서버 비활성화 처리
$ vi /etc/chrony/chrony.conf

server controller iburst

$ service chrony restart
```

- Check
```bash
$ chronyc sources
# compute node에서는 ntp서버가 controller를 가르켜야함
```