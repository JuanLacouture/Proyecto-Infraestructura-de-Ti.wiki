---

## Implementación para Tacos de Birria Solutions

### Introducción

Tacos de Birria Solutions, empresa mexicana con presencia en toda América Latina y dedicada a servicios de outsourcing de TI para el sector restaurantero, ha confiado en nuestros equipos para diseñar e implementar su nueva infraestructura tecnológica.

El proyecto contempla el despliegue de soluciones **robustas, seguras y escalables** que integren servicios como:
- Sistema de tickets de soporte  
- IVR para atención telefónica  
- Sitio web corporativo  
- Correo electrónico interno  
- LMS en la nube  
- Esquema de red segmentado con control de acceso  
- Monitoreo de servidores  
- Autenticación centralizada con políticas de seguridad definidas

La implementación abarcará tanto entornos **locales (on-premise)** como en la **nube**, asegurando conectividad, disponibilidad y cumplimiento de los requisitos técnicos y de seguridad establecidos.

El entregable inicial consiste en:
- Un **diagrama de arquitectura** con todos los servidores, servicios y direcciones IP privadas.  
- Una **tabla detallada** de cada componente.

---

## Objetivos y alcance

- **Funcionales:** Autenticación centralizada (AD), correo interno, web corporativa, IVR, sistema de tickets, LMS, monitoreo.  
- **No funcionales:** Seguridad (segmentación, GPO, filtrado), disponibilidad, escalabilidad, observabilidad (logs/alertas), cifrado TLS en servicios expuestos.  
- **Fuera de alcance:** Soluciones **SaaS** (se permiten **IaaS/PaaS**), recepción de correo desde dominios externos.

---

## Supuestos y restricciones

- 10.000+ usuarios con crecimiento proyectado del 20% en 5 años.  
- Equipos cliente: Windows 11/10 Pro; servidores: Windows Server 2019/2022 y Linux.  
- Se adquiere **dominio externo** para servicios expuestos y **certificados TLS** de CA reconocida.  
- Las **IPs privadas** definidas **permanecen** durante todo el proyecto.

---

## Elección de la Red IP – Justificación Técnica

Al diseñar una infraestructura tecnológica para una organización con más de **10.000 empleados**, es fundamental usar direcciones IP **privadas** porque:

- No consumen espacio del Internet público (IPv4 global)
- Son ideales para entornos empresariales internos
- Solo pueden accederse desde dentro de la red o mediante túneles/VPNs

La dirección privada elegida proviene del rango:

10.0.0.0/8 → Clase A privada

Este rango abarca desde `10.0.0.0` hasta `10.255.255.255` y permite crear **más de 16 millones de IPs únicas**. Es ideal para empresas de gran tamaño como Tacos de Birria Solutions.

---

## Asignación de Subredes

Para controlar el tráfico, aplicar filtros, políticas de seguridad y distribuir servicios, se dividió la red principal (`10.0.0.0/8`) en varias **subredes**, cada una con una máscara (`CIDR`) diferente, dependiendo de cuántos hosts se necesitan.

#### 1. **Zona LAN para empleados**:
- Se necesita una subred amplia, ya que podrían conectarse computadoras, impresoras, teléfonos IP, IoT, etc.
- Se eligió `/16` → esto permite **65,534 hosts únicos**
- **Subred resultante**: `10.10.0.0/16`

#### 2. **Zona DMZ (servidores públicos expuestos)**:
- Solo unos pocos servidores estarán visibles desde Internet (web, IVR, tickets).
- Se eligió `/24` → suficiente para **254 hosts**
- **Subred resultante**: `10.20.0.0/24`

#### 3. **Zona de servidores internos (backend)**:
- Aquí estarán Active Directory, correo, base de datos, monitoreo, etc.
- Se espera menos de 100 servidores, pero con espacio para crecer.
- Se eligió `/24` → 254 hosts
- **Subred resultante**: `10.30.0.0/24`

#### 4. **Zona de administración**:
- Para conexiones remotas seguras de los administradores (SSH o RDP)
- Solo se requieren pocos hosts, por lo que usamos una subred muy pequeña
- Se eligió `/28` → solo **14 hosts útiles**
- **Subred resultante**: `10.40.0.0/28`

#### 5. **Zona de nube (referencial para el LMS)**:
- Aunque el LMS está en la nube, se le asigna una IP privada simulada para mantener la documentación coherente
- Se eligió `/24` también
- **Subred resultante**: `10.50.0.0/24`

---

## Subredes asignadas

| Zona                    | Subred CIDR     | Rango de IPs                 | Hosts disponibles | Uso principal                            |
|-------------------------|-----------------|------------------------------|-------------------|------------------------------------------|
| LAN empleados           | `10.10.0.0/16`  | `10.10.0.1 – 10.10.255.254`  | 65,534            | PCs, impresoras, teléfonos IP, etc.      |
| Zona DMZ (expuestos)    | `10.20.0.0/24`  | `10.20.0.1 – 10.20.0.254`    | 254               | Web, IVR, Tickets                        |
| Servidores internos     | `10.30.0.0/24`  | `10.30.0.1 – 10.30.0.254`    | 254               | AD, correo, DB, monitoreo                |
| Zona de administración  | `10.40.0.0/28`  | `10.40.0.1 – 10.40.0.14`     | 14                | Solo administradores (RDP / SSH)         |
| Nube (referencia LMS)   | `10.50.0.0/24`  | `10.50.0.1 – 10.50.0.254`    | 254               | LMS (simulado en nube con IP privada)    |

> **Notas de diseño**
> - `/16` en LAN asegura capacidad para 10k+ dispositivos y crecimiento.  
> - `/24` para DMZ e internos simplifica control y listas de acceso.  
> - `/28` administración minimiza superficie y reduce riesgos.

---
## Topología de red

Tomando en cuenta las zonas y subredes definidas previamente, decidimos modelar en Cisco Packet Tracer.

<img width="1378" height="600" alt="image" src="https://github.com/user-attachments/assets/54c202c9-4eac-4424-bba4-6058cdf9a000" />

La topología propuesta organiza la red en segmentos separados para garantizar seguridad y disponibilidad en la organización. El router WAN conecta todas las zonas internas con el firewall perimetral, el cual aplica políticas para negar o aceptar trafico de Internet, protegiendo los servidores de la DMZ (web, tickets e IVR) y los servicios críticos de la LAN de empleados, que cuenta con un direccionamiento amplio para más de 10.000 dispositivos. Tambien, los servidores internos (AD, correo, base de datos, monitoreo, archivos y DNS/DHCP) están aislados en una subred dedicada, mientras que la zona de administración segura limita a muy pocos hosts el acceso RDP/SSH para tareas de gestión, reduciendo la superficie de ataque.

## Tabla de servidores con direccionamiento completo

### Servidor 1: Active Directory
- **Nombre:** SRVAD001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.10`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254` (254 hosts)  
- **Rol:** Autenticación de usuarios, aplicación de políticas (GPO)  
- **Observación:** Controla acceso y aplica GPO a todos los equipos.

---

### Servidor 2: Sistema de Tickets
- **Nombre:** SRVTCK001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.20.0.10`  
- **Subred:** `10.20.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.20.0.1 – 10.20.0.254`  
- **Rol:** Gestión de tickets (nivel 1 y 2)  
- **Observación:** Accesible desde Internet; clientes crean/consultan tickets.

---

### Servidor 3: IVR (Respuesta de Voz)
- **Nombre:** SRVIVR001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.20.0.20`  
- **Subred:** `10.20.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.20.0.1 – 10.20.0.254`  
- **Rol:** Redirección de llamadas (ventas, soporte, etc.)  
- **Observación:** Menú grabado con enrutamiento automático.

---

### Servidor 4: Sitio Web (CMS)
- **Nombre:** SRVWEB001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.20.0.30`  
- **Subred:** `10.20.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.20.0.1 – 10.20.0.254`  
- **Rol:** Sitio web informativo de la empresa  
- **Observación:** CMS local; expuesto con HTTPS.

---

### Servidor 5: Correo Interno
- **Nombre:** SRVMAIL001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.20`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** Servidor de correo interno (saliente)  
- **Observación:** Envío a dominios internos y externos; **no** recibe desde externos.

---

### Servidor 6: LMS (Sistema de Aprendizaje)
- **Nombre:** SRVLMS001  
- **Ubicación:** Cloud  
- **Tipo:** Instancia (PaaS)  
- **IP asignada (ref):** `10.50.0.10`  
- **Subred:** `10.50.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.50.0.1 – 10.50.0.254`  
- **Rol:** Plataforma de capacitación en línea  
- **Observación:** Acceso web autenticado para empleados.

---

### Servidor 7: Base de Datos
- **Nombre:** SRVDB001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.30`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** Almacenamiento de datos críticos (tickets, usuarios, logs)  
- **Observación:** No expuesto a Internet; acceso solo desde apps autorizadas.

---

### Servidor 8: NOC / Monitoreo
- **Nombre:** SRVNOC001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.40`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** Centro de Operaciones de Red (NOC)  
- **Observación:** Métricas, alertas y paneles para todos los servidores.

---

### Servidor 9: Servidor de Archivos
- **Nombre:** SRVFTP001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.50`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** Repositorio FTP/SMB de instaladores  
- **Observación:** Uso exclusivo de soporte técnico.

---

### Servidor 10: DNS / DHCP (servidor dedicado)
- **Nombre:** SRVDNS001  
- **Ubicación:** On-premise  
- **Tipo:** **Físico dedicado**  
- **IP asignada:** `10.30.0.60`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** DNS y DHCP  
- **Observación:** Servicio crítico y estable; resguardo en sala de servidores.

---

## Resumen de servidores

| Nombre del servidor | Expuesto en | Tipo             | Dirección IP | Rol del servidor     | Observaciones                                                                 |
|---------------------|-------------|------------------|--------------|----------------------|-------------------------------------------------------------------------------|
| SRVAD001            | On-premise  | Máquina virtual  | 10.30.0.10   | Directorio activo    | Gestiona usuarios, contraseñas y aplica GPO.                                 |
| SRVTCK001           | On-premise  | Máquina virtual  | 10.20.0.10   | Sistema de tickets   | Permite a clientes crear y consultar tickets de soporte.                     |
| SRVIVR001           | On-premise  | Máquina virtual  | 10.20.0.20   | IVR                  | Redirecciona llamadas entrantes con menú automatizado.                       |
| SRVWEB001           | On-premise  | Máquina virtual  | 10.20.0.30   | Sitio web CMS        | Información corporativa en LATAM; HTTPS.                                     |
| SRVMAIL001          | On-premise  | Máquina virtual  | 10.30.0.20   | Correo interno       | Envío interno/externo; sin recepción desde externos.                         |
| SRVLMS001           | Cloud       | Instancia PaaS   | 10.50.0.10   | LMS                  | Plataforma en la nube para capacitación.                                     |
| SRVDB001            | On-premise  | Máquina virtual  | 10.30.0.30   | Base de datos        | Datos críticos (tickets, usuarios, logs).                                    |
| SRVNOC001           | On-premise  | Máquina virtual  | 10.30.0.40   | Monitoreo (NOC)      | Supervisión de CPU, RAM, disco y red.                                        |
| SRVFTP001           | On-premise  | Máquina virtual  | 10.30.0.50   | Servidor de archivos | Distribución de software vía FTP/SMB.                                        |
| SRVDNS001           | On-premise  | Físico dedicado  | 10.30.0.60   | DNS/DHCP             | Asigna IPs y resuelve nombres; servicio crítico.                             |

---

## Políticas de seguridad y GPO

- Deshabilitar **Panel de control** (usuarios normales).  
- Cambiar **fondo de pantalla** (todos).  
- Deshabilitar **CMD** (usuarios normales).  
- Restringir **instalación de software** (solo soporte).  
- Deshabilitar **cuenta de invitado** (todos).  
- Contraseñas: **mínimo 10** caracteres y **complejidad** (mayúsculas, minúsculas, números, especiales).  
- **Bloqueo** tras 3 intentos fallidos; **solo soporte** desbloquea.  
- Software autorizado alojado en **SRVFTP001** accesible por **SMB/FTP**.

---

## Controles de acceso y segmentación (baseline de firewall)

| Origen → Destino        | Puertos / Protocolo             | Motivo                                           |
|-------------------------|----------------------------------|--------------------------------------------------|
| Internet → DMZ (WEB/TCK)| 80, **443** (TCP)               | Acceso público a web y tickets (TLS).            |
| Admin (`10.40.0.0/28`) → Servidores | **3389**/TCP (RDP), **22**/TCP (SSH) | Administración controlada.                       |
| DMZ (WEB/TCK) → BD      | 5432 (PostgreSQL) / 3306 (MySQL) | Acceso app→BD, **solo** orígenes/puertos necesarios. |
| LAN → DNS/DHCP          | 53/UDP/TCP, 67–68/UDP           | Resolución y asignación dinámica de IP.          |
| LAN → Correo (saliente) | 587/TCP (SMTP submission)        | Envío externo autenticado; bloquear SMTP entrante. |
| LAN ↔ NOC               | 9100/UDP, 161/UDP (SNMP), 5665/TCP | Telemetría/sondas de monitoreo.                 |
| SMB interno             | 445/TCP                          | Solo entre **soporte** y **SRVFTP001**.          |

> **Bloquear por defecto** todo tráfico no especificado (política *deny-all*).

---

## Monitoreo, logging y respaldo

- **NOC (SRVNOC001):** métricas (CPU/RAM/disk/net), alertas y paneles; syslog centralizado.  
- **Backups:** BD y configs críticas (AD, DNS/DHCP, correo, web) con retención 7-30-90 (diaria/semanal/mensual).  
- **Pruebas de restauración** trimestrales; **documentar RPO/RTO** por servicio.

---

## Dominio y certificados

- Registrar dominio externo (p. ej., `tacosbirria.solutions`).  
- Publicar registros `A/AAAA`, `CNAME` y `MX` (este último **solo** para correo saliente según política).  
- **TLS** con certificados de **CA reconocida** para todos los servicios expuestos (web/tickets/IVR si aplica).  
- Renovación automática y *hardening* (TLS 1.2+).

---

## Presentacion
https://www.canva.com/design/DAGwd0-MRgw/Ck7o3zpEX_h7Hy5aA9IINQ/edit?utm_content=DAGwd0-MRgw&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

--

## Referencias

* Calculadora de subred IP para IPv4. (n.d.). Site24x7.com. Retrieved August 12, 2025. https://www.site24x7.com/es/tools/ipv4-subredes-calculadora.html 
* “Tivoli Network Manager IP Edition,” Ibm.com, 21-Jan-2025. [Online]. Available: https://www.ibm.com/docs/es/networkmanager/4.2.0?topic=translation-private-address-ranges. [Accessed: 19-Aug-2025].
* “Basic firewall configuration in Cisco packet tracer,” GeeksforGeeks, 28-Jun-2022. [Online]. Available: https://www.geeksforgeeks.org/computer-networks/basic-firewall-configuration-in-cisco-packet-tracer/. [Accessed: 19-Aug-2025].
--

## Comentarios extras

Todos los integrantes del grupo participaron de forma equitativa, asumiendo responsabilidades en diseño de red, configuración de servidores, documentación y validación. Gracias al trabajo colaborativo y a una comunicación constante, se logró un avance sólido del proyecto y entregables de alta calidad para este primer corte.


