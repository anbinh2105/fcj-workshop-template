
---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

<h3>Mục tiêu Tuần 5 (26/10/2026 - 30/10/2026)</h3>

<ul>
  <li>Tìm hiểu và triển khai hệ thống lưu trữ Amazon FSx for Windows File Server.</li>
  <li>Nâng cao kỹ năng quản lý dữ liệu, sao chép dữ liệu và tối ưu chi phí lưu trữ trên Amazon S3.</li>
  <li>Tìm hiểu các dịch vụ bảo mật, quản lý danh tính và quyền truy cập trên AWS.</li>
  <li>Thực hành giám sát, đánh giá bảo mật hệ thống với AWS Security Hub.</li>
  <li>Tự động hóa việc bật, tắt EC2 Instance bằng AWS Lambda nhằm tối ưu chi phí sử dụng tài nguyên.</li>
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
        <strong>Amazon FSx for Windows File Server</strong><br>
        - Khởi tạo hệ thống lưu trữ Amazon FSx theo mô hình Multi-AZ.<br>
        - Tạo File Share và kết nối với EC2 Windows.<br>
        - Kiểm tra hiệu suất đọc, ghi dữ liệu.<br>
        - Cấu hình Data Deduplication, Shadow Copies và User Quotas.<br>
        - Thực hành mở rộng dung lượng lưu trữ.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>26/10/2026</td>
      <td>26/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=4tA3kOTx_Eo&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=125">Video hướng dẫn Amazon FSx (1)</a><br>
        <a href="https://www.youtube.com/watch?v=GPi_Bd-GdFI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=136">Video hướng dẫn Amazon FSx (2)</a><br>
        <a href="https://aws.amazon.com/vi/fsx/windows/">Tài liệu Amazon FSx for Windows</a><br>
        <a href="https://000025.awsfcaj.com/">Workshop Amazon FSx</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Làm quen với Amazon S3</strong><br>
        - Tạo S3 Bucket, tải lên và tải xuống dữ liệu.<br>
        - Cấu hình quyền truy cập và quản lý dữ liệu bằng Versioning.<br>
        - Thiết lập Lifecycle Rules để tối ưu chi phí lưu trữ.<br>
        - Cấu hình Cross-Region Replication để sao chép dữ liệu giữa các Region.<br>
        - Tích hợp Amazon CloudFront để phân phối nội dung.<br>
        - Kiểm tra và dọn dẹp tài nguyên sau thực hành.
      </td>
      <td>27/10/2026</td>
      <td>27/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=YPqB11Jhu8g&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=137">Video hướng dẫn Amazon S3 (1)</a><br>
        <a href="https://www.youtube.com/watch?v=_O2mZKeFkGg&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=149">Video hướng dẫn Amazon S3 (2)</a><br>
        <a href="https://000057.awsfcaj.com/">Workshop Amazon S3</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Module 05 – Dịch vụ bảo mật trên AWS</strong><br>
        - Tìm hiểu mô hình trách nhiệm chia sẻ (Shared Responsibility Model).<br>
        - Tìm hiểu AWS IAM và cơ chế quản lý quyền truy cập.<br>
        - Tìm hiểu Amazon Cognito để xác thực người dùng.<br>
        - Tìm hiểu AWS Organizations và AWS IAM Identity Center.<br>
        - Tìm hiểu AWS Key Management Service (KMS) để quản lý khóa mã hóa.<br>
        - Tìm hiểu AWS Security Hub để giám sát và quản lý bảo mật hệ thống.
      </td>
      <td>28/10/2026</td>
      <td>28/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=tsobAlSg19g&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=150">Video Module 05 – Bảo mật AWS (1)</a><br>
        <a href="https://www.youtube.com/watch?v=0SdpD2GPYz4&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=157">Video Module 05 – Bảo mật AWS (2)</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Bắt đầu với AWS Security Hub</strong><br>
        - Tìm hiểu AWS Security Hub và các tiêu chuẩn bảo mật.<br>
        - Kích hoạt và cấu hình AWS Security Hub.<br>
        - Tìm hiểu cơ chế tổng hợp và phân loại cảnh báo bảo mật.<br>
        - Kiểm tra điểm tuân thủ của từng bộ tiêu chuẩn bảo mật.<br>
        - Đánh giá các phát hiện và rủi ro bảo mật trong hệ thống.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>29/10/2026</td>
      <td>29/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=YnLo4MgOXyA&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=158">Video hướng dẫn AWS Security Hub (1)</a><br>
        <a href="https://www.youtube.com/watch?v=jPmjicPl1js&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=160">Video hướng dẫn AWS Security Hub (2)</a><br>
        <a href="https://aws.amazon.com/vi/security-hub/">Tài liệu AWS Security Hub</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Tối ưu chi phí EC2 với Lambda</strong><br>
        - Khởi tạo EC2 Instance và cấu hình hạ tầng mạng.<br>
        - Gán Tag cho EC2 Instance và tạo IAM Role cho Lambda.<br>
        - Tạo Lambda Function tự động bật/tắt EC2 Instance.<br>
        - Kiểm tra trạng thái EC2 và thông báo qua Slack.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>30/10/2026</td>
      <td>30/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=esPRIj_zZSQ&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=161">Video hướng dẫn tối ưu EC2 với Lambda (1)</a><br>
        <a href="https://www.youtube.com/watch?v=HdcBW-eKJWk&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=170">Video hướng dẫn tối ưu EC2 với Lambda (2)</a><br>
        <a href="https://aws.amazon.com/vi/blogs/aws/introducing-aws-lambda-managed-instances-serverless-simplicity-with-ec2-flexibility">AWS Blog – Lambda Managed Instances</a><br>
        <a href="https://000022.awsfcaj.com/">Workshop tối ưu chi phí EC2</a>
      </td>
    </tr>
  </tbody>
</table>
