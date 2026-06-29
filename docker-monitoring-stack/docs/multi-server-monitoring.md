# Monitoring multiple servers

This stack monitors **3 servers** with a central (pull) model:

| Server | Role                                   | WireGuard IP |
| ------ | -------------------------------------- | ------------ |
| srv08  | **Hub** — Prometheus + Grafana + Alertmanager + its own exporters | `10.8.0.1` |
| srv09  | Agent — node-exporter + cadvisor only  | `10.8.0.2`   |
| srv10  | Agent — node-exporter + cadvisor only  | `10.8.0.3`   |

Only the hub runs Prometheus/Grafana/Alertmanager. The hub's Prometheus scrapes
the exporters of all three servers over a **WireGuard** overlay, so nothing
except the WireGuard UDP port is exposed to the public Internet.

```
                 ┌──────────────── srv08 (hub) ────────────────┐
                 │ Prometheus + Grafana + Alertmanager          │
                 │ node-exporter + cadvisor (self)              │
                 └───────┬───────────────────────┬──────────────┘
            scrape 10.8.0.2:9100/8080   scrape 10.8.0.3:9100/8080
                         │                       │
            ┌────────────▼─────────┐  ┌──────────▼───────────┐
            │ srv09 10.8.0.2       │  │ srv10 10.8.0.3       │
            │ node-exporter+cadvisor│  │ node-exporter+cadvisor│
            └──────────────────────┘  └──────────────────────┘
```

## 1. WireGuard overlay (hub-and-spoke)

Install WireGuard on all three servers (`apt install wireguard` / `dnf install wireguard-tools`).

Generate a key pair on **each** server:

```bash
wg genkey | tee privatekey | wg pubkey > publickey
```

### Hub — `/etc/wireguard/wg0.conf` (srv08)

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <HUB_PRIVATE_KEY>

[Peer]                       # srv09
PublicKey = <SRV09_PUBLIC_KEY>
AllowedIPs = 10.8.0.2/32

[Peer]                       # srv10
PublicKey = <SRV10_PUBLIC_KEY>
AllowedIPs = 10.8.0.3/32
```

### Agent — `/etc/wireguard/wg0.conf` (srv09; srv10 uses Address 10.8.0.3/24)

```ini
[Interface]
Address = 10.8.0.2/24
PrivateKey = <SRV09_PRIVATE_KEY>

[Peer]                       # hub
PublicKey = <HUB_PUBLIC_KEY>
Endpoint = <HUB_PUBLIC_IP>:51820
AllowedIPs = 10.8.0.1/32
PersistentKeepalive = 25     # keeps the NAT path open so the hub can scrape
```

Bring it up and enable on boot (all servers):

```bash
wg-quick up wg0
systemctl enable wg-quick@wg0
```

Verify connectivity from the hub:

```bash
ping 10.8.0.2 && ping 10.8.0.3
```

### Firewall

- Public: open **UDP 51820** only (WireGuard). Keep 9090/9100/8080/3000 closed publicly.
- The exporters bind to the WireGuard IP only (see compose below), so they are
  unreachable from the public interface regardless.

## 2. Agents on srv09 / srv10

Copy [docker-compose.agent.yml](../docker-compose.agent.yml) to each agent server.
Create a `.env` next to it with the server's WireGuard IP:

```bash
# srv09
echo "WG_IP=10.8.0.2" > .env
# srv10
echo "WG_IP=10.8.0.3" > .env
```

Start (WireGuard must already be up so docker can bind to WG_IP):

```bash
docker compose -f docker-compose.agent.yml up -d
```

## 3. Hub Prometheus

[configs/prometheus/prometheus.yml](../configs/prometheus/prometheus.yml) already lists
the three targets per job with `instance` pinned to `srv08/srv09/srv10`. Reload:

```bash
cd /data/dockers/monitor/docker-monitoring-stack
docker compose up -d --force-recreate prometheus
```

## 4. Verify

- Targets healthy: Prometheus → **Status → Targets**, all `node-exporter` and
  `cadvisor` targets `UP`.
- In Grafana the **Host / Container** dashboards' `$host` selector should list
  `srv08`, `srv09`, `srv10`.

## Notes

- If you add more servers, append a target block to each job in `prometheus.yml`
  and assign the next WireGuard IP.
- Alerts in [alerting-rules.yml](../configs/prometheus/alerting-rules.yml) match
  `job="node-exporter"` and fire per `instance`, so each server alerts independently.
