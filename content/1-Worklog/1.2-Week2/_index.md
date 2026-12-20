---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

<h3>Week 2 Objectives (12/10/2026 - 16/10/2026)</h3>

<ul>
  <li>Improve knowledge of managing, operating, and backing up data on Amazon EC2.</li>
  <li>Learn about and practice deploying a Hybrid DNS architecture with Amazon Route 53.</li>
  <li>Build network infrastructure and connect multiple VPCs through AWS Transit Gateway.</li>
  <li>Learn about compute and storage services and automatic scaling mechanisms on AWS.</li>
</ul>

<h3>Tasks to be carried out this week:</h3>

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
        <strong>Amazon EC2 – EC2 Management and Operations</strong><br>
        - Practice managing Amazon EBS volumes.<br>
        - Learn how to back up and restore data using Snapshots.<br>
        - Practice managing the EC2 instance lifecycle.<br>
        - Check and clean up resources after the lab.
      </td>
      <td>12/10/2026</td>
      <td>12/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=xl0hyM6qHgw&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=37">Amazon EC2 tutorial video (1)</a><br>
        <a href="https://www.youtube.com/watch?v=cAcCplBJ210&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=43">Amazon EC2 tutorial video (2)</a><br>
        <a href="https://000003.awsfcaj.com/">Workshop Amazon EC2</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Set Up Hybrid DNS with Amazon Route 53</strong><br>
        - Learn about the Hybrid DNS architecture between the local environment and Amazon VPC.<br>
        - Provision infrastructure using CloudFormation and configure Security Groups.<br>
        - Deploy Microsoft Active Directory (AD).<br>
        - Configure Route 53 Inbound Endpoints, Outbound Endpoints, and Resolver Rules.<br>
        - Test DNS name resolution between the two environments.<br>
        - Clean up resources after the lab.
      </td>
      <td>13/10/2026</td>
      <td>13/10/2026</td>
      <td>
        <a href="https://000010.awsfcaj.com/">Workshop Hybrid DNS</a><br>
        <a href="https://www.youtube.com/watch?v=FGicpWOmMDI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=45">Hybrid DNS tutorial video</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Set Up AWS Transit Gateway – Prepare Network Infrastructure</strong><br>
        - Learn about AWS Transit Gateway functions and architecture.<br>
        - Create VPCs, Subnets, and EC2 instances.<br>
        - Configure Security Groups and Route Tables.
      </td>
      <td>14/10/2026</td>
      <td>14/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=ybLa49z7FFg&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=65">AWS Transit Gateway tutorial video</a><br>
        <a href="https://aws.amazon.com/vi/transit-gateway/faqs/">AWS Transit Gateway FAQs</a><br>
        <a href="https://000020.awsfcaj.com/">Workshop AWS Transit Gateway</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Set Up AWS Transit Gateway – Deploy Transit Gateway</strong><br>
        - Create an AWS Transit Gateway.<br>
        - Set up Transit Gateway Attachments to connect VPCs.<br>
        - Configure Transit Gateway Route Tables and routing between VPCs.<br>
        - Test connectivity between EC2 instances.<br>
        - Clean up resources after the lab.
      </td>
      <td>15/10/2026</td>
      <td>15/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=wKQ6OuciBk4&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=69">Transit Gateway tutorial video (1)</a><br>
        <a href="https://www.youtube.com/watch?v=QSXgL2KodQI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=70">Transit Gateway tutorial video (2)</a><br>
        <a href="https://000020.awsfcaj.com/">Workshop AWS Transit Gateway</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Module 03 – AWS Compute Services</strong><br>
        - Learn about Amazon EC2, instance types, AMIs, Key Pairs, and backup mechanisms.<br>
        - Learn about Amazon EBS, Instance Store, User Data, and Metadata.<br>
        - Learn about automatic scaling with EC2 Auto Scaling.<br>
        - Learn about Amazon EFS and Amazon FSx storage services.<br>
        - Learn about Amazon Lightsail and AWS Application Migration Service (MGN).
      </td>
      <td>16/10/2026</td>
      <td>16/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=-t5h4N6vfBs&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=72">Module 03 Video – AWS Compute Services</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Results Achieved</h3>

<ul>
  <li><strong>Amazon EC2 Management and Operations:</strong> Improved skills in managing the EC2 instance lifecycle, configuring Amazon EBS volumes, and understanding data backup and recovery using EBS Snapshots.</li>

  <li><strong>Hybrid DNS Implementation:</strong> Gained an understanding of Hybrid DNS architecture between local environments and AWS VPCs. Explored how Amazon Route 53 Resolver Inbound Endpoints, Outbound Endpoints, and Resolver Rules enable DNS resolution across different environments.</li>

  <li><strong>AWS Network Infrastructure Preparation:</strong> Learned how to organize VPCs, Subnets, Security Groups, and Route Tables to establish network infrastructure for multi-VPC connectivity.</li>

  <li><strong>AWS Transit Gateway Hands-on Practice:</strong> Practiced configuring Transit Gateway, VPC Attachments, and Transit Gateway Route Tables to establish routing between VPCs and verify connectivity between EC2 instances.</li>

  <li><strong>Compute and Storage Services:</strong> Expanded knowledge of Amazon EC2, EBS, Instance Store, EC2 Auto Scaling, Amazon EFS, Amazon FSx, Amazon Lightsail, and AWS Application Migration Service.</li>

  <li><strong>Deployment and Troubleshooting Skills:</strong> Developed practical skills in configuring AWS network resources, testing connectivity, validating DNS resolution, and cleaning up AWS resources after completing hands-on exercises.</li>
</ul>

<p><strong>Summary:</strong> By the end of the second internship week, I had strengthened my knowledge of Amazon EC2 management and gained a deeper understanding of AWS networking through Hybrid DNS and Transit Gateway. I also expanded my knowledge of compute, storage, and auto-scaling services, providing a foundation for implementing more advanced cloud architectures in the following weeks.</p>
