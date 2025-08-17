

# Proyecto Infraestructura de TI | 2025-2

**Equipo:**  
Juan José Cárdenas, Juan Andrés Lacouture, Andrés Felipe Sánchez,  
Santiago Soler, Santiago Prieto y Andrés Azcona

**Profesor:**  
Sergio Esteban Quevedo García

**Universidad de la Sabana**

<!-- Si deseas incluir el escudo, ajusta la ruta del archivo -->
<!-- <img src="./ab15f67a-2f9d-4116-bd73-f201bbd77b2f.png" alt="Universidad de La Sabana" width="200"/> -->

</div>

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

## 🌐 Elección de la red IP – justificación general

Para soportar **>10.000** usuarios y dispositivos con margen de crecimiento y buena segregación, se selecciona red privada **clase A**:

- **Red base general:** `10.0.0.0/8`

Desde ella se derivan subredes por zona (LAN, DMZ, servidores internos, administración y nube), equilibrando **capacidad**, **seguridad** y **operabilidad**.

---

## 🖧 Subredes asignadas

| Zona                    | Subred CIDR     | Máscara             | Rango de IPs                 | Hosts disp. | Uso principal                            |
|-------------------------|-----------------|---------------------|------------------------------|-------------|------------------------------------------|
| LAN empleados           | `10.10.0.0/16`  | `255.255.0.0`       | `10.10.0.1 – 10.10.255.254`  | 65.534      | PCs, impresoras, teléfonos IP, etc.      |
| Zona DMZ (expuestos)    | `10.20.0.0/24`  | `255.255.255.0`     | `10.20.0.1 – 10.20.0.254`    | 254         | Web, IVR, Tickets                        |
| Servidores internos     | `10.30.0.0/24`  | `255.255.255.0`     | `10.30.0.1 – 10.30.0.254`    | 254         | AD, correo, BD, monitoreo                |
| Zona de administración  | `10.40.0.0/28`  | `255.255.255.240`   | `10.40.0.1 – 10.40.0.14`     | 14          | Solo administradores (RDP/SSH)           |
| Nube (ref. LMS)         | `10.50.0.0/24`  | `255.255.255.0`     | `10.50.0.1 – 10.50.0.254`    | 254         | LMS (IP privada de referencia)           |

> **Notas de diseño**
> - `/16` en LAN asegura capacidad para 10k+ dispositivos y crecimiento.  
> - `/24` para DMZ e internos simplifica control y listas de acceso.  
> - `/28` administración minimiza superficie y reduce riesgos.

---

## 🧾 Tabla de servidores con direccionamiento completo

### 🟢 Servidor 1: Active Directory
- **Nombre:** SRVAD001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.10`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254` (254 hosts)  
- **Rol:** Autenticación de usuarios, aplicación de políticas (GPO)  
- **Observación:** Controla acceso y aplica GPO a todos los equipos.

---

### 🟢 Servidor 2: Sistema de Tickets
- **Nombre:** SRVTCK001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.20.0.10`  
- **Subred:** `10.20.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.20.0.1 – 10.20.0.254`  
- **Rol:** Gestión de tickets (nivel 1 y 2)  
- **Observación:** Accesible desde Internet; clientes crean/consultan tickets.

---

### 🟢 Servidor 3: IVR (Respuesta de Voz)
- **Nombre:** SRVIVR001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.20.0.20`  
- **Subred:** `10.20.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.20.0.1 – 10.20.0.254`  
- **Rol:** Redirección de llamadas (ventas, soporte, etc.)  
- **Observación:** Menú grabado con enrutamiento automático.

---

### 🟢 Servidor 4: Sitio Web (CMS)
- **Nombre:** SRVWEB001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.20.0.30`  
- **Subred:** `10.20.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.20.0.1 – 10.20.0.254`  
- **Rol:** Sitio web informativo de la empresa  
- **Observación:** CMS local; expuesto con HTTPS.

---

### 🟢 Servidor 5: Correo Interno
- **Nombre:** SRVMAIL001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.20`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** Servidor de correo interno (saliente)  
- **Observación:** Envío a dominios internos y externos; **no** recibe desde externos.

---

### 🟢 Servidor 6: LMS (Sistema de Aprendizaje)
- **Nombre:** SRVLMS001  
- **Ubicación:** Cloud  
- **Tipo:** Instancia (PaaS)  
- **IP asignada (ref):** `10.50.0.10`  
- **Subred:** `10.50.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.50.0.1 – 10.50.0.254`  
- **Rol:** Plataforma de capacitación en línea  
- **Observación:** Acceso web autenticado para empleados.

---

### 🟢 Servidor 7: Base de Datos
- **Nombre:** SRVDB001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.30`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** Almacenamiento de datos críticos (tickets, usuarios, logs)  
- **Observación:** No expuesto a Internet; acceso solo desde apps autorizadas.

---

### 🟢 Servidor 8: NOC / Monitoreo
- **Nombre:** SRVNOC001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.40`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** Centro de Operaciones de Red (NOC)  
- **Observación:** Métricas, alertas y paneles para todos los servidores.

---

### 🟢 Servidor 9: Servidor de Archivos
- **Nombre:** SRVFTP001  
- **Ubicación:** On-premise  
- **Tipo:** Máquina virtual  
- **IP asignada:** `10.30.0.50`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** Repositorio FTP/SMB de instaladores  
- **Observación:** Uso exclusivo de soporte técnico.

---

### 🟢 Servidor 10: DNS / DHCP (servidor dedicado)
- **Nombre:** SRVDNS001  
- **Ubicación:** On-premise  
- **Tipo:** **Físico dedicado**  
- **IP asignada:** `10.30.0.60`  
- **Subred:** `10.30.0.0/24` (máscara `255.255.255.0`)  
- **Rango IPs:** `10.30.0.1 – 10.30.0.254`  
- **Rol:** DNS y DHCP  
- **Observación:** Servicio crítico y estable; resguardo en sala de servidores.

---

## 🧾 Resumen de servidores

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

## Nomenclatura y persistencia de IPs

- Convención de nombres: `SRV<ROL><NNN>` (p. ej., `SRVWEB001`, `SRVDB001`).  
- Las IPs privadas asignadas en este documento **no cambian** durante el proyecto.

---

## Próximos pasos (Segundo corte)

1. Implementar VLANs/zonas (LAN, DMZ, Interna, Admin).  
2. Desplegar firewall con reglas baseline y NAT/port-forwarding.  
3. Probar: autenticación AD, tickets, IVR, web, correo saliente, DNS/DHCP.  
4. Integrar monitoreo y tablero NOC; validar alertas.  
5. Evidencias: capturas, *ping/traceroute*, políticas GPO aplicadas.

---

## (Anexo) Diagrama lógico en Mermaid

> Visualízalo si tu visor soporta Mermaid.

```mermaid
flowchart LR
  Internet[[Internet]]
  subgraph DMZ["DMZ 10.20.0.0/24"]
    WEB[SRVWEB001\n10.20.0.30]
    TCK[SRVTCK001\n10.20.0.10]
    IVR[SRVIVR001\n10.20.0.20]
  end

  subgraph INT["Servidores internos 10.30.0.0/24"]
    AD[SRVAD001\n10.30.0.10]
    MAIL[SRVMAIL001\n10.30.0.20]
    DB[SRVDB001\n10.30.0.30]
    NOC[SRVNOC001\n10.30.0.40]
    FTP[SRVFTP001\n10.30.0.50]
    DNS[SRVDNS001 (físico)\n10.30.0.60]
  end

  subgraph LAN["LAN 10.10.0.0/16"]
    PC[Usuarios/Impresoras]
  end

  subgraph ADM["Administración 10.40.0.0/28"]
    ADMPC[Equipo Admin]
  end

  subgraph CLOUD["Nube 10.50.0.0/24"]
    LMS[SRVLMS001\n10.50.0.10]
  end

  Internet -->|443/80| DMZ
  DMZ -->|DB 5432/3306| DB
  LAN -->|DNS/DHCP| DNS
  LAN -->|SMTP 587| MAIL
  ADMPC -->|RDP/SSH| INT
  ADMPC -->|RDP/SSH| DMZ
  INT -->|Monitoreo| NOC
  LAN -->|Acceso web| DMZ
  LAN -->|Capacitaciones| LMS




