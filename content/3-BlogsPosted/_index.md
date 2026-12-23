---
title: "Published Blogs"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

<h2>Published Technical Blog Posts</h2>

<p>
  During the First Cloud Journey program,
  I explored and shared knowledge about AWS,
  Data Engineering, and cloud-based data processing solutions
  through the
  <a href="https://www.facebook.com/groups/awsstudygroupfcj" target="_blank" rel="noopener noreferrer">AWS Study Group</a>
  community.
</p>

<h3>
  <a href="3.1-blog1/">
    Blog 1 - AWS Glue Job Bookmarks: When New Data Arrives, Do We Really Need to Reprocess the Entire Data Lake?
  </a>
</h3>

<p>
  This article introduces <strong>AWS Glue Job Bookmarks</strong>,
  a mechanism for tracking data processing state and supporting
  <strong>Incremental ETL Pipelines</strong>.
  Instead of reading and reprocessing the entire dataset on every run,
  the system can identify and process new or modified data,
  helping reduce the processing workload and optimize computing resources.
</p>

<p>
  The article focuses on comparing <strong>Full Processing</strong>
  and <strong>Incremental Processing</strong>, examining how AWS Glue
  manages Job Bookmarks, combining processing approaches for data sources
  with different update frequencies, and analyzing limitations
  related to duplicate data, consistency, and the ability
  to reprocess historical data.
</p>

<p>
  Through this article, I gained a clearer understanding that Job Bookmarks help
  track data processing progress but do not automatically guarantee
  Exactly-once Processing. Therefore, Data Engineers need to combine
  additional mechanisms such as Deduplication, MERGE INTO, and
  Apache Iceberg to control output data.
</p>

<div style="text-align: center; margin: 24px 0;">
  <img
    src="/fcj-workshop-template/images/3-Blogs/blog1-aws-study-group.png"
    alt="AWS Glue Job Bookmarks article published in the AWS Study Group community"
    style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >

  <p>
    <em>Figure 3.1. The AWS Glue Job Bookmarks article shared with the AWS Study Group community.</em>
  </p>
</div>

<p>
  <strong>Article link:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2371162653648693/?rdid=c0VWZr9fvxUgPJxe#" target="_blank" rel="noopener noreferrer">
    View the AWS Glue Job Bookmarks article on AWS Study Group
  </a>
</p>

<h3><a href="3.2-blog2/">Blog 2 – AWS GLUE DATA QUALITY | THE DATA IS ON S3, BUT IS IT CLEAN ENOUGH TO USE?</a></h3>

<p>This blog introduces AWS Glue Data Quality for checking data quality using DQDL rules, combined with AWS Step Functions, Amazon EventBridge, AWS Lambda, and Amazon SNS for automated orchestration and alerts. It also analyzes how to build a Quality Gate and the limitations of validation rules in ensuring that data is reliable enough before it is used for analysis.</p>
<img src="/fcj-workshop-template/images/3-Blogs/blog2/image5.png" alt="" style="max-width: 100%; height: auto;">

<p>
  <strong style="font-size: 20px;">Article link:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2365986600832965/?rdid=jM96cigRJ5n9d2Xx#"
     target="_blank"
     rel="noopener noreferrer">
    https://web.facebook.com/groups/awsstudygroupfcj/permalink/2365986600832965/?rdid=jM96cigRJ5n9d2Xx#
  </a>
</p>

<p><strong style="font-size: 20px;"></p>


<h3>
  <a href="3.3-blog3/">Blog 3 - AWS STORAGE BLOG | IS STORING EVERYTHING ON AMAZON S3 ACTUALLY CHEAP?</a>
</h3>

<p style="color: #000; font-weight: normal;">
  When building a data pipeline or data lake, Amazon S3 is often a popular choice for data storage due to its scalability, high durability, and seamless integration with a wide range of AWS services. However, as the volume of data grows—particularly with logs, backups, and historical data - storage costs can also increase significantly over time.
</p>

<img src="/fcj-workshop-template/images/3-Blogs/blog3/%E1%BA%A3nh%201.jpg"
     alt="Ảnh 1"
     style="max-width: 100%; height: auto;">

<p>
  <strong style="font-size: 20px;">Article link:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2368193963945562/?rdid=O6NITSEcViMVKzPV#"
     target="_blank"
     rel="noopener noreferrer">
    https://web.facebook.com/groups/awsstudygroupfcj/permalink/2368193963945562/?rdid=O6NITSEcViMVKzPV#
  </a>
</p>

