# Educar para Transformar

## Descripción

Sistema web de gestión educativa para administrar alumnos, docentes, cursos, materias, asistencia, calificaciones, comunicados y actividades deportivas.

## Roles

- Administrador: gestiona usuarios, cursos, materias, docentes, servicios y reportes.
- Docente: publica avisos, carga asistencia y registra calificaciones.
- Alumno: consulta información, recibe avisos y se inscribe o da de baja de deportes.
- Padre: consulta información de sus hijos y servicios asociados.

## Tecnologías

- React y Vite
- Node.js y Express
- Microsoft SQL Server / Azure SQL
- SQLite para compatibilidad local
- JWT para autenticación
- CircleCI para integración continua
- Render para despliegue

## Ejecución local

```bash
npm install
npm test --prefix Plataforma_Web_Educativa_ACTIVIDAD3/backend
npm run build --prefix Plataforma_Web_Educativa_ACTIVIDAD3/frontend
```

## Variables de entorno

La aplicación utiliza variables privadas para conectarse a Azure SQL y firmar los tokens JWT:

- `DB_SERVER`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `DB_ENCRYPT`
- `DB_TRUST_SERVER_CERTIFICATE`
- `JWT_SECRET`

Los valores reales no se publican en GitHub. Se configuran en Render y en archivos `.env` locales.

## Base de datos

La base de datos de producción se encuentra en Azure SQL.

El esquema incluye usuarios, alumnos, docentes, cursos, materias, transportes, deportes, inscripciones, asistencias y calificaciones.

SQLite se conserva para compatibilidad y desarrollo local.

## Integración continua

CircleCI ejecuta automáticamente:

- Instalación de dependencias.
- Lint del frontend y backend.
- Tests automatizados del backend.
- Build del frontend.
- Almacenamiento del artefacto `frontend/dist`.

## Despliegue

La aplicación está publicada en Render:

https://pagina-web-educativa.onrender.com

Render ejecuta el comando de inicio del backend y utiliza las variables privadas configuradas en el servicio.

## Verificación del servicio

La API dispone de un endpoint de salud:

```text
/api/health
```

## Pruebas realizadas

- Login de administrador.
- Login de docente.
- Login de alumno.
- Creación de comunicados.
- Registro de asistencia.
- Carga de calificaciones.
- Inscripción y baja de deportes.
- Pipeline de CircleCI ejecutado correctamente.

## Mejoras futuras

- Migrar completamente SQLite a Azure SQL.
- Incorporar Husky para hooks pre-commit.
- Integrar SonarQube o SonarCloud.
- Ampliar la cobertura de pruebas automatizadas.