# REA — instalación y pruebas (19 oct 2026)

Todo lo relativo a REA (Reverse Engineer Anything) hecho en esta máquina.

| Archivo | Qué es |
|---|---|
| `RESUMEN-REA-19OCT2026.txt` | Qué se instaló, dónde, qué funciona, qué falló y con qué causa, hallazgos sobre el GUI y próximos pasos |
| `rea-mcp.dsh.yml` | Registro MCP de REA para DeepSeek Harness (`~/.dsh/cordis.patch.yml`) |

## Instalado en `~/herramientas`

| Componente | Versión | Ruta |
|---|---|---|
| rea-agents | 6.7.0 | `rea-agents/` |
| JDK Temurin | 21.0.12.1 | `jdk/jdk-21.0.12.1+1/` |
| Ghidra | 12.1.4 | `ghidra_12.1.4_PUBLIC/` |
| Wakaru | 1.14.0 | `wakaru/` |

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
          REA_WAKARU_COMMAND: /home/miguel/herramientas/wakaru/node_modules/@wakaru/cli-linux-x64/wakaru
          PATH: /home/miguel/herramientas/jdk/jdk-21.0.12.1+1/bin:/home/miguel/.local/bin:/usr/local/bin:/usr/bin:/bin
```

Comprobación:

```bash
rea doctor --client dsh --json   # healthy: true, ghidra available 12.1.4
```

## Estado

- ✅ Análisis JS/TS por paquetes, Wakaru, herramientas sin motor.
- ⚠️ `analyze_javascript_application` sobre bundles monolíticos agota el heap de REA.
- ⚠️ Ghidra con binarios grandes (Node): el auto-análisis no termina dentro de REA.
- ⚠️ El GUI en vivo exige la URL con token (`dsh web` la imprime).
