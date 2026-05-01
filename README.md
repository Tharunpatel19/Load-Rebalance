# ⚖️ Load Rebalancing System using Latency-Aware Algorithm

## 📌 Project Overview

This project implements a **load balancing system** that distributes incoming requests across multiple servers efficiently.
It focuses on **latency-aware rebalancing**, ensuring that traffic is routed to the fastest and least-loaded servers.

The system is designed to improve:

* Performance ⚡
* Scalability 📈
* Fault tolerance 🛡️

---

## 🎯 Objectives

* Distribute workload evenly across servers
* Minimize response time using latency-based decisions
* Avoid server overload
* Improve overall system efficiency

---

## 🧠 Key Concepts

* Load Balancing
* Latency-aware scheduling
* Distributed systems
* Real-time performance monitoring

---

## 🏗️ Technologies Used

* **Python** → Load balancing logic
* **Redis** → Store server states and latency
* **Node.js** → Backend services
* **Nginx** → Reverse proxy & load balancer
* **Docker** → Containerization

---

## ⚙️ System Architecture

```id="arc12"
Client Requests
      ↓
 Load Balancer (Algorithm)
      ↓
 ┌───────────────┬───────────────┬───────────────┐
 Server 1       Server 2        Server 3
 (Fast)         (Medium)        (Slow)
```

---

## 🔄 Working Principle

1. Client sends request
2. Load balancer checks:

   * Server latency
   * Current load
3. Chooses best server
4. Routes request
5. Updates server performance in Redis

---

## 📊 Features

* Dynamic load distribution
* Latency-based decision making
* Scalable architecture
* Fault tolerance support
* Real-time monitoring

---

## 📁 Project Structure

```id="struct56"
load-rebalancing/
│── app.js / server.js        # Backend servers
│── rebalance.py             # Load balancing logic
│── redis_config/            # Redis setup
│── nginx.conf               # Load balancer config
│── docker-compose.yml       # Container setup
│── README.md
```

---

## 🚀 How to Run

### 1. Clone the repository

```id="run1"
git clone https://github.com/your-username/load-rebalancing.git
```

### 2. Navigate to project

```id="run2"
cd load-rebalancing
```

### 3. Start services (Docker)

```id="run3"
docker-compose up
```

### 4. Run load balancing script

```id="run4"
python rebalance.py
```

---

## 📈 Applications

* Cloud computing systems
* Microservices architecture
* High-traffic web applications
* Distributed computing environments

---

## ⚠️ Challenges

* Handling dynamic traffic spikes
* Maintaining real-time latency updates
* Avoiding single point of failure

---

## 🔮 Future Enhancements

* AI-based load prediction
* Auto-scaling servers
* Advanced monitoring dashboard
* Kubernetes integration

---

## 👨‍💻 Author

**B.Tharun Ram Patel**

---

## ⭐ Conclusion

This project demonstrates how **latency-aware load balancing** improves system performance and reliability. It provides a practical understanding of distributed systems and real-world cloud infrastructure.
