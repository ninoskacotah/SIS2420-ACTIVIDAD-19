# Funcionalidades y reglas del Sistema de Gestión Académica

## 1. Propósito del documento

Este documento establece las funcionalidades y reglas
de funcionamiento del Sistema de Gestión Académica.

Servirá como referencia para identificar errores,
solicitar nuevas funcionalidades y proponer mejoras.

## 2. Módulo de estudiantes

| ID | Funcionalidad | Comportamiento esperado |
|---|---|---|
| EST-01 | Registrar estudiante | Guardar los datos obligatorios. |
| EST-02 | Validar matrícula | Impedir matrículas duplicadas. |
| EST-03 | Buscar estudiante | Mostrar coincidencias por nombre. |
| EST-04 | Actualizar datos | Guardar correctamente los cambios. |
| EST-05 | Cambiar estado | Permitir activar o desactivar estudiantes. |

### Reglas de funcionamiento

- La matrícula debe ser única.
- El nombre es obligatorio.
- El semestre debe ser un número entero positivo.
- La carrera debe estar registrada.
- El estado debe ser activo o inactivo.

## 3. Módulo de docentes

| ID | Funcionalidad | Comportamiento esperado |
|---|---|---|
| DOC-01 | Registrar docente | Guardar los datos obligatorios. |
| DOC-02 | Validar código | Impedir códigos duplicados. |
| DOC-03 | Actualizar datos | Conservar los cambios realizados. |
| DOC-04 | Asignar materia | Relacionar al docente con una materia existente. |
| DOC-05 | Cambiar estado | Actualizar el estado del docente. |

### Reglas de funcionamiento

- El código del docente debe ser único.
- El nombre y la especialidad son obligatorios.
- Las materias asignadas deben existir.
- No se deben asignar nuevas materias a docentes inactivos.

## 4. Módulo de materias

| ID | Funcionalidad | Comportamiento esperado |
|---|---|---|
| MAT-01 | Registrar materia | Guardar la información de la asignatura. |
| MAT-02 | Validar sigla | Impedir siglas duplicadas. |
| MAT-03 | Actualizar materia | Guardar los cambios realizados. |
| MAT-04 | Asignar docente | Registrar un docente activo. |
| MAT-05 | Consultar por semestre | Mostrar las materias del semestre seleccionado. |

### Reglas de funcionamiento

- La sigla de la materia debe ser única.
- El nombre de la materia es obligatorio.
- El semestre debe ser un entero positivo.
- El docente asignado debe estar registrado y activo.

## 5. Módulo de calificaciones

| ID | Funcionalidad | Comportamiento esperado |
|---|---|---|
| CAL-01 | Registrar calificación | Guardar notas entre 0 y 100. |
| CAL-02 | Consultar calificaciones | Mostrar las notas registradas. |
| CAL-03 | Calcular promedio | Obtener el promedio aritmético correcto. |
| CAL-04 | Modificar calificación | Permitir cambios autorizados. |
| CAL-05 | Consultar por materia | Mostrar únicamente las notas de la materia seleccionada. |

### Reglas de funcionamiento

- Las calificaciones deben estar entre 0 y 100.
- El estudiante debe estar inscrito en la materia.
- No se deben aceptar valores no numéricos.
- El promedio debe calcularse correctamente.
- Solo los usuarios autorizados pueden modificar notas.

## 6. Módulo de asistencia

| ID | Funcionalidad | Comportamiento esperado |
|---|---|---|
| ASI-01 | Registrar asistencia | Guardar el estado de asistencia. |
| ASI-02 | Consultar por estudiante | Mostrar sus registros de asistencia. |
| ASI-03 | Consultar por materia | Mostrar los registros de la materia. |
| ASI-04 | Actualizar asistencia | Guardar cambios autorizados. |
| ASI-05 | Contabilizar asistencia | Calcular correctamente los totales. |

### Reglas de funcionamiento

- El estudiante debe estar inscrito en la materia.
- Los estados permitidos son presente, ausente y justificado.
- No se permiten registros duplicados para el mismo estudiante, materia y fecha.
- La fecha de asistencia es obligatoria.

## 7. Módulo de inscripciones

| ID | Funcionalidad | Comportamiento esperado |
|---|---|---|
| INS-01 | Registrar inscripción | Relacionar al estudiante con una materia. |
| INS-02 | Validar inscripción | Impedir inscripciones duplicadas. |
| INS-03 | Consultar materias inscritas | Mostrar las materias correspondientes. |
| INS-04 | Cancelar inscripción | Actualizar el estado a cancelada. |
| INS-05 | Consultar inscritos | Mostrar los estudiantes inscritos por materia. |

### Reglas de funcionamiento

- El estudiante debe estar activo.
- La materia debe estar registrada.
- No se permiten inscripciones vigentes duplicadas
  para el mismo estudiante, materia y gestión.
- La gestión académica es obligatoria.
- Las inscripciones canceladas no deben aparecer
  como vigentes.

## 8. Módulo de reportes

| ID | Funcionalidad | Comportamiento esperado |
|---|---|---|
| REP-01 | Listado de estudiantes | Mostrar los estudiantes registrados. |
| REP-02 | Reporte de calificaciones | Mostrar las notas correspondientes. |
| REP-03 | Reporte de asistencia | Mostrar los registros de asistencia. |
| REP-04 | Listado de docentes | Mostrar los docentes registrados. |
| REP-05 | Reporte de inscripciones | Mostrar las inscripciones por materia. |

### Reglas de funcionamiento

- Los reportes deben mostrar información actualizada.
- Los filtros deben aplicarse correctamente.
- Los totales deben coincidir con los registros.
- Los reportes deben respetar los permisos del usuario.

## 9. Módulo de usuarios

| ID | Funcionalidad | Comportamiento esperado |
|---|---|---|
| USU-01 | Registrar usuario | Crear una cuenta con datos válidos. |
| USU-02 | Iniciar sesión | Validar las credenciales de acceso. |
| USU-03 | Cerrar sesión | Finalizar la sesión del usuario. |
| USU-04 | Asignar roles | Aplicar los permisos correspondientes. |
| USU-05 | Cambiar estado | Activar o desactivar una cuenta. |
| USU-06 | Cambiar contraseña | Actualizar la credencial de forma segura. |

### Reglas de funcionamiento

- El nombre de usuario debe ser único.
- La contraseña es obligatoria.
- Los usuarios inactivos no pueden iniciar sesión.
- Cada usuario debe acceder según su rol.
- Las contraseñas no deben mostrarse en texto plano.
- El cierre de sesión debe impedir el acceso posterior
  sin una nueva autenticación.

## 10. Clasificación de Issues

| Tipo | Cuándo utilizarlo |
|---|---|
| Bug | Una funcionalidad no cumple el comportamiento esperado. |
| Feature | Se necesita una funcionalidad que actualmente no existe. |
| Enhancement | Una funcionalidad existente puede mejorarse. |

## 11. Instrucciones para el estudiante

1. Seleccionar un módulo del sistema.
2. Revisar sus funcionalidades y reglas.
3. Analizar los escenarios de prueba proporcionados.
4. Identificar la situación que requiere atención.
5. Determinar el tipo de Issue correspondiente.
6. Revisar que no exista un Issue duplicado.
7. Redactar y publicar el Issue utilizando la plantilla.

Las funcionalidades descritas corresponden a un
caso de estudio académico simulado.

No se requiere desarrollar código ni implementar
las soluciones propuestas.

---

[Volver al README principal](../README.md)

[Consultar descripción del sistema](descripcion-sistema.md)

[Consultar módulos del sistema](modulos.md)
