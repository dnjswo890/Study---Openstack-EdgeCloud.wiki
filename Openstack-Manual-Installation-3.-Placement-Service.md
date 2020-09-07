# Placement Service 
- Placement Service : 리소스의 클래스 별 사용 가능한 양과 사용중인 양을 확인
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE placement;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON placement.* TO 'placement'@'localhost' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON placement.* TO 'placement'@'%' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
### 2) Placement 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# placement 유저 생성
$ openstack user create --domain default --password-prompt placement

# service 프로젝트의 placement유저에게 admin 권한 부여
$ openstack role add --project service --user placement admin

# placement 서비스 생성
$ openstack service create --name placement --description "Placement API" placement

# placement service API endpoint - public 생성
$ openstack endpoint create --region RegionOne placement public http://controller:8778

# placement service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne placement internal http://controller:8778

# placement service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne placement admin http://controller:8778
```
### 3) Placement 설치 및 설정
```bash
$ apt install placement-api

$ vi /etc/placement/placement.conf
# 해당부분만 변경 및 추가

[placement_database]
...
connection = mysql+pymysql://placement:dkagh1.@controller/placement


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
username = placement
password = dkagh1.
```
### 4) DB 동기화
```bash
$ su -s /bin/sh -c "placement-manage db sync" placement
```
### 5) Apache2 재시작
```bash
$ service apache2 restart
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
