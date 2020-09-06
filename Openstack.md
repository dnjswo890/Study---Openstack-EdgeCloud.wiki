# Openstack
- Openstack은 클라우드 운영체제
### 운영체제
![os](https://user-images.githubusercontent.com/66814895/92318385-a08a0c00-f046-11ea-9d56-4f6b6bde4915.png)
- Scheduler: 프로세스에게 필요한 리소스를 할당하는 역할
- API(Application Programming Interface) : 프로세스, 프로그램들이 서로 상호작용하는 것을 도와주는 매개체 
- Filesystem : 디스크에 저장되어 있는 정보를 쉽게 발견 및 접근할 수 있도록 보관 또는 관리하는 방법
### Openstack
![metaos](https://user-images.githubusercontent.com/66814895/92318381-9962fe00-f046-11ea-8673-fa451b920ef1.png)
- Nova : OS의 Scheduler에 해당. 인스턴스에 정해진 리소스들을 할당하는 서비스
- REST API(Representational State Transfer API) : OS의 API에 해당. API를 웹을 통해 구현한 것으로 오픈스택 서비스들의 상호작용 및 통신을 담당
- Cinder/Swift : OS의 Filesystem에 해당. 스토리지를 Nova에게 제공하여 데이터의 저장 및 관리를 담당