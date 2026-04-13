# Kafka Docker Setup

This repository contains a Docker Compose configuration to run Apache Kafka locally.

## Docker Compose File Explained

The `docker-compose.yml` sets up a single Kafka broker with the following configuration:

| Configuration | Value | Description |
|---------------|-------|-------------|
| `image` | `apache/kafka:3.7.0` | Official Apache Kafka image |
| `container_name` | `kafka-moderno` | Custom name for the container |
| `port` | `9092:9092` | Maps host port 9092 to container port 9092 |

### Environment Variables

| Variable | Description |
|----------|-------------|
| `KAFKA_NODE_ID: 1` | Unique identifier for this broker |
| `KAFKA_PROCESS_ROLES: 'broker,controller'` | This node acts as both broker and controller |
| `KAFKA_CONTROLLER_QUORUM_VOTERS: '1@localhost:9093'` | Controller quorum configuration |
| `KAFKA_LISTENERS` | List of listeners and their ports |
| `KAFKA_ADVERTISED_LISTENERS` | Address clients use to connect |
| `KAFKA_CONTROLLER_LISTENER_NAMES` | Name of the controller listener |
| `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP` | Security protocol for each listener |
| `KAFKA_INTER_BROKER_LISTENER_NAME` | Listener name for inter-broker communication |
| `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1` | Replication factor for offsets topic |
| `KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0` | Delay before group rebalancing |
| `KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1` | Min in-sync replicas for transactions |
| `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1` | Replication factor for transaction logs |
| `CLUSTER_ID` | Unique cluster identifier (Base64 encoded) |

## How to Start the Container

```bash
# Start the Kafka container in detached mode
docker compose up -d

# View container logs
docker compose logs -f

# Stop the container
docker compose down
```

## Useful Kafka Commands

### Access Kafka Container

```bash
# Open a shell inside the Kafka container
docker exec -it kafka-moderno bash
```

### Topic Management

```bash
# List all topics
docker exec -it kafka-moderno kafka-topics.sh --bootstrap-server localhost:9092 --list

# Create a new topic
docker exec -it kafka-moderno kafka-topics.sh --bootstrap-server localhost:9092 --create --topic my-topic --partitions 1 --replication-factor 1

# Describe a topic
docker exec -it kafka-moderno kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic my-topic

# Delete a topic
docker exec -it kafka-moderno kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic my-topic
```

### Producer - Send Messages

```bash
# Create a producer (type messages and press Enter to send)
docker exec -it kafka-moderno kafka-console-producer.sh --broker-list localhost:9092 --topic my-topic
```

### Consumer - Read Messages

```bash
# Read messages from the beginning
docker exec -it kafka-moderno kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic my-topic --from-beginning

# Read messages in live mode (continuously)
docker exec -it kafka-moderno kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic my-topic --from-beginning

# Read only latest messages
docker exec -it kafka-moderno kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic my-topic --from-beginning --offset-latest
```

### Consumer Groups

```bash
# List consumer groups
docker exec -it kafka-moderno kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list

# Describe a consumer group
docker exec -it kafka-moderno kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group my-consumer-group --describe
```

### Configuration & Maintenance

```bash
# View broker configuration
docker exec -it kafka-moderno kafka-configs.sh --bootstrap-server localhost:9092 --entity-type brokers --entity-name 1 --describe

# View Kafka logs
docker logs kafka-moderno
```

## Quick Example Workflow

```bash
# 1. Create a topic
docker exec -it kafka-moderno kafka-topics.sh --bootstrap-server localhost:9092 --create --topic test-topic --partitions 1 --replication-factor 1

# 2. List topics to confirm
docker exec -it kafka-moderno kafka-topics.sh --bootstrap-server localhost:9092 --list

# 3. Produce messages (in another terminal, type messages and press Enter)
docker exec -it kafka-moderno kafka-console-producer.sh --broker-list localhost:9092 --topic test-topic

# 4. Consume messages (in another terminal)
docker exec -it kafka-moderno kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test-topic --from-beginning
```