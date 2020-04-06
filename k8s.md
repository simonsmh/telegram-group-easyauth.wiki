config.yml
```
apiVersion: v1
items:
- apiVersion: v1
  kind: Service
  metadata:
    name: telegram-group-easyauth-config
  spec:
    selector:
      dev.okteto.com/container: telegram-group-easyauth-config
    ports:
    - name: telegram-group-easyauth-config
      port: 8080
- apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: telegram-group-easyauth-config
  spec:
    strategy:
      type: Recreate
    selector:
      matchLabels:
        dev.okteto.com/container: telegram-group-easyauth-config
    template:
      metadata:
        labels:
          dev.okteto.com/container: telegram-group-easyauth-config
      spec:
        containers:
        - env: 
          - name: CONFIG
            value: config.yml
          image: simonsmh/telegram-group-easyauth:latest
          imagePullPolicy: Always
          name: telegram-group-easyauth-config
          volumeMounts:
          - mountPath: /mnt
            name: telegram-group-easyauth-config-dir
          resources: 
            requests:
              cpu: "1"
              memory: "1.5Gi"
            limits:
              cpu: "1"
              memory: "1.5Gi"
        initContainers:
        - name: config-copy
          image: python:3-slim
          command: ["sh", "-c", "cp -n /config/config.yml /mnt/"]
          volumeMounts:
          - mountPath: /mnt
            name: telegram-group-easyauth-config-dir
          - mountPath: /config/config.yml
            name: config
            subPath: config.yml
        volumes:
        - name: telegram-group-easyauth-config-dir
          persistentVolumeClaim:
            claimName: telegram-group-easyauth-config-dir
        - name: config
          configMap:
            name: telegram-group-easyauth-config
- apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: telegram-group-easyauth-config-dir
  spec:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 1Gi
kind: List
metadata:
  resourceVersion: ""
  selfLink: ""
```
mea.yml
```
apiVersion: v1
items:
- apiVersion: v1
  kind: Service
  metadata:
    name: telegram-group-easyauth-mea
  spec:
    selector:
      dev.okteto.com/container: telegram-group-easyauth-mea
    ports:
    - name: telegram-group-easyauth-mea
      port: 8080
- apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: telegram-group-easyauth-mea
  spec:
    strategy:
      type: Recreate
    selector:
      matchLabels:
        dev.okteto.com/container: telegram-group-easyauth-mea
    template:
      metadata:
        labels:
          dev.okteto.com/container: telegram-group-easyauth-mea
      spec:
        containers:
        - env: 
          - name: CONFIG
            value: config.yml
          image: simonsmh/telegram-group-easyauth:latest
          imagePullPolicy: Always
          name: telegram-group-easyauth-mea
          volumeMounts:
          - mountPath: /mnt
            name: telegram-group-easyauth-mea-dir
          resources: 
            requests:
              cpu: "1"
              memory: "1.5Gi"
            limits:
              cpu: "1"
              memory: "1.5Gi"
        initContainers:
        - name: config-copy
          image: python:3-slim
          command: ["sh", "-c", "cp -n /config/config.yml /mnt/"]
          volumeMounts:
          - mountPath: /mnt
            name: telegram-group-easyauth-mea-dir
          - mountPath: /config/config.yml
            name: config
            subPath: mea.yml
        volumes:
        - name: telegram-group-easyauth-mea-dir
          persistentVolumeClaim:
            claimName: telegram-group-easyauth-mea-dir
        - name: config
          configMap:
            name: telegram-group-easyauth-config
- apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: telegram-group-easyauth-mea-dir
  spec:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 1Gi
kind: List
metadata:
  resourceVersion: ""
  selfLink: ""
```