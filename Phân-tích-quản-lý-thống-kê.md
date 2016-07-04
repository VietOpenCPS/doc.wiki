####Các entity dữ liệu

Entity dossierstatistics quản lý thống kê các hồ sơ
* remainingNumber: số kỳ trước chuyển qua
* receivedNumber: số mới tiếp nhận
* ontimeNumber: số trả đúng hạn
* overtimeNumber: số trả trễ hạn
* processingNumber: số đang xử lý chưa đến hạn
* delayingNumber: số trả đang xử lý quá hạn
* month: tháng thống kê
* year: năm thống kê
* govAgencyCode: mã cơ quan tham chiếu theo danh mục GOVERMENT_AGENCY
* domainCode: lĩnh vực nghiệp vụ thủ tục hành chính, tham chiếu danh mục SERVICE_DOMAIN

Entity agencygroup cấu hình nhóm các cơ quan xử lý để thống kê
* govAgencyCode: mã cơ quan tham chiếu theo danh mục GOVERMENT_AGENCY
* govAgencyGroup: nhóm cơ quan 01-trung ương; 02-cấp tỉnh; 03-cấp huyện; 04-cấp xã; 05-tổ chức ủy quyền 
 
Entity về đánh giá nguyên nhân trễ hạn
Mẫu in thống kê theo quy định

