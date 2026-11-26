# Spec: Seguimiento de Progreso de Lecciones y Emisión de Certificados

## 1. Objetivo

Permitir que los estudiantes inscritos registren su avance lección por lección dentro de cada módulo y obtengan su certificado al finalizar el curso completo.

## 2. Reglas de Negocio y Datos

- **Estructura Académica:** Un `Curso` contiene múltiples `Módulos`, y cada módulo contiene `Lecciones`.
- **Inscripción y Progreso:** Solo un usuario con rol `Estudiante` e inscripción activa en el curso puede marcar lecciones como completadas.
- **Emisión de Certificado:** El certificado se habilita únicamente cuando el estudiante completa todas las lecciones asociadas al curso. Si solicita el certificado más de una vez, se reutiliza el registro existente sin duplicarlo.

## 3. Casos Borde (Edge Cases)

- **Estudiante no inscrito:** Bloquear acceso a las lecciones o al registro de progreso (HTTP 403 / redirección al catálogo).
- **Curso incompleto:** Mantener deshabilitada la descarga del certificado mientras existan lecciones pendientes.
- **Acceso por rol distinto:** Evitar que cuentas de `Instructor` o `Administrador` generen registros de progreso como alumnos.

## 4. Criterios de Aceptación (QA)

- [x] El estudiante visualiza su porcentaje o estado de avance por lección dentro del curso.
- [x] Al completar todas las lecciones, el sistema habilita la generación/descarga del certificado.
- [x] Los instructores pueden agregar o editar módulos y lecciones sin alterar los certificados ya emitidos.

## 5. Plan de Implementación

- [x] Tarea 1: Modelar relaciones entre usuarios, cursos, módulos, lecciones y registros de progreso/certificados en MySQL.
- [x] Tarea 2: Implementar controladores y rutas protegidas por rol para marcar avance de lecciones.
- [x] Tarea 3: Implementar validación de finalización de curso y emisión de certificado en la vista del estudiante.
