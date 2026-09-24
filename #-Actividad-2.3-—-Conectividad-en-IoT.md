# Actividad 2.3 — Conectividad en IoT

## Contexto

Esta actividad extiende el Challenge #2 de monitoreo hídrico: en lugar de un único
dispositivo, diseñamos una red de múltiples nodos de monitoreo (nivel/caudal y
variables meteorológicas) distribuidos en distintos puntos críticos de suministro
y almacenamiento de agua en la región Sabana Centro, comunicados mediante MQTT,
un gateway y una plataforma IoT en la nube.

---

## 1. Descripción del diseño

### Tipo de red

Evaluamos tres alternativas según cobertura, consumo y volumen de datos:

| Tipo | Evaluación |
|---|---|
| PAN | Descartada: alcance insuficiente para la distancia entre puntos de monitoreo |
| **WLAN** | **Elegida**: los nodos están relativamente cerca entre sí, el volumen de datos es bajo, y el consumo de energía es manejable con Wi-Fi |
| LPWAN | Descartada: complejidad innecesaria para este alcance |

### Componentes reutilizados del Challenge #2

- **ESP32**: procesamiento en cada nodo
- **HC-SR04 / JSN-SR04T**: sensor de nivel
- **DHT22**: temperatura y humedad
- **GUVA-S12SD**: radiación UV

### Protocolo MQTT

Elegimos MQTT porque es un protocolo liviano diseñado para dispositivos con
recursos limitados, y porque su patrón de publicación/suscripción encaja con
nuestro escenario: múltiples nodos enviando datos hacia una plataforma central.

**Roles:**
- **Publicadores:** cada nodo ESP32
- **Broker:** recibe y distribuye los mensajes
- **Suscriptores:** la plataforma IoT y el dashboard

**Topics definidos por nodo y variable:**

```
agua/nodo1/nivel
agua/nodo1/temperatura
agua/nodo1/humedad
agua/nodo1/uv

agua/nodo2/nivel
agua/nodo2/temperatura
agua/nodo2/humedad
agua/nodo2/uv

agua/nodo3/nivel
agua/nodo3/temperatura
agua/nodo3/humedad
agua/nodo3/uv
```

Esta estructura permite agregar más nodos en el futuro sin rediseñar la
arquitectura.

### Diagrama del ecosistema IoT

```mermaid
flowchart TD
    S1[Sensores: nivel, temp,<br/>humedad, UV] --> N1[Nodo 1 - ESP32]
    S2[Sensores: nivel, temp,<br/>humedad, UV] --> N2[Nodo 2 - ESP32]
    S3[Sensores: nivel, temp,<br/>humedad, UV] --> N3[Nodo 3 - ESP32]

    N1 -- Wi-Fi --> AP[Access Point]
    N2 -- Wi-Fi --> AP
    N3 -- Wi-Fi --> AP

    AP --> GW[Gateway / Router]
    GW --> INT[Internet]
    INT --> BR[Broker MQTT]
    BR --> PL[Plataforma IoT]
    PL --> DB[Dashboard - HTTP]
    DB --> U[Usuario final]
```

### Direccionamiento IP

| Red | Rango | Dispositivos |
|---|---|---|
| WLAN IoT | 192.168.10.0/24 | Gateway (.1), Nodo1 (.10), Nodo2 (.11), Nodo3 (.12), Nodo-MQTT (.13) |
| Servidores | 192.168.20.0/24 | Gateway (.1), Broker MQTT (.20), Plataforma IoT (.30), Dashboard (.40) |

---

## 2. Proceso de validación en Cisco Packet Tracer

### Topología implementada

La red se construyó con: 3 nodos IoT (MCU-PT) por Wi-Fi, un nodo adicional
(SBC-PT) como cliente MQTT, un Access Point, un router 2911 como gateway, un
switch 2960, un SBC-PT como broker MQTT, un servidor como plataforma IoT y un
PC como dashboard.

<img width="642" height="557" alt="image" src="https://github.com/user-attachments/assets/99326694-dd66-4256-aebf-a0af71e92e2e" />
### Validación de conectividad

Se probó conectividad extremo a extremo en todos los tramos de la red:

```
ping 192.168.20.1    (gateway)      → 0% pérdida
ping 192.168.20.20   (broker)       → 0% pérdida
ping 192.168.20.30   (plataforma)   → 0% pérdida
ping 192.168.10.1    (gateway WLAN) → 0% pérdida
ping 192.168.10.10   (nodo 1)       → 0% pérdida
ping 192.168.10.11   (nodo 2)       → 0% pérdida
ping 192.168.10.12   (nodo 3)       → 0% pérdida
```

<img width="545" height="863" alt="Captura de pantalla 2026-09-21 082223" src="https://github.com/user-attachments/assets/208b0d58-b84d-48a4-ae9d-0ed08617f145" />
El router confirma su función de gateway conectando ambas redes:

```
show ip interface brief
show ip route
```

<img width="858" height="830" alt="Captura de pantalla 2026-09-21 082539" src="https://github.com/user-attachments/assets/85a916a7-4727-4f60-8fa8-98407a58d66e" />
### Validación de MQTT

Se instaló un broker MQTT y se configuró un cliente autenticado en uno de los
nodos de la WLAN. El nodo se conectó al broker, se suscribió a sus propios
topics y publicó las cuatro variables definidas:

```
{"topic":"agua/nodo1/nivel","payload":"75"}
{"topic":"agua/nodo1/temperatura","payload":"22"}
{"topic":"agua/nodo1/humedad","payload":"60"}
{"topic":"agua/nodo1/uv","payload":"5"}
```

<img width="1917" height="1078" alt="Captura de pantalla 2026-09-21 163722" src="https://github.com/user-attachments/assets/5900482b-7c74-408d-abeb-3b5db5354ccb" />
<img width="1917" height="1078" alt="Captura de pantalla 2026-09-21 163844" src="https://github.com/user-attachments/assets/bd7a3786-fabf-4a74-a4b2-a944273fa560" />

El registro de eventos (Event Log) confirma el protocolo funcionando
correctamente: CONNECT → CONNACK → SUBSCRIBE → SUBACK → PUBLISH.


### Retos enfrentados y solución (troubleshooting)

**Problema:** el dashboard (PC) no respondía a ningún ping dentro de la red.

**Diagnóstico:** al ejecutar `ipconfig`, la dirección IP aparecía como `0.0.0.0`,
indicando que no tenía configuración de red asignada.

**Solución:** se configuró la IP estática (`192.168.20.40`), máscara
(`255.255.255.0`) y gateway (`192.168.20.1`) manualmente en el dispositivo.

**Verificación:** tras la corrección, los pings respondieron con 0% de pérdida
en todas las pruebas posteriores.


**Limitación de la herramienta:** Cisco Packet Tracer no incluye un broker MQTT
nativo en el Server-PT genérico. Se resolvió instalando el módulo MQTT
disponible como proyecto Python en el dispositivo SBC-PT (Global Script
Project → "MQTT Broker (Python)"), lo que permitió simular el broker y un
cliente real dentro de la herramienta.

---

## 3. Referencias de apoyo

- [Documentación oficial de MQTT — mqtt.org](https://mqtt.org/)
- [Cisco Packet Tracer — MQTT Protocol Guide](https://www.packettracernetwork.com/internet-of-things/mqtt-protocol.html)

---

## Equipo

- `Victor Luna` — Diseño
- `Federico Munos` — Diseño
- `Diego Gomez` — Validación en Cisco Packet Tracer
