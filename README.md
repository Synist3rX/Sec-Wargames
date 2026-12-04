# 🛡️ Wargames & CTF Writeups

Bitácora técnica y documentación paso a paso sobre la resolución de wargames y desafíos de ciberseguridad. Cada documento sigue una metodología estructurada enfocada en el reconocimiento, análisis de binarios, explotación y escalada de privilegios en entornos Linux.

> **Nota sobre spoilers:** Siguiendo las políticas de plataformas como OverTheWire, las credenciales y banderas (*flags*) finales han sido censuradas (`********`) para preservar el reto y centrar la documentación en el proceso técnico.

---

## 📊 Progreso de Wargames

| Plataforma | Documentación | Enfoque Principal | Progreso | Wargame |
| :--- | :--- | :--- | :--- | :--- |
| **OverTheWire** | **[Leviathan](./OverTheWire/Leviathan/leviathan_writeup.md)** | Abuso de binarios SUID, `ltrace`, *symlinks*, inyección de comandos | **Completado (7/7)** | **[`Leviathan`](https://overthewire.org/wargames/leviathan/)** |
| **OverTheWire** | **[Bandit](./OverTheWire/Bandit/bandit_writeup.md)** | Fundamentos Linux, SSH, permisos, scripting en Bash | **Completo (33/33)** | **[`Bandit`](https://overthewire.org/wargames/bandit/)** |
| **OverTheWire** | **Natas** | Seguridad web, HTTP, PHP, inyección SQL/XSS | Próximamente | `—` |

---

## 📁 Estructura del Repositorio

```text
wargames/
├── overthewire/
│   └── leviathan/
│       └── leviathan_writeup.md
└── README.md
```

---

## 📝 Metodología de Documentación

Todos los niveles se documentan bajo un formato uniforme dividido en cuatro fases:

1. **Reconocimiento:** Inspección inicial del entorno, permisos de archivos (`ls -la`), tipo de binario (`file`) y cadenas legibles (`strings`).
2. **Análisis:** Trazado dinámico de llamadas a librerías (`ltrace`) y llamadas al sistema (`strace`) para identificar fallos lógicos o validación insegura.
3. **Explotación:** Construcción del vector de ataque (manipulación de rutas, *symlinks*, fuerza bruta automatizada o abuso de permisos SUID).
4. **Acceso:** Validación de privilegios obtenidos (`whoami`) y transición al siguiente nivel.

---

## 🛠️ Herramientas Frecuentes

* **Análisis y Depuración:** `file`, `strings`, `ltrace`, `strace`, `objdump`, `gdb`
* **Administración y Redes:** `ssh`, `nc` (netcat), `find`, `chmod`, `ln`, `mktemp`
* **Procesamiento y Scripting:** `bash`, `python3`, `grep`, `awk`, `sed`, `cut`

---

## 📄 Licencia

Este repositorio se comparte exclusivamente con fines educativos y de aprendizaje en seguridad informática.