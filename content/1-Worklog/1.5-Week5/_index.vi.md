
---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

<h3>Mục tiêu Tuần 5 (02/11/2026 - 06/11/2026)</h3>

<ul>
  <li>Tìm hiểu và thực hành quản lý tài nguyên AWS thông qua Tag và AWS Resource Groups.</li>
  <li>Nâng cao kiến thức về AWS IAM, quản lý danh tính và kiểm soát quyền truy cập theo nguyên tắc đặc quyền tối thiểu.</li>
  <li>Thực hành giới hạn quyền truy cập bằng IAM Permission Boundary và mã hóa dữ liệu với AWS KMS.</li>
  <li>Xây dựng chính sách kiểm soát quyền truy cập theo địa chỉ IP và thời gian.</li>
  <li>Thực hành cấp quyền cho ứng dụng truy cập các dịch vụ AWS thông qua IAM Role mà không cần sử dụng Access Key.</li>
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
        <strong>Quản lý tài nguyên bằng Tag và Resource Groups</strong><br>
        - Tìm hiểu Tag và AWS Resource Groups.<br>
        - Khởi tạo EC2 Instance và gán Tag cho tài nguyên.<br>
        - Thực hành quản lý, phân loại và lọc tài nguyên theo Tag.<br>
        - Sử dụng Tag thông qua AWS Management Console và AWS CLI.<br>
        - Tạo Resource Group để quản lý tập trung các tài nguyên.<br>
        - Kiểm tra và dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>02/11/2026</td>
      <td>02/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=ZQsPVBH8m78&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=171">Video hướng dẫn Tag và Resource Groups (1)</a><br>
        <a href="https://www.youtube.com/watch?v=igwP7gx91Cs&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=176">Video hướng dẫn Tag và Resource Groups (2)</a><br>
        <a href="https://000027.awsfcaj.com/">Workshop Tag và Resource Groups</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Quản lý quyền truy cập EC2 bằng Resource Tag và AWS IAM</strong><br>
        - Tạo IAM User, IAM Policy và IAM Role.<br>
        - Thiết lập quyền truy cập theo nguyên tắc đặc quyền tối thiểu.<br>
        - Thực hành Switch Role và kiểm tra quyền truy cập EC2 tại Region Tokyo và North Virginia.<br>
        - Kiểm thử tạo EC2 Instance theo điều kiện Resource Tag.<br>
        - Kiểm tra quyền chỉnh sửa Tag và tính hiệu quả của IAM Policy.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>03/11/2026</td>
      <td>03/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=XXjEpIRWJBk&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=178">Video hướng dẫn Resource Tag và IAM (1)</a><br>
        <a href="https://www.youtube.com/watch?v=tyErYMeiZEM&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=186">Video hướng dẫn Resource Tag và IAM (2)</a><br>
        <a href="https://aws.amazon.com/vi/iam/">Tài liệu AWS IAM</a><br>
        <a href="https://000028.awsfcaj.com/">Workshop Resource Tag và IAM</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Quản lý quyền với IAM Permission Boundary</strong><br>
        - Tạo IAM User, IAM Role và IAM Policy.<br>
        - Thiết lập Permission Boundary để giới hạn quyền truy cập.<br>
        - Kiểm tra và đánh giá hiệu quả phân quyền.<br><br>
        <strong>Mã hóa dữ liệu với AWS KMS</strong><br>
        - Tạo và cấu hình khóa mã hóa KMS.<br>
        - Thiết lập mã hóa dữ liệu trên Amazon S3.<br>
        - Kiểm tra quyền truy cập dữ liệu và nhật ký CloudTrail.<br>
        - Dọn dẹp tài nguyên sau thực hành.
      </td>
      <td>04/11/2026</td>
      <td>04/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=MDDYZKU4i6Y&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=187">Video hướng dẫn IAM Permission Boundary (1)</a><br>
        <a href="https://www.youtube.com/watch?v=nXd5FtaYU2A&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=190">Video hướng dẫn IAM Permission Boundary (2)</a><br>
        <a href="https://aws.amazon.com/vi/blogs/security/when-and-where-to-use-iam-permissions-boundaries">AWS Blog – IAM Permissions Boundaries</a><br>
        <a href="https://www.youtube.com/watch?v=XPUfX9proJg&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=191">Video hướng dẫn AWS KMS (1)</a><br>
        <a href="https://www.youtube.com/watch?v=_EydymVG6UI&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=201">Video hướng dẫn AWS KMS (2)</a><br>
        <a href="https://000030.awsfcaj.com/">Workshop IAM Permission Boundary</a><br>
        <a href="https://000033.awsfcaj.com/">Workshop AWS KMS</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Kiểm soát quyền truy cập AWS IAM theo địa chỉ IP và thời gian</strong><br>
        - Tạo IAM Group, IAM User và Admin Role.<br>
        - Cấu hình IAM Policy giới hạn quyền truy cập theo địa chỉ IP và thời gian.<br>
        - Thực hành Switch Role với các điều kiện đã thiết lập.<br>
        - Kiểm tra và đánh giá hiệu quả của chính sách bảo mật.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>05/11/2026</td>
      <td>05/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=ptog1aBHeko&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=202">Video hướng dẫn IAM theo IP và thời gian (1)</a><br>
        <a href="https://www.youtube.com/watch?v=4aGhx5J46Yc&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=209">Video hướng dẫn IAM theo IP và thời gian (2)</a><br>
        <a href="https://www.ducxinh.com/techblog/huong-dan-chi-tiet-tao-iam-policy-tren-aws:-bao-mat-va-quan-ly-quyen-truy-cap">Tài liệu hướng dẫn IAM Policy</a><br>
        <a href="https://000044.awsfcaj.com/">Workshop IAM theo IP và thời gian</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Cấp quyền cho ứng dụng truy cập dịch vụ AWS thông qua IAM Role</strong><br>
        - Tìm hiểu IAM Role và EC2 Instance Profile.<br>
        - Tạo IAM Policy và IAM Role cho EC2 Instance.<br>
        - Gán IAM Role cho EC2 Instance.<br>
        - Kiểm thử quyền truy cập dịch vụ AWS mà không cần sử dụng Access Key.<br>
        - Kiểm tra hiệu quả phân quyền và dọn dẹp tài nguyên.
      </td>
      <td>06/11/2026</td>
      <td>06/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=jk4dr_DYxWs&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=210">Video hướng dẫn IAM Role cho ứng dụng (1)</a><br>
        <a href="https://www.youtube.com/watch?v=wl4wIo7UR9Y&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=216">Video hướng dẫn IAM Role cho ứng dụng (2)</a><br>
        <a href="https://aws.amazon.com/vi/blogs/security/how-to-use-the-passrole-permission-with-iam-roles/">AWS Blog – IAM PassRole</a><br>
        <a href="https://000048.awsfcaj.com/">Workshop IAM Role cho ứng dụng</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Kết Quả Đạt Được</h3>

<ul>
  <li><strong>Quản lý tài nguyên bằng Tag và Resource Groups:</strong> Tìm hiểu và thực hành gán Tag cho EC2 Instance, phân loại, tìm kiếm và quản lý tài nguyên thông qua AWS Management Console và AWS CLI. Nắm được cách sử dụng AWS Resource Groups để tổ chức và quản lý tập trung các tài nguyên AWS.</li>

  <li><strong>Quản lý quyền truy cập với AWS IAM:</strong> Củng cố kiến thức về IAM User, IAM Group, IAM Role và IAM Policy. Tìm hiểu nguyên tắc đặc quyền tối thiểu (Least Privilege) và thực hành kiểm soát quyền truy cập EC2 dựa trên Resource Tags và AWS Region.</li>

  <li><strong>Giới hạn quyền với IAM Permissions Boundaries:</strong> Hiểu được vai trò của Permissions Boundaries trong việc xác định giới hạn quyền tối đa của IAM User và IAM Role. Thực hành thiết lập và kiểm tra hiệu quả của các chính sách phân quyền.</li>

  <li><strong>Mã hóa dữ liệu với AWS KMS:</strong> Tìm hiểu cách tạo và quản lý khóa mã hóa KMS, cấu hình mã hóa dữ liệu trên Amazon S3, kiểm tra quyền truy cập dữ liệu và theo dõi các sự kiện liên quan thông qua AWS CloudTrail.</li>

  <li><strong>Kiểm soát truy cập theo điều kiện:</strong> Thực hành xây dựng IAM Policy với các điều kiện giới hạn địa chỉ IP và thời gian truy cập. Tìm hiểu cách sử dụng Switch Role để kiểm tra quyền truy cập trong những điều kiện khác nhau.</li>

  <li><strong>Cấp quyền cho ứng dụng bằng IAM Role:</strong> Tìm hiểu và thực hành sử dụng EC2 Instance Profile để gán IAM Role cho EC2 Instance, cho phép ứng dụng truy cập dịch vụ AWS bằng thông tin xác thực tạm thời mà không cần lưu trữ Access Key cố định.</li>

  <li><strong>Kỹ năng thực hành bảo mật:</strong> Nâng cao khả năng thiết lập IAM Policy, kiểm tra quyền truy cập, đánh giá hiệu quả phân quyền và áp dụng các nguyên tắc bảo mật khi quản lý tài nguyên AWS.</li>
</ul>

<p><strong>Tổng kết:</strong> Sau tuần thực tập thứ năm, em đã củng cố kiến thức về quản lý tài nguyên, bảo mật danh tính và kiểm soát quyền truy cập trên AWS. Thông qua việc thực hành Resource Tags, AWS IAM, Permissions Boundaries và AWS KMS, em hiểu rõ hơn cách áp dụng nguyên tắc đặc quyền tối thiểu, bảo vệ dữ liệu và cấp quyền an toàn cho ứng dụng. Những kiến thức này là nền tảng quan trọng để xây dựng các hệ thống Cloud có khả năng quản lý tài nguyên và kiểm soát truy cập hiệu quả.</p>
