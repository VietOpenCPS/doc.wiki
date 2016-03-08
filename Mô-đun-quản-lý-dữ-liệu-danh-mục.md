Quản lý dữ liệu danh mục một cách tổng quát với các đặc điểm chính sau đây:
- Quản lý được nhiều bộ danh mục khác nhau
- Danh mục có thể cấu trúc dạng danh sách hoặc dạng phân cấp hình cây
- Các mục dữ liệu được biểu diễn gồm mã mục và tên mục
- Có thể tìm kiếm thông tin theo mã mục hoặc tên mục, theo cấu trúc cha-con
- Danh mục được quản lý theo phiên bản có ngày hiệu lực được áp dụng

Các entity dữ liệu

Entity: dictcollection – quản lý tên các bộ danh mục dữ liệu
Các trường
- collectionCode: Mã duy nhất để phân biệt các bộ dữ liệu được sử dụng, ví dụ: ADMINISTRATIVE_REGION, GOVERNMENT_AGENCY
- collectionName: Tên bộ dữ liệu

Entity: dictversion – quản lý các phiên bản phát hành của bộ danh mục 
- dictCollectionId: mã vật lý của bộ danh mục
- version: Mã version xuất bản
- description: Mô tả bộ dữ liệu
- validatedFrom: Ngày bắt đầu có hiệu lực (không được trước ngày hết hạn cuối cùng)
- validatedTo: Ngày hết hạn được xác lập khi tạo phiên bản mới
- issueStatus: Trạng thái phát hành: 0: drafting (đang biên tập); 1: inuse (đang được sử dụng chính thức); 2: exprired (đã hết hạn sử dụng);

Entity: dictitem – quản lý các mục dữ liệu trong bộ danh mục
- collectionCode: tham chiếu mã bộ danh mục dữ liệu
- itemCode:  mã của mục dữ liệu
- itemName: tên mục dữ liệu (có thể đa ngôn ngữ)
- node_1: mã phân cấp 1
- node_2: mã phân cấp 2 (nếu có)
- node_3: mã phân cấp 3 (nếu có)
- node_4: mã phân cấp 4 (nếu có)
- node_5: mã phân cấp 5 (nếu có)
- dataLevel: cấp trong cây phân cấp (từ 1-5)
- validatedFrom: Ngày hiệu lực bắt đầu: null nếu như không bị hạn chế
- validatedTo: Ngày hiệu lực kết thúc: null nếu như không bị hạn chế
- issueStatus: Trạng thái phát hành: 0: drafting (đang biên tập); 1: inuse (đang được sử dụng chính thức); 2: exprired (đã hết hạn sử dụng);

API:
- Tìm kiếm mục dữ liệu theo mã trong một bộ danh mục
- Tìm kiếm tất cả mục dữ liệu trong một bộ danh mục
- Tìm kiếm các mục con của một mục dữ liệu
- Tìm kiếm các mục con và cháu chắt của một mục dữ liệu
- Tìm kiếm các mục dữ liệu theo tên trong một bộ danh mục

Portlet admin dạng đơn giản (không quản lý version của danh mục)
- Xem/thêm/sửa/xóa một bộ danh mục
- Xem/thêm/sửa/xóa mục dữ liệu trong một bộ danh mục. Dữ liệu được xem dưới dạng hình cây

Portlet admin dạng nâng cao (có quản lý danh mục theo version)
- Xem/thêm/sửa/xóa một bộ danh mục
- Tạo một bản dự thảo cho danh mục
- Biên tập dữ liệu dự thảo, thêm/sửa/xóa các mục dữ liệu cho bộ danh mục dự thảo
- Ban hành để sử dụng một bộ danh mục đang dự thảo
- Xem các version bộ danh mục
