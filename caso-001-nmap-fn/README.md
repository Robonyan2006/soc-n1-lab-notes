# SOC-001: Escaneo Nmap no detectado en Wazuh (Falso Negativo)

* **Entorno:** Laboratorio local aislado (Kali Linux → `wazuh-server` `192.168.1.141`)
* **Fecha:** 21/12/2026 (~21:48 CET)
* **Técnica MITRE ATT&CK:** `T1046` (Network Service Discovery)
* **Clasificación:** Falso Negativo (FN)
* **Estado:** Cerrado con plan de mejora

### Qué pasó
Se lanzó un escaneo `nmap -sS -sV 192.168.1.141` desde Kali. Detectó los puertos **22 (SSH)** y **443 (Wazuh Dashboard)** abiertos, pero en Wazuh (*Threat Hunting*) no apareció ninguna alerta del escaneo.

### Causa raíz
Wazuh solo estaba recogiendo logs básicos del sistema, pero **no** los del firewall (`ufw`/`iptables`), donde quedan registrados los intentos de conexión a puertos filtrados. Además, un escaneo `-sS` no completa la conexión TCP.

### Próximo paso
Activar el registro del firewall (`sudo ufw logging on`) y comprobar que Wazuh lee ese log para repetir la prueba en el siguiente caso.
### Evidencias
![Escaneo Nmap en Kali](Captura%20de%20pantalla%202026-12-21%20215009.png)
![Wazuh sin alertas](<Captura de pantalla (1408).png>)

