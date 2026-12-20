---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

<h3>Week 10 Objectives (07/12/2026 - 11/12/2026)</h3>

<ul>
  <li>Complete the data analytics layer and integrate Amazon Bedrock to generate AI Insights.</li>
  <li>Build user authentication and authorization using Amazon Cognito.</li>
  <li>Implement APIs for data upload, status tracking, and retrieval of analytics results.</li>
  <li>Build a Web Application interface and a Spotify data visualization Dashboard.</li>
  <li>Integrate the system's Backend and Frontend components.</li>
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
        <strong>Integrating AI Insights and storing analytics reports</strong><br>
        - Integrate Amazon Bedrock with the AWS Lambda Analytics Worker.<br>
        - Use Amazon Athena analysis results to generate AI Insights reports.<br>
        - Refine prompts and review AI-generated content.<br>
        - Store analytics results and AI Insights as JSON in S3 Reports.
      </td>
      <td>07/12/2026</td>
      <td>07/12/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/bedrock/latest/userguide/">Documentation: Amazon Bedrock User Guide</a><br>
        <a href="https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime.html">Documentation: Boto3 – Bedrock Runtime</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Building user authentication and authorization</strong><br>
        - Create and configure an Amazon Cognito User Pool.<br>
        - Configure an App Client and user authentication.<br>
        - Create Admin and Analyst user groups.<br>
        - Test sign-in and system access permissions.
      </td>
      <td>08/12/2026</td>
      <td>08/12/2026</td>
      <td>
        <a href="https://aws.amazon.com/cognito/">Documentation: Amazon Cognito</a><br>
        <a href="https://docs.aws.amazon.com/cognito/latest/developerguide/">Documentation: Amazon Cognito Developer Guide</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Building system APIs</strong><br>
        - Create an Amazon API Gateway HTTP API and integrate AWS Lambda.<br>
        - Configure a JWT Authorizer to authenticate user requests.<br>
        - Build an API to generate Presigned URLs for uploads to Amazon S3.<br>
        - Build APIs for checking Job Status, submitting analytics requests, and retrieving reports.<br>
        - Test APIs and user access permissions.
      </td>
      <td>09/12/2026</td>
      <td>09/12/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/apigateway/latest/developerguide/">Documentation: Amazon API Gateway Developer Guide</a><br>
        <a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html">Documentation: Amazon S3 Presigned URL</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Building the Web Application interface</strong><br>
        - Initialize and organize the Frontend using React.<br>
        - Build a sign-in interface and manage user authentication sessions.<br>
        - Build a feature to upload Spotify data files.<br>
        - Integrate the interface with Amazon Cognito and API Gateway.<br>
        - Build a data processing status monitoring interface.
      </td>
      <td>10/12/2026</td>
      <td>10/12/2026</td>
      <td>
        <a href="https://react.dev/learn">Documentation: React</a><br>
        <a href="https://docs.aws.amazon.com/cognito/latest/developerguide/">Documentation: Amazon Cognito Developer Guide</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Building a Spotify data analytics Dashboard</strong><br>
        - Build components displaying KPI metrics.<br>
        - Design Top Artists, Top Tracks, and release trend charts using Chart.js.<br>
        - Build an interface to display AI Insights reports.<br>
        - Integrate Backend analytics results into the Dashboard.<br>
        - Test and refine the data visualization interface.
      </td>
      <td>11/12/2026</td>
      <td>11/12/2026</td>
      <td>
        <a href="https://www.chartjs.org/docs/latest/">Documentation: Chart.js</a>
      </td>
    </tr>
  </tbody>
</table>
