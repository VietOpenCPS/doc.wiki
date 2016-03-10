###DictCollection - Quản lý dữ liệu danh mục

####Cấu trúc Entity

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE service-builder PUBLIC "-//Liferay//DTD Service Builder 6.2.0//EN" "http://www.liferay.com/dtd/liferay-service-builder_6_2_0.dtd">
    <service-builder package-path="org.opencps.datamgt">
	<author>khoavd</author>
	<namespace>datamgt</namespace>

	<entity name="DictCollection" local-service="true" remote-service="true" 
		data-source="opencpsdatasource"	table="opencps_dictcollection">
		
		<!-- PK fields -->

		<column name="dictCollectionId" type="long" primary="true" />

		<!-- Audit fields -->

		<column name="companyId" type="long" />
		<column name="groupId" type="long" />
		<column name="userId" type="long" />
		<column name="createDate" type="Date" />
		<column name="modifiedDate" type="Date" />

		<!-- Other fields -->

		<column name="collectionCode" type="String"/>
		<column name="collectionName" type="String"/>
		<column name="description" type="String"/>

		<!-- Order -->
		<order by="asc">
                    <order-column name="collectionName" />
		</order>

		<!-- Finder methods -->
		<finder name="CollectionCode" return-type="DictCollection" unique="true">
		   <finder-column name="collectionCode" />
		</finder>

	</entity>

	<entity name="DictVersion" local-service="true" remote-service="true" 
		data-source="opencpsdatasource"	table="opencps_dictversion">

		<!-- PK fields -->

		<column name="dictVersionId" type="long" primary="true" />

		<!-- Audit fields -->

		<column name="companyId" type="long" />
		<column name="groupId" type="long" />
		<column name="userId" type="long" />
		<column name="createDate" type="Date" />
		<column name="modifiedDate" type="Date" />

		<!-- Other fields -->

		<column name="dictCollectionId" type="long"/>
		<column name="version" type="String"/>
		<column name="description" type="String"/>
		<column name="validatedFrom" type="Date"/>
		<column name="validatedTo" type="Date"/>
		<column name="issueStatus" type="int"/>

		<!-- Order -->

		<!-- Finder methods -->
		<finder name="DictCollectionId" return-type="Collection">
		   <finder-column name="dictCollectionId" />
		</finder>

	</entity>

	<entity name="DictItem" local-service="true" remote-service="true" 
		data-source="opencpsdatasource"	table="opencps_dictitem">
		
		<!-- PK fields -->

		<column name="dictItemId" type="long" primary="true" />

		<!-- Audit fields -->

		<column name="companyId" type="long" />
		<column name="groupId" type="long" />
		<column name="userId" type="long" />
		<column name="createDate" type="Date" />
		<column name="modifiedDate" type="Date" />

		<!-- Other fields -->

		<column name="dictCollectionId" type="long"/>
		<column name="itemCode" type="String"/>
		<column name="itemName" type="String"/>
		<column name="parentItemId" type="long"/>
		<column name="treeIndex" type="String"/>
		<column name="issueStatus" type="int"/>
		<column name="dictVersionId" type="long"/>

		<!-- Order -->
		<order by="asc">
                    <order-column name="treeIndex" />
		</order>

		<!-- Finder methods -->
		<finder name="CollectionId_ItemCode" return-type="DictItem" where="issueStatus = 1">
		   <finder-column name="dictCollectionId" />
		   <finder-column name="itemCode" />
		</finder>
		<finder name="DictVersionId" return-type="Collection">
		   <finder-column name="dictVersionId" />
		</finder>
		<finder name="DictCollectionId" return-type="Collection">
		   <finder-column name="dictCollectionId" />
		</finder>
		<finder name="ParentItemId" return-type="Collection">
		   <finder-column name="parentItemId" />
		</finder>
		<finder name="TreeIndex" return-type="Collection">
		   <finder-column name="parentItemId" comparator="LIKE" />
		</finder>

	</entity>

	<exceptions>
		<exception>EmptyDictCollectionName</exception>
		<exception>EmptyDictItemName</exception>
		<exception>DuplicateCollection</exception>
		<exception>DuplicateVersion</exception>
		<exception>DuplicateItem</exception>
		<exception>OutOfLengthCollectionName</exception>
		<exception>OutOfLengthItemName</exception>
		<exception>OutOfLengthCollectionDescription</exception>
		<exception>OutOfLengthVesionDescription</exception>
		<exception>OutOfLengthItemDescription</exception>
	</exceptions>

    </service-builder>


####Các hàm API

Thêm mới một collection [`RESTful`]

    DictCollection updateCollection()

Lây bản ghi theo code collection [`RESTful`]

    DictCollection getCollectionByCode()

Xóa – Có kiểm tra phân quyền theo Role

    void deleteCollection()

Kiểm tra xem code đã tồn tại hay chưa

    boolean checkCode()

Kiểm tra xem name của collection đã tồn tại chưa

    boolean checkName()

**Chức năng quản lý phiên bản của nhóm danh mục** `dictversion`

Thêm mới version

    DictCollection updateVersion()

Lấy danh sách các version bởi trạng thái [`RESTful`]

    List<DictCollection> getVersionByStatus()

Lấy danh sách các version bởi collection id [`RESTful`]

    DictCollection getVersionByCollectionId()

Kiểm tra xem version của một collection đã tồn tại hay chưa   

    boolean checkContain()


**Chức năng quản lý DataItem** `dictitem`

Thêm mới [`RESTful`]

    DictDataItem updateDataItem()

Lấy DataItem theo Id [`RESTful`]
    
    DictDataItem getDataItemById()

Lấy danh sách Item. Phục vụ chức năng tìm kiếm [`RESTful`]

    List<DictDataItem> getListItem(String name, String collectionName, String node, int validator, int dataLevel, int start, int end, OderByComperator order)

Đếm danh sách các Item dùng cho hiển thị danh sách chức năng tìm kiếm [`RESTful`]

    int countItem(String name, String collectionName, String node, int validator, int dataLevel)

Kiểm tra xem item đã tồn tại chưa? 
    
    boolean checkContain()