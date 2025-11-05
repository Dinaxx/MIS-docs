# 📝 ADR 0001: Cambio de API Gateway de Kong a Apache APISix

## 1. Metadatos

* **Estado:** Revisión
* **Fecha:** 2025-11-05
* **Autores:** Raúl Hernández
* **ADR Sustituido:** N/A (Asumimos que es la primera decisión formal sobre el Gateway)

---

## 2. Contexto

La arquitectura del sistema requiere un componente de **API Gateway** robusto y escalable para manejar el tráfico, aplicar políticas de seguridad (autenticación/autorización), y gestionar la orquestación de servicios (enrutamiento).

Actualmente, se había seleccionado **Kong** como la API Gateway. Sin embargo, al evaluar los requisitos y las características necesarias para la operativa (tales como *rate limiting* avanzado, *plugins* específicos, o capacidades de *observability*), se determinó que **las funcionalidades requeridas se encuentran únicamente en las versiones de pago de Kong**. Esto representa una limitación inaceptable para mantener un modelo de bajo costo/gratuito y al mismo tiempo asegurar la capacidad operativa necesaria del *Gateway*.

Se requiere una solución **Open Source** que provea una funcionalidad de nivel empresarial sin la restricción de costos de licencia.

---

## 3. Opciones Consideradas

| Opción | Descripción | Pros | Contras |
| :--- | :--- | :--- | :--- |
| **1. Apache APISix** | API Gateway de código abierto basada en Nginx y LuaJIT. | Alta capacidad y rendimiento comprobado. **Todas las características clave de Gateway (incluyendo *rate limiting* avanzado y *plugins*) están disponibles en la versión gratuita/Open Source.** Excelente ecosistema de *plugins* y flexibilidad. | **Más técnico y complejo de configurar/mantener.** La versión gratuita carece de una Interfaz Gráfica de Usuario (GUI) oficial, obligando a la gestión vía API y archivos de configuración. |
| **2. Kong** | API Gateway Open Source y comercial. | Gran comunidad y documentación. Fácil de implementar al inicio. Provee una interfaz gráfica en sus versiones de pago. | **Funcionalidades críticas requeridas (el factor decisivo) están bloqueadas o limitadas a las versiones de pago.** Esto anula el modelo de bajo costo. |

---

## 4. Decisión

Se decide **reemplazar Kong por Apache APISix** como el componente principal de la API Gateway para el sistema.

Esta decisión se basa fundamentalmente en la necesidad de acceder a **características de nivel empresarial sin incurrir en costos de licencia**, lo cual APISix ofrece a través de su licencia Open Source. La **capacidad y el conjunto de *plugins* disponibles gratuitamente en APISix superan las restricciones impuestas por la versión gratuita de Kong**, satisfaciendo así nuestros requisitos funcionales y no funcionales (costo y rendimiento).

---

## 5. Consecuencias

### Positivas (+)
* **Capacidad Funcional:** Se obtiene acceso completo a características avanzadas de Gateway (*rate limiting*, *circuit breakers*, *plugins* de observabilidad) sin costo de licencia.
* **Rendimiento:** APISix es conocido por su alto rendimiento y baja latencia.
* **Alineación de Costos:** Se mantiene la estrategia de utilizar *software* Open Source para componentes de infraestructura clave.

### Negativas (-)
* **Complejidad de Mantenimiento:** La **ausencia de una Interfaz Gráfica de Usuario (GUI) en la versión gratuita** significa que la gestión y configuración se realizarán exclusivamente a través de la API y *scripts*, lo que requiere un perfil más técnico y aumenta la complejidad operativa del mantenimiento.
* **Esfuerzo de Migración:** Se requiere tiempo y recursos para migrar todas las rutas, configuraciones y políticas existentes de la sintaxis de Kong a la sintaxis y el *stack* de APISix.
* **Curva de Aprendizaje:** El equipo de operaciones y desarrollo deberá familiarizarse con la arquitectura, los comandos y el ecosistema de APISix.

---

**Trabajo Posterior Requerido:**

* Desarrollar *scripts* y automatización para la gestión y despliegue de APISix (ej: usando Terraform, Ansible, etc.) para mitigar la falta de una GUI.
* Actualizar la documentación de infraestructura y de operaciones.
* Planificar la migración de las rutas de Kong a APISix en un entorno de desarrollo/staging.