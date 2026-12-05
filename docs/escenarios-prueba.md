# Escenarios de prueba - Sistema de Gestión Académica

## 1. Introducción

El presente documento contiene situaciones simuladas
del Sistema de Gestión Académica que deberán ser
analizadas por los estudiantes de la asignatura
Actualización Tecnológica.

Cada situación representa un posible error, una
funcionalidad faltante o una oportunidad de mejora.

## 2. Instrucciones

Cada estudiante deberá:

1. Revisar los módulos y funcionalidades del sistema.
2. Analizar los escenarios disponibles.
3. Seleccionar tres situaciones diferentes.
4. Identificar el tipo de Issue correspondiente.
5. Revisar que no existan Issues duplicados.
6. Redactar los Issues utilizando las plantillas.
7. Establecer criterios de aceptación verificables.
8. Publicar los Issues en GitHub.

Se deberá crear un Issue de cada tipo:

- Bug Report.
- Feature Request.
- Enhancement.

Los escenarios no constituyen Issues terminados.
Cada estudiante deberá redactar su propia propuesta.

## 3. Escenarios del módulo de estudiantes

### ESC-01

Al registrar un estudiante con una matrícula que
ya existe, el sistema permite guardar un segundo
registro con la misma matrícula.

Referencia: EST-02.

### ESC-02

El personal académico necesita buscar estudiantes
mediante su número de matrícula. Actualmente,
la búsqueda solamente permite utilizar el nombre.

Referencia: EST-03.

### ESC-03

El listado de estudiantes funciona correctamente,
pero presenta todos los registros sin opciones
para ordenarlos alfabéticamente.

Referencia: Módulo de estudiantes.

### ESC-04

Al actualizar el semestre de un estudiante,
el sistema permite guardar el valor -2.

Referencia: EST-04.

## 4. Escenarios del módulo de docentes

### ESC-05

El sistema permite registrar dos docentes con
el mismo código de identificación.

Referencia: DOC-02.

### ESC-06

El personal académico necesita consultar un historial
de las materias asignadas a cada docente durante
gestiones anteriores. Esta opción no está disponible.

Referencia: DOC-04.

### ESC-07

El listado de docentes muestra correctamente los
registros, pero no permite filtrarlos por especialidad.

Referencia: Módulo de docentes.

### ESC-08

Al asignar una materia, el sistema permite
seleccionar un docente cuyo estado es inactivo.

Referencia: DOC-04.

## 5. Escenarios del módulo de materias

### ESC-09

Al registrar una materia, el sistema acepta una
sigla que ya pertenece a otra asignatura.

Referencia: MAT-02.

### ESC-10

La institución necesita establecer prerrequisitos
entre materias. Actualmente, el sistema no cuenta
con esta funcionalidad.

Referencia: Módulo de materias.

### ESC-11

La consulta de materias por semestre funciona
correctamente, pero sería conveniente mostrar
también la cantidad de materias encontradas.

Referencia: MAT-05.

### ESC-12

Al modificar el nombre de una materia y guardar
los cambios, el sistema continúa mostrando
el nombre anterior.

Referencia: MAT-03.

## 6. Escenarios del módulo de calificaciones

### ESC-13

Al registrar una calificación de 120 puntos,
el sistema guarda el valor sin mostrar ninguna
advertencia.

Referencia: CAL-01.

### ESC-14

Un estudiante tiene las calificaciones 60, 70
y 80. El sistema muestra un promedio de 75,
cuando el resultado correcto es 70.

Referencia: CAL-03.

### ESC-15

Los docentes necesitan registrar calificaciones
de varios estudiantes mediante una sola operación.
Actualmente, el registro se realiza individualmente.

Referencia: CAL-01.

### ESC-16

El listado de calificaciones funciona correctamente,
pero se desea distinguir visualmente las notas
aprobadas y reprobadas según la nota mínima
definida por la institución.

Referencia: CAL-02.

## 7. Escenarios del módulo de asistencia

### ESC-17

El sistema permite registrar dos veces la asistencia
del mismo estudiante, en la misma materia
y en la misma fecha.

Referencia: ASI-01.

### ESC-18

Los docentes necesitan registrar la asistencia
de todos los estudiantes de una materia mediante
una operación grupal. Esta opción no existe.

Referencia: ASI-01.

### ESC-19

La consulta de asistencia muestra correctamente
los registros, pero no permite filtrar la información
por un intervalo de fechas.

Referencia: ASI-02.

### ESC-20

Un estudiante tiene ocho asistencias y dos
inasistencias. El sistema muestra siete asistencias
y tres inasistencias en el resumen.

Referencia: ASI-05.

## 8. Escenarios del módulo de inscripciones

### ESC-21

El sistema permite inscribir dos veces al mismo
estudiante en la misma materia y gestión académica.

Referencia: INS-02.

### ESC-22

La institución necesita establecer un límite máximo
de estudiantes inscritos por materia. Actualmente,
no existe una opción para configurar dicho límite.

Referencia: INS-01.

### ESC-23

El listado de estudiantes inscritos funciona
correctamente, pero se desea mostrar la cantidad
total de estudiantes con inscripción vigente.

Referencia: INS-05.

### ESC-24

Después de cancelar una inscripción, el sistema
continúa mostrando su estado como vigente.

Referencia: INS-04.

## 9. Escenarios del módulo de reportes

### ESC-25

Al solicitar un reporte de calificaciones de una
materia, el sistema incluye registros que
pertenecen a otras asignaturas.

Referencia: REP-02.

### ESC-26

El personal académico necesita exportar los reportes
de estudiantes a un archivo PDF. Actualmente,
los reportes solamente pueden consultarse en pantalla.

Referencia: REP-01.

### ESC-27

El reporte de asistencia funciona correctamente,
pero se desea incorporar una representación
gráfica de asistencias e inasistencias.

Referencia: REP-03.

## 10. Escenarios del módulo de usuarios

### ESC-28

Un usuario cuya cuenta se encuentra inactiva
puede iniciar sesión utilizando sus credenciales.

Referencia: USU-02.

### ESC-29

Los usuarios necesitan recuperar su contraseña
cuando la olvidan. Actualmente, el sistema no
dispone de un procedimiento de recuperación.

Referencia: Módulo de usuarios.

### ESC-30

El listado de usuarios funciona correctamente,
pero sería conveniente incorporar filtros
por rol y estado de la cuenta.

Referencia: Módulo de usuarios.

## 11. Consideraciones para elaborar los Issues

- Utilizar títulos claros y descriptivos.
- Identificar el módulo correspondiente.
- Incluir el código del escenario seleccionado.
- Explicar la situación con palabras propias.
- Utilizar encabezados y listas de Markdown.
- Establecer criterios de aceptación verificables.
- Revisar los Issues existentes antes de publicar.
- Evitar propuestas duplicadas.
- Mantener los Issues abiertos para su revisión.
- No utilizar información personal sensible.

## 12. Selección de otros escenarios

Los estudiantes también podrán identificar situaciones
diferentes a las presentadas en este documento,
siempre que estén relacionadas con los módulos,
funcionalidades y reglas del sistema académico.

Los nuevos escenarios deberán ser coherentes
con la documentación del proyecto y deberán
identificarse como situaciones simuladas.

## 13. Consideraciones finales

Todos los escenarios presentados corresponden
a un caso de estudio académico simulado.

No representan errores comprobados en un sistema
real ni requieren implementar soluciones.

El objetivo de la actividad es aprender a identificar,
clasificar, redactar y gestionar Issues en GitHub.

---

[Volver al README principal](../README.md)

[Consultar descripción del sistema](descripcion-sistema.md)

[Consultar módulos del sistema](modulos.md)

[Consultar funcionalidades y reglas](funcionalidades.md)
