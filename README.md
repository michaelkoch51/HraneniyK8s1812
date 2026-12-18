# Домашнее задание: Хранение в K8s

## Окружение

- **Kubernetes**: Kind v0.33.0, кластер `homework` (Kubernetes v1.37.0)
- **kubectl**: v1.37.4
- **Docker**: 29.4.0 (Docker Desktop 4.62.0)
- **ОС**: macOS (Apple Silicon, arm64)

## Структура репозитория

```
.
├── README.md
├── README-old.md
├── README-old-2.md
└── manifests/
    ├── containers-data-exchange.yaml
    ├── pv-pvc.yaml
    └── sc.yaml
```

---

## Задание 1. Volume: обмен данными между контейнерами в поде

### Манифест

- [Deployment containers-data-exchange](manifests/containers-data-exchange.yaml)

### Описание

Deployment `data-exchange` с одним Pod'ем из двух контейнеров:
- `busybox` — пишет текущую дату в `/data/message.txt` каждые 5 секунд (через `>>`, чтобы файл рос)
- `multitool` — читает файл через `tail -f /data/message.txt`

Контейнеры обмениваются данными через **emptyDir** — эфемерное хранилище, которое живёт, пока жив Pod.

### Применение и проверка

```bash
kubectl apply -f manifests/containers-data-exchange.yaml
kubectl get pods -l app=data-exchange
```

```
NAME                             READY   STATUS    RESTARTS   AGE
data-exchange-7856d7c7b4-d8hpg   2/2     Running   0          51s
```

**Описание пода:**

```bash
kubectl describe pod -l app=data-exchange
```

В выводе видно:
- Containers: `busybox` и `multitool`, оба `Running`
- Mounts: у обоих `/data` из `shared-data`
- Volumes: `shared-data` типа `EmptyDir`

**Чтение файла из multitool:**

```bash
kubectl logs -l app=data-exchange -c multitool
```

```
Fri Dec 18 07:05:36 UTC 2026
Fri Dec 18 07:05:41 UTC 2026
Fri Dec 18 07:05:46 UTC 2026
Fri Dec 18 07:05:51 UTC 2026
Fri Dec 18 07:05:56 UTC 2026
...
```
![](https://github.com/user-attachments/assets/d2861d0f-e99a-44de-951f-9cc28d38ae76)

Даты обновляются каждые 5 секунд — обмен данными работает.

---

## Задание 2. PV, PVC

### Манифест

- [PV + PVC + Deployment](manifests/pv-pvc.yaml)

### Описание

- **PV** `local-pv` — 1Gi, `hostPath: /tmp/k8s-data`, `persistentVolumeReclaimPolicy: Retain`
- **PVC** `local-pvc` — 500Mi, `volumeName: local-pv`, `storageClassName: ""` (пустой, чтобы не использовался StorageClass по умолчанию `standard`)
- **Deployment** `data-exchange-pvc` — busybox пишет в `/data/message.txt`, multitool читает через `tail -f`

> ⚠️ **Важно:** `storageClassName: ""` в PVC обязателен. Без него Kubernetes назначает PVC StorageClass по умолчанию (`standard`), и он не может связаться с PV, у которого `storageClassName` пустой. Изначально PVC висел в `Pending` — после добавления `storageClassName: ""` стал `Bound`.

### Шаг 2: Применение и проверка

```bash
kubectl apply -f manifests/pv-pvc.yaml
kubectl get pv,pvc
```

```
NAME                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM               STORAGECLASS
persistentvolume/local-pv   1Gi        RWO            Retain           Bound    default/local-pvc

NAME                              STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/local-pvc   Bound    local-pv   1Gi        RWO
```

`kubectl get pods -l app=data-exchange-pvc` — под `2/2 Running`.

### Шаг 3: Чтение данных из multitool

```bash
kubectl logs -l app=data-exchange-pvc -c multitool
```

```
Fri Dec 18 07:10:07 UTC 2026
Fri Dec 18 07:10:12 UTC 2026
Fri Dec 18 07:10:17 UTC 2026
...
```

**Файл на локальном диске ноды:**

```bash
docker exec -it homework-control-plane cat /tmp/k8s-data/message.txt
```

```
Fri Dec 18 07:10:02 UTC 2026
Fri Dec 18 07:10:07 UTC 2026
...
```

### Шаг 4: Удаление Deployment и PVC — что с PV

```bash
kubectl delete deployment data-exchange-pvc
kubectl delete pvc local-pvc
kubectl get pv
```

```
NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS     CLAIM               STORAGECLASS
local-pv   1Gi        RWO            Retain           Released   default/local-pvc
```

PVC удалён, а PV **остался** в статусе **`Released`**.

```bash
kubectl describe pv local-pv
```

```
Name:            local-pv
StorageClass:
Status:          Released
Claim:           default/local-pvc
Reclaim Policy:  Retain
Access Modes:    RWO
VolumeMode:      Filesystem
Capacity:        1Gi
Source:
    Type:          HostPath (bare host directory volume)
    Path:          /tmp/k8s-data
```

### Пояснение: почему PV остался после удаления PVC

У PV стоит `persistentVolumeReclaimPolicy: Retain`. При `Retain` после освобождения PVC PV **не удаляется и не очищается** — он переходит в статус `Released`. Данные остаются на диске. Это защита от случайной потери данных: администратор должен вручную решить, что делать с PV (удалить или переиспользовать).

### Шаг 5: Файл на ноде после удаления PVC

```bash
docker exec -it homework-control-plane cat /tmp/k8s-data/message.txt
```

Файл **на месте**, данные те же — `hostPath` не очищается при удалении PVC.

### Шаг 6: Удаление PV — что с файлом

```bash
kubectl delete pv local-pv
kubectl get pv
```

```
No resources found
```

PV удалён, но файл на ноде **остался**:

```bash
docker exec -it homework-control-plane cat /tmp/k8s-data/message.txt
```

Файл на месте, данные те же.

```bash
docker exec -it homework-control-plane ls -la /tmp/k8s-data/
```

```
-rw-r--r-- 1 root root 667 Dec 18 07:11 message.txt
```

### Пояснение: почему файл остался после удаления PV

PV типа `hostPath` — это просто ссылка на директорию на ноде (`/tmp/k8s-data`). Kubernetes **не управляет** содержимым `hostPath`: при удалении PV он не удаляет файлы в этой директории. Данные остаются на диске ноды. Это особенность `hostPath` — в отличие, например, от облачных дисков, которые могут удаляться вместе с PV.

![](https://github.com/user-attachments/assets/1b2da94d-7005-4536-aa09-651949a4a8b4)
![](https://github.com/user-attachments/assets/bc6d7d00-695b-48f3-867d-f2973dcbe634)
![](https://github.com/user-attachments/assets/cd007559-8717-49b7-b06f-20f493427ba6)
![](https://github.com/user-attachments/assets/a76c3ced-c9d6-4644-be69-7b578e9c56a1)
![](https://github.com/user-attachments/assets/3cc7ecef-7736-4365-b627-b09287c22977)
![](https://github.com/user-attachments/assets/38f7236a-4e72-4b4d-afa9-6e95f2d032f3)
![](https://github.com/user-attachments/assets/2c5af06b-ab34-4cc2-afb5-9996e7760e83)

---

## Задание 3. StorageClass

### Манифест

- [StorageClass + PV + PVC + Deployment](manifests/sc.yaml)

### Описание

- **StorageClass** `local-storage` — `provisioner: kubernetes.io/no-provisioner`, `volumeBindingMode: WaitForFirstConsumer`
- **PV** `sc-local-pv` — 1Gi, `hostPath: /tmp/k8s-data-sc`, `storageClassName: local-storage`
- **PVC** `sc-local-pvc` — 500Mi, `storageClassName: local-storage`
- **Deployment** `data-exchange-sc` — busybox пишет в `/data/message.txt`, multitool читает через `tail -f`

> ⚠️ **Важно:** в шаблоне задания PV не было, но `provisioner: kubernetes.io/no-provisioner` означает, что **автоматического создания PV не будет** — PVC будет ждать, пока кто-то создаст PV вручную с тем же `storageClassName`. Поэтому в манифест добавлен PV `sc-local-pv` со `storageClassName: local-storage` — иначе PVC завис бы в `Pending` навсегда.

### Применение и проверка

```bash
kubectl apply -f manifests/sc.yaml
kubectl get sc,pv,pvc
```

```
NAME                 PROVISIONER                    RECLAIMPOLICY   VOLUMEBINDINGMODE      AGE
local-storage        kubernetes.io/no-provisioner   Delete          WaitForFirstConsumer   15s
standard (default)   rancher.io/local-path          Delete          WaitForFirstConsumer   3d18h

NAME                           CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                  STORAGECLASS
persistentvolume/sc-local-pv   1Gi        RWO            Retain           Bound    default/sc-local-pvc   local-storage

NAME                                 STATUS   VOLUME        CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/sc-local-pvc   Bound    sc-local-pv   1Gi        RWO            local-storage
```

`kubectl get pods -l app=data-exchange-sc` — под `2/2 Running`.

### Чтение данных из multitool

```bash
kubectl logs -l app=data-exchange-sc -c multitool
```

```
Fri Dec 18 07:18:18 UTC 2026
Fri Dec 18 07:18:23 UTC 2026
Fri Dec 18 07:18:28 UTC 2026
...
```

**Файл на ноде:**

```bash
docker exec -it homework-control-plane cat /tmp/k8s-data-sc/message.txt
```

Файл пишется в директорию `/tmp/k8s-data-sc`, указанную в PV.

---

## Финальное состояние кластера

```bash
kubectl get pv,pvc,sc
kubectl get pods
```
![](https://github.com/user-attachments/assets/398dfcaf-a807-4753-ac7e-995359c12be4)
![](https://github.com/user-attachments/assets/01102850-2997-4be1-826a-96e05198014e)

Все три задания выполнены: emptyDir для обмена между контейнерами, PV/PVC с hostPath и пояснениями про Retain/Released, StorageClass + PVC.
