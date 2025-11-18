# Implementación – Tercer Corte  
## Proyecto: Infraestructura Cloud en AWS para Tacos de Birria Solutions

---

## 1. Introducción

En este tercer corte se realizó la migración completa de la infraestructura diseñada en fases anteriores hacia un entorno totalmente desplegado en **Amazon Web Services (AWS)**.  
El objetivo fue transformar una arquitectura previamente simulada en entornos locales, en una infraestructura **real, escalable, segura y alineada con mejores prácticas de nivel empresarial**.

Los objetivos principales fueron:

- Implementar todos los servidores y servicios críticos en **AWS EC2**.  
- Diseñar una **VPC segmentada profesionalmente**, con subredes públicas y privadas.  
- Garantizar comunicación segura entre servicios mediante **Security Groups**, **NACLs**, **Route 53** y **VPC Routing**.  
- Exponer únicamente los servicios permitidos (Web, Tickets, IVR).  
- Centralizar el monitoreo con **NOC + CloudWatch**.  
- Gestionar completamente el entorno sin depender de un servidor administrativo local, usando **AWS Systems Manager (SSM)**.  

El resultado es una plataforma estable, escalable y preparada para operación real.

---

## 2. Arquitectura en AWS – Diseño General

La infraestructura se construyó siguiendo las guías de AWS Well-Architected Framework.

### 2.1. Servicios principales utilizados

| Componente | Servicio AWS | Función |
|-----------|--------------|---------|
| VPC | Amazon VPC | Red privada segmentada |
| Subredes | Pública y privadas | DMZ, backend, servicios internos |
| EC2 | Amazon EC2 | Servidores y aplicaciones |
| NAT Gateway | AWS NAT | Salida segura de subredes privadas |
| Security Groups | Firewall L4 | Segmentación de tráfico |
| NACLs | Firewall L3 | Restricción por CIDR |
| Route 53 | Private Hosted Zone | DNS corporativo |
| CloudWatch | Métricas + Alarmas | Monitoreo |
| Systems Manager (SSM) | Gestión remota | Administración sin SSH |
| S3 | Amazon S3 | Almacenamiento general |
| EBS | gp3 | Discos de los servidores |

---

## 3. Direccionamiento IP Final

| Servidor | Rol | IP |
|----------|------|-----------|
| **SRVWEB001** | Web corporativo | `10.20.0.30` |
| **SRVTCK001** | Tickets | `10.20.0.120` |
| **SRVIVR001** | IVR / Asterisk | `10.20.0.36` |
| **SRVDB001** | Base de Datos | `172.31.68.148` |
| **SRVNOC001** | NOC / Monitoreo | `172.31.68.38` |
| **SRVAD001** | AD + DNS + DHCP | `10.30.0.10` |
| **SRVMAIL001** | Correo interno | `10.30.0.52` |
| **SRVFTP001** | Almacenamiento interno | `10.30.0.54` |
| **SRVLMS001** | LMS | `10.50.0.10` |

---

## 4. Subredes AWS – Estructura Detallada

### 4.1. Subred Pública – DMZ
Contiene servicios expuestos a usuarios:

- SRVWEB001  
- SRVTCK001  
- SRVIVR001  

Justificación: Necesitan recibir tráfico externo o de usuarios finales.

### 4.2. Subred Privada – Backend
Incluye servicios backend críticos:

- SRVDB001  
- SRVNOC001  

Alta seguridad: Sin acceso desde Internet, acceso únicamente por SG internos.

### 4.3. Subred Privada – Servicios Internos
Incluye:

- Active Directory  
- DNS / DHCP  
- SMTP interno  
- FTP  
- LMS  

Es el núcleo interno de la empresa.

### 4.4. Subred Privada – Administrativa
No alberga máquinas porque se usa **SSM**, pero mantiene reglas especiales:

- Solo tráfico administrativo interno  
- Sin acceso público  
- Rutas hacia endpoints VPC y NAT  

---

## 5. Seguridad

La seguridad se diseñó con enfoque **Zero Trust**.

---

### 5.1. Security Groups (SG)

#### SG-Web
- Permite: 80/443 desde Internet  
- Permite salida hacia BD (5432)

#### SG-Tickets
- Permite: 80/443 solo desde IPs internas o autorizadas  
- Permite hacia BD (5432)

#### SG-IVR
- Permite: SIP 5060/5061 UDP, RTP 10000-20000 UDP  
- Origen restringido a VPC

#### SG-DB
- Solo permite tráfico desde:  
  - SG-Web  
  - SG-Tickets  
  - SG-NOC

#### SG-AD-Internal
- Permite: DNS, LDAP, Kerberos, SMB  
- Solo desde subred privada interna

#### SG-FTP
- Permite: FTP y SCP desde la misma subred privada

#### SG-NOC
- ICMP, SNMP, Zabbix agent  
- Acceso a toda la VPC

⚠️ **SSH y RDP están completamente bloqueados.**  
Se usa SSM Session Manager.

---

### 5.2. Network ACLs (NACLs)

Capas adicionales de seguridad:

- **DMZ:** solo 80/443 + SIP/RTP  
- **Backend:** acceso únicamente desde DMZ y NOC  
- **Servicios internos:** solo puertos corporativos  
- **Administrativa:** tráfico vía SSM + NAT  

Se bloquearon explícitamente:

- Scanners  
- ICMP externos  
- Tráfico lateral no autorizado  

---

## 6. DNS Interno – Route 53 Private Hosted Zone

### Zona:
`tacosbirria.local`

### Registros configurados:

- **A records:** Web, Tickets, BD, AD, Mail, FTP, LMS, NOC  
- **MX:** correo interno  
- **SRV:** LDAP/Kerberos del dominio  
- **PTR:** reversos para depuración y AD

Route 53 asegura una resolución consistente y corporativa.

---

## 7. Monitoreo Centralizado – CloudWatch + NOC

---

### 7.1. CloudWatch Métricas
Se monitorean:

- CPU  
- RAM  
- Tráfico de red  
- Estado de EBS  
- Uso de disco crítico  
- Estado de hardware EC2  
- Latencia entre zonas  

### 7.2. CloudWatch Logs
Se enviaron logs de:

- Nginx  
- Asterisk  
- BD  
- Sistema operativo  
- AD Event Viewer  
- Zabbix/Nagios  

### 7.3. Alarmas configuradas
- CPU > 80%  
- Disco < 15%  
- Caída del IVR  
- Caída del webserver  
- DNS no responde  
- BD con latencia alta  
- Restart inesperado en cualquier EC2  
- Fallos de salud (SystemStatusCheckFailed)  

### 7.4. Integración con NOC
El NOC recibe:

- Logs  
- Alarmas  
- Métricas  
- Estado de infraestructura  

Todo se visualiza en dashboards propios.

---

## 8. Administración Central – AWS Systems Manager (SSM)

Se eliminó por completo el uso de un PC-Admin.  
La administración se realiza con herramientas nativas de AWS:

### Funcionalidades habilitadas:

- **Session Manager:** acceso sin SSH/RDP  
- **Run Command:** ejecución remota sin abrir puertos  
- **Patch Manager:** actualizaciones automáticas  
- **Inventory:** inventario de paquetes y software  
- **State Manager:** configuración deseada  
- **Automation:** tareas automáticas como:  
  - reinicio de servicios  
  - verificación BD  
  - verificación DNS  
  - validación del IVR  
  - limpieza de logs  
  - chequeos programados  

---

## 9. Automatización Avanzada – Lambda + EventBridge

Tareas automatizadas:

- Encendido y apagado automático de servidores no críticos  
- Validación del IVR cada 10 minutos  
- Validación del servidor web cada 5 minutos  
- Monitoreo de BD cada hora  
- Limpieza automática de archivos temporales  
- Revisión de latencia entre subredes  
- Generación de reportes diarios enviados al NOC  

Automatización reduce costos, tiempos y fallas humanas.

---

## 10. Pruebas de Operación y Conectividad

| Prueba | Resultado | Detalle |
|--------|----------|---------|
| Conectividad entre subredes | ✔️ Correcto | Validado con ping, traceroute |
| Web HTTPS | ✔️ OK | Acceso estable |
| Tickets | ✔️ OK | Funciona con DNS interno |
| IVR | ✔️ OK | Menús y llamadas simuladas |
| BD | ✔️ OK | Respuesta por puertos correctos |
| AD/DNS | ✔️ OK | Autenticación y resolución |
| Correo interno | ✔️ OK | SMTP interno |
| SSM | ✔️ OK | Administración sin SSH |
| Alarmas | ✔️ OK | Funcionan todas |
| NOC | ✔️ OK | Métricas completas |

---

## 11. Conclusión

La infraestructura del tercer corte cumple con estándares profesionales de TI:

- **Arquitectura en la nube real**  
- **Segmentación avanzada por subredes**  
- **Seguridad reforzada con SG + NACL + KMS**  
- **Monitoreo central profesional**  
- **Administración sin puertos de administración abiertos**  
- **Automatización operativa real**  

Tacos de Birria Solutions obtiene una plataforma segura, estable y totalmente operativa como si fuera un entorno corporativo real.

---

