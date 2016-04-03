#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 15h30->17h ngày 30/03/2016  
**Địa điểm:** Phòng họp tòa nhà 2B, công ty cổ phần NetNam  

**Các thành viên tham gia:**  
* Trương Anh Tuấn (iWay)
* Nguyễn Văn Tân (Netnam)  
* Vũ Thảo (Vinades)  
* Vũ Đăng Khoa (FDS)
* Mai Quốc Huy (FDS)

**Nội dung chính**
* Trao đổi về DB, DB cluster  
* Trao đổi về kiến trúc phần mềm ứng dụng: Mr. Khoa trình bày  
* Trao đổi về tham gia vụ meetup của nhóm Docker vào ngày 09/04/2016 và vụ trao đổi online với một chuyên gia Docker người Việt Nam đang sống ở nước ngoài  

**Thảo luận**
* Hiện tại
  * Liferay đang chạy cluster gồm 2 node sử dụng EHcache (nằm giữa tầng app và database), cache giữa các node không đồng bộ nhau.  
  * Database đang chạy 1 node, sử dụng mariadb  

* Vấn đề: Khi hệ thống Liferay cluster cùng kết nối đến db thì gặp vấn đề trong quá trình kết nối, dữ liệu node 1 gọi từ database khác với dữ liệu từ node 2.  

* Yêu cầu: Phải có giải pháp cluster cho việc xử lý của các node.  

* Tỉ lệ đọc/ghi dữ liệu vào database: Chưa có kết quả, cần phải tìm hiểu  

<h2>Công việc tiếp theo</h2>  
* Mr. Khoa tìm hiểu, tính toán số lượng, tỉ lệ đọc/ghi record vào database  
* Vẽ mô hình overview hệ thống: Cluster app, cluster db, share storage  

![Mô hình overview cluster](https://farm2.staticflickr.com/1704/26122471932_e1f773f742_k.jpg)

* FDS sẽ chủ động mời đại diện đi trình bày vào buổi Docker meetup thứ 7, ngày 09/04/2016.  
