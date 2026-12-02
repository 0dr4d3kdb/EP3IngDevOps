# EP3 DOY0101 — Observabilidad de microservicios con Istio, Kiali y CloudWatch

**Asignatura:** DOY0101 — Ingeniería DevOps
**Evaluación:** Parcial N°3 (30%)
**Integrantes:** `<!-- completar: nombre 1 -->` / `<!-- completar: nombre 2 -->`
**Sección:** `<!-- completar -->`
**Fecha de ejecución:** 02-12-2026
**Cuenta AWS Learner Lab:** `471112734651` — Región `us-east-1`

---

## 1. Descripción del proyecto

Repositorio con los manifiestos, la configuración del clúster y las evidencias del despliegue de una
arquitectura de observabilidad sobre Amazon EKS, compuesta por:

| Capa | Herramienta | Qué se desplegó |
| --- | --- | --- |
| Orquestación | Amazon EKS | Clúster `cluster-test`, Kubernetes `1.32`, 2 nodos `t3.medium` (Amazon Linux 2) |
| Malla de servicios | Istio `1.32.0` | Control plane `istiod`, `istio-ingressgateway`, `istio-egressgateway` |
| Microservicios | Bookinfo | 6 pods (`2/2 Running`) en el namespace `microservices-demo` con inyección automática de sidecars |
| Observabilidad de malla | Kiali `v2.34.1` + Prometheus `3.10.0` | Grafo de la malla, tasas de request, códigos de respuesta y latencias |
| Observabilidad de infraestructura | Amazon CloudWatch | Addon `amazon-cloudwatch-observability v8.0.1`, Container Insights (métricas de CPU/memoria y logs de contenedores) |

La documentación se organiza por indicador de logro (IE1–IE6) y cada sección enlaza la evidencia
correspondiente capturada durante la ejecución real en AWS.

---

## 2. Estructura del repositorio

```
ep3-istio-cloudwatch/
├── README.md                              # Este documento
├── manifests/
│   ├── cluster-lab.yaml                   # Configuración del clúster EKS para eksctl (rol del Lab)
│   ├── bookinfo.yaml                      # Microservicios Bookinfo (Istio release-1.32)
│   ├── bookinfo-gateway.yaml              # Gateway + VirtualService para exponer Bookinfo por el ingress
│   └── kiali-lb.yaml                      # Service LoadBalancer para exponer Kiali
├── docs/
│   ├── 01-arquitectura-observabilidad.md  # Arquitectura y rol de cada herramienta
│   ├── 02-despliegue-paso-a-paso.md       # Bitácora de comandos ejecutados
│   ├── 03-limpieza-y-costos.md            # Limpieza verificada y control de costos
│   ├── 04-pendientes.md                   # Tareas que debe completar el equipo
│   └── evidencias/
│       ├── 01-ie1-cluster.txt             # Clúster, node group, stacks CREATE_COMPLETE, addons
│       ├── 02-ie2-istio-bookinfo.txt      # Istio, proxies, namespace y pods 2/2
│       ├── 03-ie3-kiali-prometheus.txt    # Kiali, Prometheus, tasas por código
│       ├── 03b-ie3-ingress-externo.txt    # Acceso externo HTTP 200 por el ELB del ingress
│       ├── 04-ie4-cloudwatch.txt          # Addon, agentes, log groups, métricas
│       ├── 04b-cloudwatch-insights.txt    # Logs Insights: eventos y peticiones
│       ├── 05-ie6-limpieza.txt            # Limpieza y verificación (regenerado al final)
│       ├── 06-ie3-latencias.txt           # p50/p95/p99, errores 5xx y tabla de rutas
│       ├── 07-ie4-metricas.txt            # Valores reales de CPU y memoria (Container Insights)
│       ├── 08-limpieza-recursos-ajenos.txt# Recursos del Lab ajenos al EP3, identificados y eliminados
│       ├── 09-ie3-kiali-grafo.jpeg        # Grafo de la malla en Kiali
│       ├── 10-ie3-kiali-servicio-trafico.jpeg
│       ├── 11-ie3-kiali-overview-latencias.jpeg
│       ├── 12-ie3-productpage-por-elb.jpeg
│       ├── kiali-graph-ie3.json           # Grafo de Kiali de la ejecución actual
│       ├── cloudwatch-dashboard.json      # Dashboard EP3-ContainerInsights exportado
│       └── cloudwatch-cpu-memoria.png     # Imagen real de métricas (GetMetricWidgetImage)
└── scripts/
    ├── traffic.py                         # Genera tráfico real contra Bookinfo desde la malla
    ├── evidencia-ie1.ps1                  # Evidencia IE1 (clúster y stacks)
    ├── evidencia-ie3.ps1                  # Evidencia IE3 (Kiali, Prometheus, grafo)
    ├── evidencia-ie3-latencias.ps1        # Consultas p50/p95/p99 y errores
    ├── resumen-ie3.ps1                    # Tabla de rutas y resumen de latencias
    ├── evidencia-ie4-metricas.ps1         # Valores de CPU/memoria, dashboard e imagen
    ├── cloudwatch-insights.ps1            # Consultas Logs Insights usadas como evidencia
    ├── evidencia-cloudwatch.ps1           # Regenera la evidencia de CloudWatch
    └── limpieza.ps1                       # Limpieza y verificación de recursos
```

---

## 3. Entorno y versiones verificadas

| Componente | Versión / valor | Verificación |
| --- | --- | --- |
| AWS CLI | 2.35.11 | `aws --version` |
| eksctl | 0.226.0 | `eksctl version` |
| kubectl | v1.36.2 (cliente) / v1.32.13-eks (servidor) | `kubectl version` |
| istioctl | 1.32.0 | `istioctl version` |
| Clúster EKS | `cluster-test`, Kubernetes `1.32`, estado `ACTIVE` | `aws eks describe-cluster` |
| Node group | `ng-lab`, `AL2_x86_64`, 2 × `t3.medium` ON_DEMAND, min/desired/max = 2/2/2 | `aws eks describe-nodegroup` |
| Rol IAM utilizado | `arn:aws:iam::471112734651:role/LabRole` (rol existente del Lab) | `aws iam get-role` |
| Addon CloudWatch | `amazon-cloudwatch-observability` `v8.0.1-eksbuild.1`, `ACTIVE` | `aws eks describe-addon` |

> No se crearon roles IAM nuevos. El clúster y el node group usan el rol `LabRole` provisto por el
> Learner Lab, tal como exige el enunciado.

---

## 4. Correspondencia con los indicadores de logro

| IE | Requisito | Implementación | Evidencia |
| --- | --- | --- | --- |
| **IE1** | Clúster EKS con eksctl, rol del Lab, sin roles nuevos | `manifests/cluster-lab.yaml` + clúster `cluster-test` `ACTIVE` con 2 nodos `Ready` y stacks `eksctl-cluster-test-*` en `CREATE_COMPLETE` | `docs/evidencias/01-ie1-cluster.txt` |
| **IE2** | Istio + inyección de sidecars + microservicios comunicándose | Istio `1.32.0`, namespace `microservices-demo` con `istio-injection=enabled`, 6 pods `2/2 Running` | `docs/evidencias/02-ie2-istio-bookinfo.txt` |
| **IE3** | Kiali + Prometheus, expuesto por LoadBalancer, grafo con tráfico real, rutas, latencias y errores | `kiali-lb` con hostname público, Kiali `v2.34.1` + Prometheus `3.10.0`, Bookinfo accesible por el ELB del ingress (HTTP 200), grafo de 5 apps / 7 versiones / 17 conexiones (4 apps de negocio), p50/p95/p99 por servicio y 0 % de errores 5xx | `03-ie3-kiali-prometheus.txt`, `03b-ie3-ingress-externo.txt`, `06-ie3-latencias.txt`, `09`–`12*.jpeg`, `kiali-graph-ie3.json` || **IE4** | CloudWatch Container Insights: CPU, memoria y logs | Addon `ACTIVE`, agentes `Running` en 2 nodos, 4 log groups, valores reales de CPU (~6 %) y memoria (~41–46 %) de nodos, métricas por contenedor, dashboard `EP3-ContainerInsights` y logs consultables por Logs Insights | `04-ie4-cloudwatch.txt`, `04b-cloudwatch-insights.txt`, `07-ie4-metricas.txt`, `cloudwatch-dashboard.json`, `cloudwatch-cpu-memoria.png` |
| **IE5** | Documentar arquitectura de observabilidad y su aporte a las decisiones | `docs/01-arquitectura-observabilidad.md` (descripción técnica) + sección 9 de este README (**análisis del equipo**) | — |
| **IE6** | Limpieza completa y control de costos | `docs/03-limpieza-y-costos.md` con verificación de clúster, nodos, balanceadores y log groups eliminados | `docs/evidencias/05-ie6-limpieza.txt` |

---

## 5. Despliegue reproducible

### 5.1 Prerrequisitos

```powershell
aws sts get-caller-identity          # debe mostrar la cuenta del Learner Lab
aws iam get-role --role-name LabRole # el rol existente que se reutiliza
```

### 5.2 Crear el clúster EKS

```powershell
eksctl create cluster -f manifests/cluster-lab.yaml
aws eks update-kubeconfig --name cluster-test --region us-east-1
kubectl get nodes -o wide
```

`manifests/cluster-lab.yaml` fija `version: "1.32"`, `serviceRoleARN` e `instanceRoleARN` en
`arn:aws:iam::471112734651:role/LabRole`, y dos nodos `t3.medium` con `amiFamily: AmazonLinux2`.

> **Nota técnica (incidente real durante la ejecución):** el node group original se creó con la AMI
> `AL2023`. En este Learner Lab esos nodos quedaban en estado `Ready` a nivel EC2 pero no se
> registraban en Kubernetes. La consola serie mostró que `nodeadm` no completaba su bootstrap. El node
> group se reemplazó por uno con `amiFamily: AmazonLinux2`, con el que ambos nodos se unieron al
> clúster (`v1.32.9-eks`). El archivo del repositorio ya contiene la configuración que funciona.

### 5.3 Instalar Istio y habilitar la inyección

```powershell
istioctl install --set profile=demo -y
kubectl create namespace microservices-demo
kubectl label namespace microservices-demo istio-injection=enabled --overwrite
```

### 5.4 Desplegar Bookinfo y exponerlo por el ingress gateway

```powershell
kubectl apply -f manifests/bookinfo.yaml -n microservices-demo
kubectl apply -f manifests/bookinfo-gateway.yaml
kubectl wait --for=condition=Ready pods --all -n microservices-demo --timeout=300s
kubectl get pods -n microservices-demo -o wide   # 6 pods en 2/2 Running
```

`bookinfo-gateway.yaml` crea el `Gateway` y el `VirtualService` que publican `/productpage` a través del
`istio-ingressgateway` (Service tipo `LoadBalancer` con hostname de AWS ELB). Verificación externa:

```powershell
$ing = kubectl get svc -n istio-system istio-ingressgateway -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
curl.exe -s -o NUL -w "HTTP %{http_code}`n" "http://$ing/productpage"   # HTTP 200
```

### 5.5 Instalar Kiali + Prometheus y exponer Kiali

```powershell
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32/samples/addons/prometheus.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32/samples/addons/kiali.yaml
kubectl apply -f manifests/kiali-lb.yaml
kubectl get svc kiali-lb -n istio-system -o wide
```

### 5.6 Generar tráfico de malla y medir latencias

```powershell
# 480 peticiones reales a productpage desde un pod de la malla (cada una dispara details/reviews/ratings)
1..2 | ForEach-Object { Get-Content scripts/traffic.py -Raw | kubectl exec -i -n microservices-demo `
  deployment/productpage-v1 -c productpage -- python3 - }
```

Resultado observado: `TRAFICO_OK ok=240 errores=0 total=240` en cada pasada (más de 480 peticiones
exitosas en total), con ~2,2 req/s sostenidos en la ventana de 10 minutos.

Latencias y errores desde Prometheus (dentro del clúster):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/evidencia-ie3-latencias.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/resumen-ie3.ps1
```

Resultado observado (p50 / p95 / p99 en ms): `productpage` 19,2 / 44,3 / 49,9; `reviews` 8,1 / 23,8 /
39,5; `details` 0,8 / 1,6 / 4,7; `ratings` 0,7 / 1,0 / 4,3. Tasa de errores 5xx: **0 %** y todos los
códigos del grafo son `200`.

### 5.7 Activar CloudWatch Container Insights

```powershell
aws eks create-addon --cluster-name cluster-test --region us-east-1 `
  --addon-name amazon-cloudwatch-observability
aws eks describe-addon --cluster-name cluster-test --region us-east-1 `
  --addon-name amazon-cloudwatch-observability
```

Verificación de métricas y logs:

```powershell
aws cloudwatch list-metrics --region us-east-1 --namespace ContainerInsights `
  --dimensions Name=ClusterName,Value=cluster-test
aws logs describe-log-groups --region us-east-1 `
  --log-group-name-prefix '/aws/containerinsights/cluster-test'
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/evidencia-ie4-metricas.ps1
```

`evidencia-ie4-metricas.ps1` consulta `get-metric-statistics` (últimos 30 min, periodo 60 s) para
`node_cpu_utilization`, `node_memory_utilization`, `container_cpu_utilization`,
`container_memory_utilization`, `pod_cpu_utilization` y `pod_memory_utilization`, genera la imagen
`cloudwatch-cpu-memoria.png` con `get-metric-widget-image` y publica el dashboard
`EP3-ContainerInsights` con `put-dashboard`.

Valores observados: CPU de nodos ≈ **6,1–6,4 %**, memoria de nodos ≈ **40,7–46,3 %**; CPU de
contenedores de la malla ≈ **0,09–0,16** y memoria de contenedores ≈ **0,9–2,3** (unidades de
Container Insights).

---

## 6. Índice de evidencias

| Archivo | Contenido |
| --- | --- |
| `docs/evidencias/01-ie1-cluster.txt` | Identidad AWS, rol `LabRole`, `describe-cluster`, `describe-nodegroup`, stacks `eksctl-cluster-test-*` en `CREATE_COMPLETE`, addons y nodos `Ready` |
| `docs/evidencias/02-ie2-istio-bookinfo.txt` | `istioctl version` (10 proxies), `proxy-status`, labels del namespace, pods 2/2, servicios y componentes de la malla |
| `docs/evidencias/03-ie3-kiali-prometheus.txt` | Servicios expuestos, API de estado de Kiali, resumen del grafo y tasas de Prometheus por código |
| `docs/evidencias/03b-ie3-ingress-externo.txt` | Gateway/VirtualService y tres peticiones externas HTTP 200 por el ELB del ingress |
| `docs/evidencias/04-ie4-cloudwatch.txt` | Addon, pods del agente, log groups, conteo de métricas de CPU/memoria |
| `docs/evidencias/04b-cloudwatch-insights.txt` | Logs Insights: eventos por pod y peticiones `GET /productpage` con código 200 |
| `docs/evidencias/05-ie6-limpieza.txt` | Salida de la limpieza y verificación de recursos eliminados |
| `docs/evidencias/06-ie3-latencias.txt` | PromQL de p50/p95/p99, tasa de error, tabla de rutas del grafo y resumen de latencias |
| `docs/evidencias/07-ie4-metricas.txt` | Valores reales de CPU/memoria de nodos y contenedores, imagen y dashboard validado |
| `docs/evidencias/08-limpieza-recursos-ajenos.txt` | Infraestructura del laboratorio ajena al EP3: identificación y eliminación |
| `docs/evidencias/09-ie3-kiali-grafo.jpeg` | Grafo de la malla en Kiali (versiones, tasas y latencias por arista) |
| `docs/evidencias/10-ie3-kiali-servicio-trafico.jpeg` | Vista de servicio `productpage` con tráfico entrante y saliente |
| `docs/evidencias/11-ie3-kiali-overview-latencias.jpeg` | Overview de Kiali con errores 0,00 % y latencia por servicio |
| `docs/evidencias/12-ie3-productpage-por-elb.jpeg` | Bookinfo servido por el ELB público del ingress gateway |
| `docs/evidencias/kiali-graph-ie3.json` | Grafo de Kiali de la ejecución actual (16 nodos, 17 aristas, solo códigos 200) |
| `docs/evidencias/cloudwatch-dashboard.json` | Dashboard `EP3-ContainerInsights` (2 widgets, 10 series) |
| `docs/evidencias/cloudwatch-cpu-memoria.png` | Imagen de métricas generada por CloudWatch (`get-metric-widget-image`) |

---

## 7. Limpieza y control de costos

El detalle y las verificaciones están en **`docs/03-limpieza-y-costos.md`**. Resumen del
procedimiento:

```powershell
aws cloudwatch delete-dashboards --region us-east-1 --dashboard-names EP3-ContainerInsights
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/limpieza.ps1
```

`scripts/limpieza.ps1` elimina el clúster con `eksctl delete cluster --wait`, los log groups de
Container Insights, los grupos `/aws/eks/*` y `/aws/service-events/*`, el dashboard y los
balanceadores huérfanos, y luego verifica que no queden clústeres EKS, instancias EC2, ELB/ALB, stacks
`eksctl-*`, volúmenes EBS ni log groups del proyecto.

---

## 8. Declaración de uso de Inteligencia Artificial

De acuerdo con las indicaciones de la evaluación, se declara el uso de IA de la siguiente forma:

| Uso | Detalle |
| --- | --- |
| Herramienta | Asistente de IA integrado en el entorno de desarrollo (OpenCode) |
| Apoyo utilizado | Ejecución y verificación de comandos de AWS CLI / kubectl / eksctl, diagnóstico del incidente de nodos, estructura del repositorio, tablas de versiones y evidencia, y diagrama de arquitectura |
| Contenido **no** generado con IA | Análisis técnico de la sección 9, justificaciones de decisiones y reflexiones individuales: redactados por cada integrante |
| Validación | Todo comando y resultado fue ejecutado y verificado contra la cuenta AWS real; las evidencias son capturas y salidas de la sesión |

> `<!-- completar: agregar cualquier otra herramienta de IA usada (p. ej. ChatGPT) y en qué se aplicó -->`

---

## 9. Análisis, conclusiones y reflexiones (redactar sin IA)

> **Instrucción para el equipo:** esta sección debe ser escrita por los integrantes, sin asistencia de
> IA, según la prohibición de la evaluación. Las preguntas siguientes son sólo una guía de los puntos
> que la rúbrica espera encontrar.

### 9.1 Análisis de la arquitectura de observabilidad (IE5)

- ¿Qué decisiones de operación permite tomar Kiali + Prometheus que CloudWatch no permite ver?
- ¿Qué decisiones permite tomar CloudWatch que la malla no muestra?
- ¿Cómo se complementan ambas capas ante un incidente concreto observado durante la ejecución?
- ¿Qué limitaciones tuvo el entorno Learner Lab y cómo condicionaron el diseño?

`<!-- completar: análisis del equipo -->`

### 9.2 Reflexión individual — Integrante 1

`<!-- completar: nombre -->`

`<!-- completar: reflexión personal, sin IA -->`

### 9.3 Reflexión individual — Integrante 2

`<!-- completar: nombre -->`

`<!-- completar: reflexión personal, sin IA -->`

### 9.4 Conclusiones del equipo

`<!-- completar: conclusiones, sin IA -->`
