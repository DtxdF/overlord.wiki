# Using HAProxy with Data Plane API

Load-balancing and fault-tolerance in services can be very complex, but fortunately there are projects that make this task a little more pleasant. In this article, we will show you how to use the HAProxy (or technically Data Plane API) integration with Overlord.

We need to define a deployment file to deploy two metadata, the Makejail to deploy HAProxy with Data Plane API, which will install our configuration file for HAProxy and must start Data Plane API in the `start` stage. The other metadata is the configuration file for HAProxy.

**dataplaneapi-metadata.yml**:

```yaml
kind: metadata
datacenters:
  main:
    entrypoint: 'http://127.0.0.1:8888'
    access_token: '<access token>'
deployIn:
  labels:
    - desktop
metadata:
  haproxy.makejail: |
    ARG haproxy_tag=13.5
    ARG haproxy_ajspec=gh+AppJail-makejails/haproxy

    OPTION start
    OPTION overwrite=force
    OPTION copydir=${OVERLORD_METADATA}
    OPTION file=/haproxy.conf

    FROM --entrypoint "${haproxy_ajspec}" haproxy:${haproxy_tag}

    INCLUDE gh+DtxdF/efficient-makejail

    SYSRC haproxy_enable=YES
    SYSRC haproxy_config=/haproxy.conf
    
    SERVICE haproxy start

    STOP

    STAGE start

    WORKDIR /dataplaneapi

    RUN daemon \
            -r \
            -t "Data Plane API" \
            -P .master \
            -p .pid \
            -o .log \
                ./dataplaneapi \
                    -f /usr/local/etc/dataplaneapi.yml \
                    --host=0.0.0.0 \
                    --port=5555 \
                    --spoe-dir=/usr/local/etc/haproxy/spoe \
                    --haproxy-bin=/usr/local/sbin/haproxy \
                    --reload-cmd="service haproxy reload" \
                    --restart-cmd="service haproxy restart" \
                    --status-cmd="service haproxy status" \
                    --maps-dir=/usr/local/etc/haproxy/maps \
                    --config-file=/haproxy.conf \
                    --ssl-certs-dir=/usr/local/etc/haproxy/ssl \
                    --general-storage-dir=/usr/local/etc/haproxy/general \
                    --dataplane-storage-dir=/usr/local/etc/haproxy/dataplane \
                    --log-to=file \
                    --userlist=dataplaneapi
  haproxy.conf: |
    userlist dataplaneapi
      user admin insecure-password cuwBvS5XMphtCNuC

    global
      daemon
      log 127.0.0.1:514 local0
      log-tag HAProxy

    defaults
      mode http
      log global
      option httplog
      timeout client 30s
      timeout server 50s
      timeout connect 10s
      timeout http-request 10s

    frontend web
      bind :80
      default_backend web

    backend web
      option httpchk HEAD /
      balance roundrobin
```

Now we need to define the deployment file to deploy HAProxy with Data Plane API. Remember that now this service will act as a reverse proxy to the service we want to deploy, so for the client's point of view, instead of using the IP address of the server where the service is deployed, we will use the IP address of the server where HAProxy is deployed. The port is entirely up to you, but in the above case the frontend is configured to use port `80`. The backend is important for Overlord as it is the part that touches to add, update or remove your service from the HAProxy configuration file.

**dataplaneapi.yml**:

```yaml
kind: directorProject
datacenters:
  main:
    entrypoint: 'http://127.0.0.1:8888'
    access_token: '<access token>'
deployIn:
  labels:
    - desktop
projectName: load-balancer
projectFile: |
  options:
    - alias:
    - ip4_inherit:
  services:
    haproxy:
      makejail: !ENV '${OVERLORD_METADATA}/haproxy.makejail'
      arguments:
        - haproxy_tag: 14.2-dataplaneapi
```

The next step is to configure each API server to point to the Data Plane API. The credentials we defined in the metadata are also important and should be here.

**/usr/local/etc/overlord.yml**:

```yaml
dataplaneapi:
  auth:
    username: 'admin'
    password: 'cuwBvS5XMphtCNuC'
  entrypoint: 'http://100.65.139.52:5555'
```

After all this, we can finally define the deployment file for our service. As in other integrations, Overlord intercepts the labels and performs some tasks, in this case the relevant labels are `overlord.load-balancer:1` to use Data Plane API, `overlord.load-balancer.backend:web` indicating the backend, `overlord.load-balancer.interface:tailcale0` the interface where to get the IP address, `overlord.load-balancer.port` the external port of the service that should be accessible from HAProxy, and `overlord.load-balancer.set.check:"enabled"` an optional parameter to enable health checkers.

**hello-http.yml**:

```yaml
kind: directorProject
datacenters:
  main:
    entrypoint: 'http://127.0.0.1:8888'
    access_token: '<access token>'
deployIn:
  labels:
    - services
projectName: hello-http
projectFile: |
  options:
    - virtualnet: ':<random> default'
    - nat:
  services:
    darkhttpd:
      makejail: 'gh+DtxdF/hello-http-makejail'
      options:
        - expose: '8123:80 ext_if:tailscale0 on_if:tailscale0'
        - label: 'overlord.load-balancer:1'
        - label: 'overlord.load-balancer.backend:web'
        - label: 'overlord.load-balancer.interface:tailscale0'
        - label: 'overlord.load-balancer.interface.port:8123'
        - label: 'overlord.load-balancer.set.check:"enabled"'
      arguments:
        - darkhttpd_tag: 14.2
```

The last step is to deploy the previous deployment files.

```console
# overlord apply -f dataplaneapi-metadata.yml
# overlord apply -f dataplaneapi.yml
# overlord get-info -f dataplaneapi.yml -t projects --filter-per-project
datacenter: http://127.0.0.1:8888
  entrypoint: main
  chain: None
  labels:
    - all
    - desktop
    - vm-only
  projects:
    load-balancer:
      state: DONE
      last_log: 2025-03-28_16h15m08s
      locked: False
      services:
        - {'name': 'haproxy', 'status': 0, 'jail': '7b117fc877'}
      up:
        operation: COMPLETED
        output:
         rc: 0
         stdout: {'errlevel': 0, 'message': None, 'failed': []}
        last_update: 1 minute and 39.84 seconds
        job_id: 3
        labels:
         error: False
         message: None
# overlord apply -f hello-http.yml
# overlord get-info -f hello-http.yml -t projects --filter-per-project
datacenter: http://127.0.0.1:8888
  entrypoint: main
  chain: bravo
  labels:
    - all
    - centralita
    - services
  projects:
    hello-http:
      state: DONE
      last_log: 2025-03-28_20h10m47s
      locked: False
      services:
        - {'name': 'darkhttpd', 'status': 0, 'jail': 'dd64b00511'}
      up:
        operation: COMPLETED
        output:
         rc: 0
         stdout: {'errlevel': 0, 'message': None, 'failed': []}
        last_update: 1 minute and 33.07 seconds
        job_id: 4
        labels:
         error: False
         message: None
         load-balancer:
           services:
             darkhttpd:
               error: False
               message: (project:hello-http, service:darkhttpd, backend:web, serverid:f4b9e170-67bb-403e-88da-112c55b45fce, code:202) server has been successfully added.
         skydns:
           services:
             darkhttpd:
               error: False
               message: None
datacenter: http://127.0.0.1:8888
  entrypoint: main
  chain: delta
  labels:
    - all
    - service002
    - services
  projects:
    hello-http:
      state: DONE
      last_log: 2025-03-28_16h19m22s
      locked: False
      services:
        - {'name': 'darkhttpd', 'status': 0, 'jail': '47103bd9dd'}
      up:
        operation: COMPLETED
        output:
         rc: 0
         stdout: {'errlevel': 0, 'message': None, 'failed': []}
        last_update: 24.39 seconds
        job_id: 4
        labels:
         error: False
         message: None
         load-balancer:
           services:
             darkhttpd:
               error: False
               message: (project:hello-http, service:darkhttpd, backend:web, serverid:853b1cf5-28d5-4a47-83d6-b32a913685c1, code:202) server has been successfully added.
         skydns:
           services:
             darkhttpd:
               error: False
               message: None
datacenter: http://127.0.0.1:8888
  entrypoint: main
  chain: echo
  labels:
    - all
    - service001
    - services
  projects:
    hello-http:
      state: DONE
      last_log: 2025-03-28_16h17m52s
      locked: False
      services:
        - {'name': 'darkhttpd', 'status': 0, 'jail': '0a104b5397'}
      up:
        operation: COMPLETED
        output:
         rc: 0
         stdout: {'errlevel': 0, 'message': None, 'failed': []}
        last_update: 1 minute and 45.65 seconds
        job_id: 4
        labels:
         error: False
         message: None
         load-balancer:
           services:
             darkhttpd:
               error: False
               message: (project:hello-http, service:darkhttpd, backend:web, serverid:cf60be22-3e3a-492a-ab73-9eb0b8880738, code:202) server has been successfully added.
         skydns:
           services:
             darkhttpd:
               error: False
               message: None
```

**Testing**:

```console
# curl http://100.65.139.52
Hello, world!
UUID: 650d2b7c-707b-462f-9e11-2ec0d0498a0c
# curl http://100.65.139.52
Hello, world!
UUID: 482298ce-a651-4a49-a5a4-076121bd281a
# curl http://100.65.139.52
Hello, world!
UUID: 88e2d804-e779-4f50-a31a-56b4e1566631
```
