<!-- ─────────────────────────────  HEADER  ───────────────────────────── -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Otavio%20Abreu&fontSize=58&fontColor=ffffff&fontAlignY=36&desc=Desenvolvedor%20embarcado%20%C2%B7%20firmware%20%E2%80%A2%20python%20%E2%80%A2%20seguran%C3%A7a%20IoT&descSize=17&descAlignY=58" alt="header"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=700&color=38BDAE&center=true&vCenter=true&width=680&lines=Firmware+em+C+nativo+%28ESP-IDF+%2B+FreeRTOS+dual-core%29;Daemons+Python+em+produ%C3%A7%C3%A3o;Vis%C3%A3o+computacional+em+c%C3%A2meras+IP;Seguran%C3%A7a+%C3%A9tica+aplicada+a+IoT)](https://github.com/abreu0x)

![Foco](https://img.shields.io/badge/foco-embedded%20%2B%20seguran%C3%A7a%20IoT-2C5364?style=for-the-badge)
![Aberto a vagas](https://img.shields.io/badge/aberto%20a%20vagas-embedded-38BDAE?style=for-the-badge)
![Visitas](https://komarev.com/ghpvc/?username=abreu0x&style=for-the-badge&color=203a43&label=visitas)

<!-- padrão de qualidade — só o que roda de fato no CI -->
![ruff](https://img.shields.io/badge/ruff-0-38BDAE?style=flat-square)
![mypy](https://img.shields.io/badge/mypy-strict-2C5364?style=flat-square)
![cobertura](https://img.shields.io/badge/cobertura-%E2%89%A580%25-2C5364?style=flat-square)
![Bandit](https://img.shields.io/badge/Bandit-clean-2C5364?style=flat-square)
![CodeQL](https://img.shields.io/badge/CodeQL-security--extended-2C5364?style=flat-square)
![SECURITY.md](https://img.shields.io/badge/SECURITY.md-em%20todos-2C5364?style=flat-square)
![CI](https://img.shields.io/badge/CI-verde-38BDAE?style=flat-square)

</div>

<!-- ─────────────────────────────  POSICIONAMENTO  ───────────────────────────── -->
## 🎯 Posicionamento

> Desenvolvedor embarcado com experiência prévia em **produção** — câmeras IP, pipelines de
> visão computacional, edge devices e arquiteturas distribuídas.
>
> Domino o stack de ponta a ponta: do **firmware em C nativo** (ESP-IDF v6 + FreeRTOS 11.3
> dual-core, hardware timers, I2C a 1 kHz) ao **daemon Python** (FastAPI + SQLAlchemy 2.0 +
> Alembic + pytest).
>
> **Eixo em construção:** segurança ética aplicada a IoT — fuzzing de parsers de protocolo
> (atheris/libFuzzer, já rodando em nightly) e um honeypot de câmera IP ONVIF em desenvolvimento
> (emulador próprio + Cowrie + Suricata/nftables).

<!-- ─────────────────────────────  ENGENHARIA  ───────────────────────────── -->
## ⚙️ Como eu construo

Cada repositório passa pelo **mesmo portão de qualidade** — não é enfeite, roda em CI e barra o merge:

| | Padrão |
|---|---|
| 🧹 **Estilo & tipos** | `ruff` sem violação · `mypy --strict` sem erro |
| 🧪 **Testes** | cobertura **≥ 80%** · property-based (hypothesis) · fuzzing (atheris/libFuzzer) |
| 🛡️ **Segurança** | `Bandit` + `CodeQL` (security-extended) em CI nos repos Python · `SECURITY.md` + escopo ético em todo repo |
| 🚦 **Entrega** | CI verde obrigatório · Conventional Commits · releases taggeadas |

<sub>Rigor de teste é raro em firmware — é aqui que meu trabalho se separa do resto.</sub>

<!-- ─────────────────────────────  STACK  ───────────────────────────── -->
## 🛠️ Stack

<table>
<tr>
<td valign="top" width="50%">

### 🔌 Firmware / Embarcado
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v6.0-E7352C?style=flat-square&logo=espressif&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-11.3-008080?style=flat-square)
![C](https://img.shields.io/badge/C-nativo-00599C?style=flat-square&logo=c&logoColor=white)
![I2C](https://img.shields.io/badge/I2C%20%2F%20UART-555?style=flat-square)
![Unity](https://img.shields.io/badge/Unity%20%2F%20CMock-666?style=flat-square)

### 📷 Visão & Câmeras IP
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

### 🛡️ Segurança · Redes · DevOps
![Suricata](https://img.shields.io/badge/Suricata-8.0-DA291C?style=flat-square)
![nftables](https://img.shields.io/badge/nftables-EE0000?style=flat-square)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-pika-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-5-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

</td>
</tr>
</table>

<sub>Também: Alembic · structlog · MQTT / WebSockets / MediaMTX · mbedTLS · Cowrie · Systemd / Debian · ruff / mypy strict · Vue 3 + TypeScript para dashboards.</sub>

<!-- ─────────────────────────────  PROJETOS  ───────────────────────────── -->
## 📌 Projetos em destaque

<table>
<tr>
<td valign="top" width="50%">

#### ⚡ [esp32-imu-bridge](https://github.com/abreu0x/esp32-imu-bridge)
`ESP-IDF v6 · FreeRTOS · C nativo`
Conversão inercial + HAL isolado, testados no host (Unity, CI ESP-IDF v6). 🚧 Aquisição a 1 kHz em core dedicado e medição de jitter entram com o hardware (ESP32-S3 + MPU6050).

</td>
<td valign="top" width="50%">

#### 📷 [isapi-event-vision](https://github.com/abreu0x/isapi-event-vision)
`Python · httpx Digest · Hikvision ISAPI · atheris`
Parser multipart/XML do alarm stream ISAPI + client httpx Digest (streaming incremental), com fuzzing atheris em nightly. 🚧 Classificação por visão computacional (OpenCV) entra com câmera real.

</td>
</tr>
<tr>
<td valign="top" width="50%">

#### 🛡️ [rpi-onvif-honeypot](https://github.com/abreu0x/rpi-onvif-honeypot) &nbsp;`🚧 em construção`
`RPi 5 · ONVIF custom · Cowrie · Suricata 8`
Honeypot de câmera IP com emulador ONVIF próprio — projeto do eixo de segurança. Precisa de RPi físico; anonimização e escopo ético definidos no design.

</td>
<td valign="top" width="50%">

#### 🔀 [rabbitmq-event-router](https://github.com/abreu0x/rabbitmq-event-router)
`Python · pika · SQLAlchemy 2.0 · Systemd`
Roteia eventos RabbitMQ para webhooks com regras em banco. DLX + retry exponencial + testes property-based.

</td>
</tr>
<tr>
<td valign="top" colspan="2" align="center">

#### 🧰 [isapi-cli](https://github.com/abreu0x/isapi-cli) &nbsp;·&nbsp; `typer · httpx Digest · respx · cov 99%`
CLI tipada para câmeras Hikvision — `snapshot`, `events`, `ptz`, `zoom` via httpx Digest, testada com respx (sem câmera). 🚧 Publicação no PyPI pronta (trusted publishing OIDC).

</td>
</tr>
</table>

<div align="right"><sub>⭐ Os 4 projetos com código estão fixados na aba <b>Pinned</b> · honeypot 🚧 em construção</sub></div>

<!-- ─────────────────────────────  ESTUDANDO / PRÓXIMOS PASSOS  ───────────────────────────── -->
## 📚 Estudando &nbsp;·&nbsp; 🗺️ Próximos passos

<table>
<tr>
<td valign="top" width="50%">

**Interesses de estudo**
- **Zephyr RTOS** — comparar ao FreeRTOS em sensor fusion
- **Rust embarcado (embassy)** — camadas de protocolo em Rust
- **Secure boot no ESP32-S3** — flash encryption + bootloader assinado

</td>
<td valign="top" width="50%">

**Próximos passos**
- `rpi-vaultwarden-hardened` — gerenciador de senhas self-hosted, hardening completo
- Contribuições upstream em honeypot / protocolo de câmera IP
- Subconjunto do `esp32-imu-bridge` reescrito em Rust (comparação C↔Rust)

</td>
</tr>
</table>

<!-- ─────────────────────────────  CONTATO  ───────────────────────────── -->
## 📫 Contato

[![GitHub](https://img.shields.io/badge/GitHub-abreu0x-181717?style=flat-square&logo=github)](https://github.com/abreu0x)
![Email](https://img.shields.io/badge/email-abreu0x.dev%20%5Bat%5D%20gmail.com-38BDAE?style=flat-square&logo=gmail&logoColor=white)

<sub>🛡️ Todo repositório com <code>SECURITY.md</code>, lab isolado e escopo ético explícito &nbsp;·&nbsp; 📜 Conventional Commits estendido para embarcados: <code>feat · fix · hw · fw · sec · perf · docs · test · ci</code></sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=90&section=footer" alt="footer"/>
