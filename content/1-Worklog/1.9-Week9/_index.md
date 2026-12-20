---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

<h3>Week 9 Objectives (30/11/2026 - 04/12/2026)</h3>

<ul>
  <li>Complete and test the Spotify data ingestion and processing workflow.</li>
  <li>Build a data catalog using AWS Glue Data Catalog.</li>
  <li>Implement the data query and analytics layer using Amazon Athena.</li>
  <li>Build an asynchronous analytics request processing workflow using Amazon SQS and AWS Lambda.</li>
  <li>Prepare to integrate Amazon Bedrock to generate Insights reports.</li>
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
        <strong>Testing and completing the ETL workflow</strong><br>
        - Test the data processing flow from S3 Raw to S3 Curated using Amazon SQS and AWS Lambda.<br>
        - Verify data quality after transformation.<br>
        - Check data processing status in Amazon DynamoDB.<br>
        - Test error handling and the Dead Letter Queue.
      </td>
      <td>30/11/2026</td>
      <td>30/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html">Documentation: AWS Lambda – SQS Error Handling</a><br>
        <a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/">Documentation: Amazon DynamoDB Developer Guide</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Building a data catalog with AWS Glue</strong><br>
        - Create a database in AWS Glue Data Catalog.<br>
        - Create data tables for Spotify Artists, Tracks, and Albums.<br>
        - Define schemas and link them to Parquet data in S3 Curated.<br>
        - Verify metadata and access to the data tables.
      </td>
      <td>01/12/2026</td>
      <td>01/12/2026</td>
      <td>
        <a href="https://aws.amazon.com/glue/">Documentation: AWS Glue</a><br>
        <a href="https://docs.aws.amazon.com/glue/latest/dg/">Documentation: AWS Glue Developer Guide</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Querying and analyzing data with Amazon Athena</strong><br>
        - Configure Amazon Athena and the query results storage location.<br>
        - Verify data queries through AWS Glue Data Catalog.<br>
        - Write SQL queries for Spotify data analysis.<br>
        - Analyze KPIs, Top Artists, Top Tracks, and release trends.
      </td>
      <td>02/12/2026</td>
      <td>02/12/2026</td>
      <td>
        <a href="https://aws.amazon.com/athena/">Documentation: Amazon Athena</a><br>
        <a href="https://docs.aws.amazon.com/athena/latest/ug/">Documentation: Amazon Athena User Guide</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Building an asynchronous data analytics workflow</strong><br>
        - Create an Amazon SQS Analytics Queue and Dead Letter Queue.<br>
        - Build an AWS Lambda Analytics Worker to receive analytics requests.<br>
        - Integrate AWS Lambda with Amazon Athena to execute queries.<br>
        - Configure status tracking and error handling during analysis.
      </td>
      <td>03/12/2026</td>
      <td>03/12/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/">Documentation: Amazon SQS Developer Guide</a><br>
        <a href="https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/athena.html">Documentation: Boto3 – Amazon Athena</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Exploring and preparing Amazon Bedrock integration</strong><br>
        - Explore Generative AI and Foundation Models on Amazon Bedrock.<br>
        - Study using Athena query results as input data for AI.<br>
        - Develop prompts for Spotify data summarization and analysis.<br>
        - Configure Amazon Bedrock access for the AWS Lambda Analytics Worker.
      </td>
      <td>04/12/2026</td>
      <td>04/12/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/bedrock/latest/userguide/">Documentation: Amazon Bedrock User Guide</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Results Achieved</h3>

<ul>
  <li><strong>Testing and Refining the Spotify ETL Workflow:</strong> Learned and practiced verifying the data processing workflow from S3 Raw to S3 Curated using Amazon SQS and AWS Lambda. Examined data quality after transformation, monitored processing status in Amazon DynamoDB, and explored error handling through a Dead Letter Queue (DLQ).</li>

  <li><strong>Building the Data Catalog with AWS Glue:</strong> Learned and practiced creating a database, defining schemas, and organizing Spotify data tables for Artists, Tracks, and Albums. Linked metadata to Parquet datasets stored in S3 Curated to support data querying and analysis.</li>

  <li><strong>Data Querying and Analytics with Amazon Athena:</strong> Practiced configuring Amazon Athena, specifying query result storage locations, and using SQL to analyze Spotify datasets. Explored the development of KPIs, Top Artists and Top Tracks rankings, and release trend analysis.</li>

  <li><strong>Building an Asynchronous Analytics Workflow:</strong> Learned and practiced configuring an Amazon SQS Analytics Queue, a Dead Letter Queue, and an AWS Lambda Analytics Worker. Understood how Lambda integrates with Amazon Athena to process analytics requests, track execution status, and support error handling.</li>

  <li><strong>Preparing Amazon Bedrock Integration:</strong> Studied Generative AI, Foundation Models, and potential applications of Amazon Bedrock in data analytics. Explored how Athena query results can serve as AI inputs, developed prompts for generating Spotify Insights, and configured Bedrock access permissions for Lambda.</li>

  <li><strong>Data Analytics System Development Skills:</strong> Improved skills in metadata management, SQL-based analytics, integrating AWS services using Event-Driven Serverless architecture, and designing asynchronous data analytics workflows.</li>
</ul>

<p><strong>Summary:</strong> By the end of the ninth internship week, I had continued developing the data processing and analytics components of the Spotify Data Analytics &amp; AI Insights Workshop. Through AWS Glue Data Catalog, Amazon Athena, Amazon SQS, and AWS Lambda, I gained a deeper understanding of data organization, querying, and asynchronous analytics processing. In addition, researching Amazon Bedrock provided a foundation for implementing AI-generated Insights in the following weeks.</p>
