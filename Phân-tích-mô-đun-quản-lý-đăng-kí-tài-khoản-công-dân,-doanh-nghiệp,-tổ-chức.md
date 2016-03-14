Entity - Citizen quản lý danh sách công dân làm thủ tục
* fullName: Họ và tên đầy đủ
* personalId: Số chứng minh thư
* gender: Giới tính
* birthdate: Ngày sinh
* address: Địa chỉ thường trú
* cityCode: Mã tỉnh thành, tham chiếu danh mục ADMINISTRATIVE_REGION
* districtCode: Mã quận huyện, tham chiếu danh mục ADMINISTRATIVE_REGION
* wardCode: Mã quận huyện, tham chiếu danh mục ADMINISTRATIVE_REGION
* telNo: Số điện thoại liên lạc
* email: Email cá nhân
* attachFile: File chứng minh thư đính kèm
* mappingUserId: ánh xạ 1-1 với tài khoản người dùng Liferay
Quy trình kích hoạt, thay đổi mật khẩu tài khoản cá nhân dùng theo chuẩn quản lý tài khoản của Liferay. Tất cả tài khoản công dân phải được xác nhận bởi người quản trị trước khi được kích hoạt sử dụng.

Entity - Business quản lý thông tin các tổ chức/doanh nghiệp
* name: Tên tổ chức/doanh nghiệp 
* enName: Tên tiếng Anh của tổ chức/doanh nghiệp
* shortName: Tên viết tắt của tổ chức/doanh nghiệp
* businessType: Tham chiếu loại hình tổ chức/doanh nghiệp theo danh mục BUSINESS_TYPE
* idNumber: Mã số tổ chức/doanh nghiệp
* businessDomains: Lĩnh vực hoạt động của tổ chức/doanh nghiệp, tham chiếu danh mục BUSINESS_DOMAIN
* cityCode: Mã tỉnh thành, tham chiếu danh mục ADMINISTRATIVE_REGION
* districtCode: Mã quận huyện, tham chiếu danh mục ADMINISTRATIVE_REGION
* wardCode: Mã quận huyện, tham chiếu danh mục ADMINISTRATIVE_REGION
* telNo: Số điện thoại liên lạc
* email: Email cơ quan
* representativeName: Tên người đại diện pháp luật
* representativeRole: Tên người đại diện pháp luật
* attachFile: File đăng kí đính kèm
* mappingOrganizationId: Ánh xạ 1-1 với tổ chức trong Liferay
* mappingUserId: Ánh xạ 1-1 với tài khoản người dùng trong Liferay
Quy trình kích hoạt, thay đổi mật khẩu tài khoản tổ chức dùng theo chuẩn quản lý tài khoản của Liferay. Tất cả tài khoản tổ chức phải được xác nhận bởi người quản trị trước khi được kích hoạt sử dụng.

Entity - businessAccount quản lý các tài khoản phụ cấp cho nhân viên trong một doanh nghiệp
* businessId: Tham chiếu tới một tổ chức doanh nghiệp
* fullName: Tên đầy đủ của người trong trong tổ chức/doanh nghiệp
* workingRole: Vị trí công việc trong doanh nghiệp
* telNo: Số điện thoại liên lạc
* email: Địa chỉ email công tác
* mappingUserId: ánh xạ 1-1 với tài khoản người dùng trong Liferay
* hasPermissions: Các quyền đặc biệt được cấp cho tài khoản phụ
Quy trình kích hoạt, thay đổi mật khẩu tài khoản tổ chức dùng theo chuẩn quản lý tài khoản của Liferay. Tài khoản phụ được kích hoạt tự động mà không cần xác thực của người quản trị.

Portlet - Đăng kí tài khoản công dân

Portlet - Đăng kí tài khoản tổ chức

Portlet -  