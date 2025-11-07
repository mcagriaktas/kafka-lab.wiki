### Core Kafka Deployments

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_zookeeper** | Traditional Kafka with ZooKeeper coordination | Kafka 3.8.0, ZooKeeper 3.7.2 | ⭐ | Test Deployment |
| **kafka_kraft_3_broker** | Modern KRaft cluster (3 brokers) | Kafka 4.0.0 KRaft | ⭐⭐ | Test Deployment |
| **kafka_kraft_full_deployment** | Enhanced KRaft with monitoring and CI/CD | Kafka 4.0.0, Prometheus, Grafana, KSQLDB, Jenkins, Burrow, Lag Exporter | ⭐⭐⭐ | Test Deployment |

### Security & Authentication

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_split_kraft_with_kerberos_scram** | Enterprise security implementation | Kerberos KDC, SASL_SSL, SCRAM authentication, JKS TLS config | ⭐⭐⭐⭐⭐ | Enterprise Deployment |
| **kafka_split_kraft_with_only_scram** | Enterprise security implementation  | SASL_SSL, SCRAM-only auth, JKS TLS config| ⭐⭐⭐⭐⭐      | Enterprise Deployment |            |
| **kafka_split_kraft_with_sasl_plaintext**     | Lightweight secure KRaft deployment | SASL_PLAINTEXT | ⭐⭐⭐⭐       | Test Deployment |

### Data Integration & CDC

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_debezium** | Change Data Capture pipeline | Debezium 3.1.1, PostgreSQL 16, Prometheus | ⭐⭐⭐ | Real-time data streaming |
| **kafka_connector** | Kafka Connect with external systems | Kafka Connect, Couchbase connector, Kafka KCCTL | ⭐⭐⭐⭐ | Data integration |
| **kafka_schema_registry** | Schema management and evolution | Confluent Schema Registry, Avro examples | ⭐⭐⭐⭐ | Schema governance |

### Stream Processing

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_flink_sql** | Real-time stream processing | Apache Flink 2.0.0, SQL interface, SQL Gateway, Grafana, Prometheus, Lag Exporter | ⭐⭐⭐⭐ | Real-time analytics |

### Monitoring & Observability

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_burrow** | Consumer lag monitoring | LinkedIn Burrow 0.4.0, Grafana dashboards, Prometheus | ⭐⭐⭐ | Consumer monitoring |

### Operations & Management

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_cruise_control_cc_ui** | Automated cluster management | LinkedIn Cruise Control 3.0.3, Web UI | ⭐⭐⭐⭐ | Cluster optimization |
| **kafka_julie_ops** | GitOps for Kafka topology | JulieOps 4.4.1, webhook integration, GitHub Deployment | ⭐⭐⭐⭐ | Infrastructure as Code |
| **kafka_mirror_maker** | Cross-cluster replication | Kafka MirrorMaker 2.0, multi-cluster setup | ⭐⭐⭐ | Disaster recovery |

### Migration & Upgrades

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_migration_zk_to_kraft** | ZooKeeper to KRaft migration | Migration tools, step-by-step process | ⭐⭐⭐⭐ | Production migration |
| **kafka_upgrade** | Version upgrade scenarios | Multiple Kafka versions, migration tools | ⭐⭐⭐ | Version management |

### Performance & Testing

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_jmeter_kloadgen** | Load testing framework | JMeter, KLoadGen plugin, Schema Registry, Grafana, Prometheus | ⭐⭐⭐ | Performance validation |

### Infrastructure as Code

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_terraform_k8s** | Kubernetes deployment | Terraform, K8s manifests, Dockerfile | ⭐⭐⭐⭐ | Cloud-native deployment |
| **kafka_ansible** | Bare-metal automation | Ansible playbooks, SSH key management | ⭐⭐⭐ | Enterprise automation |

### Development Tools

| Folder | Description | Components | Complexity | Use Case |
|--------|-------------|------------|------------|----------|
| **kafka_scripts** | Client examples and utilities | Python/Scala producers/consumers | ⭐ | Development reference |