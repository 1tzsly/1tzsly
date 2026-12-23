# Soulaymane Bourzime

**Big Data student at CMC Casablanca-Settat (OFPPT), looking for a Junior Data Engineer role.**

I build small, tested data pipelines from end to end: ingestion, streaming, storage, orchestration and KPIs. Each one runs locally with Docker Compose and is checked by CI.

Casablanca, Morocco · [LinkedIn](https://www.linkedin.com/in/soulaymane-bourzime/) · [s.bourzime@gmail.com](mailto:s.bourzime@gmail.com)

## Featured projects

| Project | What it delivers | Architecture |
|---|---|---|
| **Wind farm IoT pipeline** | Turns raw turbine readings into four production KPIs, and keeps the data when ingestion, Redis or MongoDB goes down. Academic project on simulated data. | MQTT → Redis Streams (consumer groups) → MongoDB aggregations → Streamlit. Idempotent writes, optional automatic failover with Redis Sentinel and a MongoDB replica set. |
| **[Used laptop price checker](https://github.com/1tzsly/laptop-deal-checker)** | Tells a buyer in Morocco whether a used gaming laptop ad is fairly priced, and says "not enough data" when it cannot. Prototype. | Saved ads → spec extraction from French, Arabic, Darija and English text → price statistics in Python and PySpark. Airflow loads PostgreSQL. |

The wind farm repository is private.

## Tech stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)

**Data processing and streaming**

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Hadoop](https://img.shields.io/badge/Hadoop-F5C518?style=flat-square&logo=apachehadoop&logoColor=black)
![Redis Streams](https://img.shields.io/badge/Redis_Streams-DC382D?style=flat-square&logo=redis&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)

**Databases**

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**DevOps and orchestration**

![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Learning next**

![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square)
