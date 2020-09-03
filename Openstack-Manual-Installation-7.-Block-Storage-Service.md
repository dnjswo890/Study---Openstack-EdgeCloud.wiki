# Block Storage Service
- Block Storage Service
## 1. Controller Node 설정
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE cinder;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'localhost' IDENTIFIED BY 'dkagh1';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'%' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
### 2) Cinder 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# cinder 유저 생성
$ openstack user create --domain default --password-prompt cinder

# service 프로젝트의 cinder유저에게 admin 권한 부여
$ openstack role add --project service --user cinder admin

# cinderv2 서비스 생성
$ openstack service create --name cinderv2 \
  --description "OpenStack Block Storage" volumev2

# cinderv3 서비스 생성
$ openstack service create --name cinderv3 --description "OpenStack Block Storage" volumev3

# cinderv2 service API endpoint - public 생성
$ openstack endpoint create --region RegionOne volumev2 public http://controller:8776/v2/%\(project_id\)s

# cinderv2 service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne volumev2 internal http://controller:8776/v2/%\(project_id\)s

# cinderv2 service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne volumev2 admin http://controller:8776/v2/%\(project_id\)s

# cinderv3 service API endpoint - public 생성
$ openstack endpoint create --region RegionOne volumev3 public http://controller:8776/v3/%\(project_id\)s

# cinderv3 service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne volumev3 internal http://controller:8776/v3/%\(project_id\)s

# cinderv3 service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne volumev3 admin http://controller:8776/v3/%\(project_id\)s

```
### 3) Cinder 설치 및 설정
```bash
$ apt install cinder-api cinder-scheduler

$ vi /etc/placement/placement.conf
# 해당부분만 변경 및 추가

[placement_database]
...
connection = mysql+pymysql://cinder:dkagh1.@controller/cinder

[DEFAULT]
...
transport_url = rabbit://openstack:dkagh1.@controller
auth_strategy = keystone
my_ip = 192.168.123.11

[keystone_authtoken]
...
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_id = default
user_domain_id = default
project_name = service
username = cinder
password = dkagh1.

[oslo_concurrency]
...
lock_path = /var/lib/cinder/tmp



$ vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가
...
[cinder]
os_region_name = RegionOne
```
### 4) DB 동기화
```bash
$ su -s /bin/sh -c "cinder-manage db sync" cinder
```
### 5) Cinder 재시작
```bash
$ service nova-api restart
$ service cinder-scheduler restart
$ service apache2 restart
```
## 2. Copute Node 설정
- Compute Node에 Strorage Node역할 부여
### 1) 볼륨그룹 생성 및 설정
```bash
# lvm2 프로비저닝 툴 설치
$ apt install lvm2 thin-provisioning-tools

# pv, vg 생성
$ pvcreate /dev/sdb
$ vgcreate cinder-volumes /dev/sdb

$ vi /etc/lvm/lvm.conf
# 해당부분만 변경 및 추가

devices {
...
filter = [ "a/sdb/", "r/.*/"]

# 비활성 목록
# filter = [ "a/sda/", "a/sdb/", "r/.*/"]
# filter = [ "a/sda/", "r/.*/"]
```

### 2) Cinder 설치 및 설정
```bash
$ apt install cinder-volume

$ vi /etc/cinder/cinder.conf
# 해당부분만 변경 및 추가

[database]
...
connection = mysql+pymysql://cinder:dkagh1.@controller/cinder

[DEFAULT]
...
transport_url = rabbit://openstack:dkagh1.@controller
my_ip = 192.168.123.22
auth_strategy = keystone
enabled_backends = lvm
glance_api_servers = http://controller:9292
backup_driver = cinder.backup.drivers.swift
backup_swift_url = SWIFT_URL

[keystone_authtoken]
...
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_id = default
user_domain_id = default
project_name = service
username = cinder
password = dkagh1.

[lvm]
...
volume_driver = cinder.volume.drivers.lvm.LVMVolumeDriver
volume_group = cinder-volumes
iscsi_protocol = iscsi
iscsi_helper = tgtadm

[oslo_concurrency]
...
lock_path = /var/lib/cinder/tmp


$ openstack catalog show object-store
```
### 3) Cinder 재시작
```bash
$ service tgt restart
$ service cinder-volume restart
$ service cinder-backup restart
```






### 6) Verify operation - 상태 확인 
```bash
# admin 계정으로 접속
$ . admin-openrc

# 서비스 준비 상태 확인
$ placement-status upgrade check

+----------------------------------+
| Upgrade Check Results            |
+----------------------------------+
| Check: Missing Root Provider IDs |
| Result: Success                  |
| Details: None                    |
+----------------------------------+
| Check: Incomplete Consumers      |
| Result: Success                  |
| Details: None                    |
+----------------------------------+
```
