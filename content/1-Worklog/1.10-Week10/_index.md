---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

<h3>Week 10 Objectives (30/11/2026 - 04/12/2026)</h3>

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
