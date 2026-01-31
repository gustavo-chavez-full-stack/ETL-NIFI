# NESSIE #

Conectarse Minio y crear s3://warehouse

Ingresar a CMD

```bash shell
docker ps
docker exec -it <id-container-trino> trino
```

## TRINO ##

Mostrar catálogos disponibles

```sql
SHOW CATALOGS;
```

Crear un esquema

```sql
CREATE SCHEMA iceberg.mi_esquema;
```

Crear una tabla

```sql
CREATE TABLE iceberg.mi_esquema.peliculas (
  id BIGINT,
  titulo VARCHAR,
  ano INT,
  director VARCHAR,
  rating DOUBLE
) WITH (format = 'PARQUET');

-- Insertar datos (opcion hacer pruebas rapidas)
INSERT INTO iceberg.mi_esquema.peliculas VALUES
  (1, 'El Padrino', 1972, 'Francis Ford Coppola', 9.2),
  (2, 'Pulp Fiction', 1994, 'Quentin Tarantino', 8.9);

```

## POSTGRESQL ##

Crear tablas

```sql
CREATE TABLE public.peliculas (
  id BIGINT,
  titulo VARCHAR,
  ano INT,
  director VARCHAR,
  rating NUMERIC
);

--insert
INSERT INTO public.peliculas VALUES
  (1, 'El Padrino', 1972, 'Francis Ford Coppola', 9.2),
  (2, 'Pulp Fiction', 1994, 'Quentin Tarantino', 8.9);
```

## Ingresar a Superset ##

Agregar conexión a database Trino

```jndi
trino://admin@trino:8080/iceberg
```
