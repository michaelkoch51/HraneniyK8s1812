# Домашнее задание: Сетевое взаимодействие в Kubernetes

## Окружение

- **Kubernetes**: Kind v0.33.0, кластер `homework` (Kubernetes v1.37.0)
- **kubectl**: v1.37.4
- **Docker**: 29.4.0 (Docker Desktop 4.62.0)
- **Ingress-контроллер**: ingress-nginx (установлен манифестом `deploy.yaml` для Kind)
- **ОС**: macOS (Apple Silicon, arm64)

## Структура репозитория

```
.
├── README.md
├── README-old.md
└── manifests/
    ├── deployment-multi-container.yaml
    ├── service-clusterip.yaml
    ├── service-nodeport.yaml
    ├── deployment-frontend.yaml
    ├── deployment-backend.yaml
    ├── service-frontend.yaml
    ├── service-backend.yaml
    └── ingress.yaml
```

---

## Задание 1. Настройка Service (ClusterIP и NodePort)

### Манифесты

- [Deployment multi-container](manifests/deployment-multi-container.yaml)
- [Service ClusterIP](manifests/service-clusterip.yaml)
- [Service NodePort](manifests/service-nodeport.yaml)

### Deployment

Deployment `multi-container-app` с **3 репликами**, в каждом Pod'е два контейнера:
- `nginx` (порт 80)
- `multitool` (порт 8080, через `HTTP_PORT=8080` — иначе конфликт порта 80 с nginx)

```bash
kubectl apply -f manifests/deployment-multi-container.yaml
kubectl get pods -l app=multi-container-app
```

```
NAME                                   READY   STATUS    RESTARTS   AGE
multi-container-app-59576bd598-lp9g6   2/2     Running   0          21s
multi-container-app-59576bd598-sqzgb   2/2     Running   0          21s
multi-container-app-59576bd598-zh7bt   2/2     Running   0          21s
```

### Service ClusterIP

`multi-container-svc` — ClusterIP, публикует:
- порт **9001** → nginx (targetPort 80)
- порт **9002** → multitool (targetPort 8080)

```bash
kubectl apply -f manifests/service-clusterip.yaml
kubectl get svc multi-container-svc
```

```
NAME                  TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)             AGE
multi-container-svc   ClusterIP   10.96.55.198   <none>        9001/TCP,9002/TCP   21s
```

### Проверка ClusterIP изнутри кластера

Запускаем тестовый под и делаем curl к сервису:

```bash
kubectl run test-pod --image=wbitt/network-multitool:1.0 --image-pull-policy=IfNotPresent --rm -it --restart=Never -- sh
```

Внутри пода:

```sh
curl -s http://multi-container-svc:9001 | head -5
curl -s http://multi-container-svc:9002 | head -5
```

**Ответ от nginx (порт 9001):**

```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
```

**Ответ от multitool (порт 9002):**

```
WBITT Network MultiTool (with NGINX) - multi-container-app-59576bd598-sqzgb - 10.244.0.9 - HTTP: 8080 , HTTPS: 443 . (Formerly praqma/network-multitool)
```

### Service NodePort

`nginx-nodeport` — NodePort для доступа к nginx снаружи на порту **30080**:

```bash
kubectl apply -f manifests/service-nodeport.yaml
kubectl get svc nginx-nodeport
```

```
NAME             TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
nginx-nodeport   NodePort   10.96.224.127   <none>        80:30080/TCP   21s
```

### Проверка NodePort

В Kind NodePort доступен изнутри ноды-контейнера:

```bash
docker exec -it homework-control-plane curl -s http://localhost:30080 | head -5
```

```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
```

---

## Задание 2. Настройка Ingress

### Установка Ingress-контроллера

Для Kind Ingress-контроллер ставится манифестом:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl get pods -n ingress-nginx
```

```
NAME                                        READY   STATUS    RESTARTS   AGE
ingress-nginx-controller-596f5b6bcf-pnrcl   1/1     Running   0          46s
```

### Манифесты

- [Deployment frontend](manifests/deployment-frontend.yaml)
- [Deployment backend](manifests/deployment-backend.yaml)
- [Service frontend](manifests/service-frontend.yaml)
- [Service backend](manifests/service-backend.yaml)
- [Ingress](manifests/ingress.yaml)

### Применение

```bash
kubectl apply -f manifests/deployment-frontend.yaml
kubectl apply -f manifests/deployment-backend.yaml
kubectl apply -f manifests/service-frontend.yaml
kubectl apply -f manifests/service-backend.yaml
kubectl apply -f manifests/ingress.yaml
sleep 15
kubectl get pods
kubectl get svc
kubectl get ingress
```

```
NAME                                   READY   STATUS    RESTARTS   AGE
backend-7497cb695b-978t9               1/1     Running   0          16s
frontend-84fb8fc6f5-dfwx8              1/1     Running   0          16s
multi-container-app-59576bd598-lp9g6   2/2     Running   0          6m32s
multi-container-app-59576bd598-sqzgb   2/2     Running   0          6m32s
multi-container-app-59576bd598-zh7bt   2/2     Running   0          6m32s

NAME                  TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)             AGE
backend-svc           ClusterIP   10.96.62.224    <none>        80/TCP              16s
frontend-svc          ClusterIP   10.96.117.157   <none>        80/TCP              16s
kubernetes            ClusterIP   10.96.0.1       <none>        443/TCP             3d18h
multi-container-svc   ClusterIP   10.96.55.198    <none>        9001/TCP,9002/TCP   6m32s
nginx-nodeport        NodePort    10.96.224.127   <none>        80:30080/TCP        6m32s

NAME              CLASS   HOSTS   ADDRESS     PORTS   AGE
example-ingress   nginx   *       localhost   80      16s
```

### Проверка Ingress

В Kind Ingress-контроллер слушает порт 80 внутри ноды. Проверяем изнутри ноды:

**Frontend по пути `/`:**

```bash
docker exec -it homework-control-plane curl -s -H "Host: localhost" http://localhost/ | head -10
```

```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
```

**Backend по пути `/api`:**

```bash
docker exec -it homework-control-plane curl -s -H "Host: localhost" http://localhost/api | head -10
```

```
WBITT Network MultiTool (with NGINX) - backend-7497cb695b-978t9 - 10.244.0.17 - HTTP: 8080 , HTTPS: 443 . (Formerly praqma/network-multitool)
```

Маршрутизация работает:
- `/` → Service `frontend-svc` → Pod `frontend` (nginx)
- `/api` → Service `backend-svc` → Pod `backend` (multitool)

---

## Финальное состояние кластера

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

Все поды в статусе `Running`, оба задания выполнены.
