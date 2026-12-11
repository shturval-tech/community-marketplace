# kubevirt

Запускает компоненты KubeVirt, которые управляют виртуальными машинами Kubernetes.

**Требует** SSC `kubevirt-operator` той же версии KubeVirt в том же namespace.

**Установка**

```bash
kubectl apply -f deploy/examples/ssc/kubevirt.yaml
kubectl -n kubevirt wait kubevirt/kubevirt --for=condition=Available --timeout=10m
```

**Основные параметры** — `global.imageRegistry` задаёт префикс образов компонентов, `spec.imagePullSecrets` задаёт секреты доступа к реестру. `spec.infra.nodePlacement` и `spec.workloads.nodePlacement` управляют размещением компонентов и ВМ. `spec.configuration.developerConfiguration.useEmulation` позволяет проверить установку без KVM.

**Проверка ВМ**

```bash
kubectl apply -n kubevirt -f deploy/examples/kubevirt/vm.yaml
kubectl -n kubevirt wait vm/kubevirt-smoke --for=condition=Ready --timeout=5m
```

В примере используется временный контейнерный диск Alpine. Для закрытого контура укажите в примере префикс своего реестра. Диск Alpine входит в список зеркал бандла. Для импорта дисков в PVC можно установить отдельный [Containerized Data Importer](https://kubevirt.io/user-guide/storage/containerized_data_importer/).

**Upstream** — [руководство по установке KubeVirt](https://kubevirt.io/user-guide/cluster_admin/installation/).
