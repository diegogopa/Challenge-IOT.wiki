# Sistema IoT para el monitoreo de disponibilidad y escasez de agua

## Internet de las Cosas – 2026-2

**Universidad de La Sabana – Facultad de Ingeniería**

### Integrantes
- Victor Andres Luna
- Federico Valdez Muñoz
- Diego Alejandro Gómez

### Profesor
Andres Felipe Beltran

---

# Resumen

**AquaMonitor** es un ecosistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de almacenamiento de la región de Sabana Centro, Cundinamarca, en el contexto del fenómeno de El Niño 2026. En el Challenge #3 el prototipo evoluciona a una arquitectura de tres capas:

**1. Dispositivo IoT (ESP32 DevKit V1, firmware v4.0).** Integra cuatro sensores: HC-SR04 (nivel, con compensación de la velocidad del sonido por temperatura), DHT22 (temperatura y humedad), GUVA-S12SD (radiación UV) y BMP180 (presión). Una lógica de fusión basada en reglas combina nivel, tasa de cambio, un índice de evaporación potencial y la tendencia de la presión para clasificar cinco estados: **OK**, **DESBORDE**, **FUGA**, **SEQUÍA** y **ERROR_SENSOR**, con histéresis. Medición y transmisión corren en **tareas FreeRTOS independientes** del hilo principal. Las alertas *in situ* (OLED y buzzer) y un tablero web local en la WLAN funcionan aunque falle la red o la nube.

**2. Gateway IoT (Raspberry Pi 5).** Un broker **Mosquitto** recibe por **MQTT** la telemetría y los eventos del ESP32. Un servicio en Python los guarda en una base de datos local **SQLite** antes de enviarlos, los valida y promedia, ejecuta el **módulo de IA** y los publica en la nube. Si se cae Internet, los datos se reenvían después con su hora original.

**3. Nube (Ubidots).** Un tablero global accesible desde cualquier parte de Colombia, solo para usuarios autorizados, muestra el valor actual, el histórico y las alertas; envía **notificaciones** y permite **desactivar la alarma física** a distancia.

El **módulo de IA** pronostica cuántas horas faltan para llegar al nivel crítico (recta robusta de Theil–Sen sobre el histórico), detecta descensos anómalos (puntaje z robusto) y genera una **recomendación** para la autoridad con IA generativa (Gemini), con respaldo por reglas.

## Abstract

**AquaMonitor** is a low-cost IoT ecosystem for monitoring water availability and scarcity at critical storage points in the Sabana Centro region (Cundinamarca, Colombia) during the 2026 El Niño event. In Challenge #3 the prototype becomes a three-layer architecture.

An **ESP32 node (firmware v4.0)** measures water level, temperature, humidity, UV index and barometric pressure, and classifies five states (OK, OVERFLOW, LEAK, DROUGHT, SENSOR_ERROR) through rule-based sensor fusion. Sensing and transmission run in dedicated FreeRTOS tasks, and on-site alerts and the local dashboard keep working without the network.

A **Raspberry Pi 5 gateway** runs a Mosquitto broker, stores every MQTT message in a local SQLite database before forwarding it, aggregates and validates the data, runs the AI module and publishes to **Ubidots** over MQTT/TLS, with store-and-forward when the Internet connection is lost.

The **cloud dashboard**, restricted to authorized users, provides current values, history, notifications and remote silencing of the physical alarm. The **AI module** forecasts the time to critical level (robust Theil–Sen regression), detects abnormal drops (robust z-score) and generates operational recommendations with a generative AI API (Gemini), with a rule-based fallback.

## Entregables

- [Repositorio del código](https://github.com/diegogopa/Challenge-IOT): `firmware/` (ESP32 v4.0), `gateway/` (Raspberry Pi), `docs/` (guía de Ubidots)
- [Wiki del proyecto](https://github.com/diegogopa/Challenge-IOT/wiki)
- **Video de validación (Challenge #3):** `[PEGAR ENLACE AL VIDEO]`
- Video del Challenge #2: `[ENLACE]`

## Estructura de la documentación

| Bloque | Secciones |
|---|---|
| Contexto y planteamiento | 1 – 3 |
| Dispositivo IoT (diseño e implementación) | 4 – 9, 17 |
| Ecosistema IoT del Challenge #3 | 20 – 23 |
| Validación experimental | 10, 11, 24, 12 |
| Negocio y cierre | 13, 14, 19, 25 |
| Material complementario | 15, 16, 18 |

## Navegación

1. [Información del proyecto](01.-Informacion-del-proyecto)
2. [Contexto, problema y objetivos](02.-Contexto-problema-y-objetivos)
3. [Requisitos y restricciones](03.-Requisitos-y-restricciones)
4. [Componentes y selección tecnológica](04.-Componentes-y-seleccion-tecnologica)
5. [Arquitectura del sistema](05.-Arquitectura-del-sistema)
6. [Diseño de hardware](06.-Diseno-de-hardware)
7. [Diseño de software](07.-Diseno-de-software)
8. [Lógica de fusión](08.-Logica-de-fusion)
9. [Implementación](09.-Implementacion)
10. [Configuración experimental](10.-Configuracion-experimental)
11. [Pruebas y resultados (dispositivo)](11.-Pruebas-y-resultados)
12. [Autoevaluación](12.-Autoevaluacion)
13. [Modelo de negocio](13.-Modelo-de-negocio)
14. [Conclusiones y trabajo futuro](14.-Conclusiones-y-trabajo-futuro)
15. [Anexos](15.-Anexos)
16. [Declaración de uso de Inteligencia Artificial](16.-Declaración-de-uso-de-Inteligencia-Artificial)
17. [Carcasa y montaje físico](17.-Carcasa-y-montaje-físico)
18. [Checklist de entrega](18.-Checklist-de-entrega)
19. [Mejoras respecto al Challenge #1](19.-Mejoras-respecto-al-Challenge-%231)
20. [Gateway IoT y base de datos](20.-Gateway-IoT-y-base-de-datos)
21. [Comunicación MQTT](21.-Comunicacion-MQTT)
22. [Plataforma en la nube](22.-Plataforma-en-la-nube)
23. [Módulo de inteligencia artificial](23.-Modulo-de-inteligencia-artificial)
24. [Pruebas del ecosistema IoT](24.-Pruebas-del-ecosistema-IoT)
25. [Mejoras respecto al Challenge #2](25.-Mejoras-respecto-al-Challenge-2)
