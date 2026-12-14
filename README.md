# Домашнее задание: Запуск приложений в K8S

Окружение: Kind v0.33.0, Kubernetes v1.37.0, kubectl v1.37.4, Docker Desktop 4.62.0 (macOS, arm64).

## Манифесты

- [Deployment nginx + multitool](manifests/deployment-multitool.yaml)
- [Service nginx-multitool-svc](manifests/service-multitool.yaml)
- [Проверочный Pod multitool-check](manifests/multitool-check-pod.yaml)
- [Deployment с init-контейнером](manifests/deployment-nginx-init.yaml)
- [Service nginx-svc](manifests/service-nginx.yaml)
