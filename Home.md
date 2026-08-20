# Sistema IoT para el monitoreo de disponibilidad y escasez de agua

## Internet de las Cosas – 2026-2

**Universidad de La Sabana**  
**Facultad de Ingeniería**

### Integrantes

- **Victor Andres Luna**
- **Federico Valdez Munoz**
- **Diego Alejandro Gómez**

### Profesor

**Andres Felipe Beltran**

---

# Resumen

El presente proyecto desarrolla un prototipo funcional de Internet de
las Cosas (IoT) orientado al monitoreo local de condiciones asociadas
con la disponibilidad y escasez de agua en puntos críticos de
almacenamiento de la región de Sabana Centro, Cundinamarca.

El sistema utiliza un microcontrolador ESP32 como unidad central de
procesamiento y diferentes sensores para obtener información ambiental
e hidráulica.

La versión actual del prototipo utiliza un sensor DHT22 para medir
temperatura y humedad relativa, y un sensor HC-SR04 para obtener la
distancia respecto a la superficie del agua y estimar el nivel de
almacenamiento.

Las variables son procesadas localmente mediante una estrategia de
fusión basada en puntuación. El resultado permite clasificar la
situación en tres estados: NORMAL, PRECAUCIÓN y ALERTA.

La solución incorpora mecanismos de notificación in situ mediante una
pantalla LCD, indicadores LED y una alarma sonora. De esta manera, el
sistema puede generar una alerta local sin depender de Internet,
Wi-Fi, Bluetooth u otra infraestructura de comunicación convencional.

Durante la etapa de desarrollo se implementó adicionalmente un modo de
simulación que permite representar un descenso progresivo del nivel de
agua y evaluar el comportamiento del sistema ante diferentes
condiciones ambientales.

---

# Navegación

1. [Información del proyecto](01.-Información-del-proyecto)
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
15. [Uso de Inteligencia Artificial](15.-Uso-de-Inteligencia-Artificial)
16. [Anexos](16.-Anexos)