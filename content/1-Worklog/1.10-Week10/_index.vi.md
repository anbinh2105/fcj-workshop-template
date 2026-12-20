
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


<h3>Kết Quả Đạt Được</h3>

<ul>
  <li><strong>Tích hợp AI Insights với Amazon Bedrock:</strong> Tìm hiểu và thực hành tích hợp Amazon Bedrock với AWS Lambda Analytics Worker, sử dụng kết quả truy vấn từ Amazon Athena để tạo báo cáo AI Insights. Điều chỉnh Prompt, kiểm tra nội dung do AI tạo ra và lưu trữ kết quả phân tích dưới định dạng JSON trên Amazon S3 Reports.</li>

  <li><strong>Xác thực và phân quyền với Amazon Cognito:</strong> Tìm hiểu và thực hành cấu hình Cognito User Pool, App Client và các nhóm người dùng Admin, Analyst. Nắm được cơ chế xác thực, quản lý phiên đăng nhập và phân quyền truy cập theo vai trò người dùng.</li>

  <li><strong>Xây dựng API với Amazon API Gateway:</strong> Tìm hiểu và thực hành triển khai HTTP API kết hợp AWS Lambda, cấu hình JWT Authorizer để xác thực yêu cầu. Xây dựng các API phục vụ tạo Presigned URL, kiểm tra Job Status, gửi yêu cầu phân tích và truy xuất báo cáo.</li>

  <li><strong>Phát triển giao diện Web Application bằng React:</strong> Tìm hiểu và thực hành tổ chức cấu trúc Frontend, xây dựng giao diện đăng nhập, tải dữ liệu Spotify và theo dõi trạng thái xử lý. Tích hợp giao diện với Amazon Cognito và API Gateway để kết nối người dùng với các chức năng Backend.</li>

  <li><strong>Xây dựng Dashboard phân tích Spotify:</strong> Thiết kế các thành phần hiển thị KPI, biểu đồ Top Artists, Top Tracks và xu hướng phát hành bằng Chart.js. Tìm hiểu cách hiển thị báo cáo AI Insights và kết nối dữ liệu phân tích từ Backend với Dashboard.</li>

  <li><strong>Tích hợp các thành phần hệ thống:</strong> Nâng cao khả năng kết hợp các dịch vụ AWS và công nghệ Frontend để xây dựng quy trình từ xác thực người dùng, tải dữ liệu, gửi yêu cầu phân tích đến truy xuất kết quả và trực quan hóa dữ liệu.</li>

  <li><strong>Kỹ năng phát triển ứng dụng Cloud:</strong> Củng cố kiến thức về kiến trúc Serverless, API, xác thực JWT, tích hợp AI và phát triển Dashboard, đồng thời rèn luyện kỹ năng kiểm tra kết nối và tương tác giữa các thành phần trong hệ thống.</li>
</ul>

<p><strong>Tổng kết:</strong> Sau tuần thực tập thứ mười, em đã tiếp tục phát triển Workshop Spotify Data Analytics &amp; AI Insights với trọng tâm là tích hợp AI, xây dựng cơ chế xác thực và phát triển giao diện ứng dụng. Thông qua Amazon Bedrock, Amazon Cognito, API Gateway, AWS Lambda, React và Chart.js, em hiểu rõ hơn cách kết hợp Backend và Frontend để cung cấp các chức năng tải dữ liệu, theo dõi trạng thái, phân tích và trực quan hóa kết quả. Đây là cơ sở để tiếp tục kiểm thử, hoàn thiện và chuẩn bị triển khai hệ thống trong những tuần tiếp theo.</p>
