
---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

<h2>Các bài viết chuyên môn đã đăng</h2>

<p>
  Trong quá trình tham gia chương trình First Cloud Journey,
  mình đã tìm hiểu và chia sẻ các kiến thức về AWS,
  Data Engineering và những giải pháp xử lý dữ liệu trên nền tảng Cloud
  thông qua cộng đồng
  <a href="https://www.facebook.com/groups/awsstudygroupfcj" target="_blank" rel="noopener noreferrer">AWS Study Group</a>.
</p>

<h3>
  <a href="3.1-blog1/">
    Blog 1 - AWS Glue Job Bookmarks: When New Data Arrives, Do We Really Need to Reprocess the Entire Data Lake?
  </a>
</h3>

<p>
  Bài viết giới thiệu cơ chế <strong>AWS Glue Job Bookmarks</strong>,
  giúp theo dõi trạng thái xử lý dữ liệu và hỗ trợ xây dựng
  <strong>Incremental ETL Pipeline</strong>.
  Thay vì đọc và xử lý lại toàn bộ dữ liệu trong mỗi lần chạy,
  hệ thống có thể xác định và xử lý phần dữ liệu mới hoặc đã thay đổi,
  góp phần giảm khối lượng xử lý và tối ưu tài nguyên tính toán.
</p>

<p>
  Nội dung bài viết tập trung so sánh <strong>Full Processing</strong>
  và <strong>Incremental Processing</strong>, tìm hiểu cách AWS Glue
  quản lý Job Bookmarks, kết hợp các phương pháp xử lý dữ liệu
  có tần suất cập nhật khác nhau và phân tích những giới hạn
  liên quan đến dữ liệu trùng lặp, tính nhất quán và khả năng
  xử lý lại dữ liệu lịch sử.
</p>

<p>
  Qua bài viết, mình hiểu rõ hơn rằng Job Bookmarks hỗ trợ
  theo dõi tiến độ xử lý dữ liệu nhưng không tự động đảm bảo
  Exactly-once Processing. Vì vậy, Data Engineer cần kết hợp
  thêm các cơ chế như Deduplication, MERGE INTO và
  Apache Iceberg để kiểm soát dữ liệu đầu ra.
</p>

<div style="text-align: center; margin: 24px 0;">
  <img
    src="/fcj-workshop-template/images/3-Blogs/blog1-aws-study-group.png"
    alt="Bài viết AWS Glue Job Bookmarks được đăng trên cộng đồng AWS Study Group"
    style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto;"
    loading="lazy"
  >

  <p>
    <em>Hình 3.1. Bài viết AWS Glue Job Bookmarks được chia sẻ trên cộng đồng AWS Study Group.</em>
  </p>
</div>

<p>
  <strong>Liên kết bài viết:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2371162653648693/?rdid=c0VWZr9fvxUgPJxe#" target="_blank" rel="noopener noreferrer">
    Xem bài viết AWS Glue Job Bookmarks trên AWS Study Group
  </a>
</p>

<h3><a href="3.2-blog2/">Blog 2 – AWS GLUE DATA QUALITY | DỮ LIỆU ĐÃ LÊN S3, NHƯNG LIỆU CÓ ĐỦ SẠCH ĐỂ DÙNG?</a></h3>

<p>Blog này giới thiệu cách sử dụng AWS Glue Data Quality để kiểm tra chất lượng dữ liệu bằng các quy tắc DQDL, kết hợp với AWS Step Functions, Amazon EventBridge, AWS Lambda và Amazon SNS để tự động điều phối và gửi cảnh báo. Bài viết cũng phân tích cách xây dựng Quality Gate và những giới hạn của các quy tắc kiểm tra nhằm đảm bảo dữ liệu đủ tin cậy trước khi đưa vào phân tích.</p>
<p>
  <strong style="font-size: 20px;">Liên kết bài viết:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2365986600832965/?rdid=jM96cigRJ5n9d2Xx#"
     target="_blank"
     rel="noopener noreferrer">
    https://web.facebook.com/groups/awsstudygroupfcj/permalink/2365986600832965/?rdid=jM96cigRJ5n9d2Xx#
  </a>
</p>

<p><strong style="font-size: 20px;">Hình ảnh:</strong></p>

<img src="/fcj-workshop-template/images/3-Blogs/blog2/image5.png" alt="" style="max-width: 100%; height: auto;">

<h3><a href="3.3-blog3/">Blog 3- AWS STORAGE BLOG | LƯU MỌI THỨ TRÊN AMAZON S3 CÓ THỰC SỰ RẺ?</a></h3>

<p>Khi xây dựng một Data Pipeline hoặc Data Lake, Amazon S3 thường là một trong những lựa chọn phổ biến để lưu trữ dữ liệu nhờ khả năng mở rộng, độ bền cao và tích hợp tốt với nhiều dịch vụ AWS. Tuy nhiên, khi lượng dữ liệu ngày càng tăng, đặc biệt là logs, backups và historical data, chi phí lưu trữ cũng có thể tăng đáng kể theo thời gian.</p>

<p>
  <strong style="font-size: 20px;">Liên kết bài viết:</strong>
  <a href="https://web.facebook.com/groups/awsstudygroupfcj/permalink/2368193963945562/?rdid=O6NITSEcViMVKzPV#"
     target="_blank"
     rel="noopener noreferrer">
    https://web.facebook.com/groups/awsstudygroupfcj/permalink/2368193963945562/?rdid=O6NITSEcViMVKzPV#
  </a>
</p>

<p><strong style="font-size: 20px;">Hình ảnh:</strong></p>

<img src="/fcj-workshop-template/images/3-Blogs/blog3/ảnh 1.jpg" alt="" style="max-width: 100%; height: auto;">