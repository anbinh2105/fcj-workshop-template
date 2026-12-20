---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

<h3>Week 8 Objectives (23/11/2026 - 27/11/2026)</h3>

<ul>
  <li>Explore AWS services and tools used in the Workshop architecture.</li>
  <li>Prepare the development environment, Spotify dataset, and resource access permissions.</li>
  <li>Build the data storage layer on Amazon S3.</li>
  <li>Implement an Event-Driven Serverless data ingestion and processing workflow.</li>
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
        <strong>Exploring services and tools in the architecture</strong><br>
        - Explore Amazon S3, Amazon SQS, AWS Lambda, and Amazon DynamoDB.<br>
        - Explore AWS Glue, Amazon Athena, and Amazon Bedrock.<br>
        - Explore Amazon Cognito, API Gateway, AWS Amplify, and GitHub Actions.<br>
        - Identify the roles and relationships of the system components.
      </td>
      <td>23/11/2026</td>
      <td>23/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/">Documentation: AWS Documentation</a><br>
        <a href="https://aws.amazon.com/serverless/">Documentation: AWS Serverless</a><br>
        <a href="https://aws.amazon.com/big-data/">Documentation: AWS Big Data</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Preparing the environment and data</strong><br>
        - Configure the development environment and AWS CLI.<br>
        - Initialize a GitHub repository and organize the project directory structure.<br>
        - Prepare the Spotify dataset, including Artists, Tracks, and Albums.<br>
        - Verify the structure, format, and attributes of the input data.
      </td>
      <td>24/11/2026</td>
      <td>24/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/cli/">Documentation: AWS CLI</a><br>
        Spotify dataset for the Workshop
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Configuring IAM and the data storage layer</strong><br>
        - Create IAM roles and IAM policies for AWS services.<br>
        - Configure access according to the principle of least privilege.<br>
        - Create S3 buckets for Raw, Curated, and Reports data storage.<br>
        - Configure security and organize the data storage structure.
      </td>
      <td>25/11/2026</td>
      <td>25/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/">Documentation: AWS IAM</a><br>
        <a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/">Documentation: Amazon S3</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Building event ingestion and status management</strong><br>
        - Create an Amazon DynamoDB table to store data information and processing status.<br>
        - Create an Amazon SQS ingestion queue and Dead Letter Queue (DLQ).<br>
        - Configure S3 Event Notifications to send events when new data is uploaded.<br>
        - Verify message ingestion from Amazon S3.
      </td>
      <td>26/11/2026</td>
      <td>26/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/">Documentation: AWS IAM</a><br>
        <a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/">Documentation: Amazon S3</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Building an ETL data processing workflow</strong><br>
        - Build an AWS Lambda ETL function to consume data from an Amazon SQS queue.<br>
        - Validate, clean, and standardize Spotify data.<br>
        - Convert data from CSV to Parquet.<br>
        - Store processed data in S3 Curated and update status in DynamoDB.
      </td>
      <td>27/11/2026</td>
      <td>27/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html">Documentation: AWS Lambda with Amazon SQS</a><br>
        <a href="https://boto3.amazonaws.com/v1/documentation/api/latest/index.html">Documentation: Boto3 SDK</a>
      </td>
    </tr>
  </tbody>
</table>
