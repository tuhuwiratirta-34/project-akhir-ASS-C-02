# 📊 Project Akhir ASS-C — Monitoring & Logging System

> Proyek Administrasi Sistem Server — Implementasi sistem monitoring dan logging terpusat menggunakan Prometheus, Grafana, Loki, dan Alertmanager.

---

## 👥 Anggota Kelompok

| No | Nama | GitHub | Peran |
|----|------|--------|-------|
| 1 | (Nama Anggota 1) | @tuhuwiratirta-34 | Project Lead & Arsitektur |
| 2 | (Nama Anggota 2) | @username | Prometheus & Node Exporter |
| 3 | (Nama Anggota 3) | @username | Grafana & Dashboard |
| 4 | (Nama Anggota 4) | @username | Loki & Promtail (Logging) |
| 5 | (Nama Anggota 5) | @username | Keamanan & Alerting |
| 6 | (Nama Anggota 6) | @username | Testing, Laporan & Video |

---

## 🏗️ Arsitektur Sistem

```
[ Host / VM ]
     │
     ├── Node Exporter  (port 9100)  ──→  Prometheus (port 9090)  ──→  Grafana (port 3000)
     │                                          │                            │
     └── Promtail  ──────────────────→  Loki (port 3100)  ────────────────→ │
                                               │
                                        Alertmanager (port 9093)
```

---

## 🛠️ Stack Teknologi

| Service | Fungsi | Port |
|---------|--------|------|
| **Prometheus** | Metrics collector | 9090 |
| **Node Exporter** | System metrics agent | 9100 |
| **Grafana** | Visualisasi & Dashboard | 3000 |
| **Loki** | Log aggregator | 3100 |
| **Promtail** | Log collector/shipper | 9080 |
| **Alertmanager** | Manajemen alert | 9093 |

---

## 🚀 Cara Menjalankan

### Prasyarat
- Docker Desktop sudah terinstall
- Git Bash / WSL / Terminal

### Langkah

```bash
# 1. Clone repository
git clone https://github.com/tuhuwiratirta-34/Project-akhir-ASS-C.git
cd Project-akhir-ASS-C

# 2. Jalankan semua service
docker compose up -d

# 3. Cek semua container berjalan
docker ps
```

### Akses Dashboard

| Service | URL | Username | Password |
|---------|-----|----------|----------|
| Grafana | http://localhost:3000 | admin | monitoring123 |
| Prometheus | http://localhost:9090 | - | - |
| Alertmanager | http://localhost:9093 | - | - |

### Menghentikan Semua Service

```bash
docker compose down
```

---

## 📁 Struktur Folder

```
Project-akhir-ASS-C/
├── docker-compose.yml
├── .gitignore
├── README.md
├── prometheus/
│   ├── prometheus.yml        # Konfigurasi scrape target
│   └── alert.rules.yml       # Rules alert
├── grafana/
│   ├── provisioning/         # Auto-provisioning datasource
│   └── dashboards/           # File dashboard JSON
├── loki/
│   └── loki-config.yml       # Konfigurasi Loki
├── promtail/
│   └── promtail-config.yml   # Konfigurasi Promtail
├── alertmanager/
│   └── alertmanager.yml      # Konfigurasi Alertmanager
├── scripts/
│   └── test.sh               # Script pengujian
└── docs/
    └── laporan.md            # Draft laporan
```

---

## 🔄 Workflow Git untuk Anggota

```bash
# Sebelum mulai kerja — selalu pull dulu
git pull origin main

# Setelah selesai mengerjakan bagian masing-masing
git add .
git commit -m "feat: deskripsi singkat perubahan"
git push origin main
```

### Konvensi Pesan Commit

| Prefix | Kegunaan |
|--------|----------|
| `init:` | Setup awal |
| `feat:` | Menambah fitur/file baru |
| `fix:` | Memperbaiki error/bug |
| `docs:` | Update dokumentasi/laporan |
| `test:` | Menambah hasil pengujian |

---

## 📋 Status Pengerjaan

- [x] Setup repository & struktur folder
- [ ] Konfigurasi Prometheus & Node Exporter
- [ ] Setup Grafana & Dashboard
- [ ] Setup Loki & Promtail
- [ ] Konfigurasi Alertmanager
- [ ] Hardening keamanan
- [ ] Testing & troubleshooting
- [ ] Laporan akhir
- [ ] Video demo
