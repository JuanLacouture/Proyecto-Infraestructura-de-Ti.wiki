# Implementación – Tercer Corte  
## Proyecto: Infraestructura Cloud en AWS para Tacos de Birria Solutions

---

## Introducción

Durante este tercer corte, el proyecto evolucionó desde una infraestructura virtualizada local hacia un entorno completamente desplegado en **Amazon Web Services (AWS)**.  
La arquitectura diseñada previamente fue migrada y reforzada en la nube, asegurando alta disponibilidad, escalabilidad, segmentación y seguridad gracias a los componentes nativos de AWS.

El objetivo principal de este corte fue **publicar todos los servicios clave en AWS**, garantizar la comunicación segura entre subredes y validar la operación integral de la infraestructura.

---

## Implementación del entorno cloud en AWS

Toda la infraestructura fue creada dentro de AWS utilizando los siguientes componentes:

| Elemento | Tipo | Servicio AWS | Descripción |
|----------|------|--------------|-------------|
| VPC principal | Red virtual | **Amazon VPC** | Aislamiento total de la infraestructura |
| Subredes | 4 | **Subnets públicas y privadas** | Segmentación por zonas (DMZ, backend, administración, NOC) |
| Firewall | 1 | **Security Groups + NACLs** | Control de tráfico entre instancias |
| Servidores | 10 | **Amazon EC2** | Servicios desplegados en la nube |
| DNS interno | 1 | **Route 53 Private Hosted Zone** | Resolución interna |
| Balanceo (opcional) | — | ALB / NLB | Para servicios públicos si se requiere |
| Almacenamiento | 1 | **Amazon EBS / S3** | Volúmenes y respaldos |
| Monitoreo | 1 | **Amazon CloudWatch** | Métricas, logs y alarmas |

La VPC fue diseñada replicando la segmentación del primer corte:

- **DMZ (subred pública)** → Web, Tickets, IVR, WordPress  
- **Backend (subred privada)** → Base de datos y NOC  
- **Administración (subred privada)** → PC-Admin y salt-server  
- **Servicios internos (privada)** → Active Directory, Correo, FTP, LMS

---

## Direccionamiento IP actualizado

| Servidor | Función | Nueva IP (AWS) |
|----------|----------|-----------------|
| **SRVNOC001** | Monitoreo (NOC) | `172.31.68.38` |
| **SRVDB001** | Base de Datos | `172.31.68.148` |
| **SRVWEB001** | Web público (DMZ AWS) | `10.20.0.30` |
| **SRVTCK001** | Tickets / Helpdesk | `10.20.0.120` |
| **SRVIVR001** | Servidor IVR (Asterisk) | `10.20.0.36` |
| **SRVWP001 (WordPress)** | CMS/LMS | `172.31.29.244` |
| **PC-Admin** | Administración | `10.40.0.4` |
| **SRVMAIL001** | Correo interno | `10.30.0.52` |
| **SRVFTP001** | Respaldos | `10.30.0.54` |
| **SRVLMS001** | Moodle / LMS | `10.50.0.10` |
| **SRVAD001** | Active Directory + DNS + DHCP | `10.30.0.10` |

---

## Arquitectura en AWS

La infraestructura fue dividida en subredes:

### **Subred Pública (DMZ)**  
- SRVWEB001  
- SRVTCK001  
- SRVIVR001  
- SRVWP001  
Estas instancias reciben tráfico externo mediante reglas de Security Groups.

### **Subred Privada – Backend**  
- SRVDB001  
- SRVNOC001  

### **Subred Privada – Servicios internos**  
- SRVAD001  
- SRVMAIL001  
- SRVFTP001  
- SRVLMS001  

### **Subred Administrativa**  
- PC-Admin  
- Jump Host (en caso de usarse)

Cada subred está asociada a tablas de ruteo con rutas controladas y acceso restringido.

---

## Configuración en AWS

Se configuraron los siguientes componentes:

### **Security Groups (SG)**
- Política *deny-all* por defecto.
- SG para web, tickets y WordPress limitados a puertos 80/443.
- SG para IVR con puertos SIP/UDP (5060/5061) y RTP.
- SG para base de datos permitiendo únicamente acceso desde SRVWEB y SRVTCK.
- SG para AD, DNS y DHCP permitiendo únicamente tráfico interno.
- SG administrativo para RDP y SSH exclusivamente desde PC-Admin.

### **NACLs**
- Reglas adicionales para restringir subredes internas.  
- Bloqueo de tráfico no autorizado entre backend ↔ DMZ.

### **Route 53 (interno)**
- Zona privada `tacosbirria.local`.
- Registros A, MX, PTR para todos los servidores.

### **CloudWatch**
- Monitoreo de CPU, disco, red.
- Alarmas configuradas para NOC y BD.

### **S3 / EBS**
- Backups diarios almacenados en:

