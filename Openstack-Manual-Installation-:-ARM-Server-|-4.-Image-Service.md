# Image Service
- Image Service : 사용자에게 가상머신 이미지 검색, 등록, 사용을 제공
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE glance;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'localhost' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'%' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
### 2) Glance 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# glance 유저 생성
$ openstack user create --domain default --password-prompt glance

# service 프로젝트의 glance유저에게 admin 권한 부여
$ openstack role add --project service --user glance admin

# glance 서비스 생성
$ openstack service create --name glance --description "OpenStack Image" image

# Image service API endpoint - public 생성
$ openstack endpoint create --region RegionOne image public http://controller:9292

# Image service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne image internal http://controller:9292

# Image service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne image admin http://controller:9292
```
### 3) Glance 설치 및 설정
```bash
$ apt install glance

$ vi /etc/glance/glance-api.conf
# 해당부분만 변경 및 추가

[database]

connection = mysql+pymysql://glance:dkagh1.@controller/glance


[keystone_authtoken]
...
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = glance
password = dkagh1.


[paste_deploy]
...
flavor = keystone


[glance_store]
...
stores = file,http
default_store = file
filesystem_store_datadir = /var/lib/glance/images/
```
- 참고<br>
오픈스택 Glance 문서에는 glance-registry 서비스와 API를 설정하는것이 있지만
Queens release부터 glance-registry를 지원 중단함으로서 
Queens release 이상을 사용한다면 glance-registry 설정 할 필요가 없음 
### 4) DB 동기화
```bash
$ su -s /bin/sh -c "glance-manage db_sync" glance
```
### 5) Glance-api 재시작
```bash
$ service glance-api restart
```
### 6) Verify operation - 이미지 업로드
```bash
# admin 계정으로 접속
$ . admin-openrc

# 이미지 업로드를 위해 cirros 이미지 다운
$ wget http://download.cirros-cloud.net/0.5.1/cirros-0.5.1-x86_64-disk.img

# cirros 이미지 업로드
$ openstack image create "cirros" \
  --file cirros-0.5.1-x86_64-disk.img \
  --disk-format qcow2 --container-format bare \
  --public

# 이미지 업로드 확인
$ openstack image list

```
