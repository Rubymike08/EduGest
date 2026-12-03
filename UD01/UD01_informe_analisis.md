# EduGest - UD01: Informe de análisis

**Proyecto:** base de datos de gestión académica del IES Serra Gelada

## 1. Introducción

En este informe voy a analizar cómo gestiona el instituto sus datos ahora (con hojas de cálculo), por qué creo que es mejor usar una base de datos con un SGBD, y qué hay que tener en cuenta con los datos personales según el RGPD.

El instituto da varios ciclos (DAM, DAW, ASIR y SMR el año que viene) y tiene que guardar información de ciclos, módulos, grupos, alumnos, profesores, matrículas y faltas de asistencia.

## 2. Cómo se trabaja ahora: hojas de cálculo

Ahora mismo todo está en hojas de cálculo (tipo Excel). Al principio es cómodo porque todo el mundo sabe usarlas, pero para tanta información da muchos problemas:

- **Datos repetidos:** los datos de un alumno (nombre, correo...) se tienen que escribir en varias hojas, por ejemplo en la de matrículas y en la de faltas.
- **Datos que no coinciden:** si cambia el correo de un alumno y solo se corrige en una hoja, en las demás queda el antiguo.
- **Errores sin control:** nada impide poner una convocatoria 7, una nota de 15 o matricular a un alumno dos veces del mismo módulo en el mismo curso.
- **Difícil buscar cosas:** para saber, por ejemplo, las faltas sin justificar de un grupo hay que filtrar a mano y mezclar varias hojas.
- **Varias personas a la vez:** si dos profesores abren el mismo archivo, uno puede pisar los cambios del otro.
- **Poca seguridad:** quien tenga el archivo ve todos los datos, incluidos los personales, y no se puede dar permisos distintos a cada persona.
- **Se queda pequeño:** con SMR y más cursos, los archivos serán cada vez más grandes y desordenados.
- **Copias de seguridad:** dependen de que alguien se acuerde de copiar los archivos.

## 3. Por qué usar un SGBD

Un SGBD (sistema gestor de bases de datos) soluciona casi todos esos problemas:

- Cada dato se guarda **una sola vez** y las demás tablas lo enlazan, así no hay repetidos.
- Se pueden poner **restricciones** (claves primarias, claves foráneas, valores obligatorios, únicos...) para que no entren datos incorrectos.
- Con **SQL** se pueden hacer consultas de lo que haga falta de forma rápida.
- Permite que **varios usuarios** trabajen a la vez sin estropear los datos.
- Se pueden crear **usuarios y permisos**: por ejemplo, un profesor solo ve sus grupos.
- Tiene herramientas de **copias de seguridad** y recuperación.

## 4. Qué tipo de base de datos elegir

Los datos de EduGest están muy relacionados entre sí (un alumno se matricula en módulos, los módulos son de un ciclo, etc.) y necesitan que los datos sean correctos. Por eso creo que lo mejor es una **base de datos relacional**, por ejemplo MySQL/MariaDB o PostgreSQL, que además son gratuitos.

Más adelante en el curso también haremos una versión **documental en MongoDB**, para comparar las dos formas de guardar los datos.

## 5. Datos personales y RGPD

### Qué datos personales hay

- **Alumnado:** NIA, DNI/NIE, nombre, apellidos, fecha de nacimiento, correo, teléfono y localidad. Además, notas y faltas. Algunos alumnos pueden ser menores de edad.
- **Profesorado:** DNI, nombre, apellidos, correo, fecha de alta y especialidad.

Las faltas justificadas hay que tratarlas con cuidado, porque pueden dar pistas sobre la vida de la persona (por ejemplo, si faltó por temas de salud).

### Qué dice el RGPD que hay que cumplir

- Los datos solo se usan para lo que se recogieron (la gestión académica).
- Solo se guardan los datos que hacen falta (por eso el DNI del alumno no es obligatorio).
- Los datos tienen que estar actualizados y bien.
- No se guardan más tiempo del necesario.
- Hay que protegerlos para que no los vea quien no debe, ni se pierdan.
- Las personas tienen derecho a ver sus datos, corregirlos y, si procede, pedir que se borren.

### Medidas que propongo

1. **Roles y permisos:** jefatura de estudios ve todo, el profesorado solo sus grupos y sus faltas, y administración las matrículas.
2. **Un usuario para cada persona**, con contraseña segura, sin cuentas compartidas.
3. **Copias de seguridad** periódicas, y cifradas.
4. **Registro de quién accede** a los datos personales.
5. **No guardar de más:** por ejemplo, no apuntar el motivo de las faltas justificadas.
6. **Cuidado con los menores:** las comunicaciones y permisos serían con sus padres o tutores legales.
7. **Aviso a la AEPD** si hay una brecha de seguridad, en menos de 72 horas.

## 6. Conclusión

Las hojas de cálculo se quedan cortas para un instituto: hay datos repetidos, errores y poca seguridad. Una base de datos relacional resuelve esos problemas y además ayuda a cumplir el RGPD. El siguiente paso será hacer el diagrama E/R (UD02) y pasarlo a tablas (UD03).

