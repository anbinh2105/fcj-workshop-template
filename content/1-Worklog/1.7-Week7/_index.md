---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

<h3>Week 7 Objectives (16/11/2026 - 20/11/2026)</h3>

<ul>
  <li>Deepen knowledge of Amazon DynamoDB, query techniques, data modeling, and backup and recovery mechanisms.</li>
  <li>Practice building databases, analyzing costs, and assessing AWS resource usage.</li>
  <li>Improve skills using Amazon DynamoDB through AWS CLI, AWS Management Console, and AWS SDK.</li>
  <li>Explore building a Data Lake and assessing, cleaning, and transforming data using AWS Glue DataBrew.</li>
  <li>Study the overall architecture of the Spotify Data Analytics &amp; AI Insights Workshop, Event-Driven and Serverless architectures, and system data flows.</li>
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
        <strong>Amazon DynamoDB Immersion – Advanced DynamoDB Management and Operations</strong><br>
        - Practice Query, Scan, Transactions, and Global Secondary Indexes (GSI).<br>
        - Configure data backup and recovery.<br>
        - Explore advanced data modeling patterns in DynamoDB.<br>
        - Explore Global Tables and Serverless Event-Driven architectures.<br>
        - Verify and clean up resources after the lab.
      </td>
      <td>16/11/2026</td>
      <td>16/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=kTroCGJwA3g&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=262">Advanced DynamoDB Immersion video (1)</a><br>
        <a href="https://www.youtube.com/watch?v=F3fvIgeetGw&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=264">Advanced DynamoDB Immersion video (2)</a><br>
        <a href="https://aws.amazon.com/vi/dynamodb/integrations/">Integration documentation for Amazon DynamoDB</a><br>
        <a href="https://000039.awsfcaj.com/">Workshop: DynamoDB Immersion</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Building a database and analyzing AWS costs</strong><br>
        - Prepare and build a database.<br>
        - Verify data in the tables.<br>
        - Practice querying and analyzing AWS usage costs.<br>
        - Explore tagging and cost allocation.<br>
        - Analyze resource usage and run additional queries.<br>
        - Clean up resources after the lab.
      </td>
      <td>17/11/2026</td>
      <td>17/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=nSTriu7uWu0&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=265">Database building and cost analysis video (1)</a><br>
        <a href="https://www.youtube.com/watch?v=ggFZt2JGIeM&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=272">Database building and cost analysis video (2)</a><br>
        <a href="https://aws.amazon.com/vi/what-is/database-analytics/">Documentation: AWS Database Analytics</a><br>
        <a href="https://000040.awsfcaj.com/">Workshop: AWS cost analysis</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Working with Amazon DynamoDB</strong><br>
        - Use AWS CloudShell and AWS CLI to work with the database.<br>
        - Practice creating tables, managing, and querying data through AWS Management Console.<br>
        - Use AWS SDK to connect applications to and interact with the database.<br>
        - Compare operations through CLI, Console, and SDK.
      </td>
      <td>18/11/2026</td>
      <td>18/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=cqczgtnvHjc&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=273">Operations video: DynamoDB (1)</a><br>
        <a href="https://www.youtube.com/watch?v=gjY6l4elopw&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=275">Operations video: DynamoDB (2)</a><br>
        <a href="https://aws.amazon.com/vi/dynamodb/">Documentation: Amazon DynamoDB</a><br>
        <a href="https://000060.awsfcaj.com/">Workshop: DynamoDB operations</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Building a Data Lake and processing data on AWS</strong><br>
        - Provision an AWS Cloud9 environment.<br>
        - Download a sample dataset and upload it to Amazon S3.<br>
        - Configure AWS Glue DataBrew.<br>
        - Perform data profiling and quality assessment.<br>
        - Practice cleaning and transforming data (Clean &amp; Transform Data).
      </td>
      <td>19/11/2026</td>
      <td>19/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=rFr23_roN1s&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=276">Data Lake and AWS Glue DataBrew (1)</a><br>
        <a href="https://www.youtube.com/watch?v=O-xRfw94xlY&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=281">Data Lake and AWS Glue DataBrew (2)</a><br>
        <a href="https://aws.amazon.com/vi/glue/features/databrew/">Documentation: AWS Glue DataBrew</a><br>
        <a href="https://aws.amazon.com/vi/big-data/datalakes-and-analytics/datalakes/">Documentation: AWS Data Lakes</a><br>
        <a href="https://000070.awsfcaj.com/">Workshop: Data Lake and DataBrew</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Studying the Spotify Data Analytics &amp; AI Insights architecture</strong><br>
        - Explore the overall architecture of the Spotify Workshop – Event-Driven Serverless Data Analytics on AWS.<br>
        - Explore Event-Driven Architecture and Serverless Architecture.<br>
        - Analyze AWS service roles and the system's data ingestion, processing, storage, analysis, and visualization flows.
      </td>
      <td>20/11/2026</td>
      <td>20/11/2026</td>
      <td>
        <a href="https://aws.amazon.com/architecture/">Documentation: AWS Architecture</a><br>
        <a href="https://aws.amazon.com/event-driven-architecture/">Documentation: Event-Driven Architecture</a><br>
        <a href="https://aws.amazon.com/serverless/">Documentation: Serverless on AWS</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Results Achieved</h3>

<ul>
  <li><strong>Advanced Amazon DynamoDB Management:</strong> Strengthened knowledge and hands-on skills in Query, Scan, Transactions, and Global Secondary Indexes (GSI). Explored advanced data modeling, backup and recovery mechanisms, Global Tables, and DynamoDB integration with Serverless Event-Driven architectures.</li>

  <li><strong>Database Development and AWS Cost Analysis:</strong> Learned and practiced building databases, validating table data, and performing queries to analyze AWS usage costs. Understood the roles of Resource Tagging and Cost Allocation in tracking, allocating, and evaluating cloud resource expenses.</li>

  <li><strong>DynamoDB Operations Using Multiple Tools:</strong> Practiced using AWS CloudShell, AWS CLI, and the AWS Management Console to create tables, manage data, and execute queries. Explored how AWS SDKs enable application-level interaction with DynamoDB and compared different database access methods.</li>

  <li><strong>Building a Data Lake with Amazon S3:</strong> Learned how to prepare an AWS Cloud9 environment, upload sample datasets to Amazon S3, and organize data storage for processing and analytics workloads.</li>

  <li><strong>Data Profiling and Transformation with AWS Glue DataBrew:</strong> Explored and practiced Data Profiling to assess data quality, identify dataset issues, and use Clean &amp; Transform Data features to clean and transform datasets.</li>

  <li><strong>Spotify Data Analytics &amp; AI Insights Architecture Research:</strong> Studied the overall architecture of the Spotify Workshop and the principles of Event-Driven and Serverless Architectures. Analyzed the roles of AWS services in data ingestion, processing, storage, analytics, and visualization workflows.</li>

  <li><strong>System Analysis and Design Skills:</strong> Improved the ability to select data management tools, assess data quality, analyze cloud resource costs, and study AWS-based data analytics architectures.</li>
</ul>

<p><strong>Summary:</strong> By the end of the seventh internship week, I had strengthened my knowledge of Amazon DynamoDB, AWS resource management and cost analysis, and gained experience with Data Lake development and data processing using AWS Glue DataBrew. In addition, studying the Spotify Data Analytics &amp; AI Insights architecture helped me understand how AWS services can be integrated using Event-Driven and Serverless approaches, providing a foundation for implementing the Workshop in the following weeks.</p>
