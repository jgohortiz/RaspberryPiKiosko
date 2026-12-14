# Raspberry Pi 5 en modo quiosco con Chromium

El objetivo de esta guía es explicar, paso a paso, cómo configurar (fundamentos básicos para la configuración) una **Raspberry Pi 5** para mostrar una página web en modo quiosco utilizando **Chromium** sobre **Raspberry Pi OS de 64 bits**.

> [!NOTE]
> La guía está escrita para el escritorio Wayland con el compositor **labwc**, que es el predeterminado en las versiones actuales de Raspberry Pi OS (Bookworm actualizado y Trixie). En los ejemplos se usa el usuario `pi`; si durante la instalación eligió otro nombre de usuario, reemplace `/home/pi` por `/home/<su_usuario>` en todas las rutas.

## 1. INSTALAR EL SISTEMA OPERATIVO **Raspberry Pi OS de 64 bits**
Como sistema operativo, **elija Raspberry Pi OS (64-bit)** con escritorio e instálelo usando Raspberry Pi Imager. Durante la etapa de personalización del sistema operativo, edite la configuración de la siguiente manera:
- Ingrese un nombre de host de su elección.
- Ingrese un nombre de usuario y una contraseña.
- Para conexión inalámbrica:
	- Marque la casilla junto a Configurar LAN inalámbrica para que su Pi pueda conectarse automáticamente a Wi-Fi.
	- Ingrese el SSID (nombre) y la contraseña de su red.
- Marque la casilla junto a Habilitar SSH para que podamos conectarnos a la **Raspberry Pi 5** por PuTTY.

> [!TIP]
> En el siguiente enlace puede ver cómo instalar el sistema operativo en detalle: [Install an operating system](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system).

## 2. CONFIGURAR SSH (Básica)
Para mejorar la seguridad de la conexión SSH, configuraremos algunos parámetros iniciales.

> [!IMPORTANT]
> **CONEXIÓN SSH**: Para conectarse por SSH use PuTTY. Utilice el nombre de host o la dirección IP; el puerto por defecto es el 22.

### Edite el archivo de configuración SSH
  ```
  sudo nano /etc/ssh/sshd_config
  ```

### Establezca los siguientes parámetros
  ```
  LoginGraceTime 1m
  PermitRootLogin prohibit-password
  StrictModes yes
  MaxAuthTries 3
  MaxSessions 2
  PasswordAuthentication yes
  PermitEmptyPasswords no
  KbdInteractiveAuthentication no
  UsePAM yes
  X11Forwarding no
  PrintMotd no
  AcceptEnv LANG LC_*
  Banner /etc/issue
  ```

> El parámetro *Banner* es opcional.

> [!NOTE]
> Si se activa el banner de entrada, es posible personalizar el texto que se mostrará. Para ello, edite el archivo `/etc/issue` e ingrese el contenido deseado.

### Definir el banner de entrada
  ```
  sudo nano /etc/issue
  ```

### Verifique la configuración y reinicie el servicio
  ```
  sudo sshd -t
  sudo systemctl restart ssh
  ```

> [!TIP]
> `sudo sshd -t` no muestra nada si la configuración es correcta. Si indica un error, corríjalo antes de reiniciar el servicio para no perder el acceso remoto.


## 3. CONFIGURAR EL MODO QUIOSCO
Para lograr el objetivo, instalaremos algunos recursos, configuraremos parámetros en el sistema operativo y crearemos algunos scripts.

### Actualice el SO
  ```
  sudo apt update
  sudo apt full-upgrade
  ```

### Instale las utilidades
  ```
  sudo apt install wtype ydotool
  sudo apt install terminator -y
  sudo apt install chromium chromium-common chromium-l10n libminizip1t64 libupower-glib3 notification-daemon upower
  ```

### Configuración necesaria en *Raspberry Pi OS de 64 bits*
Defina los siguientes parámetros del SO. Para hacerlo, ingrese en la consola:
  ```
  sudo raspi-config
  ```

### Establezca las propiedades
Navegue entre las opciones listadas a continuación y establezca el valor señalado.
  - **System Options**
  	- Boot / Auto Login
  		- :Desktop Autologin
  - **Display Options**
  	- Screen Blanking
  		- :No
  - **Advanced Options**
  	- Wayland
  		- :W2 Labwc

> [!NOTE]
> Si la opción *Wayland* no aparece en *Advanced Options*, el sistema ya utiliza labwc de forma predeterminada y no es necesario cambiarla.

Por último, finalice y reinicie la Raspberry.

## 4. SCRIPTS
En esta sección se presentan scripts diseñados para optimizar la experiencia de usuario en el quiosco. Se incluye un script para la apertura automatizada de Chromium en modo quiosco, garantizando una navegación sin distracciones, y otro para ocultar el puntero del mouse moviéndolo fuera del área visible.

> [!IMPORTANT]
> Cree y edite los scripts **sin `sudo`**. Si se crean con `sudo`, el archivo queda a nombre de `root` y el usuario del escritorio no podrá modificarlo.

### SCRIPT PARA LA APERTURA DE CHROMIUM
Este script inicia Chromium en modo quiosco: el navegador se abre a pantalla completa, sin barras de herramientas ni mensajes de error.

### Cree el archivo con el script de inicio
  ```
  nano /home/pi/wrk_pikiosk_call_chromium.sh
  ```

### Adicione el siguiente contenido
  ```
#!/bin/bash

# URL a mostrar. Si existe la variable de entorno URL_KIOSK, se usa su valor;
# de lo contrario, se usa la URL predeterminada.
URL_KIOSK="${URL_KIOSK:-https://www.youtube.com/watch?v=yul4gq_LrOI}"

# Nombre del ejecutable: "chromium" en versiones recientes,
# "chromium-browser" en versiones anteriores de Bookworm.
CHROMIUM_BIN="$(command -v chromium || command -v chromium-browser)"

echo "Se ejecutara Chromium"
echo "$CHROMIUM_BIN"

# Cerrar las instancias de Chromium
echo "Cerrar las instancias de Chromium... esperando 5s"
pkill -x chromium || true
sleep 5

# Limpiar el cache de Chromium
echo "Limpiar el cache de Chromium... esperado 5s"
rm -rf ~/.cache/chromium
sleep 5

# Iniciar Chromium
"$CHROMIUM_BIN" "$URL_KIOSK" \
  --kiosk \
  --noerrdialogs \
  --disable-infobars \
  --disable-session-crashed-bubble \
  --no-first-run \
  --password-store=basic \
  --ozone-platform=wayland \
  --enable-features=OverlayScrollbar \
  --start-maximized \
  --autoplay-policy=no-user-gesture-required

  ```

### Otorgue permisos
  ```
  chown pi:pi /home/pi/wrk_pikiosk_call_chromium.sh
  ls -l /home/pi/wrk_pikiosk_call_chromium.sh
  chmod +x /home/pi/wrk_pikiosk_call_chromium.sh
  ```

### SCRIPT PARA OCULTAR EL PUNTERO DEL MOUSE
Este script utiliza la herramienta `ydotool` para mover el puntero del mouse fuera del área visible de la pantalla, simulando su ocultamiento. Después de un breve retraso, el cursor se desplaza automáticamente a una posición lejana, minimizando distracciones visuales en entornos donde no se requiere interacción directa con el mouse.

### Cree el archivo con el script de inicio
  ```
  nano /home/pi/wrk_pikiosk_hide_cursor.sh
  ```

### Adicione el siguiente contenido
  ```
  #!/bin/bash

  # Mueve el cursor fuera del rango visual
  sleep 15
  sudo ydotool mousemove --delay 1000 10000 10000
  ```

### Otorgue permisos
  ```
  chmod +x /home/pi/wrk_pikiosk_hide_cursor.sh
  ```

> [!NOTE]
> `ydotool` necesita permisos de administrador para acceder al dispositivo de entrada. En Raspberry Pi OS el usuario creado con Imager puede usar `sudo` sin contraseña, por lo que el script funciona al iniciar. La sintaxis de `ydotool` cambia entre versiones; si el cursor no se mueve, ejecute el script manualmente por SSH y revise el mensaje de error.


## 5. CONFIGURACIÓN PARA EL INICIO AUTOMÁTICO
Para el inicio automático usaremos el archivo `autostart` de labwc, que se ejecuta al iniciar la sesión gráfica y hace el llamado inicial a los scripts.

### Cree la carpeta y edite el archivo de configuración
  ```
  mkdir -p /home/pi/.config/labwc
  nano /home/pi/.config/labwc/autostart
  ```

### Adicione el siguiente contenido
  ```
  /home/pi/wrk_pikiosk_call_chromium.sh &
  /home/pi/wrk_pikiosk_hide_cursor.sh &
  ```

> [!IMPORTANT]
> Cada línea debe terminar en `&` para que los scripts se ejecuten en segundo plano y no bloqueen el inicio del escritorio.

> [!NOTE]
> El apagado de pantalla ya quedó desactivado con la opción *Screen Blanking* de `raspi-config` (sección 3), por lo que no se requieren las claves `screensaver` y `dpms` que se usaban en `wayfire.ini`.

Reinicie la Raspberry para comprobar que Chromium se abre automáticamente.

## 6. SEGURIDAD

En entornos donde la seguridad es prioritaria, es fundamental limitar los medios de conexión física e inalámbrica que puedan representar riesgos. Este apartado aborda la implementación de medidas básicas de protección, como la deshabilitación de puertos USB, conexiones Ethernet o Wi-Fi, y la desactivación del Bluetooth. Estas acciones ayudan a prevenir accesos no autorizados, fugas de información y otros vectores comunes de ataque en sistemas expuestos o de uso público.

### Deshabilitar puertos USB y Ethernet o Wi-Fi
Estas tareas modifican el hardware del sistema y requieren permisos de administrador, por lo que deben agregarse al crontab de `root`.

### Ejecute
  ```
  sudo crontab -e
  ```

### Adicione al final
  ```
  @reboot echo 'usb1' > /sys/bus/usb/drivers/usb/unbind
  @reboot echo 'usb2' > /sys/bus/usb/drivers/usb/unbind
  @reboot echo 'usb3' > /sys/bus/usb/drivers/usb/unbind
  @reboot echo 'usb4' > /sys/bus/usb/drivers/usb/unbind
  #@reboot /usr/sbin/ip link set eth0 down
  @reboot /usr/sbin/ip link set wlan0 down
  ```

> [!NOTE]
> Comente con `#` la línea de los puertos que sea necesario dejar habilitados.

> [!WARNING]
> Si deshabilita el Wi-Fi y no hay cable Ethernet conectado, perderá el acceso por SSH. Al deshabilitar los USB también dejarán de funcionar el teclado y el mouse.

### Desactivar Bluetooth
### Ejecute
  ```
  sudo nano /boot/firmware/config.txt
  ```

### Adicione al final del archivo
  ```
  # Desactivar bluetooth
  dtoverlay=disable-bt
  ```

> [!NOTE]
> Para habilitarlo solo deberá comentar la línea y reiniciar.

### Modo de solo lectura de la tarjeta SD
### Ejecute
  ```
  sudo raspi-config
  ```

Active `Overlay File System`. Navegue entre las opciones listadas a continuación y establezca el valor señalado.
  - **Performance Options**
  	- Overlay File System
  		- :Yes

> [!NOTE]
> Con el `Overlay File System` activo, los cambios realizados en la tarjeta SD se pierden al reiniciar. Para modificar la configuración, desactive primero el `Overlay File System`, reinicie, haga los cambios y vuelva a activarlo. Realice este paso al final, cuando todo lo demás esté configurado.

Por último, finalice y reinicie la Raspberry.


## OPCIONALES
A continuación, se explica cómo configurar algunos opcionales.

### ACCESO REMOTO CON VNC (WayVNC)
Raspberry Pi OS con Wayland incluye el servidor **WayVNC**, que permite ver y controlar el escritorio real del quiosco.

### Ejecute
  ```
  sudo raspi-config
  ```

Navegue entre las opciones listadas a continuación y establezca el valor señalado.
  - **Interface Options**
  	- VNC
  		- :Yes

Para conectarse use un cliente VNC (por ejemplo, RealVNC Viewer o TigerVNC) con la `IP` de la Raspberry y el puerto `5900`. Inicie sesión con el usuario y la contraseña de la Raspberry.

### AUTOMATIZACIÓN DE TAREAS CON CRONTAB
Con `crontab`, tiene control total sobre cuándo y cómo se ejecutan los trabajos. Puede usarlo para reiniciar la Raspberry de forma automática cada cierto tiempo. `crontab` tiene bajos requisitos de recursos, ya que no reserva memoria del sistema cuando no se está ejecutando.

Definir el trabajo (el reinicio requiere permisos de administrador, por eso se usa el crontab de `root`).

### Ejecute
  ```
  sudo crontab -e
  ```

### Adicione al final
  ```
  0 */6 * * * /usr/sbin/reboot >/dev/null 2>&1
  @reboot date >> /home/pi/date.log
  ```

> [!NOTE]
> **crontab**: La primera línea reinicia la Raspberry cada seis horas, en el minuto 0 (00:00, 06:00, 12:00 y 18:00). La segunda registra la fecha de cada arranque en `/home/pi/date.log`.

Verificar que el servicio esté habilitado (en Raspberry Pi OS viene activo por defecto).

### Ejecute
  ```
  sudo systemctl status cron.service
  sudo systemctl enable cron.service
  ```

### LIMPIAR EL HISTORIAL DE COMANDOS
Al terminar la configuración, puede borrar el historial de comandos de la sesión y cerrarla.

### Ejecute
  ```
  history -cw && exit
  ```


## Links de interés
> Créditos a cada autor.
>
> - https://www.raspberrypi.com/tutorials/how-to-use-a-raspberry-pi-in-kiosk-mode/
> - https://core-electronics.com.au/guides/raspberry-pi-kiosk-mode-setup/
> - https://crontab-generator.org/
> - https://phoenixnap.com/kb/crontab-reboot
> - https://github.com/geerlingguy/pi-kiosk/tree/master
>
> Excelente material, no olvide pasar a verlos.
