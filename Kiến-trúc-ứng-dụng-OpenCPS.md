####Kiến trúc thành phần
OpenCPS được phát triển trên nền tảng Liferay. Cấu trúc ứng dụng bao gồm các thành phần:
* **DB Service**: Tầng truy cập dữ liêu cung cấp các dịch vụ truy vấn CSDL thông qua Hibernate. 
* **API Service**: Tầng nghiệp vụ cung cấp hàm chức năng theo nghiệp vụ của dịch vụ công trực tuyến   
* **Restful API**: Tầng nghiệp vụ cung cấp giao diện (inteface) cho các ứng dụng dưới dịch vụ web dạng micro service
* **Backend UI**: Tầng trình diễn cung cấp giao diện web cho người dùng quản trị hệ thống
* **Frontend UI**: Tầng trình diễn cung cấp giao diện web trên Liferay cho người dùng đầu cuối là công dân, tổ chức và cán bộ. Giao diện frontend được phân tách làm 2 loại dành cho công dân, doanh nghiệp (cổng dịch vụ/portal) và dành cho cán bộ (back-office)
* **Mobile UI**: Tầng trình diễn cung cấp giao diện native trên thiết bị mobile 
* **Web Plugin**: Tầng trình diễn cung cấp giao diện web dựa trên Ajax được chạy trên các nền tảng web khác như Sharepoint, Nukeviet, Joomla,...

OpenCPS được đóng thành các gói bao gồm
* **OpenCPS**: là gói chính của dự án chạy trên nền tảng Liferay với đầy đủ các thành phần DB Service, API Service, Restful Service, Backend UI và Frontend UI.
* **OpenCPS Mobile**: là ứng dụng frontend chạy trên mobile. Có 2 phiên bản của ứng dụng tương thích với hệ điều hành Android và IOS.
* **OpenCPS Nukeviet**: là ứng dụng frontend dạng plugin chạy trên nền tảng Nukeviet
* **OpenCPS Sharepoint**: là ứng dụng frontend dạng plugin chạy trên nền tảng chạy trên Sharepoint

####Kiến trúc triển khai
OpenCPS hỗ trợ 2 phương án triển khai tùy thuộc vào nhu cầu của người dùng
* **Triển khai tập trung**:  
Ứng dụng dành cho công dân, doanh nghiệp và cán bộ được triển khai trên cùng một CSDL tập trung. Một thành phần backend chung được sử dụng cho tất cả các loại frontend gồm giao diện cho công dân doanh nghiệp, giao diện cho cán bộ và các giao diện mobile.
* **Triển khai phân tán**:  
Ứng dụng dành cho công dân, doanh nghiệp được triển khai độc lập với ứng dụng dành cho cán bộ trên CSDL khác nhau. Khi đó cho phép triển khai nhiều ứng dụng nghiệp vụ (dành cho cán bộ) theo các chuyên ngành khác nhau nhưng luôn chỉ có 1 giao diện thống nhất dành cho công dân và doanh nghiệp. Khi đó sẽ có nhiều thành phần backend được triển khai phân tán tương ứng với các frontend của người dùng. Ưu điểm của phương án triển khai này là linh hoạt theo mô hình tổ chức phân cấp của cơ quan của bộ ngành và địa phương.

####Tích hợp với phần mềm quản lý dữ liệu chuyên ngành
OpenCPS là phần mềm lõi quản lý hồ sơ và quy trình xử lý cho mọi thủ tục hành chính. Phần mềm này chỉ quản lý về mặt hồ sơ mà không quản lý được dữ liệu chuyên ngành có trong hồ sơ. Trong thực tế, khi kết thúc hoặc trong quá trình xử lý hồ sơ, các dữ liệu chuyên ngành có nhu cầu được cập nhật vào một CSDL chuyên ngành để quản. Việc cập nhật dữ liệu chuyên ngành này sẽ được xử lý bởi một ứng dụng chuyên ngành độc lập với OpenCPS.

Có 2 phương án phát triển và tích hợp ứng dụng chuyên ngành với OpenCPS:
* **Phát triển trên nền tảng Liferay.** Khi đó ứng dụng chuyên ngành được triển khai trên cùng hệ thống máy chủ với thành phần backend của OpenCPS và chia sẻ dùng chung nền tảng Liferay trong đó có các tài khoản người dùng. Đây là phương án tích hợp chặt phù hợp với các ứng dụng được phát triển mới trên cùng một nền tảng thống nhất
* **Phát triển ứng dụng chuyên ngành với nền tảng độc lập với OpenCPS.** Đây là phương án tích hợp lỏng, phần mềm ứng dụng chuyên ngành có thể được phát triển bằng ngôn ngữ hay nền tảng bất kì. Ứng dụng phải có các đặc điểm cần thiết sau để có thể tích hợp được với OpenCPS:
    * Cung cấp giao diện web
    * Hỗ trợ xác thực người dùng qua SSO
    * Giao tiếp trao đổi dữ liệu với phần mềm OpenCPS qua dịch vụ web dạng restful