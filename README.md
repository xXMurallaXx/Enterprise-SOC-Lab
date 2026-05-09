# 🛡️ Enterprise SOC & Threat Hunting Lab (Zero Trust Architecture)

![Estado](https://img.shields.io/badge/Estado-Completado-success)
![Categoría](https://img.shields.io/badge/Categoría-Blue_Team_/_Red_Team-blue)
![Tecnologías](https://img.shields.io/badge/Stack-FortiGate_%7C_Wazuh_%7C_AD_DS_%7C_LAPS_%7C_Windows10_%7C_Linux-orange)

Bienvenido a mi laboratorio corporativo de ciberseguridad. Este proyecto documenta la construcción, fortificación y puesta a prueba de una arquitectura de red empresarial segmentada (Zero Trust), integrando gestión de identidades híbrida y capacidades XDR.

## 🗺️ Arquitectura de Red y Telemetría

La infraestructura está dividida físicamente a través de un Next-Generation Firewall (NGFW), garantizando el aislamiento de zonas y la visibilidad total del tráfico.

![Diagrama de Arquitectura](assets/images/arquitectura-soc.png)

* **Red SOC (VLAN 10):** Entorno de gestión y operaciones ofensivas/defensivas (Kali Linux, Wazuh Manager).
* **Red Corporativa (VLAN 20):** Entorno de producción protegido, gobernado por Active Directory (Windows Server 2022, Win 10, Ubuntu).

## 🛡️ Hardening y Gestión de Identidades (Tier 0)

Para fortificar la Red Corporativa, se aplicó una filosofía **Zero Trust** en el endpoint y una gestión estricta de privilegios:

* **Microsoft LAPS:** Rotación automatizada de contraseñas de administrador local en toda la flota, mitigando ataques de movimiento lateral.
* **AppLocker (Whitelisting):** Implementación de políticas de restricción de ejecución a nivel de kernel basadas en firmas digitales (Publisher Rules) para bloquear binarios no autorizados.
* **Identidad Híbrida:** Integración de endpoints Linux (Ubuntu) en Active Directory mediante `SSSD` y Kerberos, permitiendo una gestión de ciclo de vida de usuarios centralizada.
* **PAW (Privileged Access Workstation):** Administración del dominio vía Windows Admin Center en modo Gateway, evitando la exposición interactiva de credenciales (Mitigación Pass-the-Hash).

## 🕵️ Ingeniería de Detección (SIEM/XDR)

El SOC utiliza **Wazuh** como cerebro central, enriquecido con reglas personalizadas y telemetría perimetral.

* **Custom EDR ([Security Coach](https://github.com/xXMurallaXx/security-coach)):** Creación de decodificadores y reglas XML propias para monitorizar la actividad del navegador (Phishing, Typosquatting, Homograph attacks) mapeadas con el framework **MITRE ATT&CK**..
* **Integración XDR:** Ingesta de logs perimetrales desde el **NGFW FortiGate** vía Syslog (UDP 514), permitiendo correlacionar bloqueos de red con eventos del sistema operativo.

## ⚔️ Simulación de Ataque vs. Defensa (Red & Blue Team)

### Ataque T1110 - SMB Brute Force
Se simuló un ataque de diccionario masivo desde Kali Linux contra el Controlador de Dominio utilizando `CrackMapExec`.

* **Ofensiva:** Ejecución de fuerza bruta sobre el puerto 445 (SMB) para identificar cuentas comprometidas.
* **Defensiva:** Detección en tiempo real en Wazuh de los Event IDs 4625 (Logon Failure) y 4624 (Success), gracias a la configuración de GPOs de auditoría avanzada.

| Visión del Atacante (Kali) | Respuesta del SOC (Wazuh) |
| :--- | :--- |
| ![Ataque Kali](assets/images/crackmapexec-attack.png) | ![Detección SIEM](assets/images/image_eba081.png) |

> **Incidencia Cerrada:** Tras detectar el compromiso de la cuenta `jperez`, el SOC ejecutó el protocolo de respuesta a incidentes rotando las credenciales de forma inmediata en el Active Directory.

## 🛠️ Troubleshooting y Desafíos Técnicos

1. **Resolución de conflictos en AppLocker:** Troubleshooting del servicio `appidsvc` y transición de reglas de ruta a reglas de editor para soportar actualizaciones de software automáticas.
2. **Visibilidad de Red:** Configuración del modo Bridge en VMware y desactivación selectiva de NAT en FortiGate para garantizar la trazabilidad de la IP de origen en el SIEM.
3. **Persistencia de Telemetría:** Configuración de bloques `<remote>` en Wazuh Manager para la escucha de eventos Syslog externos aplicando Zero Trust por IP.