<p align="center">
  <img src="https://img.shields.io/badge/Makai%20Time%20Runtime-1.0.0-8A2BE2?style=for-the-badge" alt="Makai Time Runtime v1.0.0">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/Platform-Linux-blue?style=for-the-badge" alt="Platform Linux">
  <img src="https://img.shields.io/badge/Arch-x86__64%20%7C%20i386%20%7C%20ARM64-orange?style=for-the-badge" alt="Architectures">
</p>

<h1 align="center">⏱️ Makai Time Runtime</h1>

<p align="center">
  <i>Universal container runtime for running any Proton fork — isolated, secure, intelligent.</i>
</p>

<p align="center">
  <b>
    <a href="#en">🇺🇸 English</a> •
    <a href="#es">🇪🇸 Español</a> •
    <a href="#pt-br">🇧🇷 Português</a>
  </b>
</p>

<br>

---

<a name="en"></a>

# 🇺🇸 English — Makai Time Runtime

**Makai Time Runtime** is a lightweight, standalone container runtime for running Windows games via **Proton** (Wine-based compatibility layers) on Linux. It is the core container engine of the **Makai Forge** project.

It replicates and improves upon Valve's **Steam Runtime (pressure-vessel)**, providing full namespace isolation via **bubblewrap (bwrap)** while adding intelligent Proton detection, per-game profiles, anti-cheat support, and multi-architecture compatibility.

## 🎯 Why Makai Time?

| Problem | Solution |
|---------|----------|
| Steam Runtime is tied to Steam | **Standalone** — works with any launcher or Proton fork |
| Proton forks need different env vars | **Proton Intelligence** — auto-detects fork and injects correct config |
| Pressure-vessel is closed-source C++ | **100% open Python** — auditable, extendable, debuggable |
| Each game needs different tweaks | **Per-game profiles** — curated settings for 20+ game engines |
| Anti-cheat breaks in containers | **Anti-cheat relaxation** — auto-detects EAC/BattlEye and adjusts |

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Makai Time Runtime                  │
│                                                       │
│  ┌──────────────┐    ┌───────────────────────────┐   │
│  │  run script   │───▶│  pressure-vessel-* (C++)  │   │
│  │  (entry point)│    │  OR makai-shim (Python)    │   │
│  └──────────────┘    └───────────┬───────────────┘   │
│                                  │                    │
│  ┌───────────────────────────────▼────────────────┐  │
│  │           Container (bwrap)                     │  │
│  │  ┌──────────────────────────────────────────┐   │  │
│  │  │  /usr  → Runtime (Debian 13 Trixie)      │   │  │
│  │  │  /run/host → Host GPU drivers            │   │  │
│  │  │  /proc, /sys, /dev → Namespace isolation │   │  │
│  │  │  X11 / Wayland / PipeWire pass-through    │   │  │
│  │  │  Vulkan/EGL/OpenXR layer capture          │   │  │
│  │  │  Seccomp BPF security filters             │   │  │
│  │  └──────────────────────────────────────────┘   │  │
│  └─────────────────────────────────────────────────┘  │
│                                                       │
│  ┌────────────────────────────────────────────────┐   │
│  │        Proton Intelligence                        │   │
│  │  18+ forks auto-detected → env vars + features   │   │
│  └────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

## ✨ Key Features

### 🔒 Container Isolation
- Full **bubblewrap** isolation (`--unshare-all`, `--disable-userns`, `--cap-drop ALL`)
- **Seccomp BPF** filters blocking dangerous syscalls
- **Home directory** protected via tmpfs + bind
- **Proc/sys** properly mounted for DXVK/VKD3D

### 🎮 Proton Intelligence
- **32 definitions** for 18+ Proton forks (CachyOS, GE, UMU, DW, Electro, etc.)
- Auto-detection of fork identity and feature injection
- Per-fork env vars, container relaxations, and anti-cheat profiles
- Wine sync method detection (ntsync, fsync, esync)

### 🖥️ Graphics & Display
- **GPU Provider Mount** — host drivers in `/run/host`
- **Vulkan layer capture** — implicit + explicit layers (MangoHud, Gamescope WSI)
- **EGL ICD capture** — GLVND manifests for all vendors
- **OpenXR** — VR runtime support
- **Wayland + X11** dual support with auto-detection
- **VDPAU** and **VA-API** passthrough

### 🎵 Audio & Input
- **PipeWire** native socket passthrough
- **PulseAudio** with SHM-safe config
- **ALSA** configuration from runtime
- **D-Bus** session bus (native + Flatpak)
- **udev** — joystick and input devices

### 📦 Runtime
- **Multi-architecture**: x86_64 + i386 + ARM64
- **4 runtimes**: scout, soldier, sniper, makai-runtime (Debian 13 Trixie)
- **ld.so.cache** regeneration with GPU override priority
- **SSL certificates**, **fonts**, **locales** pass-through

### 🛠️ Developer Features
- **JSON status FD** — real PID tracking via bwrap JSON-lines
- **Interactive mode** — `--interactive`, `--shell-on-fail`
- **Per-prefix manifest** — persistent game config (`makai_manifest.json`)
- **Overlay filesystem support** — `--use-overlay` (bwrap >= 0.11.0)
- **Debug container** — `--debug-container` flag

## 📦 Project Structure

```
makai-time-platform-1.0/
├── run                    # Entry point shell script
├── _v2-entry-point        # Valve-compatible entry point
├── makai-time-entry       # Python entry point (Makai engine)
├── makai-shim             # Shim to call makrun (Python engine)
├── files/                 # Runtime filesystem (OSTree layout)
│   ├── usr/               # Userland binaries and libs
│   ├── lib/               # Multiarch libraries
│   │   ├── x86_64-linux-gnu/
│   │   ├── i386-linux-gnu/
│   │   └── aarch64-linux-gnu/
│   └── etc/               # Runtime configuration files
├── pressure-vessel/       # Valve pressure-vessel binaries (fallback)
├── pressure-vessel-arm64/ # ARM64 pressure-vessel
├── var/                   # Variable data (temp runtime copies)
├── metadata               # Flatpak-style runtime metadata
├── toolmanifest.vdf       # Steam-compatible manifest
├── VERSIONS.txt           # Version information
└── usr-mtree.txt.gz       # Runtime manifest
```

## 🔧 Supported Proton Forks

| Fork | Status | Notes |
|------|--------|-------|
| **UMU-Proton** | ✅ Tested | Valve's Universal Proton |
| **Proton-CachyOS** | ✅ Tested | Optimized for CachyOS |
| **GE-Proton** | ✅ Compatible | GloriousEggroll's fork |
| **Proton-Experimental** | ✅ Compatible | Valve's bleeding edge |
| **DW-Proton** | ⚠️ Partial | DoWuk's fork |
| **Proton-EM** | ✅ Compatible | Electro fork |
| **Proton-tkg** | ✅ Compatible | Tk-Glitch's fork |
| **Proton-Luxtorpeda** | ✅ Compatible | Native game runtime |
| **+10 more defined** | ⚡ Ready | Definitions exist in Proton Intelligence |

## 📊 Steam Runtime Compatibility

Makai Time is **structurally identical** to Valve's Steam Runtime 4. We share:

- ✅ Same OSTree runtime layout (`files/00/...`, `files/01/...`)
- ✅ Same bwrap isolation strategy
- ✅ Same GPU detection and provider mount approach
- ✅ Same Vulkan/EGL layer capture method
- ✅ Same multiarch library resolution

**What Makai adds that Steam doesn't:**
- 🧠 Proton Intelligence (fork-aware config)
- 🎮 Per-game profiles (curated per-engine settings)
- 🛡️ Anti-cheat auto-relaxation
- 📝 Container manifest per prefix
- 🐍 100% Python engine option (makrun)
- 🎨 Gamescope integration
- 💬 Discord IPC
- 🔍 Seccomp BPF filters
- 📱 ARM64 support

## 🚀 Quick Start

```bash
# Set up the runtime
export PRESSURE_VESSEL_VARIABLE_DIR=/path/to/var
export PRESSURE_VESSEL_COPY_RUNTIME=1

# Run a Proton command
./run -- proton waitforexitandrun /path/to/game.exe

# Or use the Python engine (makai-shim)
./makai-shim --verb=waitforexitandrun -- /path/to/game.exe
```

## 📄 License

This project is based on Valve's Steam Linux Runtime and is distributed under the **MIT License**.  
Makai Time is not affiliated with Valve Corporation.

---

<br>

<a name="es"></a>

# 🇪🇸 Español — Makai Time Runtime

**Makai Time Runtime** es un runtime de contenedores ligero e independiente para ejecutar juegos de Windows a través de **Proton** (capas de compatibilidad basadas en Wine) en Linux. Es el motor central de contenedores del proyecto **Makai Forge**.

Replica y mejora el **Steam Runtime (pressure-vessel)** de Valve, proporcionando aislamiento completo de namespaces mediante **bubblewrap (bwrap)** y añadiendo detección inteligente de Proton, perfiles por juego, soporte anti-trampas y compatibilidad multiarquitectura.

## 🎯 ¿Por qué Makai Time?

| Problema | Solución |
|----------|----------|
| Steam Runtime está atado a Steam | **Independiente** — funciona con cualquier lanzador o fork de Proton |
| Forks de Proton necesitan diferentes vars de entorno | **Proton Intelligence** — detecta el fork automáticamente e inyecta configuración correcta |
| Pressure-vessel es C++ cerrado | **100% Python abierto** — auditable, extensible, depurable |
| Cada juego necesita ajustes diferentes | **Perfiles por juego** — configuraciones seleccionadas para 20+ motores |
| Anti-trampas se rompen en contenedores | **Relajación anti-trampas** — detecta EAC/BattlEye y ajusta |

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────┐
│                 Makai Time Runtime                    │
│                                                       │
│  ┌──────────────┐    ┌───────────────────────────┐   │
│  │  run script   │───▶│  pressure-vessel-* (C++)  │   │
│  │  (punto entrada)│  │  O makai-shim (Python)     │   │
│  └──────────────┘    └───────────┬───────────────┘   │
│                                  │                    │
│  ┌───────────────────────────────▼────────────────┐  │
│  │           Contenedor (bwrap)                    │  │
│  │  ┌──────────────────────────────────────────┐   │  │
│  │  │  /usr  → Runtime (Debian 13 Trixie)      │   │  │
│  │  │  /run/host → Drivers GPU del host         │   │  │
│  │  │  /proc, /sys, /dev → Aislamiento namespace│   │  │
│  │  │  X11 / Wayland / PipeWire pass-through     │   │  │
│  │  │  Captura capas Vulkan/EGL/OpenXR          │   │  │
│  │  │  Filtros de seguridad Seccomp BPF          │   │  │
│  │  └──────────────────────────────────────────┘   │  │
│  └─────────────────────────────────────────────────┘  │
│                                                       │
│  ┌────────────────────────────────────────────────┐   │
│  │        Proton Intelligence                        │   │
│  │  18+ forks auto-detectados → env vars + features │   │
│  └────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

## ✨ Características Principales

### 🔒 Aislamiento de Contenedor
- Aislamiento completo con **bubblewrap** (`--unshare-all`, `--disable-userns`, `--cap-drop ALL`)
- Filtros **Seccomp BPF** que bloquean syscalls peligrosos
- Directorio **home** protegido mediante tmpfs + bind
- **/proc** y **/sys** montados correctamente para DXVK/VKD3D

### 🎮 Proton Intelligence
- **32 definiciones** para 18+ forks de Proton (CachyOS, GE, UMU, DW, Electro, etc.)
- Auto-detección de identidad del fork e inyección de características
- Variables de entorno por fork, relajaciones de contenedor y perfiles anti-trampas
- Detección de método de sincronización de Wine (ntsync, fsync, esync)

### 🖥️ Gráficos y Pantalla
- **GPU Provider Mount** — drivers del host en `/run/host`
- **Captura de capas Vulkan** — capas implícitas + explícitas (MangoHud, Gamescope WSI)
- **Captura EGL ICD** — Manifiestos GLVND para todos los fabricantes
- **OpenXR** — Soporte para VR
- **Wayland + X11** — Soporte dual con detección automática
- **VDPAU** y **VA-API** passthrough

### 🎵 Audio y Entrada
- **PipeWire** — Paso de sockets nativos
- **PulseAudio** — Configuración segura sin SHM
- **ALSA** — Configuración desde el runtime
- **D-Bus** — Sesión de bus (nativo + Flatpak)
- **udev** — Joystick y dispositivos de entrada

### 📦 Runtime
- **Multi-arquitectura**: x86_64 + i386 + ARM64
- **4 runtimes**: scout, soldier, sniper, makai-runtime (Debian 13 Trixie)
- **Regeneración de ld.so.cache** con prioridad de overrides GPU
- **Certificados SSL**, **fuentes**, **locales** passthrough

### 🛠️ Características para Desarrolladores
- **JSON status FD** — Seguimiento de PID real mediante JSON-lines de bwrap
- **Modo interactivo** — `--interactive`, `--shell-on-fail`
- **Manifiesto por prefijo** — Configuración persistente de juego (`makai_manifest.json`)
- **Soporte de overlay filesystem** — `--use-overlay` (bwrap >= 0.11.0)
- **Contenedor de depuración** — Flag `--debug-container`

## 📦 Estructura del Proyecto

```
makai-time-platform-1.0/
├── run                    # Script de entrada
├── _v2-entry-point        # Punto de entrada compatible con Valve
├── makai-time-entry       # Punto de entrada Python (motor Makai)
├── makai-shim             # Shim para llamar a makrun (motor Python)
├── files/                 # Sistema de archivos del runtime (formato OSTree)
│   ├── usr/               # Binarios y librerías de usuario
│   ├── lib/               # Librerías multiarquitectura
│   │   ├── x86_64-linux-gnu/
│   │   ├── i386-linux-gnu/
│   │   └── aarch64-linux-gnu/
│   └── etc/               # Archivos de configuración del runtime
├── pressure-vessel/       # Binarios pressure-vessel de Valve (respaldo)
├── pressure-vessel-arm64/ # Pressure-vessel para ARM64
├── var/                   # Datos variables (copias temporales del runtime)
├── metadata               # Metadatos del runtime (estilo Flatpak)
├── toolmanifest.vdf       # Manifiesto compatible con Steam
├── VERSIONS.txt           # Información de versión
└── usr-mtree.txt.gz       # Manifiesto del runtime
```

## 🔧 Forks de Proton Soportados

| Fork | Estado | Notas |
|------|--------|-------|
| **UMU-Proton** | ✅ Probado | Proton Universal de Valve |
| **Proton-CachyOS** | ✅ Probado | Optimizado para CachyOS |
| **GE-Proton** | ✅ Compatible | Fork de GloriousEggroll |
| **Proton-Experimental** | ✅ Compatible | Versión más reciente de Valve |
| **DW-Proton** | ⚠️ Parcial | Fork de DoWuk |
| **Proton-EM** | ✅ Compatible | Fork Electro |
| **Proton-tkg** | ✅ Compatible | Fork de Tk-Glitch |
| **Proton-Luxtorpeda** | ✅ Compatible | Runtime de juegos nativos |
| **+10 más definidos** | ⚡ Listos | Definiciones en Proton Intelligence |

## 🚀 Inicio Rápido

```bash
# Configurar el runtime
export PRESSURE_VESSEL_VARIABLE_DIR=/ruta/a/var
export PRESSURE_VESSEL_COPY_RUNTIME=1

# Ejecutar un comando de Proton
./run -- proton waitforexitandrun /ruta/al/juego.exe

# O usar el motor Python (makai-shim)
./makai-shim --verb=waitforexitandrun -- /ruta/al/juego.exe
```

## 📄 Licencia

Este proyecto está basado en Steam Linux Runtime de Valve y se distribuye bajo la **Licencia MIT**.  
Makai Time no está afiliado con Valve Corporation.

---

<br>

<a name="pt-br"></a>

# 🇧🇷 Português — Makai Time Runtime

**Makai Time Runtime** é um runtime de contêiner leve e independente para executar jogos Windows via **Proton** (camadas de compatibilidade baseadas em Wine) no Linux. É o mecanismo de contêiner central do projeto **Makai Forge**.

Ele replica e melhora o **Steam Runtime (pressure-vessel)** da Valve, fornecendo isolamento completo de namespaces via **bubblewrap (bwrap)** e adicionando detecção inteligente de Proton, perfis por jogo, suporte a anti-cheat e compatibilidade multiarquitetura.

## 🎯 Por que Makai Time?

| Problema | Solução |
|----------|---------|
| Steam Runtime é atrelado à Steam | **Independente** — funciona com qualquer launcher ou fork de Proton |
| Forks de Proton precisam de env vars diferentes | **Proton Intelligence** — detecta o fork automaticamente e injeta a config correta |
| Pressure-vessel é C++ fechado | **100% Python aberto** — auditável, extensível, debugável |
| Cada jogo precisa de ajustes diferentes | **Perfis por jogo** — configurações curadas para 20+ engines |
| Anti-cheat quebra em contêineres | **Relaxamento anti-cheat** — detecta EAC/BattlEye e ajusta |

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────────┐
│                 Makai Time Runtime                    │
│                                                       │
│  ┌──────────────┐    ┌───────────────────────────┐   │
│  │  run script   │───▶│  pressure-vessel-* (C++)  │   │
│  │  (ponto de entrada)│  OU makai-shim (Python)    │   │
│  └──────────────┘    └───────────┬───────────────┘   │
│                                  │                    │
│  ┌───────────────────────────────▼────────────────┐  │
│  │           Contêiner (bwrap)                     │  │
│  │  ┌──────────────────────────────────────────┐   │  │
│  │  │  /usr  → Runtime (Debian 13 Trixie)      │   │  │
│  │  │  /run/host → Drivers GPU do host         │   │  │
│  │  │  /proc, /sys, /dev → Isolamento namespace│   │  │
│  │  │  X11 / Wayland / PipeWire pass-through    │   │  │
│  │  │  Captura de camadas Vulkan/EGL/OpenXR    │   │  │
│  │  │  Filtros de segurança Seccomp BPF         │   │  │
│  │  └──────────────────────────────────────────┘   │  │
│  └─────────────────────────────────────────────────┘  │
│                                                       │
│  ┌────────────────────────────────────────────────┐   │
│  │        Proton Intelligence                        │   │
│  │  18+ forks auto-detectados → env vars + features │   │
│  └────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

## ✨ Funcionalidades Principais

### 🔒 Isolamento de Contêiner
- Isolamento completo com **bubblewrap** (`--unshare-all`, `--disable-userns`, `--cap-drop ALL`)
- Filtros **Seccomp BPF** bloqueando chamadas de sistema perigosas
- Diretório **home** protegido via tmpfs + bind
- **/proc** e **/sys** montados corretamente para DXVK/VKD3D

### 🎮 Proton Intelligence
- **32 definições** para 18+ forks de Proton (CachyOS, GE, UMU, DW, Electro, etc.)
- Auto-detecção de identidade do fork e injeção de features
- Env vars por fork, relaxamentos de contêiner e perfis anti-cheat
- Detecção de método de sync do Wine (ntsync, fsync, esync)

### 🖥️ Gráficos e Display
- **GPU Provider Mount** — drivers do host em `/run/host`
- **Captura de camadas Vulkan** — camadas implícitas + explícitas (MangoHud, Gamescope WSI)
- **Captura EGL ICD** — Manifestos GLVND para todos os fabricantes
- **OpenXR** — Suporte a VR
- **Wayland + X11** — Suporte duplo com detecção automática
- **VDPAU** e **VA-API** pass-through

### 🎵 Áudio e Entrada
- **PipeWire** — Passagem de sockets nativos
- **PulseAudio** — Configuração segura sem SHM
- **ALSA** — Configuração a partir do runtime
- **D-Bus** — Sessão de barramento (nativo + Flatpak)
- **udev** — Joystick e dispositivos de entrada

### 📦 Runtime
- **Multi-arquitetura**: x86_64 + i386 + ARM64
- **4 runtimes**: scout, soldier, sniper, makai-runtime (Debian 13 Trixie)
- **Regeneração de ld.so.cache** com prioridade de overrides GPU
- **Certificados SSL**, **fontes**, **locales** pass-through

### 🛠️ Funcionalidades para Desenvolvedores
- **JSON status FD** — Rastreamento de PID real via JSON-lines do bwrap
- **Modo interativo** — `--interactive`, `--shell-on-fail`
- **Manifesto por prefixo** — Configuração persistente de jogo (`makai_manifest.json`)
- **Suporte a overlay filesystem** — `--use-overlay` (bwrap >= 0.11.0)
- **Contêiner de depuração** — Flag `--debug-container`

## 📦 Estrutura do Projeto

```
makai-time-platform-1.0/
├── run                    # Script de entrada
├── _v2-entry-point        # Ponto de entrada compatível com Valve
├── makai-time-entry       # Ponto de entrada Python (motor Makai)
├── makai-shim             # Shim para chamar makrun (motor Python)
├── files/                 # Sistema de arquivos do runtime (formato OSTree)
│   ├── usr/               # Binários e bibliotecas de usuário
│   ├── lib/               # Bibliotecas multiarquitetura
│   │   ├── x86_64-linux-gnu/
│   │   ├── i386-linux-gnu/
│   │   └── aarch64-linux-gnu/
│   └── etc/               # Arquivos de configuração do runtime
├── pressure-vessel/       # Binários pressure-vessel da Valve (fallback)
├── pressure-vessel-arm64/ # Pressure-vessel para ARM64
├── var/                   # Dados variáveis (cópias temporárias do runtime)
├── metadata               # Metadados do runtime (estilo Flatpak)
├── toolmanifest.vdf       # Manifesto compatível com Steam
├── VERSIONS.txt           # Informações de versão
└── usr-mtree.txt.gz       # Manifesto do runtime
```

## 🔧 Forks de Proton Suportados

| Fork | Status | Notas |
|------|--------|-------|
| **UMU-Proton** | ✅ Testado | Proton Universal da Valve |
| **Proton-CachyOS** | ✅ Testado | Otimizado para CachyOS |
| **GE-Proton** | ✅ Compatível | Fork do GloriousEggroll |
| **Proton-Experimental** | ✅ Compatível | Versão mais recente da Valve |
| **DW-Proton** | ⚠️ Parcial | Fork do DoWuk |
| **Proton-EM** | ✅ Compatível | Fork Electro |
| **Proton-tkg** | ✅ Compatível | Fork do Tk-Glitch |
| **Proton-Luxtorpeda** | ✅ Compatível | Runtime de jogos nativos |
| **+10 mais definidos** | ⚡ Prontos | Definições na Proton Intelligence |

## 🚀 Início Rápido

```bash
# Configurar o runtime
export PRESSURE_VESSEL_VARIABLE_DIR=/caminho/para/var
export PRESSURE_VESSEL_COPY_RUNTIME=1

# Executar um comando do Proton
./run -- proton waitforexitandrun /caminho/para/jogo.exe

# Ou usar o motor Python (makai-shim)
./makai-shim --verb=waitforexitandrun -- /caminho/para/jogo.exe
```

## 📄 Licença

Este projeto é baseado no Steam Linux Runtime da Valve e é distribuído sob a **Licença MIT**.  
Makai Time não é afiliado à Valve Corporation.

---

<br>

<p align="center">
  <b>Makai Forge</b> —
  <a href="https://github.com/MakaiForge">github.com/MakaiForge</a>
</p>
