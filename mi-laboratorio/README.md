# Mi Laboratorio — Parcial Práctico de Ética del Hacking

Repositorio de evidencias del **parcial práctico** de la asignatura *Ética del Hacking*: un laboratorio único con una máquina de [VulnHub](https://www.vulnhub.com/), ejecutado en un entorno aislado con VirtualBox, siguiendo una metodología de 5 fases.

## 📌 Datos del ejercicio

- **Estudiante:** Brayan Javier Becerra Sandoval
- **Asignatura:** Ética del Hacking
- **Docente:** Julián Barney Jaimes Rincón
- **Máquina objetivo:** [Basic Pentesting: 1](https://www.vulnhub.com/entry/basic-pentesting-1,216/) (VulnHub), autor Josiah Pierce
- **Herramientas:** VirtualBox, Kali Linux, Nmap, Searchsploit, Metasploit Framework
- **Resultado:** acceso remoto con privilegios de **root**, mediante la explotación del backdoor de ProFTPD 1.3.3c (CVE-2010-4221)

## 📂 Contenido de este repositorio

| Archivo | Contenido |
|---|---|
| [`01-laboratorio-red-aislada.md`](01-laboratorio-red-aislada.md) | Cómo se armó el laboratorio: VirtualBox, Kali, importación de la VM objetivo y configuración de la red Host-Only aislada. |
| [`02-basic-pentesting-1.md`](02-basic-pentesting-1.md) | Bitácora técnica completa del ataque: descubrimiento, enumeración, búsqueda de exploit, explotación y confirmación de acceso root. |
| [`capturas/`](capturas/) | Todas las capturas de pantalla del proceso, en orden cronológico. |
| [`scan_completo.txt`](scan_completo.txt) | Salida completa de `nmap -p- -sS -T4` (los 65535 puertos), en texto plano. |
| [`scan_versiones.txt`](scan_versiones.txt) | Salida de `nmap -sV -sC` sobre los puertos abiertos (21, 22, 80), en texto plano. |

## 📄 Informe técnico

El informe técnico completo (resumen ejecutivo, alcance, metodología, hallazgos con severidad CVSS, evidencias, mitigaciones y conclusiones) está disponible en este mismo repositorio: [Informe_Tecnico_BasicPentesting1.docx](Informe_Tecnico_BasicPentesting1.docx).

## 🎥 Video

Enlace al video de sustentación/ejecución: https://drive.google.com/file/d/1vUDwEfM9GOumhp8Hq7_4IWpFaQqWHMpH/view?usp=sharing 

## ⚖️ Alcance y ética

Este laboratorio se ejecutó exclusivamente sobre una máquina virtual intencionalmente vulnerable, descargada de forma oficial desde VulnHub, dentro de una red aislada tipo *Host-Only* sin salida a internet. No se atacó ningún equipo real ni infraestructura ajena al laboratorio académico.
