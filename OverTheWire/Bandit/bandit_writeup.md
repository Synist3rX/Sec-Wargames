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
