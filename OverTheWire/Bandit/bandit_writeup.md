# 🏴‍☠️ OverTheWire — Bandit (Writeup)

**Bandit** es el wargame introductorio de **OverTheWire**, diseñado para principiantes que buscan dominar los fundamentos de la línea de comandos de Linux necesarios antes de abordar retos más avanzados.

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
