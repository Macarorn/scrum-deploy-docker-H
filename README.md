# Despliegue Docker Scrum App

Este proyecto levanta frontend (React + Vite), backend (Node + Express) y base de datos MySQL con Docker Compose.

## Requisitos

- Docker y Docker Compose instalados.

## Configuracion

1. Copia el archivo de ejemplo y ajusta los valores si lo necesitas:

```bash
cp .env.example .env
```

2. Levanta los servicios con un solo comando:

```bash
docker compose up -d --build
```

## URLs

- Frontend: http://localhost:5173
- Backend: http://localhost:3000
- Health backend: http://localhost:3000/
- MySQL (host): localhost:3307

## Verificacion rapida

1. Abre el frontend en el navegador.
2. Verifica que el backend responda en http://localhost:3000/.
3. Prueba login con las credenciales de demo del backend si las necesitas.

Usuarios y credenciales de prueba:

- Admin (Administrador): admin@scrum.local / Admin1234
- Product Owner: sofia@scrum.local / Sofia1234
- Scrum Master: mariana@scrum.local / Mariana1234

## Detener servicios

```bash
docker compose down
```

## Borrar datos persistidos

```bash
docker compose down -v
```

## Notas

- MySQL persiste en el volumen docker `mysql_data`.
- El backend usa las variables DB\_\* configuradas en docker-compose.
- El frontend usa `VITE_API_BASE_URL` para apuntar al backend.
