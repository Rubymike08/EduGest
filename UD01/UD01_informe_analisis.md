# EduGest - UD01: Informe de análisis

Proyecto: base de datos de gestión académica del IES Serra Gelada

## 1. Introducción

El IES Serra Gelada imparte ciclos formativos de Formación Profesional (DAM, DAW, ASIR y, el próximo curso, SMR). La jefatura de estudios necesita gestionar ciclos, módulos, grupos, alumnado, profesorado, matrículas, docencia y faltas de asistencia. Este informe analiza la situación actual, justifica el uso de un sistema gestor de bases de datos (SGBD) y estudia las implicaciones de proteger datos personales según el RGPD.

## 2. Análisis del sistema actual (hojas de cálculo)

Actualmente la información se gestiona en hojas de cálculo. Esto genera los siguientes problemas:

| Problema | Ejemplo en el instituto |
|---|---|
| Redundancia de datos | Los datos de un alumno se repiten en la hoja de matrículas y en la de faltas. |
| Inconsistencia | Se corrige el correo de un alumno en una hoja y queda el antiguo en otra. |
| Falta de integridad | Nada impide matricular dos veces al alumno en el mismo módulo y curso, ni poner una convocatoria 7 o una nota 15. |
| Sin relaciones reales | Hay que buscar a mano a qué ciclo pertenece cada módulo o quién tutoriza cada grupo. |
| Consultas difíciles | Saber las faltas injustificadas de un grupo exige filtros y fórmulas manuales. |
| Acceso concurrente problemático | Dos profesores editando el mismo archivo pueden pisarse los cambios. |
| Seguridad insuficiente | Cualquiera con el archivo ve todos los datos, incluidos los personales. |
| Poca escalabilidad | Con la llegada de SMR y más cursos, los archivos crecen y se vuelven inmanejables. |
| Copias de seguridad | Dependen de que alguien copie los archivos a mano. |

## 3. Justificación de un SGBD

Un SGBD resuelve los problemas anteriores:

- **Control de redundancia:** cada dato se guarda una vez y se referencia desde donde haga falta.
- **Integridad:** claves primarias, claves foráneas y restricciones (NOT NULL, UNIQUE, CHECK) impiden datos erróneos.
- **Consultas potentes:** el lenguaje SQL permite obtener cualquier listado o estadística.
- **Concurrencia y transacciones:** varios usuarios trabajan a la vez sin corromper los datos.
- **Seguridad:** usuarios, roles y permisos por tabla o columna.
- **Copias de seguridad y recuperación:** herramientas integradas.
- **Independencia de los datos:** los programas no dependen de cómo se almacenan los datos.

## 4. Elección del tipo de SGBD

Los datos de EduGest están muy estructurados y relacionados entre sí (alumno - matrícula - módulo - ciclo), y exigen mucha integridad. Por eso la opción principal es un **SGBD relacional** (por ejemplo MySQL/MariaDB o PostgreSQL), que además es software libre y muy documentado.

Como se indica en el enunciado del curso, también se realizará una **versión documental en MongoDB**, útil para comparar ambos enfoques (por ejemplo, guardar un alumno con sus matrículas anidadas en un solo documento).

## 5. Datos personales y RGPD

### 5.1 Datos personales que trata EduGest

| Colectivo | Datos personales | Sensibilidad |
|---|---|---|
| Alumnado | NIA, DNI/NIE, nombre, apellidos, fecha de nacimiento, correo, teléfono, localidad | Identificativos; algunos alumnos pueden ser menores de edad |
| Alumnado | Notas y convocatorias | Datos académicos |
| Alumnado | Faltas de asistencia y si están justificadas | Pueden revelar indirectamente motivos personales o de salud |
| Profesorado | DNI, nombre, apellidos, correo, fecha de alta, especialidad | Identificativos y laborales |

### 5.2 Principios del RGPD aplicables

- **Licitud, lealtad y transparencia:** el tratamiento se basa en el ejercicio de la función educativa del centro (misión de interés público) y en obligaciones legales. Hay que informar a las personas de qué datos se tratan y para qué.
- **Limitación de la finalidad:** los datos solo se usan para la gestión académica.
- **Minimización:** solo se guardan los datos necesarios (por eso el DNI del alumno es opcional).
- **Exactitud:** los datos deben mantenerse actualizados.
- **Limitación del plazo de conservación:** no se guardan más tiempo del necesario.
- **Integridad y confidencialidad:** deben protegerse contra accesos no autorizados, pérdida o alteración.
- **Responsabilidad proactiva:** el centro debe poder demostrar que cumple.

### 5.3 Derechos de las personas

Acceso, rectificación, supresión, limitación del tratamiento, oposición y portabilidad. La base de datos debe permitir localizar, corregir y, cuando proceda, eliminar los datos de una persona.

### 5.4 Medidas técnicas y organizativas propuestas

1. **Control de acceso por roles:** jefatura de estudios (acceso completo), profesorado (solo sus grupos y faltas), administración (matrículas), alumnado (solo sus propios datos, si hay acceso).
2. **Usuarios individuales** con contraseñas robustas; sin cuentas compartidas.
3. **Cifrado** de las conexiones y de las copias de seguridad.
4. **Copias de seguridad** periódicas y probadas.
5. **Registro de accesos** (auditoría) a datos personales.
6. **Minimización en el diseño:** campos opcionales cuando no sean imprescindibles; no guardar el motivo de las faltas justificadas.
7. **Atención especial a menores:** si hay alumnado menor de edad, las comunicaciones y el consentimiento, cuando sea necesario, corresponden a sus representantes legales.
8. **Deber de confidencialidad** del personal con acceso.
9. **Procedimiento ante brechas de seguridad:** notificación a la autoridad de control (AEPD) en el plazo de 72 horas cuando proceda.

## 6. Conclusiones

La gestión con hojas de cálculo es insuficiente en integridad, seguridad y capacidad de consulta. Un SGBD relacional cubre estas necesidades y permite aplicar de forma efectiva las medidas del RGPD. El proyecto avanzará con el modelado conceptual (UD02) y lógico (UD03).
