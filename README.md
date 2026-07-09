<!-- ─────────────────────────────  HEADER  ───────────────────────────── -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=Otavio%20Abreu&fontSize=58&fontColor=ffffff&fontAlignY=38&desc=embedded%20developer%20%C2%B7%20firmware%20%E2%80%A2%20python%20%E2%80%A2%20iot%20security&descSize=17&descAlignY=60" alt="header"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=700&color=38BDAE&center=true&vCenter=true&width=650&lines=Firmware+em+C+nativo+%28ESP-IDF+%2B+FreeRTOS%29;Daemons+Python+em+produ%C3%A7%C3%A3o;CV+em+c%C3%A2meras+IP+%28Hikvision+ISAPI%2C+RTSP%29;Cybersec+%C3%A9tica+aplicada+a+IoT)](https://github.com/abreu0x)

![Focus](https://img.shields.io/badge/focus-embedded%20%2B%20iot%20security-2C5364?style=for-the-badge)
![Open to](https://img.shields.io/badge/open%20to-embedded%20roles-38BDAE?style=for-the-badge)
![Profile views](https://komarev.com/ghpvc/?username=abreu0x&style=for-the-badge&color=203a43&label=views)

</div>

<!-- ─────────────────────────────  POSICIONAMENTO  ───────────────────────────── -->
## 🎯 Posicionamento

> Embedded developer com experiência prévia em **produção** integrando câmeras IP com
> pipelines de IA, edge devices e arquiteturas distribuídas.
>
> Domino o stack de ponta a ponta — do **firmware em C nativo** (ESP-IDF v6 + FreeRTOS 11.3
> dual-core, hardware timers, I2C 1 kHz) ao **daemon Python** (FastAPI 0.136 + SQLAlchemy 2.0
> + Alembic + pytest 9).
>
> **Eixo diferenciador:** cybersec ética aplicada a IoT — honeypots de protocolo custom
> (ONVIF/RTSP), hardening Linux (nftables + Suricata 8), fuzzing de firmware próprio.
> Todo repo com `SECURITY.md`, lab isolado e escopo ético explícito.

<!-- ─────────────────────────────  STACK  ───────────────────────────── -->
## 🛠️ Stack

<table>
<tr>
<td valign="top" width="50%">

### 🔌 Embedded / Firmware
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v6.0-E7352C?style=flat-square&logo=espressif&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-11.3-008080?style=flat-square)
![C](https://img.shields.io/badge/C-nativo-00599C?style=flat-square&logo=c&logoColor=white)
![I2C](https://img.shields.io/badge/I2C%20%2F%20UART-555?style=flat-square)
![Unity](https://img.shields.io/badge/Unity%20%2F%20CMock-white?style=flat-square)

### 📷 AI/CV & Câmeras IP
![OpenCV](https://img.shields.io/badge/OpenCV-4-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Hikvision](https://img.shields.io/badge/Hikvision-ISAPI-CC0000?style=flat-square)
![RTSP](https://img.shields.io/badge/RTSP%20%2F%20ONVIF-333?style=flat-square)

</td>
<td valign="top" width="50%">

### 🐍 Backend (Python)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.136-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-2-E92063?style=flat-square&logo=pydantic&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-9-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

### 🛡️ Security · Networks · DevOps
![Suricata](https://img.shields.io/badge/Suricata-8.0-DA291C?style=flat-square)
![nftables](https://img.shields.io/badge/nftables-EE0000?style=flat-square)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-pika-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-5-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

</td>
</tr>
</table>

<sub>Também: SQLAlchemy Core/Alembic · structlog · MQTT/WebSockets/MediaMTX · mbedTLS · Cowrie · Systemd/Debian · ruff/mypy strict · Vue 3 + TS para dashboards.</sub>

<!-- ─────────────────────────────  PROJETOS  ───────────────────────────── -->
## 📌 Projetos em destaque

<table>
<tr>
<td valign="top" width="50%">

#### ⚡ [esp32-imu-bridge](https://github.com/abreu0x/esp32-imu-bridge)
`ESP-IDF v6 · FreeRTOS · C nativo`
Aquisição IMU 1 kHz dual-core → streaming WebSocket. HAL opaco, jitter benchmarked (medido, não prometido).

</td>
<td valign="top" width="50%">

#### 📷 [isapi-event-vision](https://github.com/abreu0x/isapi-event-vision)
`FastAPI · OpenCV · Hikvision ISAPI`
Consome alarm stream ISAPI, processa snapshots com CV e classifica via pipeline configurável.

</td>
</tr>
<tr>
<td valign="top" width="50%">

#### 🛡️ [rpi-onvif-honeypot](https://github.com/abreu0x/rpi-onvif-honeypot)
`RPi 5 · ONVIF custom · Cowrie · Suricata 8`
Honeypot de protocolo de câmera com emulador ONVIF do zero. Dado real, ética explícita.

</td>
<td valign="top" width="50%">

#### 🔀 [rabbitmq-event-router](https://github.com/abreu0x/rabbitmq-event-router)
`Python · pika · SQLAlchemy 2.0 · Systemd`
Roteia eventos RabbitMQ pra webhooks com regras em DB. DLX + retry + property tests.

</td>
</tr>
<tr>
<td valign="top" colspan="2">

#### 🧰 [isapi-cli](https://github.com/abreu0x/isapi-cli) &nbsp;·&nbsp; `typer · Pydantic 2 · httpx Digest · PyPI`
CLI tipada pra Hikvision ISAPI — `snapshot`, `events`, `ptz`, `zoom`. Distribuída via PyPI.

</td>
</tr>
</table>

<!-- ─────────────────────────────  ESTUDANDO / ROADMAP  ───────────────────────────── -->
## 📚 Estudando · 🗺️ Roadmap

<table>
<tr>
<td valign="top" width="50%">

**Atualmente estudando**
- **Zephyr RTOS** — vs FreeRTOS em sensor fusion
- **Rust embedded (embassy)** — protocolo em Rust
- **Secure boot ESP32-S3** — flash encryption + signed bootloader

</td>
<td valign="top" width="50%">

**Roadmap (próximo)**
- `rpi-vaultwarden-hardened` — password manager self-hosted com hardening completo
- Contribuições upstream em honeypot / protocolo de câmera IP
- Subset do `esp32-imu-bridge` em Rust (comparação C↔Rust)

</td>
</tr>
</table>

<!-- ─────────────────────────────  CONTATO  ───────────────────────────── -->
## 📫 Contato

[![GitHub](https://img.shields.io/badge/GitHub-abreu0x-181717?style=flat-square&logo=github)](https://github.com/abreu0x)
![Email](https://img.shields.io/badge/email-abreu0x.dev%20%5Bat%5D%20gmail.com-38BDAE?style=flat-square&logo=gmail&logoColor=white)

<sub>🛡️ Todos os repos com SECURITY.md, lab isolado e escopo ético explícito · 📜 Conventional Commits estendido pra embarcados: <code>feat · fix · hw · fw · sec · perf · docs · test · ci</code></sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=90&section=footer" alt="footer"/>
