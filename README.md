![Readme Screen Page](./resources/readme_screenpage.png)

# Confluent Kafka Messaging System

A simple Docker Compose lab with Confluent Kafka, ZooKeeper, and Redpanda Console. You can start the broker, publish messages, and browse topics in a web interface. The repository includes Python producers for plain text and JSON, including a Studio Ghibli movie dataset.

**Strength.** The `confluentinc/cp-kafka:7.5.0` broker has two listeners. Scripts and IDEs on the host connect to `localhost:9093`, while services on the Docker network connect to `kafka:9092`. This setup makes it easy to test local producers against the Confluent distribution.

## Run locally

With Docker and Docker Compose installed, run this from the project directory:

```sh
docker compose up -d
```

Use Redpanda Console to browse topics and messages. [Open Redpanda Console](http://localhost:8081)

## Publish a message

Once the broker is running, send a test message and open the `demo` topic in the console.

```sh
echo 'Hello, Kafka!' | docker compose exec -T kafka kafka-console-producer \
  --bootstrap-server kafka:9092 --topic demo
```

To run the Python examples on the host, install `kafka-python` in a virtual environment. Run the movie example from the `producers/` directory so it can find its dataset. [Python producers](./producers/)

Run `docker compose down` to stop the services.

## Which project to use

Use this project to try the Confluent image and run producers from your host. The Bitnami project combines Apache Kafka in KRaft mode with Zabbix and Grafana so you can practice messaging and monitoring in one environment.
