####Kiến trúc logic
OpenCPS được phát triển trên nền tảng Liferay. Cấu trúc ứng dụng bao gồm các thành phần:
* **DB Service**: Tầng truy cập dữ liêu cung cấp các dịch vụ truy vấn CSDL thông qua Hibernate. 
* **API Service**: Tầng nghiệp vụ cung cấp hàm chức năng theo nghiệp vụ của dịch vụ công trực tuyến   
* **Restful API**: Tầng nghiệp vụ cung cấp giao diện (inteface) cho các ứng dụng dưới dịch vụ web dạng micro service
* **Backend UI**: Tầng trình diễn cung cấp giao diện web cho người dùng quản trị hệ thống
* **Frontend UI**: Tầng trình diễn cung cấp giao diện web trên Liferay cho người dùng đầu cuối là công dân, tổ chức và cán bộ.
* **Mobile UI**: Tầng trình diễn cung cấp giao diện native trên thiết bị mobile 
* **Web Plugin**: Tầng trình diễn cung cấp giao diện web dựa trên Ajax được chạy các nền tảng web khác như Sharepoint, Nukeviet, Joomla,...

OpenCPS được đóng thành các gói bao gồm
* **OpenCPS Backend**: chứa các thành phần DB Service, API Service, Restful Service và Backend UI
* **OpenCPS Frontend**: chứa giao diện frontend cho công dân, doanh nghiệp (portal) và giao diện cho cán bộ (backoffice)
* **OpenCPS Mobile**: giao diện frontend chạy trên mobile dùng hệ điều hành Android, IOS
* **OpenCPS Nukeviet**: giao diện frontend chạy trên Nukeviet
* **OpenCPS Sharepoint**: giao diện frontend chạy trên Sharepoint

####Kiến trúc triển khai

OpenCPS hỗ trợ nhiều phương án triển khai khác nhau tùy thuộc vào nhu cầu của người dùng
* **Triển khai tập trung**: 
* **Triển khai phân tán**: 