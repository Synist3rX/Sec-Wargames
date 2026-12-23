# 🏴‍☠️ OverTheWire — Bandit (Writeup)

**Bandit** es el wargame introductorio de **OverTheWire**, diseñado para principiantes que buscan dominar los fundamentos de la línea de comandos de Linux necesarios antes de abordar retos más avanzados.

# OverTheWire: Bandit — Índice y Resumen de Técnicas

## Navegación rápida por niveles

* [Nivel 0 → 1](#bandit-nivel-0--1) | [Nivel 1 → 2](#bandit-nivel-1--2) | [Nivel 2 → 3](#bandit-nivel-2--3) | [Nivel 3 → 4](#bandit-nivel-3--4) | [Nivel 4 → 5](#bandit-nivel-4--5)
* [Nivel 5 → 6](#bandit-nivel-5--6) | [Nivel 6 → 7](#bandit-nivel-6--7) | [Nivel 7 → 8](#bandit-nivel-7--8) | [Nivel 8 → 9](#bandit-nivel-8--9) | [Nivel 9 → 10](#bandit-nivel-9--10)
* [Nivel 10 → 11](#bandit-nivel-10--11) | [Nivel 11 → 12](#bandit-nivel-11--12) | [Nivel 12 → 13](#bandit-nivel-12--13) | [Nivel 13 → 14](#bandit-nivel-13--14) | [Nivel 14 → 15](#bandit-nivel-14--15)
* [Nivel 15 → 16](#bandit-nivel-15--16) | [Nivel 16 → 17](#bandit-nivel-16--17) | [Nivel 17 → 18](#bandit-nivel-17--18) | [Nivel 18 → 19](#bandit-nivel-18--19) | [Nivel 19 → 20](#bandit-nivel-19--20)
* [Nivel 20 → 21](#bandit-nivel-20--21) | [Nivel 21 → 22](#bandit-nivel-21--22) | [Nivel 22 → 23](#bandit-nivel-22--23) | [Nivel 23 → 24](#bandit-nivel-23--24) | [Nivel 24 → 25](#bandit-nivel-24--25)
* [Nivel 25 → 26 → 27](#bandit-nivel-25--26--27) | [Nivel 27 → 28](#bandit-nivel-27--28) | [Nivel 28 → 29](#bandit-nivel-28--29) | [Nivel 29 → 30](#bandit-nivel-29--30)
* [Nivel 30 → 31](#bandit-nivel-30--31) | [Nivel 31 → 32](#bandit-nivel-31--32) | [Nivel 32 → 33](#bandit-nivel-32--33) | [Nivel 33 → 34](#bandit-nivel-33--34)

---

## Índice general del writeup

* [Bandit Nivel 0 → 1](#bandit-nivel-0--1)
* [Bandit Nivel 1 → 2](#bandit-nivel-1--2)
* [Bandit Nivel 2 → 3](#bandit-nivel-2--3)
* [Bandit Nivel 3 → 4](#bandit-nivel-3--4)
* [Bandit Nivel 4 → 5](#bandit-nivel-4--5)
* [Bandit Nivel 5 → 6](#bandit-nivel-5--6)
* [Bandit Nivel 6 → 7](#bandit-nivel-6--7)
* [Bandit Nivel 7 → 8](#bandit-nivel-7--8)
* [Bandit Nivel 8 → 9](#bandit-nivel-8--9)
* [Bandit Nivel 9 → 10](#bandit-nivel-9--10)
* [Bandit Nivel 10 → 11](#bandit-nivel-10--11)
* [Bandit Nivel 11 → 12](#bandit-nivel-11--12)
* [Bandit Nivel 12 → 13](#bandit-nivel-12--13)
* [Bandit Nivel 13 → 14](#bandit-nivel-13--14)
* [Bandit Nivel 14 → 15](#bandit-nivel-14--15)
* [Bandit Nivel 15 → 16](#bandit-nivel-15--16)
* [Bandit Nivel 16 → 17](#bandit-nivel-16--17)
* [Bandit Nivel 17 → 18](#bandit-nivel-17--18)
* [Bandit Nivel 18 → 19](#bandit-nivel-18--19)
* [Bandit Nivel 19 → 20](#bandit-nivel-19--20)
* [Bandit Nivel 20 → 21](#bandit-nivel-20--21)
* [Bandit Nivel 21 → 22](#bandit-nivel-21--22)
* [Bandit Nivel 22 → 23](#bandit-nivel-22--23)
* [Bandit Nivel 23 → 24](#bandit-nivel-23--24)
* [Bandit Nivel 24 → 25](#bandit-nivel-24--25)
* [Bandit Nivel 25 → 26 → 27](#bandit-nivel-25--26--27)
* [Bandit Nivel 27 → 28](#bandit-nivel-27--28)
* [Bandit Nivel 28 → 29](#bandit-nivel-28--29)
* [Bandit Nivel 29 → 30](#bandit-nivel-29--30)
* [Bandit Nivel 30 → 31](#bandit-nivel-30--31)
* [Bandit Nivel 31 → 32](#bandit-nivel-31--32)
* [Bandit Nivel 32 → 33](#bandit-nivel-32--33)
* [Bandit Nivel 33 → 34](#bandit-nivel-33--34)

---

## Tabla resumen de técnicas por nivel

| Nivel | Dominio / Concepto | Técnica aplicada | Comandos / Herramientas clave |
| :--- | :--- | :--- | :--- |
| **0 → 1** | Conexión SSH y lectura básica | Acceso inicial por puerto `2220` y lectura de archivo `readme` en el directorio *home* | `ssh`, `ls`, `cat` |
| **1 → 2** | Nombres con caracteres especiales | Lectura de archivo llamado `-` evitando interpretación como *stdin* mediante ruta relativa o `--` | `cat ./-`, `cat -- -` |
| **2 → 3** | Nombres con espacios en blanco | Escapado de espacios o uso de comillas al leer `--spaces in this filename--` | `cat "./--spaces in this filename--"` |
| **3 → 4** | Archivos ocultos (*dotfiles*) | Listado de entradas ocultas en directorio `inhere` y lectura de `...Hiding-From-You` | `ls -la`, `cat` |
| **4 → 5** | Identificación de tipo de archivo | Inspección de tipos MIME/datos para localizar el único archivo ASCII legible en `inhere` | `file ./*`, `cat` |
| **5 → 6** | Búsqueda en sistemas de archivos | Filtrado por tamaño (`1033c`), tipo regular, no ejecutable y ausencia de espacios | `find`, `cat` |
| **6 → 7** | Permisos y propiedad en sistema | Localización de archivo por usuario (`bandit7`), grupo (`bandit6`) y tamaño exacto (`33c`) | `find` (`-user`, `-group`, `-size`, `2>/dev/null`) |
| **7 → 8** | Búsqueda de cadenas en texto | Extracción de línea asociada a la palabra clave `millionth` dentro de `data.txt` | `grep` |
| **8 → 9** | Procesamiento de texto | Detección de la única línea no repetida tras ordenar las entradas | `sort`, `uniq -u` |
| **9 → 10** | Análisis de binarios y texto | Extracción de cadenas legibles y filtrado de líneas precedidas por caracteres `=` | `strings`, `grep` |
| **10 → 11** | Codificación de datos | Decodificación de cadena codificada en Base64 | `base64 -d` |
| **11 → 12** | Cifrado clásico por sustitución | Rotación de caracteres alfabéticos de 13 posiciones con ROT13 | `tr` |
| **12 → 13** | Compresión y volcado hexadecimal | Reversión de volcado hexadecimal y descompresión encadenada (`gzip`, `bzip2`, `tar`) | `xxd -r`, `file`, `gzip`, `bzip2`, `tar` |
| **13 → 14** | Autenticación SSH con clave | Uso de clave privada SSH (`sshkey.private`) para autenticar y leer la contraseña | `ssh -i` |
| **14 → 15** | Redes y sockets TCP | Envío de la contraseña actual al puerto `30000` en `localhost` | `nc` / `ncat` |
| **15 → 16** | Cifrado en tránsito (TLS/SSL) | Conexión cifrada con SSL/TLS hacia el puerto `30001` en `localhost` | `ncat --ssl` |
| **16 → 17** | Escaneo de puertos y sondeo TLS | Enumeración de puertos abiertos (`31000-32000`) y prueba SSL/TLS hasta obtener clave SSH | `nmap`, `ncat --ssl`, `chmod 600` |
| **17 → 18** | Comparación de archivos | Identificación de la línea modificada entre `passwords.old` y `passwords.new` | `diff` |
| **18 → 19** | Evasión de cierre en *login* | Ejecución remota directa o *shell* privilegiada evitando el cierre forzado en `.bashrc` | `ssh ... <cmd>`, `bash -p` |
| **19 → 20** | Escalada por *setuid* | Ejecución de binario con bit *setuid* (`bandit20-do`) para leer `/etc/bandit_pass/bandit20` | `./bandit20-do`, `file` |
| **20 → 21** | Interacción con demonio TCP | Uso de dos sesiones concurrentes con *listener* `nc` y binario *setuid* `suconnect` | `nc -nlvp`, `./suconnect` |
| **21 → 22** | Tareas programadas (`cron`) | Inspección de `/etc/cron.d/` y lectura de archivo publicado por *cronjob* en `/tmp` | `ls`, `cat` |
| **22 → 23** | Análisis de *scripts* y *hashes* | Cálculo de *hash* MD5 sobre cadena de identidad para ubicar archivo destino en `/tmp` | `md5sum`, `cut`, `cat` |
| **23 → 24** | Inyección de *script* en `cron` | Despliegue de *script* ejecutable en `/var/spool/bandit24/foo` y monitoreo en vivo | `mktemp -d`, `chmod`, `cp`, `watch` |
| **24 → 25** | Fuerza bruta sobre red | Generación de PIN de 4 dígitos (`0000-9999`) en una única conexión TCP persistente | `for`, brace expansion, `nc`, `tail` |
| **25 → 26** | Escape de *shell* restringido | Obtención de clave privada SSH (`bandit26.sshkey`) y ajuste de permisos | `cat`, `chmod 600`, `ssh -i` |
| **26 → 27** | Escape de paginador a *shell* y *setuid* | Paso de `more` a `vi` (`v`), configuración de *shell* (`:set shell=/bin/bash`, `:shell`, `:q!`) y uso de `bandit27-do` | `more`, `vi`, `./bandit27-do bash -p` |
| **27 → 28** | Auditoría de repositorios Git | Clonación local vía SSH (`puerto 2220`) e inspección del árbol de trabajo | `git clone`, `cat` |
| **28 → 29** | Historial de Git | Revisión de *commits* previos para recuperar credencial sobrescrita en `fix info leak` | `git log`, `git show` |
| **29 → 30** | Ramas remotas de Git | Enumeración de ramas remotas y cambio a `dev` para leer credenciales | `git branch -a`, `git checkout dev` |
| **30 → 31** | Etiquetas (*tags*) de Git | Listado e inspección de la etiqueta `secret` en el repositorio | `git tag`, `git show secret` |
| **31 → 32** | *Hooks* y *push* en Git | Inclusión forzada de archivo ignorado (`key.txt`), *commit* y *push* a `origin master` | `git add -f`, `git commit`, `git push` |
| **32 → 33** | Escape de *Uppercase Shell* | Invocación de *shell* limpia mediante el parámetro posicional `$0` | `$0`, `cat` |
| **33 → 34** | Cierre del *wargame* | Lectura de `README.txt` en `bandit33` confirmando el último nivel disponible | `ls -la`, `cat` |

### 📋 Ficha Técnica del Wargame

| Atributo | Detalle |
| :--- | :--- |
| **Plataforma** | Linux (GNU/Linux CLI) |
| **Enfoque** | Fundamentos de terminal, manejo de archivos, permisos, redes y Bash |
| **Niveles** | 34 (`bandit0` a `bandit33`) |
| **Servidor SSH** | `bandit.labs.overthewire.org` (Puerto `2220`) |
| **Acceso Inicial** | Usuario: `bandit0` / Contraseña: `bandit0` |

### 💡 Recomendaciones Oficiales de la Plataforma

* **Consulta de documentación:** Ante un comando desconocido, revisar su manual con `man <comando>` (navegación con `/` y salida con `q`) o `help <comando>` si es un *built-in* de la shell (`cd`, `export`, etc.).
* **Persistencia de credenciales:** Las contraseñas de cada nivel no se guardan automáticamente y pueden rotar periódicamente, por lo que conviene almacenarlas localmente junto con las notas técnicas.
* **Nota para máquinas virtuales (NAT):** Si ocurre un error de tipo *"broken pipe"* al conectar por SSH desde una VM en modo NAT, añadir `IPQoS throughput` en `/etc/ssh/ssh_config` o cambiar el adaptador de red a modo puente (*Bridged*).

---

## Bandit Nivel 0 (Acceso Inicial)

> **Objetivo del nivel:** Conectarse al servidor del juego mediante SSH al host `bandit.labs.overthewire.org` en el puerto `2220` usando las credenciales iniciales (`bandit0` / `bandit0`).
> **Comandos sugeridos:** `ssh`

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

---

## Bandit Nivel 0 → 1

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en un archivo llamado `readme` ubicado en el directorio *home*.
> **Comandos sugeridos:** `ls`, `cd`, `cat`, `file`, `du`, `find`

### 1. Reconocimiento
Al listar el contenido del directorio *home* de `bandit0` con `ls -la`, encontramos un archivo regular llamado `readme` perteneciente al usuario `bandit1` y al grupo `bandit0` (con permisos `-rw-r-----`):

```bash
bandit0@bandit:~$ ls -la
-rw-r-----   1 bandit1 bandit0  438 Oct 25 13:36 readme
```

### 2. Análisis y explotación
Leemos el contenido de `readme` directamente con `cat` para extraer la credencial del siguiente nivel:

```bash
bandit0@bandit:~$ cat readme
Congratulations on your first steps into the bandit game!!
Please make sure you have read the rules at https://overthewire.org/rules/
If you are following a course, workshop, walkthrough or other educational activity,
please inform the instructor about the rules as well and encourage them to
contribute to the OverTheWire community so we can keep these games free!

The password you are looking for is: ********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit1`:** `********`
* **Conexión:** `ssh bandit1@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 1 → 2

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en un archivo llamado `-` ubicado en el directorio *home*.
> **Comandos sugeridos:** `ls`, `cd`, `cat`, `file`, `du`, `find`

### 1. Conexión y reconocimiento
Al iniciar sesión por SSH como `bandit1` y listar el directorio *home*, encontramos un archivo de 33 bytes cuyo nombre es un único guion (`-`):

```bash
sshpass -p '********' ssh bandit1@bandit.labs.overthewire.org -p 2220
bandit1@bandit:~$ ls -la
-rw-r-----   1 bandit2 bandit1   33 Oct 25 13:37 -
```

### 2. Análisis y explotación
En la convención POSIX/GNU, un guion aislado (`-`) pasado como argumento a utilidades como `cat` representa la entrada estándar (`stdin`) en lugar de un archivo en disco (motivo por el cual `cat -- -` tampoco lee el fichero). Para forzar su interpretación como ruta de archivo, se antepone el directorio explícito (`~/-` o `./-`):

```bash
bandit1@bandit:~$ cat ~/-
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit2`:** `********`
* **Conexión:** `ssh bandit2@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 2 → 3

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en un archivo llamado `--spaces in this filename--` ubicado en el directorio *home*.
> **Comandos sugeridos:** `ls`, `cd`, `cat`, `file`, `du`, `find`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit2` y listar el directorio *home*, aparece un archivo de 33 bytes cuyo nombre empieza por doble guion y contiene espacios en blanco (`--spaces in this filename--`):

```bash
sshpass -p '********' ssh bandit2@bandit.labs.overthewire.org -p 2220
bandit2@bandit:~$ ls -la
-rw-r-----   1 bandit3 bandit2   33 Oct 25 13:37 --spaces in this filename--
```

### 2. Análisis y explotación
Para leer el archivo sin errores de sintaxis en la shell ni interpretación errónea de opciones:
* Se antepone `~/` (o `./`) para neutralizar el prefijo `--`.
* Se escapan los espacios con barra invertida (`\ `) —o se encierra la ruta entre comillas— para que `cat` lo reciba como un único argumento:

```bash
bandit2@bandit:~$ cat ~/--spaces\ in\ this\ filename--
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit3`:** `********`
* **Conexión:** `ssh bandit3@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 3 → 4

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en un archivo oculto dentro del directorio `inhere`.
> **Comandos sugeridos:** `ls`, `cd`, `cat`, `file`, `du`, `find`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit3`, observamos el subdirectorio `inhere`. Al listar su contenido incluyendo archivos ocultos (`ls -la`), encontramos el fichero `...Hiding-From-You` de 33 bytes:

```bash
sshpass -p '********' ssh bandit3@bandit.labs.overthewire.org -p 2220
bandit3@bandit:~$ ls -la
drwxr-xr-x   2 root root 4096 Oct 25 13:37 inhere
bandit3@bandit:~$ ls -la inhere/
-rw-r----- 1 bandit4 bandit3   33 Oct 25 13:37 ...Hiding-From-You
```

### 2. Análisis y explotación
En sistemas tipo Unix, cualquier archivo cuyo nombre comience por `.` queda oculto ante un `ls` estándar. Una vez localizado, leemos su contenido con `cat`:

```bash
bandit3@bandit:~$ cat inhere/...Hiding-From-You
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit4`:** `********`
* **Conexión:** `ssh bandit4@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 4 → 5

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el único archivo legible por humanos (*human-readable*) dentro del directorio `inhere`. *(Consejo: si la terminal se desconfigura al imprimir caracteres binarios, ejecutar `reset`).*
> **Comandos sugeridos:** `ls`, `cd`, `cat`, `file`, `du`, `find`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit4` y acceder a `inhere/`, encontramos diez archivos nombrados desde `-file00` hasta `-file09`, todos de 33 bytes y con guion inicial:

```bash
sshpass -p '********' ssh bandit4@bandit.labs.overthewire.org -p 2220
bandit4@bandit:~$ cd inhere/
bandit4@bandit:~/inhere$ ls -la
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file00
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file01
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file02
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file03
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file04
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file05
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file06
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file07
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file08
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file09
```

### 2. Análisis
Para inspeccionar el formato de todos los archivos sin riesgo de imprimir datos binarios en pantalla, ejecutamos `file ./*` (anteponiendo `./` para evitar que los nombres con `-` sean interpretados como banderas):

```bash
bandit4@bandit:~/inhere$ file ./*
./-file00: data
./-file01: data
./-file02: Non-ISO extended-ASCII text, with NEL line terminators, with escape sequences
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: Non-ISO extended-ASCII text, with no line terminators
```

El único archivo de texto plano válido es `./-file07` (`ASCII text`).

### 3. Explotación
Leemos `./-file07` conservando el prefijo de ruta relativa `./`:

```bash
bandit4@bandit:~/inhere$ cat ./-file07
********
```

### 4. Acceso al siguiente nivel
* **Contraseña `bandit5`:** `********`
* **Conexión:** `ssh bandit5@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 5 → 6

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en algún archivo dentro del directorio `inhere` y cumple con todas estas propiedades:
> - legible por humanos (*human-readable*)
> - tamaño de `1033` bytes
> - no ejecutable (*not executable*)
> **Comandos sugeridos:** `ls`, `cd`, `cat`, `file`, `du`, `find`

### 1. Conexión y búsqueda de archivos
Al iniciar sesión como `bandit5`, utilizamos `find` desde el directorio actual para localizar archivos regulares (`-type f`) que no tengan permisos de ejecución (`! -executable`) y pesen exactamente 1033 bytes (`-size 1033c`):

```bash
sshpass -p '********' ssh bandit5@bandit.labs.overthewire.org -p 2220
bandit5@bandit:~$ find . -type f ! -executable -size 1033c
./inhere/maybehere07/.file2
```

### 2. Lectura y limpieza de salida
Leemos el archivo oculto `./inhere/maybehere07/.file2` mediante `cat` y encadenamos `xargs` al final para limpiar los espacios en blanco sobrantes al final de la salida:

```bash
bandit5@bandit:~$ cat ./inhere/maybehere07/.file2 | xargs
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit6`:** `********`
* **Conexión:** `ssh bandit6@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 6 → 7

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en algún lugar del servidor y cumple con todas estas propiedades:
> - propiedad del usuario `bandit7`
> - propiedad del grupo `bandit6`
> - tamaño de `33` bytes
> **Comandos sugeridos:** `ls`, `cd`, `cat`, `file`, `du`, `find`, `grep`

### 1. Conexión y búsqueda global en el sistema de archivos
Al iniciar sesión como `bandit6`, buscamos en todo el sistema de archivos (`/`) un archivo regular (`-type f`) que pertenezca al usuario `bandit7` (`-user bandit7`), al grupo `bandit6` (`-group bandit6`) y tenga exactamente 33 bytes (`-size 33c`). Redirigimos `stderr` (`2>/dev/null`) para descartar los mensajes de *Permission denied* al recorrer directorios restringidos:

```bash
sshpass -p '********' ssh bandit6@bandit.labs.overthewire.org -p 2220
bandit6@bandit:~$ find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
/var/lib/dpkg/info/bandit7.password
```

### 2. Lectura y obtención de la contraseña
Leemos el archivo localizado en `/var/lib/dpkg/info/bandit7.password` con `cat` para obtener la credencial del siguiente nivel:

```bash
bandit6@bandit:~$ cat /var/lib/dpkg/info/bandit7.password
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit7`:** `********`
* **Conexión:** `ssh bandit7@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 7 → 8

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt` junto a la palabra `millionth`.
> **Comandos sugeridos:** `man`, `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit7` y listar el directorio *home* con `ls -la`, encontramos un archivo bastante grande llamado `data.txt` (`4184396` bytes, ~4.1 MB) perteneciente al usuario `bandit8` y al grupo `bandit7` con permisos `-rw-r-----`:

```bash
sshpass -p '********' ssh bandit7@bandit.labs.overthewire.org -p 2220
bandit7@bandit:~$ ls -la
-rw-r-----   1 bandit8 bandit7 4184396 Oct 25 13:37 data.txt
```

### 2. Filtrado y extracción de la contraseña
Dado que `data.txt` supera los 4 MB, filtramos únicamente la línea que contiene la palabra `millionth` mediante `grep` (o directamente `grep millionth data.txt`):

* **Opción 1 (búsqueda directa de la línea):**
```bash
bandit7@bandit:~$ cat data.txt | grep millionth
millionth	********
```

* **Opción 2 (normalizando separadores y aislando el segundo campo):**
Encadenamos `xargs` para colapsar tabulaciones/espacios en un solo espacio y `cut -d ' ' -f 2` para extraer directamente el segundo campo (la contraseña):

```bash
bandit7@bandit:~$ cat data.txt | grep millionth | xargs | cut -d ' ' -f 2
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit8`:** `********`
* **Conexión:** `ssh bandit8@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 8 → 9

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt` y es la única línea de texto que aparece una sola vez.
> **Comandos sugeridos:** `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit8` y listar el directorio *home* con `ls -la`, encontramos el archivo `data.txt` (`33033` bytes) perteneciente al usuario `bandit9` y al grupo `bandit8` con permisos `-rw-r-----`:

```bash
sshpass -p '********' ssh bandit8@bandit.labs.overthewire.org -p 2220
bandit8@bandit:~$ ls -la
-rw-r-----   1 bandit9 bandit8 33033 Oct 25 13:37 data.txt
```

### 2. Ordenamiento y extracción de la línea única
El comando `uniq` solo detecta líneas duplicadas consecutivas, por lo que primero ordenamos el contenido de `data.txt` con `sort` y luego usamos `uniq -u` (*unique*) para imprimir únicamente las líneas que no se repiten:

```bash
bandit8@bandit:~$ sort data.txt | uniq -u
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit9`:** `********`
* **Conexión:** `ssh bandit9@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 9 → 10

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt` dentro de una de las pocas cadenas legibles por humanos (*human-readable*), precedida por varios caracteres `=`.
> **Comandos sugeridos:** `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit9` y listar el directorio *home* con `ls -la`, encontramos el archivo `data.txt` (`19382` bytes) perteneciente a `bandit10` y al grupo `bandit9`. Al verificar su tipo con `file`, comprobamos que es un archivo binario (`data`), por lo que no conviene leerlo directamente con `cat`:

```bash
sshpass -p '********' ssh bandit9@bandit.labs.overthewire.org -p 2220
bandit9@bandit:~$ ls -la
-rw-r-----   1 bandit10 bandit9 19382 Oct 25 13:36 data.txt
bandit9@bandit:~$ file data.txt
data.txt: data
```

### 2. Extracción de cadenas legibles y obtención de la contraseña
Utilizamos `strings` para extraer las secuencias de caracteres imprimibles dentro del binario `data.txt` y filtramos con `grep ===` aquellas precedidas por `=`:

* **Opción 1 (inspección de las líneas candidatas):**
```bash
bandit9@bandit:~$ strings data.txt | grep ===
========== the
========== password
========== is
========== ********
```

* **Opción 2 (aislando directamente el último campo de la última coincidencia):**
Tomamos la última línea con `tail -n 1` y usamos `awk 'NF{print $NF}'` para imprimir únicamente el último campo no vacío (la contraseña):

```bash
bandit9@bandit:~$ strings data.txt | grep === | tail -n 1 | awk 'NF{print $NF}'
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit10`:** `********`
* **Conexión:** `ssh bandit10@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 10 → 11

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt`, que contiene datos codificados en Base64.
> **Comandos sugeridos:** `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit10` y listar el directorio *home* con `ls -la`, encontramos el archivo `data.txt` (`69` bytes) perteneciente al usuario `bandit11` y al grupo `bandit10`. Al inspeccionar su contenido con `cat`, observamos una cadena alfanumérica terminada en `==`, patrón característico de **Base64**:

```bash
sshpass -p '********' ssh bandit10@bandit.labs.overthewire.org -p 2220
bandit10@bandit:~$ ls -la
-rw-r-----   1 bandit11 bandit10   69 Oct 25 13:37 data.txt
bandit10@bandit:~$ cat data.txt
VGhlIHBhc3N3b3JkIGlzIHBZZk9ZNkh3VXNEajVyTDlVdnloVTdNQ212OHZONVJvCg==
```

### 2. Decodificación y obtención de la contraseña
Pasamos el contenido de `data.txt` a `base64 -d` (*decode*) para revelar el texto plano y obtener la credencial del siguiente nivel:

```bash
bandit10@bandit:~$ cat data.txt | base64 -d
The password is ********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit11`:** `********`
* **Conexión:** `ssh bandit11@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 11 → 12

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt`, donde todas las letras minúsculas (`a-z`) y mayúsculas (`A-Z`) han sido rotadas 13 posiciones (cifrado **ROT13**).
> **Comandos sugeridos:** `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit11` y listar el directorio *home* con `ls -la`, encontramos el archivo `data.txt` (`49` bytes) perteneciente a `bandit12` y al grupo `bandit11`. Al leerlo con `cat`, observamos un texto cifrado mediante sustitución monoalfabética de 13 posiciones (`ROT13`), donde los números y caracteres especiales permanecen sin rotar:

```bash
sshpass -p '********' ssh bandit11@bandit.labs.overthewire.org -p 2220
bandit11@bandit:~$ ls -la
-rw-r-----   1 bandit12 bandit11   49 Oct 25 13:37 data.txt
bandit11@bandit:~$ cat data.txt
Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA
```

### 2. Rotación de caracteres y obtención de la contraseña
Aplicamos `tr` (*translate*) mapeando `[a-zA-Z]` hacia `[n-za-mN-ZA-M]` para desplazar cada letra 13 posiciones en el alfabeto y revelar el texto plano (dado que ROT13 es simétrico, aplicar 13 posiciones invierte exactamente la rotación):

```bash
bandit11@bandit:~$ cat data.txt | tr '[a-zA-Z]' '[n-za-mN-ZA-M]'
The password is ********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit12`:** `********`
* **Conexión:** `ssh bandit12@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 12 → 13

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `data.txt`, que es un volcado hexadecimal (*hexdump*) de un archivo comprimido repetidas veces. Se recomienda crear un directorio temporal bajo `/tmp` (por ejemplo con `mktemp -d`), copiar el archivo ahí y renombrarlo según corresponda.
> **Comandos sugeridos:** `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd`, `mkdir`, `cp`, `mv`, `file`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit12` y listar el directorio *home* con `ls -la`, encontramos `data.txt` (`2646` bytes). Al inspeccionar su contenido, comprobamos que es un volcado hexadecimal generado con `xxd` (con offsets a la izquierda, bytes en hexadecimal al centro y representación ASCII a la derecha):

```bash
sshpass -p '********' ssh bandit12@bandit.labs.overthewire.org -p 2220
bandit12@bandit:~$ ls -la
-rw-r-----   1 bandit13 bandit12 2646 Oct 25 13:37 data.txt
bandit12@bandit:~$ cat data.txt
00000000: 1f8b 0808 ff05 de6a 0203 6461 7461 322e  .......j..data2.
00000010: 6269 6e00 0149 02b6 fd42 5a68 3931 4159  bin..I...BZh91AY
00000020: 2653 59b8 b8d3 6700 001d 7fff ffde cfce  &SY...g.........
...
bandit12@bandit:~$ exit
```

### 2. Reversión del hexdump y descompresión iterativa
Copiamos el volcado hexadecimal a un archivo local `data` y revertimos la representación hexadecimal a binario con `xxd -r`, utilizando `sponge` para escribir de forma segura sobre el mismo archivo sin truncarlo antes de leerlo. Al inspeccionar el resultado con `file`, identificamos el primer formato comprimido (`gzip`):

```bash
❯ nano data
❯ cat data | xxd -r | sponge data
❯ file data
data: gzip compressed data, was "data2.bin", last modified: Sun Oct 25 13:37:03 2026, max compression, from Unix, original size modulo 2^32 585
```

Renombramos el archivo a `data.gz`, listamos y extraemos su contenido con `7z`, y repetimos el ciclo (`file` → renombrar/identificar formato como `bzip2`, `gzip`, `tar`, etc. → extraer) a través de las sucesivas capas de compresión recursiva:

```bash
❯ mv data data.gz
❯ 7z l data.gz
❯ 7z x data.gz
❯ ls -la
❯ file data2.bin
data2.bin: bzip2 compressed data, block size = 900k
```

Tras completar todas las capas de descompresión sucesivas hasta el último archivo extraído (`data9.bin`), verificamos que se trata de texto plano (`ASCII text`) y leemos su contenido:

```bash
❯ file data9.bin
data9.bin: ASCII text
❯ cat data9.bin
The password is ********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit13`:** `********`
* **Conexión:** `ssh bandit13@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 13 → 14

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en `/etc/bandit_pass/bandit14` y solo puede ser leída por el usuario `bandit14`. En este nivel no se entrega directamente la contraseña, sino una clave privada SSH para autenticarse como `bandit14`.
> **Comandos sugeridos:** `ssh`, `scp`, `umask`, `chmod`, `cat`, `nc`, `install`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit13` y listar el directorio *home* con `ls -la`, encontramos dos archivos pertenecientes a `bandit14` y al grupo `bandit13`: `HINT` (`467` bytes) y `sshkey.private` (`2602` bytes). Inspeccionamos `sshkey.private` y comprobamos que contiene una clave privada en formato OpenSSH:

```bash
sshpass -p '********' ssh bandit13@bandit.labs.overthewire.org -p 2220
bandit13@bandit:~$ ls -la
-rw-r-----   1 bandit14 bandit13  467 Oct 25 13:37 HINT
-rw-r-----   1 bandit14 bandit13 2602 Oct 25 13:37 sshkey.private
bandit13@bandit:~$ cat sshkey.private
-----BEGIN OPENSSH PRIVATE KEY-----
********
-----END OPENSSH PRIVATE KEY-----
bandit13@bandit:~$ exit
```

### 2. Preparación de la clave y autenticación con SSH
Guardamos la clave privada localmente en `sshkey.private` y restringimos sus permisos con `chmod 600 sshkey.private` (lectura/escritura únicamente para el propietario), requisito de OpenSSH para evitar que rechace la clave por permisos demasiado abiertos:

```bash
nano sshkey.private
chmod 600 sshkey.private
```

Una vez ajustados los permisos, autenticamos como `bandit14` usando `-i sshkey.private` y leemos `/etc/bandit_pass/bandit14`:

* **Opción 1 (sesión SSH interactiva):**
```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
bandit14@bandit:~$ cat /etc/bandit_pass/bandit14
********
```

* **Opción 2 (ejecución remota directa sin abrir shell interactiva):**
```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220 cat /etc/bandit_pass/bandit14
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit14`:** `********`
* **Conexión:** `ssh bandit14@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 14 → 15

> **Objetivo del nivel:** La contraseña para el siguiente nivel puede obtenerse enviando la contraseña del nivel actual al puerto `30000` en `localhost`.
> **Comandos sugeridos:** `ssh`, `telnet`, `nc`, `openssl`, `s_client`, `nmap`

### 1. Conexión y envío de la credencial por TCP
Al iniciar sesión como `bandit14`, abrimos una conexión TCP interactiva hacia `localhost` en el puerto `30000` utilizando `nc` (*Netcat*) y enviamos la contraseña actual de `bandit14`:

```bash
sshpass -p '********' ssh bandit14@bandit.labs.overthewire.org -p 2220
bandit14@bandit:~$ nc localhost 30000
********
Correct!
********

exit
```

### 2. Análisis y obtención de la contraseña
El servicio local que escucha en `127.0.0.1:30000` valida la contraseña de `bandit14` recibida por el flujo TCP y, tras confirmar `Correct!`, devuelve directamente en la misma conexión la credencial correspondiente a `bandit15`.

### 3. Acceso al siguiente nivel
* **Contraseña `bandit15`:** `********`
* **Conexión:** `ssh bandit15@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 15 → 16

> **Objetivo del nivel:** La contraseña para el siguiente nivel puede obtenerse enviando la contraseña del nivel actual al puerto `30001` en `localhost` usando cifrado SSL/TLS.
> **Comandos sugeridos:** `ssh`, `telnet`, `nc`, `ncat`, `socat`, `openssl`, `s_client`, `nmap`, `netstat`, `ss`

### 1. Conexión cifrada con SSL/TLS y envío de credencial
A diferencia del nivel anterior (que usaba TCP plano), el puerto `30001` en `localhost` exige cifrado SSL/TLS. Utilizamos `ncat --ssl localhost 30001` para negociar la sesión cifrada y enviamos la contraseña actual de `bandit15`:

```bash
sshpass -p '********' ssh bandit15@bandit.labs.overthewire.org -p 2220
bandit15@bandit:~$ ncat --ssl localhost 30001
********
Correct!
********
```

### 2. Análisis: `nc` vs. `ncat` y obtención de la contraseña
* **`nc` (*Netcat* clásico):** Herramienta tradicional de red para leer y escribir datos sobre conexiones TCP o UDP en texto plano. Aunque existen variantes (como *netcat-openbsd* o *GNU netcat*), el `nc` clásico no ofrece soporte nativo directo y uniforme para túneles SSL/TLS como bandera estándar de conexión cifrada.
* **`ncat` (parte de *Nmap*):** Implementación moderna y reescrita de Netcat que incorpora funciones avanzadas como cifrado nativo **SSL/TLS** (`--ssl`), control de acceso por IP, *broker* de chat, *proxying* y autenticación, lo que permite conectarse directamente a servicios TLS sin depender de envoltorios externos.

Al establecer el túnel SSL/TLS con `ncat --ssl` y enviar la credencial de `bandit15`, el servicio local valida el acceso, responde `Correct!` y devuelve la contraseña para `bandit16`.

### 3. Acceso al siguiente nivel
* **Contraseña `bandit16`:** `********`
* **Conexión:** `ssh bandit16@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 16 → 17

> **Objetivo del nivel:** Las credenciales para el siguiente nivel pueden obtenerse enviando la contraseña del nivel actual a un puerto en `localhost` dentro del rango `31000` a `32000`. Primero hay que identificar qué puertos tienen un servidor escuchando, determinar cuáles hablan SSL/TLS y cuáles no; solo un servidor entregará las credenciales y los demás devolverán lo mismo que se les envíe.
> **Comandos sugeridos:** `ssh`, `telnet`, `nc`, `ncat`, `socat`, `openssl`, `s_client`, `nmap`, `netstat`, `ss`

### 1. Reconocimiento de puertos abiertos en `localhost`
Al iniciar sesión como `bandit16`, ejecutamos `nmap` sobre `localhost` en el rango `31000-32000` usando `--open` (mostrar solo puertos abiertos), `-T5` (plantilla de temporizado agresiva), `-n` (sin resolución DNS) y `-p31000-32000`:

```bash
sshpass -p '********' ssh bandit16@bandit.labs.overthewire.org -p 2220
bandit16@bandit:~$ nmap --open -T5 -n -p31000-32000 localhost
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-04 06:28 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00013s latency).
Other addresses for localhost (not scanned): ::1
Not shown: 996 closed tcp ports (conn-refused)
PORT      STATE SERVICE
31046/tcp open  unknown
31518/tcp open  unknown
31691/tcp open  unknown
31790/tcp open  unknown
31960/tcp open  unknown

Nmap done: 1 IP address (1 host up) scanned in 0.06 seconds
```

### 2. Sondeo SSL/TLS y obtención de la clave privada SSH
Probamos conexión SSL/TLS con `ncat --ssl localhost <puerto>` y enviamos la contraseña de `bandit16`. En puertos que no aceptan la negociación TLS esperada (`31046/tcp`) se produce un error de entrada/salida, mientras que en el puerto `31790/tcp` el servidor responde `Correct!` y entrega la clave privada SSH (`-----BEGIN OPENSSH PRIVATE KEY-----`) correspondiente a `bandit17`:

```bash
bandit16@bandit:~$ ncat --ssl localhost 31046
Ncat: Input/output error.
bandit16@bandit:~$ ncat --ssl localhost 31790
********
Correct!
-----BEGIN OPENSSH PRIVATE KEY-----
********
-----END OPENSSH PRIVATE KEY-----
```

### 3. Preparación de la clave y lectura de la credencial de `bandit17`
Guardamos la clave privada localmente en `bandit17.key`, restringimos sus permisos con `chmod 600 bandit17.key` para cumplir los requisitos de seguridad de OpenSSH y ejecutamos remotamente `cat /etc/bandit_pass/bandit17` autenticando con `-i bandit17.key`:

```bash
nano bandit17.key
chmod 600 bandit17.key
ssh -i bandit17.key bandit17@bandit.labs.overthewire.org -p 2220 cat /etc/bandit_pass/bandit17
********
```

### 4. Acceso al siguiente nivel
* **Contraseña `bandit17`:** `********`
* **Conexión:** `ssh bandit17@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 17 → 18

> **Objetivo del nivel:** Hay dos archivos en el directorio *home*: `passwords.old` y `passwords.new`. La contraseña para el siguiente nivel está en `passwords.new` y es la única línea que ha cambiado entre `passwords.old` y `passwords.new`. *(Nota: si al intentar iniciar sesión en `bandit18` aparece `Byebye!`, corresponde al reto del siguiente nivel).*
> **Comandos sugeridos:** `cat`, `grep`, `ls`, `diff`

### 1. Conexión y reconocimiento
Al iniciar sesión como `bandit17` y listar el directorio *home* con `ls -la`, encontramos dos archivos de `3300` bytes pertenecientes a `bandit18` y al grupo `bandit17` con permisos `-rw-r-----`: `passwords.old` y `passwords.new`.

```bash
ssh -i bandit17.key bandit17@bandit.labs.overthewire.org -p 2220
bandit17@bandit:~$ ls -la
-rw-r-----   1 bandit18 bandit17 3300 Oct 25 13:37 passwords.new
-rw-r-----   1 bandit18 bandit17 3300 Oct 25 13:37 passwords.old
```

### 2. Comparación de archivos con `diff` y obtención de la contraseña
Ejecutamos `diff passwords.old passwords.new` para comparar ambos archivos línea por línea y detectar la única diferencia. La salida `42c42` indica que la línea 42 cambió (*changed*), mostrando primero el valor anterior en `passwords.old` (precedido por `less than` en la salida estándar de `diff`) y después el valor nuevo en `passwords.new` (precedido por `greater than` en la salida estándar de `diff`):

```bash
bandit17@bandit:~$ diff passwords.old passwords.new
42c42
< pmTDnZLl0kLXTAU71zRbREj4tnzETcSP
---
> ********
```

La línea actualizada dentro de `passwords.new` corresponde a la contraseña de `bandit18`.

### 3. Acceso al siguiente nivel
* **Contraseña `bandit18`:** `********`
* **Conexión:** `ssh bandit18@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 18 → 19

> **Objetivo del nivel:** La contraseña para el siguiente nivel está almacenada en el archivo `readme` dentro del directorio *home*. Sin embargo, alguien ha modificado `.bashrc` para cerrar la sesión automáticamente al iniciar sesión por SSH.
> **Comandos sugeridos:** `ssh`, `ls`, `cat`

### 1. Intento de conexión interactiva y diagnóstico del bloqueo
Al iniciar sesión de forma interactiva como `bandit18`, `.bashrc` se ejecuta automáticamente y fuerza la salida de la sesión mostrando `Byebye !`:

```bash
sshpass -p '********' ssh bandit18@bandit.labs.overthewire.org -p 2220
...
Byebye !
Connection to bandit.labs.overthewire.org closed.
```

### 2. Ejecución remota de comandos y shell con `bash -p`
Cuando pasamos un comando directamente en la línea de `ssh` (en lugar de abrir una shell interactiva estándar que dispare el cierre de `.bashrc`), el servidor ejecuta el comando solicitado y devuelve la salida. Al listar el directorio *home* con `ls -la`, confirmamos que `readme` (`33` bytes) y `.bashrc` (`3874` bytes) pertenecen a `bandit19` y al grupo `bandit18`:

```bash
sshpass -p '********' ssh bandit18@bandit.labs.overthewire.org -p 2220 ls -la
...
-rw-r-----   1 bandit19 bandit18 3874 Oct 25 13:37 .bashrc
-rw-r-----   1 bandit19 bandit18   33 Oct 25 13:37 readme
```

Para leer `readme` y obtener la contraseña de `bandit19`, podemos ejecutarlo directamente o solicitar una `bash` con la bandera `-p`:

* **Opción 1 (ejecución directa de `cat readme` vía SSH):**
```bash
sshpass -p '********' ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
...
********
```

* **Opción 2 (invocar `bash -p` para obtener shell sin ejecutar archivos de inicio):**
En `bash`, la opción `-p` activa el modo *privileged* (*restricted/privileged mode*): cuando se invoca con `-p` (o cuando el *effective UID/GID* no coincide con el *real UID/GID*), `bash` **no lee `~/.bashrc` ni `ENV`**, evitando que la instrucción de cierre colocada en `.bashrc` expulse la sesión al arrancar el shell:

```bash
sshpass -p '********' ssh bandit18@bandit.labs.overthewire.org -p 2220 bash -p
cat readme
********
exit
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit19`:** `********`
* **Conexión:** `ssh bandit19@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 19 → 20

> **Objetivo del nivel:** Para acceder al siguiente nivel debes usar el binario *setuid* ubicado en el directorio *home*. Ejecútalo sin argumentos para ver cómo utilizarlo. La contraseña de este nivel se encuentra en la ruta habitual (`/etc/bandit_pass`), una vez que hayas utilizado el binario *setuid*.

### 1. Conexión y reconocimiento del binario *setuid*
Al iniciar sesión como `bandit19` y listar el directorio *home* con `ls -la`, encontramos el binario `bandit20-do` (`14880` bytes), propiedad de `bandit20` y del grupo `bandit19`, con el bit **setuid** activo en los permisos del propietario (`-rwsr-x---`, donde la `s` indica `setuid` + ejecución):

```bash
sshpass -p '********' ssh bandit19@bandit.labs.overthewire.org -p 2220
bandit19@bandit:~$ ls -la
-rwsr-x---   1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do
bandit19@bandit:~$ file bandit20-do
bandit20-do: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=263f71465a75a599f568ae40f1caca2a9e937892, for GNU/Linux 3.2.0, not stripped
```

### 2. Uso del binario *setuid* y lectura de la contraseña
Ejecutamos `./bandit20-do` sin argumentos para consultar su mensaje de uso, verificamos el contexto de usuario efectivo con `./bandit20-do whoami` (que devuelve `bandit20` gracias al bit `setuid`) y leemos `/etc/bandit_pass/bandit20`:

```bash
bandit19@bandit:~$ ./bandit20-do
Run a command as another user.
  Example: ./bandit20-do whoami
bandit19@bandit:~$ ./bandit20-do whoami
bandit20
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit20`:** `********`
* **Conexión:** `ssh bandit20@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 20 → 21

> **Objetivo del nivel:** Hay un binario *setuid* en el directorio *home* que realiza lo siguiente: abre una conexión hacia `localhost` en el puerto indicado como argumento en la línea de comandos, lee una línea de texto desde esa conexión y la compara con la contraseña del nivel actual (`bandit20`). Si coincide, transmite la contraseña del siguiente nivel (`bandit21`).
> **Comandos sugeridos:** `ssh`, `nc`, `cat`, `bash`, `screen`, `tmux`, *Unix ‘job control’* (`bg`, `fg`, `jobs`, `&`, `CTRL-Z`, …)

### 1. Conexión y reconocimiento del binario `suconnect`
Al iniciar sesión como `bandit20` y listar el directorio *home* con `ls -la`, encontramos el binario `suconnect` (`15604` bytes), propiedad de `bandit21` y del grupo `bandit20`, con el bit **setuid** activo (`-rwsr-x---`). Al ejecutarlo sin argumentos muestra su sintaxis y comportamiento:

```bash
sshpass -p '********' ssh bandit20@bandit.labs.overthewire.org -p 2220
bandit20@bandit:~$ ls -la
-rwsr-x---   1 bandit21 bandit20 15604 Oct 25 13:37 suconnect
bandit20@bandit:~$ file suconnect
suconnect: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=f5f4e327efe53d15fcf0c0fb08324d5f939ac4f0, for GNU/Linux 3.2.0, not stripped
bandit20@bandit:~$ ./suconnect
Usage: ./suconnect <portnumber>
This program will connect to the given port on localhost using TCP. If it receives the correct password from the other side, the next password is transmitted back.
```

### 2. Interacción con dos sesiones simultáneas y obtención de la contraseña
Para satisfacer la conexión entrante que espera `suconnect` en `localhost:<puerto>`, utilizamos dos sesiones concurrentes como `bandit20`:

* **Sesión `(1)`:** Ponemos un *listener* TCP a la escucha en el puerto `4646` con `nc -nlvp 4646` (sin resolución DNS `-n`, con salida detallada `-v`, escuchando `-l` en el puerto `-p 4646`).
* **Sesión `(2)`:** Ejecutamos `./suconnect 4646` para que conecte a `127.0.0.1:4646`.
* En la **Sesión `(1)`**, enviamos la contraseña actual de `bandit20`. `suconnect` la lee, valida que coincide con la credencial del nivel y devuelve en el mismo canal TCP la contraseña de `bandit21`:

```bash
# Sesión (1) - Listener TCP con Netcat
bandit20@bandit:~$ nc -nlvp 4646
Listening on 0.0.0.0 4646
Connection received on 127.0.0.1 57322
********
********
```

```bash
# Sesión (2) - Ejecución del binario setuid
bandit20@bandit:~$ ./suconnect 4646
Read: ********
Password matches, sending next password
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit21`:** `********`
* **Conexión:** `ssh bandit21@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 21 → 22

> **Objetivo del nivel:** Un programa se ejecuta automáticamente a intervalos regulares mediante `cron`, el planificador de tareas basado en tiempo. Revisa la configuración en `/etc/cron.d/` para ver qué comando se está ejecutando.
> **Comandos sugeridos:** `cron`, `crontab`, `crontab(5)` (`man 5 crontab`)

### 1. Conexión y revisión de `/etc/cron.d/`
Al iniciar sesión como `bandit21`, listamos `/etc/cron.d/` con `ls -la` y localizamos el archivo `cronjob_bandit22` (con permisos de lectura para todos, `-rw-r--r--`):

```bash
sshpass -p '********' ssh bandit21@bandit.labs.overthewire.org -p 2220
bandit21@bandit:~$ ls -la /etc/cron.d/
-rw-r--r--   1 root root   120 Oct 25 13:37 cronjob_bandit22
-rw-r--r--   1 root root   122 Oct 25 13:37 cronjob_bandit23
-rw-r--r--   1 root root   120 Oct 25 13:37 cronjob_bandit24
```

### 2. Inspección de la tarea programada y lectura de la contraseña
Leemos `/etc/cron.d/cronjob_bandit22` y observamos que el usuario `bandit22` ejecuta periódicamente `/usr/bin/cronjob_bandit22.sh` descartando salida estándar y errores (`&> /dev/null`). Al inspeccionar `/usr/bin/cronjob_bandit22.sh`, vemos que asigna permisos `644` (`-rw-r--r--`) a `/tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv` y vuelca ahí la contraseña de `bandit22`:

```bash
bandit21@bandit:~$ cat /etc/cron.d/cronjob_bandit22
@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
- * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
bandit21@bandit:~$ cat /usr/bin/cronjob_bandit22.sh
#!/bin/bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
```

Como el archivo en `/tmp` tiene permisos de lectura global (`644`), leemos directamente `/tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv` con `cat` para obtener la credencial de `bandit22`:

```bash
bandit21@bandit:~$ cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit22`:** `********`
* **Conexión:** `ssh bandit22@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 22 → 23

> **Objetivo del nivel:** Un programa se ejecuta automáticamente a intervalos regulares mediante `cron`, el planificador de tareas basado en tiempo. Revisa la configuración en `/etc/cron.d/` para ver qué comando se está ejecutando.
> **Comandos sugeridos:** `cron`, `crontab`, `crontab(5)` (`man 5 crontab`)

### 1. Conexión y revisión de `/etc/cron.d/`
Al iniciar sesión como `bandit22`, listamos `/etc/cron.d/` con `ls -la` y revisamos la configuración de `cronjob_bandit23`, donde el usuario `bandit23` ejecuta `/usr/bin/cronjob_bandit23.sh`:

```bash
sshpass -p '********' ssh bandit22@bandit.labs.overthewire.org -p 2220
bandit22@bandit:~$ ls -la /etc/cron.d/
-rw-r--r--   1 root root   122 Oct 25 13:37 cronjob_bandit23
-rw-r--r--   1 root root   120 Oct 25 13:37 cronjob_bandit24
bandit22@bandit:~$ cat /etc/cron.d/cronjob_bandit23
@reboot bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
- * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
```

### 2. Análisis del *script* y cálculo de la ruta destino
Inspeccionamos `/usr/bin/cronjob_bandit23.sh` y vemos que toma el usuario actual (`myname=$(whoami)`), genera un *hash* MD5 sobre la cadena `"I am user $myname"` (`md5sum | cut -d ' ' -f 1`) y escribe ahí la contraseña desde `/etc/bandit_pass/$myname`:

```bash
bandit22@bandit:~$ cat /usr/bin/cronjob_bandit23.sh
#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
```

Dado que la tarea corre como `bandit23`, calculamos el *hash* MD5 de `"I am user bandit23"` y leemos el archivo resultante en `/tmp/8ca319486bfbbc3663ea0fbe81326349`:

```bash
bandit22@bandit:~$ echo I am user bandit23 | md5sum | cut -d ' ' -f 1
8ca319486bfbbc3663ea0fbe81326349
bandit22@bandit:~$ cat /tmp/8ca319486bfbbc3663ea0fbe81326349
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit23`:** `********`
* **Conexión:** `ssh bandit23@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 23 → 24

> **Objetivo del nivel:** Un programa se ejecuta automáticamente a intervalos regulares mediante `cron`, el planificador de tareas basado en tiempo. Revisa la configuración en `/etc/cron.d/` para ver qué comando se está ejecutando. *(Nota: este nivel requiere crear tu propio *shell script* y tener en cuenta que el archivo ejecutado se elimina tras correr).*
> **Comandos sugeridos:** `chmod`, `cron`, `crontab`, `crontab(5)` (`man 5 crontab`)

### 1. Conexión y revisión de `/etc/cron.d/`
Al iniciar sesión como `bandit23`, listamos `/etc/cron.d/` con `ls -la` y revisamos `cronjob_bandit24`, donde el usuario `bandit24` ejecuta `/usr/bin/cronjob_bandit24.sh` cada minuto y al arrancar:

```bash
sshpass -p '********' ssh bandit23@bandit.labs.overthewire.org -p 2220
bandit23@bandit:~$ ls -la /etc/cron.d/
-rw-r--r--   1 root root   122 Oct 25 13:37 cronjob_bandit24
bandit23@bandit:~$ cat /etc/cron.d/cronjob_bandit24
@reboot bandit24 /usr/bin/cronjob_bandit24.sh &> /dev/null
- * * * * bandit24 /usr/bin/cronjob_bandit24.sh &> /dev/null
```

### 2. Análisis del *script* del *cronjob*
Inspeccionamos `/usr/bin/cronjob_bandit24.sh` y observamos que cambia a `/var/spool/bandit24/foo` y recorre los archivos presentes: si el propietario es `bandit23` y es un archivo regular (`-f`), lo ejecuta con un límite de 60 segundos (`timeout -s 9 60 "./$i"`) y al terminar borra el archivo (`rm -rf "./$i"`). Como el *cronjob* corre como `bandit24`, cualquier *script* nuestro ejecutado ahí heredará el contexto de `bandit24` y podrá leer `/etc/bandit_pass/bandit24`:

```bash
bandit23@bandit:~$ cat /usr/bin/cronjob_bandit24.sh
#!/bin/bash

shopt -s nullglob

myname=$(whoami)

cd /var/spool/"$myname"/foo || exit 
echo "Executing and deleting all scripts in /var/spool/$myname/foo:"
for i in * .*;
do
    if [ "$i" != "." ] && [ "$i" != ".." ];
    then
        echo "Handling $i"
        owner="$(stat --format "%U" "./$i")"
        if [ "${owner}" = "bandit23" ] && [ -f "$i" ]; then
            timeout -s 9 60 "./$i"
        fi
        rm -rf "./$i"
    fi

done
```

### 3. Creación del *script*, ejecución vía `cron` y monitoreo con `watch`
Creamos un directorio temporal con `mktemp -d`, asignamos permisos de escritura y ejecución a otros (`chmod o+wx`) sobre ese directorio para que el proceso de `bandit24` pueda crear el archivo de salida en su interior, y redactamos `script.sh` para volcar `/etc/bandit_pass/bandit24` en `bandit24_password.log` y otorgarle lectura global (`chmod o+r`):

```bash
bandit23@bandit:~$ mktemp -d
/tmp/tmp.RjoF1uahnM
bandit23@bandit:~$ cd /tmp/tmp.RjoF1uahnM
bandit23@bandit:/tmp/tmp.RjoF1uahnM$ chmod o+wx /tmp/tmp.RjoF1uahnM
bandit23@bandit:/tmp/tmp.RjoF1uahnM$ nano script.sh
bandit23@bandit:/tmp/tmp.RjoF1uahnM$ cat script.sh 
#!/bin/bash

cat /etc/bandit_pass/bandit24 > /tmp/tmp.RjoF1uahnM/bandit24_password.log
chmod o+r /tmp/tmp.RjoF1uahnM/bandit24_password.log

bandit23@bandit:/tmp/tmp.RjoF1uahnM$ chmod +x script.sh
bandit23@bandit:/tmp/tmp.RjoF1uahnM$ cp script.sh /var/spool/bandit24/foo
bandit23@bandit:/tmp/tmp.RjoF1uahnM$ watch -n 1 ls -la
```

El comando `watch -n 1 ls -la` reejecuta `ls -la` cada `1` segundo dentro de `/tmp/tmp.RjoF1uahnM` en pantalla completa, permitiendo observar en tiempo real el momento exacto en que `cron` dispara `cronjob_bandit24.sh`, ejecuta nuestro `script.sh` como `bandit24` (eliminando luego la copia de `/var/spool/bandit24/foo`) y crea `bandit24_password.log`. Una vez que aparece el archivo en la vista de `watch` (salimos con `Ctrl + C`), leemos su contenido:

```bash
bandit23@bandit:/tmp/tmp.RjoF1uahnM$ cat bandit24_password.log 
********
```

### 4. Acceso al siguiente nivel
* **Contraseña `bandit24`:** `********`
* **Conexión:** `ssh bandit24@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 24 → 25

> **Objetivo del nivel:** Un demonio está escuchando en el puerto `30002` y entregará la contraseña de `bandit25` si recibe la contraseña de `bandit24` junto con un código PIN numérico secreto de `4` dígitos. No hay forma de obtener el PIN salvo probando las `10000` combinaciones posibles (*brute-forcing*). No es necesario abrir una conexión nueva por cada intento.

### 1. Conexión y ataque de fuerza bruta sobre una conexión persistente
Al iniciar sesión como `bandit24`, generamos las `10000` combinaciones numéricas de `4` dígitos (`0000` a `9999`) mediante brace expansion `{0000..9999}` en un bucle `for`, enviando en cada línea la contraseña actual de `bandit24` seguida del `$PIN` candidato a través de una única conexión TCP hacia `localhost:30002` con `nc`, y filtramos las últimas dos líneas con `tail -n 2` para aislar la respuesta final:

```bash
sshpass -p '********' ssh bandit24@bandit.labs.overthewire.org -p 2220
bandit24@bandit:~$ for PIN in {0000..9999}; do echo "******** $PIN"; done | nc localhost 30002 | tail -n 2
The password of user bandit25 is ********
```

### 2. Análisis del mecanismo
Enviar todas las parejas `<password_bandit24> <PIN>` dentro del mismo flujo de entrada estándar hacia `nc localhost 30002` evita la latencia de establecer `10000` conexiones TCP independientes; el servicio local evalúa cada línea secuencialmente hasta dar con el PIN correcto y emite la contraseña de `bandit25`.

### 3. Acceso al siguiente nivel
* **Contraseña `bandit25`:** `********`
* **Conexión:** `ssh bandit25@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 25 → 26 → 27

> **Objetivo del nivel:** ¡Buen trabajo al conseguir una *shell*! Ahora date prisa y obtén la contraseña de `bandit27`.
> **Comandos sugeridos:** `ls`

### 1. Extracción de clave privada `bandit26.sshkey`
Al conectarnos a `bandit25` encontraremos una clave privada SSH de `bandit26`:

```bash
bandit25@bandit:~$ ls -la
total 40
drwxr-xr-x   2 root     root     4096 Oct 25 13:37 .
drwxr-xr-x 150 root     root     4096 Oct 25 13:40 ..
-rw-r-----   1 bandit25 bandit25   33 Oct 25 13:37 .bandit24.password
-rw-r-----   1 bandit25 bandit25  151 Oct 25 13:37 .banner
-rw-r--r--   1 root     root      220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root     root     3851 Oct 25 13:21 .bashrc
-rw-r-----   1 bandit25 bandit25   66 Oct 25 13:37 .flag
-rw-r-----   1 bandit25 bandit25    4 Oct 25 13:37 .pin
-rw-r--r--   1 root     root      807 Feb 13  2026 .profile
-r--------   1 bandit25 bandit25 2602 Oct 25 13:37 bandit26.sshkey
bandit25@bandit:~$ cat bandit26.sshkey 
-----BEGIN OPENSSH PRIVATE KEY-----
********
-----END OPENSSH PRIVATE KEY-----
bandit25@bandit:~$ exit
logout
Connection to bandit.labs.overthewire.org closed.
```

Guardamos el contenido de `bandit26.sshkey ` en un archivo en local y nos conectamos a `bandit26`.

### 2. Diagnóstico del cierre inmediato y escape de `more` a `vi`
Al conectarnos como `bandit26` usando `bandit26.key`, la sesión se cierra de inmediato porque el *shell* asignado a `bandit26` no es `/bin/bash`, sino un comando que muestra el *banner* y termina al llegar al final si cabe completo en la terminal:

```bash
ssh -i bandit26.key bandit26@bandit.labs.overthewire.org -p 2220 cat /etc/bandit_pass/bandit26
...
Connection to bandit.labs.overthewire.org closed.
```

Al reducir el alto de la ventana de terminal para que quepan solo un par de líneas, el paginador `more` se detiene y muestra `--MORE--`. Desde ahí seguimos esta secuencia para escapar a una *shell* interactiva:

1. Presionamos `v` para abrir el contenido actual en el editor `vi` (*Visual mode*).
2. Presionamos `Esc` y luego `:` (`Shift + .`) para entrar en modo comando en `vi`.
3. Configuramos el *shell* ejecutando `:set shell=/bin/bash` y presionamos `Enter`.
4. Presionamos `Esc`, luego `:` y ejecutamos `:shell` para abrir una *shell* interactiva de `bandit26`.
5. Al terminar, cerramos las *shells* abiertas con `exit` y, una vez de vuelta en `vi`, salimos forzando el cierre sin guardar con `:q!`.

### 3. Reconocimiento y explotación del binario *setuid* `bandit27-do`
Una vez dentro de la *shell* como `bandit26`, listamos el directorio *home* con `ls -la` y encontramos el binario *setuid* `bandit27-do` (`14880` bytes), propiedad de `bandit27` y del grupo `bandit26` (`-rwsr-x---`). Ejecutamos `./bandit27-do bash -p` para obtener una *shell* con el *effective user ID* de `bandit27` sin procesar archivos de inicio, y leemos `/etc/bandit_pass/bandit27`:

```bash
bandit26@bandit:~$ whoami
bandit26
bandit26@bandit:~$ ls -la
-rwsr-x---   1 bandit27 bandit26 14880 Oct 25 13:37 bandit27-do
-rw-r-----   1 bandit26 bandit26   258 Oct 25 13:37 text.txt
bandit26@bandit:~$ file bandit27-do
bandit27-do: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=55720343cddb2e256343bc366b061e1a71764f51, for GNU/Linux 3.2.0, not stripped
bandit26@bandit:~$ ./bandit27-do
Run a command as another user.
  Example: ./bandit27-do id
bandit26@bandit:~$ ./bandit27-do whoami
bandit27
bandit26@bandit:~$ ./bandit27-do bash -p
bash-5.3$ whoami
bandit27
bash-5.3$ cat /etc/bandit_pass/bandit27
********
```

### 4. Acceso al siguiente nivel
* **Contraseña `bandit27`:** `********`
* **Conexión:** `ssh bandit27@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 27 → 28

> **Objetivo del nivel:** Existe un repositorio Git en `ssh://bandit27-git@bandit.labs.overthewire.org/home/bandit27-git/repo` a través del puerto `2220`. La contraseña del usuario `bandit27-git` es la misma que la del usuario `bandit27`. Desde tu máquina local (no en la máquina de OverTheWire), clona el repositorio y obtén la contraseña para el siguiente nivel.
> **Comandos sugeridos:** `git`

### 1. Clonación local del repositorio Git
Desde la máquina local, clonamos el repositorio remoto por SSH en el puerto `2220` autenticándonos como `bandit27-git` con la contraseña de `bandit27`:

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220\
/home/bandit27-git/repo
...
bandit27-git@bandit.labs.overthewire.org's password: ********
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Recibiendo objetos: 100% (3/3), listo.
```

### 2. Inspección del repositorio y obtención de la contraseña
Renombramos el directorio clonado a `repo28`, accedemos a él, verificamos la presencia del directorio `.git` y el archivo `README` con `ls -la`, y leemos `README` para obtener la contraseña de `bandit28`:

```bash
mv repo repo27
cd repo27
ls -la
drwxr-xr-x eny eny  20 B Fri Dec  4 01:37:04 2026  .
drwxr-xr-x eny eny 102 B Fri Dec  4 01:37:55 2026  ..
drwxr-xr-x eny eny 138 B Fri Dec  4 01:37:04 2026  .git
.rw-r--r-- eny eny  68 B Fri Dec  4 01:37:04 2026  README
cat README
The password to the next level is: ********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit28`:** `********`
* **Conexión:** `ssh bandit28@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 28 → 29

> **Objetivo del nivel:** Existe un repositorio Git en `ssh://bandit28-git@bandit.labs.overthewire.org/home/bandit28-git/repo` a través del puerto `2220`. La contraseña del usuario `bandit28-git` es la misma que la del usuario `bandit28`. Desde tu máquina local (no en la máquina de OverTheWire), clona el repositorio y obtén la contraseña para el siguiente nivel.
> **Comandos sugeridos:** `git`

### 1. Clonación local e inspección inicial de `README.md`
Desde nuestra máquina local, clonamos el repositorio remoto vía SSH en el puerto `2220`, renombramos el directorio a `repo28` e inspeccionamos `README.md`. La contraseña aparece enmascarada con `xxxxxxxxxx`:

```bash
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
Clonando en 'repo'...
...
bandit28-git@bandit.labs.overthewire.org's password: ********
...
mv repo repo28
cd repo28
ls -la
cat README.md
   1   │ # Bandit Notes
   2   │ Some notes for level29 of bandit.
   3   │ 
   4   │ ## credentials
   5   │ 
   6   │ - username: bandit29
   7   │ - password: xxxxxxxxxx
```

### 2. Auditoría del historial de Git (`git log` y `git show`)
Aunque el archivo actual oculta la contraseña, el historial de Git conserva los objetos y *diffs* de *commits* anteriores. Revisamos la bitácora con `git log` y localizamos el *commit* `801b85fdfda35a72bed5cf6fad21fce92d76dcc9` (`fix info leak`), donde se sobrescribió la credencial:

```bash
git log
commit 801b85fdfda35a72bed5cf6fad21fce92d76dcc9 (HEAD -> master, origin/master, origin/HEAD)
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:24 2026 +0000

    fix info leak
...
```

Ejecutamos `git show 801b85fd` para inspeccionar el *diff* exacto de ese *commit* y extraer el valor anterior de `password` antes de ser reemplazado por `xxxxxxxxxx`:

```bash
git show 801b85fd
...
diff --git a/README.md b/README.md
index 42331d9..5c6457b 100644
--- a/README.md
+++ b/README.md
@@ -4,5,5 @@ Some notes for level29 of bandit.
 ## credentials
 
- username: bandit29
-- password: ********
+- password: xxxxxxxxxx
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit29`:** `********`
* **Conexión:** `ssh bandit29@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 29 → 30

> **Objetivo del nivel:** Existe un repositorio Git en `ssh://bandit29-git@bandit.labs.overthewire.org/home/bandit29-git/repo` a través del puerto `2220`. La contraseña del usuario `bandit29-git` es la misma que la del usuario `bandit29`. Desde tu máquina local (no en la máquina de OverTheWire), clona el repositorio y obtén la contraseña para el siguiente nivel.
> **Comandos sugeridos:** `git`

### 1. Clonación local e inspección en la rama `master`
Desde nuestra máquina local, clonamos el repositorio remoto vía SSH en el puerto `2220`, renombramos el directorio a `repo29` e inspeccionamos `README.md`. En la rama principal (`master`), el campo `password` muestra el mensaje `<no passwords in production!>` y el historial de `master` solo refleja ajustes sobre el nombre de usuario:

```bash
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
Clonando en 'repo'...
...
bandit29-git@bandit.labs.overthewire.org's password: ********
...
mv repo repo29
cd repo29
ls -la
cat README.md
   1   │ # Bandit Notes
   2   │ Some notes for bandit30 of bandit.
   3   │ 
   4   │ ## credentials
   5   │ 
   6   │ - username: bandit30
   7   │ - password: <no passwords in production!>
```

```bash
git log
commit 9be4958108e5abc1e37562694a53259b1015271e (HEAD -> master, origin/master, origin/HEAD)
Author: Ben Dover <noone@overthewire.org>
Date:   Sun Oct 25 13:37:25 2026 +0000

    fix username
...
git show 9be49581
...
diff --git a/README.md b/README.md
index 2da2f39..1af21d3 100644
--- a/README.md
+++ b/README.md
@@ -3,6 +3,6 @@ Some notes for bandit30 of bandit.
 
 ## credentials
 
-- username: bandit29
+- username: bandit30
- password: <no passwords in production!>
```

### 2. Exploración de ramas remotas y obtención de la contraseña en `dev`
Listamos todas las ramas locales y remotas con `git branch -a` y descubrimos las ramas remotas `remotes/origin/dev` y `remotes/origin/sploits-dev`. Cambiamos a `dev` con `git checkout dev`, revisamos su historial con `git log` y leemos `README.md` para encontrar la contraseña de `bandit30`:

```bash
git branch -a
- master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
  remotes/origin/sploits-dev
git checkout dev
Rama 'dev' configurada para hacer seguimiento a la rama remota 'dev' de 'origin'.
Cambiado a nueva rama 'dev'
git log
commit 8ec20d1b06a44f0273bc6f1871f3ce73d569fed0 (HEAD -> dev, origin/dev)
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:26 2026 +0000

    add data needed for development
...
cat README.md
   1   │ # Bandit Notes
   2   │ Some notes for bandit30 of bandit.
   3   │ 
   4   │ ## credentials
   5   │ 
   6   │ - username: bandit30
   7   │ - password: ********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit30`:** `********`
* **Conexión:** `ssh bandit30@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 30 → 31

> **Objetivo del nivel:** Existe un repositorio Git en `ssh://bandit30-git@bandit.labs.overthewire.org/home/bandit30-git/repo` a través del puerto `2220`. La contraseña del usuario `bandit30-git` es la misma que la del usuario `bandit30`. Desde tu máquina local (no en la máquina de OverTheWire), clona el repositorio y obtén la contraseña para el siguiente nivel.
> **Comandos sugeridos:** `git`

### 1. Clonación local e inspección inicial del repositorio
Desde nuestra máquina local, clonamos el repositorio remoto vía SSH en el puerto `2220`, renombramos el directorio a `repo30` e inspeccionamos `README.md`, que solo contiene un mensaje de señuelo (`just an epmty file... muahaha`):

```bash
git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo
Clonando en 'repo'...
...
bandit30-git@bandit.labs.overthewire.org's password: ********
...
mv repo repo30
cd repo30
ls -la
cat README.md
   1   │ just an epmty file... muahaha
```

### 2. Inspección de etiquetas de Git (`git tag` y `git show`)
Tras revisar la estructura habitual sin hallar la credencial en el árbol de trabajo directo, listamos las etiquetas (*tags*) del repositorio con `git tag` y localizamos la etiqueta `secret`. Al inspeccionar el objeto referenciado por ella con `git show secret`, obtenemos la contraseña de `bandit31`:

```bash
git tag
secret
git show secret
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit31`:** `********`
* **Conexión:** `ssh bandit31@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 31 → 32

> **Objetivo del nivel:** Existe un repositorio Git en `ssh://bandit31-git@bandit.labs.overthewire.org/home/bandit31-git/repo` a través del puerto `2220`. La contraseña del usuario `bandit31-git` es la misma que la del usuario `bandit31`. Desde tu máquina local (no en la máquina de OverTheWire), clona el repositorio y obtén la contraseña para el siguiente nivel.
> **Comandos sugeridos:** `git`

### 1. Clonación local e inspección de instrucciones en `README.md`
Desde nuestra máquina local, clonamos el repositorio remoto vía SSH en el puerto `2220`, renombramos el directorio a `repo31` e inspeccionamos `README.md`. El archivo indica crear y enviar un archivo llamado `key.txt` con el contenido `'May I come in?'` en la rama `master`:

```bash
git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo
Clonando en 'repo'...
...
bandit31-git@bandit.labs.overthewire.org's password: ********
...
mv repo repo31
cd repo31
ls -la
cat README.md
   1   │ This time your task is to push a file to the remote repository.
   2   │ 
   3   │ Details:
   4   │     File name: key.txt
   5   │     Content: 'May I come in?'
   6   │     Branch: master
```

### 2. Preparación de `key.txt`, *commit* y *push* hacia `origin master`
Creamos `key.txt` con el contenido `May I come in?` y usamos `git add -f key.txt` para forzar su inclusión en el *staging area* (en caso de que `.gitignore` excluya archivos `*.txt` o similares). Configuramos `user.name` y `user.email` en el repositorio local, confirmamos los cambios con `git commit` y ejecutamos `git push -u origin master`:

```bash
nano key.txt
cat key.txt
   1   │ May I come in?
git branch
- master
git add -f key.txt
git status
En la rama master
Tu rama está actualizada con 'origin/master'.

Cambios a ser confirmados:
  (usa "git restore --staged <archivo>..." para sacar del área de stage)
	nuevo archivo:  key.txt
```

Paso Extra: simulamos ser el mismo Author de los commits (Author: Ben Dover <noone@overthewire.org>)

```bash
❯ git log
commit a66084e2396938729356e651c5be42f9d172e645 (HEAD -> master, origin/master, origin/HEAD)
Author: Ben Dover <noone@overthewire.org>
Date:   Sun Oct 25 13:37:30 2026 +0000

    initial commit
git config user.name "Ben Dover"
git config user.email "noone@overthewire.org"
```

Subimos los cambios:

```bash
git commit -m "May I come in?"
[master f09df48] May I come in?
 1 file changed, 1 insertion(+)
 create mode 100644 key.txt
git push -u origin master
...
bandit31-git@bandit.labs.overthewire.org's password: ********
...
remote: ### Attempting to validate files... ####
remote: 
remote: .oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.
remote: 
remote: Well done! Here is the password for the next level:
remote: ******** 
remote: 
remote: .oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.
remote: 
To ssh://bandit.labs.overthewire.org:2220/home/bandit31-git/repo
 ! [remote rejected] master -> master (pre-receive hook declined)
error: falló el push de algunas referencias a 'ssh://bandit.labs.overthewire.org:2220/home/bandit31-git/repo'
```

### 3. Análisis del *pre-receive hook* y acceso al siguiente nivel
Al recibir el *push*, el *hook* del lado del servidor valida `key.txt` y su contenido en la rama `master`, imprime en la salida remota la contraseña de `bandit32` y luego rechaza la referencia (`pre-receive hook declined`) para mantener intacto el repositorio del nivel.

* **Contraseña `bandit32`:** `********`
* **Conexión:** `ssh bandit32@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 32 → 33

> **Objetivo del nivel:** Después de todo este tema de Git, es hora de otro escape. ¡Buena suerte!
> **Comandos sugeridos:** `sh`, `man`

### 1. Conexión y diagnóstico del *Uppercase Shell*
Al iniciar sesión como `bandit32`, nos recibe un entorno restringido (`WELCOME TO THE UPPERCASE SHELL`) que convierte toda entrada alfabética a mayúsculas antes de pasarla a `sh`, provocando que comandos estándar como `whoami` o `/bin/bash` fallen al buscar `WHOAMI` o `/BIN/BASH`:

```bash
sshpass -p '********' ssh bandit32@bandit.labs.overthewire.org -p 2220
WELCOME TO THE UPPERCASE SHELL
>> whoami
sh: 1: WHOAMI: Permission denied
>> /bin/bash
sh: 1: /BIN/BASH: not found
```

### 2. Escape mediante el parámetro especial `$0` y obtención de la contraseña
Dado que el filtro solo transforma letras a mayúsculas y no altera símbolos ni dígitos, enviamos `$0` (el parámetro posicional de `sh` que almacena el nombre/ruta del propio intérprete en ejecución, típicamente `sh` o `/bin/sh`). Al evaluarse sin conversión de mayúsculas, se lanza una instancia limpia de `sh` con los privilegios efectivos de `bandit33`, permitiéndonos leer `/etc/bandit_pass/bandit33`:

```bash
>> $0
$ whoami
bandit33
$ cat /etc/bandit_pass/bandit33
********
```

### 3. Acceso al siguiente nivel
* **Contraseña `bandit33`:** `********`
* **Conexión:** `ssh bandit33@bandit.labs.overthewire.org -p 2220`

---

## Bandit Nivel 33 → 34

> **Objetivo del nivel:** Por el momento, el nivel `34` aún no existe.

### 1. Conexión y revisión del directorio *home* de `bandit33`
Al iniciar sesión como `bandit33` (con la contraseña obtenida en el nivel anterior) y listar el directorio *home* con `ls -la`, encontramos el archivo `README.txt` (`430` bytes, permisos `-rw-------`) propiedad de `bandit33`:

```bash
sshpass -p '********' ssh bandit33@bandit.labs.overthewire.org -p 2220
bandit33@bandit:~$ ls -la
-rw-------   1 bandit33 bandit33  430 Oct 25 13:37 README.txt
```

### 2. Lectura de `README.txt` y cierre de Bandit
Leemos `README.txt` con `cat` y confirmamos que `bandit33` marca el final vigente del *wargame* Bandit, con el aviso de que futuros niveles podrán añadirse más adelante y la invitación a continuar con otros *wargames* de OverTheWire:

```bash
bandit33@bandit:~$ cat README.txt
Congratulations on solving the last level of this game!

At this moment, there are no more levels to play in this game. However, we are constantly working
on new levels and will most likely expand this game with more levels soon.
Keep an eye out for an announcement on our usual communication channels!
In the meantime, you could play some of our other wargames.

If you have an idea for an awesome new level, please let us know!
```

### 3. Estado del *wargame*
* **Nivel actual alcanzado:** `bandit33` (último nivel disponible en este momento).

---
