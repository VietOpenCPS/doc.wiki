- Báo cáo kết thúc giai đoạn 01 (01/03 đến 04/04/2016)
  - Các module đã hoàn thành:
    - Quản lý danh mục bao gồm các chức năng: thêm/sửa/xóa danh mục, taglib cho việc hiển thị chọn danh mục cho form.
    - Quản lý tài khoản cán bộ: thêm sửa xóa cơ quan, thêm sửa xóa cán bộ. Thêm sửa xóa phân quyền cho chức danh của cán bộ.
    - Quản lý tài khoản công dân: thêm sửa xóa tài khoản công dân, thêm sửa xóa tài khoản doanh nghiệp. Quy trình quản lý đăng ký, kích hoạt tài khoản công dân, doanh nghiệp.

  - Đưa ra phiên bản RC 0.1:
    - Ngày 06/04 đưa lên branch RC0.1 mã nguồn của các module đã hoàn thành chuyển qua giai đoạn Test, QA. => Nhóm DEV chịu trách nhiệm deploy bản lên server QA và đưa code lên nhánh RC0.1.
    - QA Team hoàn thành test case. => QA Team - SonVH (FDS) chịu trách nhiệm.
    - Các vấn đề sau khi Test, QA cần đưa ra kế hoạch cho việc fix => KhoaVD(FDS) chịu trách nhiệm kế hoạch.

- Đặt ra các deadline của dự án
  - Deadline ngày 06/04 các công việc cần hoàn thiện:
    - Deploy phiên bản RC0.1 lên trên hệ thống QA với các chức năng đã hoàn thiện (như trong phần BCKQ ở trên) 

  - Deadline ngày 20/04 (realase RC 0.2)
    - Hoàn thiện giải pháp form động (định hướng sử dụng alpacajs), có thể test chức năng độc lập về giải pháp.
    - Hoàn thiện giải pháp quy trình động (định hướng sử dụng chuyển dịch trạng thái)
    - Hoàn thiện chức năng nộp hồ sơ dịch vụ công cấp 03. Chuyển hồ sơ cho cán bộ sử lý.
    - Cán bộ thụ lý và luân chuyển hồ sơ qua các bước cần xử lý.

  - Deadline ngày 04/05 (tiền realase RC 1.0)
    - Tích hợp sử dụng form động vào trong việc nộp hồ sơ dịch vụ công. 
    - Tích hợp việc định nghĩa quản lý quy trình động cho việc giải quyết hồ sơ
    - Chạy hợp nhất quy trình của một dịch vụ công: 1.đăng ký tài khoản 2.tra cứu dịch vụ công (cấp 2) 3.nộp hồ sơ DVC (cấp 3) 4.Cán bộ tiếp nhận thụ lý hồ sơ 5.Chuyển xử lý theo quy trình 6.Trả kết quả 7.Tra cứu kết quả trên hệ thống.
  - Deadline ngày 15/05 (realase chính thức bản v1.0 lên nhánh master)
    - Hoàn thiện sản phẩm với các chức năng (đang cập nhật...)
- Phân công công việc
  - Module quản lý dịch vụ công cấp 3 
    - TrungNT(FDS), DungLT (FDS)
  - Module quản lý dịch chuyển trạng thái
    - KhoaVD (FDS)
  - Giao diện sản phẩm
    - Mr.AnhTT(FDS)
   
- Quản lý code và báo cáo tiến độ
  - Quy hoạch lại các nhánh feature của trên kho git của dự án sau 06/04. Bổ xung thêm các nhánh cho feature mới, ai chịu trách nhiệm về feature nào cần Push request và commit thường xuyên lên nhánh đó. Cập nhật hàng ngày.
  - Báo cáo tiến độ: cập nhật hàng ngày công việc hoàn thành (link Mr.AnhTT sẽ gửi đến mọi người).

- Các vấn đề tồn tại và cách giải quyết
  - Cần phân việc cho cá nhân, các cá nhân khi nhận đầu việc sẽ chịu trách nhiệm về kế hoạch, deadline mà mình đăng ký(cần phải phù hợp với deadline chung của dự án).
  - Đưa ra kế hoạch về nguồn lực cho dự án.
