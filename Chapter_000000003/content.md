# Chapter 3: File Formats: Choosing Your Poison

## Or: How JSON Became Everyone's Problem and Nobody's Solution

**In 2020, the mpv media player discovered that YouTube's API would sometimes return the string "no" instead of null for missing values—but only for Norwegian users. Why? Because "no" is the Norwegian language code, and somewhere deep in Google's stack, a helpful library was "localizing" null values.**

Chapter 2 was about data types—the conceptual lie that a ZIP code is a number. This chapter is about file formats—the *mechanical* lies that determine how data gets stored, moved, and inevitably corrupted.

File formats are the shipping containers of the data world. You can have perfect cargo, but put it in the wrong container and it arrives damaged. Put it in the right container with the wrong manifest and nobody knows what they've got. The best data in the world is worthless if it's stored in a format that lies about its contents.

Plainly, then: what the two sides have to share is something called a "file format", where you agree how values are laid out as bytes on disk or on the wire, so whatever wrote them and whatever reads them see the same boundaries and the same types (in this case, where one value ends and the next begins in a CSV). Turning the objects in a program's memory into those bytes is "serialization"; reading them back is "deserialization". Every format in this chapter makes a different bargain about how much of that agreement gets written down (the *schema*: which fields exist and what type each one is) and how much is left for the reader to guess. Formats that store the schema with the data (Parquet, Avro) are *schema-on-write*; formats that leave it for whoever loads the file to infer (JSON, CSV) are *schema-on-read*, which is a polite name for "the types are whatever pandas decides they are this morning."

## 3.1 JSON: The Accidental Standard That Ate the World

When Douglas Crockford formalized JSON in 2001, he intended to create a "lightweight data-interchange format" based on a subset of JavaScript. He succeeded beyond anyone's wildest dreams, accidentally creating a format that would become the backbone of modern web APIs despite being broken in ways that haunt developers daily.

The irony? JSON was supposed to be the simple alternative to XML. Crockford's design philosophy was to be minimal, portable, textual, and a subset of JavaScript. What we got instead was a format that every programming language interprets slightly differently.

### The Good, The Bad, and The Utterly Bizarre

**The Good:**
- Human-readable: You can debug with your eyeballs
- Widely supported: Every language since 2005 can parse it (badly)
- Flexible: Schema-optional means you can shove anything in there
- Simple syntax: Only six data types to misunderstand

**The Bad:**
- No schema enforcement: Every field is a surprise
- Type ambiguity: Numbers, strings, who's counting?
- Size inefficient: 70% of your payload might be quote marks
- No comments: Hope you didn't want documentation

**The Ugly:**

```json
{
  "price": "5.00",
  "price2": 5.00,
  "price3": "$5.00",
  "price4": null,
  "price5": "NaN",
  "price6": false,
  "price7": "null",
  "price8": "",
  "price9": "false"
}
```

Which of these is the actual price? Trick question—they're ALL prices from real APIs. One system considered `"false"` to mean "price not yet determined." That string `"false"` is truthy in most programming languages, by the way—it counts as true in an `if` statement, because it's a non-empty string.

### The Enterprise Anti-Pattern Hall of Fame

The Norway example in the opener is real, but it's just the tip of the iceberg. Real-world enterprise JSON often looks like this:

```json
{
  "success": true,
  "data": {
    "success": "false",
    "results": {
      "data": [
        {
          "datum": {
            "information": {
              "data": "actual data here finally",
              "metadata": {
                "meta": {
                  "data_about_data": {
                    "is_this_data": "yes"
                  }
                }
              }
            }
          }
        }
      ]
    }
  },
  "status": "SUCCESS",
  "error": null,
  "errors": [],
  "errorMessage": "",
  "hasErrors": false,
  "is_error": "NO",
  "ERROR_CODE": 0,
  "errCode": "SUCCESS"
}
```

Developer: "It's self-documenting!"
Me: "I'm self-immolating."

When you have to live with a payload like this, `pd.json_normalize(payload, record_path=["data", "results", "data"])` walks down to the list and flattens each item into one row with dotted column names (`datum.information.data`), which at least puts the nesting where you can see it.

### The JavaScript Number Disaster

Perhaps JSON's greatest sin is inheriting JavaScript's IEEE 754 floating-point numbers (the standard way computers store decimals, which can only represent whole numbers exactly up to about nine quadrillion):

```javascript
// In JavaScript (JSON's birthplace)
JSON.parse('{"value": 9007199254740993}')  // Returns: 9007199254740992 (off by 1!)

// Why? JavaScript can't represent integers larger than 2^53-1 accurately
Number.MAX_SAFE_INTEGER  // 9007199254740991

// This breaks Twitter IDs, database primary keys, and cryptocurrency values
JSON.parse('{"tweet_id": 1457299976568098817}')  // Returns 1457299976568098816 (off by 1!)

// The "solution" many APIs use
{
  "id": 12345678901234567890,
  "id_str": "12345678901234567890"
}
```

Twitter famously ships both `id` (number) and `id_str` (string) for exactly this reason. Every API that deals with large integers eventually learns this lesson. Python's `json.loads` keeps big integers exact, so the damage is done in JavaScript and in any parser that stores numbers as doubles; you just don't get to choose which parser the next consumer uses.

### The MongoDB Date Apocalypse

MongoDB's extended JSON created multiple competing date formats:

```json
// MongoDB Extended JSON v1
{"$date": "2025-01-01T00:00:00.000Z"}

// MongoDB Extended JSON v2 Canonical
{"$date": {"$numberLong": "1735689600000"}}

// MongoDB Extended JSON v2 Relaxed
{"$date": "2025-01-01T00:00:00.000Z"}

// What actually gets stored sometimes
{"$date": 1735689600000}

// What some drivers return
{"date": "Wed Jan 01 2025 00:00:00 GMT+0000 (UTC)"}
```

Good luck writing a parser that handles all of these. And good luck when someone switches MongoDB versions mid-project. pandas will take either the ISO string or the millisecond count if you tell it which one you have: `pd.to_datetime(s, utc=True)` for the ISO string, `pd.to_datetime(int(ms), unit="ms", utc=True)` for the millisecond value (casting to `int` first if it arrived as a string).

### Surviving JSON in Production

**Always use ISO 8601 dates with timezones** (`datetime.now(timezone.utc).isoformat()` produces one, with `+00:00` where this example has `Z`; both mean UTC):
```json
{"created": "2025-01-15T10:30:00Z"}
```

Not this:
```json
{"created": "01/15/2025"}
{"created": 1736937000}
{"created": "Wednesday, January 15, 2025"}
```

**Use strings for large numbers:**
```json
{
  "id": "12345678901234567890",
  "amount_cents": "100000000000000000"
}
```

**Version your APIs explicitly:**
```json
{
  "api_version": "2025-01-15",
  "data": {}
}
```

**Consider JSON streaming for large datasets** (reading one record at a time instead of loading the whole file; the `ijson` library does this):
```python
import ijson

# Stream parse large JSON files instead of loading into memory
with open('huge.json', 'rb') as f:
    for item in ijson.items(f, 'results.item'):
        process(item)  # Process one item at a time
```

### The Paradox of JSON's Success

JSON succeeded because of those very flaws. Its looseness allows gradual API evolution without breaking clients, human debugging without special tools, universal language support without complex libraries, and flexibility that rigid formats can't match.

As Martin Kleppmann notes in "Designing Data-Intensive Applications," JSON's popularity is evidence that ease of use matters more than efficiency for many applications. The format won because it shipped, not because it was perfect.

## 3.2 Parquet: When You Need Speed and Have Trust Issues

Apache Parquet emerged in 2013 from a collaboration between [Twitter and Cloudera engineers](https://en.wikipedia.org/wiki/Apache_Parquet) who were tired of exactly this problem. Google's Dremel paper inspired the format—the project was originally called "Red Elm," [an anagram of Dremel](https://sympathetic.ink/2024/01/24/Chapter-1-The-birth-of-Parquet.html), because Twitter named everything after birds and birds live in trees. (Engineers.) The format represents what happens when database people get tired of data scientists using CSVs.

The [first-hand account from Julien Le Dem](https://sympathetic.ink/2024/01/24/Chapter-1-The-birth-of-Parquet.html) (Parquet's co-creator) is worth reading if you want more color. He was prototyping on his shuttle ride to work, found an error in one of the Dremel paper's figures, tweeted about it, and that's how he connected with the Cloudera team who were building something similar. Classic open-source origin story.

### The Problem with CSV

CSV has been the cockroach of data formats since RFC 4180 tried to standardize it in 2005 (yes, CSV existed for decades before anyone tried to formally define it). Despite its problems, CSV persists because it's human-readable and universally supported. But the costs are real:

```python
# CSV approach
df = pd.read_csv('huge_file.csv')  # 5 minutes, 10GB RAM
df['number_column'].dtype  # object (aka string, because pandas gave up)
df['date_column'].dtype    # object (pandas: "is this a date? who knows!")
df.memory_usage(deep=True).sum() / 1024**3  # 10.2 GB

# Parquet approach
df = pd.read_parquet('huge_file.parquet')  # 5 seconds, 1GB RAM
df['number_column'].dtype  # int64 (because Parquet remembers)
df['date_column'].dtype    # datetime64[ns] (Parquet kept the metadata!)
df.memory_usage(deep=True).sum() / 1024**3  # 1.1 GB
```

### Why Parquet is 10x+ Better

**Columnar Storage:** You wanted three columns and you read the whole file. Parquet fixes that with something called "columnar storage", where you keep every value of one column together on disk instead of every value of one row the way CSV and JSON do (in this case, all two million prices in one run of bytes, rather than a price wedged between a timestamp and a SKU on every line). Similar values compress better together, and a query reads only the columns it names.

```python
import pandas as pd
import numpy as np

# Create sample data
df = pd.DataFrame({
    'user_id': np.repeat(np.arange(1000000), 10),
    'timestamp': pd.date_range('2025-01-01', periods=10000000, freq='1s'),
    'value': np.random.randn(10000000),
    'category': np.random.choice(['A', 'B', 'C', 'D'], 10000000)
})

# Save as CSV vs Parquet
df.to_csv('data.csv', index=False)     # ~463 MB on disk
df.to_parquet('data.parquet')          # ~151 MB on disk (~3x smaller, even with uncompressible random floats)

# Reading performance (two columns out of four)
pd.read_csv('data.csv', usecols=['user_id', 'value'])         # ~1.0 second
pd.read_parquet('data.parquet', columns=['user_id', 'value']) # ~0.1 second (~10x faster)
```

**Predicate Pushdown:** Parquet files carry metadata about each column chunk, including min and max values, and that lets the reader do something called "predicate pushdown", where you apply the filter (the predicate) before the data leaves disk rather than after it lands in memory (in this case, skipping every chunk whose max date is older than the one you asked for). Most of the file never gets read:

```python
import pyarrow.parquet as pq

# Read only data from February (skips 11 months of data!)
feb_data = pq.read_table(
    'sensors.parquet',
    filters=[
        ('timestamp', '>=', pd.Timestamp('2025-02-01')),
        ('timestamp', '<', pd.Timestamp('2025-03-01'))
    ]
)
# Only reads ~8% of the file from disk
```

### Real-World Performance: What Actually Changed

Uber's analytics infrastructure shows what Parquet delivers in production. Their second-generation platform [moved from JSON to Parquet](https://www.uber.com/blog/uber-big-data-platform/) specifically so that schema and data traveled together, which removed the standing vulnerability to upstream format changes that had plagued the first generation—the same class of failure Chapter 2 spent a whole section on. They also wrote their own Parquet reader for Presto (a distributed SQL query engine), and report that it processes data ["anywhere from 2-10x faster compared to when we used the original open source reader"](https://www.uber.com/blog/presto/). That is the difference between analysts waiting on results and getting them before their coffee cools.

The columnar magic works because reading 3 columns from a 200-column dataset means touching 1.5% of the data instead of all of it. On a query engine that bills by bytes scanned, that ratio is your invoice. Treat the compression multipliers you see quoted around Parquet as advertising—they depend entirely on how repetitive your columns are—and measure your own. Exercise 2 at the end of this chapter takes fifteen minutes and gives you a number that is actually about your data.

### When Parquet Saves Your Ass (and When It Doesn't)

Parquet shines when you're reading specific columns across millions of rows—the classic analytics pattern. Data warehouses, cloud-native workflows, anything where you write once and query endlessly. The compression alone can cut your S3 bill in half.

But Parquet is immutable. You can't append a row; you rewrite the whole file. Streaming pipelines need Avro, a row-oriented format that stores its schema alongside the data and is built for appending one record at a time (in Python, the `fastavro` library writes and reads them with `fastavro.writer(f, schema, records)` and `fastavro.reader(f)`). If your analysts live in Excel, they'll revolt—you can't double-click a Parquet file. And for datasets under 100MB? CSV is fine. Don't overcomplicate things.

### Parquet Optimization Tips

Parquet, like SO MANY projects, has a litany of configuration options. 

Compression choice is a speed-versus-size tradeoff. Snappy decompresses fast but compresses modestly—use it when query latency matters more than storage cost. Zstd at level 9 achieves 30-50% smaller files but takes longer to write and read. For cold storage, which you'll query rarely, zstd wins. For hot analytics tables, snappy keeps your dashboards snappy.

Row group size determines your query's minimum read unit: a row group is the chunk of rows Parquet writes as one block, each carrying its own min/max statistics. The default (usually 64MB or ~1 million rows) works for most analytics, but if your typical query touches only recent data, smaller row groups (50,000 rows) let Parquet skip more aggressively. The tradeoff: smaller groups mean more metadata overhead and less compression efficiency. Tune based on your actual query patterns, not theory.

Sorting before writing is free performance. When you sort by your most-filtered column (usually timestamp), Parquet's min/max statistics become useful—queries for "last 7 days" can skip row groups whose max timestamp is too old without reading them. Unsorted data scatters your target rows across every group, defeating the skip logic entirely.

Partitioning splits one logical dataset into physical subdirectories. A `year=2025/month=01/` structure means queries filtered by time never touch irrelevant months. But partition only on low-cardinality columns (columns with a small set of distinct values, like country or month; Chapter 13 covers cardinality in detail) that you actually filter by. Partitioning by user_id when you have millions of users creates millions of tiny files—the opposite of what you want.

Below shows some of these options and decent defaults, but YOUR MILEAGE MAY VARY!

```python
# 1. Choose the right compression (snappy is fast, zstd is smaller)
df.to_parquet('file.parquet', compression='zstd', compression_level=9)

# 2. Optimize row group size for your queries
df.to_parquet('file.parquet', row_group_size=50000)

# 3. Sort by frequently filtered columns
df_sorted = df.sort_values('timestamp')
df_sorted.to_parquet('sorted.parquet')  # Min/max statistics now enable efficient skipping

# 4. Partition large datasets
df.to_parquet(
    'partitioned_data',
    partition_cols=['year', 'month'],  # Creates year=2025/month=01/ structure
    engine='pyarrow'
)
```

**The short version:**

- **Compression:** Snappy for hot tables where query speed matters; Zstd level 9 for cold storage where size matters
- **Row group size:** Default (64MB/~1M rows) works for most; smaller groups (50K rows) if you're filtering to narrow time ranges
- **Sort before writing:** Order by your most-filtered column (usually timestamp) so min/max statistics actually help
- **Partition wisely:** Only on low-cardinality columns you filter by; never on high-cardinality fields like user_id

## 3.3 Apache Arrow: From Conversion Hell to Zero-Copy Bliss

Before Apache Arrow, the data science world resembled a Tower of Babel where every tool spoke its own language. Pandas had one memory layout, Spark had another, R had a third, Julia had a fourth. Sharing data between tools required expensive serialization and deserialization.

```python
# The old way: A cascade of conversions
data_spark = spark.read.parquet("data.parquet")
data_pandas = data_spark.toPandas()  # 10 minutes of conversion, copies all data
data_numpy = data_pandas.values      # More conversion, another copy
model.train(data_numpy)               # Finally! After multiple copies and transforms
```

Apache Arrow, first released in 2016, fixed this by establishing a standard in-memory columnar format that could be shared across languages and systems without copying or converting.

```python
# The Arrow way: one in-memory format everything already understands
import pyarrow.parquet as pq
table = pq.read_table("data.parquet")
# Polars, DuckDB, and Spark can all consume this table without re-encoding it.
```

The bridge to and from pandas is two calls (with `import pyarrow as pa`): `pa.Table.from_pandas(df)` builds an Arrow table from a DataFrame, and `table.to_pandas()` goes back.

### 3.3.1 The Zero-Copy Revolution

Arrow's most important feature is zero-copy reads. Zero-copy means the consumer reads the bytes where they already sit instead of receiving its own private copy, so handing a ten-gigabyte table to another tool costs nothing but a pointer. When different processes or languages need to access the same data:

- **Memory mapping**: Data can be memory-mapped directly from disk (`pq.read_table("data.parquet", memory_map=True)`), so the operating system pages it in on demand instead of the program reading it all up front
- **Shared memory**: Processes can share the same memory pages without copying
- **Language agnostic**: C++, Python, R, Java, Rust, and Go can all read the same memory layout

This is possible because Arrow defines not just a logical format, but the exact memory layout down to the byte level.

### 3.3.2 Integration with Modern Tools

Today, Arrow has become the de facto standard for analytical workloads:

- **Pandas**: Uses Arrow as an optional backend (`pd.read_parquet(path, dtype_backend="pyarrow")`), offering 2-10x performance improvements
- **Polars**: Built entirely on Arrow from the ground up (`pl.from_arrow(table)` takes an existing Arrow table directly)
- **DuckDB**: Queries Arrow tables directly without conversion (`duckdb.sql("SELECT ... FROM arrow_table")` will read a `pyarrow.Table` sitting in a Python variable of that name)
- **Apache Spark**: Uses Arrow for efficient data exchange with Python
- **Ray**: Uses Arrow for distributed data processing

### 3.3.3 The Performance Impact

You will find a lot of specific multipliers quoted for Arrow, and most of them are benchmark-shaped rather than true. The durable claim is structural, and it does not need a number attached: moving data between two tools that both speak Arrow skips serialization entirely. There is no encode step, no decode step, and no second copy of the data in memory. Whatever your current conversion costs, that is roughly what Arrow removes—which is why the win is largest exactly where it hurts most, on the biggest datasets.

```python
# Task: hand a large dataset from pandas to Spark

# Old way: through a file on disk
df.to_csv("temp.csv")        # serialize every value to text, lose every type
spark.read.csv("temp.csv")   # parse it all back and guess the types again

# New way: through Arrow
spark.conf.set("spark.sql.execution.arrow.pyspark.enabled", "true")
spark_df = spark.createDataFrame(df)   # transferred as Arrow batches, no text round-trip
```

## 3.4 The Format Wars: Lakehouse, Lance, and What's Coming

The industry has spent the last decade learning an expensive lesson: no single data format wins all battles. The winners stopped chasing the perfect format and built systems that work with all of them.

### 3.4.1 Lakehouse Architecture: The Best of Both Worlds

Data warehouses (Snowflake, BigQuery: databases built for analytical queries over curated, typed tables) and data lakes (S3, ADLS: cheap object storage holding raw files of every shape) are merging into "lakehouses" that provide structured queries over unstructured storage. It's a survival response to an architectural contradiction that's been bleeding companies dry for a decade (Chapter 8 compares warehouses, lakes, and lakehouses in depth).

The problem: warehouses give you fast, governed queries but charge by the byte. At scale, bills can hit $120K/month and keep climbing without even breaking a sweat. So companies dump raw data into cheap object storage instead, but then need armies of engineers to make that data queryable, reliable, and not a governance nightmare. Most enterprises ended up running both: a warehouse for the data people actually trusted, a lake for everything else, and a fragile pipeline stitching them together. Double the infrastructure, double the engineering burden, and analysts still couldn't get answers without a three-week ETL request (extract, transform, load: the batch jobs that copy data from one system into another, reshaping it on the way).

Lakehouses collapse this into one layer. Open formats like Iceberg and Hudi add ACID transactions (writes that land completely or not at all, even with other readers and writers in flight), schema enforcement, and time travel (querying the table as it stood at an earlier moment) directly on top of S3-priced storage. You get warehouse semantics at lake economics.

### 3.4.2 What This Looks Like in Practice

Airbnb's warehouse upgrade tells the real story. Moving their event-ingestion framework from Hive-on-Tez to Spark with Iceberg, they report [more than 50% compute resource savings and a 40% reduction in job elapsed time](https://medium.com/airbnb-engineering/upgrading-data-warehouse-infrastructure-at-airbnb-a4e18f09b6d5). Worth being precise about what that measures: it is one workload, and the gain comes from the engine and the table format together, not from Iceberg alone. But the cost savings weren't the headline. Iceberg eliminated their Hive Metastore bottleneck (the central catalog that tracked where every table partition lived, and which every query had to ask), which meant engineers stopped debugging partition overloads at 2am and started building features that actually shipped. Schema changes that used to require costly table rewrites now happen at the metadata level. That's the pattern you see across the industry: the table format migration pays for itself in infrastructure savings, but the real ROI is engineering hours redirected from babysitting pipelines to building product.

### 3.4.3 Lance: An Emerging Format for the AI Era

*Note: Lance is young and still maturing. It's here because the problem it targets is real and getting more common, not because it's a settled choice—verify production-readiness for your own use case before betting on it.*

Lance combines columnar storage (like Parquet) with native vector indexing for AI workloads. The problem it solves is real: every company now holds something called "embeddings", where you have a model turn a text or an image into a long list of numbers arranged so that similar things land near each other (for example, turning "running shoes" and "sneakers" into two lists of numbers that sit close together, far from "toaster"; OpenAI, Cohere, and the rest will sell you them by the million, and Chapter 13 covers embeddings for tabular categories), and storing those vectors in Parquet requires a separate vector database (Pinecone, Weaviate: a store built to find the nearest neighbors of a vector quickly) at significant cost. You end up with your metadata in one system and your embeddings in another, stitched together by application code that drifts over time.

Lance unifies these:

```python
# The problem Lance solves
# Old way: Two systems, double the cost
metadata_df.to_parquet("products.parquet")  # Product info here
vector_db.upsert(embeddings)             # ...and embeddings over there, in a second bill

# New way: One format, one query
import lance
dataset = lance.write_dataset(
    df_with_embeddings,  # Tabular + vectors together
    "products.lance"
)
# Tabular filters and vector similarity against one dataset, in one query
```

Consider Lance if you're building RAG applications (retrieval-augmented generation: look up relevant documents by embedding similarity, then hand them to a language model to answer from), semantic search, or recommendation systems where you need both traditional filtering ("products under $50") and vector similarity ("products similar to this image"). For pure analytics without embeddings, Parquet remains the safer choice.

### The Polyglot Persistence Pattern

Polyglot persistence just means running more than one storage system, each chosen for the access pattern it serves. Different access patterns need different storage (a point lookup fetches one record by its key; an analytics scan reads a few columns across every row):

| Access Pattern | Optimal Storage | Suboptimal | What goes wrong |
|---------------|-----------------|------------|------------------|
| Point Lookup | Redis/DynamoDB | Parquet | Reads a whole row group to return one row |
| Analytics Scan | Parquet/BigQuery | Document store | Touches every field of every document |
| Time Series | InfluxDB/TimescaleDB | Plain Postgres | No time partitioning; the index stops helping |
| Full-Text Search | Elasticsearch | `LIKE '%term%'` | Leading wildcard defeats the index; full scan |
| Stream Processing | Kafka + Flink | Batch ETL | Latency floor is your batch interval, by construction |
| Graph Traversal | Neo4j | Recursive CTEs (SQL queries that call themselves) | Each hop is another join over the whole edge table |

Shopify's architecture shows polyglot persistence in production. Their data platform combines [Apache Kafka](https://shopify.engineering/running-apache-kafka-on-kubernetes-at-shopify) for event streaming—billions of events a day across their clusters—with [Vitess-sharded MySQL](https://shopify.engineering/capturing-every-change-shopify-sharded-monolith) (one logical database split across many servers) for transactional data and Redis for caching. Each technology handles what it's optimized for: Kafka buffers high-volume events without blocking producers, MySQL with Vitess provides ACID transactions with horizontal scaling, and Redis delivers sub-millisecond lookups for session data.

The alternative—forcing MySQL to handle event streaming, caching, and OLAP queries (online analytical processing: the big aggregating reads that scan millions of rows)—would require either vertical scaling to increasingly expensive hardware or accepting degraded performance across all workloads. Polyglot architectures trade operational complexity for the ability to match each data access pattern to purpose-built infrastructure.

## 3.5 Format Selection: A Decision Framework

After all the theory, choosing a format comes down to a few practical trade-offs:

### The Quick Decision Matrix

| Use Case | Format | Why | Watch Out For |
|----------|--------|-----|---------------|
| Config files | JSON/YAML | Human-readable | Humans will mess it up |
| API interchange | JSON | Everything speaks it | Type ambiguity |
| Analytics/ML | Parquet | Fast, compressed, typed | Not human-readable |
| Streaming | Avro | Schema evolution | Learning curve |
| In-memory | Arrow | Zero-copy | Not for cold disk storage |
| Legacy systems | CSV | It just works | It """works""" |
| Please no | XML | Job security | It's not 2001 |

### The Real Questions to Ask

**1. Who needs to read this data?**
- Humans debugging → JSON, CSV
- Other systems → Parquet, Avro, Arrow
- Both → You need two formats (seriously)

**2. How big is the data?**
- Under 100MB → Whatever's convenient
- 100MB—10GB → Parquet with compression
- Over 10GB → Parquet with partitioning
- Over 1TB → Parquet with partitioning AND a data catalog (an index of which datasets exist, where they live, and what schema each carries)

**3. How often does the schema change?**
- Never → Parquet, strict validation
- Occasionally → Avro (built for schema evolution)
- Constantly → JSON blob with validation layer
- Every sprint → You have bigger problems

Schema evolution matters more than most teams realize until it's too late. Your data schema *will* change: new fields get added, old ones deprecated, types get refined. Bare Parquet handles the easy half of this—append a column and readers that don't know about it simply don't read it—and handles the rest badly. Rename a column, change a type, or reorder fields, and behavior depends on which engine is reading and whether it matches by name or by position. Avro was designed for exactly this problem: it stores the writer's schema alongside the data and resolves it against the reader's schema explicitly. This is also precisely the gap that Iceberg and Delta Lake fill on top of Parquet, by tracking column identity in metadata instead of leaving it to the file. If your upstream systems change frequently (and they will), format choice determines whether that's a Tuesday or a two-week migration project.

**4. What's the access pattern?**
- Full scans → Parquet (columnar wins)
- Point lookups → Avro or key-value store
- Time-range queries → Parquet sorted by timestamp
- Real-time → Arrow or streaming format

## Quick Wins: Format Fixes

**1. Validate JSON before parsing:**

```python
import json

def safe_json_load(text):
    try:
        return json.loads(text), None
    except json.JSONDecodeError as e:
        return None, f"Invalid JSON at position {e.pos}: {e.msg}"
```

**2. Convert CSV to Parquet for any analysis work:**
```python
import pandas as pd

# One-time conversion that pays dividends forever
df = pd.read_csv('data.csv')
df.to_parquet('data.parquet', compression='zstd')
# Delete the CSV if you dare
```

**3. Add format detection to your ingestion:**
```python
def detect_and_load(file_path):
    """Load any supported format automatically."""
    with open(file_path, 'rb') as f:
        header = f.read(8)
    
    if header.startswith(b'PAR1'):
        return pd.read_parquet(file_path)
    elif header.startswith(b'PK'):
        return pd.read_excel(file_path)
    elif header.lstrip()[:1] in (b'{', b'['):
        return pd.read_json(file_path)
    else:
        return pd.read_csv(file_path)  # CSV is the fallback
```

## Your Homework

### Exercise 1: The Format Audit (Time: ~30 minutes)

List every file format in your data pipeline. For each one, answer:
1. Why was this format chosen?
2. Is that reason still valid?
3. What would it cost to change it?

I bet at least one format is "because that's how we've always done it."

### Exercise 2: The Compression Test (Time: ~15 minutes)

Take your largest dataset and try different formats:
```python
import pandas as pd
import os

df = pd.read_csv('your_data.csv')

# Test different formats
df.to_csv('test.csv', index=False)
df.to_parquet('test_snappy.parquet', compression='snappy')
df.to_parquet('test_zstd.parquet', compression='zstd')
df.to_parquet('test_gzip.parquet', compression='gzip')

for f in ['test.csv', 'test_snappy.parquet', 'test_zstd.parquet', 'test_gzip.parquet']:
    print(f"{f}: {os.path.getsize(f) / 1024 / 1024:.1f} MB")
```

Save this as `format_test.py` and run it with `uv run --with pandas --with pyarrow python format_test.py` (see Appendix B.0 if you haven't used `uv` yet).

### Exercise 3: The JSON Horror Hunt (Time: ~20 minutes)

Find a JSON API you use regularly. Look for:
- Numbers stored as strings
- Dates in non-ISO format
- Nested redundant wrappers
- Boolean-like strings ("yes", "no", "true", "false")

Document at least three issues. Consider sending the API maintainers a polite note.

## Bridge to Chapter 4

File formats are like plumbing—invisible when they work, catastrophic when they don't. JSON will keep lying to you, CSV will keep losing your types, and Parquet will keep saving your analytics team's sanity.

The format wars aren't going away. New formats will emerge, old formats will persist long past their expiration date, and you'll spend more time than you'd like converting between them. The best you can do is understand the trade-offs and choose deliberately.

Remember that 1:4 ratio from Chapter 1? One hour of model fiddling, four hours on data? Most teams get this backwards, and the cost isn't theoretical. Chapter 4 is where your CFO either cries happy tears or starts asking pointed questions about why you've been doing it wrong. We're finally talking about money: where the hidden costs hide on your cloud bill and your engineers' calendars, and what this work turns out to be worth once somebody finally prices it.

Until then, go check how your data is actually stored. I promise you'll find at least one format decision that makes you question your predecessors' sanity.

---

*P.S. — CSV will outlive us all. Not because it's good, but because it's the cockroach of data formats: nobody loves it, nothing kills it, and it'll still be there in the rubble parsing itself wrong long after the servers go dark. Store your data in something with types. Please.*
