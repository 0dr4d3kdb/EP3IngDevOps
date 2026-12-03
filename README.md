# EP3 DOY0101 — Observabilidad de microservicios con Istio, Kiali y CloudWatch

**Asignatura:** DOY0101 — Ingeniería DevOps
**Evaluación:** Parcial N°3 (30%)
**Integrantes:** `<!-- Daniel Ignacio Betancourt Jerez -->` / `<!-- Rodrigo del Tránsito Muñoz Catalán -->`
**Sección:** `<!-- 005V -->`
**Fecha de entrega:** 02-12-2026

---

## Descripción del proyecto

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

## Entorno y versiones verificadas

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
> Learner Lab.

---

## Despliegue reproducible

### Prerrequisitos

```powershell
aws sts get-caller-identity          # debe mostrar la cuenta del Learner Lab
aws iam get-role --role-name LabRole # el rol existente que se reutiliza
```

### Crear el clúster EKS

```powershell
eksctl create cluster -f manifests/cluster-lab.yaml
aws eks update-kubeconfig --name cluster-test --region us-east-1
kubectl get nodes -o wide
```

`manifests/cluster-lab.yaml` fija `version: "1.32"`, `serviceRoleARN` e `instanceRoleARN` en
`arn:aws:iam::471112734651:role/LabRole`, y dos nodos `t3.medium` con `amiFamily: AmazonLinux2`.

### Instalar Istio y habilitar la inyección

```powershell
istioctl install --set profile=demo -y
kubectl create namespace microservices-demo
kubectl label namespace microservices-demo istio-injection=enabled --overwrite
```

### Desplegar Bookinfo y exponerlo por el ingress gateway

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

### Instalar Kiali + Prometheus y exponer Kiali

```powershell
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32/samples/addons/prometheus.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32/samples/addons/kiali.yaml
kubectl apply -f manifests/kiali-lb.yaml
kubectl get svc kiali-lb -n istio-system -o wide
```

### Generar tráfico de malla y medir latencias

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

### Activar CloudWatch Container Insights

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

## 8. Declaración de uso de Inteligencia Artificial

De acuerdo con las indicaciones de la evaluación, se declara el uso de IA de la siguiente forma:

| Uso | Detalle |
| --- | --- |
| Herramienta | Asistente de IA integrado en el entorno de desarrollo (OpenCode) |
| Apoyo utilizado | Ejecución y verificación de comandos de AWS CLI / kubectl / eksctl, diagnóstico del incidente de nodos, estructura del repositorio, tablas de versiones y evidencia, y diagrama de arquitectura |
| Contenido **no** generado con IA | Análisis técnico de la sección 9, justificaciones de decisiones y reflexiones individuales: redactados por cada integrante |
| Validación | Todo comando y resultado fue ejecutado y verificado contra la cuenta AWS real; las evidencias son capturas y salidas de la sesión |

---

## Análisis, conclusiones y reflexiones 

### Análisis de la arquitectura de observabilidad (IE5)

Durante el despliegue usamos dos capas de observabilidad: una para el tráfico entre microservicios (Istio + Prometheus + Kiali) y otra para la infraestructura del clúster (Amazon CloudWatch con Container Insights).

- ¿Qué decisiones de operación permite tomar Kiali + Prometheus que CloudWatch no permite ver?
-R: Kiali nos permitió ver el grafo completo de la malla. Como los servicios se llaman entre sí, las dependencias y cuánto tarda cada uno en responder. Por ejemplo, detectamos que `productpage` llamaba a `details`, `reviews` y `ratings`, y observamos las latencias como p95 de 44,3 ms en `productpage` y 23,8 ms en `reviews`. También vimos que todos los códigos de respuesta eran 200 después del arranque, salvo un 503 inicial cuando `reviews` aún estaba iniciando y todavia no arrancaba.

- ¿Qué decisiones permite tomar CloudWatch que la malla no muestra?
- R: CloudWatch nos mostró por ejemplo: como el consumo de CPU y memoria de los nodos `t3.medium` (que rondaban 6 % de CPU y entreun  40 y 46 % de memoria) y los LOGS de los contenedores. Esto nos ayudó a confirmar que el error 503 inicial no se debía a falta de recursos del nodo, sino al tiempo de arranque.

- ¿Cómo se complementan ambas capas ante un incidente concreto observado durante la ejecución?
- R: Observamos, que ambas capas se complementaron. Kiali nos ayudó a identificar cual era el servicio que estaba fallando o presentando una lentitud. CloudWatch nos permitió confirmar si el nodo tenia los recursos suficientes. También revisamos el comportamiento, luego de de que el servicio terminara de arrancar y checkeamos que los LOGS coincidieran con las marcas de tiempo.

- ¿Qué limitaciones tuvo el entorno Learner Lab y cómo condicionaron el diseño?
- R: Una limitación del Learner Lab (algo habitual). Fue que no se podían crear roles IAM nuevos. Este problema lo habiamos comprobado en otros ramos de desarrollo en entornos de AWS. Tuvimos que reutilizar el rol `LabRole` que viene por defecto. Y al principio los nodos configurados con la AMI AL2023 no se podian unirse al clúster por problemas de compatibilidad con los permisos, así que tuvimos que cambiar a Amazon Linux 2 para poder desplegarlos.

### Reflexión individual — Integrante 1

# Rodrigo Muños Catalan

- A nivel personal, este encargo me sirvió para poder aterrizar cómo se comportan los microservicios en un entorno real/produccion y no solo en teoría o desarrollo local. Lo que más me costó al inicio fue el problema con las restricciones del labotarorio de AWS, por no poder crear roles IAM y tener que adaptar todo al LabRole existente para trabajar en el desarrollo de la actividad. 

### Reflexión individual — Integrante 2

# Daniel Betancourt

- Para mí, el mayor aprendizaje estuvo en la parte de la observabilidad y los diagnósticos de errores. Cuando uno ve un error 503 en una aplicación desplegada, lo primero que uno piensa es que falta capacidad/recursos en los servidores o que algo se cayó. Sin embargo, al cruzar los datos de Prometheus y Kiali con las métricas de CloudWatch. Ademas pude comprobar como los nodos t3.medium iban sobrados de CPU y memoria, y que el problema era simplemente el tiempo de arranque de reviews. Me llevo como lección práctica que no basta con desplegar un clúster; saber leer las métricas correctas evita tomar malas decisiones, como escalar infraestructura cuando no hace falta.

### Conclusiones del equipo

Como equipo, pudimos implementar una malla de servicios como Istio junto con herramientas de monitoreo de infraestructura. descubriendo y confirmando que es fundamental para operar arquitecturas de microservicios con alto indices de seguridad. Atravez del desarrollo comprobamos que las herramienta entregan una foto(screenshot). Por ejemplo Kiali y Prometheus nos permitieron mapear dependencias, obserbar latencias (como los tiempos p95 en productpage y reviews) y los errores a nivel de red, CloudWatch fue clave para validar la salud(healthy) de los nodos y revisar los LOGS de los contenedores.
Ademas ded confirmar las limitaciones del labotario Academy de AWS. Esto nos obligo a ser flexibles, modificar y adecuar todo para lograr el diseño de la infraestructura, que demandaba el encargo
