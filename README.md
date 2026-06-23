# Backend Despachos - Innovatech Chile

API REST para la gestión de despachos, desarrollada con Spring Boot y desplegada en AWS EKS.

## Arquitectura

- **Framework**: Spring Boot 3.4.4 (Java 17)
- **Base de datos**: MySQL 8.0 (AWS RDS, instancia compartida con backend-ventas)
- **Persistencia**: Spring Data JPA + Hibernate
- **Orquestación**: Kubernetes (AWS EKS)
- **CI/CD**: GitHub Actions (build → push ECR → deploy EKS)
- **Puerto**: 8081

## Endpoints principales

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/despachos` | Lista todos los despachos |
| GET | `/api/v1/despachos/{id}` | Obtiene un despacho por ID |
| POST | `/api/v1/despachos` | Crea un nuevo despacho |
| PUT | `/api/v1/despachos/{id}` | Actualiza/cierra un despacho |
| DELETE | `/api/v1/despachos/{id}` | Elimina un despacho |

Documentación interactiva disponible en `/swagger-ui.html`.

## Variables de entorno requeridas

| Variable | Descripción |
|----------|-------------|
| `DB_ENDPOINT` | Endpoint de la instancia RDS |
| `DB_PORT` | Puerto de MySQL (3306) |
| `DB_NAME` | Nombre de la base de datos (`despachos_db`) |
| `DB_USERNAME` | Usuario de la base de datos |
| `DB_PASSWORD` | Contraseña de la base de datos |

En Kubernetes estas variables se inyectan mediante un **Secret** (`despachos-db-secret`).

## Despliegue local con Docker

```bash
docker build -t backend-despachos .
docker run -p 8081:8081 \
  -e DB_ENDPOINT=tu-rds-endpoint \
  -e DB_PORT=3306 \
  -e DB_NAME=despachos_db \
  -e DB_USERNAME=admin \
  -e DB_PASSWORD=tu-password \
  backend-despachos
```

## Despliegue en Kubernetes (EKS)

```bash
kubectl create secret generic despachos-db-secret \
  --from-literal=DB_ENDPOINT=<endpoint> \
  --from-literal=DB_PORT=3306 \
  --from-literal=DB_NAME=despachos_db \
  --from-literal=DB_USERNAME=admin \
  --from-literal=DB_PASSWORD=<password>

kubectl apply -f k8s-deployment.yaml
```

## Autoscaling

```bash
kubectl autoscale deployment despachos-deployment --cpu-percent=50 --min=2 --max=5
```

## Pipeline CI/CD

Cada `push` a la rama `main` dispara automáticamente:
1. Build de la imagen Docker
2. Push a Amazon ECR
3. Deploy actualizado en el clúster EKS (`kubectl set image`)

## Comunicación con otros servicios

Este servicio se comunica con **backend-ventas** para actualizar el estado de `despachoGenerado` tras crear un despacho. Ambos servicios son consumidos directamente por el frontend mediante llamadas REST desde el navegador del cliente.

## Problemas conocidos y soluciones

- **"Too many connections" en RDS al escalar**: se limitó el pool de conexiones de HikariCP (`maximum-pool-size=3`) para evitar saturar la instancia `db.t3.micro` compartida entre ambos