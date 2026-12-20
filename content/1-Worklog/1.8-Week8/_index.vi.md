
---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

<h3>Mục tiêu Tuần 8 (23/11/2026 - 27/11/2026)</h3>

<ul>
  <li>Tìm hiểu các dịch vụ AWS và công cụ được sử dụng trong kiến trúc Workshop.</li>
  <li>Chuẩn bị môi trường phát triển, bộ dữ liệu Spotify và cấu hình quyền truy cập tài nguyên.</li>
  <li>Xây dựng tầng lưu trữ dữ liệu trên Amazon S3.</li>
  <li>Triển khai quy trình tiếp nhận và xử lý dữ liệu theo mô hình Event-Driven Serverless.</li>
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
        <strong>Tìm hiểu các dịch vụ và công cụ trong kiến trúc</strong><br>
        - Tìm hiểu Amazon S3, Amazon SQS, AWS Lambda và Amazon DynamoDB.<br>
        - Tìm hiểu AWS Glue, Amazon Athena và Amazon Bedrock.<br>
        - Tìm hiểu Amazon Cognito, API Gateway, AWS Amplify và GitHub Actions.<br>
        - Xác định vai trò và mối liên hệ giữa các thành phần trong hệ thống.
      </td>
      <td>23/11/2026</td>
      <td>23/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/">Tài liệu AWS Documentation</a><br>
        <a href="https://aws.amazon.com/serverless/">Tài liệu AWS Serverless</a><br>
        <a href="https://aws.amazon.com/big-data/">Tài liệu AWS Big Data</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Chuẩn bị môi trường và dữ liệu</strong><br>
        - Cấu hình môi trường phát triển và AWS CLI.<br>
        - Khởi tạo GitHub Repository và tổ chức cấu trúc thư mục dự án.<br>
        - Chuẩn bị bộ dữ liệu Spotify gồm Artists, Tracks và Albums.<br>
        - Kiểm tra cấu trúc, định dạng và các thuộc tính của dữ liệu đầu vào.
      </td>
      <td>24/11/2026</td>
      <td>24/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/cli/">Tài liệu AWS CLI</a><br>
        Bộ dữ liệu Spotify của Workshop
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Thiết lập IAM và tầng lưu trữ dữ liệu</strong><br>
        - Tạo IAM Role và IAM Policy cho các dịch vụ AWS.<br>
        - Thiết lập quyền truy cập theo nguyên tắc đặc quyền tối thiểu.<br>
        - Tạo các S3 Bucket phục vụ lưu trữ dữ liệu Raw, Curated và Reports.<br>
        - Cấu hình bảo mật và tổ chức cấu trúc lưu trữ dữ liệu.
      </td>
      <td>25/11/2026</td>
      <td>25/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/">Tài liệu AWS IAM</a><br>
        <a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/">Tài liệu Amazon S3</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Xây dựng cơ chế tiếp nhận sự kiện và quản lý trạng thái</strong><br>
        - Tạo Amazon DynamoDB Table để lưu trữ thông tin và trạng thái xử lý dữ liệu.<br>
        - Tạo Amazon SQS Ingestion Queue và Dead Letter Queue (DLQ).<br>
        - Cấu hình S3 Event Notification để gửi sự kiện khi dữ liệu mới được tải lên.<br>
        - Kiểm tra khả năng tiếp nhận thông điệp từ Amazon S3.
      </td>
      <td>26/11/2026</td>
      <td>26/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/">Tài liệu AWS IAM</a><br>
        <a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/">Tài liệu Amazon S3</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Xây dựng quy trình xử lý dữ liệu ETL</strong><br>
        - Xây dựng AWS Lambda ETL để tiếp nhận dữ liệu từ hàng đợi Amazon SQS.<br>
        - Thực hiện kiểm tra, làm sạch và chuẩn hóa dữ liệu Spotify.<br>
        - Chuyển đổi dữ liệu từ định dạng CSV sang Parquet.<br>
        - Lưu trữ dữ liệu đã xử lý vào S3 Curated và cập nhật trạng thái trên DynamoDB.
      </td>
      <td>27/11/2026</td>
      <td>27/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html">Tài liệu AWS Lambda với Amazon SQS</a><br>
        <a href="https://boto3.amazonaws.com/v1/documentation/api/latest/index.html">Tài liệu Boto3 SDK</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Kết Quả Đạt Được</h3>

<ul>
  <li><strong>Tìm hiểu kiến trúc và các dịch vụ AWS:</strong> Nắm được vai trò của Amazon S3, Amazon SQS, AWS Lambda, Amazon DynamoDB, AWS Glue, Amazon Athena, Amazon Bedrock, Amazon Cognito, API Gateway, AWS Amplify và GitHub Actions trong kiến trúc Spotify Data Analytics &amp; AI Insights.</li>

  <li><strong>Chuẩn bị môi trường phát triển:</strong> Tìm hiểu và thực hành cấu hình AWS CLI, khởi tạo GitHub Repository và tổ chức cấu trúc thư mục dự án. Chuẩn bị bộ dữ liệu Spotify gồm Artists, Tracks và Albums, đồng thời kiểm tra định dạng, cấu trúc và các thuộc tính dữ liệu đầu vào.</li>

  <li><strong>Xây dựng tầng lưu trữ với Amazon S3:</strong> Tìm hiểu và thực hành tổ chức các S3 Bucket phục vụ lưu trữ dữ liệu Raw, Curated và Reports. Thiết lập IAM Role, IAM Policy và quyền truy cập theo nguyên tắc đặc quyền tối thiểu để hỗ trợ các dịch vụ trong hệ thống.</li>

  <li><strong>Thiết lập cơ chế tiếp nhận dữ liệu theo sự kiện:</strong> Tìm hiểu và thực hành cấu hình S3 Event Notifications kết hợp Amazon SQS để tiếp nhận sự kiện khi dữ liệu mới được tải lên. Sử dụng Dead Letter Queue (DLQ) để hỗ trợ xử lý các thông điệp không được xử lý thành công.</li>

  <li><strong>Quản lý trạng thái xử lý với Amazon DynamoDB:</strong> Tìm hiểu cách thiết kế bảng DynamoDB để lưu trữ thông tin dữ liệu và trạng thái xử lý, hỗ trợ theo dõi tiến trình của các tác vụ trong quy trình ETL.</li>

  <li><strong>Xây dựng quy trình ETL với AWS Lambda:</strong> Tìm hiểu và thực hành xây dựng Lambda Function nhận thông điệp từ Amazon SQS, kiểm tra, làm sạch và chuẩn hóa dữ liệu Spotify. Thực hiện chuyển đổi dữ liệu từ CSV sang Parquet, lưu kết quả vào S3 Curated và cập nhật trạng thái xử lý trong DynamoDB.</li>

  <li><strong>Kỹ năng triển khai hệ thống Serverless:</strong> Nâng cao khả năng kết hợp các dịch vụ AWS để xây dựng luồng tiếp nhận, xử lý và lưu trữ dữ liệu tự động dựa trên sự kiện, đồng thời hiểu rõ hơn cách phân chia trách nhiệm giữa các thành phần của hệ thống.</li>
</ul>

<p><strong>Tổng kết:</strong> Sau tuần thực tập thứ tám, em đã bước đầu triển khai kiến trúc Spotify Data Analytics &amp; AI Insights trên AWS, tập trung vào chuẩn bị môi trường, quản lý quyền truy cập, xây dựng tầng lưu trữ dữ liệu và thiết lập quy trình ETL theo mô hình Event-Driven Serverless. Việc kết hợp Amazon S3, Amazon SQS, AWS Lambda và Amazon DynamoDB giúp em hiểu rõ hơn cách các dịch vụ AWS phối hợp để tiếp nhận, xử lý và theo dõi dữ liệu. Đây là nền tảng cho việc phát triển các chức năng phân tích và trực quan hóa dữ liệu trong những tuần tiếp theo.</p>
