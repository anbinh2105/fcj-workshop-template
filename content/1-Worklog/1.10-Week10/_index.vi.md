
---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

<h3>Mục tiêu Tuần 10 (30/11/2026 - 04/12/2026)</h3>

<ul>
  <li>Hoàn thiện và kiểm thử quy trình tiếp nhận, xử lý dữ liệu Spotify.</li>
  <li>Xây dựng danh mục dữ liệu bằng AWS Glue Data Catalog.</li>
  <li>Triển khai tầng truy vấn và phân tích dữ liệu với Amazon Athena.</li>
  <li>Xây dựng quy trình xử lý yêu cầu phân tích bất đồng bộ thông qua Amazon SQS và AWS Lambda.</li>
  <li>Chuẩn bị tích hợp Amazon Bedrock để tạo báo cáo Insights.</li>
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
        <strong>Kiểm thử và hoàn thiện quy trình ETL</strong><br>
        - Kiểm thử luồng xử lý dữ liệu từ S3 Raw đến S3 Curated thông qua Amazon SQS và AWS Lambda.<br>
        - Kiểm tra chất lượng dữ liệu sau quá trình chuyển đổi.<br>
        - Kiểm tra trạng thái xử lý dữ liệu trên Amazon DynamoDB.<br>
        - Kiểm thử cơ chế xử lý lỗi và Dead Letter Queue.
      </td>
      <td>30/11/2026</td>
      <td>30/11/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html">Tài liệu AWS Lambda – SQS Error Handling</a><br>
        <a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/">Tài liệu Amazon DynamoDB Developer Guide</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Xây dựng danh mục dữ liệu với AWS Glue</strong><br>
        - Tạo Database trong AWS Glue Data Catalog.<br>
        - Xây dựng các bảng dữ liệu Spotify Artists, Tracks và Albums.<br>
        - Khai báo cấu trúc Schema và liên kết với dữ liệu Parquet trên S3 Curated.<br>
        - Kiểm tra thông tin Metadata và khả năng truy cập các bảng dữ liệu.
      </td>
      <td>01/12/2026</td>
      <td>01/12/2026</td>
      <td>
        <a href="https://aws.amazon.com/glue/">Tài liệu AWS Glue</a><br>
        <a href="https://docs.aws.amazon.com/glue/latest/dg/">Tài liệu AWS Glue Developer Guide</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Truy vấn và phân tích dữ liệu với Amazon Athena</strong><br>
        - Cấu hình Amazon Athena và vị trí lưu trữ kết quả truy vấn.<br>
        - Kiểm tra khả năng truy vấn dữ liệu thông qua AWS Glue Data Catalog.<br>
        - Xây dựng các câu truy vấn SQL phục vụ phân tích dữ liệu Spotify.<br>
        - Phân tích các chỉ số KPI, Top Artists, Top Tracks và xu hướng phát hành.
      </td>
      <td>02/12/2026</td>
      <td>02/12/2026</td>
      <td>
        <a href="https://aws.amazon.com/athena/">Tài liệu Amazon Athena</a><br>
        <a href="https://docs.aws.amazon.com/athena/latest/ug/">Tài liệu Amazon Athena User Guide</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Xây dựng quy trình phân tích dữ liệu bất đồng bộ</strong><br>
        - Tạo Amazon SQS Analytics Queue và Dead Letter Queue.<br>
        - Xây dựng AWS Lambda Analytics Worker để tiếp nhận yêu cầu phân tích.<br>
        - Tích hợp AWS Lambda với Amazon Athena để thực thi các truy vấn.<br>
        - Thiết lập cơ chế theo dõi trạng thái và xử lý lỗi trong quá trình phân tích.
      </td>
      <td>03/12/2026</td>
      <td>03/12/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/">Tài liệu Amazon SQS Developer Guide</a><br>
        <a href="https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/athena.html">Tài liệu Boto3 – Amazon Athena</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Tìm hiểu và chuẩn bị tích hợp Amazon Bedrock</strong><br>
        - Tìm hiểu Generative AI và Foundation Models trên Amazon Bedrock.<br>
        - Nghiên cứu cách sử dụng kết quả truy vấn Athena làm dữ liệu đầu vào cho AI.<br>
        - Xây dựng Prompt phục vụ việc tổng hợp và phân tích dữ liệu Spotify.<br>
        - Cấu hình quyền truy cập Amazon Bedrock cho AWS Lambda Analytics Worker.
      </td>
      <td>04/12/2026</td>
      <td>04/12/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/bedrock/latest/userguide/">Tài liệu Amazon Bedrock User Guide</a>
      </td>
    </tr>
  </tbody>
</table>
