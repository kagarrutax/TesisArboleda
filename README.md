# Proyecto de Integración Curricular - ISTAE

**Evaluación y mejora de la seguridad del portal institucional del ISTAE mediante la aplicación de buenas prácticas del OWASP Top 10 en el framework Laravel.**

## 📌 Descripción del Proyecto

Este proyecto tiene como objetivo modernizar el módulo de autenticación y fortalecer el control de acceso del portal institucional del **Instituto Superior Tecnológico de Arte del Ecuador (ISTAE)**. Para garantizar un entorno digital seguro y confiable, se tomará como línea base la evaluación y mitigación de las vulnerabilidades descritas en el estándar **OWASP Top 10**, aplicando en su desarrollo los principios de *Mínimo Privilegio* y *Defensa en Profundidad*.

El portal se encuentra actualmente desarrollado bajo el framework **Laravel (PHP)** y está desplegado en el dominio oficial [istae.edu.ec](https://www.istae.edu.ec/).

## 🎯 Objetivos Principales
- **Evaluar la seguridad actual:** Realizar un análisis de vulnerabilidades basado en el marco de OWASP Top 10 para identificar debilidades existentes en la plataforma actual.
- **Robustecer la Autenticación:** Implementar un almacenamiento criptográfico seguro de contraseñas (mediante algoritmos fuertes como Bcrypt o Argon2) e integrar la **Autenticación Multifactorial (MFA)** para salvaguardar el acceso del perfil de Administrador.
- **Implementar Controles de Acceso Seguros:** Refactorizar middlewares y flujos de autenticación en Laravel para prevenir la pérdida de control de acceso (Broken Access Control) y mitigar intentos de ataques.

## 🛠 Tecnologías y Herramientas
- **Backend:** Laravel (PHP)
- **Estándares de Seguridad:** OWASP Top 10, Políticas de Mínimo Privilegio, Defensa en Profundidad.
- **Mecanismos de Protección:** Autenticación Multifactor (MFA), Hashing seguro, Rate Limiting (Protección contra fuerza bruta).
- **Metodología de Trabajo:** Framework ágil Scrum (Desarrollo por Sprints).
- **Infraestructura:** Hosting web tradicional.

## 📂 Documentación del Proyecto

El desarrollo y seguimiento de este proyecto se encuentra debidamente documentado en los siguientes archivos:

1. 📄 **[Documentación Técnica](./documentacionTecnica.md):** Detalles sobre la arquitectura base, objetivos específicos del proyecto y lineamientos de seguridad adoptados.
2. 🗓️ **[Plan de Desarrollo (Scrum)](./PlandeDesarrollo.md):** Metodología de trabajo paso a paso, dividida en 5 Sprints (desde la evaluación de seguridad inicial hasta el despliegue a producción).
3. 📊 **[Estado de Seguimiento](./EstadoDE_seguimiento_del_proyecto.md):** Matriz de progreso para monitorear el avance y el porcentaje de completitud de las distintas tareas planificadas.
