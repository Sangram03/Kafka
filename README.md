# Apache Kafka README Commands Guide

## 📌 Start Zookeeper

```bash
bin/zookeeper-server-start.sh config/zookeeper.properties
```

For Windows:

```powershell
.\bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties
```

---

## 📌 Start Kafka Server

```bash
bin/kafka-server-start.sh config/server.properties
```

For Windows:

```powershell
.\bin\windows\kafka-server-start.bat .\config\server.properties
```

---

# 📂 Topic Commands

## ✅ Create Topic

```bash
bin/kafka-topics.sh --create --topic my-topic --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

Windows:

```powershell
.\bin\windows\kafka-topics.bat --create --topic my-topic --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

---

## ✅ List Topics

```bash
bin/kafka-topics.sh --list --bootstrap-server localhost:9092
```

Windows:

```powershell
.\bin\windows\kafka-topics.bat --list --bootstrap-server localhost:9092
```

---

## ✅ Describe Topic

```bash
bin/kafka-topics.sh --describe --topic my-topic --bootstrap-server localhost:9092
```

Windows:

```powershell
.\bin\windows\kafka-topics.bat --describe --topic my-topic --bootstrap-server localhost:9092
```

---

## ✅ Delete Topic

```bash
bin/kafka-topics.sh --delete --topic my-topic --bootstrap-server localhost:9092
```

Windows:

```powershell
.\bin\windows\kafka-topics.bat --delete --topic my-topic --bootstrap-server localhost:9092
```

---

# 📤 Producer Commands

## ✅ Start Producer

```bash
bin/kafka-console-producer.sh --topic my-topic --bootstrap-server localhost:9092
```

Windows:

```powershell
.\bin\windows\kafka-console-producer.bat --topic my-topic --bootstrap-server localhost:9092
```

---

# 📥 Consumer Commands

## ✅ Start Consumer

```bash
bin/kafka-console-consumer.sh --topic my-topic --from-beginning --bootstrap-server localhost:9092
```

Windows:

```powershell
.\bin\windows\kafka-console-consumer.bat --topic my-topic --from-beginning --bootstrap-server localhost:9092
```

---

# ⚙️ Consumer Group Commands

## ✅ List Consumer Groups

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list
```

Windows:

```powershell
.\bin\windows\kafka-consumer-groups.bat --bootstrap-server localhost:9092 --list
```

---

## ✅ Describe Consumer Group

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-group
```

Windows:

```powershell
.\bin\windows\kafka-consumer-groups.bat --bootstrap-server localhost:9092 --describe --group my-group
```

---

# 🛑 Stop Kafka Server

```bash
bin/kafka-server-stop.sh
```

Windows:

```powershell
Ctrl + C
```

---

# 🛑 Stop Zookeeper

```bash
bin/zookeeper-server-stop.sh
```

Windows:

```powershell
Ctrl + C
```

---

# 🚀 Quick Workflow

## 1️⃣ Start Zookeeper

```bash
zookeeper-server-start.sh config/zookeeper.properties
```

## 2️⃣ Start Kafka

```bash
kafka-server-start.sh config/server.properties
```

## 3️⃣ Create Topic

```bash
kafka-topics.sh --create --topic demo --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

## 4️⃣ Run Producer

```bash
kafka-console-producer.sh --topic demo --bootstrap-server localhost:9092
```

## 5️⃣ Run Consumer

```bash
kafka-console-consumer.sh --topic demo --from-beginning --bootstrap-server localhost:9092
```

---

# 📦 Install Kafka

## Download Kafka

[Apache Kafka Official Website](https://kafka.apache.org/?utm_source=chatgpt.com)

## Download Java

[Oracle Java Downloads](https://www.oracle.com/java/technologies/downloads/?utm_source=chatgpt.com)
