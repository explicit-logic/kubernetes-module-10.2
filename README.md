# Deploy Mosquitto message broker with ConfigMap and Secret Volume Types

***Technologies used:*** Kubernetes, Docker, Mosquitto

***Project Description:***

- Define configuration and passwords for Mosquitto message broker with ConfigMap and Secret Volume types

---

## Part 1: Deploy Mosquitto without volumes

This section demonstrates the default Mosquitto configuration before attaching any volumes.

**1. Deploy Mosquitto**

```sh
kubectl apply -f mosquitto-without-volumes.yaml
```

**2. Exec into the container**

First, get the pod name:
```sh
kubectl get pods
```

Then open a shell (replace the pod name with your actual pod name):
```sh
kubectl exec -it mosquitto-8bbb9c957-dkrnj -- /bin/sh
```

**3. Inspect the default config file**

Once inside the container, you can view the default Mosquitto configuration:

![Default mosquitto.conf](./images/mosquitto-conf.png)

**4. Clean up**

```sh
kubectl delete -f mosquitto-without-volumes.yaml
```

---

## Part 2: Deploy Mosquitto with ConfigMap and Secret Volumes

**1. Create the ConfigMap from `mosquitto.conf`**

```sh
kubectl apply -f config-file.yaml
```

**2. Create the secret from `secret.file`**

```sh
kubectl apply -f secret-file.yaml
```

**3. Add volume definitions to the Deployment**

In [mosquitto.yaml](./mosquitto.yaml), add the following under `spec.template.spec`:

```yaml
volumes:
  - name: mosquitto-config
    configMap:
      name: mosquitto-config-file
  - name: mosquitto-secret
    secret:
      secretName: mosquitto-secret-file
```

**4. Mount the volumes into the container**

In [mosquitto.yaml](./mosquitto.yaml), add the following under `spec.template.spec.containers[*]`:

```yaml
volumeMounts:
  - name: mosquitto-config
    mountPath: /mosquitto/config
    readOnly: true
  - name: mosquitto-secret
    mountPath: /mosquitto/secret
    readOnly: true
```

**5. Apply the updated Deployment**

```sh
kubectl apply -f mosquitto.yaml
```

### Result

The config and secret files are now mounted into the container at the specified paths:

![Mounted config files](./images/mounted-config.png)

![Demo](./images/demo.gif)

---
Reference: https://www.techworld-with-nana.com/devops-bootcamp
