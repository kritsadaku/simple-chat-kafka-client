# Simple Chat Kafka Client 🦀

Rust-based Kafka client example using **rdkafka** and Docker Compose for local development.

This project demonstrates how to use Kafka with Rust, inspired by the blog post [Using Kafka with Rust](https://www.arroyo.dev/blog/using-kafka-with-rust/) by Arroyo.

## Features

- Kafka producer and consumer clients written in Rust with [rdkafka](https://docs.rs/rdkafka/)
- Docker Compose setup for local development with Kafka, Schema Registry, Connect, Flink, and more
- Example recording rules for monitoring Kafka metrics

## Getting Started

1. **Clone the repository**
2. **Start the services**  
   Navigate to the `server` directory and run:
   ```sh
   docker-compose up
   ```
3. **Build the Rust clients**
   ```sh
   cargo build
   ```
4. **Run the clients**
   ```sh
   cargo run
   ```

## Credits

- This project is based on [Using Kafka with Rust](https://www.arroyo.dev/blog/using-kafka-with-rust/) by Arroyo.
- The `server` setup is based on [Confluent cp-all-in-one](https://github.com/confluentinc/cp-all-in-one/tree/8.0.0-post/cp-all-in-one).

## License

See [LICENSE](LICENSE) for details.