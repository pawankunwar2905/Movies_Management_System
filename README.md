# 🎬 Distributed Movies Management System

A robust, command-line based distributed system for managing movie databases across multiple nodes. This project demonstrates core distributed systems concepts like data partitioning, replication, and consistency, all managed through direct SQL commands.

## 🚀 Overview

This system simulates a distributed database environment for a movie management platform. It partitions movie data across multiple independent SQL database instances ("nodes"), allowing for scalable storage and management of film information, genres, actors, and user ratings. The primary interface for all operations is the SQL command line, emphasizing a deep understanding of database mechanics and distributed data principles.

### Key Features
*   **Data Partitioning:** Distributes movie data horizontally across multiple database nodes.
*   **Command-Line Driven:** All operations, from setup to querying, are performed via SQL commands.
*   **Basic Replication:** Implements a simple replication strategy for critical data to ensure fault tolerance.
*   **Federated Querying:** Demonstrates how to execute queries that gather information from multiple distributed nodes.

## 🛠️ Tech Stack

*   **Database:** MySQL / PostgreSQL (Command-Line Interface)
*   **Core Concept:** Distributed Database Systems
*   **Interface:** `mysql` or `psql` Command-Line Client

