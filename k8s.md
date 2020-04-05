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
          image: registry.cloud.okteto.net/deploy-simonsmh/telegram-group-easyauth:stable
          imagePullPolicy: Always
          name: telegram-group-easyauth-config
          volumeMounts:
          - mountPath: /mnt
            name: config-dir
          - mountPath: /mnt/config.yml
            name: config
            subPath: config.yml
          resources: 
            requests:
              cpu: "1"
              memory: "1.5Gi"
            limits:
              cpu: "1"
              memory: "1.5Gi"
        volumes:
        - name: config-dir
          persistentVolumeClaim:
            claimName: config-dir
        - name: config
          configMap:
            name: telegram-group-easyauth-config
- apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: config-dir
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
          image: registry.cloud.okteto.net/deploy-simonsmh/telegram-group-easyauth:stable
          imagePullPolicy: Always
          name: telegram-group-easyauth-mea
          volumeMounts:
          - mountPath: /mnt
            name: config-dir-mea
          - mountPath: /mnt/config.yml
            name: config
            subPath: mea.yml
          resources: 
            requests:
              cpu: "1"
              memory: "1.5Gi"
            limits:
              cpu: "1"
              memory: "1.5Gi"
        volumes:
        - name: config-dir-mea
          persistentVolumeClaim:
            claimName: config-dir
        - name: config
          configMap:
            name: telegram-group-easyauth-config
- apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: config-dir-mea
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