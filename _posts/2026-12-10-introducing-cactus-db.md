---
layout: post
title: Introducing CactusDB, the property graph database
description: An article introducting CactusDB, the property graph database built on sparse matrices
comments: true
tags:
  - Rust
  - graphblas
  - cypher
  - neo4j
excerpt_separator: <!--more-->
---
I am happy to introduce [CactusDB](https://chiedo-labs.github.io/CactusDB/), an _experimental_ Rust-based property graph database built around [SuiteSparse:GraphBLAS](https://github.com/DrTimothyAldenDavis/GraphBLAS), with an openCypher-oriented query engine, Bolt connectivity, snapshot transactions and a cost-based query optimizer. It is now available as an early alpha for evaluation and community feedback. 

For the last six months, I have immersed myself in the world of databases, from CMU's [Database Systems](https://15445.courses.cs.cmu.edu/fall2024/) course, through Kleppmann's _Designing Data-Intensive Applications_ and Petrov's _Database Internals_.
<!--more-->

After my initial exploration of the database systems landscape, I decided to put into practice what I had learnt. And that's how CactusDB has come to be.

Apart from putting into practice the knowledge gained over the last several months, I also had two other simple goals for the project:

- I am interested in researching more about property-based graph databases, particularly the application of [Linear Algebra](https://en.wikipedia.org/wiki/Linear_algebra) techniques in the analysis of graph algorithms (see [GraphBLAS](https://graphblas.org/) and [adjacency matrices](https://en.wikipedia.org/wiki/Adjacency_matrix)).
- I wanted a database project (Rust-based, of course) that I could keep hacking on as I deepen my understanding of graph databases.

If the project ever finds a greater appeal beyond my initial goals, that will be a side effect (not an intended aim). I should also mention that this project was greatly inspired by [FalkorDB](https://github.com/FalkorDB/FalkorDB).

> **Full disclosure**: I used Claude heavily, both as a thought/research partner and for code generation (especially for tests and docs). It would have taken me much much longer to work on such a project without the help of AI. As for any shortcomings, perhaps poor design/architectural decisions, those are squarely on me, not the AI.

## Project highlights

Here are some of the high-level features of CactusDB:

- Clients connect with the [Bolt](https://neo4j.com/docs/bolt/current/bolt/) protocol (so existing [Neo4j drivers](https://neo4j.com/docs/bolt/current/neo4j-drivers/) work)
- Compatible with the [OpenCypher](https://opencypher.org/) query language specification
- The graph engine currently passes **3775/3897** TCK scenarios (**96.9%**)

## Getting started with CactusDB

To quickly try out CactusDB, launch an instance of the development server using docker (no password required):

```bash
docker run --rm -p 7687:7687 cactuzdb/cactusdb:dev
```

### Run a Python example

Install the [Neo4j Bolt driver](https://neo4j.com/docs/api/python-driver/current/) for Python:

```bash
pip install neo4j
```

Then the code (note: this is the same [example](https://neo4j.com/docs/api/python-driver/current/#quick-example) from the Python driver's docs):

```python
from neo4j import GraphDatabase, RoutingControl


URI = "bolt://localhost:7687"  # or "neo4j://localhost:7687"


def add_friend(driver, name, friend_name):
    driver.execute_query(
        "MERGE (a:Person {name: $name}) "
        "MERGE (friend:Person {name: $friend_name}) "
        "MERGE (a)-[:KNOWS]->(friend)",
        name=name, friend_name=friend_name, database_="cactusdb",
    )


def print_friends(driver, name):
    records, _, _ = driver.execute_query(
        "MATCH (a:Person)-[:KNOWS]->(friend) WHERE a.name = $name "
        "RETURN friend.name ORDER BY friend.name",
        name=name, database_="cactusdb", routing_=RoutingControl.READ,
    )
    for record in records:
        print(record["friend.name"])


with GraphDatabase.driver(URI) as driver:
    add_friend(driver, "Arthur", "Guinevere")
    add_friend(driver, "Arthur", "Lancelot")
    add_friend(driver, "Arthur", "Merlin")
    print_friends(driver, "Arthur")
```

When you run the example code above you get the following (assuming you are using `uv`):

```bash
$ uv run main.py
Guinevere
Lancelot
Merlin
```

## Using the production server

Launch an instance of the production server using:

```bash
docker run --rm -p 7687:7687 cactuzdb/cactusdb
```

The command above launches the productin server (which requires a password). When you run the server for the first time, it prints an admin password on the console once (see [Running CactusDB in Docker](https://github.com/Chiedo-Labs/CactusDB/blob/main/docs/howto/docker.md) for more details: for example, how to change the password).

The previous Python example code will look like this (note the minor changes):

```python
from neo4j import GraphDatabase, RoutingControl, basic_auth


URI = "bolt+ssc://localhost:7687"
admin_pw = 'yvb3V6m2683Wy5YYtmrmKygL'  # copied from the admin password generated by the server


def add_friend(driver, name, friend_name):
    driver.execute_query(
        "MERGE (a:Person {name: $name}) "
        "MERGE (friend:Person {name: $friend_name}) "
        "MERGE (a)-[:KNOWS]->(friend)",
        name=name, friend_name=friend_name, database_="cactusdb",
    )


def print_friends(driver, name):
    records, _, _ = driver.execute_query(
        "MATCH (a:Person)-[:KNOWS]->(friend) WHERE a.name = $name "
        "RETURN friend.name ORDER BY friend.name",
        name=name, database_="cactusdb", routing_=RoutingControl.READ,
    )
    for record in records:
        print(record["friend.name"])


with GraphDatabase.driver(URI, auth=basic_auth("admin", admin_pw)) as driver:
    add_friend(driver, "Arthur", "Guinevere")
    add_friend(driver, "Arthur", "Lancelot")
    add_friend(driver, "Arthur", "Merlin")
    print_friends(driver, "Arthur")
```

Running this second example will give you the same output as the previous one.

## The Rust client library

To use the official [Rust client library](https://github.com/Chiedo-Labs/cactusdb-rs), first install it using:

```bash
cargo add cactusdb
```

With the CactusDB server running, you can connect to it using this example:

```rust
use cactusdb::Client;

fn main() -> Result<(), cactusdb::Error> {
    let client = Client::connect("cactus://127.0.0.1:7687")?;
    let graph = client.select_graph("social");

    graph
        .query("CREATE (:Person {name: $name, born: $born})")
        .param("name", "Ada")
        .param("born", 1815)
        .run()?;

    for row in graph.ro_query("MATCH (p:Person) RETURN p.name AS name").execute()? {
        let name: String = row?.get("name")?;
        println!("{name}");
    }
    Ok(())
}
```

For more about the Rust client library, check its published [crate](https://crates.io/crates/cactusdb) and [docs](https://docs.rs/cactusdb/0.1.2/cactusdb/).

## More resources

Check out these other resources to learn more about CactusDB:

- [Project landing page](https://chiedo-labs.github.io/CactusDB/)
- [User guide](https://chiedo-labs.github.io/CactusDB/book/)
- [GitHub repository](https://github.com/Chiedo-Labs/CactusDB)

And as always, feedback, comments (and, of course PR contributions) are highly welcome!
