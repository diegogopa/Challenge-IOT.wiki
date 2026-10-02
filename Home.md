# Sistema IoT para el monitoreo de disponibilidad y escasez de agua

## Internet de las Cosas – 2026-2

**Universidad de La Sabana – Facultad de Ingeniería**

### Integrantes
- Victor Andres Luna
- Federico Valdez Munoz
- Diego Alejandro Gómez

### Profesor
Andres Felipe Beltran

---

# Resumen

El presente proyecto desarrolla un prototipo funcional de Internet de las Cosas (IoT) orientado al monitoreo local de condiciones asociadas con la disponibilidad y escasez de agua en puntos críticos de almacenamiento de la región de Sabana Centro, Cundinamarca.

El sistema utiliza un microcontrolador ESP32 DevKit V1 como unidad central de procesamiento e integra sensores para obtener información relacionada con el nivel de agua y las condiciones ambientales:

- **HC-SR04:** medición de distancia hasta la superficie del agua.
- **DHT22:** medición de temperatura y humedad relativa.
- **GUVA-S12SD:** medición de radiación ultravioleta mediante una señal analógica.
- **BMP180:** medición de presión atmosférica, comunicándose mediante protocolo I2C compartiendo el mismo bus que la pantalla OLED.

El nivel de agua se estima a partir de la distancia medida por el HC-SR04. La versión Challenge #2 incorpora filtrado por mediana y EMA, cálculo de tendencia y tasa de cambio, detección de fugas y detección de fallas del sensor. El sistema clasifica las condiciones en cinco estados: **OK** (normal), **DESBORDE** (nivel ≥ 95 %), **FUGA** (caída de nivel más rápida de lo que explica la evaporación esperada), **SEQUÍA** (nivel bajo, con un umbral más estricto si la presión atmosférica muestra una tendencia a la baja) y **ERROR_SENSOR** (fallas de lectura persistentes en algún sensor).

La operación crítica permanece local: la clasificación y las alertas mediante OLED y buzzer no dependen de Internet. Adicionalmente, el ESP32 puede conectarse mediante WiFi a una WLAN local para ofrecer un tablero web embebido con autenticación, restricción por subred, histórico de mediciones y control para silenciar la alarma.

El histórico mantiene hasta 60 muestras en RAM, mientras que los eventos de cambio de estado se registran localmente. La solución no requiere nube ni servidores externos para ejecutar la detección y las alertas.

## Abstract

This project develops a functional Internet of Things (IoT) prototype for local monitoring of conditions related to water availability and scarcity in critical storage points in the Sabana Centro region of Cundinamarca, Colombia.

The system uses an ESP32 DevKit V1 as its central processing unit and integrates an HC-SR04 ultrasonic sensor for water-level estimation, a DHT22 sensor for temperature and relative humidity, and a GUVA-S12SD sensor for ultraviolet radiation.

The Challenge #2 version improves the original prototype by adding median and EMA filtering, trend and rate-of-change estimation, hysteresis, leak detection, sensor-failure detection, concurrent sensing protected by a mutex, and an embedded web dashboard. Local detection and physical alerts remain independent of Internet connectivity. WiFi is used only as an optional local monitoring channel within the authorized WLAN.

## Entregables

- [Repositorio del código](https://github.com/diegogopa/Challenge-IOT)
- [Wiki del proyecto](https://github.com/diegogopa/Challenge-IOT/wiki)
- **Video demostrativo:** `[PEGAR ENLACE AL VIDEO]`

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
11. [Pruebas y resultados](11.-Pruebas-y-resultados)
12. [Autoevaluación](12.-Autoevaluacion)
13. [Modelo de negocio](13.-Modelo-de-negocio)
14. [Conclusiones y trabajo futuro](14.-Conclusiones-y-trabajo-futuro)
15. [Anexos](15.-Anexos)
16. [Declaración de uso de Inteligencia Artificial](16.-Declaracion-de-uso-de-Inteligencia-Artificial)
17. [Carcasa y montaje físico](17.-Carcasa-y-montaje-fisico)
18. [Checklist de entrega](18.-Checklist-de-entrega)
19. [Mejoras respecto al Challenge #1](19.-Mejoras-respecto-al-Challenge-1)
