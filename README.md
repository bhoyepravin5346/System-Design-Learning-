# System-Design-Learning-

# System Design Notes

My notes while learning system design. Work in progress.

## Table of Contents

- [DSA Prep](#dsa-prep)
- [Project Workflow (WhatsApp Example)](#project-workflow-whatsapp-example)
- [HLD vs LLD](#hld-vs-lld)
- [Core Concepts](#core-concepts)
- [HLD Building Blocks](#hld-building-blocks)
- [System Design Breakdown](#system-design-breakdown)
- [Problem and Simple Solution](#problem-and-simple-solution)
- [How to Choose a Database](#how-to-choose-a-database)
- [Scalability](#scalability)
- [Testing](#testing)
- [Backup and Archival Strategy](#backup-and-archival-strategy)
- [Tools](#tools)
- [Status](#status)

---

## DSA Prep

- Striver SDE Sheet
- LeetCode: 40 patterns

---

## Project Workflow (WhatsApp Example)

### Customer

- Messages should send fast
- Blue tick, photo and video sharing should be easy

### Architect (The Planner)

| Area | Plan |
|------|------|
| Architecture | Overall plan of the system |
| Load | Handle 2 billion users |
| Stress test | Check server load |
| Safety | End-to-end encryption, backup |
| Aesthetic | Simple green UI |

### Engineer (The Builder)

- Execution
- Coding
- Making it real
- Server rack safety

---

## HLD vs LLD

| | HLD | LLD |
|---|-----|-----|
| Full form | High Level Design | Low Level Design |
| Role | System Architect | Engineer / Developer |
| Focus | Big picture, system design | Code level details |

---

## Core Concepts

| Term | Meaning |
|------|---------|
| Latency | Time taken for one request |
| Throughput | Requests handled per second |
| Availability | System uptime (e.g. 99.9%) |
| Reliability | System works correctly |
| Fault tolerance | System survives failures |

---

## HLD Building Blocks

| Component | What it does |
|-----------|--------------|
| CDN | Caches static content in a nearby data center |
| API Gateway | Single entry point. Handles auth, rate limiting, routing |
| Load Balancer | Distributes traffic across servers |
| Cache | Stores hot data in memory for fast reads |
| Message Queue | Handles async work (Kafka, RabbitMQ) |
| Database | Stores data (SQL or NoSQL) |

**CDN example:**

- Someone in the USA posts a reel
- The CDN caches it in a nearby data center
- Viewers nearby get it fast

**Common load balancer algorithms:**

- Round robin
- Least connections
- IP hash

---

## System Design Breakdown

### HLD (High Level Design): Architecture

1. Technology
2. Frontend and Backend
3. Database (PostgreSQL, CAP theorem)
4. Services (order, payment, gateway)
5. Load Balancer
6. Caching

### LLD (Low Level Design): Coders

1. DB schema
2. Endpoints (APIs)
3. Functionality (developer decides, e.g. error handling)

---

## Problem and Simple Solution

| Tool | Problem | Simple Solution |
|------|---------|-----------------|
| Redis | Product page loads slowly | Show data fast (cache) |
| Elasticsearch | Search is slow | Find data fast |
| Queue | Too much work on orders | Put tasks in a line |
| Load Balancer | Too much traffic | Spread the crowd |

---

## How to Choose a Database

Use the CAP theorem.

| Property | Meaning |
|----------|---------|
| Consistency | Every read gets the latest data |
| Availability | Every request gets a response |
| Partition Tolerance | System works even if the network splits |

**Note:** Network partitions will happen, so in practice you choose between C and A.

| Type | Choice | Example |
|------|--------|---------|
| CP | Consistency over availability | MongoDB, HBase |
| AP | Availability over consistency | Cassandra, DynamoDB |

**SQL vs NoSQL:**

| | SQL | NoSQL |
|---|-----|-------|
| Schema | Fixed | Flexible |
| Best for | Transactions, relations | Scale, fast writes |
| Example | PostgreSQL, MySQL | MongoDB, Cassandra |

---

## Scalability

| Type | Meaning |
|------|---------|
| Vertical scaling | Make one server bigger |
| Horizontal scaling | Add more servers |

**Do not scale blindly.** Measure first, then scale.

**Related ideas to learn:**

- Replication (copies of data)
- Sharding (split data across DBs)
- Caching

---

## Testing

| Type | Goal | Tools |
|------|------|-------|
| Load testing | Check behavior under expected traffic | k6, Autocannon |
| Stress testing | Find the breaking point | k6 |
| Security testing | Find vulnerabilities | OWASP ZAP |

---

## Backup and Archival Strategy

| Area | Plan |
|------|------|
| DB backup | Regular automated backups |
| Static assets backup | Back up images, videos, files |
| Archival | Move old data to cheap storage |

**Good to know:**

- 3-2-1 rule: 3 copies, 2 different media, 1 offsite
- RPO: how much data loss is acceptable
- RTO: how fast you must recover
- Test your restores

---

## Tools

- [Miro](https://miro.com) for diagrams
- k6, Autocannon for load testing
- pgAdmin for managing PostgreSQL

---

## Status

- [x] Basics and workflow
- [ ] Caching deep dive
- [ ] Replication and sharding
- [ ] Case studies (URL shortener, chat app, rate limiter)
