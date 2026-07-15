# Plan de Desarrollo del Proyecto

## 1. Metodología de Desarrollo: Scrum
El proyecto se gestionará bajo el marco de trabajo ágil Scrum. Todo el proceso de desarrollo y mejora de la seguridad del portal institucional en Laravel será dividido en iteraciones conocidas como **Sprints**. Cada Sprint tendrá un objetivo específico enfocado en cumplir los requerimientos de seguridad y las buenas prácticas del OWASP Top 10.

## 2. Definición de Sprints

### Sprint 1: Evaluación Inicial y Análisis de Vulnerabilidades
* **Objetivo:** Establecer la línea base de seguridad actual del portal ISTAE.
* **Actividades principales:**
  * Preparación del entorno de evaluación (réplica del sistema actual alojado en `istae.edu.ec`).
  * Ejecución de análisis de vulnerabilidades automatizado y manual basado en las categorías del OWASP Top 10.
  * Documentación detallada de las debilidades y brechas de seguridad identificadas en el módulo de autenticación y acceso.

### Sprint 2: Diseño de Arquitectura y Políticas de Seguridad
* **Objetivo:** Definir la estrategia técnica y las políticas para mitigar las vulnerabilidades.
* **Actividades principales:**
  * Diseño de las políticas de **mínimo privilegio** para el perfil del administrador.
  * Definición del modelo de **Defensa en Profundidad**.
  * Investigación y selección de paquetes y librerías en el ecosistema de Laravel (ej. Fortify, implementaciones TOTP para MFA).

### Sprint 3: Desarrollo del Módulo de Autenticación Base
* **Objetivo:** Modernizar y asegurar el almacenamiento de credenciales y el inicio de sesión.
* **Actividades principales:**
  * Implementación del mecanismo de almacenamiento seguro de contraseñas utilizando algoritmos de hashing fuertes.
  * Refactorización del controlador de autenticación del administrador alineado al estándar OWASP.
  * Implementación de protección contra ataques de fuerza bruta (Rate Limiting).
  * Configuración segura de sesiones (flags Secure y HttpOnly en cookies, regeneración de IDs de sesión).

### Sprint 4: Implementación de Control de Acceso y MFA
* **Objetivo:** Añadir capas adicionales de verificación e identidad para proteger el entorno institucional.
* **Actividades principales:**
  * Integración e implementación de **Autenticación Multifactorial (MFA)** para el perfil administrador.
  * Desarrollo de middlewares de validación robustos en Laravel para garantizar que se apliquen correctamente los controles de acceso en cada ruta crítica.
  * Pruebas de integración del nuevo módulo con el entorno existente.

### Sprint 5: Pruebas Finales, Auditoría y Despliegue
* **Objetivo:** Validar la seguridad implementada y desplegar el nuevo módulo a producción.
* **Actividades principales:**
  * Ejecución de una nueva evaluación técnica de seguridad para comprobar la mitigación efectiva de los puntos del OWASP Top 10 identificados en el Sprint 1.
  * Corrección de posibles incidencias finales (Bug fixing).
  * Despliegue seguro de la actualización en el hosting de producción (`istae.edu.ec`).
