# Compute Service
- Compute Service를 통하여 클라우드 컴퓨팅 시스템을 관리<br>
  Nova를 통하여 가상머신을 생성, 삭제 및 관리

## 1. Controller Node 설정
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE nova_api;
MariaDB [(none)]> CREATE DATABASE nova;
MariaDB [(none)]> CREATE DATABASE nova_cell0;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'localhost' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'%' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'localhost' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'%' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'localhost' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'%' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
### 2) Nova 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# nova 유저 생성
$ openstack user create --domain default --password-prompt nova

# service 프로젝트의 nova유저에게 admin 권한 부여
$ openstack role add --project service --user nova admin

# nova 서비스 생성
$ openstack service create --name nova \
  --description "OpenStack Compute" compute

# Compute service API endpoint - public 생성
$ openstack endpoint create --region RegionOne \
  compute public http://controller:8774/v2.1

# Compute service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne \
  compute internal http://controller:8774/v2.1

# Compute service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne \
  compute admin http://controller:8774/v2.1
```
### 3) Nova 설치 및 설정
```bash
$ apt install nova-api nova-conductor nova-novncproxy nova-scheduler

$ vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가

# 패키징 버그 때문에 [DEFAULT] 섹션의 log_dir 옵션 삭제

[api_database]
...
connection = mysql+pymysql://nova:dkagh1.@controller/nova_api

[database]
...
connection = mysql+pymysql://nova:dkagh1.@controller/nova

[DEFAULT]
...
transport_url = rabbit://openstack:dkagh1.@controller
my_ip = 192.168.123.11
use_neutron = true
firewall_driver = nova.virt.firewall.NoopFirewallDriver

[api]
...
auth_strategy = keystone

[keystone_authtoken]
...
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = nova
password = dkagh1.

[neutron]
...
url = http://controller:9696
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = neutron
password = dkagh1.
service_metadata_proxy = true
metadata_proxy_shared_secret = METADATA_SECRET

[vnc]
enabled = true
...
server_listen = $my_ip
server_proxyclient_address = $my_ip

[glance]
...
api_servers = http://controller:9292

[oslo_concurrency]
...
lock_path = /var/lib/nova/tmp

[placement]
...
region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://controller:5000/v3
username = placement
password = dkagh1.
```
- 참고<br>
오픈스택 Nova 문서에는 설치하는 요소 중 nova-consoleauth이 있지만
18.0.0 (Rocky) 부터 지원중단되고 그 다음부터 nova-consoleauth이 제거됨으로 설치 하지 않아도 됨
### 4) DB 동기화
```bash
# nova-api database 구성
$ su -s /bin/sh -c "nova-manage api_db sync" nova

# cell0 database 등록
$ su -s /bin/sh -c "nova-manage cell_v2 map_cell0" nova

# cell1 cell 생성
$ su -s /bin/sh -c "nova-manage cell_v2 create_cell --name=cell1 --verbose" nova

# nova database 구성
$ su -s /bin/sh -c "nova-manage db sync" nova

# nova cell0와 cell1이 등록 되었는지 확인
$ su -s /bin/sh -c "nova-manage cell_v2 list_cells" nova
```
### 5) Nova 재시작
```bash
$ service nova-api restart
$ service nova-scheduler restart
$ service nova-conductor restart
$ service nova-novncproxy restart
```
## 2. Compute Node 설정
### 1) Nova 설치 및 설정
```bash
$ apt install nova-compute

$ vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가

[DEFAULT]
...
transport_url = rabbit://openstack:dkagh1.@controller
my_ip = 192.168.123.12
use_neutron = true
firewall_driver = nova.virt.firewall.NoopFirewallDriver

[api]
...
auth_strategy = keystone

[keystone_authtoken]
...
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = nova
password = dkagh1.

[neutron]
...
url = http://controller:9696
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = neutron
password = dkagh1.

[vnc]
...
enabled = true
server_listen = 0.0.0.0
server_proxyclient_address = $my_ip
novncproxy_base_url = http://controller:6080/vnc_auto.html

[glance]
...
api_servers = http://controller:9292

[oslo_concurrency]
...
lock_path = /var/lib/nova/tmp

[placement]
...
region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://controller:5000/v3
username = placement
password = dkagh1.

```
### 2) Compute Node 가상화 지원 확인
```bash
# compute Node가 가상 머신에 대한 하드웨어 가속을 지원하는지 확인
$ egrep -c '(vmx|svm)' /proc/cpuinfo
# 결과값이 1보다 커야 가상머신 생성 가능

# 결과값이 0일때
$ vi /etc/nova/nova-compute.conf

[libvirt]
...
virt_type = qemu
```
### 5) Nova 재시작
```bash
$ service nova-compute restart
```

## 3. Compute Node를 cell database에 추가
```bash
# controller에서 실행
# admin 계정으로 접속
$ . admin-openrc

# compute host가 데이터베이스 안에 있는지 확인
$ openstack compute service list --service nova-compute

# compute host 탐색
$ su -s /bin/sh -c "nova-manage cell_v2 discover_hosts --verbose" nova

# 새로운 compute node를 추가
$ nova-manage cell_v2 discover_hosts
```


## 4. Verify operation - Controller Node -- Compute Node 확인
```bash
# controller에서 실행
# admin 계정으로 접속
$ . admin-openrc

# Compute Service가 성공적으로 시작 / 등록 되었는지 확인
# 이 명령어의 결과값은 controller node의 사용 준비된 2개의 서비스 컴포넌트와 compute node의 사용준비된 1개의 서비스 컴포넌트가 출력 되어야 함
$ openstack compute service list

+----+----------------+------------+----------+---------+-------+----------------------------+
| ID | Binary         | Host       | Zone     | Status  | State | Updated At                 |
+----+----------------+------------+----------+---------+-------+----------------------------+
|  4 | nova-scheduler | controller | internal | enabled | up    | 2020-08-28T06:16:21.000000 |
|  6 | nova-conductor | controller | internal | enabled | up    | 2020-08-28T06:16:21.000000 |
|  8 | nova-compute   | compute    | nova     | enabled | up    | 2020-08-28T06:16:28.000000 |
+----+----------------+------------+----------+---------+-------+----------------------------+



# 구성한 서비스의 엔드포인트가 Identity 서비스와 연결이 되었는지 확인
$ openstack catalog list

+-----------+-----------+-----------------------------------------+
| Name      | Type      | Endpoints                               |
+-----------+-----------+-----------------------------------------+
| nova      | compute   | RegionOne                               |
|           |           |   admin: http://controller:8774/v2.1    |
|           |           | RegionOne                               |
|           |           |   internal: http://controller:8774/v2.1 |
|           |           | RegionOne                               |
|           |           |   public: http://controller:8774/v2.1   |
|           |           |                                         |
| glance    | image     | RegionOne                               |
|           |           |   internal: http://controller:9292      |
|           |           | RegionOne                               |
|           |           |   admin: http://controller:9292         |
|           |           | RegionOne                               |
|           |           |   public: http://controller:9292        |
|           |           |                                         |
| keystone  | identity  | RegionOne                               |
|           |           |   public: http://controller:5000/v3/    |
|           |           | RegionOne                               |
|           |           |   admin: http://controller:5000/v3/     |
|           |           | RegionOne                               |
|           |           |   internal: http://controller:5000/v3/  |
|           |           |                                         |
| placement | placement | RegionOne                               |
|           |           |   public: http://controller:8778        |
|           |           | RegionOne                               |
|           |           |   admin: http://controller:8778         |
|           |           | RegionOne                               |
|           |           |   internal: http://controller:8778      |
|           |           |                                         |
+-----------+-----------+-----------------------------------------+



# 이미지 업로드 확인
$ openstack image list

+--------------------------------------+--------+--------+
| ID                                   | Name   | Status |
+--------------------------------------+--------+--------+
| 8a683f5a-59cb-4139-97b3-8312b5031c45 | cirros | active |
+--------------------------------------+--------+--------+



# 셀과 placement서비스의 작동 확인
$ nova-status upgrade check

+-----------------------------------------------------+
| Upgrade Check Results                               |
+-----------------------------------------------------+
| Check: Cells v2                                     |
| Result: Success                                     |
| Details: None                                       |
+-----------------------------------------------------+
| Check: Placement API                                |
| Result: Failure                                     |
| Details: Placement service credentials do not work. |
+-----------------------------------------------------+
| Check: Ironic Flavor Migration                      |
| Result: Success                                     |
| Details: None                                       |
+-----------------------------------------------------+
| Check: Request Spec Migration                       |
| Result: Success                                     |
| Details: None                                       |
+-----------------------------------------------------+
| Check: Console Auths                                |
| Result: Success                                     |
| Details: None                                       |
+-----------------------------------------------------+
```
