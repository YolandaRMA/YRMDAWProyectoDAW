# Guía de Git y GitHub

*Control de versiones e integración con los entornos de desarrollo*

**Autora:** Yolanda Rodríguez Moreno · IES Los Sauces · DAW2 · Curso 2026-27

---

## Índice

- [1. Introducción a Git y GitHub](#1-introducción-a-git-y-github)
  - [1.1. Áreas de trabajo de Git](#11-áreas-de-trabajo-de-git)
  - [1.2. Estados de los archivos](#12-estados-de-los-archivos)
- [2. Instalación y configuración de Git](#2-instalación-y-configuración-de-git)
  - [2.1. Instalación y comprobación](#21-instalación-y-comprobación)
  - [2.2. Configurar la identidad](#22-configurar-la-identidad)
- [3. Autenticación de Git con GitHub](#3-autenticación-de-git-con-github)
  - [3.1. Generación de claves SSH](#31-generación-de-claves-ssh)
  - [3.2. Activación del agente SSH](#32-activación-del-agente-ssh)
  - [3.3. Registrar la clave pública en GitHub](#33-registrar-la-clave-pública-en-github)
  - [3.4. Comprobar la conexión SSH](#34-comprobar-la-conexión-ssh)
  - [3.5. Autenticación mediante HTTPS y token](#35-autenticación-mediante-https-y-token)
- [4. Creación, clonación y conexión de repositorios](#4-creación-clonación-y-conexión-de-repositorios)
  - [4.1. Clonar un repositorio existente](#41-clonar-un-repositorio-existente)
  - [4.2. Publicar un proyecto local en GitHub](#42-publicar-un-proyecto-local-en-github)
- [5. Integración de Git con Visual Studio Code](#5-integración-de-git-con-visual-studio-code)
  - [5.1. Comprobar Git desde el editor](#51-comprobar-git-desde-el-editor)
  - [5.2. Clonar un proyecto desde GitHub](#52-clonar-un-proyecto-desde-github)
  - [5.3. Control de cambios desde el editor](#53-control-de-cambios-desde-el-editor)
- [6. Consultar el estado de un proyecto desde Windows](#6-consultar-el-estado-de-un-proyecto-desde-windows)
- [7. Integración de Git con NetBeans](#7-integración-de-git-con-netbeans)
  - [7.1. Crear un proyecto PHP](#71-crear-un-proyecto-php)
  - [7.2. Crear el archivo README.md](#72-crear-el-archivo-readmemd)
  - [7.3. Instalar el complemento de Markdown](#73-instalar-el-complemento-de-markdown)
  - [7.4. Confirmar y publicar cambios desde NetBeans](#74-confirmar-y-publicar-cambios-desde-netbeans)
- [8. Ramas de trabajo](#8-ramas-de-trabajo)
- [9. Fusión de ramas (Merge)](#9-fusión-de-ramas-merge)
  - [9.1. Integrar una rama en master](#91-integrar-una-rama-en-master)
  - [9.2. Modos de fusión en NetBeans](#92-modos-de-fusión-en-netbeans)
  - [9.3. Resolver conflictos](#93-resolver-conflictos)
  - [9.4. Actualizar las ramas de desarrollo tras la fusión](#94-actualizar-las-ramas-de-desarrollo-tras-la-fusión)
- [10. Tags, Releases y publicación en explotación](#10-tags-releases-y-publicación-en-explotación)
  - [10.1. Etiquetar una versión estable](#101-etiquetar-una-versión-estable)
  - [10.2. Crear una Release en GitHub](#102-crear-una-release-en-github)
  - [10.3. Despliegue utilizando Plesk](#103-despliegue-utilizando-plesk)
- [11. Archivo .gitignore y buenas prácticas](#11-archivo-gitignore-y-buenas-prácticas)
- [12. Tabla resumen de comandos de Git](#12-tabla-resumen-de-comandos-de-git)
- [13. Referencias y observaciones](#13-referencias-y-observaciones)

---

## 1. Introducción a Git y GitHub

Git es un sistema de control de versiones distribuido que permite conservar el historial de un proyecto. Cada vez que se confirma un conjunto de cambios, se crea una versión identificable a la que se puede volver o con la que se pueden comparar versiones posteriores. No es necesario disponer de conexión a Internet para realizar commits locales.

GitHub es una plataforma que permite alojar repositorios Git en un servidor remoto, compartir proyectos y trabajar de manera colaborativa. Git y GitHub no son lo mismo: Git gestiona las versiones y GitHub permite alojarlas y compartirlas.

### 1.1. Áreas de trabajo de Git

| Área | Significado | Cómo se utiliza |
|---|---|---|
| Working Directory (directorio de trabajo) | Archivos del proyecto que se están editando. | Se modifican desde NetBeans, VS Code u otro editor. |
| Staging Area (área de preparación o índice) | Contenido seleccionado para el siguiente commit. | Se prepara mediante `git add`. |
| Local Repository (repositorio local) | Historial de commits guardado en el equipo, normalmente dentro de `.git`. | Se incorpora una versión mediante `git commit`. |
| Remote Repository (repositorio remoto) | Repositorio alojado en otro equipo, por ejemplo, en GitHub. | Se publican commits mediante `git push` y se recuperan mediante `git fetch` o `git pull`. |

El área de preparación permite seleccionar los cambios que se quieren incluir en cada commit sin tener que confirmar todos los archivos modificados.

```text
Directorio de trabajo
        │ git add
        ▼
Área de preparación (staging)
        │ git commit
        ▼
Repositorio local
        │ git push
        ▼
Repositorio remoto (GitHub)
```

En sentido contrario, `git fetch` actualiza las referencias remotas que se guardan en el repositorio local, sin integrar los cambios en la rama activa. `git pull` descarga e integra los cambios en la rama actual según su configuración.

### 1.2. Estados de los archivos

- **Untracked:** archivo nuevo que Git todavía no tiene registrado.
- **Unmodified:** archivo registrado que no ha cambiado respecto a la versión confirmada.
- **Modified:** archivo registrado cuyo contenido ha cambiado.
- **Staged:** versión del archivo preparada para el siguiente commit.

Un mismo archivo puede contener cambios preparados y otros cambios posteriores todavía sin preparar. Se utiliza `git status` para comprobarlos.

## 2. Instalación y configuración de Git

### 2.1. Instalación y comprobación

Se descarga Git desde [su página oficial](https://git-scm.com/downloads) y se instala en el equipo. En Windows, la instalación de Git for Windows proporciona también Git Bash, una consola que permite utilizar comandos propios de Bash.

Se abre una terminal y se comprueba que Git está disponible:

```bash
git --version
```

En la captura se observa la versión instalada en el momento de realizar la práctica: `2.56.0.windows.1`.

### 2.2. Configurar la identidad

Antes de realizar commits, se establece el nombre y el correo electrónico que se asociarán a ellos. Estos datos identifican al autor del commit; no sirven por sí solos para autenticarse en GitHub.

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tuemail@example.com"
git config --list
```

![Comprobación de Git y configuración de la identidad](imagesGit/Imagen1.png)

- `--global` aplica los valores a los repositorios del usuario del sistema. Si se omite dentro de un repositorio, se puede establecer una configuración específica para ese proyecto.
- `user.name` identifica al autor y `user.email` establece el correo asociado a los commits.
- `--list` muestra la configuración disponible.

## 3. Autenticación de Git con GitHub

Para realizar operaciones que requieren permisos sobre el repositorio remoto se necesita una forma de autenticación. Se puede utilizar HTTPS mediante un gestor de credenciales o un token de acceso personal, o SSH mediante un par de claves.

### 3.1. Generación de claves SSH

SSH permite establecer una conexión autenticada mediante una clave privada, que se conserva en el equipo, y una clave pública, que se registra en GitHub.

```bash
ssh-keygen -t ed25519 -C "tuemail@example.com"
```

`-t ed25519` indica el tipo de clave y `-C` añade un comentario para identificarla. Se solicita la ruta de almacenamiento y, opcionalmente, una frase de contraseña para proteger la clave privada. Si ya existe una clave en la ruta indicada, no se debe sobrescribir sin comprobar antes para qué se utiliza.

![Generación de las claves SSH](imagesGit/Imagen2.png)

Por defecto se generan dos archivos en el directorio `.ssh` del usuario:

- `id_ed25519`: clave privada. No se comparte, publica ni sube al repositorio.
- `id_ed25519.pub`: clave pública. Es la que se añade a GitHub.

### 3.2. Activación del agente SSH

El agente SSH mantiene las claves disponibles para que puedan utilizarse durante la sesión. En la práctica se intentó iniciar desde CMD, pero `eval` y la sustitución de comandos `$(...)` pertenecen a Bash, por lo que no se reconocen de esa forma en CMD. El intento de añadir la clave también falla al no estar disponible el agente.

![Error al ejecutar instrucciones de Bash desde CMD](imagesGit/Imagen3.png)

Se abre Git Bash y se ejecutan los comandos con la sintaxis correcta:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

`ssh-agent -s` genera las instrucciones para establecer las variables del agente. `eval` las ejecuta en la sesión actual. `ssh-add` incorpora la clave privada al agente; `~` representa el directorio personal del usuario.

```bash
cat ~/.ssh/id_ed25519.pub
```

![Inicio del agente, incorporación de la clave y consulta de la clave pública](imagesGit/Imagen4.png)

Se copia la línea completa de la clave pública, desde `ssh-ed25519` hasta el comentario final, sin añadir saltos de línea ni copiar la clave privada.

![Contenido de la clave pública](imagesGit/Imagen5.png)

### 3.3. Registrar la clave pública en GitHub

Se accede a GitHub con la cuenta personal. Desde el menú del perfil se selecciona **Settings**.

![Acceso a Settings](imagesGit/Imagen6.png)

En el menú lateral se accede a **SSH and GPG keys**.

![Apartado SSH and GPG keys](imagesGit/Imagen7.png)

Se pulsa **New SSH key** para registrar una nueva clave.

![Creación de una clave SSH en GitHub](imagesGit/Imagen8.png)

Se asigna un título que permita identificar el equipo desde el que se va a trabajar, por ejemplo, `clave mi-home`. Se selecciona **Authentication Key**, se pega la clave pública y se pulsa **Add SSH key**.

![Formulario de alta de la clave](imagesGit/Imagen9.png)

GitHub puede solicitar que se confirme la identidad antes de completar la operación.

![Confirmación de acceso](imagesGit/Imagen10.png)

Una vez guardada, se muestra un mensaje indicando que la clave se ha añadido correctamente.

![Confirmación del registro de la clave](imagesGit/Imagen11.png)

### 3.4. Comprobar la conexión SSH

Desde Git Bash se ejecuta:

```bash
ssh -T git@github.com
```

La opción `-T` deshabilita la asignación de una terminal remota. La primera vez puede aparecer un aviso de autenticidad del servidor. Antes de responder `yes`, se compara la huella digital mostrada con las [huellas oficiales de GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints).

![Comprobación de la autenticación SSH](imagesGit/Imagen12.png)

El mensaje `You've successfully authenticated, but GitHub does not provide shell access` indica que la autenticación ha sido correcta. GitHub permite utilizar Git mediante SSH, pero no ofrece una consola de administración del servidor a través de esta conexión.

### 3.5. Autenticación mediante HTTPS y token

Como alternativa a SSH, se puede utilizar la URL HTTPS del repositorio. Para las operaciones Git que necesitan autenticación no se utiliza la contraseña normal de la cuenta de GitHub. Se puede recurrir a Git Credential Manager o a un token de acceso personal (PAT).

Para generar un token, se accede a Settings → Developer settings → Personal access tokens. Se selecciona el tipo de token, los repositorios y permisos necesarios y una fecha de caducidad. Cuando un cliente solicite usuario y contraseña para Git por HTTPS, se utiliza el nombre de usuario y el token en el campo de contraseña, si el cliente admite este método.

El token se trata como una contraseña: no se incluye en el código, en la URL del remoto, en capturas ni en documentación pública. En equipos compartidos se revisan las credenciales guardadas al terminar. Es recomendable activar la autenticación de dos factores en GitHub.

## 4. Creación, clonación y conexión de repositorios

### 4.1. Clonar un repositorio existente

Clonar consiste en obtener una copia local de un repositorio existente, incluidos sus archivos y su historial Git. Se selecciona la URL desde el botón **Code** de GitHub y se ejecuta uno de los siguientes comandos desde la carpeta que contendrá el proyecto:

```bash
# Mediante HTTPS
git clone https://github.com/usuario/repositorio.git

# Mediante SSH
git clone git@github.com:usuario/repositorio.git
```

No se ejecutan las dos alternativas para el mismo proyecto. Se elige una según el método de autenticación configurado. Git crea la carpeta del repositorio, configura normalmente el remoto `origin` y activa la rama predeterminada.

### 4.2. Publicar un proyecto local en GitHub

Si el proyecto ya existe en el ordenador, se crea primero un repositorio vacío en GitHub (sin README inicial ni otros archivos si se quiere evitar un historial independiente). Desde la raíz del proyecto local se ejecuta:

```bash
git init
git add .
git commit -m "Primer commit"
git branch -M master
git remote add origin https://github.com/usuario/repositorio.git
git push -u origin master
```

- `git init` inicializa el control de versiones local.
- `git add .` prepara los cambios de la carpeta actual y sus subcarpetas, excepto los archivos ignorados que no estén ya registrados.
- `git commit -m` confirma los cambios preparados con un mensaje descriptivo.
- `git branch -M master` establece el nombre de la rama principal como `master` en este ejemplo de clase. Si el proyecto utiliza `main`, se adapta el nombre; no se renombra una rama existente sin necesidad.
- `git remote add origin` vincula el repositorio remoto con el nombre `origin`. Si ya existe, se comprueba su URL antes de modificarlo.
- `git push -u origin master` publica la rama y establece su seguimiento remoto.

Se comprueba la vinculación mediante `git remote -v` y `git branch -vv`. Si el repositorio remoto ya contiene commits, se revisa su historial antes de intentar publicar; no se fuerza la subida para resolver una discrepancia sin analizarla.

## 5. Integración de Git con Visual Studio Code

### 5.1. Comprobar Git desde el editor

Se abre Visual Studio Code y se accede a **Terminal → New Terminal**. Se ejecuta `git --version` para comprobar que el editor puede utilizar la instalación de Git.

![Comprobación de Git desde la terminal de VS Code](imagesGit/Imagen13.png)

### 5.2. Clonar un proyecto desde GitHub

Se entra en el repositorio correspondiente en GitHub, se pulsa **Code** y se copia la URL HTTPS o SSH.

![Obtención de la URL del repositorio](imagesGit/Imagen14.png)

En Visual Studio Code se abre la paleta de comandos con `Ctrl + Shift + P`, se escribe `Git: Clone`, se pega la URL y se selecciona la carpeta de destino. Una vez finalizada la clonación, se abre el proyecto.

### 5.3. Control de cambios desde el editor

Desde **Source Control** se consultan los archivos modificados. Se pulsa `+` junto a los cambios que se quieren preparar (Stage), se escribe un mensaje y se realiza el commit. Después se publica mediante Push. Si existen cambios en remoto, se recuperan mediante Pull tras comprobar el estado local.

Si el proyecto todavía no utiliza Git, se puede inicializar desde el editor o mediante `git init` y vincularlo a GitHub siguiendo el apartado anterior.

## 6. Consultar el estado de un proyecto desde Windows

Se localiza la carpeta raíz del proyecto desde el Explorador de archivos.

![Localización de la carpeta desde el Explorador](imagesGit/Imagen15.png)

Se selecciona la barra de direcciones con `Ctrl + L`, se escribe `cmd` y se pulsa Enter.

![Apertura de CMD desde la barra de direcciones](imagesGit/Imagen16.png)

Se abre una consola de comandos. Se comprueba que se encuentra en la carpeta del proyecto antes de ejecutar las operaciones Git. También se puede abrir Git Bash desde esa carpeta.

![Consola CMD de Windows](imagesGit/Imagen17.png)

Para revisar el repositorio se utilizan los siguientes comandos:

```bash
git status
git status --short
git status -sb
git branch
git branch -a
git remote -v
git ls-files
git log --oneline --graph --all
```

Estos comandos permiten consultar cambios pendientes, ramas, archivos registrados e historial, sin modificar los archivos de trabajo. `git fetch origin` también resulta útil para actualizar la información de las ramas remotas: modifica referencias locales de seguimiento, pero no integra los cambios ni altera los archivos del proyecto.

## 7. Integración de Git con NetBeans

### 7.1. Crear un proyecto PHP

En la práctica de clase se crea un proyecto llamado `YRMDAWPROYECTO1`. Desde **File → New Project** se selecciona la categoría PHP y el tipo **PHP Application**. Se indica el nombre del proyecto y la ubicación correspondiente, y se completa el asistente.

![Creación del proyecto PHP en NetBeans](imagesGit/Imagen18.png)

Para inicializar Git en el proyecto se utiliza el menú Git del IDE (por ejemplo, Team → Git → Initialize Repository) o se ejecuta `git init` desde la carpeta raíz. Los nombres exactos de las opciones pueden variar según la versión del IDE y el estado del repositorio.

### 7.2. Crear el archivo README.md

Se crea un fichero Markdown en la raíz del proyecto, normalmente llamado `README.md`. Este archivo sirve para presentar el proyecto, explicar su finalidad, indicar los requisitos y documentar su uso.

![Creación de un fichero Markdown](imagesGit/Imagen19.png)

### 7.3. Instalar el complemento de Markdown

Si se necesita la vista previa de Markdown y no está disponible en NetBeans, se consulta el [catálogo de complementos](https://plugins.netbeans.apache.org/catalogue/?id=93) y se selecciona una versión compatible con el IDE instalado.

![Consulta de versiones compatibles del complemento Markdown](imagesGit/Imagen20.png)

Se descarga el complemento y, desde **Tools → Plugins → Downloaded**, se pulsa **Add Plugins**, se selecciona el archivo descargado (`.nbm`) y se completa la instalación. Si se solicita, se reinicia el IDE.

![Instalación del complemento desde NetBeans](imagesGit/Imagen21.png)

### 7.4. Confirmar y publicar cambios desde NetBeans

Se revisan los archivos modificados desde las opciones Git del proyecto. Se selecciona **Commit**, se comprueba qué archivos se van a confirmar y se escribe un mensaje que describa el cambio. El commit queda en el repositorio local. Para enviarlo a GitHub se utiliza **Remote → Push** y se selecciona el remoto y la rama correspondiente.

## 8. Ramas de trabajo

Una rama es una referencia a un commit que permite continuar el desarrollo de forma independiente. En la organización utilizada en clase se conserva `master` como rama principal y se emplean ramas como `developerXX` para desarrollar y probar cambios. `XX` representa el identificador que corresponda a la práctica.

```bash
git switch master
git pull --ff-only origin master
git switch -c developerXX
```

Se crea la rama desde una versión actualizada de `master`. `git switch -c` crea la nueva rama y la activa. Si la rama ya existe, se utiliza `git switch developerXX` sin `-c`.

Después de realizar modificaciones y pruebas:

```bash
git status
git add .
git commit -m "Descripción de los cambios"
git push -u origin developerXX
```

Se comprueban las ramas con `git branch -a`. El asterisco identifica la rama activa; `remotes/origin/...` representa las referencias locales de seguimiento de las ramas remotas.

## 9. Fusión de ramas (Merge)

### 9.1. Integrar una rama en master

Para incorporar los cambios de una rama de desarrollo se activa primero la rama que debe recibirlos. Este orden es importante: si se activa la rama equivocada, la fusión se realiza en una dirección distinta a la deseada.

```bash
git status
git switch master
git pull --ff-only origin master
git merge developerXX
git push origin master
```

Antes de cambiar de rama se comprueba que no hay cambios pendientes que se puedan perder o mezclar. Si `pull --ff-only` no puede avanzar por existir historias divergentes, se analiza el historial antes de continuar.

### 9.2. Modos de fusión en NetBeans

Desde las opciones de ramas de Git en NetBeans se selecciona **Merge Revision** (o la opción equivalente), con `master` como rama activa, y se elige la rama que se quiere incorporar. El IDE permite seleccionar el comportamiento de Fast-Forward.

![Opciones de Fast-Forward en NetBeans](imagesGit/Imagen22.png)

| Opción | Comportamiento | ¿Cuándo se utiliza? |
|---|---|---|
| Fast-forward if possible (`--ff`) | Si la rama destino es antecesora de la otra, se adelanta su referencia sin crear un commit de fusión. Si ambas ramas han divergido, se realiza una fusión normal. | Uso general. |
| Fast-forward only (`--ff-only`) | Solo permite avanzar sin crear un commit de fusión. Si las ramas han divergido, cancela la operación. | Cuando se quiere mantener una historia lineal. |
| Always create commit (`--no-ff`) | Crea un commit de fusión incluso cuando sería posible un fast-forward, salvo que la rama ya esté integrada. | Cuando se quiere conservar explícitamente el momento en que se incorpora una rama. |

Ejemplo de fast-forward:

```text
Antes:  A ── B (master) ── C ── D (developerXX)
Después: A ── B ── C ── D (master, developerXX)
```

Ejemplo de fusión con un commit de merge:

```text
           C ── D (developerXX)
          /      \
A ── B ── E ───── M (master)
```

`M` reúne las dos líneas de desarrollo. No se debe confundir un merge con un reset: la fusión integra historiales, mientras que el reset puede desplazar la referencia de una rama y descartar cambios dependiendo de sus opciones.

### 9.3. Resolver conflictos

Un conflicto puede producirse cuando Git no puede combinar automáticamente los cambios, por ejemplo, si se modifica una misma zona de un fichero de dos formas incompatibles. Se consulta `git status` y se revisan las diferencias en el editor. Se conserva el contenido correcto o se combinan ambas versiones, se eliminan los marcadores de conflicto y se prueba el resultado.

```bash
git add nombreArchivo
git commit
```

Si todavía hay una fusión en curso y se decide cancelarla, se puede utilizar `git merge --abort`. Antes de iniciar una fusión conviene tener el directorio de trabajo limpio.

### 9.4. Actualizar las ramas de desarrollo tras la fusión

Después de publicar `master`, se puede incorporar su contenido en la rama de desarrollo si se va a seguir utilizando:

```bash
git fetch origin
git switch developerXX
git merge --ff-only origin/master
git push origin developerXX
```

Esto permite igualar ambas referencias cuando la rama de desarrollo es antecesora de `origin/master`. Si no es posible, se revisan los commits que existen únicamente en cada rama. No se utiliza `reset --hard` ni un push forzado de forma automática, ya que pueden descartarse cambios o reescribirse historiales compartidos.

## 10. Tags, Releases y publicación en explotación

### 10.1. Etiquetar una versión estable

Un tag identifica un commit concreto, normalmente el que corresponde a una versión del proyecto. No se desplaza automáticamente cuando se realizan nuevos commits.

Después de integrar los cambios y comprobar el funcionamiento, se selecciona el commit estable de `master` y se crea una etiqueta anotada:

```bash
git switch master
git pull --ff-only origin master
git tag -a v1.0.0 -m "Primera versión estable"
git push origin v1.0.0
```

`-a` crea una etiqueta anotada y `-m` añade una descripción. Se comprueba mediante `git tag` y `git show v1.0.0`. Se adapta el nombre a la convención del proyecto y se evita reutilizar etiquetas publicadas para versiones diferentes.

Desde NetBeans se puede utilizar la opción **Create Tag** y publicar después la etiqueta mediante las opciones Git de push, comprobando que se selecciona el tag correspondiente.

### 10.2. Crear una Release en GitHub

Una release es una publicación asociada a un tag que permite presentar una versión, incorporar notas y facilitar la descarga de los archivos.

Desde el repositorio de GitHub se accede a **Releases → Draft a new release** (o la opción de crear una nueva release). Se selecciona el tag publicado, se escribe un título y una descripción de los cambios, y se publica la versión.

GitHub proporciona archivos de código fuente asociados al tag. Se descarga el ZIP de la versión elegida y se descomprime antes de trasladar la aplicación al servidor.

### 10.3. Despliegue utilizando Plesk

En las prácticas se diferencia el entorno de desarrollo, en el que se realizan y prueban los cambios, del entorno de explotación, en el que se publican las versiones estables.

Se descarga la release desde GitHub, se revisa la configuración de la aplicación para explotación y se transfieren los archivos necesarios por SFTP mediante MobaXterm a la carpeta web correspondiente del alojamiento. Desde Plesk se gestionan los subdominios y las bases de datos cuando es necesario. Se evita publicar contraseñas, archivos privados, metadatos de desarrollo innecesarios o el directorio `.git`.

Finalmente se comprueba el funcionamiento desde el navegador. Un push a GitHub no publica automáticamente los cambios en Plesk salvo que se haya configurado expresamente un mecanismo de despliegue automático.

## 11. Archivo .gitignore y buenas prácticas

El archivo `.gitignore` se crea en la raíz del repositorio y permite definir patrones de archivos que Git no debe incorporar cuando todavía no están registrados.

```gitignore
/nbproject/private/
/node_modules/
/.env
*.log
```

Este contenido es un ejemplo: se adapta a cada proyecto. No se excluyen archivos necesarios para la aplicación sin comprobarlo. Si un archivo ya está registrado, añadirlo a `.gitignore` no deja de rastrearlo automáticamente; se debe revisar su retirada del índice. Si se ha publicado una contraseña o token, se revoca o cambia, ya que puede seguir presente en el historial.

Se recomienda comprobar la rama activa antes de trabajar, realizar commits pequeños con mensajes claros, consultar el estado antes de un pull o merge, sincronizar con el remoto regularmente y verificar las versiones antes del despliegue. En equipos compartidos se revisan las sesiones y las credenciales guardadas.

## 12. Tabla resumen de comandos de Git

| Comando | Significado y utilidad |
|---|---|
| `git --version` | Muestra la versión instalada de Git. |
| `git config --global user.name "Nombre"` | Establece el nombre del autor de los commits. |
| `git config --global user.email "correo"` | Establece el correo asociado a los commits. |
| `git config --list` | Consulta la configuración de Git. |
| `git init` | Inicializa un repositorio local. |
| `git clone URL` | Clona un repositorio existente. |
| `git status` | Consulta la rama activa y los cambios pendientes. |
| `git status --short` | Muestra el estado abreviado de los archivos. |
| `git status -sb` | Muestra el estado abreviado y la información de la rama. |
| `git add archivo` | Prepara los cambios de un archivo para el commit. |
| `git add .` | Prepara los cambios de la carpeta actual y sus subcarpetas. |
| `git diff` | Muestra los cambios no preparados de archivos registrados. |
| `git diff --staged` | Muestra los cambios preparados para el siguiente commit. |
| `git commit -m "Mensaje"` | Confirma los cambios preparados. |
| `git log --oneline` | Muestra el historial de commits de forma resumida. |
| `git log --oneline --graph --all` | Representa el historial y las ramas de forma gráfica en texto. |
| `git show commit` | Muestra información y cambios de un commit. |
| `git ls-files` | Lista los archivos registrados en el índice de Git. |
| `git remote -v` | Muestra los remotos configurados y sus URLs. |
| `git remote add origin URL` | Añade un remoto con el nombre origin. |
| `git remote set-url origin URL` | Cambia la URL del remoto origin. |
| `git fetch origin` | Actualiza referencias remotas sin integrar cambios en la rama activa. |
| `git pull` | Descarga e integra cambios del remoto configurado. |
| `git pull --ff-only` | Descarga e integra únicamente mediante fast-forward. |
| `git push` | Publica los commits según la configuración de seguimiento. |
| `git push -u origin rama` | Publica una rama y establece el seguimiento remoto. |
| `git branch` | Lista las ramas locales. |
| `git branch -a` | Lista ramas locales y referencias de seguimiento remoto. |
| `git branch -vv` | Muestra ramas, commits y seguimiento remoto. |
| `git branch nombre` | Crea una rama sin activarla. |
| `git switch rama` | Cambia de rama. |
| `git switch -c rama` | Crea y activa una rama nueva. |
| `git checkout -b rama` | Alternativa tradicional para crear y activar una rama. |
| `git merge rama` | Integra otra rama en la rama activa. |
| `git merge --ff-only rama` | Integra exclusivamente mediante fast-forward. |
| `git merge --no-ff rama` | Fuerza un commit de fusión cuando hay cambios que integrar. |
| `git merge --abort` | Intenta cancelar una fusión en curso. |
| `git branch -d rama` | Elimina una rama local si está integrada según las comprobaciones de Git. |
| `git tag` | Lista las etiquetas. |
| `git tag -a v1.0.0 -m "Mensaje"` | Crea una etiqueta anotada. |
| `git push origin v1.0.0` | Publica la etiqueta indicada. |
| `git restore --staged archivo` | Retira un cambio del área de preparación sin alterar su copia de trabajo. |
| `git restore archivo` | Restaura la copia de trabajo desde el índice; puede descartar cambios no preparados. |
| `git revert commit` | Crea un nuevo commit que revierte los cambios de otro. |
| `git stash` | Guarda temporalmente cambios locales registrados sin confirmarlos. |
| `git stash pop` | Intenta recuperar los cambios guardados temporalmente. |

## 13. Referencias y observaciones

Se toma como punto de partida la documentación de las prácticas `git-github.docx` y `fusion_ramas_netBeans.docx`, con las capturas correspondientes. Se amplían los conceptos de áreas de Git, autenticación HTTPS, ramas, conflictos, tags, releases y comandos de consulta para facilitar el estudio. Las instrucciones ampliadas son procedimientos de referencia; las capturas no demuestran que se haya ejecutado cada uno de ellos.

- [Documentación de Git](https://git-scm.com/docs)
- [Documentación de GitHub](https://docs.github.com/es)
- [Control de versiones en Visual Studio Code](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [Apache NetBeans](https://netbeans.apache.org/)

