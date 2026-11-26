# Contexto y Reglas del Proyecto - MentoraLMS

## Stack Tecnológico

- **Backend:** PHP 8.1+, Laravel 10 (arquitectura modular)
- **Frontend:** Blade, Bootstrap 5, jQuery
- **Base de Datos:** MySQL 5.7+ (esquema inicial `mentora_bd_v1.sql` y migraciones de Laravel)

## Roles del Sistema

- **Estudiante:** Inscripción a cursos, seguimiento de progreso de lecciones y obtención de certificados.
- **Instructor:** Creación y gestión de cursos, módulos y lecciones.
- **Administrador:** Gestión completa de usuarios, cursos y configuración del sistema.

## Convenciones de Desarrollo (SDD)

1. Antes de programar una funcionalidad nueva o modificar un módulo existente, definir su especificación en `/specs`.
2. Mantener la separación modular (`Cursos` -> `Módulos` -> `Lecciones`) sin acoplar lógica innecesaria en el núcleo de autenticación.
3. Proteger todas las rutas y controladores validando el rol activo (`estudiante`, `instructor`, `administrador`).
4. No cerrar ninguna tarea sin comprobar los casos borde y criterios de aceptación definidos en la spec.
