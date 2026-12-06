# Guía práctica para la gestión de Issues en GitHub

**Asignatura:** Actualización Tecnológica  
**Sigla:** SIS-2420  
**Actividad:** 19 - Gestión de Issues  
**Gestión:** II/2026  
**Modalidad:** Individual  

---

## 1. Objetivo de la actividad

Desarrollar competencias en la identificación, análisis,
clasificación, documentación y gestión de Issues mediante
GitHub, aplicando buenas prácticas de ingeniería de
software y utilizando correctamente Markdown.

## 2. Resultados de aprendizaje

Al finalizar la actividad, el estudiante será capaz de:

- Comprender qué es un Issue y para qué sirve.
- Analizar la documentación de un sistema.
- Identificar errores y necesidades de software.
- Diferenciar un Bug, Feature y Enhancement.
- Redactar Issues utilizando plantillas.
- Formular criterios de aceptación verificables.
- Utilizar correctamente Markdown.
- Clasificar Issues mediante etiquetas.
- Comprender el seguimiento mediante un tablero Kanban.
- Comprender la vinculación entre Issues y Pull Requests.
- Comprender el cierre manual y automático de Issues.

## 3. ¿Qué es un Issue?

Un Issue es un registro utilizado para documentar,
comunicar y gestionar problemas, solicitudes, mejoras
o tareas relacionadas con un proyecto de software.

Un Issue permite establecer qué problema existe,
qué se necesita realizar y cuáles son las condiciones
que permitirán verificar su resolución.

No debe confundirse con un Pull Request.

| Elemento | Finalidad |
|---|---|
| Issue | Documentar un problema o necesidad. |
| Pull Request | Proponer cambios en un repositorio. |
| Commit | Registrar cambios realizados en archivos. |
| Merge | Integrar cambios entre ramas. |

## 4. Tipos de Issues

### 4.1. Bug Report - Reporte de error

Se utiliza cuando una funcionalidad existente presenta
un comportamiento incorrecto o incumple una regla
establecida.

Ejemplo:

El sistema permite registrar estudiantes con
matrículas duplicadas.

### 4.2. Feature Request - Nueva funcionalidad

Se utiliza cuando se necesita incorporar una
funcionalidad que actualmente no existe.

Ejemplo:

Incorporar un mecanismo de recuperación de contraseña.

### 4.3. Enhancement - Propuesta de mejora

Se utiliza cuando una funcionalidad existente funciona,
pero puede mejorarse para incrementar su utilidad,
eficiencia o facilidad de uso.

Ejemplo:

Incorporar un contador al listado de materias
consultadas por semestre.

### 4.4. Diferencias entre los tipos de Issues

| Característica | Bug | Feature | Enhancement |
|---|---|---|---|
| Existe la funcionalidad | Sí | No | Sí |
| Presenta un error | Sí | No aplica | No necesariamente |
| Requiere una corrección | Sí | No | No necesariamente |
| Incorpora una funcionalidad nueva | No | Sí | No necesariamente |
| Mejora una funcionalidad existente | No | No necesariamente | Sí |

## 5. Repositorio de trabajo

Todos los estudiantes deberán ingresar al siguiente
repositorio utilizando su cuenta personal de GitHub:

[Repositorio SIS2420-ACTIVIDAD-19](https://github.com/ninoskacotah/SIS2420-ACTIVIDAD-19)

Antes de crear un Issue, deberán revisar el README
y la documentación disponible.

## 6. Documentación que debe analizar el estudiante

El estudiante deberá revisar los siguientes documentos
en el orden indicado.

### 6.1. Descripción del sistema

[Consultar descripción del sistema](descripcion-sistema.md)

Permite comprender:

- El propósito del Sistema de Gestión Académica.
- Los usuarios del sistema.
- El contexto del caso de estudio.
- Las operaciones generales.

### 6.2. Módulos del sistema

[Consultar módulos](modulos.md)

Permite identificar las áreas funcionales del sistema
y seleccionar el módulo que será analizado.

### 6.3. Funcionalidades y reglas

[Consultar funcionalidades](funcionalidades.md)

Permite identificar:

- El código de cada funcionalidad.
- Las operaciones disponibles.
- Las reglas que deben cumplirse.
- El comportamiento esperado del sistema.

### 6.4. Escenarios simulados

[Consultar escenarios de prueba](escenarios-prueba.md)

Contiene situaciones que permiten identificar errores,
necesidades y oportunidades de mejora.

El estudiante deberá analizar los escenarios y
relacionarlos con los módulos y funcionalidades.

Los escenarios constituyen un caso de estudio simulado.
No se requiere ejecutar un sistema real.

## 7. ¿Cómo identificar qué Issue crear?

El estudiante deberá realizar el siguiente análisis:

1. Seleccionar un módulo del sistema.
2. Revisar las funcionalidades de ese módulo.
3. Identificar las reglas de funcionamiento.
4. Seleccionar o proponer un escenario.
5. Comparar la situación actual con la esperada.
6. Identificar el problema o necesidad.
7. Determinar el tipo de Issue.
8. Verificar que no exista un reporte duplicado.
9. Redactar la propuesta con sus propias palabras.

### 7.1. Preguntas para realizar el análisis

- ¿Qué módulo estoy analizando?
- ¿Qué funcionalidad está relacionada?
- ¿Qué debería realizar el sistema?
- ¿Qué sucede actualmente?
- ¿Existe una regla que no se está cumpliendo?
- ¿La funcionalidad existe actualmente?
- ¿Qué usuarios están afectados?
- ¿Qué resultado debería obtenerse?
- ¿Cómo se comprobará que la solución es correcta?

### 7.2. Ejemplo de análisis

**Escenario:** ESC-01.

**Módulo:** Estudiantes.

**Funcionalidad:** EST-02 - Validar matrícula.

**Regla:** La matrícula debe ser única.

**Situación actual:** El escenario indica que el sistema
permite registrar matrículas duplicadas.

**Situación esperada:** El sistema debe impedir
el registro de una matrícula existente.

**Clasificación:** Bug Report.

**Justificación:** Existe una funcionalidad que
incumple una regla establecida.

## 8. Verificación de Issues duplicados

Antes de publicar un Issue, el estudiante deberá
consultar los reportes existentes.

[Consultar Issues del repositorio](https://github.com/ninoskacotah/SIS2420-ACTIVIDAD-19/issues)

Se recomienda buscar por:

- Nombre del módulo.
- Código de la funcionalidad.
- Código del escenario.
- Palabras relacionadas con el problema.
- Tipo de Issue.

Ejemplos de búsqueda:

```text
is:issue EST-02
is:issue ESC-01
is:issue matrícula
is:issue label:bug
is:issue label:feature
is:issue label:enhancement
```

Se deben revisar tanto los Issues abiertos como
los cerrados.

Cambiar únicamente el título de un Issue existente
no constituye una propuesta diferente.

Si el problema ya fue reportado, el estudiante deberá
seleccionar otro escenario o plantear una propuesta
diferente debidamente fundamentada.

## 9. Procedimiento para crear un Issue

### Paso 1. Iniciar sesión

Ingresar a GitHub utilizando la cuenta personal
del estudiante.

### Paso 2. Ingresar al repositorio

[Ingresar al repositorio](https://github.com/ninoskacotah/SIS2420-ACTIVIDAD-19)

### Paso 3. Seleccionar Issues

Presionar la pestaña **Issues** del repositorio.

### Paso 4. Crear un nuevo Issue

Presionar el botón **New issue**.

[Crear nuevo Issue](https://github.com/ninoskacotah/SIS2420-ACTIVIDAD-19/issues/new/choose)

### Paso 5. Seleccionar la plantilla

Seleccionar la plantilla correspondiente:

- Bug Report - Reporte de error.
- Feature Request - Nueva funcionalidad.
- Enhancement - Propuesta de mejora.

No utilizar una plantilla que no corresponda
al problema identificado.

### Paso 6. Redactar el título

En el campo **Add a title**, escribir un título
claro, específico y descriptivo.

### Paso 7. Completar la descripción

En el campo **Add a description**, completar todos
los apartados de la plantilla seleccionada.

No eliminar los encabezados de la plantilla.

### Paso 8. Definir criterios de aceptación

Establecer condiciones específicas que permitan
verificar el cumplimiento de la solución propuesta.

### Paso 9. Incorporar evidencia

Incluir referencias a los documentos, funcionalidades,
reglas y escenarios utilizados durante el análisis.

### Paso 10. Verificar etiquetas

Comprobar que las etiquetas correspondan al tipo
de Issue seleccionado.

### Paso 11. Revisar el formato

Presionar la pestaña **Preview** para verificar
la presentación del contenido en Markdown.

### Paso 12. Publicar

Presionar el botón **Create issue** o **Create**.

### Paso 13. Verificar el registro

Comprobar que el Issue:

- Tiene un número de identificación.
- Se encuentra abierto.
- Presenta el título correcto.
- Contiene todos los apartados.
- Tiene las etiquetas correspondientes.
- Se incorpora al proyecto de seguimiento.

### Paso 14. Guardar el enlace

Copiar el enlace directo del Issue para la entrega
de la actividad.

## 10. Formato correcto del título

El título debe identificar el tipo de Issue y
describir concretamente el problema o necesidad.

### Bug Report

```text
[BUG] EST-02 - El sistema permite registrar matrículas duplicadas
```

### Feature Request

```text
[FEATURE] USU - Incorporar recuperación de contraseña
```

### Enhancement

```text
[ENHANCEMENT] MAT-05 - Incorporar el total de materias por semestre
```

### Ejemplos incorrectos

- Error del sistema.
- No funciona.
- Actividad 19.
- Mi Issue.
- Mejorar el sistema.
- Agregar algo nuevo.

Los títulos genéricos no permiten identificar
correctamente el problema.

## 11. Estructura de un Bug Report

La plantilla de reporte de error contiene:

1. Datos del estudiante.
2. Identificación del problema.
3. Descripción del error.
4. Pasos para reproducir el error.
5. Comportamiento actual.
6. Comportamiento esperado.
7. Criterios de aceptación.
8. Evidencia o referencia.
9. Verificación antes de publicar.

### Descripción del error

Debe explicar qué sucede, en qué funcionalidad
se presenta el problema y cuáles son sus consecuencias.

### Pasos para reproducir el error

Deben describir ordenadamente las acciones que
permitirían reproducir el comportamiento.

Cuando se trate de un escenario simulado, se deberá
aclarar que los pasos son hipotéticos.

### Comportamiento actual

Describe lo que sucede según el escenario analizado.

### Comportamiento esperado

Describe lo que debería suceder de acuerdo con
las funcionalidades y reglas del sistema.

## 12. Estructura de un Feature Request

La plantilla de nueva funcionalidad contiene:

1. Datos del estudiante.
2. Identificación de la solicitud.
3. Descripción de la nueva funcionalidad.
4. Situación actual.
5. Justificación.
6. Requerimientos funcionales.
7. Resultado esperado.
8. Criterios de aceptación.
9. Evidencia o referencia.
10. Verificación antes de publicar.

El estudiante deberá justificar por qué la nueva
funcionalidad es necesaria y qué beneficio proporcionará.

Si la funcionalidad todavía no tiene un código
asignado, deberá indicarlo y mencionar las
funcionalidades existentes relacionadas.

No se deben inventar códigos oficiales.

## 13. Estructura de un Enhancement

La plantilla de propuesta de mejora contiene:

1. Datos del estudiante.
2. Identificación de la mejora.
3. Situación actual.
4. Propuesta de mejora.
5. Justificación.
6. Beneficios esperados.
7. Requerimientos de la mejora.
8. Criterios de aceptación.
9. Evidencia o referencia.
10. Verificación antes de publicar.

El estudiante deberá identificar una funcionalidad
existente y explicar cómo puede mejorarse sin afectar
negativamente su funcionamiento original.

## 14. Criterios de aceptación

Los criterios de aceptación son condiciones
específicas y verificables que permiten determinar
si una solución cumple con los resultados esperados.

Deben ser:

- Claros.
- Específicos.
- Medibles cuando corresponda.
- Verificables.
- Relacionados con el problema.
- Independientes de interpretaciones ambiguas.

### Ejemplos incorrectos

- Que el sistema funcione bien.
- Que no tenga errores.
- Que sea mejor.
- Que sea rápido.

### Ejemplos correctos

- [ ] El sistema permite registrar matrículas únicas.
- [ ] El sistema rechaza una matrícula existente.
- [ ] El sistema muestra un mensaje de validación.
- [ ] El registro original permanece sin modificaciones.
- [ ] No se almacena un registro duplicado.

### Formato Markdown

```markdown
## Criterios de aceptación

- [ ] Primer criterio verificable.
- [ ] Segundo criterio verificable.
- [ ] Tercer criterio verificable.
```

Los criterios de aceptación deben permanecer sin marcar
durante esta actividad, debido a que no se implementarán
las soluciones propuestas.

## 15. Diferencia entre requerimientos y criterios de aceptación

Un requerimiento describe qué debe realizar el sistema.

Un criterio de aceptación describe cómo se comprobará
que el requerimiento fue cumplido.

**Requerimiento:**

El sistema debe validar las calificaciones ingresadas.

**Criterios de aceptación:**

- [ ] El sistema acepta una calificación de 0.
- [ ] El sistema acepta una calificación de 100.
- [ ] El sistema rechaza una calificación de -1.
- [ ] El sistema rechaza una calificación de 101.
- [ ] El sistema informa cuando la calificación es inválida.

## 16. Uso de Markdown

Markdown permite organizar y presentar correctamente
la información dentro de GitHub.

| Elemento | Sintaxis |
|---|---|
| Título principal | `# Título` |
| Subtítulo | `## Subtítulo` |
| Negrita | `**Texto**` |
| Cursiva | `*Texto*` |
| Lista | `- Elemento` |
| Lista numerada | `1. Elemento` |
| Casilla pendiente | `- [ ] Pendiente` |
| Casilla completada | `- [x] Completado` |
| Código | Usar comillas invertidas |
| Enlace | `[Nombre](URL)` |
| Imagen | `![Descripción](URL)` |
| Mención de usuario | `@usuario` |
| Referencia a Issue | `#4` |
| Cita | `> Texto` |
| Separador | `---` |

### Ejemplo práctico

```markdown
## Identificación del problema

- **Módulo:** Estudiantes.
- **Escenario:** ESC-01.
- **Funcionalidad:** EST-02.

## Descripción

El sistema permite registrar matrículas duplicadas.

## Criterios de aceptación

- [ ] Validar la matrícula ingresada.
- [ ] Impedir registros duplicados.
```

Utilizar siempre la opción **Preview** antes de publicar.

## 17. Evidencias y referencias

Cada Issue deberá incluir referencias que permitan
comprender el origen del problema o propuesta.

Se pueden utilizar:

- Documentación del sistema.
- Código del escenario.
- Código de la funcionalidad.
- Reglas de funcionamiento.
- Datos ficticios de ejemplo.
- Diagramas explicativos, cuando corresponda.

No se deben presentar pruebas simuladas como si
hubieran sido ejecutadas en un sistema real.

No utilizar información personal, contraseñas,
credenciales ni datos confidenciales.

## 18. Etiquetas o Labels

Las etiquetas permiten clasificar y organizar los Issues.

| Etiqueta | Significado |
|---|---|
| actividad-19 | Identifica la actividad académica. |
| bug | Reporte de error. |
| feature | Nueva funcionalidad. |
| enhancement | Propuesta de mejora. |
| pendiente-revision | Pendiente de evaluación. |

Cada Issue deberá contar con la etiqueta de la actividad,
la etiqueta de su tipo y la etiqueta de revisión.

No asignar simultáneamente las etiquetas bug, feature
y enhancement a un mismo reporte.

## 19. Responsables y otros campos de GitHub

### Assignees

Identifica a las personas responsables de atender
un Issue.

### Labels

Permite clasificar el Issue.

### Projects

Permite incorporar el Issue a un proyecto
de seguimiento.

### Status

Representa el estado del Issue dentro del proyecto.

### Milestone

Permite agrupar Issues relacionados con un objetivo
o etapa del proyecto.

### Issue type

Permite establecer un tipo de Issue cuando esta
característica se encuentra disponible.

Los estudiantes no deberán modificar campos
administrativos sin autorización.

## 20. Tablero Kanban

El tablero Kanban permite visualizar y realizar
el seguimiento de los Issues.

El proyecto de la Actividad 19 utiliza los siguientes
estados principales:

| Estado | Significado |
|---|---|
| pendiente | Issue registrado y pendiente de evaluación. |
| En revisión | Issue que está siendo evaluado. |
| Revisado | Issue cuya revisión ha concluido. |

El proyecto puede contener otros estados propios
de la configuración de GitHub.

Los Issues nuevos se incorporan automáticamente
al proyecto mediante los workflows configurados.

Los estudiantes no deberán cambiar los estados
administrativos del tablero.

## 21. Ciclo de vida de un Issue

En un proyecto de software, un Issue puede atravesar
las siguientes etapas:

1. Identificación del problema.
2. Análisis de la situación.
3. Clasificación del Issue.
4. Registro y documentación.
5. Asignación de responsables.
6. Revisión y priorización.
7. Implementación de la solución.
8. Validación de criterios de aceptación.
9. Cierre del Issue.

En esta actividad se trabajará principalmente
la identificación, análisis, clasificación,
documentación y revisión.

## 22. Estados Open y Closed

### Open

Indica que el Issue se encuentra abierto.

Puede estar pendiente de revisión, desarrollo
o resolución.

### Closed

Indica que el Issue ha sido cerrado.

Un Issue puede cerrarse porque fue resuelto
o porque se determinó que no será atendido.

El cierre de un Issue no demuestra por sí solo
que la solución fue implementada correctamente.

## 23. Cierre manual de un Issue

En un proyecto real, una persona con los permisos
correspondientes puede cerrar un Issue manualmente.

Procedimiento:

1. Ingresar al Issue.
2. Revisar la solución implementada.
3. Verificar los criterios de aceptación.
4. Registrar un comentario con el resultado.
5. Presionar **Close issue**.
6. Seleccionar el motivo de cierre, si corresponde.

Los estudiantes deberán mantener abiertos sus Issues
durante la Actividad 19 para permitir su evaluación.

## 24. Vinculación de Issues con Pull Requests

Un Pull Request permite proponer cambios que
posteriormente pueden integrarse al repositorio.

Cuando los cambios solucionan un Issue, es posible
vincular ambos elementos.

GitHub admite palabras clave que permiten cerrar
automáticamente un Issue cuando los cambios se
integran en la rama predeterminada.

### Palabras clave de cierre

| Palabra clave | Ejemplo |
|---|---|
| Close | `Close #4` |
| Closes | `Closes #4` |
| Closed | `Closed #4` |
| Fix | `Fix #4` |
| Fixes | `Fixes #4` |
| Fixed | `Fixed #4` |
| Resolve | `Resolve #4` |
| Resolves | `Resolves #4` |
| Resolved | `Resolved #4` |

### Ejemplo de descripción de un Pull Request

```markdown
## Descripción

Se implementó la validación de matrículas duplicadas.

## Cambios realizados

- Validación de matrícula existente.
- Mensaje de error informativo.
- Pruebas de validación.

## Issue relacionado

Closes #4
```

Cuando el Pull Request se fusiona con la rama
predeterminada del repositorio, GitHub cierra
automáticamente el Issue vinculado.

### Cierre de varios Issues

```text
Closes #4, closes #5, closes #6
```

### Referencia a otro repositorio

```text
Closes propietario/repositorio#4
```

### Diferencia entre referencia y cierre

```text
Relacionado con #4
```

La expresión anterior referencia un Issue, pero
no solicita su cierre automático.

```text
Closes #4
```

La expresión anterior puede activar el cierre
automático cuando se utiliza correctamente en
un Pull Request dirigido a la rama predeterminada.

Escribir una palabra clave dentro del propio Issue
o en un comentario ordinario no lo cierra automáticamente.

Esta sección tiene una finalidad formativa.
No se requiere crear Pull Requests para esta actividad.

## 25. Ejemplos administrativos

Los siguientes Issues fueron elaborados como
referencia para comprender el formato correcto.

### Bug Report

[Issue #4 - Matrículas duplicadas](https://github.com/ninoskacotah/SIS2420-ACTIVIDAD-19/issues/4)

### Feature Request

[Issue #5 - Recuperación de contraseña](https://github.com/ninoskacotah/SIS2420-ACTIVIDAD-19/issues/5)

### Enhancement

[Issue #6 - Contador de materias](https://github.com/ninoskacotah/SIS2420-ACTIVIDAD-19/issues/6)

Los ejemplos administrativos no constituyen entregas
estudiantiles.

Los estudiantes deberán realizar sus propios análisis
y no copiar literalmente estos ejemplos.

## 26. Actividad que debe realizar el estudiante

Cada estudiante deberá crear tres Issues:

| Cantidad | Tipo |
|---|---|
| 1 | Bug Report |
| 1 | Feature Request |
| 1 | Enhancement |
| 3 | Total de Issues |

Cada Issue deberá corresponder a un problema
o propuesta diferente y debidamente fundamentada.

## 27. Lista de verificación antes de publicar

El estudiante deberá comprobar lo siguiente:

- [ ] Revisé la descripción del sistema.
- [ ] Revisé los módulos.
- [ ] Revisé las funcionalidades y reglas.
- [ ] Analicé el escenario seleccionado.
- [ ] Identifiqué correctamente el tipo de Issue.
- [ ] Verifiqué que no exista un Issue duplicado.
- [ ] Utilicé la plantilla correspondiente.
- [ ] Registré mis datos correctamente.
- [ ] Redacté un título descriptivo.
- [ ] Completé todos los apartados.
- [ ] Redacté el contenido con mis propias palabras.
- [ ] Definí criterios de aceptación verificables.
- [ ] Incorporé referencias o evidencias.
- [ ] Utilicé correctamente Markdown.
- [ ] Verifiqué las etiquetas.
- [ ] Revisé la presentación mediante Preview.
- [ ] Publiqué el Issue.
- [ ] Guardé el enlace directo.

Esta lista verifica la preparación y publicación
del Issue, no la implementación de la solución.

## 28. Forma de entrega

El estudiante deberá presentar un único archivo PDF
mediante Google Classroom.

El documento deberá contener:

- Nombre completo del estudiante.
- Usuario de GitHub.
- Identificación de la actividad.
- Enlace directo al Bug Report.
- Captura de pantalla del Bug Report.
- Enlace directo al Feature Request.
- Captura de pantalla del Feature Request.
- Enlace directo al Enhancement.
- Captura de pantalla del Enhancement.

### Nombre del archivo

```text
ACTIVIDAD_19_APELLIDOS_NOMBRES.pdf
```

La fecha límite y las condiciones de evaluación
serán las establecidas en Google Classroom.

## 29. Consideraciones importantes

- La actividad es individual.
- No se requiere desarrollar código.
- No se requiere crear ramas.
- No se requiere realizar commits.
- No se requiere crear Pull Requests.
- No se requiere realizar Merge.
- No se deben cerrar los Issues de la actividad.
- No se permiten reportes duplicados.
- No se deben inventar resultados de pruebas.
- No se deben modificar Issues de otros estudiantes.
- No se deben modificar las plantillas.
- No se deben modificar los workflows.
- Los criterios de aceptación deben permanecer pendientes.
- Los Issues deberán permanecer disponibles para revisión.

## 30. Documentación oficial de GitHub

Para complementar el aprendizaje, consultar:

- [Acerca de GitHub Issues](https://docs.github.com/es/issues/tracking-your-work-with-issues/about-issues)
- [Creación de un Issue](https://docs.github.com/es/issues/tracking-your-work-with-issues/creating-an-issue)
- [Sintaxis básica de Markdown](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Vincular un Pull Request a un Issue](https://docs.github.com/es/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)

---

**Actualización Tecnológica - SIS-2420**

**Actividad 19 - Gestión de Issues en GitHub**

**Gestión II/2026**
