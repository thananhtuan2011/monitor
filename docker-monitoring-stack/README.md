# docker-monitoring-stack
Grafana Prometheus Node-Exporter cAdvisor - Docker Monitoring Stack

## Boot

Boot the stack with docker compose (or `make up`):

```bash
docker-compose up -d
```

Ensure all containers are running:

```bash
docker-compose ps
```

The output should looke like this:

```bash
    Name                   Command                  State               Ports         
--------------------------------------------------------------------------------------
cadvisor        /usr/bin/cadvisor -logtostderr   Up (healthy)   8080/tcp              
grafana         /run.sh                          Up             0.0.0.0:3000->3000/tcp
node-exporter   /bin/node_exporter --path. ...   Up             9100/tcp              
prometheus      /bin/prometheus --config.f ...   Up             0.0.0.0:9090->9090/tcp
alertmanager    /bin/alertmanager --config ...   Up             0.0.0.0:9093->9093/tcp
```

## Authentication

Grafana, Prometheus and Alertmanager are **not published directly**. On the server they sit
behind the existing **nginx reverse proxy** (HTTP Basic Auth; SSL to be enabled later), reached by subdomain.

The nginx config lives in [configs/nginx/conf.d/](configs/nginx/conf.d/) and is deployed to
`/data/dockers/nginx/conf.d/` on the server. The nginx container must share the docker
network `monitoring` so it can resolve the services by name:

```bash
docker network connect monitoring <nginx_container>
```

Default credentials (change before any real use): user `admin`, password `monitor_bcons.`

To change/add users, regenerate the htpasswd file:

```bash
# requires openssl (apr1) or apache2-utils (htpasswd)
openssl passwd -apr1 "my-new-password" | sed 's/^/admin:/' > configs/nginx/conf.d/.htpasswd
# then reload nginx
docker exec <nginx_container> nginx -s reload
```

## Access Grafana

Access grafana at `http://grafana.bcons-innovation.com.vn`, log in
with the basic-auth credentials above, and you should see the two dashboards that was provisioned:

![](./assets/grafana-home.png)

Once you select the nodes dashboard, it should look something like this:

![](./assets/grafana-dashboard.png)

When you select ["Alerting" and "Alert rules"](http://localhost:3000/alerting/list) you will find the recording and alerting rules:

![](./assets/grafana-alerting-home.png)

We can expand the alerting rules:

![](./assets/grafana-alerting-rules.png)

And then we can view more detail on a alert rule:

![](./assets/grafana-alerting-detail.png)

And for our container metrics we can access the **Container Metrics** dashboard:

![](./assets/grafana-container-metrics.png)

## Endpoints

External access goes through the existing nginx (basic auth) by subdomain:

| Container      | Internal Endpoint         | External Endpoint (via nginx, basic auth)        |
| -------------- | ------------------------- |------------------------------------------------- |
| Grafana        | http://grafana:3000       | http://grafana.bcons-innovation.com.vn           |
| Prometheus     | http://prometheus:9090    | http://prometheus.bcons-innovation.com.vn        |
| Node-Exporter  | http://node-exporter:9100 | N/A                                              |
| cAdvisor       | http://cadvisor:8080      | N/A                                              |
| Alertmanager   | http://alertmanager:9093  | http://alertmanager.bcons-innovation.com.vn      |

## Cleanup

To remove the containers using docker compose (or `make clean`):

```bash
docker-compose down
```
