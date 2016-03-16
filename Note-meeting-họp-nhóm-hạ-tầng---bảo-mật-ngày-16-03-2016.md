#Biên bản họp nhóm Hạ tầng và bảo mật

**Thời gian:** 15h->17h ngày 16/06/2016 <br>
**Địa điểm:** Phòng họp tòa nhà2A, công ty cổ phần NetNam<br>
**Các thành viên tham gia:**<br>
	Chủ trì: Mr. Lê Anh Tuấn (Netnam) <br>
		  Mr. Nguyễn Thanh Hải (NN) <br>
		  Nguyễn Văn Tân (NN) <br>
		  Mr. Trương Anh Tuấn (iWay) <br>
		  Mr. Nguyễn Năng Thắng (iWay) <br>
		  Mr.Vũ Thảo (Vinades) <br>
**Nội dung chính:** <br>
Làm rõ lại nội dung công việc của nhóm <br>
Kế hoạch làm gì trước, làm gì sau
Xây dựng giải pháp đảm bảo sẵn sàng hệ thống
Xây dựng giải pháp đảm bảo an ninh, bảo mật cho OpenCPS <br>
Xây dựng giải pháp monitor hệ thống <br>
Trao đổi một số nền tảng <br>
Trao đổi dựng testbed <br>

<h2>Thảo luận: </h2> <br>
**1. CI & CD:** Hiện tại đang thuộc công việc của nhóm hạ tầng & bảo mật, bao gồm <br>
Tích hợp thành phần phần mềm <br>
Test tự động  <br>
Sau khi trao đổi thì sẽ đưa quy trình CI & CD cho đội kiểm thử và triển khai sản phẩm  <br>
Đội Hạ tầng chỉ triển khai bước cuối.  <br>

**2. Xây dựng hệ thống demo:** <br>
Quy trình cài đặt trên Cloud, ảo hóa  <br>
Sử dụng các tools: Docker images, scripts, …  <br>
Mục đích:<br>
•	Thử nghiệm Docker <br>
o	Hạ tầng:  1VPS, cấu hình: <br>
		8GB RAM <br>
		4vCPU <br>
		40GB HDD <br>
		Centos 7 <br>
		IP public <br>
		SSH access <br>
		Băng thong: 4Mbps QT, 100Mbps nội địa <br>
•	Thử nghiệm giải pháp scale Life <br>
o	Hạ tầng: 3VPS, cấu hình: <br>
		8GB RAM <br>
		4vCPU <br>
		40GB HDD <br>
		Centos 7 <br>
		IP public <br>
		SSH access <br>
		Băng thông: 4Mbps QT, 100Mbps nội địa <br>

**3. Thiếu các bên liên quan họp:** <br>
Yêu cầu các nhóm tham gia phát triển sản phẩm phải cử người tham gia vào các buổi họp của đội hạ tầng, bảo mật. <br>
Ví dụ: Những người làm về Liferay chỉ biết là chạy trên môi trường java nhưng không biết là chạy trên bản mấy? Có tương thích nhau hay không? <br>

**4. Hạ tầng ở đâu** <br>
Netnam cung cấp hạ tầng hay là đội nào tài trợ? <br>
Yêu cầu cấu hình? <br>

**5. Ưu tiên làm cái gì trước, ai làm những cái gì?**<br>
*Cách 1:* Xây dựng quy trình triển khai hệ thống OpenCPS: Có thể dùng luôn Docker, tạo ra một sản phẩm trước. <br>
*Cách 2:* So sánh đặc điểm một số cách triển khai khác nhau: Docker, vagrant, scripts <br>
Có nên áp dụng công nghệ mới như sử dụng Ansible? -> Nếu sử dụng ansible thì có thể phải thay đổi văn hóa của doanh nghiệp <br>
*Cuối cùng, chốt lại:* <br>
Sẽ sử dụng Docker, viết Docker-file cho việc đóng gói sản phẩm. <br>
Public image lên Repository của Docker để mọi người có thể lấy về sử dụng <br>
Bàn về quy tắc đặt tên <br>

**6. Phần deploy: https://github.com/VietOpenCPS** <br>
	Tạo thư mục con tên là gì? Tạm thời sẽ đặt tên là Liferay <br>

**7. Giải pháp scale hệ thống:** <br>
Requirement kiến trúc ứng dụng, yêu cầu tải <br>
Liferay cluster: Kiến trúc phần mềm có hỗ trợ cho việc cluster không? <br>
Yêu cầu đội phần mềm pubic kiến trúc phần mềm. <br>
Tham khảo: https://www.dev.liferay.com/web/guest/discover/deployment/-/knowledge_base/6-2/liferay-clustering <br>

**8. Phân công:** <br>
Tân.NV: Xây dựng dockerfile cho Liferay all-in-one: Thứ 4 tuần sau 23/3/2016 sẽ có demo <br>
Mr.Thắng + Mr.Hải: Xây dựng kiến trúc Liferay cluster <br>

**9. Vấn đề mời thêm cộng đồng Việt Openstack, Docker Hà Nội tham gia** <br>
Sẽ mời thêm cộng đồng bên ngoài tham gia dự án OpenCPS <br>
