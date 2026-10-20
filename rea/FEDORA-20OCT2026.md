# Fedora 44 (KDE Plasma) — arreglos del 20 oct 2026

Máquina: `miguelaptop` · Fedora Linux 44 (KDE Plasma Desktop Edition), kernel 6.19.10, Wayland, i915 CometLake-H.
Sustituye a la instalación de Debian 13 que documenta `README.md` (esa guía sigue siendo válida para las rutas de REA).

## Qué estaba fallando (con causa en el log)

| # | Síntoma | Causa observada | Arreglo |
|---|---|---|---|
| 1 | Atajo **Meta+Ctrl+K** (teclado virtual) no hacía nada; `plasma-keyboard` quedaba abierto pero sin aparecer | El KCM de teclado virtual guardó `Wayland/InputMethod=org.kde.plasma.keyboard.desktop` en `~/.config/kwinrc` al cambiar de aplicación de teclado. KWin solo funciona con **Maliit**; con Plasma Keyboard como método, `InputMethod` nunca se registra y el atajo no tiene a quién llamar. Además, los toggles de accesibilidad de GNOME (`screen-keyboard-enabled`, `toolkit-accessibility`) no hacen nada en Plasma. | `VirtualKeyboard/enabled=true` (Maliit), `screen-keyboard-enabled=false`, atajo `Meta+Ctrl+K` creado en `kglobalshortcutsrc` |
| 2 | Al abrir Chrome aparecía sin sesión / sin extensiones / pestañas distintas | En `Escritorio/chrome` quedó una **copia de Debian** del RPM (583 MB, sin fichero propio: `diff -r` idéntico a `/opt/google/chrome`). Se lanzaba con perfil propio y al abrir desde una segunda instancia Chrome pedía `--user-data-dir`, no pudiendo compartir el perfil real `~/.config/google-chrome`. `chrome-sandbox` era `miguel:miguel` (necesita `root:root` + setuid). | Usar el RPM `/usr/bin/google-chrome-stable`; perfil real en `~/.config/google-chrome`; lanzador `~/bin/chrome`; `chrome-sandbox` restaurado por el RPM; copia de Debian pendiente de borrar tras cerrar Chrome |
| 3 | `drkonqi-coredump-pickup.service` en **failed** (aparecía como fallo del sistema) | El servicio de usuario de Fedora expira a los 30 min (`RuntimeMaxSec`) y sale con `result 'timeout'` | Drop-in `/etc/systemd/user/drkonqi-coredump-pickup.service.d/10-timeout.conf` (`RuntimeMaxSec=infinity`) |
| 4 | REA perdido tras el cambio de distro | `~/herramientas` y `~/.agents` no existen; `sudo` del Debian no aplica | Reinstalado lo que no requiere descarga grande: **Wakaru 1.14.0**, **pwntools 4.15.0** (venv + `unicorn` compilado, requiere `cmake`/`gcc-c++`), **tshark/capinfos 4.6.9** |

## Estado de REA en Fedora

| Componente | Estado | Ruta |
|---|---|---|
| Wakaru | ✅ 1.14.0 | `~/herramientas/wakaru/node_modules/@wakaru/cli-linux-x64/wakaru` |
| pwntools | ✅ 4.15.0 (ELF /bin/true: 135 símbolos, 32 secciones) | `~/herramientas/pwntools/venv/bin/python` |
| tshark + capinfos | ✅ 4.6.9 (`wireshark-cli`) | `/usr/bin/tshark`, `/usr/bin/capinfos` |
| Python/pip/venv, lz4, cmake, gcc, gcc-c++, fontconfig-devel, python3-devel | ✅ | `dnf` |
| JDK Temurin 21.0.12.1, Ghidra 12.1.4, jadx 1.5.6, apktool 3.0.3, binwalk 3.1.0, jadx-headless-mcp 0.7.1, rea-agents 6.7.0, skill v42 | ⏳ pendiente (volumen grande) | `bash ~/herramientas/install-rea-user.sh` |

El registro MCP (`rea-mcp.dsh.yml`) **no** se ha añadido todavía a `~/.dsh/cordis.patch.yml`: apunta a `rea-agents`, que aún no está instalado. `install-rea-user.sh` lo añade con backup.

## Comandos de verificación

```bash
# REA
~/herramientas/wakaru/node_modules/@wakaru/cli-linux-x64/wakaru --version
~/herramientas/pwntools/venv/bin/python -c "import pwn; print(pwn.version)"
capinfos --version | head -1

# Teclado virtual
busctl --user get-property org.kde.KWin /VirtualKeyboard org.kde.kwin.VirtualKeyboard enabled   # b true
busctl --user get-property org.kde.KWin /VirtualKeyboard org.kde.kwin.VirtualKeyboard available # b true

# Chrome
/opt/google/chrome/google-chrome --version
~/bin/chrome --version

# Servicios
systemctl --user --failed
systemctl --failed
```

## Notas para el futuro

- **No se debe volver a tocar** *Sistema → Teclado → Teclado virtual* y cambiar la aplicación de teclado: si se pone otra que no sea Maliit, el teclado virtual deja de funcionar. Para abrirlo repetidamente: `Meta+Ctrl+K`.
- No volver a lanzar Chrome copiado/copiado a `/tmp`: usar `~/bin/chrome` (que está en el `PATH` si `~/.local/bin`/`~/bin` van delante) o el menú **Google Chrome**.
- `sudo` en Fedora pide contraseña y `miguel` está en `wheel`: es normal y funciona; el fallo de `sudo` de Debian está resuelto por la propia distro.
