
---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

<h3>Mục tiêu Tuần 2 (12/10/2026 - 16/10/2026)</h3>

<ul>
  <li>Nâng cao kiến thức về quản lý, vận hành và sao lưu dữ liệu trên Amazon EC2.</li>
  <li>Tìm hiểu và thực hành triển khai mô hình Hybrid DNS với Amazon Route 53.</li>
  <li>Xây dựng hạ tầng mạng và kết nối nhiều VPC thông qua AWS Transit Gateway.</li>
  <li>Tìm hiểu các dịch vụ tính toán, lưu trữ và cơ chế tự động mở rộng trên AWS.</li>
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
        <strong>Amazon EC2 – Quản lý và vận hành EC2</strong><br>
        - Thực hành quản lý ổ đĩa Amazon EBS.<br>
        - Tìm hiểu cách sao lưu và khôi phục dữ liệu bằng Snapshot.<br>
        - Thực hành quản lý vòng đời EC2 Instance.<br>
        - Kiểm tra và dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>12/10/2026</td>
      <td>12/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=xl0hyM6qHgw&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=37">Video hướng dẫn Amazon EC2 (1)</a><br>
        <a href="https://www.youtube.com/watch?v=cAcCplBJ210&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=43">Video hướng dẫn Amazon EC2 (2)</a><br>
        <a href="https://000003.awsfcaj.com/">Workshop Amazon EC2</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Thiết lập Hybrid DNS với Amazon Route 53</strong><br>
        - Tìm hiểu mô hình Hybrid DNS giữa môi trường Local và Amazon VPC.<br>
        - Khởi tạo hạ tầng bằng CloudFormation và cấu hình Security Group.<br>
        - Triển khai Microsoft Active Directory (AD).<br>
        - Cấu hình Route 53 Inbound Endpoint, Outbound Endpoint và Resolver Rules.<br>
        - Kiểm tra khả năng phân giải tên miền giữa hai môi trường.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>13/10/2026</td>
      <td>13/10/2026</td>
      <td>
        <a href="https://000010.awsfcaj.com/">Workshop Hybrid DNS</a><br>
        <a href="https://www.youtube.com/watch?v=FGicpWOmMDI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=45">Video hướng dẫn Hybrid DNS</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Thiết lập AWS Transit Gateway – Chuẩn bị hạ tầng mạng</strong><br>
        - Tìm hiểu chức năng và kiến trúc AWS Transit Gateway.<br>
        - Khởi tạo các VPC, Subnet và EC2 Instance.<br>
        - Cấu hình Security Group và Route Table.
      </td>
      <td>14/10/2026</td>
      <td>14/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=ybLa49z7FFg&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=65">Video hướng dẫn AWS Transit Gateway</a><br>
        <a href="https://aws.amazon.com/vi/transit-gateway/faqs/">AWS Transit Gateway FAQs</a><br>
        <a href="https://000020.awsfcaj.com/">Workshop AWS Transit Gateway</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Thiết lập AWS Transit Gateway – Triển khai Transit Gateway</strong><br>
        - Khởi tạo AWS Transit Gateway.<br>
        - Thiết lập Transit Gateway Attachments để kết nối các VPC.<br>
        - Cấu hình Transit Gateway Route Table và định tuyến giữa các VPC.<br>
        - Kiểm tra khả năng kết nối giữa các EC2 Instance.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>15/10/2026</td>
      <td>15/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=wKQ6OuciBk4&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=69">Video hướng dẫn Transit Gateway (1)</a><br>
        <a href="https://www.youtube.com/watch?v=QSXgL2KodQI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=70">Video hướng dẫn Transit Gateway (2)</a><br>
        <a href="https://000020.awsfcaj.com/">Workshop AWS Transit Gateway</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Module 03 – Dịch vụ tính toán trên AWS</strong><br>
        - Tìm hiểu Amazon EC2, các loại Instance, AMI, Key Pair và cơ chế sao lưu.<br>
        - Tìm hiểu Amazon EBS, Instance Store, User Data và Metadata.<br>
        - Tìm hiểu cơ chế tự động mở rộng với EC2 Auto Scaling.<br>
        - Tìm hiểu dịch vụ lưu trữ Amazon EFS và Amazon FSx.<br>
        - Tìm hiểu Amazon Lightsail và AWS Application Migration Service (MGN).
      </td>
      <td>16/10/2026</td>
      <td>16/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=-t5h4N6vfBs&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=72">Video Module 03 – Dịch vụ tính toán AWS</a>
      </td>
    </tr>
  </tbody>
</table>
