# Documentación Técnica

## 1. Información General del Proyecto
**Tema:** Evaluación y mejora de la seguridad del portal institucional del ISTAE mediante la aplicación de buenas prácticas del OWASP Top 10 en el framework Laravel, para garantizar un entorno digital seguro y confiable.
**Dominio Institucional:** [https://www.istae.edu.ec/](https://www.istae.edu.ec/)
**Entorno de Despliegue:** Hosting web tradicional.
**Framework Base:** Laravel (PHP).

## 2. Objetivos

### Objetivo General
Modernizar el módulo de autenticación del portal institucional del ISTAE mediante la implementación de buenas prácticas de seguridad definidas por el estándar OWASP Top 10 sobre el framework Laravel, con el propósito de reducir la superficie de ataque, fortalecer el acceso del perfil administrador y garantizar la integridad del entorno digital institucional.

### Objetivos Específicos
1. Evaluar el estado actual de seguridad del sistema académico del ISTAE mediante un análisis técnico de vulnerabilidades, identificando y documentando las debilidades asociadas a las categorías OWASP 10, con el propósito de establecer una línea base que oriente el proceso de modernización.
2. Actualizar la seguridad del módulo de autenticación de administrador, garantizando su alineación con los lineamientos del estándar OWASP Top 10 y los principios de mínimo privilegio y defensa en profundidad.
3. Implementar el módulo de autenticación y control de acceso en Laravel, que garantice, el almacenamiento seguro de contraseñas, Verificación de identidad mediante autenticación multifactorial (MFA).

## 3. Arquitectura y Tecnologías
* **Backend:** Framework PHP Laravel. Aprovechamiento de sus características integradas como Eloquent ORM, validación robusta, middlewares de seguridad, protección contra ataques CSRF y XSS.
* **Autenticación y Autorización:** 
  * Implementación de un sistema robusto con Autenticación Multifactorial (MFA).
  * Hashing seguro de contraseñas utilizando algoritmos recomendados (Bcrypt / Argon2).
  * Manejo seguro de sesiones y cookies (HttpOnly, Secure).
* **Infraestructura:** Alojamiento en un servicio de Hosting vinculado al dominio principal `istae.edu.ec`.

## 4. Enfoque de Seguridad: OWASP Top 10
El proyecto se enfoca en evaluar y mitigar los riesgos delineados en el OWASP Top 10 para garantizar un entorno seguro, prestando especial atención a:
* A01: Pérdida de Control de Acceso (Broken Access Control)
* A02: Fallas Criptográficas (Cryptographic Failures)
* A03: Inyección (Injection)
* A04: Diseño Inseguro (Insecure Design)
* A05: Configuración de Seguridad Incorrecta (Security Misconfiguration)
* A07: Fallas de Identificación y Autenticación (Identification and Authentication Failures)
