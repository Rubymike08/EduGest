# EduGest - UD03: Modelo lógico (esquema relacional)

Leyenda: **PK** = clave primaria, **FK** = clave foránea, **NN** = not null, **UQ** = unique.

## 1. Esquema relacional

```
CICLO(cod_ciclo, nombre, grado, horas_totales)
  PK: cod_ciclo
  NN: nombre, grado, horas_totales

DEPARTAMENTO(id_dep, nombre, dni_jefe)
  PK: id_dep
  UQ: nombre
  NN: nombre
  FK: dni_jefe -> PROFESOR(dni)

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

GRUPO(id_grupo, nombre, cod_ciclo, curso, turno, dni_tutor)
  PK: id_grupo
  UQ: nombre; dni_tutor
  NN: nombre, cod_ciclo, curso, turno
  FK: cod_ciclo -> CICLO(cod_ciclo)
      dni_tutor -> PROFESOR(dni)

ALUMNO(nia, dni, nombre, apellidos, fecha_nacimiento, correo, telefono, localidad, id_grupo)
  PK: nia
  UQ: dni
  NN: nombre, apellidos, fecha_nacimiento
  FK: id_grupo -> GRUPO(id_grupo)

MATRICULA(id_matricula, nia, id_modulo, curso_academico, fecha_matricula, convocatoria, nota)
  PK: id_matricula
  UQ: (nia, id_modulo, curso_academico)
  NN: nia, id_modulo, curso_academico, fecha_matricula, convocatoria
  FK: nia -> ALUMNO(nia)
      id_modulo -> MODULO(id_modulo)

IMPARTE(id_grupo, id_modulo, curso_academico, dni_profesor, horas_semanales)
  PK: (id_grupo, id_modulo, curso_academico)
  NN: dni_profesor, horas_semanales
  FK: id_grupo -> GRUPO(id_grupo)
      id_modulo -> MODULO(id_modulo)
      dni_profesor -> PROFESOR(dni)

FALTA(id_falta, id_matricula, fecha, horas, justificada)
  PK: id_falta
  NN: id_matricula, fecha, horas, justificada
  FK: id_matricula -> MATRICULA(id_matricula)
```

