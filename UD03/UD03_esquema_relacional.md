# EduGest - UD03: Modelo lógico (esquema relacional)

Leyenda: **PK** = clave primaria, **FK** = clave foránea, **NN** = not null, **UQ** = unique, **CK** = check.

## 1. Esquema relacional

```
CICLO(cod_ciclo, nombre, grado, horas_totales)
  PK: cod_ciclo
  NN: nombre, grado, horas_totales
  CK: grado IN ('básico','medio','superior'); horas_totales > 0

DEPARTAMENTO(id_dep, nombre, dni_jefe)
  PK: id_dep
  UQ: nombre
  NN: nombre
  FK: dni_jefe -> PROFESOR(dni)   (admite NULL)

PROFESOR(dni, nombre, apellidos, correo, fecha_alta, especialidad, id_dep)
  PK: dni
  UQ: correo
  NN: nombre, apellidos, correo, fecha_alta, id_dep
  FK: id_dep -> DEPARTAMENTO(id_dep)

MODULO(id_modulo, codigo, nombre, curso, horas, cod_ciclo)
  PK: id_modulo
  UQ: (codigo, cod_ciclo)
  NN: codigo, nombre, curso, horas, cod_ciclo
  FK: cod_ciclo -> CICLO(cod_ciclo)
  CK: curso IN (1,2); horas > 0

GRUPO(id_grupo, nombre, cod_ciclo, curso, turno, dni_tutor)
  PK: id_grupo
  UQ: nombre; dni_tutor
  NN: nombre, cod_ciclo, curso, turno
  FK: cod_ciclo -> CICLO(cod_ciclo)
      dni_tutor -> PROFESOR(dni)   (admite NULL)
  CK: curso IN (1,2); turno IN ('mañana','tarde')

ALUMNO(nia, dni, nombre, apellidos, fecha_nacimiento, correo, telefono, localidad, id_grupo)
  PK: nia
  UQ: dni   (admite NULL)
  NN: nombre, apellidos, fecha_nacimiento
  FK: id_grupo -> GRUPO(id_grupo)   (admite NULL)

MATRICULA(id_matricula, nia, id_modulo, curso_academico, fecha_matricula, convocatoria, nota)
  PK: id_matricula
  UQ: (nia, id_modulo, curso_academico)
  NN: nia, id_modulo, curso_academico, fecha_matricula, convocatoria
  FK: nia -> ALUMNO(nia)
      id_modulo -> MODULO(id_modulo)
  CK: convocatoria BETWEEN 1 AND 4; nota BETWEEN 0 AND 10   (nota admite NULL)

IMPARTE(id_grupo, id_modulo, curso_academico, dni_profesor, horas_semanales)
  PK: (id_grupo, id_modulo, curso_academico)
  NN: dni_profesor, horas_semanales
  FK: id_grupo -> GRUPO(id_grupo)
      id_modulo -> MODULO(id_modulo)
      dni_profesor -> PROFESOR(dni)
  CK: horas_semanales > 0

FALTA(id_falta, id_matricula, fecha, horas, justificada)
  PK: id_falta
  NN: id_matricula, fecha, horas, justificada
  FK: id_matricula -> MATRICULA(id_matricula)
  CK: horas > 0
  DEFAULT: justificada = FALSE
```

## 2. Tipos de datos propuestos

| Tabla | Columna | Tipo |
|---|---|---|
| CICLO | cod_ciclo, nombre, grado, horas_totales | VARCHAR(10), VARCHAR(100), VARCHAR(10), INT |
| DEPARTAMENTO | id_dep, nombre, dni_jefe | INT, VARCHAR(80), CHAR(9) |
| PROFESOR | dni, nombre, apellidos, correo, fecha_alta, especialidad, id_dep | CHAR(9), VARCHAR(50), VARCHAR(100), VARCHAR(100), DATE, VARCHAR(80), INT |
| MODULO | id_modulo, codigo, nombre, curso, horas, cod_ciclo | INT, CHAR(4), VARCHAR(100), INT, INT, VARCHAR(10) |
| GRUPO | id_grupo, nombre, cod_ciclo, curso, turno, dni_tutor | INT, VARCHAR(20), VARCHAR(10), INT, VARCHAR(10), CHAR(9) |
| ALUMNO | nia, dni, nombre, apellidos, fecha_nacimiento, correo, telefono, localidad, id_grupo | VARCHAR(15), VARCHAR(9), VARCHAR(50), VARCHAR(100), DATE, VARCHAR(100), VARCHAR(15), VARCHAR(60), INT |
| MATRICULA | id_matricula, nia, id_modulo, curso_academico, fecha_matricula, convocatoria, nota | INT, VARCHAR(15), INT, CHAR(7), DATE, INT, DECIMAL(4,2) |
| IMPARTE | id_grupo, id_modulo, curso_academico, dni_profesor, horas_semanales | INT, INT, CHAR(7), CHAR(9), INT |
| FALTA | id_falta, id_matricula, fecha, horas, justificada | INT, INT, DATE, INT, BOOLEAN |

## 3. Reglas de transformación aplicadas (E/R a relacional)

1. **Cada entidad se convierte en una tabla.** Sus atributos pasan a ser columnas y el identificador pasa a ser la PK.
2. **Relación 1:N:** la PK del lado "1" se añade como FK en el lado "N".
   - CICLO - MODULO: `cod_ciclo` en MODULO.
   - CICLO - GRUPO: `cod_ciclo` en GRUPO.
   - DEPARTAMENTO - PROFESOR: `id_dep` en PROFESOR.
   - GRUPO - ALUMNO: `id_grupo` en ALUMNO (admite NULL: alumno sin grupo).
   - ALUMNO - MATRICULA y MODULO - MATRICULA: `nia` e `id_modulo` en MATRICULA.
   - MATRICULA - FALTA: `id_matricula` en FALTA.
3. **Relación 1:1 opcional (tutor):** `dni_tutor` en GRUPO, con UQ para que un profesor tutorice como máximo un grupo, y NULL permitido.
4. **Relación 1:1 (jefe de departamento):** `dni_jefe` en DEPARTAMENTO. Admite NULL solo para poder crear el departamento antes que su jefe (referencia circular con PROFESOR).
5. **Relación N:M con atributos:** MATRICULA (entre ALUMNO y MODULO) con su propia PK y UNIQUE sobre `(nia, id_modulo, curso_academico)` para impedir matrículas duplicadas.
6. **Relación ternaria:** IMPARTE con PK compuesta `(id_grupo, id_modulo, curso_academico)`: en un curso académico, un módulo se imparte a un grupo por un solo profesor.

## 4. Decisiones de diseño

- **MODULO con clave propia:** el código oficial no es único por sí solo (0484 está en DAM y en DAW), por eso la PK es `id_modulo` y el UNIQUE es `(codigo, cod_ciclo)`.
- **FALTA depende de MATRICULA** y no de ALUMNO, porque la falta es de un alumno en un módulo concreto.
- **DNI del alumno opcional pero único:** un UNIQUE admite varios NULL, así que varios alumnos sin DNI no entran en conflicto.
- **Nota opcional:** la nota se rellena al evaluar, por eso puede ser NULL.

## 5. Restricciones que no se pueden expresar solo con PK, FK y CHECK

- El jefe de un departamento debe pertenecer a ese departamento (se resolvería con un trigger o desde la aplicación).
- El módulo impartido a un grupo debe ser del mismo ciclo que el grupo.
- Normalización: el esquema cumple 1FN, 2FN y 3FN, ya que no hay atributos multivaluados, ni dependencias parciales de la clave, ni dependencias entre atributos no clave.
