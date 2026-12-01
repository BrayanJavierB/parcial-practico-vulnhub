# 01 · Laboratorio y red aislada

Documentación del montaje del entorno de laboratorio, siguiendo los 5 pasos indicados en el curso: VirtualBox, Kali Linux, máquina objetivo, red aislada e instantáneas.

## 1. Descarga de la máquina objetivo

Se descargó la máquina **Basic Pentesting: 1** desde su página oficial en VulnHub:
🔗 https://www.vulnhub.com/entry/basic-pentesting-1,216/

- **Archivo:** `basic_pentesting_1.ova` (2.6 GB)
- **Autor:** Josiah Pierce
- **Fecha de lanzamiento:** 8 de diciembre de 2017

![Página de descarga de Basic Pentesting 1 en VulnHub](capturas/00-descarga-vulnhub.png)
*Figura 1. Página oficial de descarga de la máquina en VulnHub.*

## 2. Hipervisor y máquina atacante

- **Hipervisor:** VirtualBox.
- **Máquina atacante:** Kali Linux, importada como imagen oficial lista para VirtualBox.

## 3. Importación de la máquina objetivo

Se importó el archivo `.ova` mediante **Archivo → Importar servicio virtualizado** en VirtualBox. La máquina quedó registrada internamente con el nombre **`csec`**.

![Máquina csec importada en VirtualBox, configuración de red](capturas/01-virtualbox-csec-importada.png)
*Figura 2. Máquina `csec` (Basic Pentesting 1) ya importada, con el Adaptador 1 configurado en modo "Adaptador sólo anfitrión".*

## 4. Configuración de red aislada

Se configuró una red **Host-Only** exclusiva para el laboratorio, de modo que la máquina objetivo no tuviera salida a internet y solo pudiera comunicarse con la máquina atacante.

| Máquina | Adaptador 1 | Adaptador 2 |
|---|---|---|
| **csec** (Basic Pentesting 1) | Solo anfitrión (VirtualBox Host-Only Ethernet Adapter) | — |
| **Kali Linux** | NAT (solo para actualizar paquetes) | Solo anfitrión (misma red que csec) |

![Adaptador 1 de Kali en modo NAT](capturas/02-red-kali-adaptador-nat.png)
*Figura 3. Adaptador 1 de Kali en modo Red NAT, usado únicamente para actualizaciones.*

## 5. Direccionamiento IP obtenido

Una vez encendidas ambas máquinas, se confirmaron las siguientes direcciones IP dentro de la red Host-Only `192.168.56.0/24`:

| Máquina | Interfaz | IP asignada |
|---|---|---|
| Kali Linux | `eth1` | `192.168.56.103` |
| csec (Basic Pentesting 1) | `eth0` (Wired) | `192.168.56.101` |

```
$ dhclient eth1
$ ip a show eth1
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    link/ether 08:00:27:32:ed:69 brd ff:ff:ff:ff:ff:ff
    inet 192.168.56.103/24 brd 192.168.56.255 scope global dynamic eth1
```

![Kali con IP 192.168.56.103 en eth1](capturas/04-kali-ip-eth1.png)
*Figura 4. Confirmación de la IP de Kali (192.168.56.103) en la interfaz Host-Only.*

![csec con IP 192.168.56.101](capturas/05-csec-ip-192-168-56-101.png)
*Figura 5. Confirmación de la IP de csec (192.168.56.101) desde el panel Network de la propia máquina.*

## 6. Máquinas en ejecución

![csec corriendo](capturas/03a-csec-corriendo.png)
*Figura 6. Máquina objetivo (csec) en ejecución.*

![Kali corriendo](capturas/03b-kali-corriendo.png)
*Figura 7. Máquina atacante (Kali Linux) en ejecución, con terminal lista para trabajar.*

## 7. Verificación de aislamiento

Desde una terminal dentro de la VM **csec**, se confirmó que no hay salida a internet:

```
$ ping -c 3 8.8.8.8
connect: Network is unreachable
```

![Ping fallido desde csec hacia internet](capturas/06-ping-fallido-csec.png)
*Figura 8. Verificación de aislamiento: `csec` no tiene salida a internet (`Network is unreachable`).*

Desde **Kali**, en cambio, el `ping` a internet sí debe funcionar (por el adaptador NAT):

```
$ ping -c 3 8.8.8.8
64 bytes from 8.8.8.8: icmp_seq=1 ttl=64 time=13.5 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=64 time=17.6 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=64 time=14.6 ms
```

## 8. Instantáneas

Se tomó una instantánea **"Lab limpio"** en VirtualBox para ambas máquinas (`csec` y `Kali linux`), de modo que el laboratorio pueda restaurarse a su estado inicial, previo a cualquier explotación, en caso de ser necesario.

![Instantánea "Lab limpio" tomada para csec y Kali linux](capturas/07-instantanea-lab-limpio.png)
*Figura 9. Instantánea "Lab limpio" confirmada para ambas máquinas virtuales.*
