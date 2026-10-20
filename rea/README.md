# REA — instalación y pruebas (19 oct 2026)

Todo lo relativo a REA (Reverse Engineer Anything) hecho en esta máquina.

| Archivo | Qué es |
|---|---|
| `RESUMEN-REA-19OCT2026.txt` | Qué se instaló, dónde, qué funciona, qué falló y con qué causa, hallazgos sobre el GUI y próximos pasos |
| `rea-mcp.dsh.yml` | Registro MCP de REA para DeepSeek Harness (`~/.dsh/cordis.patch.yml`) |

## Instalado

### Usuario — `~/herramientas`

| Componente | Versión | Ruta | Uso |
|---|---|---|---|
| rea-agents | 6.7.0 | `rea-agents/` | servidor MCP |
| JDK Temurin | 21.0.12.1 | `jdk/jdk-21.0.12.1+1/` | Java para Ghidra/jadx/apktool |
| Ghidra | 12.1.4 | `ghidra_12.1.4_PUBLIC/` | binarios nativos |
| Wakaru | 1.14.0 | `wakaru/` | desminificar bundles JS |
| pwntools | 4.15.0 | `pwntools/venv/` | layout ELF, símbolos, relocations |
| jadx-headless-mcp | 0.7.1 | `jadx-mcp/` | APK: clases y métodos |
| jadx | 1.5.6 | `android/jadx/` | CLI de jadx |
| apktool | 3.0.3 | `android/apktool-wrapper.sh` | recursos de APK |
| binwalk | 3.1.0 | `binwalk-rust/bin/binwalk` | firmware (compilado desde el repo oficial) |

### Sistema — `apt` (requiere `sudo`)

| Paquete | Versión | Uso |
|---|---|---|
| tshark + capinfos | 4.4.19 | lectura de `.pcap` |
| libfontconfig1-dev | 2.15.0 | **solo** para compilar binwalk |

Skill: `~/.agents/skills/reverse-engineer-anything` (v42).

## Registro en DeepSeek Harness

```yaml
# ~/.dsh/cordis.patch.yml
- insert:
    - id: rea-mcp
      name: "@deepseek-ai/dsh-mcp-client"
      config:
        serverName: rea
        transport: stdio
        command: /usr/bin/node
        args: [/home/miguel/herramientas/rea-agents/scripts/rea.mjs, mcp]
        env:
          GHIDRA_INSTALL_DIR: /home/miguel/herramientas/ghidra_12.1.4_PUBLIC
          JAVA_HOME: /home/miguel/herramientas/jdk/jdk-21.0.12.1+1
          REA_PWNTOOLS_PYTHON: /home/miguel/herramientas/pwntools/venv/bin/python
          REA_WAKARU_COMMAND: /home/miguel/herramientas/wakaru/node_modules/@wakaru/cli-linux-x64/wakaru
          REA_JADX_MCP_JAR: /home/miguel/herramientas/jadx-mcp/jadx-headless-mcp-0.7.1-all.jar
          REA_APKTOOL_COMMAND: /home/miguel/herramientas/android/apktool-wrapper.sh
          REA_BINWALK_COMMAND: /home/miguel/herramientas/binwalk-rust/bin/binwalk
          REA_TSHARK_COMMAND: /usr/bin/tshark
          REA_CAPINFOS_COMMAND: /usr/bin/capinfos
          PATH: /home/miguel/herramientas/jdk/jdk-21.0.12.1+1/bin:/home/miguel/.local/bin:/usr/local/bin:/usr/bin:/bin
```

Comprobación:

```bash
rea doctor --json          # ghidra + jadx available
rea doctor --client dsh    # estado del registro en Harness
```

> `doctor` sale `healthy: false` solo por **IDA** y **Kuna**, que no están configurados a propósito.

## Estado

- ✅ Análisis JS/TS por paquetes, Wakaru, herramientas sin motor (Rust/Go/PE/SQLite).
- ✅ pwntools: layout ELF, secciones, símbolos, relocations y mitigaciones.
- ✅ Android: APK con jadx + apktool + adb.
- ✅ Red: `.pcap`/`.har` con tshark.
- ✅ Firmware: binwalk 3.1.0.
- ⚠️ `analyze_javascript_application` sobre bundles monolíticos agota el heap de REA (límite 1 GiB).
  Mitigación: analizar por paquetes o pasar Wakaru y leer las secciones.
- ⚠️ Ghidra con binarios grandes (Node): el auto-análisis de V8 no termina a tiempo.
  Usar binarios medianos (plugins `.so`, `reaper`).
- ⚠️ El GUI en vivo exige la URL con token (`dsh web` la imprime); sin ella `/` devuelve 401.
