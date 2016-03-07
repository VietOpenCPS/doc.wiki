Dự án OpenCPS được phát triển dựa trên phương pháp Agile. Quá trình thực hiện dự án bao gồm các giai đoạn như sau:

####Giai đoạn khởi động
Hình thành ý tưởng, định hướng chiến lược xây dựng hệ thống phần mềm OpenCPS bằng 2 tài liệu
* [[Kiến trúc nghiệp vụ OpenCPS]]
* [[Kiến trúc ứng dụng OpenCPS]]
 
####Giai đoạn phát triển phần mềm
Giai đoạn này được phát triển liên tục theo mô hình vòng lặp các bước như sau:
* Mô tả chi tiết yêu cầu của người dùng về chức năng đối với OpenCPS dưới dạng tài liệu [URS](https://github.com/VietOpenCPS/doc/tree/master/URS)
* Phân tích yêu cầu để xây dựng đặc tả dữ liệu và chức năng của các porlet phần mềm dưới dạng tài liệu [SRS](https://github.com/VietOpenCPS/doc/tree/master/SRS)
* Xác định [[lộ trình phát triển OpenCPS]] với các tính năng cần hoàn thành cho phiên bản kế tiếp
* Thực hiện thiết kế chi tiết phần mềm, mô tả dữ liệu và API dưới dạng tài liệu [SDD](https://github.com/VietOpenCPS/doc/tree/master/SDD)
* Lập trình, kiểm thử đơn vị phần mềm và cập nhật mã nguồn vào nhánh develop theo đúng [[quy tắc làm việc trên kho mã nguồn Github]]
* Release các phiên bản tạm thời vào nhánh releases để đội kiểm thử làm việc. Các bản releases để kiểm thử phải được đánh tag theo ngày tạo ra.
* Tester thực hiện kiểm thử trên release tạm thời mới nhất và phản hồi các lỗi tìm được lên hệ thống github.
* Sửa lỗi phần mềm và cập nhật các bản release tạm thời để thực hiện kiểm thử độc lập 
* Tới một thời điểm mốc được hạn định, thực hiện release phiên bản mới vào nhánh master với tag theo đúng kế hoạch trong lộ trình
* Thực hiện các bước trên với một vòng phát triển mới  

Xem thêm mô tả chi tiết về [[hướng dẫn phát triển phần mềm]]    

####Giai đoạn triển khai
Giai đoạn này liên quan đến triển khai sử dụng phần mềm bao gồm các công việc: 
* Xây dựng các hướng dẫn về chuẩn bị hạ tầng và tạo dựng các kịch bản để tự động hóa quá trình cài đặt OpenCPS kèm theo một số mẫu ứng dụng được dựng sẵn tại kho [deploy](https://github.com/VietOpenCPS/deploy)
* Xây dựng các tài liệu hướng dẫn dành cho các đối tượng người sử dụng OpenCPS
* Thực hiện hotfix phần mềm đối với các phiên bản đã được triển đến tay người dùng trên một nhánh riêng hotfix tại kho github. Sau khi kiểm thử khắc phục hết lỗi hotfix thì thực hiện phát hành phiên bản mới vào nhánh master và đồng thời merge lại các sửa đổi lỗi hotfix vào nhánh develop.  

Quy định đánh nhãn version OpenCPS với 3 số a.b.c trong đó:
* a đánh số dòng sản phẩm của OpenCPS, a chỉ được tăng khi có sự thay đổi lớn về kiến trúc hoặc cải tiến lớn về chức năng sản phẩm 
* b tăng tuần tự theo từng vòng phát triển (spin) của sản phẩm OpenCPS
* c được tăng cho mỗi lần phát hành bản hotfix cho một bản đã phát hành trong lộ trình

Ví dụ các nhãn 1.0.0, 1.1.0, ...  được dùng cho các phiên bản phát hành trong lộ trình, 1.0.1, 1.0.2, 1.1.1,... là nhãn được dùng cho các phiên bản hotfix.