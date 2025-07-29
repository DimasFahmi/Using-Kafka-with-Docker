If you want Create MOM with Kafka
you must prepare for kafka clustering that use zookeeper and UI kafka with kafka-ui
volume and mounting already write in docker-compose.yml

1 Kafka with 1 zookeeper and 1 kafka UI
Running zookeeper, before kafka
zookeeper = docker compose -p zookeeper_project -f zookeeper-docker-compose.yml up -d
kafka = docker compose -p kafka_project -f kafka-docker-compose.yml up -d
check volume = docker volume ls
after that access localhost:8080

