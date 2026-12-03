# Laboratorio SOC con Wazuh SIEM (Docker Single-Node)

Despliegue y validación de un entorno SIEM/XDR basado en **Wazuh 4.8.0** sobre contenedorización Docker en Ubuntu Server, con monitorización de endpoints Windows mediante agente oficial.

## Arquitectura del laboratorio

* **Servidor SIEM (Manager, Indexer y Dashboard):** Máquina virtual Ubuntu Server desplegada con Docker Compose (`single-node`).
* **Endpoint monitorizado:** Estación Windows 11 con Wazuh Agent `4.8.0` conectado por TCP (`1514` para envío de eventos y `1515` para registro).
* **Capacidades activas:** File Integrity Monitoring (FIM / `syscheck`), Security Configuration Assessment (SCA), Vulnerability Detection y gestión centralizada de reglas/decodificadores.

## Estructura del repositorio

```text
soc-wazuh-lab/
├── docker/
│   ├── docker-compose.yml           # Definición del stack Wazuh 4.8.0 (single-node)
│   └── generate-indexer-certs.yml   # Generador de certificados SSL internos
├── config/
│   └── manager/
│       ├── ossec.conf               # Configuración principal del Wazuh Manager
│       ├── local_rules.xml          # Reglas de detección personalizadas
│       └── local_decoder.xml        # Decodificadores personalizados
├── docs/                            # Evidencias y capturas del Dashboard y agentes
└── README.md

## Casos de uso implementados (`local_rules.xml`)

* **Regla `100100` (Nivel 12 — MITRE `T1136.001`):** Detecta la creación de cuentas de usuario locales en endpoints Windows (`if_sid: 60109`).
* **Regla `100101` (Nivel 12 — MITRE `T1098`):** Detecta la incorporación de usuarios a grupos locales en Windows (`if_sid: 60110`).

### Evidencia de detección en Dashboard

![Alertas personalizadas 100100 y 100101 en Wazuh](docs/alertas-persistencia.png)
