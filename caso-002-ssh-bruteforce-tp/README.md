# SOC-002: Fuerza bruta SSH detectada en Wazuh (True Positive)

* **Entorno:** Laboratorio local aislado (Kali Linux → `wazuh-server` `192.168.1.146`)
* **Fecha:** 26/12/2026 (~15:22–15:26 CET)
* **Técnica MITRE ATT&CK:** `T1110` (Brute Force)
* **Clasificación:** True Positive (TP)
* **Estado:** Cerrado (detección verificada)

### Qué pasó
Desde Kali Linux se lanzaron varios intentos seguidos de acceso por SSH a `192.168.1.146` usando un usuario inexistente (`fakeuser`) y contraseñas incorrectas.

### Qué detectó Wazuh
En pocos segundos entraron **24 eventos** en *Threat Hunting*. Primero registró los fallos sueltos de login (`rule.id: 5710` y `5503`, nivel 5) y, al repetirse, disparó la alerta de fuerza bruta (`rule.id: 5712`, nivel 10)

### Análisis
A diferencia del `SOC-001` (escaneo Nmap sin logs de firewall), Wazuh sí lee por defecto los registros de autenticación del sistema (`sshd` y `PAM`). Por eso detectó el ataque sin tocar ninguna configuración.

### Cómo mitigarlo en un entorno real
* Desactivar el acceso SSH con contraseña y usar solo claves públicas.
* Desactivar el login directo como `root`.
* Limitar intentos con `fail2ban` o reglas de respuesta activa en Wazuh.
* Restringir el acceso al puerto 22 a IPs autorizadas o VPN.

### Evidencias
![Intentos SSH fallidos desde Kali](Captura%20de%20pantalla%202026-12-26%20152320.png)
![Alertas de fuerza bruta en Wazuh](Captura%20de%20pantalla%202026-12-26%20161907.png)
