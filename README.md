# Домашнее задание к занятию «Микросервисы: принципы»


## Обязательные задания

### Задание 1

## Сравнительная таблица API Gateway

| Решение              | Маршрутизация на основе конфигурации | Проверка аутентификации | Терминация HTTPS | Лицензия     | Kubernetes-native |
|----------------------|-------------------------------------|--------------------------|------------------|--------------|-------------------|
| Kong                | Да (paths, hosts, headers)         | Да (JWT, OAuth, API Key)| Да              | Apache 2.0  | Да               |
| Spring Cloud Gateway| Да (routes, predicates)            | Да (фильтры, JWT)       | Да              | Apache 2.0  | Да (Spring Boot) |
| Traefik             | Да (rules, middleware)             | Да (OAuth, JWT, mTLS)   | Да              | MIT         | Да               |
| Envoy Proxy         | Да (HTTPRoute)                     | Да (plugins/filters)    | Да              | Apache 2.0  | Да               |
| Yandex Cloud API GW | Да (OpenAPI spec)                  | Да (JWT, Functions)     | Да              | Managed     | Нет              |

**Источники**: Официальная документация Kong, Spring Cloud Gateway, Traefik, Envoy Proxy, Yandex Cloud API Gateway (2025-2026).

## Рекомендация: Kong

Kong полностью покрывает требования: гибкая маршрутизация через YAML/JSON, плагины для JWT/OAuth/Basic Auth, HTTPS-терминация с SNI.

**Обоснование**:
- Высокая производительность (Nginx/OpenResty).
- 100+ плагинов, K8s Ingress Controller, Prometheus/Grafana.
- Open-source, без vendor-lock.
- Легче Spring (без Java), проще Envoy для старта.

**Для развертывания**: 

- Docker/Kubernetes с  kong:latest , конфиг через declarative YAML.




## Задание 2

## Сравнительная таблица брокеров сообщений

| Брокер       | Кластеризация | Хранение на диске | Высокая скорость | Форматы сообщений | ACL/Разделение прав | Простота эксплуатации |
|--------------|---------------|-------------------|------------------|-------------------|---------------------|----------------------|
| **Kafka**   | Да (ZooKeeper/KRaft) | Да | Да (1M+ msg/sec) | JSON/Avro/Protobuf | Да | Средняя (JVM) |
| **RabbitMQ**| Да (Mirrored queues) | Да | Нет (~50K msg/sec) | JSON/AMQP | Да | Да |
| **Redis**   | Да (Sentinel/Cluster) | Нет | Да (100K+ ops/sec) | JSON/strings | Да | Да |
| **NATS**    | Да (Leaf nodes) | Нет | Да (10M+ msg/sec) | JSON/Proto | Нет | Да |
| **Pulsar**  | Да (BookKeeper) | Да | Да (1M+ msg/sec) | JSON/Avro | Да | Нет |

**Источники**: Официальная документация Kafka, RabbitMQ, Redis, NATS, Pulsar (2026).

## Рекомендация: Kafka

**Apache Kafka** — оптимальный выбор для наших требований.

### Обоснование выбора

| Требование | Почему Kafka |
|------------|--------------|
| **Кластеризация** | KRaft (ZooKeeper-free), multi-DC replication |
| **Хранение на диске** | Segmented logs, replayable, durable |
| **Скорость** | 1M+ msg/sec, horizontal scaling |
| **Форматы** | Avro/Protobuf + Schema Registry |
| **ACL** | Fine-grained RBAC, topic-level |
| **Эксплуатация** | Kubernetes Operator, Terraform |

Kafka = золотой стандарт для production, Netflix, Uber, LinkedIn используют это решение.



