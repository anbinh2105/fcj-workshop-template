---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

<h3>Week 4 Objectives (26/10/2026 - 30/10/2026)</h3>

<ul>
  <li>Explore and deploy Amazon FSx for Windows File Server storage.</li>
  <li>Improve data management, replication, and storage cost optimization skills on Amazon S3.</li>
  <li>Explore AWS security, identity management, and access control services.</li>
  <li>Practice monitoring and assessing system security with AWS Security Hub.</li>
  <li>Automate starting and stopping EC2 instances using AWS Lambda to optimize resource costs.</li>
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
        <strong>Amazon FSx for Windows File Server</strong><br>
        - Provision Amazon FSx storage in a Multi-AZ configuration.<br>
        - Create a file share and connect it to a Windows EC2 instance.<br>
        - Test data read and write performance.<br>
        - Configure Data Deduplication, Shadow Copies, and User Quotas.<br>
        - Practice expanding storage capacity.<br>
        - Clean up resources after the lab.
      </td>
      <td>26/10/2026</td>
      <td>26/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=4tA3kOTx_Eo&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=125">Tutorial video Amazon FSx (1)</a><br>
        <a href="https://www.youtube.com/watch?v=GPi_Bd-GdFI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=136">Tutorial video Amazon FSx (2)</a><br>
        <a href="https://aws.amazon.com/vi/fsx/windows/">Documentation: Amazon FSx for Windows</a><br>
        <a href="https://000025.awsfcaj.com/">Workshop: Amazon FSx</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Getting started with Amazon S3</strong><br>
        - Create an S3 bucket and upload and download data.<br>
        - Configure access permissions and manage data using versioning.<br>
        - Configure lifecycle rules to optimize storage costs.<br>
        - Configure Cross-Region Replication to replicate data across Regions.<br>
        - Integrate Amazon CloudFront for content delivery.<br>
        - Verify and clean up resources after the lab.
      </td>
      <td>27/10/2026</td>
      <td>27/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=YPqB11Jhu8g&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=137">Tutorial video Amazon S3 (1)</a><br>
        <a href="https://www.youtube.com/watch?v=_O2mZKeFkGg&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=149">Tutorial video Amazon S3 (2)</a><br>
        <a href="https://000057.awsfcaj.com/">Workshop: Amazon S3</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Module 05 – AWS Security Services</strong><br>
        - Explore the Shared Responsibility Model.<br>
        - Explore AWS IAM and access management mechanisms.<br>
        - Explore Amazon Cognito for user authentication.<br>
        - Explore AWS Organizations and AWS IAM Identity Center.<br>
        - Explore AWS Key Management Service (KMS) for encryption key management.<br>
        - Explore AWS Security Hub for system security monitoring and management.
      </td>
      <td>28/10/2026</td>
      <td>28/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=tsobAlSg19g&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=150">Module video 05 – AWS Security (1)</a><br>
        <a href="https://www.youtube.com/watch?v=0SdpD2GPYz4&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=157">Module video 05 – AWS Security (2)</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Getting started with AWS Security Hub</strong><br>
        - Explore AWS Security Hub and security standards.<br>
        - Enable and configure AWS Security Hub.<br>
        - Explore security finding aggregation and classification.<br>
        - Review compliance scores for each security standard.<br>
        - Assess security findings and risks in the system.<br>
        - Clean up resources after the lab.
      </td>
      <td>29/10/2026</td>
      <td>29/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=YnLo4MgOXyA&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=158">Tutorial video AWS Security Hub (1)</a><br>
        <a href="https://www.youtube.com/watch?v=jPmjicPl1js&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=160">Tutorial video AWS Security Hub (2)</a><br>
        <a href="https://aws.amazon.com/vi/security-hub/">Documentation: AWS Security Hub</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Optimizing EC2 costs with Lambda</strong><br>
        - Provision an EC2 instance and configure network infrastructure.<br>
        - Tag the EC2 instance and create an IAM role for Lambda.<br>
        - Create a Lambda function to automatically start and stop the EC2 instance.<br>
        - Check EC2 status and notifications via Slack.<br>
        - Clean up resources after the lab.
      </td>
      <td>30/10/2026</td>
      <td>30/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=esPRIj_zZSQ&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=161">Tutorial video EC2 optimization with Lambda (1)</a><br>
        <a href="https://www.youtube.com/watch?v=HdcBW-eKJWk&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=170">Tutorial video EC2 optimization with Lambda (2)</a><br>
        <a href="https://aws.amazon.com/vi/blogs/aws/introducing-aws-lambda-managed-instances-serverless-simplicity-with-ec2-flexibility">AWS Blog – Lambda Managed Instances</a><br>
        <a href="https://000022.awsfcaj.com/">Workshop: EC2 cost optimization</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Results Achieved</h3>

<ul>
  <li><strong>Amazon FSx for Windows File Server:</strong> Learned and practiced deploying a Multi-AZ file storage system, creating File Shares, and connecting them to Windows EC2 instances. Gained knowledge of configuring Data Deduplication, Shadow Copies, User Quotas, and storage capacity expansion.</li>

  <li><strong>Amazon S3 Management and Optimization:</strong> Strengthened skills in creating S3 Buckets, managing data with Versioning, configuring Lifecycle Rules and Cross-Region Replication, and exploring Amazon CloudFront integration for content delivery.</li>

  <li><strong>AWS Security Fundamentals:</strong> Understood the Shared Responsibility Model and the roles of AWS IAM, Amazon Cognito, AWS Organizations, IAM Identity Center, and AWS KMS in identity management, access control, and data protection.</li>

  <li><strong>Security Monitoring with AWS Security Hub:</strong> Learned and practiced enabling AWS Security Hub, reviewing Security Findings, assessing compliance against security standards, and identifying potential security risks.</li>

  <li><strong>EC2 Automation with AWS Lambda:</strong> Explored and practiced developing Lambda Functions to start and stop EC2 instances using resource tags and IAM permissions. Checked EC2 instance states and explored Slack notifications to support resource management.</li>

  <li><strong>Deployment and Operations Skills:</strong> Improved practical skills in configuring storage services, verifying data access, managing IAM permissions, monitoring security status, and using automation to support AWS cost optimization.</li>
</ul>

<p><strong>Summary:</strong> By the end of the fourth internship week, I had expanded my knowledge and practical skills in AWS storage, security, and automation. Through Amazon FSx, Amazon S3, AWS Security Hub, and AWS Lambda, I gained a deeper understanding of storage deployment, access management, security assessment, and cloud resource optimization. These experiences provided a foundation for building and managing AWS systems in the following internship weeks.</p>
