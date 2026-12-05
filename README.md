# AI & Data Engineering: Learning Log

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-0078D4?logo=microsoft&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)

**A four-week, day-by-day study plan from Python and SQL basics to cloud data platforms and retrieval-augmented generation (RAG), with code, notebooks and notes for each day.**

## Roadmap

| Week | Focus | Highlights |
|---|---|---|
| 1 | Python + SQL foundations | Student grade system, performance dashboard, sales analysis scripts |
| 2 | Pandas and data analysis | Jupyter notebooks for cleaning, grouping and analysing data |
| 3 | Microsoft Fabric and Google Cloud | Fabric Lakehouse, a mini Lakehouse pipeline with PySpark, BigQuery SQL from basic to intermediate, Cloud Storage → BigQuery load flow |
| 4 | Embeddings, vector search and RAG | Embeddings, ChromaDB similarity search, chunking, RAG with LangChain, RAG over business data |

## Repository layout

```text
week-01-python-sql/                  Python and SQL exercises (day-01, day-02, …)
week2/                               Pandas notebooks
4_Haftalik_Staj_Hazirlik_Plani.pdf   Full four-week plan (PDF)
README.md                            This learning log
```

## Daily notes

- [Day 14: Microsoft Fabric introduction](#day-14-microsoft-fabric-introduction)
- [Day 15: Fabric Lakehouse mini pipeline](#day-15-fabric-lakehouse-mini-pipeline)
- [Day 16: Fabric PySpark Lakehouse project](#day-16-fabric-pyspark-lakehouse-project)
- [Day 17: Google Cloud introduction](#day-17-google-cloud-introduction)
- [Day 18: BigQuery basic SQL](#day-18-bigquery-basic-sql)
- [Day 19: BigQuery intermediate SQL](#day-19-bigquery-intermediate-sql)
- [Day 20: Cloud Storage to BigQuery](#day-20-cloud-storage-to-bigquery)
- [Day 22: Embeddings](#day-22-embeddings)
- [Day 23: ChromaDB similarity search](#day-23-chromadb-similarity-search)
- [Manual RAG: chunking and overlap](#manual-rag-chunking-and-overlap)
- [Day 26: RAG with LangChain](#day-26-rag-with-langchain)
- [Day 27: RAG over business data](#day-27-rag-over-business-data)

---

## Day 14: Microsoft Fabric introduction

**What I learned**
- Creating a workspace and a Lakehouse
- The difference between Files and Tables in a Lakehouse
- Uploading a CSV file to the Lakehouse and turning it into a table
- Querying Lakehouse tables with the SQL analytics endpoint
- Creating a notebook and attaching it to the Lakehouse
- Reading a Lakehouse table with PySpark, adding a column and running a category-level `groupBy` analysis
- Saving the result back to the Lakehouse as a new table

**Key concepts**
- **Workspace**: the project's working area
- **Lakehouse**: the data store
- **Files**: raw files
- **Tables**: queryable tables
- **SQL analytics endpoint**: where Lakehouse tables are queried with SQL
- **Notebook**: where data is processed with PySpark / Python

**Flow:** CSV → Lakehouse Files → Table → SQL query → Notebook → PySpark analysis → New table

**Tables created:** `sales_data`, `category_revenue`

## Day 15: Fabric Lakehouse mini pipeline

Built a small end-to-end Lakehouse pipeline inside Microsoft Fabric.

**Flow:** `sales_data` table → read in a notebook → data checks with PySpark → add `total_revenue` → save as `prepared_sales_data` → build `city_revenue` and `category_revenue` → query through the SQL analytics endpoint

**What I learned**

| Task | Code |
|---|---|
| Read a Lakehouse table | `spark.read.table("sales_data")` |
| Check data types | `df.printSchema()` |
| Check for nulls | `col(c).isNull()` |
| Add a column | `withColumn("total_revenue", col("quantity") * col("price"))` |
| Build an analysis table | `groupBy().agg()` |
| Save to the Lakehouse | `saveAsTable()` |
| Query via the SQL endpoint | `SELECT * FROM dbo.city_revenue;` |

**Tables created:** `sales_data`, `prepared_sales_data`, `city_revenue`, `category_revenue`

**Summary:** read data from the Lakehouse, processed it in a notebook, built analysis tables with PySpark, saved them back as Delta tables and queried them through the SQL analytics endpoint.

## Day 16: Fabric PySpark Lakehouse project

A basic data pipeline built with Microsoft Fabric Lakehouse and PySpark.

**Goal:** CSV / Lakehouse table → PySpark notebook → prepared sales table → revenue analysis tables → SQL analytics endpoint queries

**Tools:** Microsoft Fabric, Lakehouse, Notebook, PySpark, SQL analytics endpoint, Delta tables

**Dataset:** simple sales data with the columns `order_id`, `customer`, `city`, `category`, `product`, `quantity`, `price`, `order_date`

**Pipeline steps**
1. Load the original sales data into the Lakehouse as `sales_data`
2. Clean and enrich it with PySpark (`total_revenue`) and save it as `prepared_sales_data`
3. Build revenue analysis tables by city and category
4. Query the results through the SQL analytics endpoint

## Day 17: Google Cloud introduction

**What I did**
- Signed in to the Google Cloud Console and enabled 2-step verification
- Created a new Google Cloud project (`gcp-data-practice`)
- Learned how billing accounts work
- Explored IAM and service accounts
- Opened Cloud Storage and BigQuery Studio
- Ran a simple test SQL query

## Day 18: BigQuery basic SQL

Practiced basic SQL in BigQuery on the public dataset `bigquery-public-data.samples.shakespeare`.

**Topics:** `SELECT`, `FROM`, `WHERE`, `ORDER BY`, `LIMIT`, `COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`, `DISTINCT`, `LIKE`, `IN`, `BETWEEN`, `AND` / `OR`, `CASE WHEN`

```sql
SELECT
  word,
  SUM(word_count) AS total_count
FROM `bigquery-public-data.samples.shakespeare`
GROUP BY word
HAVING total_count > 500
ORDER BY total_count DESC
LIMIT 20;
```

## Day 19: BigQuery intermediate SQL

**Topics:** `INNER JOIN`, `LEFT JOIN`, table aliases, `COALESCE`, CTEs, window functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, running totals), `QUALIFY`, partitioning and clustering

A JOIN combines two tables on a common column:

```sql
SELECT
  c.customer_name,
  o.order_id,
  o.amount
FROM customers AS c
JOIN orders AS o
  ON c.customer_id = o.customer_id;
```

## Day 20: Cloud Storage to BigQuery

Loaded a CSV file from my computer into Google Cloud Storage, then created a BigQuery table from it.

**Flow:** local CSV → Cloud Storage bucket (`gcp-data-practice-day20-bucket`) → BigQuery table → SQL analysis

**Steps**
1. Created a CSV file
2. Created a Cloud Storage bucket and uploaded the file
3. Created a BigQuery dataset and a table from the CSV
4. Queried the table and calculated total revenue by category

## Day 22: Embeddings

Learned the basics of embeddings, vectors, cosine similarity and semantic search.

**Topics:** embeddings, vectors, cosine similarity, semantic similarity, semantic search, `SentenceTransformer`, finding the most relevant sentence for a query

An embedding is a numerical representation of text: a sentence becomes a vector, a list of numbers.

```text
"I like playing football." → [0.12, -0.44, 0.08, ...]
```

## Day 23: ChromaDB similarity search

Stored documents in ChromaDB and searched for semantically similar ones.

**Topics:** ChromaDB client, collections, documents, IDs, metadata, similarity search, metadata filtering, distance scores, top-3 results

```python
import chromadb

client = chromadb.Client()

collection = client.create_collection(
    name="technology_documents"
)
```

## Manual RAG: chunking and overlap

**What I learned**
- Splitting text into sentences and grouping sentences into chunks
- How chunk size and chunk overlap work, and why a sentence can appear in more than one chunk
- Reducing information loss at chunk boundaries with overlap
- Adding chunks to a ChromaDB collection and running a similarity search
- Choosing how many results to return with `n_results`
- How a retriever picks the chunks closest to a question

**Key concepts**
- **Chunk**: a small piece of a longer text
- **Chunk size**: how much content goes into one chunk
- **Chunk overlap**: reusing part of the previous chunk in the next one
- **Collection**: where ChromaDB stores documents and embeddings
- **Retrieval / retriever**: finding the information closest to the question
- **Distance**: how far a chunk is from the question
- **n_results**: how many chunks a search returns

**Flow:** sentences → chunks → overlap → ChromaDB collection → add documents → ask a question → closest chunks

**Overlap example**
```text
Python + Pandas
Pandas + PySpark
PySpark + BigQuery
BigQuery + Cloud Storage
```
Each chunk reuses one sentence from the previous chunk, so related information is not lost at chunk boundaries.

## Day 26: RAG with LangChain

**What I learned**
- The core building blocks of LangChain
- Reading TXT files with `TextLoader` and PDFs with `PyPDFLoader`
- Automatic chunking with `RecursiveCharacterTextSplitter`
- Using a HuggingFace embedding model
- Building a Chroma vector store and a retriever
- Building context and a prompt, then generating an answer with FLAN-T5
- Applying the same RAG pipeline to both TXT and PDF files

**Key concepts**
- **LangChain**: a framework that makes building LLM applications easier
- **Document loader**: reads files into `Document` objects
- **Text splitter**: splits documents into chunks
- **Embedding model**: turns text into vectors
- **Vector store / Chroma**: the database that stores embeddings
- **Retriever**: picks the chunks most relevant to the question
- **Context**: the relevant information sent to the LLM
- **Prompt**: the final instruction given to the LLM

**Flow:** TXT / PDF → document loader → text splitter → embedding model → Chroma vector store → retriever → context → prompt → FLAN-T5 → answer

**Manual RAG vs LangChain:** in manual RAG I wrote the chunking, embedding, ChromaDB inserts, retrieval and prompt building myself; LangChain does the same steps with ready-made components.

## Day 27: RAG over business data

**What I learned**
- Creating sales data with Pandas and analysing revenue by category with `groupby`
- Turning the analysis result into natural-language summary text
- Embedding the summary and adding it to a Chroma vector store
- Retrieving the most relevant information, building context and a prompt
- Generating an answer with FLAN-T5
- Running an end-to-end RAG flow on structured business data

**Key concepts**
- **Structured data**: data in table form
- **Summary text**: the analysis result written in natural language
- **Generation**: producing the answer from the retrieved context

**Flow:** CSV / table → Pandas analysis → summary text → embedding → Chroma vector store → retriever → context → prompt → FLAN-T5 → answer

**Real-world use cases**
- Asking questions about sales reports
- Q&A over financial summaries
- An internal assistant on top of ERP and CRM data
- Searching HR documents
- Knowledge-base and internal document chatbots
- Extracting insights from management reports automatically
