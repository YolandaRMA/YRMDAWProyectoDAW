# Manual de preparación del servidor web Ubuntu (YRM-USED)

*(Servidor de desarrollo para aplicaciones web basadas en PHP)*

**Yolanda Rodríguez Moreno · IES Los Sauces · DAW2 · 2026/2027**

---

## Contenido de la guía

- [1. Preparación inicial del servidor](#1-preparación-inicial-del-servidor)
  - [1.1. Preparar la máquina e instalar Ubuntu](#11-preparar-la-máquina-e-instalar-ubuntu)
  - [1.2. Ajustes de red y nombre del equipo](#12-ajustes-de-red-y-nombre-del-equipo)
  - [1.3. Actualizaciones, acceso remoto y seguridad básica](#13-actualizaciones-acceso-remoto-y-seguridad-básica)
  - [1.4. Revisar el sistema y probar el acceso](#14-revisar-el-sistema-y-probar-el-acceso)
  - [1.5. Resumen de cuentas del servidor](#15-resumen-de-cuentas-del-servidor)
- [2. Usuarios con permisos de administración](#2-usuarios-con-permisos-de-administración)
  - [2.1. Crear una segunda cuenta administrativa](#21-crear-una-segunda-cuenta-administrativa)
- [3. SSH (OpenSSH)](#3-ssh-openssh)
  - [3.1. Instalación y comprobación del servicio](#31-instalación-y-comprobación-del-servicio)
  - [3.2. Conexión desde el cliente](#32-conexión-desde-el-cliente)
- [4. UFW (Cortafuegos)](#4-ufw-cortafuegos)
  - [4.1. Activación y regla SSH](#41-activación-y-regla-ssh)
  - [4.2. Puertos y servicios](#42-puertos-y-servicios)
  - [4.3. Comprobaciones](#43-comprobaciones)
- [5. Apache2: puesta en marcha del servidor web](#5-apache2-puesta-en-marcha-del-servidor-web)
  - [5.1. Instalar Apache y comprobar el servicio](#51-instalar-apache-y-comprobar-el-servicio)
  - [5.2. Registro de errores y página para errores 404](#52-registro-de-errores-y-página-para-errores-404)
    - [Ejercicio de redirección y alias](#ejercicio-de-redirección-y-alias)
  - [5.3. Permitir reglas propias con AllowOverride](#53-permitir-reglas-propias-con-allowoverride)
  - [5.4. Activar HTTPS con un certificado autofirmado](#54-activar-https-con-un-certificado-autofirmado)
  - [5.5. Enviar las peticiones HTTP hacia HTTPS](#55-enviar-las-peticiones-http-hacia-https)
  - [5.6. Configuración de sitios virtuales por nombre y DirectoryIndex](#56-configuración-de-sitios-virtuales-por-nombre-y-directoryindex)
    - [5.6.1. Registro DNS (tipo A)](#561-registro-dns-tipo-a)
    - [5.6.2. Usuario enjaulado y permisos del sitio](#562-usuario-enjaulado-y-permisos-del-sitio)
    - [5.6.3. Sitio virtual basado en nombre](#563-sitio-virtual-basado-en-nombre)
    - [5.6.4. Activar el sitio](#564-activar-el-sitio)
    - [5.6.5. Transferir la aplicación y comprobar](#565-transferir-la-aplicación-y-comprobar)
    - [5.6.6. HTTPS y .htaccess del proyecto](#566-https-y-htaccess-del-proyecto)
  - [5.7. SFTP (Usuarios enjaulados)](#57-sftp-usuarios-enjaulados)
    - [5.7.1. Copia de seguridad de SSH](#571-copia-de-seguridad-de-ssh)
    - [5.7.2. Grupo y creación de usuarios](#572-grupo-y-creación-de-usuarios)
    - [5.7.3. Permisos de la jaula y de httpdocs](#573-permisos-de-la-jaula-y-de-httpdocs)
    - [5.7.4. Configuración de sshd_config](#574-configuración-de-sshd_config)
    - [5.7.5. Reinicio y comprobación](#575-reinicio-y-comprobación)
- [6. Cuenta de trabajo web: operadorweb](#6-cuenta-de-trabajo-web-operadorweb)
  - [6.1. Crear el usuario y asignar permisos sobre la web](#61-crear-el-usuario-y-asignar-permisos-sobre-la-web)
- [7. PHP-FPM: ejecutar PHP desde Apache](#7-php-fpm-ejecutar-php-desde-apache)
  - [7.1. Instalar el servicio PHP-FPM](#71-instalar-el-servicio-php-fpm)
  - [7.2. Conectar PHP-FPM con Apache](#72-conectar-php-fpm-con-apache)
  - [7.3. Ajustar PHP para trabajar en desarrollo](#73-ajustar-php-para-trabajar-en-desarrollo)
  - [7.4. Xdebug: depurar código PHP paso a paso](#74-xdebug-depurar-código-php-paso-a-paso)
    - [7.4.1. Comprobar si Xdebug está instalado](#741-comprobar-si-xdebug-está-instalado)
    - [7.4.2. Configurar Xdebug para el desarrollo](#742-configurar-xdebug-para-el-desarrollo)
    - [7.4.3. Comprobación y diagnóstico de Xdebug](#743-comprobación-y-diagnóstico-de-xdebug)
- [8. MariaDB: instalación y configuración de la base de datos](#8-mariadb-instalación-y-configuración-de-la-base-de-datos)
  - [8.1. Instalar MariaDB y habilitar acceso remoto](#81-instalar-mariadb-y-habilitar-acceso-remoto)
  - [8.2. Crear una cuenta administradora de SQL](#82-crear-una-cuenta-administradora-de-sql)
  - [8.3. Aplicar los ajustes básicos de seguridad](#83-aplicar-los-ajustes-básicos-de-seguridad)
  - [8.4. Integración con PHP y comprobaciones](#84-integración-con-php-y-comprobaciones)
- [9. phpMyAdmin: administrar bases de datos desde el navegador](#9-phpmyadmin-administrar-bases-de-datos-desde-el-navegador)
  - [9.1. Comprobación desde el navegador](#91-comprobación-desde-el-navegador)
- [10. Documentación del código con phpDocumentor](#10-documentación-del-código-con-phpdocumentor)

---

## 1. Preparación inicial del servidor

En este primer apartado se prepara la máquina virtual y se comprueba que Ubuntu está instalado correctamente. También se configura la red y se dejan listos algunos servicios básicos para poder administrar el servidor.

### 1.1. Preparar la máquina e instalar Ubuntu

Antes de empezar a instalar y configurar los servicios, se establecen los recursos de la máquina virtual y se revisan las características del sistema.

- **Nombre de la máquina:** `YRM-USED`
- **RAM:** `2048 MB` (2 GB)
- **Particiones:** `150GB` (`/`), `350GB` (`/var`) y `4GB` de `swap`.

Para consultar la versión del sistema, la información del kernel, los discos y el espacio disponible, se pueden utilizar estos comandos:

```bash
uname -a
lsb_release -a
lsblk
df -h
lsblk -fm
lsblk -a
sudo fdisk -l
```

### 1.2. Ajustes de red y nombre del equipo

Para identificar el servidor se establece el nombre `YRM-USED`. Después se configura una dirección IP estática, utilizando los parámetros correspondientes al entorno de clase o al de casa.

Cambiar el nombre del equipo y revisar el archivo de hosts:

```bash
sudo hostnamectl set-hostname YRM-USED
sudo nano /etc/hosts
```

Para modificar la configuración de red, se accede al directorio de Netplan y se hace una copia del archivo antes de editarlo:

```bash
cd /etc/netplan
ls
sudo cp 00-installer-config.yaml 00-installer-config.yaml.backup
sudo nano 00-installer-config.yaml
```

**Parámetros de red en CLASE:**

La siguiente captura muestra la configuración real aplicada en Netplan para trabajar en clase:

![Configuración de Netplan en clase](../webroot/images/1.PNG)

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 10.199.11.90/22
      routes:
        - to: default
          via: 10.199.8.1
      nameservers:
        addresses:
          - 10.151.123.21
          - 10.151.126.21
        search: [educa.jcyl.es]
```

La interfaz `enp0s3` utiliza una dirección fija. `dhcp4: false` evita que se obtenga automáticamente por DHCP. La máscara `/22` identifica la red, `routes` establece la salida por la puerta de enlace y `nameservers` indica qué servidores resuelven los nombres. El sufijo `educa.jcyl.es` se utiliza en las búsquedas de nombres no completos.


**Parámetros de red en CASA (se fija la IP en 100):**

```yaml
network:
  ethernets:
    enp0s3:
      addresses:
        - 192.168.1.100/24
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
      routes:
        - to: default
          via: 192.168.1.1
  version: 2
```

Una vez seleccionada y guardada la configuración correspondiente, se aplica con:

```bash
sudo netplan apply
```

Para revisar que la red se ha configurado como se esperaba, se consultan las direcciones IP, las rutas y los servidores DNS:

```bash
ip a
ip r
resolvectl status
```

### 1.3. Actualizaciones, acceso remoto y seguridad básica

Con la red preparada, se actualiza el sistema y se establece la zona horaria. También se habilita el cortafuegos y se instala ClamAV como herramienta de análisis antivirus.

Actualizar los paquetes e indicar la zona horaria de España:

```bash
sudo apt update && sudo apt upgrade -y
date
sudo timedatectl set-timezone Europe/Madrid
```

Activar el cortafuegos y permitir las conexiones SSH por el puerto 22:

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

Instalar ClamAV y actualizar sus definiciones de virus:

```bash
sudo apt install clamav clamav-daemon -y
sudo systemctl stop clamav-freshclam
sudo freshclam
sudo systemctl start clamav-freshclam
sudo systemctl enable clamav-freshclam
```

### 1.4. Revisar el sistema y probar el acceso

Para comprobar que el equipo responde a través de la red, se hace una prueba de `ping` desde el terminal del ordenador anfitrión. Después se intenta acceder al servidor mediante SSH.

```bash
ping 10.199.11.90
ssh miadmin@10.199.11.90
```

Si la conexión SSH funciona, se podrá administrar el servidor desde otro equipo sin tener que trabajar directamente en la consola de la máquina virtual.

### 1.5. Resumen de cuentas del servidor

| Cuenta | Utilidad | Directorio o acceso |
|---|---|---|
| `miadmin` | Administración principal | `/home/miadmin`, SSH |
| `miadmin2` | Administración secundaria | `/home/miadmin2`, SSH |
| `operadorweb` | Gestión de archivos web | Se comprueba su home y los permisos de `/var/www/html` |
| `enjaulado1`, `enjaulado2` | Transferencia restringida | `/var/www/enjaulado1`, `/var/www/enjaulado2` |
| `www-data` | Cuenta de servicio de Apache y normalmente de PHP-FPM | Sin acceso interactivo habitual |
| `root` (MariaDB) | Administración local de SQL | `sudo mariadb` |
| `adminsql` | Administración de bases de datos | Acceso SQL con contraseña |
| `phpmyadmin` | Cuenta interna de phpMyAdmin, si se configura mediante dbconfig-common | Acceso local |

Se consulta `getent passwd` e `id nombreUsuario` para comprobar los datos reales. En una captura anterior, `operadorweb` aparece con home `/home/operadorweb`; la configuración prevista en esta guía utiliza `/var/www/html`. Se debe comprobar cuál está actualmente aplicada antes de cambiar nada.

---

## 2. Usuarios con permisos de administración

Es conveniente disponer de otra cuenta con permisos administrativos para poder realizar tareas de mantenimiento sin depender de una única cuenta de usuario.

### 2.1. Crear una segunda cuenta administrativa

Se crea el usuario `miadmin2` y se incorpora a varios grupos del sistema. Entre ellos está `sudo`, que permite ejecutar comandos con privilegios de administración.

```bash
sudo useradd -m -G sudo,adm,cdrom,dip,plugdev,lxd -s /bin/bash miadmin2
sudo passwd miadmin2
```

El segundo comando permite establecer la contraseña de la nueva cuenta.

Para comprobar los grupos y revisar las cuentas creadas, se consultan los archivos de usuarios y grupos:

```bash
cat /etc/group | grep miadmin
cat /etc/passwd | grep miadmin
```

---

## 3. SSH (OpenSSH)

### 3.1. Instalación y comprobación del servicio

SSH permite administrar la máquina desde otro equipo mediante una conexión cifrada. Si no se seleccionó durante la instalación de Ubuntu, se instala con:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl status ssh
```

Se comprueba que el servicio esté activo. `systemctl start`, `stop`, `restart` y `reload` permiten iniciarlo, detenerlo, reiniciarlo o recargar su configuración; `enable` establece el arranque automático. Antes de modificar SSH se conserva una sesión administrativa abierta y se comprueba la sintaxis con `sudo sshd -t`.

### 3.2. Conexión desde el cliente

Desde CMD o MobaXterm se establece la conexión indicando el usuario y la dirección de la máquina:

```bash
ssh miadmin@10.199.11.90
```

En casa se sustituye la IP por `192.168.1.100`. SFTP utiliza la misma conexión cifrada para transferir archivos, sin necesidad de instalar un servidor FTP independiente.

---

## 4. UFW (Cortafuegos)

### 4.1. Activación y regla SSH

Se permite primero el acceso SSH y después se activa el cortafuegos para evitar perder una conexión remota.

```bash
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status verbose
```

### 4.2. Puertos y servicios

| Servicio | Puerto | Sentido / explicación |
|---|---|---|
| SSH y SFTP | 22 TCP | Entrada; administración y transferencia |
| HTTP | 80 TCP | Entrada; peticiones web |
| HTTPS | 443 TCP | Entrada; peticiones cifradas |
| MariaDB | 3306 TCP | Entrada; solo desde redes autorizadas |
| phpMyAdmin | 80/443 | Utiliza Apache, no tiene puerto propio |
| PHP-FPM | Socket Unix | Comunicación local con Apache, normalmente `/run/php/php8.5-fpm.sock` |
| Xdebug | 9003 TCP | Salida hacia el IDE del cliente |
| ClamAV | Socket local | Comunicación con el servicio de análisis |
| Freshclam | 443 TCP | Salida para actualizar firmas |
| DNS | 53 UDP/TCP | Consultas a los servidores DNS |

### 4.3. Comprobaciones

```bash
sudo ufw status numbered
sudo ss -tulpn
sudo ss -xlp | grep php
```

Se consulta el número de una regla antes de eliminarla con `sudo ufw delete NUMERO`. Desde PowerShell se puede comprobar la accesibilidad de MariaDB mediante `Test-NetConnection 10.199.11.90 -Port 3306`.

---

## 5. Apache2: puesta en marcha del servidor web

Apache es el servicio que recibe las peticiones de los navegadores y entrega los recursos de la web que están almacenados en el servidor. En este apartado se instala y se prepara para trabajar con HTTP y HTTPS.

### 5.1. Instalar Apache y comprobar el servicio

Primero se actualiza la información de los paquetes y se instala Apache. Después se permite el tráfico HTTP en el cortafuegos y se comprueba el estado del servicio.

```bash
sudo apt update
sudo apt install apache2 -y
sudo ufw allow 80
sudo systemctl status apache2
```

Si el servicio está activo, Apache estará preparado para atender peticiones por el puerto 80.

### 5.2. Registro de errores y página para errores 404

Apache permite guardar los errores que se producen durante el funcionamiento del servidor. También se puede indicar qué página debe mostrarse cuando alguien intenta acceder a una dirección que no existe.

Se crea un directorio para guardar los archivos relacionados con los errores:

```bash
sudo mkdir /var/www/html/error
sudo touch /var/www/html/error/error.log
```

Antes de modificar la configuración del sitio web predeterminado, se guarda una copia del archivo original:

```bash
cd /etc/apache2/sites-available
sudo cp 000-default.conf 000-default.conf.backup
sudo nano 000-default.conf
```

Dentro del bloque `<VirtualHost *:80>`, se añaden o se modifican estas directivas:

```apache
ErrorLog /var/www/html/error/error.log
ErrorDocument 404 /error/404.html
```

**Nota de seguridad:** se conserva el ejercicio de registro de errores bajo la raíz web, pero se recomienda almacenar los logs en `/var/log/apache2/` o impedir expresamente su descarga.

`ErrorLog` indica dónde se guardan los errores de Apache. `ErrorDocument 404` establece la página que se mostrará cuando no se encuentre el recurso solicitado. Para que esta última directiva funcione como se espera, debe existir el archivo `/var/www/html/error/404.html`.

#### Ejercicio de redirección y alias

Se observa en la configuración de clase un ejemplo de redirección permanente y un alias hacia un directorio diferente de la raíz web:

```apache
Redirect 301 /antigua.html /nueva.html
Alias /apuntes /home/alumno/apuntes
<Directory /home/alumno/apuntes>
    Options FollowSymLinks Indexes
    AllowOverride None
    Require all granted
</Directory>
```

`Redirect 301` indica al navegador que el recurso ha cambiado de dirección de forma permanente. `Alias` relaciona una ruta de la URL con una carpeta física distinta. El bloque `Directory` regula el acceso; `Indexes` permite listar archivos y solo debe usarse cuando se desea expresamente. La cuenta de Apache necesita permisos de lectura y recorrido sobre esa ruta. Es un ejemplo de clase, no una confirmación de que siga activo.


![Configuración del ejemplo de redirección y alias](../webroot/images/redireccion.png)



![Comprobación de sintaxis y recarga de Apache](../webroot/images/red2.png)



![Resultado del ejemplo de redirección a nueva.html](../webroot/images/red3.png)

En la última captura aparece un problema de codificación de caracteres. Se recomienda guardar el HTML en UTF-8 y declarar `<meta charset="UTF-8">`.

### 5.3. Permitir reglas propias con AllowOverride

Los archivos `.htaccess` permiten establecer ciertas reglas de configuración dentro de un directorio sin tener que editar el archivo principal del sitio virtual. Para que Apache acepte estas reglas, hay que activar el módulo `rewrite` y permitir las modificaciones mediante `AllowOverride`.

Activar el módulo:

```bash
sudo a2enmod rewrite
```

Abrir el archivo de configuración general de Apache:

```bash
sudo nano /etc/apache2/apache2.conf
```

Dentro del bloque correspondiente al directorio `/var/www/`, se cambia el valor de `AllowOverride` a `All`. La configuración debe quedar con esta estructura:

```apache
<Directory /var/www/>
    ...
    AllowOverride All
</Directory>

ServerName yrm-used
```

La directiva `AllowOverride All` permite que Apache lea las reglas autorizadas que se hayan definido en los archivos `.htaccess`. `ServerName` establece el nombre principal del servidor.

Comprobar que no hay errores de sintaxis:

```bash
sudo apache2ctl configtest
```

Si la comprobación termina correctamente, se puede recargar la configuración y reiniciar el servicio para aplicar los cambios:

```bash
sudo systemctl reload apache2
sudo systemctl restart apache2
```

### 5.4. Activar HTTPS con un certificado autofirmado

HTTPS protege la comunicación entre el navegador y el servidor mediante cifrado. Para habilitarlo en este entorno de desarrollo se genera un certificado autofirmado. Es útil para hacer pruebas, aunque el navegador mostrará un aviso porque el certificado no está emitido por una autoridad de confianza.

Se activa el módulo SSL de Apache, que permite gestionar las conexiones HTTPS:

```bash
sudo a2enmod ssl
```

A continuación, se crea el certificado junto con su clave privada:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt -subj "/CN=10.199.11.90" -addext "subjectAltName=IP:10.199.11.90"
```

Cada parte del comando tiene una función concreta:

- **`openssl req`**: permite generar solicitudes de certificado y crear certificados con las opciones adecuadas.
- **`-x509`**: genera directamente un certificado autofirmado.
- **`-nodes`**: crea la clave privada sin protegerla mediante una contraseña.
- **`-days 365`**: establece una validez de 365 días.
- **`-newkey rsa:2048`**: genera una clave RSA nueva de 2048 bits.
- **`-keyout`**: indica la ruta donde se guardará la clave privada.
- **`-out`**: señala el archivo en el que se almacenará el certificado.

En la captura se utiliza `-subj` para indicar directamente el nombre común (CN) y `-addext` para añadir la IP al campo SAN (Subject Alternative Name). De esta forma se identifica la dirección con la que se accede al servidor. El certificado sigue siendo autofirmado y no está validado por una autoridad externa.


![Comando de generación del certificado](../webroot/images/ssl.png)



![Generación de la clave y del certificado](../webroot/images/ssl2.png)



![Comprobación de la clave privada en /etc/ssl/private](../webroot/images/ssl3.png)

Después se prepara la configuración del sitio virtual seguro. Se hace una copia del archivo original y se abre para editarlo:

```bash
cd /etc/apache2/sites-available/
sudo cp default-ssl.conf default-ssl.conf.backup
sudo nano default-ssl.conf
```

Dentro del bloque `<VirtualHost *:443>`, se comprueba que estén configuradas estas directivas:

```apache
ServerAdmin webmaster@localhost
ServerName 10.199.11.90
DocumentRoot /var/www/html
SSLEngine on
SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
ErrorLog ${APACHE_LOG_DIR}/yrm-ssl-error.log
CustomLog ${APACHE_LOG_DIR}/yrm-ssl-access.log combined
```



![Ejemplo de configuración del sitio HTTPS en el editor](../webroot/images/ssl4.png)

La captura muestra una copia de configuración y nombres de logs `daw-ssl`; se mantienen en el ejemplo los nombres `yrm-ssl` del documento propio, pendientes de contrastar con el archivo activo.

Con esta configuración, Apache utiliza el certificado y la clave que se acaban de crear, sirve los archivos desde `/var/www/html` y guarda los registros de acceso y de errores en archivos separados.

Se activa el sitio seguro, se permite el puerto 443 y se reinicia Apache:

```bash
sudo a2ensite default-ssl.conf
sudo ufw allow 443
sudo systemctl restart apache2
```

Para comprobar el resultado, se abre en el navegador la dirección:

`https://10.199.11.90`

Como el certificado es autofirmado, el navegador avisará de que la conexión no se puede verificar mediante una autoridad de confianza. Esto es esperable en estas pruebas. En la primera captura se observa el aviso que muestra Firefox al entrar por HTTPS utilizando la IP del servidor.

![Aviso de certificado autofirmado](../webroot/images/certAutoFirm.PNG)

Después, desde la opción de información de la página, se revisa la seguridad de la conexión. En la segunda captura se puede comprobar que la comunicación está cifrada mediante TLS 1.3 y que el certificado queda asociado a la IP `10.199.11.90`.

![Información de seguridad: TLS 1.3 y certificado asociado a la IP](../webroot/images/httpsComp.PNG)



### 5.5. Enviar las peticiones HTTP hacia HTTPS

Para evitar que la web se utilice mediante una conexión HTTP sin cifrar, se configura una regla que redirige esas peticiones a HTTPS. En este caso, el archivo `.htaccess` se modifica con el usuario `operadorweb`, desde CMD o MobaXterm, según el método de conexión utilizado.

Se comprueba que el módulo `rewrite` esté activado:

```bash
sudo a2enmod rewrite
```

Se abre el archivo `.htaccess` situado en la raíz de la web:

```bash
sudo nano /var/www/html/.htaccess
```

Se añaden las siguientes reglas:

```apache
RewriteEngine On
RewriteCond %{SERVER_PORT} 80
RewriteRule ^(.*)$ https://10.199.11.90/$1 [R,L]
```

La primera línea activa el motor de reescritura. La condición comprueba si la petición se ha recibido por el puerto 80, que es el utilizado por HTTP. Cuando se cumple, la regla envía al navegador a la dirección HTTPS, conservando el resto de la ruta solicitada. Las opciones `[R,L]` indican que se realiza una redirección y que no se siguen evaluando las reglas posteriores en esa misma pasada.

Para terminar, se comprueba la configuración de Apache y se recarga el servicio:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

### 5.6. Configuración de sitios virtuales por nombre y DirectoryIndex

Un sitio virtual basado en nombre permite alojar varias aplicaciones en una misma IP. El DNS relaciona el nombre con la máquina y Apache utiliza la cabecera `Host` para seleccionar el bloque `VirtualHost` correspondiente. No se debe confundir con los subdominios de explotación que apuntan al servidor público del instituto.

**Estado:** se dispone de capturas de los registros DNS de clase. El resto del procedimiento se recoge como guía pendiente de realizar o verificar en la máquina propia. Se utiliza el nombre real del ejemplo `mdcdwesproyectotema4.local.yolandarodmor.ieslossauces.es` que aparece en las capturas, aunque el proyecto de referencia sea de Moisés. Los nombres de carpeta y cuenta siguientes son propuestas para la práctica propia y no cuentas verificadas.

#### 5.6.1. Registro DNS (tipo A)

Desde Plesk se accede al dominio propio, a Hosting y DNS, DNS, Añadir registro. Se selecciona el tipo `A`, se introduce el nombre del ejemplo y la IP privada `10.199.11.90`. Se acepta y se actualiza la zona si Plesk lo solicita.


![Alta de registro A para el ejemplo de clase](../webroot/images/dns.png)



![Consulta inicial de los registros DNS](../webroot/images/dns1.png)



![Zona DNS: registros privados de desarrollo y públicos de explotación](../webroot/images/basadosEnNombre3.PNG)


La captura permite distinguir los registros `yrm-used.yolandarodmor.ieslossauces.es` y `MDCDWESProyectoTema4.local.yolandarodmor.ieslossauces.es`, ambos con IP privada `10.199.11.90`, de los proyectos que apuntan a la IP pública `194.164.175.137`. La IP privada requiere conectividad con la red del instituto.

| Tipo | Significado y utilidad |
|---|---|
| A | Relaciona un nombre con una dirección IPv4. |
| AAAA | Relaciona un nombre con una dirección IPv6. |
| CNAME | Define un alias de otro nombre DNS. |
| MX | Indica servidores encargados de recibir correo y su prioridad. |
| TXT | Guarda texto, verificaciones y políticas como SPF o DMARC. |
| SRV | Indica servidor, puerto, prioridad y peso de un servicio. |
| NS | Identifica servidores DNS autoritativos de una zona. |
| PTR | Relaciona una IP con un nombre en resolución inversa. |
| SOA | Contiene datos administrativos de la zona y su número de serie. |
| CAA | Indica qué autoridades pueden emitir certificados para el dominio. |

El TTL indica durante cuánto tiempo se puede conservar una respuesta DNS en caché.

Para trabajar en casa, si se necesita utilizar el mismo nombre, se puede añadir al archivo `C:\Windows\System32\drivers\etc\hosts`, con permisos de administrador:

```text
192.168.1.100 mdcdwesproyectotema4.local.yolandarodmor.ieslossauces.es
```

En clase se comprueba el DNS mediante `nslookup` y la resolución del sistema mediante `ping`:

```cmd
nslookup mdcdwesproyectotema4.local.yolandarodmor.ieslossauces.es
ping mdcdwesproyectotema4.local.yolandarodmor.ieslossauces.es
```

En casa `nslookup` consulta DNS y no comprueba el fichero hosts; se utiliza `ping` o el navegador para comprobar la resolución local.

#### 5.6.2. Usuario enjaulado y permisos del sitio

Para esta práctica se propone el usuario `operadorYolanda` y la carpeta `/var/www/yrmdwesproyectotema4`. La jaula se sitúa en `/var/www`, propiedad de root, para que el usuario pueda escribir directamente en la carpeta del proyecto. Esto no impide necesariamente leer otras carpetas de la jaula si sus permisos lo permiten; se revisan esos permisos antes de publicar contenido sensible.

```bash
ls -ld /var/www
sudo useradd -m -d /var/www/yrmdwesproyectotema4 -s /usr/sbin/nologin operadorYolanda
sudo passwd operadorYolanda
sudo chown operadorYolanda:www-data /var/www/yrmdwesproyectotema4
sudo chmod 2755 /var/www/yrmdwesproyectotema4
```

Se conserva un grupo propio para el usuario y no se añade a `www-data`, evitando concederle escritura en otros sitios por pertenencia al grupo. El bit setgid hace que los nuevos archivos hereden el grupo del directorio. Se utiliza `2755` como ejemplo de permisos de menor privilegio; si la práctica exige escritura del grupo se comprueba antes de utilizar `2775`.

En `/etc/ssh/sshd_config` se añade un bloque específico antes de otros bloques Match que pudieran coincidir:

```text
Match User operadorYolanda
    ChrootDirectory /var/www
    ForceCommand internal-sftp -u 0022 -d /yrmdwesproyectotema4
    DisableForwarding yes
    PermitTunnel no
```

`-d` indica la carpeta inicial dentro de la jaula y `-u` establece la máscara de permisos. Se valida con `sudo sshd -t` antes de recargar SSH. No se ejecutan estos cambios hasta comprobar las cuentas y rutas reales.

#### 5.6.3. Sitio virtual basado en nombre

En `sites-available` se guarda la configuración de los sitios y en `sites-enabled` se encuentran los enlaces a los que están activos. Se crea un archivo para el nuevo sitio:

```bash
cd /etc/apache2/sites-available
sudo cp 000-default.conf yrmdwesproyectotema4.conf
sudo nano yrmdwesproyectotema4.conf
```

```apache
<VirtualHost *:80>
    ServerName mdcdwesproyectotema4.local.yolandarodmor.ieslossauces.es
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/yrmdwesproyectotema4
    ErrorLog ${APACHE_LOG_DIR}/yrm-tema4-error.log
    CustomLog ${APACHE_LOG_DIR}/yrm-tema4-access.log combined
</VirtualHost>
```

`ServerName` identifica el sitio, `DocumentRoot` indica dónde se encuentran los archivos y los dos logs permiten separar accesos y errores del resto de aplicaciones. Se revisa que el bloque general de `/var/www` permita el acceso y las directivas `.htaccess` necesarias.

#### 5.6.4. Activar el sitio

```bash
sudo a2ensite yrmdwesproyectotema4.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
sudo apache2ctl -S
ls -l /etc/apache2/sites-enabled
```

Solo se recarga Apache si la sintaxis es correcta. `a2ensite` crea el enlace al sitio y `apache2ctl -S` permite consultar qué nombres y puertos tiene asociados.

#### 5.6.5. Transferir la aplicación y comprobar

Se descomprime la versión estable en el cliente y se transfieren sus archivos por SFTP con el usuario del sitio. Se ajusta la configuración de la base de datos al servidor de desarrollo y se importan los scripts correspondientes. No se transfieren `.git` ni archivos internos del IDE.

```bash
sftp operadorYolanda@10.199.11.90
```

Se abre el nombre del sitio en el navegador y se comprueba que carga su índice, no el sitio por defecto. Si no es así se revisa el DNS, `ServerName` y la lista de sitios activos.

#### 5.6.6. HTTPS y .htaccess del proyecto

Para habilitar HTTPS se necesita un segundo bloque `VirtualHost *:443` con el mismo `ServerName` y `DocumentRoot`, `SSLEngine on` y las rutas al certificado y la clave. El certificado debe incluir el nombre DNS en el SAN para que coincida con el sitio. El certificado de la IP mostrado anteriormente no acredita automáticamente ese nombre.

Una vez comprobado HTTPS, se puede añadir al `.htaccess` del proyecto:

```apache
DirectoryIndex indexProyectoTema4.php
Options -Indexes
RewriteEngine On
RewriteCond %{SERVER_PORT} 80
RewriteRule ^(.*)$ https://mdcdwesproyectotema4.local.yolandarodmor.ieslossauces.es/$1 [R,L]
```

`DirectoryIndex` establece la página inicial; `Options -Indexes` evita que se muestre el listado de archivos cuando no hay índice. Las reglas finales mantienen la ruta solicitada al pasar a HTTPS. Se deja este apartado pendiente de comprobación en la máquina propia.


### 5.7. SFTP (Usuarios enjaulados)

Se crean cuentas destinadas a transferir archivos sin disponer de una consola de administración. La jaula limita la navegación al directorio asignado y dentro de este se prepara `httpdocs`, donde el usuario puede escribir. En la captura de `/etc/passwd` se observan dos cuentas: `enjaulado1` y `enjaulado2`.

#### 5.7.1. Copia de seguridad de SSH

```bash
cd /etc/ssh
sudo cp sshd_config sshd_config.bk2026
```

#### 5.7.2. Grupo y creación de usuarios

Se crea el grupo que permite aplicar las mismas restricciones a las cuentas enjauladas. Si las cuentas o el grupo ya existen, no se vuelven a crear.

```bash
sudo groupadd sftpusers
sudo useradd -g www-data -G sftpusers -m -d /var/www/enjaulado1 enjaulado1
sudo passwd enjaulado1
sudo useradd -g www-data -G sftpusers -m -d /var/www/enjaulado2 enjaulado2
sudo passwd enjaulado2
getent group sftpusers
```

`-g` asigna el grupo principal, `-G` el secundario y `-m -d` crea el directorio personal en la ruta indicada.


![Instrucciones de clase para crear el grupo y los usuarios](../webroot/images/enjaulado1.png)



![Cuentas enjaulado1 y enjaulado2 visibles en /etc/passwd](../webroot/images/enjaulado2.png)


#### 5.7.3. Permisos de la jaula y de httpdocs

La raíz de la jaula debe pertenecer a root y no debe permitir escritura al usuario ni al grupo. Se prepara una carpeta interna que sí pertenece a la cuenta. Se muestra el procedimiento para el primer usuario y se repite para el segundo sustituyendo el nombre.

```bash
sudo chown root:root /var/www/enjaulado1
sudo chmod 755 /var/www/enjaulado1
sudo mkdir -p /var/www/enjaulado1/httpdocs
sudo chown enjaulado1:www-data /var/www/enjaulado1/httpdocs
sudo chmod 2775 /var/www/enjaulado1/httpdocs
ls -ld /var/www/enjaulado1 /var/www/enjaulado1/httpdocs
```

El permiso `755` permite recorrer la jaula sin modificarla. `2775` permite escribir al propietario y al grupo en `httpdocs`; el primer 2 activa setgid para heredar el grupo. La cuenta no debe tener permisos de escritura en la raíz de la jaula.

#### 5.7.4. Configuración de sshd_config

```bash
sudo nano /etc/ssh/sshd_config
```

Se comenta el subsistema SFTP externo y se utiliza el integrado. La directiva `Subsystem` va en la configuración general, antes de los bloques `Match`.

```text
# Subsystem sftp /usr/lib/openssh/sftp-server
Subsystem sftp internal-sftp

Match Group sftpusers
    ChrootDirectory %h
    ForceCommand internal-sftp -u 2
    AllowTcpForwarding no
    PermitTunnel no
    X11Forwarding no
    AllowAgentForwarding no
```

`Match Group` aplica las restricciones únicamente al grupo indicado. `%h` representa el home de cada usuario. `ForceCommand` limita la sesión a SFTP y `-u 2` establece la máscara 002. Las últimas directivas deshabilitan túneles y reenvíos. En la diapositiva de clase figura `AllowTcpForwarding yes`; en esta guía se propone `no` para una cuenta dedicada exclusivamente a transferir archivos, siguiendo la configuración de referencia de Moisés. No se ha comprobado el valor activo en la máquina propia.


![Ejemplo de configuración SFTP de clase](../webroot/images/enjaulado3.png)



![Directiva X11Forwarding desactivada](../webroot/images/enjaulado4.png)


#### 5.7.5. Reinicio y comprobación

```bash
sudo sshd -t
sudo systemctl reload ssh
```

Desde el cliente se prueba cada cuenta con `sftp enjaulado1@10.199.11.90` o `sftp enjaulado2@10.199.11.90`. Se comprueba que `pwd` muestra la raíz de la jaula, que se puede escribir en `httpdocs` y no en la raíz, y que no se obtiene una consola SSH. Las capturas acreditan la creación de las cuentas, no todas estas comprobaciones.

---

## 6. Cuenta de trabajo web: operadorweb

La cuenta `operadorweb` se utiliza para trabajar con los archivos de la web sin tener que usar directamente una cuenta de administración del sistema. Se utiliza para publicar y modificar aplicaciones en el servidor.

### 6.1. Crear el usuario y asignar permisos sobre la web

Se crea el usuario sin un directorio personal independiente. Se establece `/var/www/html` como directorio de trabajo y se le asigna el grupo `www-data`, que utiliza Apache para gestionar los archivos web.

```bash
sudo useradd -M -d /var/www/html -N -g www-data -s /bin/bash operadorweb
sudo passwd operadorweb
```

El segundo comando permite establecer la contraseña de `operadorweb`. Si ya existe, se comprueban antes su directorio personal y grupos con `getent passwd operadorweb` e `id operadorweb`.

A continuación, se asigna la propiedad del contenido web a ese usuario y al grupo `www-data`. Después se establecen los permisos `775`, que permiten al propietario y a los miembros del grupo leer, escribir y acceder a los archivos y directorios:

```bash
sudo chown -R operadorweb:www-data /var/www/html
sudo chmod -R 775 /var/www/html
```

La opción `-R` aplica los cambios de forma recursiva a los elementos que hay dentro del directorio. Estos permisos deben utilizarse teniendo en cuenta quién necesita modificar los archivos, especialmente si el servidor deja de ser un entorno de pruebas.

---

## 7. PHP-FPM: ejecutar PHP desde Apache

PHP-FPM es un servicio que se encarga de ejecutar los archivos PHP. Apache se comunica con él mediante FastCGI para poder procesar las páginas dinámicas de la aplicación.

### 7.1. Instalar el servicio PHP-FPM

Se instala PHP-FPM para la versión de PHP utilizada en este servidor:

```bash
sudo apt install php8.5-fpm -y
```

### 7.2. Conectar PHP-FPM con Apache

Una vez instalado PHP-FPM, hay que activar los módulos de Apache que permiten comunicarse con este servicio.

```bash
sudo a2enmod proxy_fcgi setenvif
```

Después se habilita la configuración correspondiente a PHP 8.5:

```bash
sudo a2enconf php8.5-fpm
```

Para que los cambios se apliquen, se reinician PHP-FPM y Apache:

```bash
sudo systemctl restart php8.5-fpm
sudo systemctl restart apache2
```

### 7.3. Ajustar PHP para trabajar en desarrollo

El archivo `php.ini` reúne diferentes opciones que controlan el comportamiento de PHP. En este caso se ajustan algunos límites y se activan los avisos de error para facilitar las pruebas y la detección de problemas durante el desarrollo.

Antes de modificarlo, se guarda una copia de seguridad:

```bash
cd /etc/php/8.5/fpm/
sudo cp php.ini php.ini.bk2026
sudo nano php.ini
```

Se buscan las siguientes directivas y se dejan con estos valores:

```ini
memory_limit = 256M
upload_max_filesize = 100M
max_execution_time = 360
date.timezone = Europe/Madrid
display_errors = On
error_reporting = E_ALL
display_startup_errors = On
log_errors = On
error_log = /var/log/php_errors.log
```

Estas opciones aumentan la memoria disponible para los scripts, permiten subir archivos de mayor tamaño y amplían el tiempo máximo de ejecución. También establecen la zona horaria y activan la visualización y el registro de errores para facilitar el diagnóstico.

La visualización de errores resulta útil en desarrollo, pero no es recomendable dejarla activada en una web pública, ya que puede mostrar información interna del servidor.

Después de guardar los cambios, se reinicia PHP-FPM:

```bash
sudo systemctl restart php8.5-fpm.service
```

### 7.4. Xdebug: depurar código PHP paso a paso

Xdebug es una extensión de PHP que ayuda a encontrar errores y entender cómo se ejecuta un programa. Permite detener la ejecución en puntos concretos, revisar los valores de las variables y seguir las llamadas entre funciones. También dispone de herramientas para obtener información sobre el rendimiento.

**Funciones principales:**

- Depuración paso a paso (*step debugging*).
- Uso de puntos de interrupción (*breakpoints*) para detener la ejecución en una línea concreta.
- Consulta de variables y de la secuencia de llamadas.
- Integración con editores como NetBeans, VS Code o PhpStorm.
- Comunicación con el entorno de desarrollo mediante el protocolo DBGp, que utiliza normalmente el puerto `9003`.

#### 7.4.1. Comprobar si Xdebug está instalado

Para comprobar si Xdebug aparece en la información de la versión de PHP, se ejecuta:

```bash
sudo php -v | grep -i xdebug
```

Si no aparece ninguna línea relacionada con Xdebug, se actualiza la lista de paquetes y se instala la extensión correspondiente a PHP 8.5:

```bash
sudo apt update
sudo apt install php8.5-xdebug -y
```

#### 7.4.2. Configurar Xdebug para el desarrollo

Se abre el archivo de configuración de Xdebug correspondiente a PHP-FPM:

```bash
sudo nano /etc/php/8.5/fpm/conf.d/20-xdebug.ini
```

Se añaden las siguientes opciones:

```ini
xdebug.mode=develop,debug
xdebug.start_with_request=yes
xdebug.client_host=127.0.0.1
xdebug.client_port=9003
xdebug.log_level=7
xdebug.idekey="netbeans-xdebug"
xdebug.discover_client_host=1
```

La función de cada directiva es la siguiente:

- `xdebug.mode=develop,debug`: activa las funciones de desarrollo y depuración.
- `xdebug.start_with_request=yes`: inicia la depuración con cada petición PHP.
- `xdebug.client_host=127.0.0.1`: indica la dirección a la que Xdebug intentará conectarse para comunicarse con el IDE. Si el IDE está en otro equipo, habrá que cambiar esta dirección.
- `xdebug.client_port=9003`: establece el puerto de comunicación con el IDE.
- `xdebug.log_level=7`: permite registrar información detallada que puede servir para detectar problemas de conexión.
- `xdebug.idekey="netbeans-xdebug"`: define una clave que identifica la sesión de depuración.
- `xdebug.discover_client_host=1`: permite a Xdebug intentar detectar la dirección del cliente a partir de la petición.

Después de guardar el archivo, se reinician PHP-FPM y Apache para cargar los cambios:

```bash
sudo systemctl restart php8.5-fpm
sudo systemctl restart apache2
```

Para comprobar si el módulo está cargado, se utiliza:

```bash
php-fpm8.5 -m | grep -i xdebug
```

**Nota:** `127.0.0.1` hace referencia al propio equipo donde se ejecuta el proceso. Si NetBeans está instalado en el ordenador anfitrión y PHP se ejecuta dentro de la máquina virtual, habrá que configurar la dirección del ordenador anfitrión que sea accesible desde la máquina virtual. La IP `10.199.11.90/22` corresponde al servidor de clase y no tiene por qué ser la dirección del equipo donde se ejecuta NetBeans.

#### 7.4.3. Comprobación y diagnóstico de Xdebug

La extensión inicia una conexión desde la máquina virtual al IDE del cliente, que escucha en el puerto 9003. No se necesita abrir ese puerto de entrada en UFW del servidor si las salidas están permitidas; se revisa el firewall del cliente Windows. Se comprueba que la clave de sesión coincide con la configurada en NetBeans.

```bash
sudo systemctl status php8.5-fpm
php-fpm8.5 -m
php -v
```

Como alternativa de diagnóstico, se puede configurar `xdebug.log=/var/log/xdebug.log` en el archivo de la extensión, crear el fichero con permisos de escritura para el usuario de FPM y consultar `sudo tail -f /var/log/xdebug.log`. Se comprueba el usuario efectivo del pool antes de asignar permisos. El documento de referencia utiliza `NetBeans` como clave y el archivo `mods-available/xdebug.ini`; se conserva la configuración propia anterior (`netbeans-xdebug`) hasta contrastarla con el IDE.

---

## 8. MariaDB: instalación y configuración de la base de datos

MariaDB es el sistema gestor de bases de datos que permite almacenar y consultar la información utilizada por las aplicaciones web. En este apartado se instala el servicio y se prepara una cuenta para administrarlo.

### 8.1. Instalar MariaDB y habilitar acceso remoto

Se instala el servidor de MariaDB:

```bash
sudo apt install mariadb-server -y
```

Por defecto, el servidor puede estar configurado para aceptar conexiones únicamente desde el propio equipo. Si se necesita acceder a la base de datos desde otros dispositivos, se abre el archivo de configuración:

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Se cambia la directiva `bind-address` de `127.0.0.1` a `0.0.0.0`. De esta forma, MariaDB puede escuchar en las interfaces de red disponibles:

```ini
bind-address = 0.0.0.0
```

Después se reinicia el servicio y se permite el puerto 3306 en el cortafuegos:

```bash
sudo systemctl restart mariadb
sudo ufw allow 3306/tcp
```

**Importante:** permitir conexiones en todas las interfaces y abrir el puerto 3306 puede exponer la base de datos a otros equipos. Esta configuración debe limitarse a una red de confianza y acompañarse de permisos adecuados en el cortafuegos y en MariaDB.

### 8.2. Crear una cuenta administradora de SQL

En esta configuración, el acceso de `root` a MariaDB se realiza mediante el mecanismo `unix_socket`. Por eso se crea una cuenta adicional, llamada `adminsql`, para iniciar sesión con usuario y contraseña.

Entrar en la consola de MariaDB:

```bash
sudo mariadb
```

Dentro de la consola SQL, ejecutar:

```sql
CREATE USER 'adminsql'@'%' IDENTIFIED BY '<contraseña_de_administracion>';
GRANT ALL PRIVILEGES ON *.* TO 'adminsql'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
```

El usuario se crea con permisos para gestionar todas las bases de datos y para conceder privilegios a otras cuentas. El símbolo `%` permite que la cuenta se conecte desde cualquier dirección IP, siempre que el resto de la configuración de red lo permita.

**Importante:** se debe utilizar una contraseña robusta y no publicarla en el repositorio. Además, conceder todos los privilegios desde cualquier dirección aumenta el riesgo si el puerto queda accesible desde una red no confiable. Para un entorno de producción habría que restringir el origen de las conexiones, utilizar una contraseña robusta y conceder solo los permisos necesarios.

### 8.3. Aplicar los ajustes básicos de seguridad

MariaDB incluye un asistente que permite revisar y modificar algunas opciones de seguridad de la instalación inicial. Se ejecuta con:

```bash
sudo mariadb-secure-installation
```

Se siguen las indicaciones que aparecen en pantalla y se revisan las opciones disponibles para reforzar la configuración del servidor.

### 8.4. Integración con PHP y comprobaciones

Se instala la extensión de PHP que permite utilizar MySQLi y PDO con MariaDB. Se reinicia FPM para que cargue los módulos.

```bash
sudo apt install php8.5-mysql
sudo systemctl restart php8.5-fpm
sudo systemctl status mariadb
sudo ss -tlpn | grep 3306
php-fpm8.5 -m | grep -E 'PDO|pdo_mysql|mysqli'
mariadb --version
```

En el asistente de seguridad se revisa la eliminación de usuarios anónimos, la desactivación del acceso remoto de root y la eliminación de la base de pruebas. Las preguntas pueden variar según la versión; no se presupone que todas las respuestas sean idénticas a las de otra instalación.

---

## 9. phpMyAdmin: administrar bases de datos desde el navegador

phpMyAdmin proporciona una interfaz web para trabajar con las bases de datos de MariaDB. Desde ella se pueden consultar tablas, ejecutar sentencias SQL y gestionar los objetos de una base de datos sin utilizar únicamente la consola.

Antes de instalarlo, se guarda una lista de los módulos PHP disponibles. Así se puede comparar el resultado después de la instalación:

```bash
php -m > /home/miadmin/listadomodulos.txt
```

Se instala phpMyAdmin. Durante el proceso de configuración, se selecciona **Apache** cuando se solicite el servidor web y se confirma la opción de `dbconfig-common` si corresponde:

```bash
sudo apt install phpmyadmin -y
```

Después se genera otra lista de módulos y se comparan ambos archivos:

```bash
php -m > /home/miadmin/listadomodulos2.txt
diff /home/miadmin/listadomodulos.txt /home/miadmin/listadomodulos2.txt
```

El comando `diff` muestra las diferencias entre las dos listas, lo que permite comprobar qué módulos han cambiado o se han añadido.

Para que Apache utilice la configuración de phpMyAdmin, se crea un enlace simbólico, se habilita la configuración y se reinicia el servicio:

```bash
sudo ln -sf /etc/phpmyadmin/apache.conf /etc/apache2/conf-available/phpmyadmin.conf
sudo a2enconf phpmyadmin
sudo systemctl restart apache2
```

### 9.1. Comprobación desde el navegador

Se accede a `https://10.199.11.90/phpmyadmin` desde clase o a la IP de casa. Se utiliza una cuenta SQL autorizada. Si aparece un 404 se comprueba que la configuración de Apache se encuentre habilitada (`ls -l /etc/apache2/conf-enabled/`) y que el paquete esté instalado (`dpkg -l phpmyadmin`). Si la instalación solicita seleccionar Apache, se marca con la barra espaciadora antes de confirmar. Se revisan los módulos de PHP-FPM, no solamente los de la consola.

```bash
sudo apache2ctl configtest
sudo systemctl status apache2 php8.5-fpm
php-fpm8.5 -m
```

Se deja pendiente confirmar el resultado de la instalación y acceso en la máquina actual si aparece el error 404 observado anteriormente.

---

## 10. Documentación del código con phpDocumentor

phpDocumentor genera documentación a partir de los comentarios PHPDoc, como las descripciones de funciones, `@param` y `@return`. Permite consultar la estructura de la aplicación sin tener que recorrer todos los archivos de código.

**Pendiente de contrastar:** ninguno de los dos documentos de referencia incluye un procedimiento completo y verificable de instalación de esta herramienta. Se mantiene el apartado y su finalidad sin atribuir a la máquina una instalación o versión no comprobada.

Para finalizar la documentación del servidor se revisan las versiones y los servicios con `lsb_release -a`, `apache2 -v`, `php-fpm8.5 -v`, `mariadb --version`, `clamscan --version` y `sudo systemctl status ssh ufw apache2 php8.5-fpm mariadb clamav-freshclam`. Las salidas reales permitirán completar la información sin utilizar las versiones de otros equipos.

---

**Autora:** Yolanda Rodríguez Moreno
