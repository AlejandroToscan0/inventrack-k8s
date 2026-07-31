# inventrack-k8s

Manifiestos Kubernetes para el despliegue académico de **InvenTrack** sobre el dominio `conjunta3p.espe.edu.ec`.

Repositorio de aplicación (Dockerfiles): [AlejandroToscan0/conjunta-desarrollo-seguro](https://github.com/AlejandroToscan0/conjunta-desarrollo-seguro)

## Arquitectura

| Recurso | Tipo | Notas |
|---|---|---|
| `inventrack-prod` | Namespace | Aislamiento del laboratorio |
| MySQL | StatefulSet + PVC + ClusterIP | Persistencia e identidad estable |
| Backend | Deployment + Service + PVC uploads | Imagen `inventrack-backend:local` |
| Frontend | Deployment + Service | Imagen `inventrack-frontend:local`, puerto 8080 |
| Ingress | Nginx Ingress | Host `conjunta3p.espe.edu.ec` |

Rutas Ingress:

- `/` → frontend:8080
- `/api` → backend:4000
- `/uploads` → backend:4000

## Requisitos

- Docker Desktop
- Kind (recomendado) o Minikube
- kubectl
- Nginx Ingress Controller
- Imágenes locales construidas desde el repo de la aplicación

## Estructura

```text
inventrack-k8s/
├── namespace.yml
├── configmaps/
├── secrets/secrets.example.yml
├── mysql/
├── backend/
├── frontend/
├── ingress/
├── kustomization.yml
├── .gitignore
└── README.md
```

## Crear Secrets (local, no versionar)

**Importante:** Base64 en Secrets de Kubernetes **no es cifrado**.

```bash
kubectl create namespace inventrack-prod --dry-run=client -o yaml | kubectl apply -f -

kubectl -n inventrack-prod create secret generic inventrack-secrets \
  --from-literal=MYSQL_ROOT_PASSWORD='TU_ROOT_PASSWORD' \
  --from-literal=MYSQL_PASSWORD='TU_DB_PASSWORD' \
  --from-literal=DB_PASSWORD='TU_DB_PASSWORD' \
  --from-literal=JWT_SECRET='TU_JWT_SECRET' \
  --from-literal=GROQ_API_KEY='TU_GROQ_API_KEY' \
  --dry-run=client -o yaml | kubectl apply -f -
```

No uses `secrets/secrets.example.yml` con valores reales en Git.

## Construcción y carga de imágenes (Kind)

Desde el repositorio de la aplicación:

```bash
docker compose build
kind load docker-image inventrack-backend:local
kind load docker-image inventrack-frontend:local
```

## Orden de aplicación

```bash
# 1) Namespace + Secret (arriba)
# 2) Manifiestos
kubectl apply -k .

# Alternativa por partes:
kubectl apply -f namespace.yml
kubectl apply -f configmaps/
kubectl apply -f mysql/
kubectl apply -f backend/
kubectl apply -f frontend/
kubectl apply -f ingress/
```

## Validación

```bash
kubectl get all -n inventrack-prod
kubectl get pvc,ingress,configmap,secret -n inventrack-prod
kubectl get pods -n inventrack-prod -o wide
kubectl describe ingress inventrack-ingress -n inventrack-prod
kubectl logs -n inventrack-prod deploy/backend --tail=50
kubectl logs -n inventrack-prod statefulset/mysql --tail=50
```

## Resolución del dominio (laboratorio)

Obtener IP del Ingress (Kind/Minikube) y editar `/etc/hosts` en el host que prueba (macOS y Kali):

```text
IP_DEL_INGRESS  conjunta3p.espe.edu.ec
```

```bash
getent hosts conjunta3p.espe.edu.ec || ping -c1 conjunta3p.espe.edu.ec
curl -I http://conjunta3p.espe.edu.ec
curl -sS http://conjunta3p.espe.edu.ec/api/health
```

## Diagnóstico rápido

| Síntoma | Comando |
|---|---|
| ImagePullBackOff | `kind load docker-image ...` y `imagePullPolicy: Never` |
| CrashLoopBackOff | `kubectl logs` / `kubectl describe pod` |
| PVC Pending | `kubectl get pvc,storageclass` |
| Ingress sin address | Verificar Ingress Controller |
| 502/503 | Endpoints del Service y readiness |

## Eliminación

```bash
kubectl delete -k .
kubectl delete namespace inventrack-prod
# Opcional: eliminar clúster Kind
# kind delete cluster --name inventrack
```

## Evidencias esperadas

- `kubectl get all -n inventrack-prod`
- Pods Running/Ready
- Ingress con host `conjunta3p.espe.edu.ec`
- PVC Bound
- Secrets listados **sin** decodificar valores
- `curl` a `/api/health` vía dominio
