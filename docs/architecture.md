# Documentación de la Arquitectura del Sistema MIS

## 1. Introducción y Visión General

### 1.1 Propósito del Documento

Este documento sirve como el registro autoritario de la arquitectura técnica del sistema MIS. Está diseñado para proporcionar una comprensión clara de la estructura, los componentes, las tecnologías y las decisiones clave que rigen el diseño del sistema, tanto para los equipos de Desarrollo como de Operaciones.

### 1.2 Metas de la Arquitectura

* **Disponibilidad:** Alcanzar un SLA de 90% (Ej: 99.9%) para los servicios críticos.
* **Escalabilidad:** Permitir el escalado elástico del Frontend y el Backend en la nube para manejar picos de demanda.
* **Cumplimiento:** Mantener ciertos componentes y datos críticos en una infraestructura On-Premise para cumplir con regulaciones locales.
* **Eficiencia de Costos:** Priorizar soluciones Open Source y servicios gestionados en la nube para optimizar el gasto operativo.

---

## 2. Diagrama de Alto Nivel

El sistema opera bajo un **modelo de Arquitectura Híbrida**, interconectando una infraestructura On-Premise con servicios en la nube de AWS.

[Aquí se insertaría el diagrama de arquitectura simplificado o se haría referencia a la imagen proporcionada].

**Referencia:** La justificación detallada de la elección de la Arquitectura Híbrida se encuentra en: [ADR 0000: Establecimiento de la Arquitectura Híbrida Inicial](decisions/0000-establecimiento-arquitectura-hibrida-inicial.md)

---

## 3. Vista de Componentes y Tecnología

La siguiente tabla resume los componentes principales del sistema y su tecnología asociada:

| Componente | Entorno | Tecnología / Servicio | Propósito Clave |
| :--- | :--- | :--- | :--- |
| **Frontend** | AWS Cloud (ECS) | React.js | Interfaz de usuario para la interacción de los clientes. |
| **Backend** | AWS Cloud (ECS) | Python / [Framework] | Lógica de negocio principal y API de microservicios. |
| **API Gateway** | On-Premise | **Apache APISix** | Control de tráfico, enrutamiento, seguridad perimetral, *rate limiting*. |
| **Reverse Proxy** | On-Premise | Traefik | Enrutamiento inicial de tráfico a servicios internos On-Premise. |
| **BPM Engine** | On-Premise | SpiffWorkFlow | Gestión y automatización de flujos de trabajo de negocio. |
| **Base de Datos** | On-Premise | PostgreSQL | Persistencia de datos transaccionales. |
| **Búsqueda** | On-Premise | Elasticsearch | Indexación y búsqueda de texto completo y análisis. |
| **AIM** | On-Premise | Keycloak | Gestión de identidad y acceso (Autenticación y Autorización). |
| **Almacenamiento** | On-Premise | Cube-S3 (S3 Compatible) | Almacenamiento de objetos no estructurados (Ej: Documentos). |

### 3.1 Decisiones Clave sobre la API Gateway

Inicialmente, se seleccionó Kong, pero la decisión fue revertida para asegurar la funcionalidad requerida en el modelo Open Source:

➡️ **Decisión de Cambio:** La justificación del cambio de Kong a Apache APISix, incluyendo el análisis de capacidad y la complejidad de mantenimiento, está documentada en: [ADR 0001: Cambio de API Gateway de Kong a Apache APISix](decisions/0001-cambio-gateway-kong-apisix.md)

---

## 4. Vista de Despliegue y Conectividad

### 4.1 Entorno AWS Cloud

* **Orquestación:** Utilizamos **AWS Elastic Container Service (ECS)** con Fargate para el despliegue sin servidor de los contenedores de React.js y Python.
* **Balanceo de Carga:** Se emplean Load Balancers Públicos para el Frontend y Load Balancers Privados para las APIs internas, garantizando alta disponibilidad.
* **Red:** Una VPC segregada con subredes públicas (para LB, Frontend) y privadas (para Backend).

### 4.2 Entorno On-Premise

* **Despliegue:** Los componentes se ejecutan en [Plataforma de Contenedores Local o VMs].
* **API Gateway (APISix):** Se expone al Reverse Proxy (Traefik) y gestiona el tráfico interno hacia Keycloak, BPM y las bases de datos.

### 4.3 Conectividad Híbrida (VPN)

La comunicación segura entre el Cloud y On-Premise se realiza mediante una **VPN IPsec Site-to-Site**.

* **AWS:** Se utiliza un **Virtual Private Gateway (VPG)**.
* **On-Premise:** Se utiliza un **Customer Gateway** que establece el túnel VPN.

---

## 5. Vistas de Calidad (No Funcionales)

### 5.1 Seguridad

* **Perímetro:** Apache APISix aplica la autenticación, la autorización y las políticas de *rate limiting* en el borde.
* **Identidad:** **Keycloak** es la fuente única de verdad para la gestión de usuarios y la emisión de tokens OIDC/OAuth 2.0.
* **Tráfico:** Toda la comunicación sensible entre los entornos (AWS <-> On-Premise) y dentro de ellos utiliza TLS/SSL.

### 5.2 Observabilidad

* **Logging:** [Herramienta de Logging - Ej: ELK Stack, AWS CloudWatch] centraliza los logs de todos los contenedores.
* **Métricas:** [Herramienta de Métricas - Ej: Prometheus, Datadog] se usa para recolectar métricas de rendimiento y estado del sistema.

---

## 6. Mapa de Decisiones Arquitectónicas (ADRs)

Para comprender la evolución y el por qué de la arquitectura, consulte el registro oficial de decisiones.

| ADR # | Título | Fecha |
| :---: | :--- | :---: |
| 0000 | Establecimiento de la Arquitectura Híbrida Inicial | [2025-10-24] |
| 0001 | Cambio de API Gateway de Kong a Apache APISix | [2025-11-05] |
| ... | ... | ... |

**Directorio Completo de Decisiones:** **`docs/decisions/`**