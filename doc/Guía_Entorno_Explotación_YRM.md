# USEE · Entorno de explotación

**Yolanda Rodríguez Moreno**  
**IES Los Sauces · 2.º DAW · Curso 2026/2027**

En esta guía se recoge el procedimiento seguido para publicar los proyectos desarrollados durante el curso en el servidor de explotación del instituto. Se trabaja con Plesk para gestionar los sitios web y las bases de datos, con MobaXterm para transferir los archivos y con GitHub para preparar las versiones que se van a publicar.

## Índice

1. [Acceso al entorno de explotación](#1-acceso-al-entorno-de-explotación)
2. [Conexión al servidor mediante SFTP](#2-conexión-al-servidor-mediante-sftp)
3. [Publicación de los proyectos](#3-publicación-de-los-proyectos)
4. [Creación de subdominios](#4-creación-de-subdominios)
5. [Creación y configuración de bases de datos](#5-creación-y-configuración-de-bases-de-datos)
6. [Configuración del fichero .htaccess](#6-configuración-del-fichero-htaccess)
7. [Comprobaciones finales](#7-comprobaciones-finales)

## 1. Acceso al entorno de explotación

### 1.1. Panel de administración de Plesk

En primer lugar, se accede a [Plesk](https://plesk.ieslossauces.es/) con la cuenta asignada por el instituto. Desde el apartado **Sitios web y dominios** se puede consultar el dominio principal y los diferentes proyectos publicados, así como acceder a la gestión de archivos, bases de datos, configuración de PHP y registros del servidor.

Los datos que aparecen en el panel son los siguientes:

| Parámetro | Valor |
|---|---|
| Dominio principal | `yolandarodmor.ieslossauces.es` |
| Usuario del sistema | `yolandarodmor` |
| Dirección IP del alojamiento | `194.164.175.137` |
| Directorio web | `httpdocs` |

![Panel principal de Plesk](../webroot/images/a.webp)

En el dominio principal se publica el índice principal de DAW, desde el que se puede acceder a los distintos proyectos de las asignaturas.

### 1.2. Configuración de PHP

Desde el panel del proyecto se accede al apartado **PHP** para consultar la configuración del entorno de explotación. No se modifican los parámetros establecidos por el administrador del servidor.

En el caso del Tema 5 se comprueba que se utiliza PHP **8.5.13** y que se ejecuta como **Aplicación FPM**.

![Versión y modo de ejecución de PHP](../webroot/images/01.PNG)

Entre los parámetros de configuración se observa que `display_errors` está desactivado y `log_errors` está activado. Por tanto, los errores de PHP no se muestran directamente en pantalla de forma predeterminada, pero quedan registrados según la configuración del servidor.

![Configuración común de PHP](../webroot/images/02.webp)

También se consulta la configuración de PHP-FPM, que gestiona los procesos encargados de ejecutar las peticiones PHP.

![Configuración de PHP-FPM](../webroot/images/03.webp)

## 2. Conexión al servidor mediante SFTP

Para subir los proyectos desde el equipo local al servidor de explotación se utiliza MobaXterm. Se crea una nueva sesión de tipo **SFTP**, ya que permite realizar la transferencia de archivos a través de una conexión SSH.

Se introducen los siguientes datos de conexión:

| Campo | Valor |
|---|---|
| Remote host | `yolandarodmor.ieslossauces.es` |
| Username | `yolandarodmor` |
| Port | `22` |

![Creación de una sesión SFTP en MobaXterm](../webroot/images/moba0.PNG)

Una vez establecida la conexión, se accede al directorio donde se alojan los archivos de los sitios web:

```text
/var/www/vhosts/yolandarodmor.ieslossauces.es/httpdocs/
```

En este directorio se encuentra el índice principal y se crean las carpetas correspondientes a los distintos proyectos. Desde MobaXterm se pueden copiar los archivos del equipo local al servidor y comprobar que se encuentran en la ubicación correcta.

![Contenido de httpdocs en el servidor de explotación](../webroot/images/moba1.PNG)

## 3. Publicación de los proyectos

Antes de subir un proyecto al servidor de explotación se comprueba que la versión que se va a publicar funciona correctamente en el entorno de desarrollo.

### 3.1. Preparación de la versión en GitHub

Se revisan los cambios realizados y se comprueba que la rama de desarrollo y la rama `master` contienen la versión que se desea publicar. A continuación, se crea una etiqueta o *tag* sobre el commit correspondiente y se genera una *release* en GitHub.

Para identificar las distintas versiones se utiliza una numeración como `1.0.0`. En la descripción de la release se indica brevemente el contenido de la versión.

### 3.2. Subida al servidor de explotación

Se descarga la versión preparada en GitHub o se utiliza la copia local que coincide con dicha versión. Antes de transferir los archivos, se comprueba que los proyectos que necesitan una base de datos tienen activa la configuración de explotación.

Mediante MobaXterm se suben los archivos necesarios a la carpeta correspondiente dentro de `httpdocs`. Se mantiene el nombre del proyecto para que coincida con las rutas utilizadas en los enlaces. No se suben las carpetas internas `.git` ni `nbproject`, ya que no son necesarias para ejecutar la aplicación.

## 4. Creación de subdominios

Para poder acceder a un proyecto mediante su propio nombre de dominio se utiliza la opción **Añadir subdominio**, disponible en el apartado **Sitios web y dominios** de Plesk.

Como ejemplo se utiliza el proyecto `YRMDWESLoginLogoffTema5`. Se indica el nombre del subdominio y se establece como raíz del documento la carpeta del proyecto dentro de `httpdocs`:

- Nombre: `YRMDWESLoginLogoffTema5`.
- Raíz del documento: `/httpdocs/YRMDWESLoginLogoffTema5`.
- Dirección del proyecto: `https://YRMDWESLoginLogoffTema5.yolandarodmor.ieslossauces.es/`.

![Formulario de creación del subdominio](../webroot/images/d.webp)

Se comprueba que la raíz del documento coincide con la carpeta a la que se han transferido los archivos. De esta forma, al acceder al subdominio se carga el contenido del proyecto correspondiente.

## 5. Creación y configuración de bases de datos

En el entorno de explotación la base de datos y su usuario se crean desde Plesk. Por este motivo, se prepara un script SQL específico que contiene la creación de las tablas y su carga inicial, sin incluir las instrucciones de creación de la base de datos, del usuario ni de asignación de privilegios propias del entorno de desarrollo.

### 5.1. Creación de la base de datos y del usuario

Como ejemplo se utiliza la base de datos del proyecto LoginLogoff del Tema 5. Desde el apartado **Bases de datos** se selecciona **Añadir base de datos**.

Se indica el nombre de la base de datos, se selecciona el sitio web relacionado y se activa la opción de crear un usuario. Se establece una contraseña y se deja sin marcar la opción que concede acceso a todas las bases de datos de la suscripción.

| Parámetro | Valor |
|---|---|
| Base de datos | `DBYRMDWESLoginLogoffTema5` |
| Usuario | `userYRMDWESLoginLogoffTema5` |
| Servidor | `localhost:3306` |
| Gestor de bases de datos | MariaDB 12.3.3 |

![Creación de la base de datos y del usuario en Plesk](../webroot/images/f.webp)

### 5.2. Importación del script de explotación

Una vez creada la base de datos, se selecciona la opción **Importar volcado**.

![Acceso a la opción Importar volcado](../webroot/images/h.webp)

Se selecciona la opción **Cargar un volcado desde el ordenador local** y se busca el fichero SQL preparado para el entorno de explotación.

![Selección del origen del volcado](../webroot/images/g.webp)

En este caso se utiliza `CreaDBYRMDWESLoginLogoffTema5Explotacion.sql`. Al tratarse de la carga sobre una base de datos recién creada, se deja sin marcar la opción **Recrear la base de datos** y se pulsa **Importar volcado**. Si fuera necesario repetir una importación sobre una base de datos existente, se revisaría previamente su contenido para evitar perder información.

![Selección del script de explotación](../webroot/images/i.webp)

### 5.3. Consulta de la base de datos mediante phpMyAdmin

Una vez realizada la importación, se accede a **phpMyAdmin** desde el panel de la base de datos para consultar las tablas y comprobar los registros cargados. También se puede utilizar su pestaña SQL para ejecutar las consultas necesarias.

![Acceso a phpMyAdmin desde Plesk](../webroot/images/e.webp)

En el proyecto Tema 5 se sigue el mismo procedimiento utilizando la base de datos `DBYRMDWESProyectoTema5` y el fichero `creaCargaDBYRMDWESProyectoTema5Explotacion.sql`, que crea las tablas de usuarios y departamentos e inserta los datos iniciales.

### 5.4. Configuración de la conexión en PHP

En los proyectos que utilizan PDO se dispone de un fichero `configDB00.php` dentro de la carpeta `config`. En él se mantienen los datos de conexión de los distintos entornos de trabajo y se deja activa únicamente la configuración que corresponde al entorno en el que se ejecuta la aplicación.

En explotación se utiliza `localhost` como servidor de base de datos. Se indican el nombre de la base de datos, el usuario creado en Plesk y su contraseña.

Ejemplo de configuración para el proyecto Tema 5:

```php
<?php
// Configuración del entorno de explotación.
define('HOST', 'mysql:host=localhost;dbname=DBYRMDWESProyectoTema5;charset=utf8mb4');
define('DBNAME', 'DBYRMDWESProyectoTema5');
define('USER', 'userYRMDWESProyectoTema5');
define('PASS', 'CONTRASENA_CONFIGURADA_EN_PLESK');
```

Se conserva la inclusión de `configDB00.php` desde los ejercicios. De esta manera, no es necesario modificar las consultas de cada página al cambiar de entorno. La contraseña real no se incluye en la documentación ni se debe publicar en el repositorio.

## 6. Configuración del fichero .htaccess

El fichero `.htaccess` permite establecer determinadas opciones de funcionamiento de Apache para el directorio en el que se encuentra, siempre que el servidor permita dichas directivas.

### 6.1. Página de inicio y control de errores

Se utiliza `DirectoryIndex` para indicar qué archivo se abre al acceder a la carpeta de un proyecto. Mediante `Options -Indexes` se evita que se muestre el listado de archivos de un directorio que no dispone de una página de inicio.

También se pueden establecer las páginas personalizadas que se muestran cuando se produce un error 403 o 404.

Ejemplo para un proyecto al que se accede mediante su propio subdominio, cuya raíz contiene la carpeta `error`:

```apache
DirectoryIndex indexProyectoTema5.php
Options -Indexes
ErrorDocument 403 /error/403.html
ErrorDocument 404 /error/404.html
```

Las rutas de `ErrorDocument` se establecen con respecto a la raíz del sitio web que atiende la petición. Si se accede al proyecto como una carpeta del dominio principal, puede ser necesario incluir el nombre del proyecto en la ruta. Se comprueba cada caso antes de dar por válida la configuración.

### 6.2. Incidencia en la autenticación HTTP del Tema 5

#### Identificación del problema

Al publicar los ejercicios 1 y 2 del Tema 5 en explotación, se observa que el navegador muestra la ventana de identificación una y otra vez, incluso cuando se introducen correctamente el usuario y la contraseña.

En ambos ejercicios se utiliza la autenticación HTTP básica. A diferencia del proyecto LoginLogoff, no se dispone de un formulario propio de inicio de sesión, sino que se utiliza la ventana de identificación del navegador.

El funcionamiento habitual es el siguiente:

1. Al acceder al ejercicio, se comprueba si se han recibido las credenciales del usuario.
2. Si no se han recibido, se utiliza `header('WWW-Authenticate: Basic realm="Proyecto Tema 5"')` junto con el código HTTP 401 para solicitar la identificación.
3. El navegador muestra la ventana en la que se introducen el usuario y la contraseña. Al aceptar, realiza una nueva petición al servidor incluyendo los datos de identificación en una cabecera llamada `Authorization`.
4. PHP recoge estos datos mediante `$_SERVER['PHP_AUTH_USER']` y `$_SERVER['PHP_AUTH_PW']` y comprueba si son correctos.

En el ejercicio 1 se realiza la comprobación mediante constantes, mientras que en el ejercicio 2 se utiliza una consulta a la base de datos mediante PDO. Como el problema se produce en ambos ejercicios, se considera poco probable que su origen sea la conexión con MariaDB. Además, en el ejercicio 2 la comprobación de la existencia de las credenciales se realiza antes de conectar con la base de datos.

#### Causa de la incidencia

Al consultar la configuración de PHP en Plesk, se comprueba que en explotación se utiliza PHP 8.5.13 como aplicación FPM, tal como se muestra en el apartado 1.2 de esta guía.

PHP-FPM se encarga de ejecutar el código PHP, mientras que Apache recibe las peticiones del navegador. Si Apache no transmite la cabecera `Authorization` a PHP-FPM a través de FastCGI, PHP no dispone de los datos necesarios para identificar al usuario.

En ese caso, aunque se hayan escrito correctamente las credenciales, las variables `PHP_AUTH_USER` y `PHP_AUTH_PW` no están disponibles. El programa interpreta que el usuario todavía no se ha identificado y vuelve a enviar el código 401 junto con la solicitud de autenticación. Por este motivo, la ventana vuelve a aparecer continuamente.

Esta es la causa identificada en la documentación de la práctica y es compatible con el comportamiento observado. Se deberá confirmar aplicando la corrección y comprobando el resultado.

#### Solución mediante el fichero .htaccess

Para solucionar la incidencia se añade la siguiente directiva al fichero `.htaccess` situado en la raíz de `YRMDWESProyectoTema5`, a la misma altura que `indexProyectoTema5.php`. Se conserva el resto de las directivas que ya contiene el fichero.

```apache
# Se transmite la cabecera Authorization a PHP para que pueda
# recuperar las credenciales enviadas por el navegador.
SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1
```

Se utiliza `SetEnvIf` para establecer una variable de entorno a partir de una condición relacionada con la petición recibida. En este caso:

- `Authorization` es la cabecera en la que el navegador envía los datos de identificación.
- `"(.*)"` es una expresión regular que captura el contenido de dicha cabecera.
- `HTTP_AUTHORIZATION=$1` guarda el contenido capturado en la variable de entorno `HTTP_AUTHORIZATION`. El símbolo `$1` hace referencia al contenido recogido entre los paréntesis de la expresión anterior.

De esta manera, se facilita que la cabecera llegue a PHP a través de FastCGI y que PHP pueda obtener el usuario y la contraseña en las variables que ya utilizan los ejercicios. No se asignan credenciales nuevas ni se omite la comprobación de la contraseña: únicamente se permite que los datos enviados por el navegador lleguen al programa encargado de comprobarlos.

La modificación se realiza en el fichero del propio proyecto, sin necesidad de cambiar la configuración general de Plesk ni las consultas de la base de datos, siempre que Apache permita esta directiva y procese el fichero `.htaccess`.

#### Comprobación de la solución

Una vez publicada la modificación, se accede mediante HTTPS a los ejercicios 1 y 2 y se introducen las credenciales correspondientes. Se comprueba que la ventana no vuelve a aparecer cuando los datos son correctos y que se rechaza el acceso cuando no lo son. En el ejercicio 2 se comprueba también que se muestran los datos del usuario recuperados de la base de datos.

Se utiliza HTTPS porque la autenticación HTTP básica no cifra por sí misma las credenciales; la conexión segura protege su transmisión.

**Estado:** pendiente de aplicar la modificación y comprobar el funcionamiento de ambos ejercicios en explotación. No se considera resuelta la incidencia hasta realizar estas comprobaciones.

## 7. Comprobaciones finales

Después de publicar un proyecto se realizan las comprobaciones necesarias para verificar que funciona en el entorno de explotación.

| Comprobación | Resultado esperado |
|---|---|
| Acceso al dominio principal | Se muestra el índice principal. |
| Acceso al subdominio | Se carga la página de inicio del proyecto correspondiente. |
| Páginas de error | Se muestran las páginas personalizadas cuando corresponde. |
| Conexión a la base de datos | Se pueden consultar los datos cargados. |
| Ejercicios de autenticación HTTP | Se permite el acceso cuando las credenciales son correctas. Pendiente de verificar tras la corrección. |
| LoginLogoff | Se puede iniciar y cerrar sesión correctamente. |

En caso de que se produzca algún error, se consultan los registros disponibles en Plesk y se revisan las rutas, los archivos de configuración y las directivas del `.htaccess`, sin modificar los parámetros generales del servidor.

---

**Autora:** Yolanda Rodríguez Moreno · IES Los Sauces · DAW2 (2026/2027)
