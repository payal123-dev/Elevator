# 🛗 Elevator System Design

## 📌 Overview

The **Elevator System** is a backend simulation of a real-world lift system, designed to efficiently handle multiple requests across floors while optimizing movement and minimizing wait time.

This project demonstrates strong **Low-Level Design (LLD)** skills, **object-oriented design**, and **system modeling**.

---

## 🚀 Features

* 🏢 Multiple floors support
* 🛗 Single/Multiple elevator handling
* 🔼🔽 Up & Down request management
* 📍 Efficient elevator allocation algorithm(Advanced scheduling algorithms (SCAN, LOOK))
* ⏱️ Request scheduling & processing
* 🔄 Real-time elevator state updates
* 🚫 Invalid request handling

---

## 🧠 Design Highlights

* Object-Oriented Design (OOP)
* Separation of concerns (Controller → Service → Model)
* Scalable architecture for multiple elevators
* Priority-based request handling

---

## 🛠️ Tech Stack

| Category   | Technology              |
| ---------- | ----------------------- |
| Language   | Java 11                 |
| Build Tool | Maven                   |
| Concepts   | OOP, LLD, System Design |

---

## 🔄 System Flow

```text id="ct6o9f"
User Request → Dispatcher
              ↓
       Select Best Elevator
              ↓
       Move Elevator
              ↓
       Update State
              ↓
       Complete Request
```

---

## 🧪 Sample Scenario

* User requests elevator at floor 3 going up
* System assigns nearest available elevator
* Elevator moves to floor 3
* Picks user and moves to destination floor

---

## 📈 Future Enhancements

* 🌐 REST APIs (Spring Boot)
* 🗄️ Database for request logging
* 📱 UI simulation

---

## 💡 Learning Outcomes

* Designing real-time systems
* Handling concurrent requests
* Optimizing resource allocation
* Applying system design principles

---
