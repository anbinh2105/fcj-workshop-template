---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

<h3>Week 3 Objectives (19/10/2026 - 23/10/2026)</h3>

<ul>
  <li>Explore AWS storage, backup, and data recovery services.</li>
  <li>Practice data management, security configuration, and storage cost optimization with Amazon S3.</li>
  <li>Deploy AWS Storage Gateway to connect an on-premises environment to AWS.</li>
  <li>Build an automated backup workflow, configure notifications, and test data recovery with AWS Backup.</li>
  <li>Explore and practice virtual machine migration between local environments and AWS using VM Import/Export.</li>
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
        <strong>Data backup and recovery with AWS Backup</strong><br>
        - Create a Backup Vault and Backup Plan.<br>
        - Configure backup policies and retention periods.<br>
        - Verify data backup and recovery capabilities.<br><br>
        <strong>Deploying AWS Storage Gateway</strong><br>
        - Create an S3 bucket and EC2 instance.<br>
        - Deploy a File Storage Gateway and create a file share.<br>
        - Verify file share connectivity from an on-premises environment.<br>
        - Clean up resources after the lab.
      </td>
      <td>19/10/2026</td>
      <td>19/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=7r_-MnOO64s&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=81">Tutorial video AWS Backup</a><br>
        <a href="https://aws.amazon.com/vi/backup/">Documentation: AWS Backup</a><br>
        <a href="https://www.youtube.com/watch?v=xVrhpe8OpVU&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=87">Tutorial video AWS Storage Gateway</a><br>
        <a href="https://aws.amazon.com/vi/storagegateway/">Documentation: AWS Storage Gateway</a><br>
        <a href="https://000013.awsfcaj.com/">Workshop: AWS Backup</a><br>
        <a href="https://000024.awsfcaj.com/">Workshop: AWS Storage Gateway</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Getting started with Amazon S3</strong><br>
        - Create an S3 bucket and upload and download data.<br>
        - Configure access permissions and bucket policies.<br>
        - Enable versioning to manage data versions.<br>
        - Explore lifecycle policies and storage cost optimization.<br>
        - Explore Amazon CloudFront integration for content delivery.<br>
        - Verify and clean up resources after the lab.
      </td>
      <td>20/10/2026</td>
      <td>20/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=7kmhQLYkrnI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=90">Tutorial video Amazon S3 (1)</a><br>
        <a href="https://000057.awsfcaj.com/">Workshop: Amazon S3</a><br>
        <a href="https://www.youtube.com/watch?v=vvFaLmtNtEM&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=102">Tutorial video Amazon S3 (2)</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Module 04 – AWS Storage Services</strong><br>
        - Explore Amazon S3, Access Points, Storage Classes, and encryption key management.<br>
        - Explore static website hosting, CORS configuration, and S3 performance optimization.<br>
        - Explore Amazon S3 Glacier and long-term data storage.<br>
        - Explore AWS Snow Family and AWS Storage Gateway.<br>
        - Explore AWS Backup and data backup and recovery mechanisms.
      </td>
      <td>21/10/2026</td>
      <td>21/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=hsCfP0IxoaM&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=103">Module video 04 – Storage Services (1)</a><br>
        <a href="https://www.youtube.com/watch?v=YXn8Q_Hpsu4&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=107">Module video 04 – Storage Services (2)</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Deploying AWS Backup for a system</strong><br>
        - Explore AWS Backup and data backup and recovery mechanisms.<br>
        - Create an S3 bucket and deploy infrastructure using AWS CloudFormation.<br>
        - Create a Backup Vault and Backup Plan and configure automatic backup schedules.<br>
        - Configure notifications through Amazon SNS.<br>
        - Test data restoration with AWS Lambda and inspect CloudWatch logs.<br>
        - Clean up resources after the lab.
      </td>
      <td>22/10/2026</td>
      <td>22/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=IHxgFMlL3y8&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=107">Tutorial video AWS Backup (1)</a><br>
        <a href="https://www.youtube.com/watch?v=lRbXC9UXqdo&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=112">Tutorial video AWS Backup (2)</a><br>
        <a href="https://aws.amazon.com/vi/blogs/aws/aws-backup-automate-and-centrally-manage-your-backups/">AWS Blog – AWS Backup</a><br>
        <a href="https://000013.awsfcaj.com/">Workshop: AWS Backup</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>VM Import/Export</strong><br>
        - Prepare a virtual machine using VMware Workstation.<br>
        - Upload the virtual machine to Amazon S3 and import it into AWS.<br>
        - Deploy an EC2 instance from an AMI.<br>
        - Practice exporting virtual machines from EC2 and AMIs.
      </td>
      <td>23/10/2026</td>
      <td>23/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=Yr6oD4btfZg&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=113">Tutorial video VM Import/Export (1)</a><br>
        <a href="https://www.youtube.com/watch?v=Ipql97gmQjk&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=120">Tutorial video VM Import/Export (2)</a><br>
        <a href="https://aws.amazon.com/vi/storagegateway/">Documentation: AWS Storage Gateway</a><br>
        <a href="https://000014.awsfcaj.com/">Workshop: VM Import/Export</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Results Achieved</h3>

<ul>
  <li><strong>Data Backup and Recovery with AWS Backup:</strong> Learned and practiced creating Backup Vaults and Backup Plans, configuring backup schedules and retention policies, and understanding the process of verifying backups and restoring data on AWS.</li>

  <li><strong>AWS Storage Gateway Implementation:</strong> Gained an understanding of how File Gateway connects on-premises environments to AWS, how to create File Shares, and how Amazon S3 serves as the underlying storage service. Explored methods for verifying data access from an on-premises environment.</li>

  <li><strong>Data Management with Amazon S3:</strong> Practiced creating S3 Buckets, uploading and downloading objects, configuring Bucket Policies, and enabling Versioning. Understood how Lifecycle Policies support data lifecycle management and storage cost optimization.</li>

  <li><strong>AWS Storage Services:</strong> Expanded knowledge of S3 Storage Classes, S3 Access Points, Amazon S3 Glacier, AWS Snow Family, data encryption, CORS configuration, and static website hosting using Amazon S3.</li>

  <li><strong>Backup Automation and Monitoring:</strong> Explored how AWS Backup, AWS CloudFormation, Amazon SNS, AWS Lambda, and Amazon CloudWatch can be integrated to schedule backups, deliver notifications, test data restoration, and monitor execution logs.</li>

  <li><strong>Virtual Machine Migration with VM Import/Export:</strong> Learned the process of preparing virtual machines using VMware Workstation, uploading virtual machine files to Amazon S3, importing virtual machines into AWS, and launching EC2 instances from AMIs. Also explored the process of exporting virtual machines from AWS to local environments.</li>

  <li><strong>Practical Skills:</strong> Improved skills in managing cloud storage resources, configuring access permissions, verifying backup and recovery operations, monitoring service status, and cleaning up AWS resources after hands-on exercises.</li>
</ul>

<p><strong>Summary:</strong> By the end of the third internship week, I had strengthened my knowledge and practical skills in AWS storage, data backup, and recovery. Through exploring Amazon S3, AWS Storage Gateway, AWS Backup, and VM Import/Export, I gained a deeper understanding of data management, hybrid cloud connectivity, and data protection workflows. These experiences provided a foundation for studying and implementing more advanced cloud solutions in the following weeks.</p>
