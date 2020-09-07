# Horizon Service
- Identity service : 유저가 대시보드를 통하여 오픈스택의 리소스를 제어 가능하게 해줌
### 1) Horizon 설치 및 설정
```bash
$ apt install openstack-dashboard

$ vi /etc/openstack-dashboard/local_settings.py
# 해당부분만 변경 및 추가
...
OPENSTACK_HOST = "192.168.123.11"

ALLOWED_HOSTS = ['*']

SESSION_ENGINE = 'django.contrib.sessions.backends.cache'

CACHES = {
    'default': {
         'BACKEND': 'django.core.cache.backends.memcached.MemcachedCache',
         'LOCATION': '192.168.123.11:11211',
    }
}

OPENSTACK_KEYSTONE_URL = "http://%s:5000/v3" % OPENSTACK_HOST

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True

OPENSTACK_API_VERSIONS = {
    "identity": 3,
    "image": 2,
    "volume": 3,
}

OPENSTACK_KEYSTONE_DEFAULT_DOMAIN = "Default"

OPENSTACK_KEYSTONE_DEFAULT_ROLE = "user"

TIME_ZONE = "Asia/Seoul"


vi /etc/apache2/conf-available/openstack-dashboard.conf
# 해당부분만 변경 및 추가
...
WSGIApplicationGroup %{GLOBAL}


$ service apache2 reload
```
