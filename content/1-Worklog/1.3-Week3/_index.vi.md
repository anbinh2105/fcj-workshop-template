
---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

<h3>Mục tiêu Tuần 3 (19/10/2026 - 23/10/2026)</h3>

<ul>
  <li>Tìm hiểu các dịch vụ lưu trữ, sao lưu và phục hồi dữ liệu trên AWS.</li>
  <li>Thực hành quản lý dữ liệu, cấu hình bảo mật và tối ưu chi phí lưu trữ với Amazon S3.</li>
  <li>Triển khai AWS Storage Gateway để kết nối môi trường On-premise với AWS.</li>
  <li>Xây dựng quy trình sao lưu tự động, thiết lập thông báo và kiểm thử khả năng khôi phục dữ liệu với AWS Backup.</li>
  <li>Tìm hiểu và thực hành di chuyển máy ảo giữa môi trường Local và AWS thông qua VM Import/Export.</li>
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
        <strong>Sao lưu và phục hồi dữ liệu với AWS Backup</strong><br>
        - Tạo Backup Vault và Backup Plan.<br>
        - Thiết lập chính sách sao lưu và thời gian lưu trữ.<br>
        - Kiểm tra khả năng sao lưu và khôi phục dữ liệu.<br><br>
        <strong>Triển khai AWS Storage Gateway</strong><br>
        - Tạo S3 Bucket và EC2 Instance.<br>
        - Triển khai File Storage Gateway và tạo File Share.<br>
        - Kiểm tra kết nối File Share từ môi trường On-premise.<br>
        - Dọn dẹp tài nguyên sau thực hành.
      </td>
      <td>19/10/2026</td>
      <td>19/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=7r_-MnOO64s&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=81">Video hướng dẫn AWS Backup</a><br>
        <a href="https://aws.amazon.com/vi/backup/">Tài liệu AWS Backup</a><br>
        <a href="https://www.youtube.com/watch?v=xVrhpe8OpVU&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=87">Video hướng dẫn AWS Storage Gateway</a><br>
        <a href="https://aws.amazon.com/vi/storagegateway/">Tài liệu AWS Storage Gateway</a><br>
        <a href="https://000013.awsfcaj.com/">Workshop AWS Backup</a><br>
        <a href="https://000024.awsfcaj.com/">Workshop AWS Storage Gateway</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Làm quen với Amazon S3</strong><br>
        - Tạo S3 Bucket, tải lên và tải xuống dữ liệu.<br>
        - Cấu hình quyền truy cập và Bucket Policy.<br>
        - Thiết lập Versioning để quản lý phiên bản dữ liệu.<br>
        - Tìm hiểu Lifecycle Policy và tối ưu chi phí lưu trữ.<br>
        - Tìm hiểu tích hợp Amazon CloudFront để phân phối nội dung.<br>
        - Kiểm tra và dọn dẹp tài nguyên sau thực hành.
      </td>
      <td>20/10/2026</td>
      <td>20/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=7kmhQLYkrnI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=90">Video hướng dẫn Amazon S3 (1)</a><br>
        <a href="https://000057.awsfcaj.com/">Workshop Amazon S3</a><br>
        <a href="https://www.youtube.com/watch?v=vvFaLmtNtEM&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=102">Video hướng dẫn Amazon S3 (2)</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Module 04 – Dịch vụ lưu trữ trên AWS</strong><br>
        - Tìm hiểu Amazon S3, Access Point, Storage Classes và quản lý khóa mã hóa.<br>
        - Tìm hiểu cách triển khai Static Website, cấu hình CORS và tối ưu hiệu suất S3.<br>
        - Tìm hiểu Amazon S3 Glacier và lưu trữ dữ liệu dài hạn.<br>
        - Tìm hiểu AWS Snow Family và AWS Storage Gateway.<br>
        - Tìm hiểu AWS Backup và cơ chế sao lưu, phục hồi dữ liệu.
      </td>
      <td>21/10/2026</td>
      <td>21/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=hsCfP0IxoaM&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=103">Video Module 04 – Dịch vụ lưu trữ (1)</a><br>
        <a href="https://www.youtube.com/watch?v=YXn8Q_Hpsu4&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=107">Video Module 04 – Dịch vụ lưu trữ (2)</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Triển khai AWS Backup cho hệ thống</strong><br>
        - Tìm hiểu AWS Backup và cơ chế sao lưu, phục hồi dữ liệu.<br>
        - Tạo S3 Bucket và triển khai hạ tầng bằng AWS CloudFormation.<br>
        - Tạo Backup Vault, Backup Plan và thiết lập lịch sao lưu tự động.<br>
        - Cấu hình thông báo qua Amazon SNS.<br>
        - Kiểm thử khôi phục dữ liệu bằng AWS Lambda và kiểm tra nhật ký CloudWatch.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>22/10/2026</td>
      <td>22/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=IHxgFMlL3y8&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=107">Video hướng dẫn AWS Backup (1)</a><br>
        <a href="https://www.youtube.com/watch?v=lRbXC9UXqdo&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=112">Video hướng dẫn AWS Backup (2)</a><br>
        <a href="https://aws.amazon.com/vi/blogs/aws/aws-backup-automate-and-centrally-manage-your-backups/">AWS Blog – AWS Backup</a><br>
        <a href="https://000013.awsfcaj.com/">Workshop AWS Backup</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>VM Import/Export</strong><br>
        - Chuẩn bị máy ảo bằng VMware Workstation.<br>
        - Tải máy ảo lên Amazon S3 và Import vào AWS.<br>
        - Triển khai EC2 Instance từ AMI.<br>
        - Thực hành Export máy ảo từ EC2 và AMI.
      </td>
      <td>23/10/2026</td>
      <td>23/10/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=Yr6oD4btfZg&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=113">Video hướng dẫn VM Import/Export (1)</a><br>
        <a href="https://www.youtube.com/watch?v=Ipql97gmQjk&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=120">Video hướng dẫn VM Import/Export (2)</a><br>
        <a href="https://aws.amazon.com/vi/storagegateway/">Tài liệu AWS Storage Gateway</a><br>
        <a href="https://000014.awsfcaj.com/">Workshop VM Import/Export</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Kết Quả Đạt Được</h3>

<ul>
  <li><strong>Sao lưu và phục hồi dữ liệu với AWS Backup:</strong> Tìm hiểu và thực hành tạo Backup Vault, Backup Plan, thiết lập lịch sao lưu và chính sách lưu trữ. Nắm được quy trình kiểm tra bản sao lưu và khôi phục dữ liệu trên AWS.</li>

  <li><strong>Triển khai AWS Storage Gateway:</strong> Hiểu được cách kết nối môi trường On-premise với AWS thông qua File Gateway, tạo File Share và sử dụng Amazon S3 làm nơi lưu trữ dữ liệu. Tìm hiểu phương pháp kiểm tra khả năng truy cập dữ liệu từ môi trường On-premise.</li>

  <li><strong>Quản lý dữ liệu với Amazon S3:</strong> Thực hành tạo S3 Bucket, tải lên và tải xuống dữ liệu, cấu hình Bucket Policy và Versioning. Hiểu được vai trò của Lifecycle Policy trong quản lý vòng đời dữ liệu và tối ưu chi phí lưu trữ.</li>

  <li><strong>Kiến thức về các dịch vụ lưu trữ AWS:</strong> Mở rộng hiểu biết về S3 Storage Classes, S3 Access Points, Amazon S3 Glacier, AWS Snow Family, mã hóa dữ liệu, CORS và khả năng triển khai Static Website trên Amazon S3.</li>

  <li><strong>Tự động hóa sao lưu và giám sát:</strong> Tìm hiểu cách kết hợp AWS Backup, AWS CloudFormation, Amazon SNS, AWS Lambda và Amazon CloudWatch để thiết lập lịch sao lưu, gửi thông báo, kiểm thử khôi phục dữ liệu và theo dõi nhật ký thực thi.</li>

  <li><strong>Di chuyển máy ảo với VM Import/Export:</strong> Tìm hiểu quy trình chuẩn bị máy ảo trên VMware Workstation, đưa dữ liệu máy ảo lên Amazon S3, nhập máy ảo vào AWS và triển khai EC2 Instance từ AMI. Đồng thời, tìm hiểu cách xuất máy ảo từ AWS về môi trường Local.</li>

  <li><strong>Kỹ năng thực hành:</strong> Nâng cao khả năng quản lý tài nguyên lưu trữ, cấu hình quyền truy cập, kiểm tra quá trình sao lưu và khôi phục, theo dõi trạng thái dịch vụ và dọn dẹp tài nguyên sau khi thực hành.</li>
</ul>

<p><strong>Tổng kết:</strong> Sau tuần thực tập thứ ba, em đã củng cố kiến thức và kỹ năng thực hành về lưu trữ, sao lưu và phục hồi dữ liệu trên AWS. Thông qua việc tìm hiểu Amazon S3, AWS Storage Gateway, AWS Backup và VM Import/Export, em hiểu rõ hơn cách quản lý dữ liệu, kết nối môi trường On-premise với AWS và triển khai các quy trình bảo vệ dữ liệu. Đây là nền tảng để tiếp tục nghiên cứu và xây dựng các giải pháp Cloud trong những tuần tiếp theo.</p>
