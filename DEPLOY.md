# Estado de despliegue

Fecha de referencia: 2026-05-19

## Estado actual

Aviso (2026-12-17): la URL de Railway de abajo ya no responde (404 "Application not found"). Para tener el backend en linea hay que volver a desplegarlo.

- Backend desplegado en Railway
- URL backend: `https://plotea-production.up.railway.app`
- Healthcheck OK: `https://plotea-production.up.railway.app/health`
- Front configurado para usar Railway en `mobile/.env.local` y `mobile/eas.json`
- Proyecto EAS creado: `@juanexpensive/plotea`
- Build Android preparada con perfil `preview`

## Creditos y limites actuales

- Quedan `14` despliegues/builds de front en EAS

Nota: este numero es una foto del estado del 2026-05-19. Conviene volver a mirarlo en Expo/EAS antes de gastar una build importante.

## Como hacer un nuevo despliegue del backend

1. Hacer cambios en `backend/`
2. Guardar, commit y push a GitHub
3. Railway detecta el push o, si hace falta, entrar en Railway y pulsar `Redeploy latest commit`
4. Verificar:

```text
https://plotea-production.up.railway.app/health
```

Si responde `{"status":"ok"}`, el backend esta bien desplegado.

## Como hacer una nueva build APK del front

Desde `mobile/`:

```bash
eas build -p android --profile preview
```

Eso genera una APK instalable.

## Como hacer una build final de produccion

Desde `mobile/`:

```bash
eas build -p android --profile production
```

Ese perfil esta pensado para generar el artefacto de produccion Android.

## Recordatorios importantes

- Ya no hace falta `ngrok http 8000`
- Ya no hace falta arrancar `uvicorn` para usar la app desplegada
- Si cambias la API en local y quieres probar sin subir a Railway, entonces si puedes volver a usar `uvicorn`
- Las imagenes subidas estan preparadas para persistencia con `UPLOADS_DIR=/app/uploads` en Railway

## Validacion minima antes de desplegar

Backend:

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest ..\tests -q
```

Mobile:

```powershell
cd mobile
npm exec tsc -- --noEmit
```

Checklist:

- backend verde antes de push
- typecheck mobile verde antes de build
- healthcheck verificado despues del despliegue

## Despliegue en AWS (Lambda + Neon)

El backend se puede desplegar como una funcion Lambda con imagen de contenedor y una URL publica. La base de datos es un Postgres gratuito de Neon. Todo se define en `infra/main.tf`.

Requisitos: cuenta de AWS, AWS CLI con credenciales, Terraform, Docker y una cadena de conexion de Neon.

1. Crear el registro de imagenes:

```bash
cd infra
terraform init
terraform apply -target=aws_ecr_repository.api -var "database_url=x" -var "secret_key=x"
```

2. Construir y subir la imagen (usar la URL `ecr_repository_url` que devuelve Terraform):

```bash
aws ecr get-login-password --region eu-west-1 | docker login --username AWS --password-stdin <ecr_repository_url>
docker build --provenance=false -f backend/Dockerfile.lambda -t <ecr_repository_url>:latest backend
docker push <ecr_repository_url>:latest
```

3. Crear la funcion y su URL:

```bash
cd infra
terraform apply -var "database_url=postgresql+asyncpg://..." -var "secret_key=<valor largo aleatorio>" -var "tmdb_api_key=<clave>"
```

4. Aplicar las migraciones a Neon:

```bash
cd backend
DATABASE_URL="postgresql+asyncpg://..." SECRET_KEY=x alembic upgrade head
```

5. Comprobar `<api_url>/health`. Debe responder `{"status":"ok"}`.

Notas: en Lambda el disco es temporal, asi que las fotos de perfil subidas no se conservan. Para quitar todo: `terraform destroy`.
