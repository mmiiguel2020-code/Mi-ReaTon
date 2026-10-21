# Estado del sistema — 21 oct 2026 (cierre de sesión)

Máquina: miguelaptop · Fedora 44 KDE · x86_64 · UEFI

## Resumen para retomar

### Lo que QUEDÓ FUNCIONANDO
- `sudo` con contraseña normal (funciona desde Konsole)
- 0 servicios fallidos (sistema y usuario)
- `dnf distro-sync` + `dnf check`: limpio
- `pam_fprintd` comentado en `/etc/pam.d/system-auth` (backup al lado)
- Layout del sistema: `latam` sin `deadtilde`
- Repo NVIDIA desactivado (GPU es Intel UHD CometLake-H)
- REA completo en `~/herramientas`: JDK 21, Ghidra 12.1.4, jadx, apktool,
  binwalk, pwntools, Wakaru, rea-agents + skill
- Respaldo: `~/Documentos/respaldos/respaldo-20261020-101141.tar.gz` (256 MB)
- **Yoshimi 2.3.0** instalado (sintetizador)
- **Calf 0.90.9** instalado (efectos LV2)
- **vmpk** instalado
- MIDI virtual: `snd-virmidi` cargado y persistente
  (`/etc/modules-load.d/snd-virmidi.conf`), puerto `24:0` → `128:0` (yoshimi)

### PENDIENTE
1. **Yoshimi no emite audio.** Probar: `systemctl --user stop yoshimi; yoshimi -a &`
   (backend ALSA en vez de JACK)
2. **GNOME instalado pero no activo.** Para usarlo:
   `sudo systemctl enable --force gdm` + reiniciar.
   Volver a KDE: `sudo systemctl enable --force plasmalogin`
3. **Teclado en pantalla.** Ver `DEFECTOS-FEDORA44.md`. Se eliminó
   `imsettings-plasma` y se creó `~/.config/plasma-workspace/env/immodule_temp_fix.sh`.
   Falta reiniciar sesión para verificar.

### DECISIÓN ABIERTA: instalar Debian en la mitad del disco
Usuario quiere Debian con el teclado **onboard** (el que usaba en Debian).

Disco actual:
```
sda  476.9 GB
├─ sda1   600 MB  vfat   /boot/efi   (UEFI, compartir)
├─ sda2     2 GB  ext4   /boot       (Fedora)
└─ sda3  474.4 GB btrfs  / y /home   (Fedora, 39 GB usados, compress=zstd:1)
```

Plan para 50/50 (~237 GB cada uno):
1. Respaldo a USB **primero** (obligatorio: el respaldo actual está en sda3)
2. Arrancar live (ISO Fedora KDE ya en Escritorio) y **reducir BTRFS sin montar**:
   `btrfs filesystem resize 237G /dev/sda3` + `parted resizepart 3 237GB`
3. Verificar que Fedora arranca
4. Crear sda4 (/boot Debian) y sda5 (/ Debian, ext4)
5. Instalar Debian 13 UEFI, GRUB en /dev/sda (no en partición)
6. En Debian: `sudo apt install onboard`

Riesgo: reducir BTRFS es irreversible; si falla se puede corromper Fedora.
Alternativa sin riesgo: instalar Debian en un USB/pendrive de 64 GB.

**FALTA del usuario:** ISO de Debian (netinst ~700 MB) y un USB libre.
No hay USB conectado (`lsblk` no muestra dispositivos `usb`).

## Fallos encontrados y documentados
Ver `DEFECTOS-FEDORA44.md`: plasma-keyboard, imsettings, XWayland `us`,
Discover SIGSEGV con .rpm, Discover sin AppStream.

## Notas de método
- `sudo` desde el agente DSH falla con `conversation failed` porque el shell
  no tiene TTY. Solución usada: abrir Konsole con
  `systemd-run --user --collect --unit=X --setenv=DISPLAY=:0 /usr/bin/konsole -e ...`
  y que el usuario escriba la contraseña.
- Servidor del GUI: `npx @deepseek-ai/dsh web` (puerto 3080, sin token por parche local).
