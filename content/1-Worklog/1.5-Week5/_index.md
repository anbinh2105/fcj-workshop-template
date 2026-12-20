---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

<h3>Week 5 Objectives (02/11/2026 - 06/11/2026)</h3>

<ul>
  <li>Explore and practice AWS resource management using tags and AWS Resource Groups.</li>
  <li>Deepen knowledge of AWS IAM, identity management, and least-privilege access control.</li>
  <li>Practice restricting access with IAM Permission Boundaries and encrypting data with AWS KMS.</li>
  <li>Build access control policies based on IP address and time.</li>
  <li>Practice granting applications access to AWS services through IAM roles without access keys.</li>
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
        <strong>Managing resources with Tags and Resource Groups</strong><br>
        - Explore tags and AWS Resource Groups.<br>
        - Provision an EC2 instance and assign resource tags.<br>
        - Practice managing, categorizing, and filtering resources by tag.<br>
        - Use tags through the AWS Management Console and AWS CLI.<br>
        - Create a Resource Group for centralized resource management.<br>
        - Verify and clean up resources after the lab.
      </td>
      <td>02/11/2026</td>
      <td>02/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=ZQsPVBH8m78&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=171">Tutorial video Tags and Resource Groups (1)</a><br>
        <a href="https://www.youtube.com/watch?v=igwP7gx91Cs&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=176">Tutorial video Tags and Resource Groups (2)</a><br>
        <a href="https://000027.awsfcaj.com/">Workshop: Tags and Resource Groups</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Managing EC2 access using Resource Tags and AWS IAM</strong><br>
        - Create an IAM user, IAM policy, and IAM role.<br>
        - Configure access according to the principle of least privilege.<br>
        - Practice switching roles and checking EC2 access in the Tokyo and Northern Virginia Regions.<br>
        - Test EC2 instance creation under resource tag conditions.<br>
        - Verify tag editing permissions and IAM policy effectiveness.<br>
        - Clean up resources after the lab.
      </td>
      <td>03/11/2026</td>
      <td>03/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=XXjEpIRWJBk&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=178">Tutorial video Resource Tags and IAM (1)</a><br>
        <a href="https://www.youtube.com/watch?v=tyErYMeiZEM&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=186">Tutorial video Resource Tags and IAM (2)</a><br>
        <a href="https://aws.amazon.com/vi/iam/">Documentation: AWS IAM</a><br>
        <a href="https://000028.awsfcaj.com/">Workshop: Resource Tags and IAM</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Managing permissions with IAM Permission Boundaries</strong><br>
        - Create an IAM user, IAM role, and IAM policy.<br>
        - Configure a Permission Boundary to restrict access permissions.<br>
        - Test and assess access control effectiveness.<br><br>
        <strong>Encrypting data with AWS KMS</strong><br>
        - Create and configure a KMS encryption key.<br>
        - Configure data encryption on Amazon S3.<br>
        - Check data access permissions and CloudTrail logs.<br>
        - Clean up resources after the lab.
      </td>
      <td>04/11/2026</td>
      <td>04/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=MDDYZKU4i6Y&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=187">Tutorial video IAM Permission Boundary (1)</a><br>
        <a href="https://www.youtube.com/watch?v=nXd5FtaYU2A&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=190">Tutorial video IAM Permission Boundary (2)</a><br>
        <a href="https://aws.amazon.com/vi/blogs/security/when-and-where-to-use-iam-permissions-boundaries">AWS Blog – IAM Permissions Boundaries</a><br>
        <a href="https://www.youtube.com/watch?v=XPUfX9proJg&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=191">Tutorial video AWS KMS (1)</a><br>
        <a href="https://www.youtube.com/watch?v=_EydymVG6UI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=201">Tutorial video AWS KMS (2)</a><br>
        <a href="https://000030.awsfcaj.com/">Workshop: IAM Permission Boundary</a><br>
        <a href="https://000033.awsfcaj.com/">Workshop: AWS KMS</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Controlling AWS IAM access by IP address and time</strong><br>
        - Create an IAM group, IAM user, and admin role.<br>
        - Configure an IAM policy restricting access by IP address and time.<br>
        - Practice switching roles under the configured conditions.<br>
        - Test and assess the security policy's effectiveness.<br>
        - Clean up resources after the lab.
      </td>
      <td>05/11/2026</td>
      <td>05/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=ptog1aBHeko&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=202">Tutorial video IAM by IP and time (1)</a><br>
        <a href="https://www.youtube.com/watch?v=4aGhx5J46Yc&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=209">Tutorial video IAM by IP and time (2)</a><br>
        <a href="https://www.ducxinh.com/techblog/huong-dan-chi-tiet-tao-iam-policy-tren-aws:-bao-mat-va-quan-ly-quyen-truy-cap">Guide IAM Policy</a><br>
        <a href="https://000044.awsfcaj.com/">Workshop: IAM by IP and time</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Granting applications AWS service access through IAM roles</strong><br>
        - Explore IAM roles and EC2 instance profiles.<br>
        - Create an IAM policy and IAM role for an EC2 instance.<br>
        - Attach the IAM role to the EC2 instance.<br>
        - Test AWS service access without using access keys.<br>
        - Verify access control effectiveness and clean up resources.
      </td>
      <td>06/11/2026</td>
      <td>06/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=jk4dr_DYxWs&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=210">Tutorial video IAM Role for applications (1)</a><br>
        <a href="https://www.youtube.com/watch?v=wl4wIo7UR9Y&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=216">Tutorial video IAM Role for applications (2)</a><br>
        <a href="https://aws.amazon.com/vi/blogs/security/how-to-use-the-passrole-permission-with-iam-roles/">AWS Blog – IAM PassRole</a><br>
        <a href="https://000048.awsfcaj.com/">Workshop: IAM Role for applications</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Results Achieved</h3>

<ul>
  <li><strong>Resource Management with Tags and Resource Groups:</strong> Learned and practiced tagging EC2 instances, categorizing, searching, and managing AWS resources through the AWS Management Console and AWS CLI. Understood how AWS Resource Groups helps organize and centrally manage cloud resources.</li>

  <li><strong>Access Management with AWS IAM:</strong> Strengthened knowledge of IAM Users, Groups, Roles, and Policies. Explored the Principle of Least Privilege and practiced controlling EC2 access based on Resource Tags and AWS Regions.</li>

  <li><strong>Permission Restrictions with IAM Permissions Boundaries:</strong> Understood how Permissions Boundaries define the maximum permissions available to IAM Users and Roles. Practiced configuring and evaluating access control policies.</li>

  <li><strong>Data Encryption with AWS KMS:</strong> Learned how to create and manage KMS encryption keys, configure encryption for Amazon S3, verify data access permissions, and review related events through AWS CloudTrail.</li>

  <li><strong>Conditional Access Control:</strong> Practiced creating IAM Policies with IP address and time-based conditions. Explored how to use Switch Role to test access permissions under different conditions.</li>

  <li><strong>Application Access Using IAM Roles:</strong> Learned and practiced using EC2 Instance Profiles to attach IAM Roles to EC2 instances, allowing applications to access AWS services with temporary credentials without storing long-term Access Keys.</li>

  <li><strong>Practical Security Skills:</strong> Improved skills in configuring IAM Policies, testing access permissions, evaluating authorization rules, and applying AWS security best practices to resource management.</li>
</ul>

<p><strong>Summary:</strong> By the end of the fifth internship week, I had strengthened my knowledge of resource management, identity security, and access control on AWS. Through hands-on activities involving Resource Tags, AWS IAM, Permissions Boundaries, and AWS KMS, I gained a deeper understanding of applying the Principle of Least Privilege, protecting data, and securely granting application permissions. These skills provide an important foundation for building cloud systems with effective resource management and access control.</p>
