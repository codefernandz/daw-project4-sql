# Proyecto 4: SQL

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Queries-4479A1?style=for-the-badge)
![Estado](https://img.shields.io/badge/estado-en_progreso-blue?style=for-the-badge)

Práctica de consultas SQL con PostgreSQL. El objetivo es completar los ejercicios de lectura sobre la base de datos de reservas de vuelos de PostgreSQL, escribiendo y comprobando cada consulta en [`IntroBBDD.sql`](./IntroBBDD.sql).

## Contenido

- [Requisitos](#requisitos)
- [Preparación de la base de datos](#preparación-de-la-base-de-datos)
- [Cómo trabajar en los ejercicios](#cómo-trabajar-en-los-ejercicios)
- [Ejercicios](#ejercicios)
- [Estructura del proyecto](#estructura-del-proyecto)

## Requisitos

- PostgreSQL instalado y en funcionamiento.
- La base de datos de ejemplo **Bookings**.
- Un cliente SQL, como `psql`, pgAdmin o la extensión de PostgreSQL de Visual Studio Code.

## Preparación de la base de datos

Descarga e instala la base de datos de ejemplo siguiendo la documentación oficial. Puedes elegir la versión ligera:

[Instalación de la base de datos de demostración Bookings](https://postgrespro.com/docs/postgrespro/current/demodb-bookings-installation.html)

Las tablas de ejemplo contienen datos públicos de Rusia; por tanto, las cantidades monetarias están expresadas en rublos.

## Cómo trabajar en los ejercicios

1. Abre este proyecto en Visual Studio Code.
2. Conecta tu cliente SQL a la base de datos Bookings.
3. Completa cada consulta en [`IntroBBDD.sql`](./IntroBBDD.sql), debajo del enunciado correspondiente.
4. Ejecuta las consultas en PostgreSQL y comprueba que los resultados cumplen lo solicitado.
5. Guarda los cambios en el archivo y súbelos a tu repositorio de GitHub.

Los enunciados están preparados como guía: las consultas quedan pendientes para que las completes.

## Ejercicios

Los enunciados completos y los espacios para escribir las consultas están en [`IntroBBDD.sql`](./IntroBBDD.sql).

## Estructura del proyecto

```text
daw-project4-sql/
├── IntroBBDD.sql   # Enunciados y espacio para escribir las consultas
└── README.md       # Requisitos, preparación y guía del proyecto
```
