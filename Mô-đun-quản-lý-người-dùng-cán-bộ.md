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

Portlet: Tra cứu danh bạ tổ chức/cán bộ
* Xem danh sách cơ quan (sắp xếp theo phân cấp đơn vị)
* Xem danh sách cán bộ (có lọc theo cơ quan quản lý)

Portlet: Quản lý danh bạ người dùng cán bộ (ứng dụng back-office)
* Xem/thêm/sửa/xóa cơ quan, đơn vị trong cơ quan 
* Xem/thêm/sửa/xóa danh sách vị trí việc làm trong một cơ quan
* Xem/thêm/sửa/xóa thông tin cán bộ trong một cơ quan
* Cấp tài khoản, thay đổi mật khẩu truy cập cho một cán 
* Thay đổi phân quyền cho các vị trí việc làm