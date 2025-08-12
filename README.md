# Kubernetes Custom Controller in Golang

This project is a simple custom Kubernetes controller built in **Go** using the [controller-runtime](https://github.com/kubernetes-sigs/controller-runtime) library.  
It shows how to extend Kubernetes by creating custom resources and controllers.

---

## Overview

- Defines a **Custom Resource Definition (CRD)** called `CronTab` to represent a basic cron job schedule.
- Watches for any `CronTab` resources in the cluster.
- Runs a **reconcile loop** to handle create, update, and delete events.
- Demonstrates how the controller reacts to desired state changes and keeps the cluster in sync.

---

## ⚙️ Requirements

- **Go 1.16+**
- A working **Kubernetes cluster** (Minikube, Kind, or any other)
- `kubectl` configured to talk to your cluster

---

##  Project structure

- `main.go` – Sets up the manager and starts the controller.
- `api/` – Defines the `CronTab` API types.
- `controllers/` – Contains the reconcile logic.
- `config/` – Includes CRD manifests and sample resources.

---

## ✏️ What I learned

Building this helped me understand:
- How to define and register custom Kubernetes APIs.
- How to write reconciliation logic to manage resources declaratively.
- How `controller-runtime` simplifies client, scheme, and manager setup.

---

##  Notes

This project is a minimal working example — feel free to fork, modify, and expand it.  
You can adapt the logic to manage real workloads, schedule jobs, or automate custom workflows inside Kubernetes.

---

