Quản lý cơ cấu tổ chức trong cơ quan nhà nước bao gồm các thông tin sau
* Các cơ quan, đơn vị trong cây phân cấp tổ chức
* Các vị trí, chức danh việc làm trực thuộc mỗi đơn vị
* Cán bộ đảm nhiệm cho mỗi chức danh vị trí việc làm của đơn vị

Các entity dữ liệu

Entity - workingunit quản lý các cơ quan và đơn vị trực thuôc
* name: tên đơn vị
* enName: tên tiếng Anh của đơn vị (optional)
* govAgencyCode: mã số quản lý nhà nước của cơ quan, tham chiếu danh mục GOVERNMENT_AGENCY
* parentWorkingUnitId: tham chiếu đơn vị cha
* treeIndex: chuỗi index cây thư mục 1, 1.1, 1.1.1,... 
* address: địa chỉ cơ quan
* cityCode: mã tỉnh thành, tham chiếu danh mục ADMINISTRATIVE_REGION
* districtCode: mã quận huyên, tham chiếu danh mục ADMINISTRATIVE_REGION 
* wardCode: mã phường xã, tham chiếu danh mục ADMINISTRATIVE_REGION 
* telNo: số điện thoại liên hệ
* faxNo: số fax liên hệ
* email: email cơ quan
* website: địa chỉ trang web cơ quan
* isEmployer: là cấp cơ quan có ủy quyền quản lý các cán bộ
* mappingOrganisationId: ánh xạ 1-1 với tổ chức trong Liferay 

Entity - jobpos quản lý các vị trí việc làm trong cơ quan có quản lý cán bộ
* title: tên vị trí công việc
* description: mô tả vị trí công việc
* workingUnitId: tham chiếu đơn vị quản lý vị trí việc làm
* directWorkingUnitId: bộ phận làm việc trực tiếp của vị trí việc làm
* leader: vị trí leader của đơn vị làm việc - 0: thông thường, 1: cấp trưởng, 2: cấp phó
* mappingRoleId: ánh xạ 1-1 giữa vị trí việc làm với một role trong Liferay 
* hasEmployees: quan hệ n-n với cán bộ

Entity - employee quản lý danh sách cán bộ công tác trong một cơ quan
* workingUnitId: tham chiếu cơ quan quản lý cán bộ
* employeeNo: mã số quản lý cán bộ trong cơ quan
* fullName: tên đầy đủ
* gender: giới tính
* birthdate: ngày sinh
* telNo: số điện thoại cố đinh
* mobile: số di động
* email: địa chỉ email
* mappingUserId: ánh xạ 1-1 với tài khoản được cấp trong Liferay
* hasJobPos: quan hệ n-n với vị trí việc làm trong cơ quan
* mainJobPosId: vị trí công việc đảm nhiệm chính

Portlet 1: Quản lý danh bạ người dùng cán bộ (trang frontoffice và backoffice)
* Xem danh sách cơ quan có sắp xếp theo phân cấp đơn vị và lọc theo cơ quan
* Thêm/sửa/xóa cơ quan, đơn vị trong cơ quan (phải kiểm tra phân quyền cho người dùng quản trị)
* Xem/thêm/sửa/xóa danh sách vị trí việc làm trong một cơ quan (người dùng quản trị mới được xem vị trí việc làm)
* Thay đổi phân quyền cho các vị trí việc làm
* Xem danh sách cán bộ sắp xếp theo tên và lọc theo cơ quan, tìm kiếm theo tên
* Thêm/sửa/xóa thông tin cán bộ trong một cơ quan
* Gắn vị trí chức danh việc làm cho cán bộ
* Cấp tài khoản, reset mật khẩu truy cập cho cán bộ
* Gửi email thông báo tài khoản được mở, người dùng cần phải confirm để kích hoạt nó 

Portlet 2: Xem profile cán bộ (trang frontoffice)
* Xem thông tin đăng kí của cán bộ
* Cập nhật thông tin liên lạc của cán bộ
* Thay đổi mật khẩu cá nhân
