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
* workingStatus: 0: đang làm việc, 1: thôi làm việc
* mappingUserId: ánh xạ 1-1 với tài khoản được cấp trong Liferay
* hasJobPos: quan hệ n-n với vị trí việc làm trong cơ quan
* mainJobPosId: vị trí công việc đảm nhiệm chính

Portlet 1: Quản lý danh bạ người dùng cán bộ (trang backoffice)
* Xem/thêm/sửa/xóa cơ quan. Một cơ quan là workingunit có giá trị isEmployer = 1
* Xem thêm/sửa/xóa phòng ban trong trong một cơ quan
* Xem thêm/sửa/xóa chức vụ (vị trí việc làm) trong một cơ quan, thay đổi phân quyền cho một chức vụ
* Xem thêm/sửa/xóa cán bộ, thay đổi cơ quan quan lý của cán bộ
* Gắn vị trí chức danh việc làm cho cán bộ
* Cấp tài khoản, reset mật khẩu truy cập cho cán bộ
* Gửi email thông báo tài khoản được mở, người dùng cần phải confirm để kích hoạt nó 

Portlet 2: Xem profile cán bộ (trang frontoffice)
* Xem thông tin đăng kí của cán bộ
* Cập nhật thông tin liên lạc của cán bộ
* Thay đổi mật khẩu cá nhân

Portlet 3: Tra cứu danh bạ
* Xem danh bạ cơ quan/phòng ban (danh sách sắp xếp theo cấu trúc phân cấp)
* Xem danh bạ cán bộ sắp xếp theo tên, tìm kiếm nhanh và nâng cao. Chỉ hiện thị danh bạ đối với những người đang còn làm việc
* Cấu hình lựa chọn phạm vi hiển thị danh bạ (trong một cơ quan)

**Service.xml**
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE service-builder PUBLIC "-//Liferay//DTD Service Builder 6.2.0//EN" "http://www.liferay.com/dtd/liferay- service-builder_6_2_0.dtd">
    <service-builder package-path="org.opencps.usermgt">
	<author>khoavd</author>
	<namespace>usermgt</namespace>

	<entity name="WorkingUnit" local-service="true"
		remote-service="true" table="opencps_workingunit">

		<!-- PK fields -->

		<column name="workingunitId" type="long" primary="true" />

		<!-- Audit fields -->

		<column name="companyId" type="long" />
		<column name="groupId" type="long" />
		<column name="userId" type="long" />
		<column name="createDate" type="Date" />
		<column name="modifiedDate" type="Date" />

		<!-- Other fields -->

		<column name="name" type="String" />
		<column name="enName" type="String" />
		<column name="govAgencyCode" type="String"/>
		<column name="parentWorkingUnitId" type="long" />
		<column name="treeIndex" type="String" />
		<column name="address" type="String" />
		<column name="cityCode" type="String" />
		<column name="districtCode" type="String" />
		<column name="wardCode" type="String" />
		<column name="telNo" type="String" />
		<column name="faxNo" type="String" />
		<column name="email" type="String" />
		<column name="website" type="String" />
		<column name="isEmployer" type="boolean" />
		<column name="mappingOrganisationId" type="long" />
		
		<column name="entries" type="Collection" entity="JobPos" 
			mapping-table="WorkingUnit_JobPos" />
		
		<!-- Order -->
		<order by="asc">
			<order-column name="name" />
		</order>

		<!-- Finder methods -->
		<finder name="G_E" return-type="Collection">
			<finder-column name="groupId" />
			<finder-column name="isEmployer" />
		</finder>
		
		<finder name="GroupId" return-type="Collection">
			<finder-column name="groupId" />
		</finder>

		<finder name="G_N" return-type="Collection">
			<finder-column name="groupId"/>
			<finder-column name="name" comparator="LIKE" arrayable-operator="OR"/>
		</finder>

	</entity>

	<entity name="JobPos" local-service="true" remote-service="true"
		table="opencps_jobpos">

		<!-- PK fields -->

		<column name="jobposId" type="long" primary="true" />

		<!-- Audit fields -->

		<column name="companyId" type="long" />
		<column name="groupId" type="long" />
		<column name="userId" type="long" />
		<column name="createDate" type="Date" />
		<column name="modifiedDate" type="Date" />

		<!-- Other fields -->

		<column name="title" type="String" />
		<column name="description" type="String" />
		<column name="workingUnitId" type="long" />
		<column name="directWorkingUnitId" type="long" />
		<column name="leader" type="int" />
		<column name="mappingRoleId" type="long" />

		<!-- Relationships -->
		<column name="entries" type="Collection" entity="Employee" 
			mapping-table="Employee_JobPos" />

		<column name="entries" type="Collection" entity="WorkingUnit" 
			mapping-table="WorkingUnit_JobPos" />

		<!-- Order -->

		<!-- Finder methods -->
		<finder name="G_W" return-type="Collection">
			<finder-column name="groupId" />
			<finder-column name="workingUnitId" />
		</finder>

		<finder name="G_W_D" return-type="Collection">
			<finder-column name="groupId" />
			<finder-column name="workingUnitId" />
			<finder-column name="directWorkingUnitId" />
		</finder>
	</entity>

	<entity name="Employee" local-service="true" remote-service="true"
		table="opencps_employee">

		<!-- PK fields -->

		<column name="employeeId" type="long" primary="true" />

		<!-- Audit fields -->

		<column name="companyId" type="long" />
		<column name="groupId" type="long" />
		<column name="userId" type="long" />
		<column name="createDate" type="Date" />
		<column name="modifiedDate" type="Date" />

		<!-- Other fields -->

		<column name="workingUnitId" type="long" />
		<column name="employeeNo" type="String" />
		<column name="fullName" type="String"/>
		<column name="gender" type="int"/>
		<column name="birthdate" type="Date" />
		<column name="telNo" type="String" />
		<column name="mobile" type="String" />
		<column name="email" type="String" />
		<column name="workingStatus" type="int" />
		<column name="mainJobPosId" type="long" />

		<column name="entries" type="Collection" entity="JobPos" 
			mapping-table="Employee_JobPos" />

		<!-- Order -->
		<order by="asc">
			<order-column name="fullName" />
		</order>

		<!-- Finder methods -->
		<finder name="G_W" return-type="Collection">
			<finder-column name="groupId" />
			<finder-column name="mainJobPosId" />
		</finder>
		
		<finder name="G_W_MJP" return-type="Collection">
			<finder-column name="groupId" />
			<finder-column name="workingUnitId" />
			<finder-column name="mainJobPosId" />
		</finder>
	</entity>

	<exceptions>
		<exception>EmptyWorkingUnitName</exception>
		<exception>EmptyJobPosTitle</exception>
		<exception>DuplicatEgovAgencyCode</exception>
		<exception>DuplicateWorkingUnit</exception>
		<exception>DuplicateJobPos</exception>
		<exception>OutOfLengthUnitName</exception>
		<exception>OutOfLengthUnitEnName</exception>
		<exception>OutOfLengthJobTitle</exception>
		<exception>OutOfLengthFullName</exception>
		<exception>OutOfLengthDescription</exception>
	</exceptions>
    </service-builder>

**portlet-model-hints.xml**

    <?xml version="1.0"?>

    <model-hints>
	<hint-collection name="TEXTAREA">
		<hint name="display-height">105</hint>
		<hint name="display-width">500</hint>
		<hint name="max-length">4000</hint>
	</hint-collection>
	<model name="org.opencps.datamgt.model.DictCollection">
		<default-hints>
			<hint name="display-width">150</hint>
		</default-hints>
		<field name="dictCollectionId" type="long" />
		<field name="companyId" type="long" />
		<field name="groupId" type="long" />
		<field name="userId" type="long" />
		<field name="createDate" type="Date" />
		<field name="modifiedDate" type="Date" />
		<field name="collectionCode" type="String">
			<hint name="max-length">100</hint>
		</field>
		<field name="collectionName" type="String" localized="true">
			<hint name="max-length">255</hint>
		</field>
		<field name="description" type="String">
			<hint-collection name="TEXTAREA" />
		</field>
	</model>
	<model name="org.opencps.datamgt.model.DictItem">
		<field name="dictItemId" type="long" />
		<field name="companyId" type="long" />
		<field name="groupId" type="long" />
		<field name="userId" type="long" />
		<field name="createDate" type="Date" />
		<field name="modifiedDate" type="Date" />
		<field name="dictCollectionId" type="long" />
		<field name="itemCode" type="String">
			<hint name="max-length">100</hint>
		</field>
		<field name="itemName" type="String" localized="true">
			<hint name="max-length">255</hint>
		</field>
		<field name="parentItemId" type="long" />
		<field name="treeIndex" type="String" />
		<field name="issueStatus" type="int" />
		<field name="dictVersionId" type="long" />
	</model>
	<model name="org.opencps.datamgt.model.DictVersion">
		<field name="dictVersionId" type="long" />
		<field name="companyId" type="long" />
		<field name="groupId" type="long" />
		<field name="userId" type="long" />
		<field name="createDate" type="Date" />
		<field name="modifiedDate" type="Date" />
		<field name="dictCollectionId" type="long" />
		<field name="version" type="String" />
		<field name="description" type="String">
			<hint-collection name="TEXTAREA" />
		</field>
		<field name="validatedFrom" type="Date" />
		<field name="validatedTo" type="Date" />
		<field name="issueStatus" type="int" />
	</model>
	<model name="org.opencps.usermgt.model.Employee">
		<field name="employeeId" type="long" />
		<field name="companyId" type="long" />
		<field name="groupId" type="long" />
		<field name="userId" type="long" />
		<field name="createDate" type="Date" />
		<field name="modifiedDate" type="Date" />
		<field name="workingUnitId" type="long" />
		<field name="employeeNo" type="String" />
		<field name="fullName" type="String" >
			<hint name="max-length">255</hint>
		</field>
		<field name="gender" type="int" />
		<field name="birthdate" type="Date" />
		<field name="telNo" type="String" />
		<field name="mobile" type="String" />
		<field name="email" type="String" />
		<field name="workingStatus" type="int" />
		<field name="mainJobPosId" type="long" />
	</model>
	<model name="org.opencps.usermgt.model.JobPos">
		<field name="jobposId" type="long" />
		<field name="companyId" type="long" />
		<field name="groupId" type="long" />
		<field name="userId" type="long" />
		<field name="createDate" type="Date" />
		<field name="modifiedDate" type="Date" />
		<field name="title" type="String" >
			<hint name="max-length">255</hint>
		</field>
		<field name="description" type="String" >
			<hint-collection name="TEXTAREA" />
		</field>
		<field name="workingUnitId" type="long" />
		<field name="directWorkingUnitId" type="long" />
		<field name="leader" type="int" />
		<field name="mappingRoleId" type="long" />
	</model>
	<model name="org.opencps.usermgt.model.WorkingUnit">
		<field name="workingunitId" type="long" />
		<field name="companyId" type="long" />
		<field name="groupId" type="long" />
		<field name="userId" type="long" />
		<field name="createDate" type="Date" />
		<field name="modifiedDate" type="Date" />
		<field name="name" type="String" >
			<hint name="max-length">255</hint>
		</field>
		<field name="enName" type="String">
			<hint name="max-length">255</hint>
		</field>
		<field name="govAgencyCode" type="String" />
		<field name="parentWorkingUnitId" type="long" />
		<field name="treeIndex" type="String" />
		<field name="address" type="String" />
		<field name="cityCode" type="String" />
		<field name="districtCode" type="String" />
		<field name="wardCode" type="String" />
		<field name="telNo" type="String" />
		<field name="faxNo" type="String" />
		<field name="email" type="String" />
		<field name="website" type="String" />
		<field name="isEmployer" type="boolean" />
		<field name="mappingOrganisationId" type="long" />
	</model>
    </model-hints>

**Màn hình chức năng đề xuất:**

![Màn hình danh sách cán bộ](https://farm2.staticflickr.com/1626/25729094131_2981483f08_b.jpg)

![Màn hình thêm cán bộ](https://farm2.staticflickr.com/1702/25197589793_60cb0dbd62_b.jpg)

![Màn hình danh sách chức danh](https://farm2.staticflickr.com/1711/25729093971_a00374ecc7_b.jpg)

**Thêm danh sách cơ quan**
![Màn hình danh sách chức danh](https://farm2.staticflickr.com/1669/25798138146_c2824a7497_b.jpg)

