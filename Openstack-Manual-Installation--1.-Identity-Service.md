# Identity Service 
- Identity service : 인증, 권한을 관리하고 서비스 카탈로그를 제공하는 통일된 하나의 포인트를 제공 <br>
  Openstack의 서비스 및 리소스를 사용하려면 Identity Service(Keystone)을 통해 인증을 받아야 사용 가능
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE keystone;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' IDENTIFIED BY 'dkagh1';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
### 2) Keystone 설치 및 설정
```bash
$ apt install keystone

$ vi /etc/keystone/keystone.conf
# 해당부분만 변경 및 추가

[database]

connection = mysql+pymysql://keystone:dkagh1.@controller/keystone

[token]
...
provider = fernet
```
### 3) DB 동기화
```bash
$ su -s /bin/sh -c "keystone-manage db_sync" keystone
```
### 4) Fernet 키 저장소 초기화
```bash
$ keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
$ keystone-manage credential_setup --keystone-user keystone --keystone-group keystone
```
### 5) Keystone 부트스트래핑
```bash
$ keystone-manage bootstrap --bootstrap-password dkagh1.\
  --bootstrap-admin-url http://controller:5000/v3/ \
  --bootstrap-internal-url http://controller:5000/v3/ \
  --bootstrap-public-url http://controller:5000/v3/ \
  --bootstrap-region-id RegionOne
```
### 6) Apache HTTP 서버 구성
```bash
$ vi /etc/apache2/apache2.conf
# 해당부분 추가

ServerName controller

$ service apache2 restart
```
### 7) Admin 계정 구성
```bash
$ export OS_USERNAME=admin
$ export OS_PASSWORD=dkagh1.
$ export OS_PROJECT_NAME=admin
$ export OS_USER_DOMAIN_NAME=Default
$ export OS_PROJECT_DOMAIN_NAME=Default
$ export OS_AUTH_URL=http://controller:5000/v3
$ export OS_IDENTITY_API_VERSION=3
```
### 8) 도메인, 프로젝트, 사용자, 역할 생성
```bash
# example domain 생성
$ openstack domain create --description "An Example Domain" example

+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | An Example Domain                |
| enabled     | True                             |
| id          | 9bbb99d9ca534d75880c0ca94126c0f5 |
| name        | example                          |
| tags        | []                               |
+-------------+----------------------------------+



# service project 생성
$ openstack project create --domain default \
  --description "Service Project" service

+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | Service Project                  |
| domain_id   | default                          |
| enabled     | True                             |
| id          | 1adea8e3ac224cc588b11de1662c81dd |
| is_domain   | False                            |
| name        | service                          |
| parent_id   | default                          |
| tags        | []                               |
+-------------+----------------------------------+



# myproject 생성
$ openstack project create --domain default \
  --description "Demo Project" myproject

+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | Demo Project                     |
| domain_id   | default                          |
| enabled     | True                             |
| id          | 67e712021f0747c0831d471696357161 |
| is_domain   | False                            |
| name        | myproject                        |
| parent_id   | default                          |
| tags        | []                               |
+-------------+----------------------------------+



# myuser 생성
$ openstack user create --domain default \
  --password-prompt myuser

+---------------------+----------------------------------+
| Field               | Value                            |
+---------------------+----------------------------------+
| domain_id           | default                          |
| enabled             | True                             |
| id                  | 8d46077fd4544061b252d84a34490204 |
| name                | myuser                           |
| options             | {}                               |
| password_expires_at | None                             |
+---------------------+----------------------------------+



# myrole 생성
$ openstack role create myrole

+-------------+----------------------------------+
| Field       | Value                            |
+-------------+----------------------------------+
| description | None                             |
| domain_id   | None                             |
| id          | 191291a63c6148d8a84442362dcf5afb |
| name        | myrole                           |
+-------------+----------------------------------+



# myuser에 myrole 추가
$ openstack role add --project myproject --user myuser myrole
```
### 8) Verify operation - 사용자 인증 확인
- 임시 OS_URL 및 OS_PASSWORD 환경변수를 unset
```bash
$ unset OS_AUTH_URL OS_PASSWORD
```
- admin 사용자로 인증 토큰을 요청
```bash
$ openstack --os-auth-url http://controller:5000/v3 \
  --os-project-domain-name default --os-user-domain-name default \
  --os-project-name admin --os-username admin token issue

+------------+--------------------------------------------------------------------------+
| Field      | Value                                                                    |
+------------+--------------------------------------------------------------------------+
| expires    | 2020-08-28T02:46:08+0000                                                 |
| id         | gAAAAABfSGHg1uOcSbEBnT1ZGe4BGmG4Jgp5UB0MUx90PtLSLfdvnwUT7RZ6Is4suc5dxJCn4Fy6t2_MCwm-Q8GtdmXvujnBm2T0WfX6QSSb7JMiClcQGwcM8e1na5zrU9Y6eXb94xgK01cswGtYUp7WvXFQG1FfrAZk_gbfvpZ8Kx6uPaWVvxM                                                                                   |
| project_id | 2495b948e0a447cd8dee32821d76614b                                         |
| user_id    | db50080ebd984c089e578140a9ea75f7                                         |
+------------+--------------------------------------------------------------------------+
```
- myuser 사용자로 인증 토큰을 요청
```bash
$ openstack --os-auth-url http://controller:5000/v3 \
  --os-project-domain-name Default --os-user-domain-name Default \
  --os-project-name myproject --os-username myuser token issue

+------------+--------------------------------------------------------------------------+
| Field      | Value                                                                    |
+------------+--------------------------------------------------------------------------+
| expires    | 2020-08-28T02:56:08+0000                                                 |
| id         | gAAAAABfSGQ40N9iRKGcvcGcQSyuW0Wu8sHJBuc8FzQWsTkBHPH9ERkf55ZIvMok6nudrXPHz6SV-9Z8Pv8qzs9nyXqsNEn6WMlkMe9mxR0Ui7WUTgGPoaK5257AahHduM1NAzc1vMBv5oMjwEUstn1vLsdLcjjDxFJ7cY_SMP333VUktE3aGH8                                                                                   |
| project_id | 67e712021f0747c0831d471696357161                                         |
| user_id    | 8d46077fd4544061b252d84a34490204                                         |
+------------+--------------------------------------------------------------------------+
```

## Openstack 클라이언트 환경 스크립트
- 생성된 openstack 계정으로 접속하기 위한 클라이언트 환경 스크립트 생성
<br><br>
- Admin 계정
```bash
$ vi admin-openrc

export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=admin
export OS_USERNAME=admin
export OS_PASSWORD=dkagh1.
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2

# . admin-openrc 을 통하여 admin 계정 접속 가능
$ . admin-openrc
```


- myuser 계정
```bash
$ vi myuser-openrc

export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=myproject
export OS_USERNAME=myuser
export OS_PASSWORD=dkagh1.
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2

# . myuser-openrc 을 통하여 myuser 계정 접속 가능
$ . myuser-openrc
```