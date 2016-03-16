<h1>Biên bản họp nhóm hạ tầng và bảo mật</h1>
**Thời gian:** 15h->17h ngày 16/06/2016 <br>
**Địa điểm:** Phòng họp tòa nhà2A, công ty cổ phần NetNam <br>
**Các thành viên tham gia:** <br>
* _Chủ trì:_     Mr. Lê Anh Tuấn (Netnam).<br>
                 Mr. Nguyễn Thanh Hải (NN) <br>
		 Nguyễn Văn Tân (NN) <br>
		 Mr. Trương Anh Tuấn (iWay)<br>
		 Mr. Nguyễn Năng Thắng (iWay)<br>
		 Mr.Vũ Thảo (Vinades) <br>

<h2>Nội dung chính:</h2><br>
	Làm rõ lại nội dung công việc của nhóm <br>
	Kế hoạch làm gì trước, làm gì sau <br>
	Xây dựng giải pháp đảm bảo sẵn sàng hệ thống <br>
	Xây dựng giải pháp đảm bảo an ninh, bảo mật cho OpenCPS<br>
        Xây dựng giải pháp monitor hệ thống <br>
        Trao đổi một số nền tảng <br>
        Trao đổi dựng testbed <br>

<h2>Thảo luận:</h2><br>
1. CI & CD: Hiện tại đang thuộc công việc của nhóm hạ tầng & bảo mật, bao gồm </h4><br>
  * Tích hợp thành phần phần mềm <br>
  * Test tự động <br>
Sau khi trao đổi thì sẽ đưa quy trình CI & CD cho đội kiểm thử và triển khai sản phẩm <br>
Đội Hạ tầng chỉ triển khai bước cuối. <br>

2. Xây dựng hệ thống demo: <br>
  * Quy trình cài đặt trên Cloud, ảo hóa <br>
  * Sử dụng các tools: Docker images, scripts, … <br>
  * Mục đích: <br>
    * Thử nghiệm Docker <br>
      * Hạ tầng:  
        * 1VPS, cấu hình: <br>
        * 8GB RAM <br>
        * 4vCPU <br>
        * 40GB HDD <br>
        * Centos 7 <br>
        * IP public <br>
        * SSH access <br>
        * Băng thong: 4Mbps QT, 100Mbps nội địa <br>
    * Thử nghiệm giải pháp scale Life <br>
     * Hạ tầng: 3VPS, cấu hình: <br>
        * 8GB RAM <br>
        * 4vCPU <br>
        * 40GB HDD <br>
        * Centos 7 <br>
        * IP public <br>
        * SSH access <br>
        * Băng thông: 4Mbps QT, 100Mbps nội địa <br>

3. Thiếu các bên liên quan họp: 
•	Yêu cầu các nhóm tham gia phát triển sản phẩm phải cử người tham gia vào các buổi họp của đội hạ tầng, bảo mật.
•	Ví dụ: Những người làm về Liferay chỉ biết là chạy trên môi trường java nhưng không biết là chạy trên bản mấy? Có tương thích nhau hay không?

4. Hạ tầng ở đâu <br>
Netnam cung cấp hạ tầng hay là đội nào tài trợ? <br>
Yêu cầu cấu hình? <br>

5. Ưu tiên làm cái gì trước, ai làm những cái gì?
Cách 1: Xây dựng quy trình triển khai hệ thống OpenCPS: Có thể dùng luôn Docker, tạo ra một sản phẩm trước.
Cách 2: So sánh đặc điểm một số cách triển khai khác nhau: Docker, vagrant, scripts
Có nên áp dụng công nghệ mới như sử dụng Ansible? -> Nếu sử dụng ansible thì có thể phải thay đổi văn hóa của doanh nghiệp
Cuối cùng, chốt lại: 
•	Sẽ sử dụng Docker, viết Docker-file cho việc đóng gói sản phẩm. 
•	Public image lên Repository của Docker để mọi người có thể lấy về sử dụng
•	Bàn về quy tắc đặt tên

6. Phần deploy: https://github.com/VietOpenCPS
	Tạo thư mục con  tên là gì? Tạm thời sẽ đặt tên là Liferay
7. Giải pháp scale hệ thống:  
•	Requirement kiến trúc ứng dụng, yêu cầu tải
•	Liferay cluster: Kiến trúc phần mềm có hỗ trợ cho việc cluster không?
•	Yêu cầu đội phần mềm pubic kiến trúc phần mềm.
•	Tham khảo: https://www.dev.liferay.com/web/guest/discover/deployment/-/knowledge_base/6-2/liferay-clustering

8. Phân công:
•	Tân.NV: Xây dựng dockerfile cho Liferay all-in-one: Thứ 4 tuần sau 23/3/2016 sẽ có demo
•	Mr.Thắng + Mr.Hải: Xây dựng kiến trúc Liferay cluster

9. Vấn đề mời thêm cộng đồng Việt Openstack, Docker Hà Nội tham gia
* Sẽ mời thêm cộng đồng bên ngoài tham gia dự án OpenCPS

