# 🛡️ Enterprise SOC & Threat Hunting Lab (Zero Trust Architecture)

![Estado](https://img.shields.io/badge/Estado-Completado-success)
![Categoría](https://img.shields.io/badge/Categoría-Blue_Team_/_Red_Team-blue)
![Tecnologías](https://img.shields.io/badge/Stack-FortiGate_%7C_Wazuh_%7C_AD_DS_%7C_LAPS_%7C_Windows10_%7C_Linux-orange)

Bienvenido a mi laboratorio corporativo de ciberseguridad. Este proyecto documenta la construcción, fortificación y puesta a prueba de una arquitectura de red empresarial segmentada (Zero Trust), integrando gestión de identidades híbrida y capacidades XDR.

## 🗺️ Arquitectura de Red y Telemetría

La infraestructura está dividida físicamente a través de un Next-Generation Firewall (NGFW), garantizando el aislamiento de zonas y la visibilidad total del tráfico.

```mermaid
graph TD
    %% 1. Definición de Paleta de Colores
    classDef firewall fill:#e74c3c,stroke:#c0392b,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef siem fill:#f39c12,stroke:#d68910,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef cloud fill:#2980b9,stroke:#1f618d,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef server fill:#27ae60,stroke:#1e8449,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef endpoint fill:#7f8c8d,stroke:#616a6b,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef hacker fill:#000000,stroke:#e74c3c,stroke-width:2px,color:#fff,rx:5px,ry:5px;
    classDef bastion fill:#8e44ad,stroke:#71368a,stroke-width:2px,color:#fff,rx:5px,ry:5px;

    %% 2. Capa Nube (Azure)
    subgraph Nube [Microsoft Azure Cloud]
        Entra(Microsoft Entra ID P2):::cloud
        Sentinel(Microsoft Sentinel):::cloud
    end

    %% 3. Capa Local (On-Premise)
    subgraph Local [Infraestructura On-Premise / VMware]
        
        Forti{FortiGate NGFW}:::firewall

        subgraph VLAN10 [VLAN 10 - Red SOC & Management]
            Kali(Kali Linux):::hacker
            Wazuh(Wazuh XDR):::siem
            Nagios(Nagios Core):::siem
            Jump(Jump Server Bastion):::bastion
        end

        subgraph VLAN20 [VLAN 20 - Red Corporativa]
            DC01[(DC01 - Active Directory)]:::server
            Win10(Windows 10 Endpoint):::endpoint
            Ubuntu(Ubuntu Desktop):::endpoint
        end
    end

    %% 4. Flujos de Red y Ataques
    Kali -->|Ataque SMB| Forti
    Forti -->|Fuerza Bruta 445| DC01
    
    %% Identidad Híbrida y Cloud
    DC01 -->|Sincronización Híbrida| Entra
    Ubuntu -->|SSSD / Kerberos| DC01
    Entra -->|Diagnostic Settings| Sentinel
    
    %% Telemetría (Wazuh XDR)
    Forti -.->|Syslog UDP 514| Wazuh
    DC01 -.->|Agente XDR| Wazuh
    Win10 -.->|Agente XDR| Wazuh
    Ubuntu -.->|Agente XDR| Wazuh

    %% Monitorización (Nagios)
    Nagios -.->|SNMP / ICMP| Forti
    Nagios -.->|SNMP / ICMP| DC01
    Nagios -.->|SNMP / ICMP| Wazuh

    %% Flujos de Administración (Bastion / Zero Trust)
    Jump -->|RDP Exclusivo| DC01
    Jump -->|SSH| Wazuh
    Jump -->|SSH| Ubuntu

    %% 5. Estilos de Fondo
    style Nube fill:#ebf5fb,stroke:#2980b9,stroke-width:2px,color:#000
    style Local fill:#f2f3f4,stroke:#7f8c8d,stroke-width:2px,color:#000
    style VLAN10 fill:#fdedec,stroke:#e74c3c,stroke-width:2px,color:#000
    style VLAN20 fill:#e9f7ef,stroke:#27ae60,stroke-width:2px,color:#000
```

* **Red SOC (VLAN 10):** Entorno de gestión y operaciones ofensivas/defensivas (Kali Linux, Wazuh Manager).
* **Red Corporativa (VLAN 20):** Entorno de producción protegido, gobernado por Active Directory (Windows Server 2022, Win 10, Ubuntu).
* **Jump Server (Bastion Host):** Implementación de un servidor de salto como único punto de entrada autorizado (choke point) para la administración por RDP/SSH de la infraestructura, bloqueando el acceso de gestión directo desde los endpoints de usuario.
* **Monitorización Activa (Nagios Core):** Despliegue de un sistema de monitorización para auditar el uptime y consumo de recursos (CPU, RAM, Disco) de los servidores críticos mediante protocolos SNMP y chequeos activos, garantizando la resiliencia operativa del SOC.

## 🛡️ Hardening y Gestión de Identidades (Tier 0)

Para fortificar la Red Corporativa y el entorno Cloud, se aplicó una filosofía **Zero Trust** estricta, asumiendo que la identidad es el nuevo perímetro:

### Infraestructura On-Premise
* **Microsoft LAPS:** Rotación automatizada de contraseñas de administrador local en toda la flota, mitigando ataques de movimiento lateral.
* **AppLocker (Whitelisting):** Implementación de políticas de restricción de ejecución a nivel de kernel basadas en firmas digitales (Publisher Rules) para bloquear binarios no autorizados.
* **Identidad Híbrida:** Integración de endpoints Linux (Ubuntu) en Active Directory mediante SSSD y Kerberos, permitiendo una gestión de ciclo de vida de usuarios centralizada.
* **PAW (Privileged Access Workstation):** Administración del dominio vía Windows Admin Center en modo Gateway, evitando la exposición interactiva de credenciales (Mitigación Pass-the-Hash).

### Infraestructura Cloud (Microsoft Entra ID P2)
* **Identidades Just-In-Time (JIT):** Implementación de Privileged Identity Management (PIM). Los privilegios de Administrador Global / Propietario no son estáticos; se solicitan de forma temporal, justificada y auditada exclusivamente cuando se requiere realizar cambios de infraestructura.
* **Cuenta Breakglass:** Despliegue de una cuenta de emergencia con privilegios permanentes, excluida de políticas restrictivas y monitorizada 24/7, garantizando el acceso en caso de bloqueo catastrófico del tenant.
* **Protección Dinámica:** Uso de Smart Lockout nativo para absorber ataques de fuerza bruta y password spraying bloqueando la IP maliciosa sin causar denegación de servicio (DoS) al usuario legítimo.

## 🕵️ Ingeniería de Detección (SIEM/XDR)

El SOC utiliza una arquitectura dual para abarcar telemetría local y en la nube.

### Wazuh XDR (On-Premise)
* **Custom EDR ([Security Coach](https://github.com/xXMurallaXx/security-coach)):** Creación de decodificadores y reglas XML propias para monitorizar la actividad del navegador (Phishing, Typosquatting, Homograph attacks) mapeadas con el framework **MITRE ATT&CK**.
* **Integración Perimetral:** Ingesta de logs desde el NGFW FortiGate vía Syslog (UDP 514), permitiendo correlacionar bloqueos de red con eventos del sistema operativo.

### Microsoft Sentinel (Cloud SIEM)
* **Despliegue de Infraestructura Log Analytics:** Creación de un Workspace dedicado y aislado para la retención forense de logs de seguridad en Azure.
* **Ingesta Forzada (Diagnostic Settings):** Configuración de la tubería de telemetría inyectando Audit Logs y Sign-in Logs desde el backend de Entra ID hacia Sentinel, evitando dependencias de la interfaz gráfica.
* **Detección Automatizada (KQL):** Transformación del Threat Hunting manual en vigilancia 24/7 mediante la creación de Reglas Analíticas (Analytics Rules) en el portal unificado de Microsoft Defender.

**Código KQL de Detección (Fuerza Bruta):**
```kusto
SigninLogs
| where ResultType == "50126"
| summarize FailedCount = count(), TimeGenerated = max(TimeGenerated) by UserPrincipalName, IPAddress, Location
| where FailedCount >= 3
```

## ⚔️ Simulación de Ataque vs. Defensa (Red & Blue Team)

### 1. Ataque T1110 - SMB Brute Force
Se simuló un ataque de diccionario masivo desde Kali Linux contra el Controlador de Dominio utilizando `CrackMapExec`.

* **Ofensiva:** Ejecución de fuerza bruta sobre el puerto 445 (SMB) para identificar cuentas comprometidas.
* **Defensiva:** Detección en tiempo real en Wazuh de los Event IDs 4625 (Logon Failure) y 4624 (Success), gracias a la configuración de GPOs de auditoría avanzada.

| Visión del Atacante (Kali) | Respuesta del SOC (Wazuh) |
| :--- | :--- |
| ![Ataque Kali](assets/images/crackmapexec-attack.png) | ![Detección SIEM](assets/images/image_eba081.png) |

> **Incidencia Cerrada:** Tras detectar el compromiso de la cuenta `jperez`, el SOC ejecutó el protocolo de respuesta a incidentes rotando las credenciales de forma inmediata en el Active Directory.

### 2. Ataque T1110.003 - Password Spraying / Brute Force (Cloud)
Se simuló un ataque de inicio de sesión persistente contra Microsoft Entra ID.

* **Ofensiva:** Generación de múltiples intentos fallidos de autenticación (contraseña incorrecta) desde una sesión no persistente para forzar la emisión de códigos 50126.
* **Defensiva:** La regla analítica personalizada en Sentinel interceptó los logs, agrupó los eventos superando el umbral (FailedCount >= 3) y disparó un Incidente crítico con Mapeo de Entidades (Entity Mapping) exacto.

| Threat Hunting KQL (Validación) | Incidente Correlacionado en Defender (ID 1) |
| :--- | :--- |
| ![Advanced Hunting Entra ID](assets/images/kql-hunting-entra.png) | ![Incidente Sentinel Defender](assets/images/defender-incident-id1.png) |

> **Respuesta a Incidente:** El motor del SIEM correlacionó correctamente el origen (IPAddress) y el activo afectado (UserPrincipalName), dibujando el grafo de ataque y preparándolo para una futura automatización de respuesta vía SOAR (bloqueo en perímetro).

## 🛠️ Troubleshooting y Desafíos Técnicos

1. **Resolución de conflictos en AppLocker:** Troubleshooting del servicio `appidsvc` y transición de reglas de ruta a reglas de editor para soportar actualizaciones de software automáticas.
2. **Visibilidad de Red:** Configuración del modo Bridge en VMware y desactivación selectiva de NAT en FortiGate para garantizar la trazabilidad de la IP de origen en el SIEM.
3. **Persistencia de Telemetría:** Configuración de bloques `<remote>` en Wazuh Manager para la escucha de eventos Syslog externos aplicando Zero Trust por IP.
4. **Bugs de Interfaz en Detección Cloud (Sentinel):** Resolución de errores de esquema (Parser Errors) del portal clásico de Sentinel al utilizar comandos KQL destructivos (summarize). Solucionado mediante offloading de la lógica al Asistente Unificado de Microsoft Defender XDR y el uso de la función max(TimeGenerated) para preservar la línea de tiempo forense.
5. **Cruce de Variables en Entity Mapping:** Corrección de la asignación errónea de variables en Sentinel para asegurar que el SOAR reciba parámetros tipados correctamente (UPN para identidades, IP para objetos de red), evitando la corrupción del grafo de incidentes.

## 📬 Contacto e Identidad Digital

Puedes visualizar la infraestructura operativa en producción, auditar los proyectos o descargar mi CV directamente en el portal:

🌐 **Web en Producción:** https://fran-alpuente.vercel.app/
💼 **Contacta conmigo en LinkedIn:** https://www.linkedin.com/in/francisco-jose-alpuente-santos-/

---
*Diseñado bajo los principios de "Secure by Design" e Integración Continua.*