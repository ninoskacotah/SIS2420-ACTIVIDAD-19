# Módulos del Sistema de Gestión Académica

## 1. Módulo de estudiantes

### Descripción

Permite administrar la información académica
de los estudiantes.

### Funcionalidades actuales

- Registrar estudiantes.
- Consultar estudiantes registrados.
- Actualizar información estudiantil.
- Buscar estudiantes por nombre.
- Cambiar el estado de un estudiante.

### Datos administrados

| Campo | Descripción |
|---|---|
| Matrícula | Identificador único del estudiante. |
| Nombre | Nombre completo del estudiante. |
| Carrera | Carrera a la que pertenece. |
| Semestre | Semestre académico. |
| Estado | Activo o inactivo. |

---

## 2. Módulo de docentes

### Descripción

Permite administrar la información de los docentes
de la institución.

### Funcionalidades actuales

- Registrar docentes.
- Consultar docentes registrados.
- Actualizar información.
- Asignar materias.
- Cambiar el estado del docente.

### Datos administrados

| Campo | Descripción |
|---|---|
| Código | Identificador único del docente. |
| Nombre | Nombre completo. |
| Especialidad | Área de conocimiento. |
| Materias | Asignaturas asignadas. |
| Estado | Activo o inactivo. |

---

## 3. Módulo de materias

### Descripción

Permite organizar las asignaturas correspondientes
a las carreras y semestres académicos.

### Funcionalidades actuales

- Registrar materias.
- Consultar materias.
- Actualizar información.
- Asignar docentes.
- Consultar materias por semestre.

### Datos administrados

| Campo | Descripción |
|---|---|
| Sigla | Código único de la materia. |
| Nombre | Nombre de la asignatura. |
| Carrera | Carrera correspondiente. |
| Semestre | Nivel académico. |
| Docente | Docente asignado. |

---

## 4. Módulo de calificaciones

### Descripción

Permite registrar y consultar las calificaciones
obtenidas por los estudiantes.

### Funcionalidades actuales

- Registrar calificaciones.
- Consultar calificaciones.
- Modificar calificaciones autorizadas.
- Calcular promedios.
- Consultar resultados por materia.

### Datos administrados

| Campo | Descripción |
|---|---|
| Estudiante | Estudiante evaluado. |
| Materia | Asignatura correspondiente. |
| Evaluación | Tipo de evaluación. |
| Calificación | Valor entre 0 y 100. |
| Fecha | Fecha de registro. |

---

## 5. Módulo de asistencia

### Descripción

Permite controlar la asistencia de los estudiantes
a las actividades académicas.

### Funcionalidades actuales

- Registrar asistencia.
- Consultar asistencia por estudiante.
- Consultar asistencia por materia.
- Actualizar registros autorizados.
- Contabilizar asistencias e inasistencias.

### Datos administrados

| Campo | Descripción |
|---|---|
| Estudiante | Estudiante registrado. |
| Materia | Asignatura correspondiente. |
| Fecha | Fecha de asistencia. |
| Estado | Presente, ausente o justificado. |
| Docente | Responsable del registro. |

---

## 6. Módulo de inscripciones

### Descripción

Permite gestionar la inscripción de los estudiantes
en las materias correspondientes.

### Funcionalidades actuales

- Registrar inscripciones.
- Consultar materias inscritas.
- Cancelar inscripciones autorizadas.
- Consultar estudiantes inscritos por materia.
- Verificar el estado de una inscripción.

### Datos administrados

| Campo | Descripción |
|---|---|
| Código | Identificador de la inscripción. |
| Estudiante | Estudiante inscrito. |
| Materia | Materia seleccionada. |
| Gestión | Periodo académico. |
| Estado | Vigente o cancelada. |

---

## 7. Módulo de reportes

### Descripción

Permite consultar información consolidada
de los diferentes módulos académicos.

### Funcionalidades actuales

- Generar listados de estudiantes.
- Consultar reportes de calificaciones.
- Consultar reportes de asistencia.
- Generar listados de docentes.
- Consultar inscripciones por materia.

### Datos administrados

| Campo | Descripción |
|---|---|
| Tipo | Tipo de reporte solicitado. |
| Gestión | Periodo académico consultado. |
| Materia | Asignatura seleccionada. |
| Fecha | Fecha de generación. |
| Resultado | Información obtenida. |

---

## 8. Módulo de usuarios

### Descripción

Permite administrar el acceso de los usuarios
al Sistema de Gestión Académica.

### Funcionalidades actuales

- Registrar usuarios.
- Iniciar sesión.
- Cerrar sesión.
- Asignar roles.
- Activar o desactivar cuentas.
- Cambiar contraseñas.

### Datos administrados

| Campo | Descripción |
|---|---|
| Usuario | Identificador de acceso. |
| Nombre | Nombre del usuario. |
| Contraseña | Credencial de acceso. |
| Rol | Permisos asignados. |
| Estado | Activo o inactivo. |

---

## 9. Consideraciones para la Actividad 19

Los módulos descritos representan las funcionalidades
actuales del sistema académico simulado.

El estudiante deberá analizar esta documentación
para identificar:

- Comportamientos incorrectos descritos en los escenarios.
- Funcionalidades que todavía no están disponibles.
- Funcionalidades existentes que podrían mejorarse.

No se requiere implementar las soluciones propuestas.

---

[Volver al README principal](../README.md)

[Consultar descripción del sistema](descripcion-sistema.md)
