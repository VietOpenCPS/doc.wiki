OpenCPS được thiết kế xây dựng trên một nền tảng các công nghệ mở, có khả năng tự động hóa cao trong quy trình xử lý tích hợp dễ dàng với nhiều hệ thống bên ngoài. OpenCPS đảm bảo tính linh hoạt để có thể tùy biến áp dụng theo nhu cầu đa dạng của người dùng trong cơ quan nhà nước. Dưới đây là phân tích về các kĩ thuật, công nghệ chính được lựa chọn áp dụng.  

####Khai báo thành phần hồ sơ và nội dung form động
OpenCPS được xây dựng trên cơ sở một tiêu chuẩn chung về mô hình hóa dữ liệu về thủ tục hành chính và thành phần hồ sơ để thực hiện dịch vụ công ở các mức độ. Mô hình này mang tính tổng quát hóa cao cho phép người dùng có thể khai báo và điều chỉnh dễ dàng một dịch vụ công mới mà không cần phải lập trình thêm. Công cụ khai báo cho phép thực hiện:
* Tạo danh sách các thủ tục hành chính với phân loại theo lĩnh vực nghiệp vụ và cơ quan thực hiện
* Định nghĩa cấu trúc thành phần hồ sơ được áp dụng cho một hoặc một nhóm các thủ tục hành chính. Có các loại thành phần hồ sơ sau được sử dụng trong một bộ hồ sơ:
   * Thành phần hồ sơ chỉ có một loại giấy tờ được khai báo trực tuyến (đơn và các mẫu tờ khai thủ tục)
   * Thành phần hồ sơ chỉ là một loại giấy tờ được đính kèm trực tuyến (bản quét đưa lên mạng)
   * Thành phần hồ sơ được lựa chọn từ nhiều thành phần giấy tờ khác nhau, ví dụ giấy định danh cá nhân có thể dùng như là chứng minh thư, hoặc hộ chiếu
   * Thành phần hồ sơ được bao gồm nhiều giấy tờ với số lượng và tên giấy do người dùng cung cấp theo thực tế khi làm thủ tục, ví dụ thành phần giấy tờ khác trong hồ sơ
   * Thành phần hồ sơ là giấy kết quả sinh ra trong quá trình xử lý hồ sơ      
   * Thành phần dùng để phân nhóm giấy tờ thành các bộ hồ sơ riêng trong một hồ sơ chính       

Giấy tờ để khai báo trực tuyến có nội dung hoàn toàn khác nhau. Dựa trên các công nghệ web thế hệ mới 2.0 hiện nay, nội dung form động hoàn toàn có thể được sinh ra bởi một ngôn ngữ kịch bản. OpenCPS sử dụng alpaca (http://www.alpacajs.org/) để tạo các form khai báo trực tuyến cho thủ tục. Bằng cách sử dụng một bộ công cụ thiết kế form (tham khảo thêm [tại đây](http://www.bmsoft.de/sites/default/files/downloads/zeiterfassung/alpaca/index.html)), người dùng có thể dễ dàng thiết kế một form nhập liệu theo đúng yêu cầu người dùng và kết xuất nó thành chuỗi kịch bản để nhập vào cấu hình OpenCPS.

Sử dụng chuỗi cấu hình này, OpenCPS sẽ tạo ra form đúng như mẫu thiết kế cho người dùng nhập liệu. Toàn bộ dữ liệu của form sau khi nhập bởi người dùng sẽ được lưu trữ dưới định dạng json. Dữ liệu này sẽ được sử dụng để trao đổi và phân tích trong quá trình xử lý hồ sơ. Dữ liệu json được nhập từ form alpaca cũng được dùng làm nguồn để sinh ra một mẫu báo cáo in sử dụng bộ thư viện [JasperReport](https://sourceforge.net/projects/jasperreports/).

Alpaca không chỉ được dùng cho form nhập liệu trực tuyến bởi người làm thủ tục. Công cụ sinh form động cũng được sử dụng để nhập dữ liệu cho các thành phần kết quả khi xử lý hồ sơ. Chính vì vậy một giấy kết quả thủ tục cũng được tùy biến linh hoạt giống như giấy tờ đầu vào. Tuy nhiên khi sử dụng alpaca, dữ liệu của các giấy trong một hồ sơ là hoàn toàn độc lập nhau. Ví dụ tên chủ hồ sơ đều phải được nhập một cách thủ công ít nhất 2 lần ở tờ đơn và giấy kết quả thủ tục. Để tạo ra sự liên kết dữ liệu giữa các giấy tờ và tránh mất thời gian phải nhập liệu lại trên một form, OpenCPS cho phép định nghĩa mẫu dữ liệu cho các trường thông tin trên một form. Khi đó hệ thống sẽ tự động kiểm tra để điền các dữ liệu sẵn có vào cho người dùng theo các cách như sau:
* Lấy giá trị theo thông tin sẵn có của một hồ sơ 
   * _subjectName: tên cá nhân, tổ chức làm thủ tục hành chính
   * _subjectId: mã cá nhân, tổ chức
   * _address: địa chỉ liên lạc
   * _cityCode: mã thành phố
   * _cityName: tên thành phố
   * _districtCode: mã quận
   * _districtName: tên quận
   * _wardCode: mã phường
   * _wardName: tên phường
   * _contactName: tên người liên lạc
   * _contactTelNo: số điện thoại liên lạc
   * _contactEmail: địa chỉ email  
* Lấy theo giá trị đã có trong hồ sơ từ một giấy tờ khác với cú pháp để thể hiện #variable@paper
   * variable: tên biến object trong json.
   * paper: số hiệu của giấy tờ chứa dữ liệu để copy.
* Lấy từ một nguồn chia sẻ thông tin tra cứu trên Internet (ví dụ tên một doanh nghiệp sau khi đã biết mã số thuế). Cú pháp bắt đầu bằng http:// hay https://

####Liên thông dịch vụ công theo mô hình mạng lưới P2P 

Kết nối B2B
Mô hình kết nối P2P
Giao thức trao đổi dữ liệu

Báo cáo dữ liệu SDMX 


Tích hợp thanh toán trực tuyến keypay,...

