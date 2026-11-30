# Mejoras incorporadas al Sistema Académico UPH

## Función nueva: expediente por estudiante
En el módulo **Estudiantes**, el nombre del alumno ahora es un enlace. Al seleccionarlo se abre su expediente con:
- Número de cuenta, nombre, carrera, correo, teléfono y estado.
- Asignaturas y códigos de sección.
- Docente responsable y número de empleado.
- Período, horario y aula.
- Nota final cuando ya existe y estado de matrícula.
- Botón para imprimir la ficha.

La información se consulta directamente desde SQLite mediante:
`GET /api/v1/estudiantes/{estudiante_id}/expediente`

## Identidad institucional
Se incorporó el logo suministrado en `frontend/assets/logo-uph.png`, tanto en el inicio de sesión como en la cabecera del panel.

## Cómo ejecutar
Se mantiene el procedimiento habitual del proyecto:
1. Abrir la carpeta `API_Sistema_Academico_FastAPI_SQLite`.
2. Activar el entorno virtual o instalar `requirements.txt`.
3. Ejecutar `uvicorn app.main:app --reload`.
4. Abrir `http://127.0.0.1:8000`.

No se reemplazaron los módulos existentes ni las rutas CRUD de estudiantes y matrículas.
