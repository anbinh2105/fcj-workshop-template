
---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

<h3>Mục tiêu Tuần 6 (09/11/2026 - 13/11/2026)</h3>

<ul>
  <li>Tìm hiểu các dịch vụ cơ sở dữ liệu quan hệ, phi quan hệ và kho dữ liệu trên AWS.</li>
  <li>Thực hành triển khai, kết nối, sao lưu và phục hồi cơ sở dữ liệu với Amazon RDS.</li>
  <li>Tìm hiểu quy trình chuyển đổi cấu trúc và di chuyển cơ sở dữ liệu thông qua AWS DMS và SCT.</li>
  <li>Xây dựng quy trình thu thập, xử lý, phân tích và trực quan hóa dữ liệu bằng các dịch vụ AWS.</li>
  <li>Làm quen với Amazon DynamoDB và thực hành các thao tác quản lý, truy vấn dữ liệu NoSQL.</li>
</ul>

<h3>Các công việc cần triển khai trong tuần này:</h3>

<table>
  <thead>
    <tr>
      <th>THỨ</th>
      <th>NỘI DUNG CÔNG VIỆC THỰC HIỆN</th>
      <th>NGÀY BẮT ĐẦU</th>
      <th>NGÀY KẾT THÚC</th>
      <th>NGUỒN THỰC HIỆN</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2</td>
      <td>
        <strong>MODULE 06 – Dịch vụ cơ sở dữ liệu trên AWS</strong><br>
        - Ôn tập kiến thức cơ sở dữ liệu quan hệ (SQL) và phi quan hệ (NoSQL).<br>
        - Tìm hiểu Amazon RDS và Amazon Aurora.<br>
        - Tìm hiểu Amazon DynamoDB và khả năng mở rộng dữ liệu.<br>
        - Tìm hiểu Amazon Redshift và kho dữ liệu (Data Warehouse).<br>
        - Tìm hiểu Amazon S3 Data Lake và Amazon ElastiCache.<br>
        - So sánh và lựa chọn dịch vụ cơ sở dữ liệu phù hợp với nhu cầu ứng dụng.
      </td>
      <td>09/11/2026</td>
      <td>09/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=OOD2RwWuLRw&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=217">Video Module 06 – Cơ sở dữ liệu AWS (1)</a><br>
        <a href="https://www.youtube.com/watch?v=UvdiRW34aNI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=219">Video Module 06 – Cơ sở dữ liệu AWS (2)</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Triển khai cơ sở dữ liệu với Amazon RDS</strong><br>
        - Tạo VPC, Subnet, Security Group và DB Subnet Group.<br>
        - Khởi tạo EC2 Instance và cơ sở dữ liệu MySQL trên Amazon RDS.<br>
        - Kết nối EC2 với cơ sở dữ liệu RDS.<br>
        - Triển khai ứng dụng và kiểm tra kết nối cơ sở dữ liệu.<br>
        - Thực hành sao lưu và phục hồi dữ liệu (Backup &amp; Restore).<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>10/11/2026</td>
      <td>10/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=B5rOeWQWg1c&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=220">Video hướng dẫn Amazon RDS (1)</a><br>
        <a href="https://www.youtube.com/watch?v=0WiTedZTcpQ&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=228">Video hướng dẫn Amazon RDS (2)</a><br>
        <a href="https://aws.amazon.com/vi/rds/">Tài liệu Amazon RDS</a><br>
        <a href="https://000005.awsfcaj.com/">Workshop Amazon RDS</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Di chuyển cơ sở dữ liệu với AWS DMS và SCT</strong><br>
        - Tìm hiểu AWS Database Migration Service (DMS) và Schema Conversion Tool (SCT).<br>
        - Chuẩn bị cơ sở dữ liệu nguồn SQL Server, Oracle và cơ sở dữ liệu đích Amazon Aurora.<br>
        - Thực hành chuyển đổi cấu trúc cơ sở dữ liệu (Schema Conversion).<br>
        - Cấu hình Migration Task và Endpoint để di chuyển dữ liệu.<br>
        - Kiểm tra kết quả, theo dõi nhật ký và xử lý lỗi di chuyển.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>11/11/2026</td>
      <td>11/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=cxwAOP1379s&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=229">Video hướng dẫn AWS DMS và SCT (1)</a><br>
        <a href="https://www.youtube.com/watch?v=MU8XHe3OoxQ&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=245">Video hướng dẫn AWS DMS và SCT (2)</a><br>
        <a href="https://aws.amazon.com/vi/video/watch/f65d408af9b/">Video AWS – Di chuyển cơ sở dữ liệu</a><br>
        <a href="https://000043.awsfcaj.com/">Workshop AWS DMS và SCT</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Xây dựng quy trình xử lý và phân tích dữ liệu trên AWS</strong><br>
        - Tạo S3 Bucket và Kinesis Data Firehose để thu thập dữ liệu.<br>
        - Sử dụng AWS Glue Crawler để lập danh mục dữ liệu.<br>
        - Thực hành xử lý, chuyển đổi và lưu trữ dữ liệu trên Amazon S3.<br>
        - Truy vấn và phân tích dữ liệu bằng Amazon Athena.<br>
        - Trực quan hóa dữ liệu bằng Amazon QuickSight.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>12/11/2026</td>
      <td>12/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=uYCW51_pBBA&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=246">Video hướng dẫn phân tích dữ liệu AWS (1)</a><br>
        <a href="https://www.youtube.com/watch?v=r9NehOtENWQ&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=256">Video hướng dẫn phân tích dữ liệu AWS (2)</a><br>
        <a href="https://aws.amazon.com/vi/big-data/datalakes-and-analytics/">Tài liệu AWS Data Lakes &amp; Analytics</a><br>
        <a href="https://000035.awsfcaj.com/">Workshop xử lý và phân tích dữ liệu</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>LAB 39 – Amazon DynamoDB Immersion – Làm quen với Amazon DynamoDB</strong><br>
        - Tìm hiểu cơ sở dữ liệu NoSQL và kiến trúc DynamoDB.<br>
        - Tạo DynamoDB Table và tải dữ liệu mẫu.<br>
        - Thực hành thêm, sửa, xóa và truy vấn dữ liệu bằng AWS CLI và AWS Management Console.
      </td>
      <td>13/11/2026</td>
      <td>13/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=w5bqLYPv6DA&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=257">Video hướng dẫn DynamoDB Immersion (1)</a><br>
        <a href="https://www.youtube.com/watch?v=y26O7E55Yuc&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=261">Video hướng dẫn DynamoDB Immersion (2)</a><br>
        <a href="https://aws.amazon.com/vi/dynamodb/resources/">Tài liệu Amazon DynamoDB</a><br>
        <a href="https://000039.awsfcaj.com/">Workshop DynamoDB Immersion</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Kết Quả Đạt Được</h3>

<ul>
  <li><strong>Kiến thức về cơ sở dữ liệu AWS:</strong> Hiểu được sự khác biệt giữa cơ sở dữ liệu quan hệ (SQL) và phi quan hệ (NoSQL), đồng thời tìm hiểu vai trò và đặc điểm của Amazon RDS, Amazon Aurora, Amazon DynamoDB, Amazon Redshift, Amazon ElastiCache và Amazon S3 Data Lake.</li>

  <li><strong>Triển khai cơ sở dữ liệu với Amazon RDS:</strong> Tìm hiểu và thực hành khởi tạo cơ sở dữ liệu MySQL trên Amazon RDS, cấu hình VPC, Subnet, Security Group và DB Subnet Group. Nắm được cách kết nối EC2 với RDS, kiểm tra truy cập dữ liệu và thực hiện sao lưu, phục hồi cơ sở dữ liệu.</li>

  <li><strong>Di chuyển cơ sở dữ liệu với AWS DMS và SCT:</strong> Tìm hiểu quy trình chuyển đổi cấu trúc cơ sở dữ liệu bằng AWS Schema Conversion Tool và di chuyển dữ liệu bằng AWS Database Migration Service. Thực hành cấu hình Endpoint, Migration Task và theo dõi quá trình di chuyển dữ liệu.</li>

  <li><strong>Xây dựng quy trình phân tích dữ liệu trên AWS:</strong> Tìm hiểu cách kết hợp Amazon S3, Kinesis Data Firehose, AWS Glue Crawler, Amazon Athena và Amazon QuickSight để xây dựng quy trình thu thập, lưu trữ, xử lý, truy vấn và trực quan hóa dữ liệu.</li>

  <li><strong>Thực hành Amazon DynamoDB:</strong> Hiểu được mô hình dữ liệu NoSQL của DynamoDB, cách tạo bảng, tải dữ liệu mẫu và thực hiện các thao tác thêm, sửa, xóa và truy vấn dữ liệu thông qua AWS Management Console và AWS CLI.</li>

  <li><strong>Kỹ năng triển khai và quản lý dữ liệu:</strong> Nâng cao khả năng cấu hình cơ sở dữ liệu, thiết lập kết nối mạng, kiểm tra truy cập, quản lý dữ liệu và tìm hiểu cách lựa chọn dịch vụ phù hợp với từng nhu cầu ứng dụng.</li>
</ul>

<p><strong>Tổng kết:</strong> Sau tuần thực tập thứ sáu, em đã mở rộng kiến thức về các dịch vụ cơ sở dữ liệu và phân tích dữ liệu trên AWS. Thông qua việc tìm hiểu Amazon RDS, AWS DMS, AWS SCT, Amazon DynamoDB và các dịch vụ phân tích dữ liệu, em hiểu rõ hơn quy trình triển khai, quản lý, di chuyển và khai thác dữ liệu trong môi trường Cloud. Những kiến thức này tạo nền tảng để tiếp tục nghiên cứu và xây dựng các hệ thống xử lý, phân tích dữ liệu trong những tuần tiếp theo.</p>
