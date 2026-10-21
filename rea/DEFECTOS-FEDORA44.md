# Defectos conocidos de Fedora 44 que afectan a esta máquina

Verificado contra la lista oficial de Defectos Comunes de Fedora:
https://discussion.fedoraproject.org/tags/c/ask/common-issues/82/f44

## 1. Plasma Keyboard causa problemas de entrada (f44, kde, keyboard)

https://discussion.fedoraproject.org/t/plasma-keyboard-can-cause-various-input-issues-on-kde-plasma-6-6-systems/184098

**Síntoma:** el teclado virtual de KDE no dibuja ventana y puede interferir
con el resto de la entrada.

**Mitigación aplicada** en `~/.config/kwinrc`:
```
[Wayland]
VirtualKeyboardEnabled=false
VirtualKeyboardMode=0
```
Backup: `~/.config/kwinrc.bak-*`

## 2. KDE initial setup no maneja métodos de entrada (f44, input-method)

https://discussion.fedoraproject.org/t/input-methods-are-not-handled-by-kde-initial-setup/183548

**Consecuencia:** Maliit nunca queda registrado como método de entrada
(`org.kde.kwin.VirtualKeyboard.available = false`) aunque esté instalado.

## 3. XWayland ignora el layout configurado (upstream libxkbcommon#750)

https://github.com/xkbcommon/libxkbcommon/issues/750

`XKB_DEFAULT_LAYOUT=latam` está en la sesión, pero `setxkbmap -query`
devuelve `us` dentro de XWayland. Solo afecta a apps X11.

## 4. Discover se cae (SIGSEGV) al abrir un .rpm (f44)

`coredumpctl`: `plasma-discover --mime application/x-rpm` → SIGSEGV.
Mitigación: instalar apps con `dnf` o `flatpak`, no abriendo `.rpm` en Discover.

## 5. Discover no lista aplicaciones sin ficha AppStream

https://docs.fedoraproject.org/es/kde/appinstallation/

Las apps CLI y librerías no aparecen en Discover. Usar:
```bash
sudo dnf install dnfdragora   # GUI para todo el repo Fedora
sudo dnf install <paquete>    # o directamente
flatpak install flathub <app>
```
