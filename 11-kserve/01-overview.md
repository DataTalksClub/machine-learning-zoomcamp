
## 11.1 Overview

<a href="https://www.youtube.com/watch?v=CFWK05dQoGM&list=PL3MmuxUbc_hIhxl5Ji8t4O6lPAOpHaCLR"><img src="images/thumbnail-11-01.jpg"></a>
 




## Notes

# 🚀 KServe: Production ML Model Serving on Kubernetes

> *"Bridging the gap between trained Machine Learning models and scalable, production-ready APIs."*

---

## 🤔 What is KServe?

**KServe** is an open-source platform designed for deploying and serving machine learning (ML) models on **Kubernetes**. It abstracts away complex infrastructure management, making it effortless to expose trained models via standardized prediction APIs.

### 🔄 The Evolution: Manual K8s vs. KServe
* **Previously (Manual Setup):** Deploying models required juggling Docker images, TensorFlow Serving, Kubernetes `Deployments`, `Services`, and manual networking configurations.
* **Now (With KServe):** Provides a **high-level abstraction** layer that automates infrastructure setup, drastically reducing manual overhead.

```text
[ Manual Kubernetes ]  ──►  Docker + TF Serving + Deployments + Services + Ingress (High Effort)
[      KServe       ]  ──►  Single InferenceService YAML Configuration (Automated & Standardized)
```

---

## 🎯 Why Do We Need KServe?

Taking a model from a Jupyter Notebook to a live production environment requires much more than just saving a `.pkl` or `.h5` file. KServe automates and standardizes the critical operational pillars of ML serving:

| Operational Need | How KServe Helps |
| :--- | :--- |
| 🌐 **Deployment & Accessibility** | Packages and deploys models seamlessly onto cluster nodes. |
| 🔌 **API Exposure** | Automatically generates standardized REST/gRPC prediction endpoints. |
| 📨 **Request Handling** | Efficiently routes, batches, and processes incoming inference payloads. |
| 📈 **Dynamic Scaling** | Automatically scales compute resources up or down based on real-time traffic. |
| 🏷️ **Version Management** | Simplifies rolling out updates, A/B testing, and model rollbacks. |
| 🛡️ **High Availability** | Ensures fault tolerance, health checks, and production reliability. |

---

## 🧩 Core KServe Concepts

### 1. 📄 `InferenceService`
A Kubernetes **Custom Resource Definition (CRD)** introduced by KServe. Instead of writing hundreds of lines of boilerplate Kubernetes YAML, you declare *how* your model should be deployed, served, and exposed in a single, clean `InferenceService` manifest.

### 2. ⚙️ Serving Runtime
The engine responsible for loading your trained model into memory, processing incoming inference requests, and returning predictions. KServe supports multiple frameworks out-of-the-box:
* 🧠 **TensorFlow** (`SavedModel`)
* 🔥 **PyTorch** (`TorchServe`)
* 🔬 **Scikit-Learn** (`joblib` / `pickle`)
* ⚡ **ONNX** (`ONNX Runtime`)

### 3. ☁️ Serverless Model Serving
By integrating with **Knative**, KServe enables event-driven, serverless model serving. Compute resources dynamically expand during traffic spikes and shrink during quiet periods.

### 4. 💤 Scale to Zero & ❄️ Cold Starts
* **Scale to Zero:** When an endpoint receives zero traffic for a set period, KServe terminates all active model pods, reducing compute costs to **$0**.
* **Cold Start:** When a new request arrives after scaling to zero, Kubernetes must spin up a new pod and load the model weights into memory. This causes a slight initial latency spike known as a **cold start**.

```text
Traffic:   [Active Requests] ──► [Idle Period] ──► [New Request Arrives]
Pods:         (3 Replicas)   ──►  (0 Replicas) ──►  ❄️ Cold Start ──► (1 Replica)
Cost:             $$$                 $0                   $                 $
```

### 5. 📊 Autoscaling
Automatically adjusts the number of running model-serving replicas based on real-time workload metrics (such as requests per second, concurrency, or GPU/CPU utilization) and configured scaling policies.

### 6. 🐤 Canary Deployment
Safely roll out new model versions by splitting incoming traffic. You can route a small percentage (e.g., `10%`) of live prediction traffic to the **new model** to monitor performance before shifting `100%` of traffic over.

```text
                       ┌──► [ Model v1 (Stable) ] ◄── 90% Traffic
Incoming Traffic ──────┤
                       └──► [ Model v2 (Canary) ] ◄── 10% Traffic
```

### 7. 🕸️ ModelMesh
A specialized distributed serving framework within KServe designed for **high-density model serving**. If you need to serve *thousands* of smaller models simultaneously on limited hardware, ModelMesh intelligently loads and unloads models in memory as needed.

---

## 🤝 KServe & Kubeflow

* **Kubeflow** is an end-to-end MLOps platform on Kubernetes covering the entire ML lifecycle (data prep, training, pipelines, tuning, and serving).
* **Origin Story:** KServe originally started inside the Kubeflow ecosystem under the name **KFServing**.
* **Today:** It has graduated into an independent, standalone open-source project laser-focused on **model inference and serving**, though it still integrates seamlessly with Kubeflow.

---

## 🔄 How KServe Works: End-to-End Workflow

```mermaid
flowchart TD
    A[1. 🧠 Train ML Model<br/>TF, PyTorch, Sklearn] --> B[2. 💾 Save Model Artifacts]
    B --> C[3. ☁️ Upload to Storage<br/>S3, GCS, PVC, Azure]
    C --> D[4. 📄 Apply InferenceService YAML]
    D --> E[5. 🎛️ KServe Orchestrates K8s Resources]
    E --> F[6. ⚙️ Serving Runtime Loads Model]
    G[7. 📱 Client App Sends Request] --> H[8. ⚡ Model Runs Inference & Returns Prediction]
    F --> H
    H -.-> I[9. 📈 Traffic Triggers Autoscaling]
```

1. **Train:** Build and train your model using TensorFlow, PyTorch, Scikit-Learn, etc.
2. **Save:** Export the trained model weights/artifacts.
3. **Store:** Upload artifacts to an accessible storage bucket (e.g., S3, Google Cloud Storage, or a Kubernetes PVC).
4. **Configure:** Define your deployment in a KServe `InferenceService` YAML file.
5. **Orchestrate:** KServe automatically provisions the underlying K8s deployments, services, and networking routes.
6. **Load:** The appropriate **Serving Runtime** spins up and pulls the model from storage.
7. **Request:** Client applications send JSON/gRPC prediction requests to the standardized inference URL.
8. **Predict:** The runtime executes inference and returns the prediction payload.
9. **Scale:** KServe monitors incoming traffic and autoscales replicas up or down (even to zero).

---

## ⚔️ Kubernetes vs. KServe

| Feature / Dimension | ☸️ Standard Kubernetes | 🚀 KServe |
| :--- | :--- | :--- |
| **Core Purpose** | General-purpose container orchestration | Specialized ML model-serving platform |
| **Primary Abstractions** | `Pods`, `Deployments`, `ReplicaSets` | `InferenceService`, `ServingRuntime` |
| **Networking** | Generic `Services` & `Ingress` | Standardized ML inference endpoints (V1/V2 protocols) |
| **Scaling Mechanism** | Basic CPU/Memory HPA scaling | Request-driven autoscaling & **Scale-to-Zero** |
| **ML Awareness** | Agnostic (treats models like any web app) | Native understanding of model formats, runtimes & canary rollouts |

---

## 💡 Key Takeaway

> **KServe does NOT train machine learning models.** 
> 
> Think of **Kubernetes** as the foundational engine room providing compute, networking, and storage, while **KServe** sits on top as the specialized **model-serving layer**—taking your *already-trained* models and making them scalable, reliable, and ready for real-world production traffic.

Add notes from the video (PRs are welcome)


<table>
   <tr>
      <td>⚠️</td>
      <td>
         The notes are written by the community. <br>
         If you see an error here, please create a PR with a fix.
      </td>
   </tr>
</table>


## Navigation

* [Machine Learning Zoomcamp course](../)
* [Session 11: KServe](./)
* Next: [Running KServe locally](02-kserve-local.md)
