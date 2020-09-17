# Openstack 구성도
![92198648-dc3e9d80-eeaf-11ea-8712-6043ec6f667a](https://user-images.githubusercontent.com/66814895/93420633-5593b280-f8ea-11ea-863a-1565150d604f.jpg)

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
# Virtual Machine 생성
## 네트워크 종류
- Bridged : NIC에 IP를 추가하여 VM에 연결. Host(물리머신)와 Guest(가상머신)이 같은 IP대역을 가지게됨. 외부통신 및 내부통신 둘다 가능.
Bridged를 사용하려면 가상 NIC할당 가능한 IP가 존재해야함
- NAT(Network Address Translation) : 1개의 실제 공인 IP 주소에  다량의 가상 사설 IP 주소를 할당 및 매핑하는 주소 변환((Address Translation) 방식
- Host-Only : Host(물리머신)와 Guest(가상머신) 사이에 통신가능한 가상 네트워크 생성. 외부로 통신은 불가능.
### 네트워크 설정
외부 통신을 위한 NAT와 내부 통신용인 Host-only를 생성
- NAT 설정 
    - subnet : 192.168.122.0/24
    - gateway : 192.168.122.2
    - DHCP : yes
![nat](https://user-images.githubusercontent.com/66814895/92396715-73318100-f160-11ea-8867-7af82db95d05.png)
- Host-only 설정
     - subnet : 192.168.123.0/24
     - DHCP : yes

![host](https://user-images.githubusercontent.com/66814895/92410419-f792fc80-f17e-11ea-9096-b695b4eec293.png)

## VM 생성
- Controller Node
    - CPU : 4개. 인스턴스 생성을 위해 Intel VT-x 활성화
    - Memory : 8GB
    - Network Adapter : NAT(외부 통신용)
    - Network Adapter2 : Host-only(내부통신용)

![controller](https://user-images.githubusercontent.com/66814895/92410750-11810f00-f180-11ea-9ac3-a28ef74e2a9f.png)

- Compute Node
    - CPU : 4개. 인스턴스 생성을 위해 Intel VT-x 활성화
    - Memory : 4GB
    - Network Adapter : NAT(외부 통신용)
    - Network Adapter2 : Host-only(내부통신용)


![compute-create](https://user-images.githubusercontent.com/66814895/92410638-c0711b00-f17f-11ea-98cc-e0248e8c1d2b.png)