# TesloShop - Práctica Docker Final

## Arquitectura
Aplicación compuesta por 3 contenedores:
- **Frontend**: Angular 19 + Nginx (puerto 8080)
- **Backend**: NestJS (puerto 3000)
- **Base de datos**: PostgreSQL 14.3 (puerto 5432)

## Pasos de ejecución

1. Clonar el repositorio
2. Crear el archivo `.env` con las variables de entorno
3. Ejecutar: docker compose up --build -d
4. Cargar datos de prueba: http://localhost:3000/api/seed
5. Abrir el frontend: http://localhost:8080

## Servicios

| Servicio | Imagen | Puerto |
|----------|--------|--------|
| frontend | nginx:alpine + Angular | 8080 |
| backend | node:19-alpine3.15 | 3000 |
| db | postgres:14.3 | 5432 |

## Redes y Volúmenes
- Red: teslo-network (bridge)
- Volumen: postgres-data (persistencia de datos)

## Detener la aplicación
docker compose down