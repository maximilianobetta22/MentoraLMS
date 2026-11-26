# MentoraLMS — Sistema de Gestión de Aprendizaje

Plataforma web educativa para la gestión de cursos online, evaluaciones, seguimiento de progreso y emisión de certificados, desarrollada con arquitectura modular en Laravel.

## Características Principales

- **Autenticación y Control de Roles:** Gestión de acceso diferenciada para **Estudiantes**, **Instructores** y **Administradores**.
- **Gestión Académica (Instructores):** Creación y administración de cursos, módulos, lecciones y evaluaciones.
- **Experiencia de Aprendizaje (Estudiantes):** Inscripción a cursos, registro de avance lección por lección, rendición de evaluaciones y descarga de certificados al completar el 100 % del programa.
- **Administración Global (Administradores):** Control completo de usuarios, catálogos, roles y configuración del sistema.
- **Arquitectura Modular y Base de Datos Relacional:** Estructura desacoplada mediante módulos (`Modules/`) y esquema versionado con migraciones de Laravel.

## Metodología SDD & IA

El desarrollo y evolución de los módulos críticos se estructuró aplicando **Spec-Driven Development (SDD)** con apoyo de agentes de IA (**Claude** y **Gemini**):

- **Contexto del proyecto:** [`CLAUDE.md`](./CLAUDE.md)
- **Especificaciones técnicas, casos borde y QA:** [`specs/progreso-y-certificados.md`](./specs/progreso-y-certificados.md)

## Tecnologías

- **Backend:** PHP 8.1+, Laravel 10 (Arquitectura Modular)
- **Frontend:** Blade, Bootstrap 5, JavaScript / jQuery
- **Base de Datos:** MySQL 5.7+ (Migraciones y Eloquent ORM)

## Requisitos

- PHP 8.1+
- MySQL 5.7+
- Composer
- Node.js & NPM

## Instalación Local

1. Clonar el repositorio:
    ```bash
    git clone [https://github.com/maximilianobetta22/MentoraLMS.git](https://github.com/maximilianobetta22/MentoraLMS.git)
    cd MentoraLMS
    ```
2. Instalar dependencias de PHP y frontend:
    ```bash
    composer install
    npm install
    ```
3. Configurar variables de entorno:
    ```bash
    cp .env.example .env
    php artisan key:generate
    ```
4. Configura tus credenciales de base de datos en `.env` y ejecuta las migraciones (o importa `mentora_bd_v1.sql`):
    ```bash
    php artisan migrate
    ```
5. Iniciar el servidor local:
    ```bash
    php artisan serve
    ```

## Accesos de Prueba

- **URL:** `http://localhost:8000`
- **Administrador:** `admin@mentoralms.cl` / `admin.2025`
- **Estudiante:** `estudiante@mentoralms.cl` / `estudiante.2025`
