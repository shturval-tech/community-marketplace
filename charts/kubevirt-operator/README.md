# kubevirt-operator

Оператор устанавливает API KubeVirt и управляет компонентами виртуализации. KubeVirt v1.10.0 поддерживает Kubernetes **1.35–1.37**. Оператор размещается на Linux-узлах с ролью control plane. Узлам для запуска ВМ требуется KVM. Для тестового контура можно включить программную эмуляцию в чарте `kubevirt`.

**Требует** подготовленный namespace `kubevirt`. Задайте те же метки, что и в upstream-манифесте:

```bash
kubectl create namespace kubevirt
kubectl label namespace kubevirt kubevirt.io='' pod-security.kubernetes.io/enforce=privileged
```

**Установка**

```bash
kubectl apply -f deploy/examples/ssc/kubevirt-operator.yaml
```

**Основные параметры** — `global.imageRegistry` и `imagePullSecrets` со списком объектов `{name: <secret>}`. Для закрытого реестра укажите тот же префикс в обоих чартах.

**Манифесты upstream** взяты из [релиза v1.10.0](https://github.com/kubevirt/kubevirt/releases/tag/v1.10.0). SHA-256 исходного `kubevirt-operator.yaml` — `ad36ebf8aab206c538e1746e9ac295cb7ac473489dc27b99a6225a17915e9bf2`. CRD хранится в `crds/` и создаётся Helm при первой установке. При обновлении на релиз с новой схемой обновите CRD из нового пакета через `kubectl apply --server-side` до обновления чарта. Helm сохраняет этот CRD при удалении релиза.
