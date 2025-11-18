# Implementación – Tercer Corte  
## Proyecto: Infraestructura Cloud para Tacos de Birria Solutions

---

## Introducción

Durante este tercer corte, el proyecto evolucionó desde una infraestructura virtualizada local hacia un entorno **híbrido con despliegues en la nube**, permitiendo mayor disponibilidad, escalabilidad y centralización de servicios críticos.  
La arquitectura diseñada previamente fue migrada parcialmente a entornos cloud, asegurando comunicación segura entre máquinas locales, instancias cloud y la segmentación definida desde el primer corte.

El objetivo principal de esta fase fue **publicar servicios clave en la nube**, garantizar conectividad segura entre zonas internas y externas, y validar la operación de los servicios distribuidos.

---

## Implementación del entorno cloud

Para esta etapa, se habilitó infraestructura en la nube con redes segmentadas, direccionamiento propio y máquinas virtuales dedicadas. Los servidores críticos se desplegaron en la nube, mientras que otros permanecieron en la infraestructura local simulada, logrando un modelo híbrido.

| Elemento | Tipo | Plataforma | Descripción |
|----------|------|-------------|-------------|
| Servidores cloud | 6 | AWS / Oracle / Azure (según instancia usada) | Servicios expuestos o que requieren alta disponibilidad |
| Servidores locales | 4 | VMware / VirtualBox | Servidores internos de bajo riesgo |
| Router virtual / VPC | 1 | Cloud VPC Routing | Enrutamiento entre subredes cloud |
| Firewall cloud | 1 | Security Groups | Control de acceso entre zonas |
| Cliente de administración | 1 | PC-Admin | Acceso remoto por SSH/RDP |

Durante esta implementación se creó una **VPC con subredes públicas y privadas**, replicando la estructura LAN/DMZ/Backend/Administración definida en el primer corte.

---

## Direccionamiento IP actualizado

| Servidor | Función | Nueva IP |
|----------|----------|-----------|
| **SRVNOC001** | Monitoreo (NOC) | `172.31.68.38` |
| **SRVDB001** | Base de Datos | `172.31.68.148` |
| **SRVWEB001** | Web público (DMZ cloud) | `10.20.0.30` |
| **SRVTCK001** | Tickets / Helpdesk | `10.20.0.120` |
| **SRVIVR001** | Servidor IVR (Asterisk) | `10.20.0.36` |
| **WordPress (SRVWP001)** | LMS / CMS | `172.31.29.244` |
| **PC-Admin** | Administración | `10.40.0.4` |
| **SRVMAIL001** | Correo interno | `10.30.0.52` |
| **SRVFTP001** | Respaldos | `10.30.0.54` |
| **SRVLMS001** | Moodle / LMS | `10.50.0.10` |
| **SRVAD001** | Active Directory + DNS + DHCP | `10.30.0.10` |

---

## Integración Cloud + On-Premise

Las subredes fueron replicadas en la VPC:

- **DMZ Cloud:** expone servicios web, tickets, IVR, WordPress.  
- **Backend Cloud:** aloja BD y NOC.  
- **Administración:** acceso solo vía PC-Admin mediante claves seguras.  
- **LAN on-premise:** permanece para clientes simulados y pruebas locales.

Se configuraron:

- **Security Groups** con política *deny-all* y reglas específicas por servicio.  
- **Rutas VPC** para permitir comunicación entre subredes.  
- **NAT / reglas de acceso** para exponer puertos del IVR, web y WordPress.  

Pruebas realizadas:

- `ping` y `traceroute` hacia servidores cloud.  
- Acceso HTTPS al servidor web.  
- Menú IVR operativo desde la nube.  
- Conexiones internas del sistema de tickets hacia la base de datos.  
- Monitoreo activo desde el NOC hacia todas las zonas.

---

## Configuración y despliegue de servicios en la nube

### Servidor Web (SRVWEB001) – `10.20.0.30`
- Hosting de sitio corporativo.  
- Certificados SSL de prueba.  
- Acceso público desde la DMZ cloud.

### Servidor de Tickets (SRVTCK001) – `10.20.0.120`
- Despliegue en DMZ cloud.  
- Conexión directa a SRVDB001.  
- Acceso restringido por IP.

### Servidor IVR (SRVIVR001) – `10.20.0.36`
- Asterisk configurado con menú interactivo.  
- Exposición controlada de puertos SIP.  
- Pruebas con softphones exitosas.

### Servidor de Base de Datos (SRVDB001) – `172.31.68.148`
- PostgreSQL con acceso únicamente desde web y tickets.  
- Respaldos automáticos diarios.

### WordPress (SRVWP001) – `172.31.29.244`
- Plataforma CMS/LMS.  
- Integrado con SRVDB001.  
- Acceso público según reglas del firewall cloud.

### NOC (SRVNOC001) – `172.31.68.38`
- Monitoreo en tiempo real (Zabbix / Nagios).  
- Alertas configuradas.  
- Panel centralizado operativo.

---

## Seguridad y segmentación Cloud

| Origen → Destino | Puerto | Descripción |
|------------------|---------|-------------|
| Web/Tickets → Base de Datos | 5432 | Conexión interna cloud |
| IVR → SIP | 5060/5061 UDP | Funcionamiento de Asterisk |
| Admin → Servidores Cloud | 22, 3389 | Administración remota |
| NOC → Todos | 161, ICMP | Monitoreo general |
| Clientes LAN → Web | 443 | Acceso corporativo |

Políticas adicionales:

- Security Groups por función  
- Segmentación estricta entre zonas  
- NAT Gateway para ocultar servicios privados  
- Firewall interno adicional en VMs Linux  

---

## Resultados de pruebas

| Prueba | Resultado | Descripción |
|--------|-----------|-------------|
| Web HTTPS | Exitoso | Página corporativa activa |
| Tickets → BD | Correcto | Comunicación estable |
| IVR | Operativo | Menú y redirecciones funcionales |
| NOC | Completo | Todos los servicios monitoreados |
| AD / DNS | Correcto | Resolución interna funcionando |
| Backups | Exitosos | Copias almacenadas en SRVFTP001 |

---

## Respaldo y recuperación

- Snapshots de cada instancia en la nube.  
- Exportación de configuraciones claves (Asterisk, Apache, PostgreSQL).  
- Respaldos automáticos diarios en SRVFTP001.  
- Procedimiento documentado de restauración.

---

## Participación del equipo

| Rol | Responsabilidad | Integrante |
|------|----------------|------------|
| Arquitectura Cloud | VPC, subredes, SG | Integrante 1 |
| Servicios Windows/AD | AD, DNS, DHCP | Integrante 2 |
| Servicios Linux Cloud | Web, Tickets, IVR, WordPress | Integrante 3 |
| Monitoreo y documentación | NOC, wiki, diagramas | Integrante 4 |

---

## Conclusión

Este tercer corte marcó la transición hacia una **infraestructura híbrida**, combinando recursos locales con servicios alojados en la nube.  
La arquitectura resultante es segura, escalable y completamente funcional, dejando la base lista para futuras extensiones o despliegues productivos a mayor escala.

---

## Recursos visuales

### 1. Topología Cloud + On-Premise  
*(Agregar imagen actualizada del esquema)*

### 2. Diagrama de servidores actualizados  
*(Agregar capturas del panel cloud con IPs y servicios)*

