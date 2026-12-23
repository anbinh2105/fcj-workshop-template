---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

<h1>AWS GLUE JOB BOOKMARKS | When New Data Arrives, Do We Really Need to Reprocess the Entire Data Lake?</h1>

<p>Hello everyone,</p>
<p>Imagine we are building a data pipeline that processes daily transaction data. Over time, the system has accumulated 100 GB of historical data, but only about 1 GB of new data arrives each day.</p>
<p>If every ETL job run must read and process the entire dataset, we waste computing resources while also increasing processing time and operating costs.</p>
<p>So, is there a way for the pipeline to know which data has already been processed and which data still needs processing?</p>
<p>I recently read the AWS Big Data Blog article “Process data with varying data ingestion frequencies using AWS Glue job bookmarks.” It introduces AWS Glue Job Bookmarks as a way to track data processing state and build incremental ETL pipelines.</p>
<p>Based on what I learned, I wanted to connect the concept to a practical Data Engineering problem: how can we process data incrementally and efficiently while maintaining system consistency?</p>

<h2>1. What Is the Difference Between Full Processing and Incremental Processing?</h2>
<p>In Data Engineering, two common approaches are Full Processing and Incremental Processing.</p>
<p><strong>Full Processing:</strong> Read and reprocess the entire dataset every time the pipeline runs.</p>
<p>This approach is relatively simple, but as the dataset grows, the required processing time and resources may also increase.</p>
<p><strong>Incremental Processing:</strong> Process only new or changed data since the previous run.</p>
<p>For example, suppose a Data Lake receives an additional 10 GB of data every day:</p>
<table>
  <thead>
    <tr>
      <th>Day</th>
      <th>New Data</th>
      <th>Full Processing</th>
      <th>Incremental Processing</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Day 1</td><td>10 GB</td><td>10 GB</td><td>10 GB</td></tr>
    <tr><td>Day 2</td><td>10 GB</td><td>20 GB</td><td>10 GB</td></tr>
    <tr><td>Day 3</td><td>10 GB</td><td>30 GB</td><td>10 GB</td></tr>
    <tr><td>Day 4</td><td>10 GB</td><td>40 GB</td><td>10 GB</td></tr>
    <tr><td>Day 5</td><td>10 GB</td><td>50 GB</td><td>10 GB</td></tr>
    <tr>
      <td><strong>Total</strong></td>
      <td><strong>50 GB</strong></td>
      <td><strong>150 GB</strong></td>
      <td><strong>50 GB</strong></td>
    </tr>
  </tbody>
</table>
<p>In this simplified example, Incremental Processing reduces the volume of input data to be processed by approximately 66.7% compared with Full Processing.</p>
<p>However, these figures illustrate data volume only; they do not mean that actual costs will decrease by the same percentage.</p>
<p>To implement Incremental Processing, the pipeline needs a mechanism for recording its processing progress. This is precisely the problem that AWS Glue Job Bookmarks aim to address.</p>
<div style="text-align: center; margin: 24px 0;">
  <img
    src="/fcj-workshop-template/images/3-Blogs/01_full_vs_incremental_processing.png"
    alt="Comparison of Full Processing and Incremental Processing"
    style="max-width: 70%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >
  <p><em>Figure 1. Comparison of data processing volumes between Full Processing and Incremental Processing across multiple ETL job runs.</em></p>
</div>

<h2>2. How Do AWS Glue Job Bookmarks Work?</h2>
<p>AWS Glue is a serverless data integration service on AWS that supports building and running ETL workflows for data analytics.</p>
<p>One of its notable features is Job Bookmarks.</p>
<p>Job Bookmarks allow AWS Glue to retain processing state information from previous runs, helping identify which data should be processed in the next run.</p>
<p>For example, an incremental data pipeline could work as follows:</p>
<ul>
  <li>Amazon S3 receives raw data files.</li>
  <li>An AWS Glue ETL Job reads the Job Bookmark state.</li>
  <li>AWS Glue identifies the input data that needs processing.</li>
  <li>Apache Spark cleans and transforms the data.</li>
  <li>The processed data is written to Amazon S3 or an Apache Iceberg table.</li>
  <li>The Job Bookmark state is saved when the job calls <code>job.commit()</code>.</li>
  <li>Amazon Athena queries the data for analysis.</li>
</ul>
<p>For supported Amazon S3 data sources, AWS Glue uses an object's last-modified timestamp to help identify files that need processing.</p>
<p>This means an older file that has been updated on S3 may still be reprocessed during a subsequent run.</p>
<p>For JDBC data sources, AWS Glue can use one or more columns as Bookmark Keys to determine which data to read.</p>
<p>Depending on the characteristics of the data source, developers need to choose an appropriate progress-tracking mechanism.</p>
<div style="text-align: center; margin: 24px 0;">
  <img
    src="/fcj-workshop-template/images/3-Blogs/02_aws_glue_incremental_pipeline.png"
    alt="AWS Glue Incremental ETL Pipeline architecture"
    style="max-width: 70%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >
  <p><em>Figure 2. Illustration of an incremental ETL pipeline using Amazon S3, AWS Glue Job Bookmarks, Apache Iceberg, and Amazon Athena.</em></p>
</div>

<h2>3. Should Every Data Source Be Processed Incrementally?</h2>
<p>This was one of the points I found particularly interesting in the AWS article.</p>
<p>In a real-world data pipeline, not all data sources have the same update frequency or require the same processing approach.</p>
<p>For example, a sales transaction analytics system might have two data sources:</p>
<ul>
  <li>Transaction Data: New transaction records are ingested daily.</li>
  <li>Product Reference Data: The product catalog is updated infrequently.</li>
</ul>
<p>Each time the pipeline runs, we may only need to read new transactions, but we still need the full product catalog to perform a JOIN.</p>
<p>If Job Bookmarks are applied inappropriately to both sources, the reference data needed for the JOIN might not be read in full.</p>
<p>AWS Glue supports the <code>transformation_ctx</code> parameter to identify and manage the state of supported processing components within an ETL job.</p>
<p>In this case, developers can design the pipeline as follows:</p>
<ul>
  <li>Transaction Data: Use Job Bookmarks through <code>transformation_ctx</code> for incremental processing.</li>
  <li>Product Reference Data: Read the entire reference dataset on every run by not applying <code>transformation_ctx</code> when reading this source.</li>
</ul>
<p>In this way, the pipeline can combine Incremental Processing and Full Processing within the same ETL job.</p>
<p>However, if changes to the product catalog affect historical transactions that have already been processed, an additional update or backfill mechanism may still be required.</p>
<p>This shows that designing an incremental pipeline depends not only on the technology but also on the characteristics and relationships of the data sources.</p>

<h2>4. Do Job Bookmarks Guarantee That Data Will Not Be Duplicated?</h2>
<p>Suppose AWS Glue reads a file containing 10,000 records and successfully writes them to the target table.</p>
<p>However, the ETL job fails before the Job Bookmark state is saved through <code>job.commit()</code>.</p>
<p>On the next run, the pipeline may read and process the same file again because the previous state was not updated.</p>
<p>If the system uses only INSERT or Append operations, the 10,000 records could be written a second time.</p>
<p>This highlights the difference between tracking data processing progress and ensuring the consistency of output data.</p>
<p>Job Bookmarks help determine which input data to process, but they do not automatically guarantee Exactly-once Processing across the entire pipeline.</p>
<p>To mitigate this issue, Data Engineers can combine several mechanisms:</p>
<ul>
  <li>Use a Unique Key to identify records.</li>
  <li>Apply Deduplication to remove duplicate data.</li>
  <li>Use UPSERT or MERGE INTO instead of always appending data.</li>
  <li>Use transactional table formats such as Apache Iceberg, Delta Lake, or Apache Hudi.</li>
  <li>Manage batch state and establish post-write data validation.</li>
  <li>Handle partial writes and concurrent job execution.</li>
</ul>
<p>For example, when combining AWS Glue with Apache Iceberg, a pipeline can use Job Bookmarks to select new files and then use MERGE INTO to insert new records or update existing records based on a Business Key.</p>
<p>However, MERGE INTO must also be designed carefully, especially when the input contains multiple records with the same key or updates arrive out of order.</p>
<p>Job Bookmarks and transactional table capabilities complement one another; they do not automatically form a single transaction covering the entire pipeline.</p>

<h2>5. What If Historical Data Needs to Be Reprocessed?</h2>
<p>In practice, sometimes we need to reprocess old data rather than only process new data.</p>
<p>For example:</p>
<ul>
  <li>The data transformation logic contains an error.</li>
  <li>A business calculation formula changes.</li>
  <li>Some historical data files need updating.</li>
  <li>The system needs to backfill a specific period.</li>
</ul>
<p>AWS Glue provides three Job Bookmark modes:</p>
<p><strong>Enable:</strong> Track and save state to support incremental processing.</p>
<p><strong>Disable:</strong> Do not use Bookmark state to restrict input data based on previous runs.</p>
<p><strong>Pause:</strong> Allow data processing based on a Bookmark or a specified Job Run range without updating the Bookmark state.</p>
<p>In addition, AWS Glue supports:</p>
<ul>
  <li><strong>Rewind:</strong> Restore the Job Bookmark to the state of an earlier run so that data can be reprocessed from the corresponding point.</li>
  <li><strong>Reset:</strong> Clear the job's Bookmark state so that source data can be reprocessed without relying on the previous progress.</li>
</ul>
<p>One important detail is that rewinding or resetting Job Bookmarks does not automatically delete data that has already been written to the target system.</p>
<p>If a backfill is performed without an appropriate output data management strategy, the pipeline may still produce duplicate data or inconsistent results.</p>
<p>Therefore, before reprocessing historical data, developers should clearly define the data scope, write strategy, and methods for validating the results after the backfill.</p>

<h2>6. Should Incremental Processing Be Used for Every Data Pipeline?</h2>
<p>In my view, Incremental Processing is suitable for systems with:</p>
<ul>
  <li>Large and continuously growing volumes of historical data.</li>
  <li>New data arriving hourly, daily, or weekly.</li>
  <li>A need to reduce processing time and computing resource consumption.</li>
  <li>Requirements for periodic updates to a Data Lake or Data Warehouse.</li>
  <li>A need to track progress and recover processing workflows.</li>
</ul>
<p>However, Incremental Processing also increases the complexity of state management, late-arriving data handling, duplicate control, and recovery from failed jobs.</p>
<p>For small datasets, reference data, or systems that require the entire dataset to be recalculated after each update, Full Processing may still be the simpler and more appropriate choice.</p>
<p>In addition, when using AWS Glue Job Bookmarks, developers need to verify data source support, data reading behavior, and the stability of <code>transformation_ctx</code> when modifying an ETL job.</p>
<p>Therefore, choosing between Full Processing and Incremental Processing should depend on data characteristics, business requirements, and operating costs rather than data volume alone.</p>

<h2>Conclusion</h2>
<p>My key takeaway from learning about AWS Glue Job Bookmarks is:</p>
<p><strong>An efficient data pipeline does not necessarily need to process all data on every run; it needs to know exactly which data should be processed.</strong></p>
<p>Job Bookmarks help a pipeline remember its progress, but developers still need to design mechanisms for duplicate control, late-arriving data handling, and consistency in the event of failures.</p>
<p>For Data Engineers, building an incremental pipeline is not only about reducing processing time and costs. It is also about state management, data quality, and system recoverability.</p>
<p>How do you usually track processed data in your pipelines: Job Bookmarks, Watermarks, Checkpoints, or a custom batch state management table?</p>
<p>Thank you for reading!</p>

<h2>References</h2>
<ol>
  <li>
    <a href="https://aws.amazon.com/blogs/big-data/process-data-with-varying-data-ingestion-frequencies-using-aws-glue-job-bookmarks/">
      AWS Big Data Blog – Process data with varying data ingestion frequencies using AWS Glue job bookmarks
    </a>
  </li>
  <li>
    <a href="https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html">
      AWS Documentation – Tracking processed data using job bookmarks
    </a>
  </li>
  <li>
    <a href="https://docs.aws.amazon.com/glue/latest/dg/programming-etl-connect-bookmarks.html">
      AWS Documentation – Using job bookmarks
    </a>
  </li>
  <li>
    <a href="https://aws.amazon.com/blogs/big-data/implement-a-cdc-based-upsert-in-a-data-lake-using-apache-iceberg-and-aws-glue/">
      AWS Big Data Blog – Implement a CDC-based UPSERT in a data lake using Apache Iceberg and AWS Glue
    </a>
  </li>
  <li>
    <a href="https://aws.amazon.com/blogs/big-data/load-data-incrementally-and-optimized-parquet-writer-with-aws-glue/">
      AWS Big Data Blog – Load data incrementally and optimized Parquet writer with AWS Glue
    </a>
  </li>
</ol>
<p>#AWS #AWSGlue #JobBookmarks #DataEngineering #IncrementalProcessing #DataPipeline #DataLake #ApacheSpark #ApacheIceberg #Serverless #ETL</p>

<p>
  <strong>Article link:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2371162653648693/?rdid=c0VWZr9fvxUgPJxe#" target="_blank" rel="noopener noreferrer">
    View the AWS Glue Job Bookmarks article on AWS Study Group
  </a>
</p>