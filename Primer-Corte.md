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

- Un **diagrama de arquitectura** con todos los servidores, servicios y direcciones IP privadas
- Una **tabla detallada** de cada componente


## 🌐 Elección de la Red IP – Justificación General

Para diseñar una infraestructura capaz de soportar **más de 10.000 usuarios y dispositivos**, se ha elegido una red privada de **clase A**, basada en el siguiente rango:

- **Red base general**: `10.0.0.0/8`

Esta red permite crear subredes internas para diferentes propósitos (LAN, DMZ, administración, servidores, etc.) con suficiente capacidad de crecimiento, manteniendo una **segmentación lógica y segura**. A cada zona se le ha asignado una subred adecuada según la cantidad de equipos estimados.

---

## 🖧 Subredes asignadas

| Zona                    | Subred CIDR     | Rango de IPs                 | Hosts disponibles | Uso principal                            |
|-------------------------|-----------------|------------------------------|-------------------|------------------------------------------|
| LAN empleados           | `10.10.0.0/16`  | `10.10.0.1 – 10.10.255.254`  | 65,534            | PCs, impresoras, teléfonos IP, etc.      |
| Zona DMZ (expuestos)    | `10.20.0.0/24`  | `10.20.0.1 – 10.20.0.254`    | 254               | Web, IVR, Tickets                        |
| Servidores internos     | `10.30.0.0/24`  | `10.30.0.1 – 10.30.0.254`    | 254               | AD, correo, DB, monitoreo                |
| Zona de administración  | `10.40.0.0/28`  | `10.40.0.1 – 10.40.0.14`     | 14                | Solo administradores (RDP / SSH)         |
| Nube (referencia LMS)   | `10.50.0.0/24`  | `10.50.0.1 – 10.50.0.254`    | 254               | LMS (simulado en nube con IP privada)    |

---

## 🧾 Tabla de servidores con direccionamiento completo

### 🟢 Servidor 1: Active Directory
- 📛 **Nombre**: SRVAD001  
- 📍 **Ubicación**: On-premise  
- ⚙️ **Tipo**: Máquina virtual  
- 🌐 **IP asignada**: `10.30.0.10`  
- 📡 **Subred**: `10.30.0.0/24`  
- 🔢 **Rango IPs**: `10.30.0.1 – 10.30.0.254` (254 hosts)  
- 🧠 **Rol**: Autenticación de usuarios, aplicación de políticas (GPO)  
- 📝 **Observación**: Controla el acceso a todos los equipos y aplica políticas de seguridad.

---

### 🟢 Servidor 2: Sistema de Tickets
- 📛 **Nombre**: SRVTCK001  
- 📍 **Ubicación**: On-premise  
- ⚙️ **Tipo**: Máquina virtual  
- 🌐 **IP asignada**: `10.20.0.10`  
- 📡 **Subred**: `10.20.0.0/24`  
- 🔢 **Rango IPs**: `10.20.0.1 – 10.20.0.254` (254 hosts)  
- 🧠 **Rol**: Gestión de tickets de soporte (nivel 1 y 2)  
- 📝 **Observación**: Accesible desde Internet; los clientes crean y consultan tickets.

---

### 🟢 Servidor 3: IVR (Respuesta de Voz)
- 📛 **Nombre**: SRVIVR001  
- 📍 **Ubicación**: On-premise  
- ⚙️ **Tipo**: Máquina virtual  
- 🌐 **IP asignada**: `10.20.0.20`  
- 📡 **Subred**: `10.20.0.0/24`  
- 🔢 **Rango IPs**: `10.20.0.1 – 10.20.0.254`  
- 🧠 **Rol**: Redirección de llamadas (ventas, soporte, etc.)  
- 📝 **Observación**: Atiende llamadas con menú grabado y redireccionamiento automático.

---

### 🟢 Servidor 4: Sitio Web (CMS)
- 📛 **Nombre**: SRVWEB001  
- 📍 **Ubicación**: On-premise  
- ⚙️ **Tipo**: Máquina virtual  
- 🌐 **IP asignada**: `10.20.0.30`  
- 📡 **Subred**: `10.20.0.0/24`  
- 🔢 **Rango IPs**: `10.20.0.1 – 10.20.0.254`  
- 🧠 **Rol**: Sitio web informativo de la empresa  
- 📝 **Observación**: Visible en toda América Latina; alojado en CMS local.

---

### 🟢 Servidor 5: Correo Interno
- 📛 **Nombre**: SRVMAIL001  
- 📍 **Ubicación**: On-premise  
- ⚙️ **Tipo**: Máquina virtual  
- 🌐 **IP asignada**: `10.30.0.20`  
- 📡 **Subred**: `10.30.0.0/24`  
- 🔢 **Rango IPs**: `10.30.0.1 – 10.30.0.254`  
- 🧠 **Rol**: Servidor de correo interno (saliente)  
- 📝 **Observación**: Solo puede enviar a dominios internos y externos; no recibe correos externos.

---

### 🟢 Servidor 6: LMS (Sistema de Aprendizaje)
- 📛 **Nombre**: SRVLMS001  
- 📍 **Ubicación**: Cloud  
- ⚙️ **Tipo**: Instancia (PaaS)  
- 🌐 **IP asignada (simulada)**: `10.50.0.10`  
- 📡 **Subred**: `10.50.0.0/24`  
- 🔢 **Rango IPs**: `10.50.0.1 – 10.50.0.254`  
- 🧠 **Rol**: Plataforma de capacitación en línea  
- 📝 **Observación**: Empleados acceden a cursos de ciberseguridad, nube y metodologías ágiles.

---

### 🟢 Servidor 7: Base de Datos
- 📛 **Nombre**: SRVDB001  
- 📍 **Ubicación**: On-premise  
- ⚙️ **Tipo**: Máquina virtual  
- 🌐 **IP asignada**: `10.30.0.30`  
- 📡 **Subred**: `10.30.0.0/24`  
- 🔢 **Rango IPs**: `10.30.0.1 – 10.30.0.254`  
- 🧠 **Rol**: Almacenamiento de datos críticos (tickets, usuarios, logs)  
- 📝 **Observación**: No está expuesto a Internet; acceso controlado desde red interna.

---

### 🟢 Servidor 8: NOC / Monitoreo
- 📛 **Nombre**: SRVNOC001  
- 📍 **Ubicación**: On-premise  
- ⚙️ **Tipo**: Máquina virtual  
- 🌐 **IP asignada**: `10.30.0.40`  
- 📡 **Subred**: `10.30.0.0/24`  
- 🔢 **Rango IPs**: `10.30.0.1 – 10.30.0.254`  
- 🧠 **Rol**: Centro de Operaciones de Red  
- 📝 **Observación**: Monitorea consumo de CPU, RAM, disco y red de todos los servidores.

---

### 🟢 Servidor 9: Servidor de Archivos
- 📛 **Nombre**: SRVFTP001  
- 📍 **Ubicación**: On-premise  
- ⚙️ **Tipo**: Máquina virtual  
- 🌐 **IP asignada**: `10.30.0.50`  
- 📡 **Subred**: `10.30.0.0/24`  
- 🔢 **Rango IPs**: `10.30.0.1 – 10.30.0.254`  
- 🧠 **Rol**: Servidor de instaladores FTP/SMB  
- 📝 **Observación**: Soporte técnico accede para instalar software desde este servidor.

---

### 🟢 Servidor 10: DNS / DHCP (Servidor dedicado)

- 📛 **Nombre**: SRVDNS001  
- 📍 **Ubicación**: On-premise  
- ⚙️ **Tipo**: **Servidor físico dedicado**  
- 🌐 **IP asignada**: `10.30.0.60`  
- 📡 **Subred**: `10.30.0.0/24`  
- 🔢 **Rango IPs**: `10.30.0.1 – 10.30.0.254` (254 hosts)  
- 🧠 **Rol**: Servidor de resolución de nombres (DNS) y asignación de IPs (DHCP)  
- 📝 **Observación**: Servidor físico dedicado que brinda servicios de red estables y críticos. Se recomienda mantenerlo encendido permanentemente y protegido en sala de servidores.

## 🧾 Resumen de Servidores

| Nombre del servidor | Expuesto en | Tipo             | Dirección IP | Rol del servidor     | Observaciones                                                                 |
|---------------------|-------------|------------------|--------------|----------------------|-------------------------------------------------------------------------------|
| SRVAD001            | On premise  | Máquina virtual  | 10.30.0.10   | Directorio activo    | Gestiona usuarios, contraseñas y aplica GPO.                                 |
| SRVTCK001           | On premise  | Máquina virtual  | 10.20.0.10   | Sistema de tickets   | Permite a clientes crear y consultar tickets de soporte.                     |
| SRVIVR001           | On premise  | Máquina virtual  | 10.20.0.20   | IVR                  | Redirecciona llamadas entrantes con menú automatizado.                       |
| SRVWEB001           | On premise  | Máquina virtual  | 10.20.0.30   | Sitio web CMS        | Muestra información de servicios de la empresa en LATAM.                     |
| SRVMAIL001          | On premise  | Máquina virtual  | 10.30.0.20   | Correo interno       | Envío de correos dentro y fuera (sin recepción externa).                     |
| SRVLMS001           | Cloud       | Instancia PaaS   | 10.50.0.10   | LMS                  | Plataforma en la nube para capacitación de empleados.                        |
| SRVDB001            | On premise  | Máquina virtual  | 10.30.0.30   | Base de datos        | Almacena datos críticos del sistema y usuarios.                              |
| SRVNOC001           | On premise  | Máquina virtual  | 10.30.0.40   | Monitoreo (NOC)      | Supervisa recursos de servidores (CPU, RAM, red).                            |
| SRVFTP001           | On premise  | Máquina virtual  | 10.30.0.50   | Servidor de archivos | Distribuye software vía FTP/SMB para soporte técnico.                        |
| SRVDNS001           | On premise  | Físico           | 10.30.0.60   | DNS/DHCP             | Servidor dedicado para asignar IPs y resolver nombres (DNS) y DHCP dinámico. |



