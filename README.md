## Monitoring Stack

Stack monitoring lengkap — satu perintah langsung jalan.

![Dashboard](./screenshot-dashboard.png)

### Komponen
- Prometheus — scrape metrics tiap 15 detik
- Grafana — visualisasi dashboard realtime  
- Node Exporter — metrics CPU, RAM, disk

### Cara jalankan
```
docker compose up -d
```
Buka Grafana di localhost:3000

### Stack
Docker Compose · Prometheus · Grafana · Node Exporter