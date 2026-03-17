# Kiwi TCMS on Kubernetes

Simple Kubernetes manifests to deploy **Kiwi TCMS** with **MariaDB**, **persistent storage**, and **NodePort HTTPS access**.

> This repository provides a plain-YAML deployment for quickly self-hosting Kiwi TCMS on a Kubernetes cluster.

---

## Features

- Dedicated `kiwi` namespace
- MariaDB deployment with persistent storage
- Kiwi TCMS web deployment
- Persistent volume for database data
- Persistent volume for uploaded files
- NodePort service for external access
- Readiness, liveness, and startup probes
- Easy post-install domain and admin setup

---

## Prerequisites

Before deploying, make sure your cluster has:

- A working Kubernetes cluster
- A storage class for persistent volumes
- A storage backend that supports:
  - `ReadWriteOnce` for MariaDB
  - `ReadWriteMany` for Kiwi uploads
- `kubectl` configured to access the cluster

---


#################### Set domain ##########################

kubectl -n kiwi-direct2 exec -it deploy/kiwi-web -- /Kiwi/manage.py set_domain {domainname}

#################### Create user ##########################

kubectl -n kiwi-direct2 exec -it deploy/kiwi-web -- /Kiwi/manage.py createsuperuser

