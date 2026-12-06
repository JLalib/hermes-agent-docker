# 🤖 Hermes Agent Docker

[![GitHub](https://img.shields.io/badge/GitHub-NousResearch%2Fhermes--agent-blue?logo=github)](https://github.com/NousResearch/hermes-agent)
[![Docker](https://img.shields.io/badge/Docker-hermes--agent-blue?logo=docker)](https://hub.docker.com/r/nousresearch/hermes-agent)
[![License](https://img.shields.io/badge/License-MIT-green)](https://github.com/NousResearch/hermes-agent/blob/main/LICENSE)

## 📋 Descripción general

**Hermes Agent** es un agente de inteligencia artificial desarrollado por **Nous Research** que se distingue por su **bucle de aprendizaje cerrado**: crea habilidades a partir de la experiencia, las mejora durante el uso, se auto-incita a persistir conocimiento, busca en sus propias conversaciones pasadas y construye un modelo profundizado del usuario a través de las sesiones.

No está atado a un dispositivo local; puede ejecutarse en un VPS de 5 dólares, un clúster GPU o infraestructura serverless que cuesta casi nada cuando está inactivo, y es accesible desde Telegram, Discord, Slack, WhatsApp, Signal o la línea de comandos mientras trabaja en una VM en la nube.

Este repositorio proporciona la configuración **Docker Compose** oficial para desplegar Hermes Agent de forma sencilla y segura usando la imagen con **s6-overlay** para supervisión de procesos.

## ✨ Características principales

- 🧠 **Bucle de aprendizaje integrado**: memoria curada por el agente, creación autónoma de habilidades, auto-mejora durante el uso, búsqueda FTS5 con resumen LLM
- 💬 **Interfaz de terminal real (TUI)**: edición multilínea, autocompletado, historial, interrupción, streaming de herramientas
- 🌐 **Gateway multiplataforma**: Telegram, Discord, Slack, WhatsApp, Signal, Email, Microsoft Teams, Google Chat desde un único proceso
- ⚡ **Automatizaciones programadas**: cron integrado con entrega a cualquier plataforma en lenguaje natural
- 🔀 **Delegación y paralelización**: subagentes aislados, scripts Python vía RPC, pipelines multi-paso en turnos de coste cero
- ☁️ **Ejecución en cualquier lugar**: 6 backends integrados (local, Docker, SSH, Modal, Daytona, Vercel Sandbox) + plugins
- 🔬 **Listo para investigación**: generación de trayectorias en lote, compresión para entrenar modelos de llamada a herramientas
- 📊 **Dashboard web**: accesible en localhost:9119 con API compatible OpenAI opcional
- 🔌 **Integración MCP**: conecta cualquier servidor MCP para capacidades extendidas
- 🏷️ **Estándar abierto**: compatible con agentskills.io para habilidades portables

## 📋 Requisitos del sistema

- **Docker** 24+ y **Docker Compose** v2+
- **Python** 3.11 a 3.14 (solo 3.14 para runtime completo en instalación nativa)
- **Node.js** 26+ y **pnpm** 12+ (para desarrollo/frontend)
- **Git** (opcional, se instala automáticamente si falta)
- **Linux**: dependencias de sistema (build-essential, libsqlite3, libolm, chromium, bibliotecas gráficas)
- **Windows**: Windows 10/11, PowerShell 5.1+
- **Android/Termux**: arquitectura aarch64, repositorio APT firmado disponible
- Mínimo **2 GB RAM** y **5 GB disco** para la imagen Docker

## 🐳 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
```

### 2. Configurar variables de entorno

```bash
cp .env.example .env
```

Edita `.env` y define al menos:

```env
# Obligatorio para permisos de archivos en el volumen ~/.hermes
HERMES_UID=1000
HERMES_GID=1000

# Opcional: API Server (requiere API_SERVER_KEY para autenticación)
# API_SERVER_HOST=0.0.0.0
# API_SERVER_KEY=tu-clave-secreta-aqui

# Opcional: Timezone
TZ=Europe/Madrid
```

> **Nota**: Obtén tu UID/GID con `id -u` y `id -g` en Linux/macOS.

### 3. Levantar el contenedor

```bash
docker compose up -d
```

### 4. Verificar logs

```bash
docker compose logs -f hermes-agent
```

### docker-compose.yml completo

```yaml
services:
  hermes-agent:
    image: nousresearch/hermes-agent:latest
    container_name: hermes-agent
    restart: unless-stopped
    user: "${HERMES_UID}:${HERMES_GID}"
    environment:
      - TZ=${TZ:-UTC}
      - HERMES_UID=${HERMES_UID}
      - HERMES_GID=${HERMES_GID}
      # API Server (opcional)
      - API_SERVER_HOST=${API_SERVER_HOST:-127.0.0.1}
      - API_SERVER_KEY=${API_SERVER_KEY:-}
      # Configuración adicional
      - TERMINAL_LIFETIME_SECONDS=300
    volumes:
      - hermes-data:/home/hermes/.hermes
      - hermes-logs:/home/hermes/logs
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "127.0.0.1:9119:9119"  # Dashboard web (solo localhost)
      # - "0.0.0.0:8080:8080"  # API Server (descomenta si usas API_SERVER_HOST=0.0.0.0)
    healthcheck:
      test: ["CMD", "hermes", "doctor"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    networks:
      - hermes-network

volumes:
  hermes-data:
    driver: local
  hermes-logs:
    driver: local

networks:
  hermes-network:
    driver: bridge
```

## ⚙️ Configuración

1. **Permisos de volumen**: Define `HERMES_UID` y `HERMES_GID` en `.env` para que el contenedor pueda leer/escribir en `~/.hermes` sin problemas de permisos.

2. **Zona horaria**: Ajusta `TZ` en `.env` (ej. `Europe/Madrid`, `America/Mexico_City`).

3. **API Server (opcional)**: 
   - Establece `API_SERVER_HOST=0.0.0.0` y una `API_SERVER_KEY` segura en `.env`
   - Expone el puerto 8080 en `docker-compose.yml` si necesitas acceso externo
   - Documentación: [docs/user-guide/api-server.md](https://hermes-agent.nousresearch.com/docs/user-guide/api-server.md)

4. **Gateway de mensajería**: Ejecuta `hermes gateway setup` dentro del contenedor para configurar Telegram, Discord, Slack, WhatsApp, Signal, etc.

5. **Backends de terminal**: Configura el backend por defecto:
   ```bash
   docker compose exec hermes-agent hermes config set terminal.backend docker
   docker compose exec hermes-agent hermes config set terminal.docker_image nikolaik/python-nodejs:python3.11-nodejs20
   ```

6. **Memoria y modelado de usuario**:
   ```bash
   docker compose exec hermes-agent hermes config set memory.enabled true
   docker compose exec hermes-agent hermes config set memory.nudge_interval_hours 24
   ```

7. **Integración MCP**: Edita `~/.hermes/config.yaml` (montado en `hermes-data`):
   ```yaml
   mcp:
     servers:
       mi-servidor:
         command: npx
         args: ["-y", "@modelcontextprotocol/server-filesystem", "/ruta"]
   ```

8. **Proveedores LLM**: Usa `hermes model` o `/model` en la TUI para seleccionar (Nous Portal, OpenRouter, OpenAI, Anthropic, Gemini, Ollama, etc.).

9. **Programación de tareas (Cron)**: Gestiona con `/cron` en la TUI o edita `config.yaml`.

10. **Límite de compresión de contexto**:
    ```bash
    docker compose exec hermes-agent hermes config set compression.threshold 0.85
    ```

## 🚀 Primeros pasos

1. **Accede a la TUI interactiva**:
   ```bash
   docker compose exec -it hermes-agent hermes
   ```

2. **Ejecuta el asistente de configuración completa**:
   ```bash
   docker compose exec -it hermes-agent hermes setup
   ```

3. **Selecciona proveedor y modelo LLM**:
   ```bash
   docker compose exec -it hermes-agent hermes model
   ```

4. **Configura herramientas disponibles**:
   ```bash
   docker compose exec -it hermes-agent hermes tools
   ```

5. **Inicia el gateway de mensajería (opcional)**:
   ```bash
   docker compose exec -it hermes-agent hermes gateway setup
   docker compose exec -it hermes-agent hermes gateway start
   ```

6. **Accede al Dashboard web**: Abre `http://localhost:9119` en tu navegador (solo accesible desde localhost por seguridad).

7. **Para acceso remoto al Dashboard**: Usa túnel SSH:
   ```bash
   ssh -L 9119:localhost:9119 usuario@tu-servidor
   ```

## 💡 Casos de uso

- 🤖 **Asistente personal persistente** con memoria a largo plazo y modelado de usuario dialectico
- ⏰ **Automatización de tareas recurrentes**: informes diarios, backups nocturnos, auditorías semanales con entrega multiplataforma
- 🔬 **Investigación y análisis** con compresión de contexto y búsqueda en historial de sesiones (FTS5 + resumen LLM)
- 💻 **Desarrollo de software asistido** con subagentes paralelos y ejecución de código en sandboxes aislados (Docker, Modal, Daytona, Vercel)
- ☁️ **Operación remota en servidores/cloud** via SSH, Docker, Modal o Daytona con persistencia serverless (hibernación/despertar bajo demanda)
- 💬 **Integración en flujos de mensajería** (Telegram, Discord, Slack, WhatsApp, Signal) para acceso ubicuo
- 🎯 **Entrenamiento de modelos** de llamada a herramientas mediante generación de trayectorias en lote
- 📝 **Transcripción de notas de voz** y continuidad de conversación multiplataforma

## 🔒 Acceso remoto seguro

> **⚠️ IMPORTANTE**: No expongas el puerto 9119 (Dashboard) ni 8080 (API) directamente en LAN/Internet sin autenticación.

**Opciones seguras:**

1. **Túnel SSH** (recomendado para acceso individual):
   ```bash
   ssh -L 9119:localhost:9119 -L 8080:localhost:8080 usuario@tu-servidor
   ```

2. **Proxy inverso con autenticación** (Traefik, Nginx Proxy Manager, Caddy):
   - Configura Authelia, Authentik o Basic Auth
   - Habilita TLS/SSL con Let's Encrypt

3. **VPN** (WireGuard, Tailscale, ZeroTier) para acceso a red privada

4. **Cloudflare Tunnel** con Access Policies para autenticación por email/SSO

## 🛠️ Gestión y mantenimiento

### Actualización del agente

```bash
# Dentro del contenedor (actualiza código Python/Node)
docker compose exec -it hermes-agent hermes update

# Actualización de imagen Docker
docker compose pull
docker compose up -d
```

### Diagnóstico y salud

```bash
# Comprobaciones completas de entorno, dependencias, configuración y conectividad
docker compose exec -it hermes-agent hermes doctor
```

### Gestión de logs y sesiones

```bash
# Listar trayectorias de sesión (JSON)
docker compose exec hermes-agent ls -la /home/hermes/logs/

# Ver logs del contenedor
docker compose logs -f hermes-agent
```

### Limpieza de entornos de terminal

Los entornos inactivos se limpian tras `TERMINAL_LIFETIME_SECONDS` (por defecto 300s). Para cambiar:

```bash
docker compose exec hermes-agent hermes config set terminal.lifetime_seconds 600
```

### Migración desde otros agentes

```bash
# Instalar plugin de importación
docker compose exec hermes-agent hermes plugins install agent-importers

# Simular migración desde OpenClaw
docker compose exec hermes-agent hermes import-agent openclaw --dry-run

# Migrar secretos y configuración
docker compose exec hermes-agent hermes import-agent openclaw --migrate-secrets
```

### Backup de datos persistentes

```bash
# Backup del volumen de datos
docker run --rm -v hermes-agent_hermes-data:/data -v $(pwd):/backup alpine tar czf /backup/hermes-backup-$(date +%Y%m%d).tar.gz -C /data .

# Backup de logs
docker run --rm -v hermes-agent_hermes-logs:/data -v $(pwd):/backup alpine tar czf /backup/hermes-logs-$(date +%Y%m%d).tar.gz -C /data .
```

## 📝 Licencia

Este proyecto está bajo licencia **MIT**. Consulta el archivo [LICENSE](https://github.com/NousResearch/hermes-agent/blob/main/LICENSE) para más detalles.

---

> **Nota**: Esta documentación está basada en el post del blog **Genbyte**:  
> 📖 [Hermes Agent: El agente de IA que aprende y evoluciona contigo](https://genbyte.blogspot.com/2026/11/hermes-agent-el-agente-de-ia-que.html)  
> 🎥 [Vídeo tutorial en YouTube](https://www.youtube.com/@GENBYTE)