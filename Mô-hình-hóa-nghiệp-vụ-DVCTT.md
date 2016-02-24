####Quản lý người dùng

####Quản lý dữ liệu danh mục

####Quản lý thủ tục hành chính
Việc phân tích nghiệp vụ phải xác định được số lượng các thủ tục hành chính có trong hệ thống. Thông tin phân tích về các thủ tục hành chính sẽ tạo ra master data được lưu vào CSDL để phục vụ thực hiện DVC cấp độ 2 và DVC trực tuyến cấp độ 3-4. Mỗi thủ tục hành chính cần được xác định các thành phần hồ và các loại giấy tờ đi kèm với thành phần hồ sơ đó như ví dụ sau.  
Ví dụ kết quả phân tích thủ tục hành chính
Thủ tục hành chính (DossierProc)	Thành phần hồ sơ (DossierDoc)	Kiểu loại	Loại giấy tờ (DossierFile)	Mẫu khai trực tuyến
Thủ tục 1	Thành phần số 1	Bắt buộc	Loại giấy tờ A	FORM01
	Thành phần số 2	Không bắt buộc	Loại giấy tờ B	
	Thành phần số 3	Kết quả xử lý	Loại giấy tờ C 
Loại giấy tờ D	
	…			
Thủ tục 2	…			
	…			
Chú ý: 
-	Phải xác đinh được kiểu loại TP hồ sơ gồm: 1:Đầu vào bắt buộc khi submit; 2: Đầu vào chỉ được bổ sung sau khi submit; 3: Đầu vào không bắt buộc; 4: Kết quả trả về của thủ tục; 5: Kết quả (trung gian) tạo ra trong quá trình xử lý
-	Một thành phần hồ sơ có thể tương ứng với một loại giấy tờ (hay còn gọi là biểu mẫu hồ sơ) hoặc nhiều loại giấy tờ khác nhau. Ví dụ thành phần hồ sơ giấy tờ liên quan đến cá nhân có thể là chứng minh nhân dân hoặc giấy khai sinh. Cùng một loại giấy tờ có thể dùng lại ở nhiều thủ tục khác nhau.
-	Các loại giấy tờ tạo ra cần được đặt tên; nếu có biểu mẫu kèm theo thì phải có số hiệu và liên kết với file đính kèm của biểu mẫu đó

####Quản lý quy trình thủ tục
Mỗi thủ tục hành chính được thực hiện theo một quy trình dành cho cán bộ để giải quyết hồ sơ. Việc phân tích nghiệp vụ phải xác định được các bước xử lý trong quy trình.
Với mỗi bước xử lý trong quy trình cần xác đinh:
•	Số thứ tự bước trong quy trình
•	Tên bước xử lý: sử dụng tính từ trạng thái để đặt tên bước, ví dụ chờ tiếp nhận, chờ thanh toán, chờ lập biên bản,…
•	Số ngày thực hiện xử lý
•	Form xử lý nghiệp vụ. Đối với một số bước sẽ không có form xử lý do không có bất kì thông tin nghiệp vụ nào phải nhập thêm. Tại các bước này sẽ chỉ có chuyển dịch trạng thái được xử lý tự động hoặc do người dùng lựa chọn
•	Các role nghiệp vụ được xử lý tại bước này 
Tại mỗi bước quy trình cần xác đinh thêm các chuyển dịch sang các bước tiếp theo. Thông tin cần mô tả cho mỗi chuyển dịch bước gồm:
•	Tên chuyển dịch: sử dụng động từ để đặt tên chuyển dịch, ví dụ như từ chối, tiếp nhận, yêu cầu bổ sung,…
•	Bước trước và sau chuyển dịch. Nếu là chuyển dịch đầu tiên khi tạo mới hồ sơ thì bước trước = 0. Nếu là chuyển dịch để kết thúc quy trình thì giá trị bước sau được xác lập bằng 0
•	Điều kiện chuyển dịch tự động là trường hợp được kích hoạt tự động bởi máy tính. Nếu điều kiện chuyển dịch tự động được xác định là null thì việc chuyển dịch bước phải do người dùng kích hoạt thông qua nút trên form giao diện. Khi mã điều kiện khác null, hệ thống so sánh mã điều kiện hiện tại của hồ sơ với mã điều kiện của chuyển dịch. Trường hợp có sự trùng khớp thì việc chuyển dịch sẽ được thực hiện. Trường hợp mã điều kiện chuyển dịch là “auto” thì việc chuyển dịch được thực hiện ngay lập tức mà không cần phải so sánh với mã điều kiện hiện tại của hồ sơ. Trường hợp mã điều kiện chuyển dịch là “payed” thì việc chuyển dịch được thực hiện tự động nếu tất cả các yêu cầu thanh toán của hồ sơ đã được kế toán viên xác nhận. 
•	Trạng thái hồ sơ sau khi thực hiện chuyển dịch. Xem thêm danh sách các trạng thái hồ sơ
•	Lựa chọn có phân công người xử lý cho bước tiếp theo (chỉ áp dụng đối với loại chuyển dịch thủ công). Khi đó trên giao diện sẽ tạo combobox cho phép lựa chọn người dùng được phân công xử lý hồ sơ tại bước tiếp theo.
•	Lựa chọn có gửi hồ sơ kết quả về cổng thông tin sau khi thực hiện chuyển dịch bước không
•	Lựa chọn có gửi yêu cầu thanh toán phí ban đầu sau khi thực hiện chuyển dịch bước
•	Lựa chọn chuyển dịch có tạo quy trình con với phiếu xử lý mới không? Xem thêm mô tả quy trình chính/quy trình con 
Trong quá trình xử lý chuyển dịch bước nếu chuyển tới bước kết thúc ở tiến trình xử lý chính thì đồng nghĩa với việc phải đóng hồ sơ.

####Quản lý hồ sơ


