# 🚀 AI Voice Agent Deployment on AWS EKS with Kubernetes HPA

This project documents the complete journey of deploying and autoscaling an AI Voice Agent using Kubernetes on AWS EKS with Horizontal Pod Autoscaler (HPA).

The goal was not just deployment — but building a production-ready scalable architecture capable of handling voice workloads efficiently.

---

# 📌 Problem Statement

Initially, the voice agent was deployed on an EC2 instance.

While the deployment worked, autoscaling became a major concern.

Traditional EC2 Auto Scaling was not ideal because:

* EC2 instance warm-up time takes around 5–10 minutes
* Voice agents require near real-time scaling
* Delayed scaling creates poor user experience
* Active calls can get interrupted if scaling is not handled carefully

For voice workloads:

* Slow scale-up = delayed responses
* Aggressive scale-down = dropped sessions

To solve this, the architecture was migrated to Kubernetes using AWS EKS and HPA.

---

# 🏗️ Architecture

```text
Client Request
      ↓
AWS Load Balancer
      ↓
Kubernetes Service
      ↓
Voice Agent Pods
      ↓
Horizontal Pod Autoscaler (HPA)
```

---

# ⚙️ Technologies Used

* AWS EKS
* Kubernetes
* Docker
* AWS ECR
* AWS CodeBuild
* Horizontal Pod Autoscaler (HPA)
* Metrics Server
* AWS LoadBalancer
* LiveKit Voice Agents

---

# 📦 Step 1 — Dockerizing the Voice Agent

The voice agent application was containerized using Docker.

## Challenges Faced

The project had extremely heavy dependencies.

Issues encountered:

* Local system builds getting killed
* EC2 instance builds also failing
* Memory/resource limitations during image builds

---

# 🔨 Step 2 — Using AWS CodeBuild

To solve the build issues, AWS CodeBuild was introduced.

This allowed:

* Cloud-based image building
* Better memory allocation
* Stable Docker builds

## Problems Faced

* IAM Role permission errors
* Build failures
* ECR authentication issues
* Multiple broken image versions

Around 15 image versions were pushed before achieving a stable deployment.

---

# 📂 Step 3 — Push Docker Image to AWS ECR

The Docker image was pushed to Amazon ECR.

Example image:

```bash
135042149470.dkr.ecr.us-east-1.amazonaws.com/agent1-image:livekit-fixed-v1
```

---

# ☸️ Step 4 — Create AWS EKS Cluster

An EKS cluster with 2 worker nodes was created.

## Verify Cluster

```bash
kubectl get nodes
```

Example output:

```bash
NAME                            STATUS   ROLES    AGE   VERSION
ip-192-168-27-23.ec2.internal   Ready    <none>   45h   v1.34.7-eks
ip-192-168-63-90.ec2.internal   Ready    <none>   45h   v1.34.7-eks
```

---

# 🚀 Step 5 — Deploy Application to Kubernetes

The voice agent deployment was created using Kubernetes Deployment YAML.

Key components:

* Deployment
* Replica management
* Container image
* Environment variables
* Resource limits

---

# 🧠 Step 6 — Add CPU & Memory Requests/Limits

Resource requests are mandatory for HPA to work properly.

## Configured Resources

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "512Mi"

  limits:
    cpu: "500m"
    memory: "1Gi"
```

## Why This Matters

HPA calculates scaling using CPU utilization based on requested CPU values.

Example:

* Requested CPU = 100m
* Current CPU = 70m
* Utilization = 70%

---

# 📊 Step 7 — Install Metrics Server

Metrics Server provides CPU and memory metrics to Kubernetes.

Without Metrics Server:

* HPA cannot monitor resource usage
* Autoscaling does not function

## Verify Metrics

```bash
kubectl top nodes
kubectl top pods
```

---

# ⚡ Step 8 — Configure Horizontal Pod Autoscaler (HPA)

HPA was configured to:

* Scale based on CPU usage
* Maintain minimum replicas
* Scale up during traffic spikes

## HPA Configuration

```bash
kubectl autoscale deployment voice-agent \
  --cpu-percent=70 \
  --min=1 \
  --max=5
```

---

# 🎯 HPA Scaling Logic

## Minimum Replicas

```text
1
```

## Maximum Replicas

```text
5
```

## CPU Threshold

```text
70%
```

If CPU usage exceeds 70%, Kubernetes automatically creates more pods.

---

# 🧠 Step 9 — Production-Grade HPA Tuning

Default HPA behavior is not ideal for voice agents.

Voice sessions are long-running and sensitive to interruptions.

## Final HPA Behavior

```yaml
behavior:
  scaleUp:
    stabilizationWindowSeconds: 0
    policies:
    - type: Percent
      value: 100
      periodSeconds: 15

  scaleDown:
    stabilizationWindowSeconds: 300
    policies:
    - type: Percent
      value: 20
      periodSeconds: 60
```

---

# 🚀 Why This Scaling Strategy?

## Fast Scale UP (15 seconds)

New calls should not wait.

Benefits:

* Better responsiveness
* Reduced latency
* Handles traffic spikes immediately

---

## Slow Scale DOWN (5 minutes)

Active calls should complete gracefully.

Benefits:

* Prevents dropped sessions
* Avoids killing active voice workloads
* Better user experience

This asymmetric scaling strategy is extremely important for voice applications.

---

# 🌐 Step 10 — Expose Application Using AWS LoadBalancer

The deployment was exposed using a Kubernetes LoadBalancer Service.

## Command Used

```bash
kubectl expose deployment voice-agent \
  --type=LoadBalancer \
  --name=voice-agent-service \
  --port=80 \
  --target-port=8081
```

---

# ⚠️ Important Issue Faced

Initially, the application was unreachable.

Root cause:

* Kubernetes Service forwarded traffic to port 8080
* Actual application was listening on port 8081

Logs helped identify the issue:

```text
HTTP server listening on :8081
```

After fixing `targetPort`, the application became accessible successfully.

---

# 🌍 Final Public Endpoint

Example AWS LoadBalancer endpoint:

```text
http://a8af1006ea3d6495182511ab8f4bed3e-535623675.us-east-1.elb.amazonaws.com
```

---

# ✅ Final Outcome

Successfully achieved:

* Kubernetes deployment on AWS EKS
* Production-ready autoscaling
* Public internet exposure
* Voice-workload-aware HPA tuning
* Stable scalable infrastructure

---

# 📈 Key Learnings

This project provided practical experience in:

* Kubernetes architecture
* AWS EKS
* Docker image optimization
* Autoscaling systems
* Infrastructure debugging
* Production deployment workflows
* DevOps troubleshooting under pressure

---

# 🔥 Future Improvements

Possible next improvements:

* HTTPS with Ingress Controller
* Domain mapping
* Monitoring with Prometheus/Grafana
* Custom metrics scaling
* Call-count-based autoscaling
* CI/CD pipeline automation

---

# 📸 Screenshots

Add screenshots here:

## EKS Cluster

![EKS Cluster](images/cluster.png)

---

## HPA Running

![HPA](images/hpa.png)

---

## ECR

![ECR](images/pushing-code-to-ecr.png)

---




## Pods Running

![Podes](images/podes.png)

---

# 👨‍💻 Author
Zahida Parveen 

Built and documented as part of a real-world DevOps + AI Voice Infrastructure learning journey.
