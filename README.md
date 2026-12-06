![Readme Screen Page](./resources/readme_screenpage.png)

# Confluent Kafka Messaging System

A complete Confluent Kafka messaging and monitoring system for local testing. Docker Compose starts the Kafka broker and ZooKeeper, two web interfaces for exploring Kafka, and a monitoring stack with Zabbix and Grafana. The repository includes Python producers for plain text and JSON, including a Studio Ghibli movie dataset.

## What runs in Docker

| Component | Role in the system |
| --- | --- |
| Docker Compose | Starts the services together, gives them a shared network, and exposes the broker and web interfaces on localhost. |
| Confluent Kafka | The `confluentinc/cp-kafka:7.5.0` broker receives records from producers and stores them in topics for consumers. Scripts and IDEs on the host connect to `localhost:9093`. Containers use `kafka:9092`. |
| ZooKeeper | Coordinates this Kafka deployment and maintains broker and topic metadata. |
| Redpanda Console | Connects to the Confluent broker so you can browse messages, partitions, and consumer groups in the browser. |
| AKHQ | Provides a second interface for the same broker, with tools for inspecting records and creating or managing topics. |
| MySQL | Stores Zabbix configuration, collected values, and history in a Docker volume. |
| Python | The example producers use `kafka-python` to send plain text and JSON, including records from the Studio Ghibli movie dataset. |

### Zabbix

<img src="./resources/zabbix-logo.png" alt="Zabbix logo" width="128">

The Zabbix server collects values from the agent and stores them in MySQL. The web interface lets you configure checks and inspect the latest results. The example below uses an agent check to see whether the Kafka listener is reachable from inside Docker. [Zabbix container documentation](https://www.zabbix.com/documentation/7.0/en/manual/installation/containers) · [Logo source](https://commons.wikimedia.org/wiki/File:Zabbix_logo.png)

### Grafana

<img src="./resources/grafana-icon.svg" alt="Grafana logo" width="48">

Grafana queries the Zabbix API through its Zabbix plugin and turns collected values into dashboard panels. For this lab, a time series can show when the Kafka listener was reachable and when it went offline. [Grafana Zabbix plugin](https://grafana.com/docs/plugins/alexanderzobnin-zabbix-app/latest/) · [Logo source](https://github.com/grafana/grafana/blob/v12.3.1/public/img/grafana_icon.svg)

## Run locally

With Docker and Docker Compose installed, run this from the project directory:

```sh
docker compose up -d
```

| Service | Local address | Use |
| --- | --- | --- |
| Confluent Kafka | `localhost:9093` | Connect producers and consumers from the host |
| Redpanda Console | [localhost:8081](http://localhost:8081) | Browse topics, messages, and consumer groups |
| AKHQ | [localhost:8083](http://localhost:8083) | Inspect the same Kafka cluster and manage topics |
| Zabbix | [localhost:8084](http://localhost:8084) | Collect metrics and check service availability |
| Grafana | [localhost:3001](http://localhost:3001) | Explore Zabbix metrics and build dashboards |

ZooKeeper, the Zabbix server and agent, and the MySQL database communicate on the Compose network. On the first run, give Zabbix time to initialize its database and Grafana time to install the Zabbix plugin.

## Publish a message

Once the broker is running, send a test message and open the `demo` topic in Redpanda Console or AKHQ.

```sh
echo 'Hello, Kafka!' | docker compose exec -T kafka kafka-console-producer \
  --bootstrap-server kafka:9092 --topic demo
```

To run the Python examples on the host, install `kafka-python` in a virtual environment. Run the movie example from the `producers/` directory so it can find its dataset. [Python producers](./producers/)

## Monitor Kafka

1. Sign in to Zabbix with the default local credentials `Admin` / `zabbix`. Under **Data collection → Hosts**, open the **Zabbix server** host and set its agent interface to connect by DNS to `zabbix-agent` on port `10050`.
2. On that host, create a **Kafka broker reachable** item of type **Zabbix agent**, with key `net.tcp.service[tcp,kafka,9092]` and value type **Numeric (unsigned)**. In **Monitoring → Latest data**, a value of `1` means the agent can reach the broker. [Zabbix agent item keys](https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/zabbix_agent)
3. Sign in to Grafana with the default local credentials `admin` / `admin`. Enable the installed Zabbix plugin and add a Zabbix data source with URL `http://zabbix-web:8080/api_jsonrpc.php`. Authenticate with your Zabbix credentials, then use **Save & test** to check the connection. Add a panel using the **Kafka broker reachable** item. [Grafana Zabbix data source setup](https://grafana.com/docs/plugins/alexanderzobnin-zabbix-app/latest/configure/)

## Stop the system

Run `docker compose down` to stop the services.
