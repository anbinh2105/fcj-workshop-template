
---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

<h3>Mục tiêu Tuần 10 (07/12/2026 - 11/12/2026)</h3>

<ul>
  <li>Hoàn thiện tầng phân tích dữ liệu và tích hợp Amazon Bedrock để tạo AI Insights.</li>
  <li>Xây dựng cơ chế xác thực và phân quyền người dùng với Amazon Cognito.</li>
  <li>Triển khai API phục vụ tải dữ liệu, theo dõi trạng thái và truy xuất kết quả phân tích.</li>
  <li>Xây dựng giao diện Web Application và Dashboard trực quan hóa dữ liệu Spotify.</li>
  <li>Tích hợp các thành phần Backend và Frontend của hệ thống.</li>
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
        <strong>Tích hợp AI Insights và lưu trữ báo cáo phân tích</strong><br>
        - Tích hợp Amazon Bedrock với AWS Lambda Analytics Worker.<br>
        - Sử dụng kết quả phân tích từ Amazon Athena để tạo báo cáo AI Insights.<br>
        - Điều chỉnh Prompt và kiểm tra nội dung do AI tạo ra.<br>
        - Lưu trữ kết quả phân tích và AI Insights dưới định dạng JSON trên S3 Reports.
      </td>
      <td>07/12/2026</td>
      <td>07/12/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/bedrock/latest/userguide/">Tài liệu Amazon Bedrock User Guide</a><br>
        <a href="https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime.html">Tài liệu Boto3 – Bedrock Runtime</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Xây dựng cơ chế xác thực và phân quyền người dùng</strong><br>
        - Tạo và cấu hình Amazon Cognito User Pool.<br>
        - Thiết lập App Client và cơ chế xác thực người dùng.<br>
        - Tạo các nhóm người dùng Admin và Analyst.<br>
        - Kiểm tra chức năng đăng nhập và phân quyền truy cập hệ thống.
      </td>
      <td>08/12/2026</td>
      <td>08/12/2026</td>
      <td>
        <a href="https://aws.amazon.com/cognito/">Tài liệu Amazon Cognito</a><br>
        <a href="https://docs.aws.amazon.com/cognito/latest/developerguide/">Tài liệu Amazon Cognito Developer Guide</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Xây dựng API cho hệ thống</strong><br>
        - Tạo Amazon API Gateway HTTP API và tích hợp AWS Lambda.<br>
        - Cấu hình JWT Authorizer để xác thực yêu cầu từ người dùng.<br>
        - Xây dựng API tạo Presigned URL phục vụ tải dữ liệu lên Amazon S3.<br>
        - Xây dựng API kiểm tra Job Status, gửi yêu cầu phân tích và truy xuất báo cáo.<br>
        - Kiểm thử các API và quyền truy cập của người dùng.
      </td>
      <td>09/12/2026</td>
      <td>09/12/2026</td>
      <td>
        <a href="https://docs.aws.amazon.com/apigateway/latest/developerguide/">Tài liệu Amazon API Gateway Developer Guide</a><br>
        <a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html">Tài liệu Amazon S3 Presigned URL</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Xây dựng giao diện Web Application</strong><br>
        - Khởi tạo và tổ chức cấu trúc Frontend bằng React.<br>
        - Xây dựng giao diện đăng nhập và quản lý phiên xác thực người dùng.<br>
        - Xây dựng chức năng tải lên các tệp dữ liệu Spotify.<br>
        - Tích hợp giao diện với Amazon Cognito và API Gateway.<br>
        - Xây dựng giao diện theo dõi trạng thái xử lý dữ liệu.
      </td>
      <td>10/12/2026</td>
      <td>10/12/2026</td>
      <td>
        <a href="https://react.dev/learn">Tài liệu React</a><br>
        <a href="https://docs.aws.amazon.com/cognito/latest/developerguide/">Tài liệu Amazon Cognito Developer Guide</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Xây dựng Dashboard phân tích dữ liệu Spotify</strong><br>
        - Xây dựng các thành phần hiển thị chỉ số KPI.<br>
        - Thiết kế biểu đồ Top Artists, Top Tracks và xu hướng phát hành bằng Chart.js.<br>
        - Xây dựng giao diện hiển thị báo cáo AI Insights.<br>
        - Tích hợp kết quả phân tích từ Backend với Dashboard.<br>
        - Kiểm tra và điều chỉnh giao diện trực quan hóa dữ liệu.
      </td>
      <td>11/12/2026</td>
      <td>11/12/2026</td>
      <td>
        <a href="https://www.chartjs.org/docs/latest/">Tài liệu Chart.js</a>
      </td>
    </tr>
  </tbody>
</table>
