
---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

<h3>Mục tiêu Tuần 7 (16/11/2026 - 20/11/2026)</h3>

<ul>
  <li>Nâng cao kiến thức về Amazon DynamoDB, các kỹ thuật truy vấn, thiết kế dữ liệu và cơ chế sao lưu, phục hồi.</li>
  <li>Thực hành xây dựng cơ sở dữ liệu, phân tích chi phí và đánh giá mức độ sử dụng tài nguyên AWS.</li>
  <li>Nâng cao kỹ năng thao tác với Amazon DynamoDB thông qua AWS CLI, AWS Management Console và AWS SDK.</li>
  <li>Tìm hiểu quy trình xây dựng Data Lake, đánh giá chất lượng, làm sạch và chuyển đổi dữ liệu bằng AWS Glue DataBrew.</li>
  <li>Nghiên cứu kiến trúc tổng thể của Workshop Spotify Data Analytics &amp; AI Insights, tìm hiểu mô hình Event-Driven Architecture, Serverless Architecture và phân tích luồng xử lý dữ liệu trong hệ thống.</li>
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
        <strong>Amazon DynamoDB Immersion – Quản lý và khai thác DynamoDB nâng cao</strong><br>
        - Thực hành Query, Scan, Transactions và Global Secondary Index (GSI).<br>
        - Thiết lập sao lưu và phục hồi dữ liệu.<br>
        - Tìm hiểu các mẫu thiết kế dữ liệu nâng cao trong DynamoDB.<br>
        - Tìm hiểu Global Tables và kiến trúc Serverless Event-Driven.<br>
        - Kiểm tra và dọn dẹp tài nguyên sau thực hành.
      </td>
      <td>16/11/2026</td>
      <td>16/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=kTroCGJwA3g&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=262">Video DynamoDB Immersion nâng cao (1)</a><br>
        <a href="https://www.youtube.com/watch?v=F3fvIgeetGw&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=264">Video DynamoDB Immersion nâng cao (2)</a><br>
        <a href="https://aws.amazon.com/vi/dynamodb/integrations/">Tài liệu tích hợp Amazon DynamoDB</a><br>
        <a href="https://000039.awsfcaj.com/">Workshop DynamoDB Immersion</a>
      </td>
    </tr>
    <tr>
      <td>3</td>
      <td>
        <strong>Xây dựng cơ sở dữ liệu và phân tích chi phí AWS</strong><br>
        - Chuẩn bị và xây dựng cơ sở dữ liệu.<br>
        - Kiểm tra dữ liệu trong các bảng.<br>
        - Thực hành truy vấn và phân tích chi phí sử dụng AWS.<br>
        - Tìm hiểu Tagging và Cost Allocation để phân bổ chi phí.<br>
        - Phân tích mức độ sử dụng tài nguyên và thực hiện các truy vấn bổ sung.<br>
        - Dọn dẹp tài nguyên sau khi thực hành.
      </td>
      <td>17/11/2026</td>
      <td>17/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=nSTriu7uWu0&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=265">Video xây dựng CSDL và phân tích chi phí (1)</a><br>
        <a href="https://www.youtube.com/watch?v=ggFZt2JGIeM&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=272">Video xây dựng CSDL và phân tích chi phí (2)</a><br>
        <a href="https://aws.amazon.com/vi/what-is/database-analytics/">Tài liệu AWS Database Analytics</a><br>
        <a href="https://000040.awsfcaj.com/">Workshop phân tích chi phí AWS</a>
      </td>
    </tr>
    <tr>
      <td>4</td>
      <td>
        <strong>Thao tác với Amazon DynamoDB</strong><br>
        - Sử dụng AWS CloudShell và AWS CLI để thao tác với cơ sở dữ liệu.<br>
        - Thực hành tạo bảng, quản lý và truy vấn dữ liệu thông qua AWS Management Console.<br>
        - Sử dụng AWS SDK để kết nối và tương tác với cơ sở dữ liệu từ ứng dụng.<br>
        - So sánh các phương thức thao tác thông qua CLI, Console và SDK.
      </td>
      <td>18/11/2026</td>
      <td>18/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=cqczgtnvHjc&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=273">Video thao tác DynamoDB (1)</a><br>
        <a href="https://www.youtube.com/watch?v=gjY6l4elopw&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=275">Video thao tác DynamoDB (2)</a><br>
        <a href="https://aws.amazon.com/vi/dynamodb/">Tài liệu Amazon DynamoDB</a><br>
        <a href="https://000060.awsfcaj.com/">Workshop thao tác DynamoDB</a>
      </td>
    </tr>
    <tr>
      <td>5</td>
      <td>
        <strong>Xây dựng Data Lake và xử lý dữ liệu trên AWS</strong><br>
        - Khởi tạo môi trường AWS Cloud9.<br>
        - Tải bộ dữ liệu mẫu và đưa dữ liệu lên Amazon S3.<br>
        - Thiết lập AWS Glue DataBrew.<br>
        - Thực hiện phân tích và đánh giá chất lượng dữ liệu (Data Profiling).<br>
        - Thực hành làm sạch và chuyển đổi dữ liệu (Clean &amp; Transform Data).
      </td>
      <td>19/11/2026</td>
      <td>19/11/2026</td>
      <td>
        <a href="https://www.youtube.com/watch?v=rFr23_roN1s&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=276">Video Data Lake và AWS Glue DataBrew (1)</a><br>
        <a href="https://www.youtube.com/watch?v=O-xRfw94xlY&amp;list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&amp;index=281">Video Data Lake và AWS Glue DataBrew (2)</a><br>
        <a href="https://aws.amazon.com/vi/glue/features/databrew/">Tài liệu AWS Glue DataBrew</a><br>
        <a href="https://aws.amazon.com/vi/big-data/datalakes-and-analytics/datalakes/">Tài liệu AWS Data Lakes</a><br>
        <a href="https://000070.awsfcaj.com/">Workshop Data Lake và DataBrew</a>
      </td>
    </tr>
    <tr>
      <td>6</td>
      <td>
        <strong>Nghiên cứu kiến trúc Spotify Data Analytics &amp; AI Insights</strong><br>
        - Tìm hiểu kiến trúc tổng thể của Workshop Spotify – Event-Driven Serverless Data Analytics on AWS.<br>
        - Tìm hiểu mô hình Event-Driven Architecture và Serverless Architecture.<br>
        - Phân tích vai trò của các dịch vụ AWS và luồng thu thập, xử lý, lưu trữ, phân tích và trực quan hóa dữ liệu trong hệ thống.
      </td>
      <td>20/11/2026</td>
      <td>20/11/2026</td>
      <td>
        <a href="https://aws.amazon.com/architecture/">Tài liệu AWS Architecture</a><br>
        <a href="https://aws.amazon.com/event-driven-architecture/">Tài liệu Event-Driven Architecture</a><br>
        <a href="https://aws.amazon.com/serverless/">Tài liệu Serverless trên AWS</a>
      </td>
    </tr>
  </tbody>
</table>


<h3>Kết Quả Đạt Được</h3>

<ul>
  <li><strong>Quản lý và khai thác Amazon DynamoDB nâng cao:</strong> Củng cố kiến thức và kỹ năng thực hành các thao tác Query, Scan, Transactions và Global Secondary Index (GSI). Tìm hiểu các phương pháp thiết kế dữ liệu, cơ chế sao lưu và phục hồi, Global Tables và khả năng tích hợp DynamoDB trong kiến trúc Serverless Event-Driven.</li>

  <li><strong>Xây dựng cơ sở dữ liệu và phân tích chi phí AWS:</strong> Tìm hiểu và thực hành xây dựng cơ sở dữ liệu, kiểm tra dữ liệu trong các bảng và thực hiện truy vấn phân tích chi phí sử dụng AWS. Nắm được vai trò của Resource Tagging và Cost Allocation trong việc phân bổ, theo dõi và đánh giá chi phí tài nguyên Cloud.</li>

  <li><strong>Thao tác với DynamoDB qua nhiều công cụ:</strong> Thực hành sử dụng AWS CloudShell, AWS CLI và AWS Management Console để tạo bảng, quản lý và truy vấn dữ liệu. Tìm hiểu cách sử dụng AWS SDK để kết nối DynamoDB từ ứng dụng và so sánh các phương thức tương tác với cơ sở dữ liệu.</li>

  <li><strong>Xây dựng Data Lake với Amazon S3:</strong> Tìm hiểu quy trình chuẩn bị môi trường AWS Cloud9, đưa dữ liệu mẫu lên Amazon S3 và tổ chức lưu trữ dữ liệu phục vụ các hoạt động xử lý, phân tích trên AWS.</li>

  <li><strong>Đánh giá và xử lý dữ liệu với AWS Glue DataBrew:</strong> Tìm hiểu và thực hành Data Profiling để đánh giá chất lượng dữ liệu, xác định các vấn đề trong tập dữ liệu và sử dụng các chức năng Clean &amp; Transform Data để làm sạch, chuyển đổi dữ liệu.</li>

  <li><strong>Nghiên cứu kiến trúc Spotify Data Analytics &amp; AI Insights:</strong> Nắm được kiến trúc tổng thể của Workshop Spotify, nguyên lý Event-Driven Architecture và Serverless Architecture. Phân tích vai trò của các dịch vụ AWS trong quy trình thu thập, xử lý, lưu trữ, phân tích và trực quan hóa dữ liệu.</li>

  <li><strong>Kỹ năng phân tích và thiết kế hệ thống:</strong> Nâng cao khả năng lựa chọn công cụ quản lý dữ liệu, đánh giá chất lượng dữ liệu, phân tích chi phí tài nguyên và nghiên cứu kiến trúc hệ thống phân tích dữ liệu trên nền tảng AWS.</li>
</ul>

<p><strong>Tổng kết:</strong> Sau tuần thực tập thứ bảy, em đã nâng cao kiến thức về Amazon DynamoDB, quản lý và phân tích chi phí tài nguyên AWS, đồng thời làm quen với quy trình xây dựng Data Lake và xử lý dữ liệu bằng AWS Glue DataBrew. Bên cạnh đó, việc nghiên cứu kiến trúc Spotify Data Analytics &amp; AI Insights giúp em hiểu rõ hơn cách kết hợp các dịch vụ AWS theo mô hình Event-Driven và Serverless, tạo nền tảng cho quá trình triển khai Workshop trong những tuần tiếp theo.</p>
