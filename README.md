# Otavio Abreu · `abreu0x`

> Embedded developer · firmware C/ESP-IDF, daemons Python em prod, CV em câmeras IP, cybersec ética IoT 🛡️ Releases tagged, CI verde, SECURITY.md em todos.

![Profile views](https://komarev.com/ghpvc/?username=abreu0x&style=flat-square&color=blue)
![Focus](https://img.shields.io/badge/focus-embedded%20%2B%20iot%20security-red?style=flat-square)
![Open to](https://img.shields.io/badge/open%20to-embedded%20roles-success?style=flat-square)

## 🎯 Posicionamento

Embedded developer com experiência prévia em **produção** integrando câmeras IP com pipelines de IA, edge devices e arquiteturas distribuídas. Domino o stack do **firmware em C nativo** (ESP-IDF v6 + FreeRTOS 11.3 dual-core) ao **daemon Python pleno** (FastAPI 0.136 + SQLAlchemy 2.0 + Alembic).

Eixo diferenciador: **cybersec ética aplicada a IoT** — honeypots de protocolo custom (ONVIF/RTSP), hardening Linux, fuzzing de firmware próprio. Todos os repos com `SECURITY.md` + lab isolado + escopo ético explícito.

## 🛠️ Stack

**Embedded / Firmware** · **Backend (Python pleno)** · **AI/CV & Câmeras IP** · **Networks & Messaging** · **Security** · **DevOps & Hardware**

![ESP-IDF v6](https://img.shields.io/badge/ESP--IDF-v6.0%2B-E7352C?style=flat-square&logo=espressif)
![FreeRTOS 11.3](https://img.shields.io/badge/FreeRTOS-11.3%2B-008080?style=flat-square)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.136-009688?style=flat-square&logo=fastapi)
![OpenCV](https://img.shields.io/badge/OpenCV-4-5C3EE8?style=flat-square&logo=opencv)
![Hikvision ISAPI](https://img.shields.io/badge/Hikvision-ISAPI-CC0000?style=flat-square)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-pika-FF6600?style=flat-square&logo=rabbitmq)
![asyncio](https://img.shields.io/badge/asyncio-Python-3776AB?style=flat-square)
![Suricata 8](https://img.shields.io/badge/Suricata-8.0-DA291C?style=flat-square)
![nftables](https://img.shields.io/badge/nftables-firewall-EE0000?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker)
![Raspberry Pi 5](https://img.shields.io/badge/Raspberry%20Pi-5-A22846?style=flat-square&logo=raspberrypi)

> *Stack completa em cada repo pinned. Detalhes: C nativo, I2C/UART, ESP32-S3 · SQLAlchemy 2.0, Alembic, Pydantic 2, pytest 9, ruff, mypy strict · NumPy, Axis VAPIX, LiteRT · MQTT, WebSockets, RTSP, MediaMTX · mbedTLS, Cowrie · Systemd, Debian. Frontend (Vue 3 + TS + Pinia + Vite) para dashboards.*

## 📌 Projetos em destaque

| Repo | Stack | Highlight |
|------|-------|-----------|
| [`esp32-imu-bridge`](https://github.com/abreu0x/esp32-imu-bridge) | ESP-IDF v6 · FreeRTOS 11.3 · C nativo | IMU 1 kHz dual-core → WebSocket. Jitter sub-ms benchmarked. |
| [`isapi-event-vision`](https://github.com/abreu0x/isapi-event-vision) | FastAPI 0.136 · OpenCV · Hikvision ISAPI | Pipeline de eventos de câmera IP com CV em host. |
| [`rpi-onvif-honeypot`](https://github.com/abreu0x/rpi-onvif-honeypot) | RPi 5 · Cowrie · ONVIF custom · Suricata 8 | Honeypot de protocolo de câmera com dado real coletado. |

Veja a aba **Pinned** acima para todos os 5 — incluindo `rabbitmq-event-router` (FastAPI + pika + SQLAlchemy + Systemd) e `isapi-cli` (CLI Python tipada para Hikvision ISAPI).

## 📊 GitHub stats

![Otavio's GitHub stats](https://github-readme-stats.vercel.app/api?username=abreu0x&show_icons=true&theme=tokyonight&hide_border=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=abreu0x&layout=compact&theme=tokyonight&hide_border=true&langs_count=8)
![Streak](https://github-readme-streak-stats.herokuapp.com/?user=abreu0x&theme=tokyonight&hide_border=true)

## 📚 Atualmente estudando

- **Zephyr RTOS** — comparação com FreeRTOS em workloads de sensor fusion
- **Rust embedded (embassy)** — substituição parcial de C em camadas de protocolo
- **Secure boot em ESP32-S3** — flash encryption + signed bootloader

## 🗺️ Roadmap (pós-90 dias)

- **`rpi-vaultwarden-hardened`** — gerenciador de senhas self-hosted em RPi 5 com hardening completo (Wireguard, fail2ban, backups criptografados). Dogfooding extremo.
- Contribuições upstream em projetos de honeypot e protocolo de câmera IP.
- Implementação Rust embedded de subset do firmware do `esp32-imu-bridge` (comparação C↔Rust).

## 📫 Contato

- GitHub: você está aqui
- Email: `abreu0x.dev [at] gmail.com`
- Issues nos repos são bem-vindas

---

<sub>🛡️ Todos os repos com SECURITY.md, lab isolado, escopo ético explícito.</sub>
<sub>📜 Conventional Commits estendido pra embarcados: `feat`, `fix`, `hw`, `fw`, `sec`, `perf`, `docs`, `test`, `ci`.</sub>
