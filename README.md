# Kubernetes-Notes
What is Kubernetes?
Kubernetes (K8s) is an open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications. It was originally developed by Google and is now maintained by the Cloud Native Computing Foundation (CNCF).

 It automatically:
   Starts containers
   Stops containers
   Restarts failed containers
   Scales applications
   Balances traffic
   Updates applications without downtime

Example 🏫

Imagine a school.
There are:
    500 students
    20 classrooms
    15 teachers

The principal manages everything.
If one teacher is absent,
The principal immediately sends another teacher.

Students never notice.

Kubernetes works exactly like that.

Why Kubernetes?
Without Kubernetes
  Manual deployment
  Manual scaling
  Manual recovery
  Downtime

With Kubernetes

✅ Auto Healing
✅ Auto Scaling
✅ Load Balancing
✅ Rolling Updates
✅ High Availability

<img width="341" height="485" alt="image" src="https://github.com/user-attachments/assets/8551fabf-00d7-4fdd-ac6e-d3bad6efd261" />

Kubernetes Components
1. Control Plane (Master Node)
The Control Plane manages the entire cluster.
It decides:

Where Pods run
  Which Node gets work
  Restarts failed Pods
  Monitors cluster health

Think of it as the Principal of a school.

Components inside Control Plane
API Server

The front door of Kubernetes.
Everything talks to the API Server.

Example
  kubectl get pods
API Server

**Scheduler**

Imagine 5 classrooms.

One classroom is empty.
Scheduler sends the student there.

Similarly,
Scheduler decides
Which Node should run the Pod.

**Controller Manager**

Suppose 5 Pods should be running.
One crashes.
Controller notices.
Creates another Pod automatically.
Teacher notices one student is absent.
Calls another student.

**etcd**
The database of Kubernetes.

Stores Cluster information
    Configuration
    Secrets
    Nodes
    Pods

Think of it as the school register.

**Worker Node**
Worker Node is where applications actually run.
Think of it as the classroom.
Each Worker Node contains

**Kubelet**

The class teacher.
Receives instructions from Principal.
  Starts Pods.
  Stops Pods.
  Checks Pod health.

Container Runtime

Runs Docker containers.

Examples
  containerd
  CRI-O

Earlier Docker was common.
Today Kubernetes typically uses containerd directly.

**kube-proxy**

Traffic police.
Routes users to the correct Pod.

**What is a Pod?**

A Pod is the smallest unit in Kubernetes.

Usually
One Pod
  ↓
One Container

**Example**
Lunch Box
  ↓
Lunch
Pod
↓
Container
**Real Example**
One Nginx Application
    ↓
One Pod
**Kubernetes Architecture Diagram**

                     Users
                       │
                 kubectl Command
                       │
                       ▼
                 API Server
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
   Scheduler   Controller Manager    etcd
                       │
                       ▼
                Worker Node 1
               ┌───────────────┐
               │ Kubelet       │
               │ kube-proxy    │
               │ Pod           │
               │ Container     │
               └───────────────┘
                       │
                Worker Node 2
               ┌───────────────┐
               │ Kubelet       │
               │ kube-proxy    │
               │ Pod           │
               │ Container     │
               └───────────────┘

**Docker vs Kubernetes**

| Docker                | Kubernetes                    |
| --------------------- | ----------------------------- |
| Creates containers    | Manages containers            |
| Single server         | Multiple servers              |
| Manual scaling        | Auto scaling                  |
| Manual recovery       | Auto healing                  |
| No orchestration      | Full orchestration            |
| Packages applications | Manages application lifecycle |

**Think of it this way:**

Docker builds and runs one car.
Kubernetes manages an entire fleet of cars, ensuring they're running, replacing broken ones, and directing traffic efficiently.

**Complete Workflow**
Developer writes code
        │
        ▼
Dockerfile
        │
        ▼
Docker Image
        │
        ▼
Docker Container
        │
        ▼
Push Image to Registry
        │
        ▼
Kubernetes Cluster
        │
        ▼
Control Plane
        │
        ▼
Worker Nodes
        │
        ▼
Pods
        │
        ▼
Users access the application

**Interview Answer**
Kubernetes is an open-source container orchestration platform used to deploy, manage, scale, and monitor containerized applications. Its architecture consists of a Control Plane and Worker Nodes. The Control Plane includes the API Server, Scheduler, Controller Manager, and etcd, which manage the cluster. Worker Nodes run the application Pods using components like Kubelet, kube-proxy, and a container runtime such as containerd. In production, Kubernetes provides auto-healing, auto-scaling, load balancing, rolling updates, and high availability. For example, in an e-commerce application, if one server fails during a sale, Kubernetes automatically starts replacement Pods on healthy nodes and continues serving users without downtime

**Easy Memory Trick**
Docker = Packs the application 📦
      ↓
Container = Runs the application 🚀
       ↓
Kubernetes = Manages thousands of containers 👑
       ↓
Pod = Smallest deployable unit 📦
      ↓
Node = Server 🖥️
      ↓
Control Plane = Brain 🧠
      ↓
Worker Node = Hands 💪
