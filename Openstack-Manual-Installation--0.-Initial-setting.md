# Openstack Infra 구성도
![구성도](https://user-images.githubusercontent.com/66814895/92198648-dc3e9d80-eeaf-11ea-8712-6043ec6f667a.jpg)
# 프로젝트 환경

하이퍼바이저 : VMware  

사용한 이미지 : ubuntu-18.04.5-live-server

오픈스택 버전 : Stein

사용한 비밀번호 : dkagh1.

## 가상머신 사양
### 1. Controller Node
- CPU : 4
- Memory : 8GB
- NIC1 : Public 네트워크 (NAT) - 192.168.122.11
- NIC2 : Internal 네트워크 (Host-only) - 192.168.123.11
- Disk : 50GB

### 2. Compute Node
- CPU : 4
- Memory : 4GB
- NIC1 : Public 네트워크 (NAT) - 192.168.122.22
- NIC2 : Internal 네트워크 (Host-only) - 192.168.123.22
- Disk : 50GB
<br><br>
# Openstack 구성
## 1. 환경 구성
### 1) Host 구성
```bash
$ vi /etc/hosts
192.168.123.11 Controller
192.168.123.22 compute
```
### 2) NTP 설치 및 설정
노드 사이의 시간을 동기화 시기키 위해 설정

- Controller Node
```bash
$ apt install chrony

$ vi /etc/chrony/chrony.conf

allow 192.168.123.0/24

$ service chrony restart
```

- Compute Node
```bash
$ apt install chrony

$ vi /etc/chrony/chrony.conf

#나머지 ntp서버 비활성화 처리
server controller iburst

$ service chrony restart
```
- Check
```bash
$ chronyc sources
# compute node에서는 ntp서버가 controller를 가르켜야함
```
### 3) Openstack 패키지 설치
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
### 4) MariaDB 설치 및 설정
openstack 서비스들의 정보를 저장할 SQL 데이터베이스 설치
```bash
$ apt install mariadb-server python-pymysql

$vi /etc/mysql/mariadb.conf.d/99-openstack.cnf
[mysqld]
bind-address = 192.168.123.11

default-storage-engine = innodb
innodb_file_per_table
max_connections = 4096
collation-server = utf8_general_ci
character-set-server = utf8

$ service mysql restart

$ mysql_secure_installation
> mysql의 root 패스워드 설정 및 다른설정 초기화
```
### 5) Rabbitmq 설치 및 설정
서비스 간 작업과 상태 정보에 대한 상호 교환 및 조정을 위해 message queue 설치
```bash
$ apt install rabbitmq-server

$ rabbitmqctl add_user openstack dkagh1.
#rabbitmq 사용자 추가

$ rabbitmqctl set_permissions openstack ".*" ".*" ".*"
# rabbitmq 사용자 권한 설정
```
### 6) Memcached 설치 및 설정
서비스를 위한 Identity 서비스 인증 메커니즘에서는 토큰을 캐싱하기 위해 Memcached 설치
```bash
$ apt install memcached python-memcache

$ vi /etc/memcached.conf

-l 192.168.123.11

$ service memcached restart
```
### 7) Etcd 설치 및 설정
분산 키 잠금, 구성 저장 등을 위한 키 값 저장소인 Etcd 설치
```bash
$ apt install etcd

$ vi /etc/default/etcd

ETCD_NAME="controller"
ETCD_DATA_DIR="/var/lib/etcd"
ETCD_INITIAL_CLUSTER_STATE="new"
ETCD_INITIAL_CLUSTER_TOKEN="etcd-cluster-01"
ETCD_INITIAL_CLUSTER="controller=http://192.168.123.11:2380"
ETCD_INITIAL_ADVERTISE_PEER_URLS="http://192.168.123.11:2380"
ETCD_ADVERTISE_CLIENT_URLS="http://192.168.123.11:2379"
ETCD_LISTEN_PEER_URLS="http://0.0.0.0:2380"
ETCD_LISTEN_CLIENT_URLS="http://192.168.123.11:2379"

$ systemctl enable etcd
$ systemctl restart etcd
```