# Sistema IoT para el monitoreo de disponibilidad y escasez de agua

## Internet de las Cosas – 2026-2

**Universidad de La Sabana**
**Facultad de Ingeniería**

### Integrantes

* **Victor Andres Luna**
* **Federico Valdez Munoz**
* **Diego Alejandro Gómez**

### Profesor

**Andres Felipe Beltran**

---

# Resumen

El presente proyecto desarrolla un prototipo funcional de Internet de las Cosas (IoT) orientado al monitoreo local de condiciones asociadas con la disponibilidad y escasez de agua en puntos críticos de almacenamiento de la región de Sabana Centro, Cundinamarca.

El sistema utiliza un microcontrolador **ESP32 DevKit V1** como unidad central de procesamiento. El prototipo integra sensores para obtener información relacionada con el nivel de agua y las condiciones ambientales.

Los sensores utilizados son:

* **HC-SR04:** medición de distancia hasta la superficie del agua.
* **DHT22:** medición de temperatura y humedad relativa.
* **GUVA-S12SD:** medición de radiación ultravioleta mediante una señal analógica.

La distancia obtenida mediante el HC-SR04 se utiliza para estimar el porcentaje de agua disponible dentro de un recipiente o tanque. Las variables ambientales se procesan localmente en el ESP32 y se combinan mediante una estrategia de lógica de fusión basada en puntuación de riesgo.

El sistema clasifica las condiciones en tres estados:

* **NORMAL**
* **PRECAUCIÓN**
* **CRÍTICO**

La información se muestra en tiempo real mediante una pantalla **OLED I2C**, mientras que un **buzzer activo** proporciona una alerta sonora cuando se alcanza una condición de riesgo.

A diferencia de una solución conectada a Internet, el prototipo realiza todo el procesamiento de manera local. Por lo tanto, no depende de Wi-Fi, Bluetooth, Internet, servidores externos o servicios en la nube para realizar la detección y generación de alertas.

La solución busca demostrar cómo un sistema IoT de bajo costo puede integrar múltiples variables ambientales para apoyar la identificación temprana de condiciones asociadas con la disminución de la disponibilidad de agua.

---

# Navegación

1. [[Información del proyecto](https://claude.ai/chat/01.-Informacion-del-proyecto)](01.-Informacion-del-proyecto)
2. [[Contexto, problema y objetivos](https://claude.ai/chat/02.-Contexto-problema-y-objetivos)](02.-Contexto-problema-y-objetivos)
3. [[Requisitos y restricciones](https://claude.ai/chat/03.-Requisitos-y-restricciones)](03.-Requisitos-y-restricciones)
4. [[Componentes y selección tecnológica](https://claude.ai/chat/04.-Componentes-y-seleccion-tecnologica)](04.-Componentes-y-seleccion-tecnologica)
5. [[Arquitectura del sistema](https://claude.ai/chat/05.-Arquitectura-del-sistema)](05.-Arquitectura-del-sistema)
6. [[Diseño de hardware](https://claude.ai/chat/06.-Diseno-de-hardware)](06.-Diseno-de-hardware)
7. [[Diseño de software](https://claude.ai/chat/07.-Diseno-de-software)](07.-Diseno-de-software)
8. [[Lógica de fusión](https://claude.ai/chat/08.-Logica-de-fusion)](08.-Logica-de-fusion)
9. [[Implementación](https://claude.ai/chat/09.-Implementacion)](09.-Implementacion)
10. [[Configuración experimental](https://claude.ai/chat/10.-Configuracion-experimental)](10.-Configuracion-experimental)
11. [[Pruebas y resultados](https://claude.ai/chat/11.-Pruebas-y-resultados)](11.-Pruebas-y-resultados)
12. [[Autoevaluación](https://claude.ai/chat/12.-Autoevaluacion)](12.-Autoevaluacion)
13. [[Modelo de negocio](https://claude.ai/chat/13.-Modelo-de-negocio)](13.-Modelo-de-negocio)
14. [[Conclusiones y trabajo futuro](https://claude.ai/chat/14.-Conclusiones-y-trabajo-futuro)](14.-Conclusiones-y-trabajo-futuro)
15. [[Uso de Inteligencia Artificial](https://claude.ai/chat/15.-Uso-de-Inteligencia-Artificial)](15.-Uso-de-Inteligencia-Artificial)
16. [[Anexos](https://claude.ai/chat/16.-Anexos)](16.-Anexos)