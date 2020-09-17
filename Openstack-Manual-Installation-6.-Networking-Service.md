# Networking Service 
- Networking Service : 다른 OpenStack서비스들의 네트워크를 생성하고 인터페이스 디바이스에 대한 연결을 관리<br><br>
- Provider Network : 가장 기본적인 네트워크 방식, Layer2의 기술들을 사용
- Self-service Network : Provider Network서비스에 Layer3의 기술들을 추가

## Neutron 구성요소
- Neutron-server : 컨트롤러 노드에 설치. 네트워크, 서브넷, 라우터 생성 및 삭제와 SQL데이터베이스 관리 요청을 API를 통해 받아들임
- Neutron Plug-in : 다양한 소프트웨어, 하드웨어 기반의 기술을 사용해 네트워크를 구축<br>
    - Core Plug-in : L2 네트워킹 및 IP 주소관리와 같은 중요한 역할을 수행<br>
    - Service Plug-in : 방화벽, 로드밸런싱, VPN과같은 부가적인 역할을 수행<br>
- ML2(Module Layer 2) neutron plug-in : 다양한 Layer2 네트워크 기술을 동시에 사용할 수 있도록 해주는 프레임워크<br>
    - Type Driver : Openstack 네트워크의 작동 방식 (ex : VLAN, GRE, VXLAN)
    - Mechanism drivers : OpenStack 네트워크에 액세스하는 메커니즘을 정의 (ex : Open vSwitch, Linux bridge, L2 population)
- Layer3 agent : Neutron-server로부터 라우터 관리, 라우팅, 플로팅IP에 대한 메세지를 받아 관리
- DHCP agent : Neutron-server로부터 네트워크 삭제 및 생성에 대한 메세지를 받으며 dnsmasq기능을 사용해 DHCP서버로 사용됨
- Metadata agent : Neutron-server와 통신하며 IP주소, 호스트네임, 프로젝트 등 인스턴스가 요청한 정보를 제공
## 1. Controller Node 설정
### 1) DB 설정
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE neutron;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'localhost' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'%' IDENTIFIED BY 'dkagh1.';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
### 2) Neutron 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# neutron 유저 생성
$ openstack user create --domain default --password-prompt neutron

# service 프로젝트의 neutron유저에게 admin 권한 부여
$ openstack role add --project service --user neutron admin

# neutron 서비스 생성
$ openstack service create --name neutron --description "OpenStack Networking" network

# Networking service API endpoint - public 생성
$ openstack endpoint create --region RegionOne network public http://controller:9696

# Networking service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne network internal http://controller:9696

# Networking service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne network admin http://controller:9696
```
### 3) Neutron 설치 및 설정
```bash
$ apt install neutron-server neutron-plugin-ml2 \
  neutron-linuxbridge-agent neutron-l3-agent neutron-dhcp-agent \
  neutron-metadata-agent

# nova 설정파일 수정
$ vi /etc/neutron/neutron.conf
# 해당부분만 변경 및 추가

[database]
...
connection = mysql+pymysql://neutron:dkagh1.@controller/neutron

[DEFAULT]
...
core_plugin = ml2
service_plugins = router
allow_overlapping_ips = true
transport_url = rabbit://openstack:dkagh1.@controller
auth_strategy = keystone
notify_nova_on_port_status_changes = true
notify_nova_on_port_data_changes = true

[keystone_authtoken]
...
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = dkagh1.

[nova]
...
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = nova
password = dkagh1.

[oslo_concurrency]
...
lock_path = /var/lib/neutron/tmp



# Modular Layer 2 (ML2) plug-in 설정파일 수정
$ vi /etc/neutron/plugins/ml2/ml2_conf.ini
# 해당부분만 변경 및 추가

[ml2]
...
type_drivers = flat,vlan,vxlan
tenant_network_types = vxlan
mechanism_drivers = linuxbridge,l2population
extension_drivers = port_security

[ml2_type_flat]
...
flat_networks = provider

[ml2_type_vxlan]
...
vni_ranges = 1:1000

[securitygroup]
...
enable_ipset = true



# Linux bridge agent 설정파일 수정
$ vi /etc/neutron/plugins/ml2/linuxbridge_agent.ini
# 해당부분만 변경 및 추가

[linux_bridge]
physical_interface_mappings = provider:ens33
[vxlan]
enable_vxlan = true
local_ip = 192.168.123.11
l2_population = true

[securitygroup]
...
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver


$ sysctl net.bridge.bridge-nf-call-iptables

$ sysctl net.bridge.bridge-nf-call-ip6tables


# layer-3 agent 설정파일 수정
$ vi /etc/neutron/l3_agent.ini
# 해당부분만 변경 및 추가

[DEFAULT]
...
interface_driver = linuxbridge



# DHCP agent 설정파일 수정
$ vi /etc/neutron/dhcp_agent.ini
# 해당부분만 변경 및 추가

[DEFAULT]
...
interface_driver = linuxbridge
dhcp_driver = neutron.agent.linux.dhcp.Dnsmasq
enable_isolated_metadata = true



# metadata agent 설정파일 수정
$ vi /etc/neutron/metadata_agent.ini
# 해당부분만 변경 및 추가

[DEFAULT]
...
nova_metadata_host = controller
metadata_proxy_shared_secret = dkagh1.


# nova 설정파일 수정
vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가
...
[neutron]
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
metadata_proxy_shared_secret = dkagh1.


```
### 4) DB 구성
```bash
$ su -s /bin/sh -c "neutron-db-manage --config-file /etc/neutron/neutron.conf \
  --config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head" neutron
```
### 5) Neutron 재시작
```bash
$ service nova-api restart
$ service neutron-server restart
$ service neutron-linuxbridge-agent restart
$ service neutron-dhcp-agent restart
$ service neutron-metadata-agent restart
$ service neutron-l3-agent restart
```
## 2. Compute Node 설정
### 1) Neutron 설치 및 설정
```bash
$ apt install neutron-linuxbridge-agent

# nova 설정파일 수정
$ vi /etc/neutron/neutron.conf
# 해당부분만 변경 및 추가

[DEFAULT]
...
transport_url = rabbit://openstack:dkagh1.@controller

[DEFAULT]
...
auth_strategy = keystone

[keystone_authtoken]
...
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = dkagh1.

[oslo_concurrency]
...
lock_path = /var/lib/neutron/tmp


# Linux bridge agent 설정파일 수정
$ vi /etc/neutron/plugins/ml2/linuxbridge_agent.ini
# 해당부분만 변경 및 추가

[linux_bridge]
physical_interface_mappings = provider:ens33

[vxlan]
enable_vxlan = true
local_ip = 192.168.123.22
l2_population = true

[securitygroup]
...
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver


$ sysctl net.bridge.bridge-nf-call-iptables

$ sysctl net.bridge.bridge-nf-call-ip6tables


# nova 설정파일 수정
vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가
...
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
```
### 2) Neutron 재시작
```bash
$ service nova-compute restart
$ service neutron-linuxbridge-agent restart
```
### 해결한 오류
```bash
Sep 1 08:42:52 controller systemd[1]: Stopping Openstack Neutron Linux Bridge Agent...
Sep 1 08:42:52 controller systemd[1]: Stopped Openstack Neutron Linux Bridge Agent. 
Sep 1 08:42:52 controller systemd[1]: Starting Openstack Neutron Linux Bridge Agent... 
Sep 1 08:42:52 controller systemd[1]: Started Openstack Neutron Linux Bridge Agent. 
Sep 1 08:42:54 controller systemd-udevd[52594]: link_config: autonegotiation is unset or enabled, the speed and duplex are not writable. 
Sep 1 08:42:54 controller systemd-udevd[52594]: Could not generate persistent MAC address for vxlan-1: No such file or directory 
Sep 1 08:42:54 controller networkd-dispatcher[1126]: WARNING:Unknown index 16 seen, reloading interface list 
Sep 1 08:42:54 controller systemd-networkd[1002]: vxlan-1: Link UP Sep 1 08:42:54 controller systemd-networkd[1002]: vxlan-1: Gained carrier 
Sep 1 08:42:54 controller systemd-networkd[1002]: vxlan-1: Link DOWN Sep 1 08:42:54 controller systemd-networkd[1002]: vxlan-1: Lost carrier 
Sep 1 08:42:54 controller networkd-dispatcher[1126]: Failed to request link: No such device Sep 1 08:42:54 controller networkd-dispatcher[1126]: ERROR:Failed to get interface "vxlan-1" status: Command '['/bin/networkctl', 'status', '--no-pager', '--no-legend', '--', 'vxlan-1']' returned non-zero 
exit status 1.
```
- service neutron-linuxbridge-agent 시작시 생기는 syslog 내용<br>
```bash
# 이 두 명령어가 제대로 작동 X
$ sysctl net.bridge.bridge-nf-call-iptables
$ sysctl net.bridge.bridge-nf-call-ip6tables

# 다음 명령어를 실행
$ vim /etc/sysctl.d/51-linuxbr-agent.conf

net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1

```
