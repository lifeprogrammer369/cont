# DOAN + Debian sobre Android: resumen unificado de continuidad

## 1) Estado consolidado del entorno

- Dispositivo: Samsung S21 FE (SM-G990E), Android 14, root con Magisk.
- Base: Debian ARM64 (aarch64) en `/data/local/debian` usando DOAN (chroot nativo, no proot).
- Evidencia de integracion real con Android:
  - Kernel Android (`uname -a`, `/proc/version`).
  - `PID 1` = `/system/bin/init second_stage`.
  - Coexistencia de procesos Android y procesos Debian/LXQt.
- Acceso remoto y operacion:
  - Administracion por ADB WiFi desde Termux.
  - Escritorio LXQt con TigerVNC funcionando.
  - Acceso VNC recomendado por `adb forward`.
- Herramientas:
  - Burp Suite: usar version JAR con Java (`default-jdk`).
  - VS Code ARM64 instalado (`code_1.129.0_arm64.deb`) pero aun sin abrir por tema X11/DISPLAY.

## 2) Hallazgo clave de arquitectura

El Debian corre sobre el kernel Android real. El problema principal no era arquitectura, sino namespace de mounts.

- El namespace inicial no siempre ve `/system`, `/vendor`, `/apex`, `/storage`.
- Se implemento entrada "tipo baremetal" via namespace Android:
  - Script: `/usr/local/sbin/doan-baremetal-enter`.
  - Hace `nsenter` al mount namespace correcto.
  - Monta `proc/sys/dev/devpts/devshm` dentro de Debian.
  - Hace `rbind` de rutas Android (`/system`, `/vendor`, `/product`, `/apex`, `/odm`, `/storage`).
  - Vincula `/storage/emulated/0` a `/sdcard`.
  - Ejecuta `chroot` con `/system/bin/chroot` (toybox).

Resultado validado: dentro de Debian se ven rutas reales de Android y el contenido real de `/sdcard`.

## 3) Flujo recomendado tras reiniciar (continuidad)

### A. Levantar conectividad ADB

```bash
adb connect <IP_DEL_TELEFONO>:5555
adb devices
```

### B. Entrar a Debian por el metodo correcto

```bash
adb shell
su
/usr/local/sbin/doan-baremetal-enter /bin/bash --login
```

No usar `chroot /data/local/debian` directo para investigacion avanzada de integracion con host.

### C. Levantar escritorio (LXQt + VNC)

En Debian:

```bash
mkdir -p /root/.config/tigervnc
cat >/root/.config/tigervnc/xstartup <<'EOF'
#!/bin/sh
export XDG_SESSION_TYPE=x11
export DESKTOP_SESSION=LXQt
startlxqt
EOF
chmod +x /root/.config/tigervnc/xstartup

vncserver :1 -geometry 1280x720 -depth 24 -localhost no -xstartup /root/.config/tigervnc/xstartup
```

En host cliente (PC u otro):

```bash
adb forward tcp:5901 tcp:5901
```

Conectar VNC a `localhost:5901`.

## 4) Burp y proxy: decisiones ya comprobadas

- Burp:

```bash
apt update
apt install -y default-jdk
java -jar burpsuite.jar
```

- Proxy global Android (`settings put global http_proxy ...`) puede romper ADB WiFi.
- Recomendacion: evitar proxy global mientras dependas de ADB por red.
- Observacion funcional:
  - Brave suele respetar proxy.
  - Apps Google/YouTube pueden no ser inspeccionables por certificate pinning.

## 5) Problemas pendientes (foco proxima sesion)

1. VS Code no abre por integracion grafica:
   - Se corrigio parte de entorno con `/dev/shm`.
   - Error residual: `Missing X server or $DISPLAY`.
2. Verificar variables/sesion X11 dentro del contexto donde se lanza Electron:
   - `echo $DISPLAY`
   - `xset q`
   - `env | grep -E 'DISPLAY|XDG_SESSION_TYPE|DBUS'`
3. Confirmar que VS Code se lanza dentro de la misma sesion grafica activa de VNC/LXQt.

## 6) Comandos rapidos de diagnostico para retomar

Dentro de Debian (tras `doan-baremetal-enter`):

```bash
printf "mntns=%s\n" "$(readlink /proc/self/ns/mnt)"
printf "pid1=%s\n" "$(tr "\0" " " </proc/1/cmdline)"
ls -ld /system /vendor /product /apex /storage /sdcard
ls -la /sdcard | sed -n '1,20p'
```

Para revisar proxy Android:

```bash
adb shell settings get global http_proxy
```

Para quitar proxy global si quedo activo:

```bash
adb shell settings put global http_proxy :0
```

## 7) Conclusion operativa

La base estable para continuar investigacion ya esta: Debian ARM64 funcional, integracion fuerte con Android via namespace correcto, escritorio LXQt por VNC y acceso seguro por ADB forward. El siguiente bloqueo real es exclusivamente la conexion de VS Code/Electron con la sesion X11 (DISPLAY), no la arquitectura ni la instalacion del paquete.
