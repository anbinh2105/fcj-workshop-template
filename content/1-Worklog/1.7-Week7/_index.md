---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

<h3>Week 7 Objectives (09/11/2026 - 13/11/2026)</h3>

<ul>
  <li>Explore relational, non-relational, and data warehouse services on AWS.</li>
  <li>Practice deploying, connecting to, backing up, and restoring databases with Amazon RDS.</li>
  <li>Explore database schema conversion and migration using AWS DMS and SCT.</li>
  <li>Build data ingestion, processing, analysis, and visualization workflows using AWS services.</li>
  <li>Get started with Amazon DynamoDB and practice NoSQL data management and queries.</li>
</ul>

<h3>Tasks to complete this week:</h3>

<table>
  <thead>
    <tr>
      <th>DAY</th>
      <th>WORK ACTIVITIES</th>
      <th>START DATE</th>
      <th>END DATE</th>
      <th>REFERENCES</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2</td>
      <td>
        <strong>Module 06 – AWS Database Services</strong><br>
        - Review relational (SQL) and non-relational (NoSQL) database concepts.<br>
        - Explore Amazon RDS and Amazon Aurora.<br>
        - Explore Amazon DynamoDB and data scalability.<br>
        - Explore Amazon Redshift and data warehousing.<br>
        - Explore Amazon S3 Data Lakes and Amazon ElastiCache.<br>
        - Compare and select database services based on application requirements.
      </td>
      <td>09/11/2026</td>
      <td>09/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=OOD2RwWuLRw&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=217">Module video 06 – AWS Databases (1)</a><br>
        <a href="https://www.youtube.com/watch?v=UvdiRW34aNI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=219">Module video 06 – AWS Databases (2)</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Deploying a database with Amazon RDS</strong><br>
        - Create a VPC, subnet, security group, and DB subnet group.<br>
        - Provision an EC2 instance and a MySQL database on Amazon RDS.<br>
        - Connect EC2 to the RDS database.<br>
        - Deploy an application and verify database connectivity.<br>
        - Practice data backup and restoration (Backup &amp; Restore).<br>
        - Clean up resources after the lab.
      </td>
      <td>10/11/2026</td>
      <td>10/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=B5rOeWQWg1c&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=220">Tutorial video Amazon RDS (1)</a><br>
        <a href="https://www.youtube.com/watch?v=0WiTedZTcpQ&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=228">Tutorial video Amazon RDS (2)</a><br>
        <a href="https://aws.amazon.com/vi/rds/">Documentation: Amazon RDS</a><br>
        <a href="https://000005.awsfcaj.com/">Workshop: Amazon RDS</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Migrating databases with AWS DMS and SCT</strong><br>
        - Explore AWS Database Migration Service (DMS) and Schema Conversion Tool (SCT).<br>
        - Prepare SQL Server and Oracle source databases and an Amazon Aurora target database.<br>
        - Practice database schema conversion.<br>
        - Configure migration tasks and endpoints to migrate data.<br>
        - Verify results, monitor logs, and troubleshoot migration errors.<br>
        - Clean up resources after the lab.
      </td>
      <td>11/11/2026</td>
      <td>11/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=cxwAOP1379s&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=229">Tutorial video AWS DMS and SCT (1)</a><br>
        <a href="https://www.youtube.com/watch?v=MU8XHe3OoxQ&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=245">Tutorial video AWS DMS and SCT (2)</a><br>
        <a href="https://aws.amazon.com/vi/video/watch/f65d408af9b/">AWS video – Database Migration</a><br>
        <a href="https://000043.awsfcaj.com/">Workshop: AWS DMS and SCT</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Building data processing and analytics workflows on AWS</strong><br>
        - Create an S3 bucket and Kinesis Data Firehose to ingest data.<br>
        - Use AWS Glue Crawler to catalog data.<br>
        - Practice processing, transforming, and storing data on Amazon S3.<br>
        - Query and analyze data using Amazon Athena.<br>
        - Visualize data using Amazon QuickSight.<br>
        - Clean up resources after the lab.
      </td>
      <td>12/11/2026</td>
      <td>12/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=uYCW51_pBBA&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=246">Tutorial video AWS data analytics (1)</a><br>
        <a href="https://www.youtube.com/watch?v=r9NehOtENWQ&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=256">Tutorial video AWS data analytics (2)</a><br>
        <a href="https://aws.amazon.com/vi/big-data/datalakes-and-analytics/">Documentation: AWS Data Lakes &amp; Analytics</a><br>
        <a href="https://000035.awsfcaj.com/">Workshop: data processing and analytics</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>LAB 39 – Amazon DynamoDB Immersion – Getting Started with Amazon DynamoDB</strong><br>
        - Explore NoSQL databases and DynamoDB architecture.<br>
        - Create a DynamoDB table and load sample data.<br>
        - Practice inserting, updating, deleting, and querying data using AWS CLI and AWS Management Console.
      </td>
      <td>13/11/2026</td>
      <td>13/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=w5bqLYPv6DA&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=257">Tutorial video DynamoDB Immersion (1)</a><br>
        <a href="https://www.youtube.com/watch?v=y26O7E55Yuc&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=261">Tutorial video DynamoDB Immersion (2)</a><br>
        <a href="https://aws.amazon.com/vi/dynamodb/resources/">Documentation: Amazon DynamoDB</a><br>
        <a href="https://000039.awsfcaj.com/">Workshop: DynamoDB Immersion</a>
      </td>
    </tr>
  </tbody>
</table>
