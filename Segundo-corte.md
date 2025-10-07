# Implementación – Segundo Corte  
## Proyecto: Infraestructura para Tacos de Birria Solutions

---

## Introducción

Durante este segundo corte, el equipo de trabajo dio continuidad al diseño propuesto en el primer corte, llevando la arquitectura teórica a un entorno funcional completamente virtualizado.  
Basándonos en el esquema de red, direccionamiento IP y servicios previamente definidos, se implementaron y configuraron las máquinas virtuales de todos los servidores, además de la virtualización de un router central encargado de interconectar las distintas zonas de la red (LAN, DMZ, administración y backend).

El objetivo principal de este corte fue validar la conectividad entre todos los servicios definidos en la fase inicial, garantizando que la infraestructura pudiera operar de manera integrada y segura dentro del entorno simulado.

---

## Implementación del entorno virtual

Para materializar la arquitectura, se utilizó un entorno de virtualización local basado en **VMware Workstation** y **VirtualBox**, complementado con **Cisco Packet Tracer** para la simulación de red.

Cada servidor del diseño fue implementado como una máquina virtual independiente, configurada con su sistema operativo correspondiente y conectada a la subred asignada según el plan de direccionamiento definido en el primer corte.

| Elemento | Tipo | Plataforma usada | Descripción |
|-----------|------|------------------|--------------|
| Servidores virtuales | 10 VMs | VMware / VirtualBox | Implementación de servicios (AD, Web, Tickets, IVR, Correo, NOC, DB, FTP, DNS/DHCP) |
| Router virtual | 1 | Cisco Packet Tracer | Encargado del enrutamiento entre subredes |
| Cliente de prueba | 1 | Windows 10 VM | Simula un usuario final dentro de la LAN |
| Switches y firewall | Simulados | Packet Tracer | Segmentación y control de tráfico entre zonas |

---

## Integración de red y conectividad

El router virtual se configuró con interfaces conectadas a cada subred:

- **G0/0 – LAN empleados (`10.10.0.0/16`)**  
- **G0/1 – DMZ (`10.20.0.0/24`)**  
- **G0/2 – Backend (`10.30.0.0/24`)**  
- **G0/3 – Administración (`10.40.0.0/28`)**

Se aplicó enrutamiento estático para permitir la comunicación controlada entre zonas. Además:

- El **servidor DNS/DHCP (SRVDNS001)** asigna IPs dinámicas a las estaciones LAN.  
- Los **servidores internos (AD, correo, base de datos)** permanecen aislados en la subred `10.30.0.0/24`.  
- La **DMZ** aloja los servicios públicos (web, IVR y tickets) con acceso restringido desde Internet simulado.  
- La **zona de administración** (`10.40.0.0/28`) solo permite conexiones RDP y SSH hacia los demás servidores.  

Se realizaron pruebas de conectividad (`ping`, `tracert`, `nslookup`) entre todos los servidores y clientes, confirmando comunicación bidireccional segura según las reglas definidas en el firewall.

---

## Configuración de servidores

Durante este corte, se completó la configuración funcional de los servicios más relevantes.

### Active Directory (SRVAD001)
- Configurado con dominio `tacosbirria.local`.
- Se integraron usuarios, grupos y políticas GPO:
  - Fondo de pantalla institucional.
  - Bloqueo tras 3 intentos fallidos.
  - Deshabilitar Panel de control y CMD para usuarios estándar.
- Sincronizado con DNS/DHCP para resolución de nombres interna.

### Servidor Web y Tickets (SRVWEB001 / SRVTCK001)
- Desplegados en la DMZ con IIS / Apache según el sistema.
- HTTPS habilitado con certificados auto-firmados de prueba.
- Acceso público simulado desde el segmento externo.

### Servidor IVR (SRVIVR001)
- Implementado con **Asterisk** en Linux.
- Configurado menú de opciones para redirigir llamadas a soporte o ventas.
- Interconectado con la red LAN y DMZ mediante el router virtual.

### Servidor de Correo (SRVMAIL001)
- SMTP interno habilitado (puerto 587/TCP).
- Envío de correo entre usuarios del dominio verificado con Outlook/Thunderbird.
- Sin recepción externa (política de seguridad).

### Servidor de Monitoreo (SRVNOC001)
- Instalado **Zabbix** o **Nagios Core** para monitorear los demás servidores.
- Configuración de agentes SNMP y logs centralizados.
- Dashboard de estado general de servicios.

### Base de Datos (SRVDB001)
- PostgreSQL configurado con acceso restringido desde SRVTCK001 y SRVWEB001.
- Se implementaron respaldos automáticos diarios en SRVFTP001.

### DNS/DHCP (SRVDNS001)
- Distribuye direcciones IP dentro del segmento LAN.
- Registra nombres internos para todos los servicios (A, MX, PTR).

---

## Seguridad y segmentación

Se aplicó la política **deny-all** por defecto, autorizando solo el tráfico necesario:

| Origen → Destino | Puerto | Descripción |
|------------------|---------|-------------|
| LAN → DNS/DHCP | 53, 67-68 | Asignación y resolución de IPs |
| LAN → Correo | 587 | Envío interno autenticado |
| DMZ → BD | 5432 | Conexión del sistema de tickets |
| Admin → Servidores | 3389, 22 | Acceso remoto controlado |
| NOC → Todos | 161, 5665 | Recolección de métricas y alertas |

Cada servidor fue aislado en su red virtual, aplicando segmentación de VLANs lógicas dentro de VMware.

---

## Resultados de la implementación

| Prueba | Resultado | Descripción |
|--------|------------|-------------|
| Comunicación entre subredes | Exitosa | Router y enrutamiento estático funcional |
| DHCP/DNS interno | Correcto | Asignación y resolución interna operativa |
| Conexión a servidor web | HTTPS operativo | Sitio web accesible desde red simulada |
| Correo interno | Funcional | Envío entre usuarios del dominio |
| Monitoreo NOC | Completo | Métricas de todos los servidores visibles |
| IVR Asterisk | Menú funcional | Llamadas simuladas correctamente redirigidas |

---

## Respaldo y recuperación

- Se generaron **snapshots** de cada máquina virtual antes y después de la configuración.  
- Se documentaron los procedimientos de restauración y pruebas de respaldo.  
- Las configuraciones críticas (AD, DNS, BD) fueron exportadas en archivos `.bak` y almacenadas en **SRVFTP001**.

---

## Participación del equipo

Cada integrante del grupo asumió un rol técnico específico:

| Rol | Responsabilidad | Integrante |
|------|------------------|-------------|
| Diseño de red y routing | Creación de subredes y configuración del router virtual | Integrante 1 |
| Implementación de servidores Windows | AD, DNS, DHCP, GPO | Integrante 2 |
| Implementación de servidores Linux | IVR, web, base de datos | Integrante 3 |
| Monitoreo y documentación | NOC, pruebas, wiki y diagramas | Integrante 4 |

La colaboración y comunicación constante permitieron cumplir con todos los objetivos del segundo corte, logrando una infraestructura virtual completamente operativa.

---

## Conclusión

La fase de implementación consolidó la arquitectura diseñada en el primer corte, materializando una infraestructura virtual funcional, segmentada y segura.  
Todos los servicios definidos (Active Directory, Web, Tickets, IVR, Correo, Monitoreo, Base de Datos y DNS/DHCP) se encuentran desplegados, interconectados y probados dentro de un entorno controlado.

Con esto, **Tacos de Birria Solutions** cuenta con una base tecnológica sólida y escalable, lista para futuras integraciones en la nube o despliegues híbridos en el tercer corte.

---

## Recursos visuales

- **Topología actualizada (Cisco Packet Tracer)**  
  *(Insertar imagen del diseño actualizado con las VMs y router virtual conectado)*

- **Diagrama de máquinas virtuales (VMware)**  
  *(Captura de cada servidor operativo con su IP correspondiente)*
