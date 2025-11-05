# ADR 0000: Establecimiento de la Arquitectura Híbrida Inicial

## 1. Metadatos

* **Estado:** Aprobado (Original)
* **Fecha:** 2025-10-24
* **Autores:** Raúl Hernández
* **ADR Sustituido:** N/A (Este es el ADR fundacional de la arquitectura)

---

## 2. Contexto

Se requiere una arquitectura de sistema que soporte un conjunto de aplicaciones modernas, incluyendo un frontend React.js y un backend Python, con necesidades de procesamiento de negocio (BPM), almacenamiento de datos y servicios de búsqueda y OCR.

La organización ha definido que parte de la infraestructura debe residir **On-Premise** debido a requisitos regulatorios, de seguridad o de proximidad a datos/sistemas legados. Al mismo tiempo, se busca aprovechar la **escalabilidad y flexibilidad de la nube pública (AWS Cloud)** para componentes que puedan beneficiarse de ella, especialmente el frontend y el backend de la aplicación principal.

La meta es establecer una infraestructura robusta, segura y eficiente que permita la comunicación entre los entornos On-Premise y la nube.

---

## 3. Opciones Consideradas

### Arquitectura General (Híbrida vs. Nube Pura vs. On-Premise Pura)

* **1. Arquitectura Híbrida (Seleccionada):**
    * **Pros:** Balancea requisitos On-Premise (seguridad, regulación, datos legados) con la elasticidad y los servicios gestionados de la nube (AWS). Permite la evolución gradual.
    * **Contras:** Mayor complejidad de gestión de red (VPN), seguridad y observabilidad en dos entornos distintos. Requiere un diseño cuidadoso de la interconexión.

* **2. Arquitectura Nube Pura:**
    * **Pros:** Máxima escalabilidad y flexibilidad, menor sobrecarga de infraestructura física.
    * **Cons:** No cumple con los requisitos On-Premise para ciertos componentes o datos. Puede incurrir en altos costos de salida de datos si hay mucha interacción con sistemas legados On-Premise.

* **3. Arquitectura On-Premise Pura:**
    * **Pros:** Control total sobre la infraestructura, cumple con requisitos estrictos de localidad de datos.
    * **Cons:** Costo elevado de adquisición y mantenimiento de hardware, menor escalabilidad y elasticidad, mayor tiempo de provisión.

### Elección de Componentes Específicos

* **Cloud (AWS):**
    * **Compute:** Se elige **Amazon ECS (Elastic Container Service)** para el frontend (React.js) y el backend (Python) por su facilidad de orquestación de contenedores, escalabilidad y buena integración con otros servicios de AWS.
    * **Load Balancer:** **Public Load Balancer** para el frontend y **Private Load Balancer** para el backend, aprovechando la gestión de AWS para alta disponibilidad y distribución de tráfico.
    * **Conectividad Híbrida:** **Virtual Private Gateway (VPG)** en AWS con una **VPN Connection** para asegurar la comunicación privada y segura con el entorno On-Premise.

* **On-Premise:**
    * **Conectividad Híbrida:** **Customer Gateway** para establecer la terminación de la VPN.
    * **Reverse Proxy:** **Traefik** se elige como Reverse Proxy para la entrada inicial del tráfico On-Premise, enrutando a la API Gateway y otros servicios. Se valora su simplicidad y flexibilidad para entornos de contenedores.
    * **API Gateway:** Se elige **Kong** como API Gateway para gestionar el tráfico hacia los servicios internos, aplicar políticas de seguridad y enrutamiento. Su disponibilidad Open Source inicial es un factor.
    * **Base de Datos:** **PostgreSQL** para la persistencia de datos relacionales, una opción Open Source robusta y ampliamente adoptada.
    * **Identity & Access Management (AIM):** **Keycloak** se elige como solución Open Source para la gestión de identidad y acceso, ofreciendo autenticación y autorización robustas.
    * **BPM Engine:** **SpiffWorkFlow** como motor de gestión de procesos de negocio, facilitando la automatización de flujos de trabajo.
    * **Búsqueda/Indexación:** **Elasticsearch** para la búsqueda de texto completo y análisis.
    * **Almacenamiento de Objetos:** **Cube-S3** (o una solución compatible con S3) para el almacenamiento de objetos.
    * **OCR:** Servicio de **OCR** dedicado (representado por Docker) para el reconocimiento óptico de caracteres.

---

## 4. Decisión

Se decide implementar una **arquitectura híbrida** con los siguientes componentes principales:

* **Cloud (AWS):** Un entorno de **VPC** con subredes públicas y privadas, utilizando **ECS** para el frontend (React.js) y backend (Python), balanceadores de carga públicos y privados, y una **VPN Connection** a través de un **Virtual Private Gateway** para conectividad segura.
* **On-Premise:** Un entorno con subredes públicas y privadas, utilizando **Traefik** como Reverse Proxy, **Kong** como API Gateway, **Keycloak** para AIM, **PostgreSQL** como base de datos principal, **SpiffWorkFlow** como motor BPM, **Elasticsearch** para búsqueda, **Cube-S3** para almacenamiento de objetos y un servicio **OCR**.

Esta configuración permite aprovechar lo mejor de ambos mundos, cumpliendo con los requisitos de escalabilidad, seguridad y compliance.

---

## 5. Consecuencias

### Positivas (+)
* **Escalabilidad y Flexibilidad:** Los componentes principales del frontend y backend pueden escalar elásticamente en AWS.
* **Cumplimiento:** Los datos sensibles o componentes con requisitos On-Premise específicos se mantienen localmente.
* **Reutilización de Componentes Open Source:** Se utilizan soluciones probadas como Kong, Keycloak, PostgreSQL, Elasticsearch y Traefik, reduciendo costos de licencia iniciales.
* **Aislamiento de Entornos:** La VPN proporciona un canal seguro y aislado para la comunicación interna.

### Negativas (-)
* **Complejidad Operativa:** La gestión de una infraestructura híbrida es inherentemente más compleja, requiriendo conocimiento en AWS y en la infraestructura On-Premise.
* **Latencia de Red:** La comunicación entre la nube y On-Premise a través de la VPN puede introducir latencia, afectando el rendimiento de las operaciones que cruzan estos límites.
* **Dependencia de la Versión Gratuita:** La elección inicial de Kong se basa en su versión Open Source, lo que podría llevar a limitaciones futuras si se requieren características empresariales avanzadas (como se abordará en ADR 0003).
* **Gestión de Red:** El diseño y mantenimiento de la VPN y las tablas de enrutamiento en ambos extremos requiere atención constante.

---

**Trabajo Posterior Requerido:**

* Diseño detallado de la topología de red y subredes en ambos entornos.
* Implementación de la VPN y pruebas de conectividad y rendimiento.
* Establecimiento de monitoreo y alertas para todos los componentes de la arquitectura.
* Documentación detallada de la configuración de cada servicio.
* Planificación de la seguridad, incluyendo firewalls, grupos de seguridad y políticas de IAM.