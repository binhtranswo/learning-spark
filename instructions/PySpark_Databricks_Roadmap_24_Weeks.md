Bệ hạ, nếu mục tiêu là **học lại Spark một cách bài bản, trở thành một Data Engineer thực sự giỏi về Spark và sau đó lấy Databricks Data Engineer Professional**, tôi sẽ điều chỉnh lộ trình đã đề xuất trước đó.

Tôi sẽ dùng giáo trình được xuất bản chính thống làm nền tảng, sử dụng Substack để bổ sung kiến thức chuyên sâu và Databricks Academy để học platform.

Tôi đề xuất dành **5–6 tháng, khoảng 150–200 giờ học và thực hành** cho mục tiêu này.

# 1. Bộ giáo trình tôi khuyên dùng

## 📘 Book 1 — Learning Spark, 2nd Edition

**Cuốn tôi khuyên bệ hạ đọc đầu tiên.**

- Nhà xuất bản: O'Reilly
- Tác giả: Jules Damji, Brooke Wenig, Tathagata Das, Denny Lee
- Xuất bản: 2020
- [Đọc sách trên O'Reilly](https://www.oreilly.com/library/view/learning-spark-2nd/9781492050032/)
- [Source code GitHub](https://github.com/databricks/LearningSparkV2)

Cuốn này phù hợp để xây dựng nền tảng về cách Spark hoạt động.

| Chapter | Nội dung | Mức độ ưu tiên |
|---|---|---|
| 1 | Introduction to Apache Spark | ⭐⭐⭐⭐⭐ |
| 2 | Downloading Spark and Getting Started | ⭐⭐⭐⭐ |
| 3 | DataFrames, Spark SQL, Structured APIs | ⭐⭐⭐⭐⭐ |
| 4 | Spark SQL and DataFrames | ⭐⭐⭐⭐⭐ |
| 5 | Advanced Spark SQL Operations | ⭐⭐⭐⭐⭐ |
| 6 | Spark SQL and Datasets | ⭐⭐⭐ |
| 7 | Optimizing and Tuning Spark Applications | ⭐⭐⭐⭐⭐ |
| 8 | Structured Streaming | ⭐⭐⭐⭐⭐ |
| 9 | Building Reliable Data Lakes with Spark | ⭐⭐⭐⭐ |
| 10–12 | Machine Learning | Để sau |

**Điểm hạn chế:** Sách viết cho thế hệ Spark 3.0, nên các API và cấu hình cần đối chiếu với documentation hiện hành. Giá trị lớn nhất của sách nằm ở kiến thức nền tảng.

---

## 📘 Book 2 — Data Analysis with Python and PySpark

**Cuốn tôi khuyên dùng để luyện khả năng coding.**

- Tác giả: Jonathan Rioux
- Nhà xuất bản: Manning
- Xuất bản: 2022
- [Trang chính thức của Manning](https://www.manning.com/books/data-analysis-with-python-and-pyspark)
- [Đọc thử trên Manning LiveBook](https://livebook.manning.com/book/pyspark-in-action/contents)
- [Source code và dataset GitHub](https://github.com/jonesberg/DataAnalysisWithPythonAndPySpark)

Sách có repository đi kèm, bao gồm source code và script tải dữ liệu.

Các chủ đề đáng học:

- DataFrame manipulation
- Data transformation
- Schema management
- Joining data
- Nested JSON
- Spark SQL
- RDD
- Python UDF
- Window functions
- Performance optimization

Tôi đặc biệt thích cách tổ chức nội dung của cuốn này vì có thể vừa đọc vừa code theo từng bài.

---

## 📘 Book 3 — Spark: The Definitive Guide

**Dùng làm sách tham khảo chuyên sâu.**

- Tác giả: Bill Chambers và Matei Zaharia
- Nhà xuất bản: O'Reilly
- [O'Reilly](https://www.oreilly.com/library/view/spark-the-definitive/9781491912201/)
- [GitHub](https://github.com/databricks/Spark-The-Definitive-Guide)

Matei Zaharia là người khởi tạo Apache Spark.

Tôi sẽ tập trung vào những chương sau:

| Chapter | Nội dung |
|---|---|
| 4 | Structured API Overview |
| 7 | Aggregations |
| 8 | Joins |
| 9 | Data Sources |
| 12 | Resilient Distributed Datasets |
| 15 | How Spark Runs on a Cluster |
| 16 | Developing Spark Applications |
| 17 | Deploying Spark |
| 18 | Monitoring and Debugging |
| 19 | Performance Tuning |

Sách xuất bản từ năm 2018 nên một số hướng dẫn đã cũ. Tôi vẫn đánh giá cao các chương về execution model và kiến trúc.

---

## 📘 Book 4 — High Performance Spark

**Dành cho giai đoạn nâng cao.**

- Tác giả: Holden Karau và Rachel Warren
- [O'Reilly](https://www.oreilly.com/library/view/high-performance-spark/9781491943199/)
- [GitHub](https://github.com/high-performance-spark/high-performance-spark-examples)

Đọc chọn lọc để nghiên cứu:

- Spark performance
- Data serialization
- Memory management
- Join optimization
- Partitioning
- Shuffle optimization

Cuốn này cũng khá cũ và thiên về Scala. Tôi chỉ sử dụng để nghiên cứu nguyên lý, kết hợp với [Spark Performance Tuning Documentation](https://spark.apache.org/docs/latest/sql-performance-tuning.html) để cập nhật các kỹ thuật như AQE.

### Nếu chỉ mua hai cuốn

Tôi chọn:

1. **Learning Spark, 2nd Edition**
2. **Data Analysis with Python and PySpark**

Như vậy đã đủ để bắt đầu một chương trình học nghiêm túc.

# 2. Giáo trình chính thức từ Databricks

Databricks có chương trình đào tạo riêng cho Apache Spark, Spark Optimization, Data Engineer Associate và Professional.

Tôi sẽ học theo thứ tự sau.

| Thứ tự | Course | Mục tiêu |
|---|---|---|
| 1 | Apache Spark Programming with Databricks | Spark programming |
| 2 | Optimizing Apache Spark | Performance engineering |
| 3 | Data Engineer Associate learning path | Databricks fundamentals |
| 4 | Advanced Data Engineering with Databricks | Production engineering |
| 5 | Data Engineer Professional learning path | Certification preparation |

**Link chính thức:**

- [Databricks Data Engineering Courses](https://www.databricks.com/learn/training/data-engineering-courses)
- [Apache Spark Programming with Databricks](https://gds.databricks.com/learn/course/external/view/classroom/134/apache-spark-programming-with-databricks)
- [Advanced Data Engineering with Databricks](https://gds.databricks.com/learn/course/external/view/classroom/971/advanced-data-engineering-with-databricks)
- [Databricks Academy](https://www.databricks.com/learn/training/home)

Các khóa instructor-led có thể yêu cầu trả phí. Bệ hạ nên kiểm tra quyền truy cập self-paced training thông qua tài khoản công ty trước khi mua.

# 3. Professional Learning Roadmap — 24 tuần

Đây là chương trình tôi sẽ thiết kế nếu trực tiếp mentor cho bệ hạ trong 6 tháng.

```mermaid
flowchart TD
    A["Module 1<br/>Distributed Computing"]
    B["Module 2<br/>Spark Architecture"]
    C["Module 3<br/>PySpark Development"]
    D["Module 4<br/>Spark Internals"]
    E["Module 5<br/>Performance Engineering"]
    F["Module 6<br/>Delta Lake & Databricks"]
    G["Module 7<br/>Structured Streaming"]
    H["Module 8<br/>Production Engineering"]
    I["Module 9<br/>Professional Certification"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

## Module 1 — Distributed Computing Fundamentals

**Tuần 1–2**

Tôi nhận thấy nhiều Data Engineer bỏ qua phần này, dẫn đến việc học Spark bằng cách ghi nhớ các best practice mà chưa hiểu nguyên nhân.

### Syllabus

- CPU, Core, Process, Thread
- Concurrency vs Parallelism
- Memory, Disk, Network I/O
- Serialization and Deserialization
- Distributed Computing
- Horizontal vs Vertical Scaling
- Data Locality
- Fault Tolerance
- MapReduce
- JVM fundamentals

### Bài tập

- Viết một chương trình Python đếm từ trong file.
- Chia file thành nhiều phần.
- Xử lý song song bằng multiprocessing.
- Tổng hợp kết quả từ các process.
- Phân tích chi phí truyền dữ liệu giữa các process.

Sau bài này, bệ hạ sẽ có nền tảng tốt hơn để hiểu tại sao Spark cần partition, shuffle và distributed aggregation.

---

## Module 2 — Spark Architecture

**Tuần 3–4**

**Giáo trình:** Learning Spark chương 1–3 và Spark: The Definitive Guide chương 15.

### Syllabus

- Spark Application
- SparkSession
- SparkContext
- Driver
- Executor
- Worker Node
- Cluster Manager
- RDD
- Lineage
- DAG Scheduler
- Task Scheduler
- Job, Stage, Task
- Lazy Evaluation
- Narrow vs Wide Dependencies

### Lab

- Chạy Spark local mode.
- Dựng Spark Standalone Cluster bằng Docker.
- Quan sát Spark UI.
- Thử thay đổi số partition.
- Quan sát quá trình thực thi khi một executor bị dừng.

### Yêu cầu đầu ra

Có khả năng tự vẽ và giải thích toàn bộ quá trình từ lúc submit application đến khi file được ghi xuống storage.

---

## Module 3 — Professional PySpark Development

**Tuần 5–8**

**Giáo trình chính:** Data Analysis with Python and PySpark.

| Tuần | Nội dung |
|---|---|
| 5 | DataFrame API, schemas, data types, read/write |
| 6 | Transformations, aggregations, joins |
| 7 | Window functions, nested data, complex transformations |
| 8 | Modular programming, exception handling, unit testing |

Đặc biệt, tôi muốn bệ hạ học cách tổ chức PySpark code theo chuẩn software engineering.

Ví dụ cấu trúc project:

```text
retail-data-platform/
├── src/
│   ├── ingestion/
│   ├── transformations/
│   ├── quality/
│   ├── schemas/
│   └── utils/
├── tests/
│   ├── unit/
│   └── integration/
├── configs/
├── notebooks/
├── pyproject.toml
└── README.md
```

Tài liệu bổ sung:

- [PySpark Official Documentation](https://spark.apache.org/docs/latest/api/python/)
- [PySpark DataFrame Quickstart](https://spark.apache.org/docs/latest/api/python/getting_started/quickstart_df.html)
- [Testing PySpark Applications](https://spark.apache.org/docs/latest/api/python/getting_started/testing_pyspark.html)

### Project 1 — Retail Batch Processing

Sử dụng business domain bệ hạ đã quen thuộc:

- `VBRK`
- `VBRP`
- `MARA`
- `MAKT`
- `T001W`

Xây dựng:

- `dim_article`
- `dim_site`
- `fact_sales`
- `agg_daily_sales`

Viết unit test cho từng business rule và kiểm tra kết quả bằng SQL độc lập.

---

## Module 4 — Spark Internals

**Tuần 9–10**

Đây là phần phân biệt một người biết viết PySpark với một người hiểu sâu Spark.

### Syllabus

- Catalyst Optimizer
- Unresolved Logical Plan
- Analyzed Logical Plan
- Optimized Logical Plan
- Physical Plan
- Whole-Stage Code Generation
- Tungsten
- Py4J
- Python Worker
- JVM Execution
- Apache Arrow
- Python UDF vs Pandas UDF
- Spark Connect

Ví dụ khi thực thi:

```python
df.filter("amount > 100") \
  .groupBy("store_id") \
  .sum("amount") \
  .explain("extended")
```

Bệ hạ cần hiểu được các bước sau:

```mermaid
flowchart TD
    A[PySpark DataFrame API] --> B[Unresolved Logical Plan]
    B --> C[Analyzer]
    C --> D[Analyzed Logical Plan]
    D --> E[Catalyst Optimizer]
    E --> F[Optimized Logical Plan]
    F --> G[Physical Planning]
    G --> H[Physical Execution Plan]
    H --> I[Distributed Execution]
```

### Tài liệu chuyên sâu

- [The Internals of Apache Spark – Jacek Laskowski](https://books.japila.pl/apache-spark-internals/)
- [The Internals of Spark SQL](https://books.japila.pl/spark-sql-internals/)
- [Vu Trinh – Substack](https://vutr.substack.com/)

Jacek Laskowski là nguồn tôi khuyên dùng khi bệ hạ muốn nghiên cứu một thành phần cụ thể của Spark ở mức implementation.

---

## Module 5 — Spark Performance Engineering

**Tuần 11–13**

**Giáo trình:** Learning Spark chương 7, Spark Definitive Guide chương 18–19 và official documentation.

| Tuần | Chủ đề |
|---|---|
| 11 | Partitioning, Shuffle, Memory, Spill, Cache |
| 12 | Join Strategies, Data Skew, Salting, AQE |
| 13 | Spark UI, Troubleshooting, Benchmarking |

### Project 2 — Optimize a slow Spark application

Tạo một dataset giả lập dựa trên hệ thống SAP của bệ hạ.

| Table | Số lượng records mục tiêu |
|---|---:|
| VBRP | 80 triệu |
| VBRK | 18 triệu |
| MARA | 500.000 |
| T001W | 100 |

Có thể bắt đầu với 1–5 triệu records rồi tăng dần theo khả năng phần cứng.

Thực hiện benchmark:

- Sort Merge Join vs Broadcast Hash Join.
- AQE enabled vs disabled.
- Data skew vs salting.
- Repartition vs coalesce.
- CSV vs Parquet.
- Partition pruning.
- Predicate pushdown.
- Cache vs recomputation.

Mỗi thí nghiệm phải có báo cáo:

| Metric | Before | After |
|---|---:|---:|
| Execution time | | |
| Shuffle read | | |
| Shuffle write | | |
| Memory spill | | |
| Disk spill | | |
| Number of tasks | | |
| Input size | | |
| Output records | | |

Đây là cách để xây dựng tư duy performance engineering dựa trên bằng chứng.

---

## Module 6 — Databricks & Lakehouse Engineering

**Tuần 14–16**

### Syllabus

- Databricks Architecture
- Control Plane vs Compute Plane
- Compute Types
- Photon
- Serverless
- Unity Catalog
- Delta Lake Internals
- Transaction Log
- Optimistic Concurrency Control
- Schema Evolution
- MERGE
- Change Data Feed
- Liquid Clustering
- OPTIMIZE
- VACUUM
- Time Travel

### Giáo trình và lab

- [Delta Lake Documentation](https://docs.delta.io/)
- [The Internals of Delta Lake](https://books.japila.pl/delta-lake-internals/)
- [Databricks Code Practice](https://github.com/jrlasak/databricks-code-practice)
- [Free Hands-On Databricks Labs](https://dataengineerwiki.substack.com/p/free-hands-on-databricks-labs)

Repository của Jakub Lasak có cả bài tập riêng lẻ và project end-to-end về Delta, ELT, streaming và optimization.

---

## Module 7 — Structured Streaming & CDC

**Tuần 17–19**

### Syllabus

- Micro-batch execution
- Streaming DataFrame
- Input and Output Modes
- Checkpoint
- Offset Management
- State Store
- Watermark
- Stream-Static Join
- Stream-Stream Join
- Exactly-once Semantics
- Idempotency
- Auto Loader
- Lakeflow Spark Declarative Pipelines
- AUTO CDC

### Giáo trình

- [Spark Structured Streaming Documentation](https://spark.apache.org/docs/latest/streaming/index.html)
- [The Internals of Spark Structured Streaming](https://books.japila.pl/spark-structured-streaming-internals/)
- Learning Spark chương 8.

### Project 3 — Incremental Data Pipeline

Mô phỏng lại kiến trúc production hiện tại.

```mermaid
flowchart TD
    A[SAP ECC] --> B[AWS DMS]
    B --> C[S3 CDC Files]
    C --> D[Auto Loader]
    D --> E[Bronze Delta]
    E --> F[Deduplication]
    F --> G[CDC Merge]
    G --> H[Silver Delta]
    H --> I[Gold Data Mart]
    I --> J[BI Dashboard]
```

Bắt buộc phải tự kiểm thử các tình huống:

- Duplicated events.
- Out-of-order events.
- Late arriving data.
- Pipeline restart.
- Schema changes.
- Historical backfill.
- Partial failures.
- Reprocessing.

---

## Module 8 — Production Data Engineering

**Tuần 20–22**

Đây là phần quan trọng đối với mục tiêu Professional.

### Syllabus

| Nhóm | Kiến thức |
|---|---|
| Software Engineering | Modularization, packaging, dependency management |
| Testing | Unit, integration, regression testing |
| Deployment | Git, CI/CD, Declarative Automation Bundles |
| Orchestration | Lakeflow Jobs, retries, repair runs |
| Governance | Unity Catalog, privileges, lineage |
| Security | Row filters, masking, service principals |
| Observability | System tables, metrics, alerts |
| Reliability | Idempotency, recovery, backfill |
| Cost | Compute selection, workload optimization |

### Final Project

Đưa ba project trước đó vào chung một repository và hoàn thiện:

- Architecture document.
- Source-to-target mapping.
- Automated testing.
- Deployment configuration.
- Monitoring.
- Failure recovery runbook.
- Performance benchmark.
- Data quality checks.

Tôi muốn project cuối cùng đạt mức có thể dùng để trình bày trong một buổi technical interview Senior Data Engineer.

---

## Module 9 — Databricks Data Engineer Professional

**Tuần 23–24**

- [Certification chính thức](https://www.databricks.com/learn/certification/data-engineer-professional)
- [Exam Guide cập nhật 09/10/2026](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Professional-Exam-Guide-9-Oct-2026.pdf)

Trong exam guide hiện tại, Databricks khuyến nghị các khóa học:

- Advanced Techniques with Apache Spark Declarative Pipeline.
- Databricks Data Privacy.
- Databricks Performance Optimization.
- Automated Deployment with Declarative Automation Bundles.

Tôi sẽ học đầy đủ kiến thức Associate trước, sau đó quyết định có cần thi Associate hay đi thẳng Professional.

Hai tuần cuối dành cho đánh giá lỗ hổng kiến thức và luyện thi. Nếu chưa đủ trải nghiệm thực hành trên Databricks thì nên kéo dài giai đoạn này.

# 4. Nên sử dụng môi trường nào để học?

Tôi đề xuất sử dụng cả ba môi trường.

| Environment | Mục đích |
|---|---|
| Local PySpark | Coding, debugging, unit testing |
| Docker Spark Standalone | Distributed execution, Spark UI, performance |
| Databricks Free Edition | Delta Lake, Unity Catalog, Jobs, Lakeflow |

Có một điểm rất quan trọng khi học.

**Databricks Serverless không cung cấp Spark UI truyền thống**, thay vào đó sử dụng [Query Profile](https://docs.databricks.com/aws/en/compute/serverless/limitations). Vì vậy, tôi khuyên bệ hạ có thêm môi trường Spark local hoặc standalone để nghiên cứu execution internals.

# 5. Những tác giả nên theo dõi lâu dài

| Tác giả | Chuyên môn | Link |
|---|---|---|
| Jacek Laskowski | Spark Internals | [Books](https://books.japila.pl/) |
| Matei Zaharia | Distributed Systems, Spark | [Website](https://people.eecs.berkeley.edu/~matei/) |
| Holden Karau | Spark Performance | [GitHub](https://github.com/holdenk) |
| Vu Trinh | Data Engineering Internals | [Substack](https://vutr.substack.com/) |
| Jakub Lasak | Databricks Engineering | [Substack](https://dataengineerwiki.substack.com/) |
| Databricks Engineering | Platform Architecture | [Blog](https://www.databricks.com/blog) |

# 6. Lời khuyên cá nhân của tôi dành cho bệ hạ

Qua những lần chúng ta trao đổi về Glue, Iceberg, DuckDB, DMS và Spark, tôi nhận thấy bệ hạ thường đặt những câu hỏi như:

- Khi Spark ghi xuống Iceberg thì ai thực sự ghi file?
- Spark worker có trực tiếp ghi dữ liệu không?
- REST Catalog chịu trách nhiệm gì?
- Tại sao DuckDB có thể thay thế Spark trong một số workload?

Đây đều là những câu hỏi liên quan đến **system architecture và execution internals**.

Vì vậy, tôi nghĩ mục tiêu phù hợp với bệ hạ là phát triển theo hướng một Data Engineer có khả năng thiết kế, phân tích và tối ưu hệ thống xử lý dữ liệu phân tán.

Tôi sẽ phân bổ thời gian học như sau:

| Nội dung | Tỷ trọng |
|---|---:|
| Distributed Computing & Spark Internals | 25% |
| PySpark Programming | 25% |
| Performance Engineering | 15% |
| Databricks & Delta Lake | 15% |
| Streaming & Production Engineering | 15% |
| Certification Preparation | 5% |

**Nếu bắt đầu từ hôm nay, tôi sẽ mở cuốn Learning Spark, 2nd Edition, học chương 1 và 2, đồng thời setup PySpark local trên Mac.**

Sau đó học song song với cuốn Data Analysis with Python and PySpark. Mỗi tuần hoàn thành ít nhất một bài lab, lưu source code trên GitHub và tự viết lại những gì mình hiểu.

Đó là cách tôi sẽ học nếu muốn xây dựng năng lực Spark đủ vững để sử dụng trong 5–10 năm tới.
