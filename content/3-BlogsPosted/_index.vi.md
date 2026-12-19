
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

<h3>Blog 1 - AWS Glue Job Bookmarks: Khi dữ liệu mới xuất hiện, có nhất thiết phải xử lý lại toàn bộ Data Lake?</h3>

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
