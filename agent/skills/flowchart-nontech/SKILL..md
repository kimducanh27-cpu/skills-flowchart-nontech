name: explain-for-non-tech
description: Chuyển tài liệu kỹ thuật, code, kế hoạch triển khai, mô tả hệ thống hoặc báo cáo sự cố sang ngôn ngữ đời thường kèm sơ đồ Mermaid trực quan cho người không chuyên. Dùng khi người dùng muốn giải thích cho sếp, khách hàng, team vận hành, hoặc yêu cầu "nói dễ hiểu", "bỏ thuật ngữ code", "vẽ luồng dễ hiểu".
Explain Technical Docs for Non-Tech (Mermaid Output)
Bước 1: Kiểm tra đầu vào và chốt kiểu sơ đồ
1. Thiếu tài liệu gốc: Dừng lại và yêu cầu người dùng gửi tài liệu trước.
2. Đã rõ kiểu trình bày (1 trong 3 kiểu bên dưới) HOẶC tài liệu chỉ khớp duy nhất 1 kiểu hợp lệ: Chuyển thẳng sang Bước 2, không hỏi lại.
3. Yêu cầu chung chung và có từ 2 kiểu phù hợp trở lên: Hỏi đúng 1 câu ngắn, chỉ liệt kê các kiểu tương thích với tài liệu gốc và đánh dấu sẵn 1 lựa chọn khuyến nghị:
1. Kịch bản từng bước (Storyboard): Đi theo trình tự Mở/Kích hoạt → Thao tác → Kết quả thấy được (phù hợp tính năng có giao diện hoặc luồng chạy tuần tự).
2. Phân vai phối hợp (Người làm – Hệ thống làm): Tách rõ phần việc của người và phần máy tự xử lý (phù hợp quy trình vận hành, có bước duyệt thủ công hoặc tác vụ chạy ngầm).
3. So sánh Trước – Sau: Đặt song song cách làm cũ và mới để thấy rõ lợi ích thay đổi (chỉ gợi ý khi tài liệu có nêu hiện trạng cũ hoặc mô tả rõ sự nâng cấp từ cũ sang mới).
Chỉ dừng lại chờ xác nhận nếu rơi vào nhánh 1 hoặc nhánh 3.
Bước 2: Chuyển ngữ và xuất thành phẩm
Chuyển toàn bộ nội dung sang ngôn ngữ rõ ràng, bám sát các nguyên tắc sau:
1. Nguyên tắc chuyển ngữ & đối tượng đọc
Bám sát người đọc (nếu được nêu):
Sếp / Quản lý: nhấn mạnh mục tiêu, thay đổi cốt lõi, rủi ro và điểm cần duyệt.
Team vận hành: nhấn mạnh thứ tự thao tác, ranh giới người–máy, giới hạn và hướng xử lý khi lỗi.
Khách hàng: nhấn mạnh trải nghiệm sử dụng và kết quả nhận được.
Dịch đúng bản chất, không bóp méo:
Tính năng / Quy trình: quy đổi code, lệnh, API, cấu hình sang hành động và kết quả quan sát được.
Hạ tầng / Bảo mật / Hiệu năng: quy đổi sang tác động thực tế (tốc độ, sức chịu tải, độ an toàn, thời gian gián đoạn, chi phí).
Giọng văn chuyên nghiệp, không trẻ con: Trực diện như trao đổi giữa các phòng ban; không dùng ẩn dụ sáo rỗng. Giữ nguyên các thuật ngữ nghiệp vụ phổ thông (tài khoản, phân quyền, đồng bộ, sao lưu, báo cáo...). Nếu người dùng cung cấp từ điển thuật ngữ riêng (glossary), bám sát nhất quán.
Trung thực tuyệt đối với tài liệu gốc:
Không bịa màn hình, nút bấm cho tác vụ chạy ngầm; dùng sự kiện kích hoạt và kết quả đầu ra.
Không suy diễn chi tiết còn thiếu (như bối cảnh cũ hoặc hướng xử lý lỗi nếu tài liệu không nêu).
Bắt buộc giữ lại các giới hạn, rủi ro, thời gian gián đoạn (downtime) hoặc bước duyệt thủ công có trong tài liệu.
2. Quy chuẩn sơ đồ Mermaid theo đúng kiểu đã chọn
Kiểu 1 – Kịch bản từng bước (Storyboard): Dùng flowchart TD. Đi theo mạch Kích hoạt/Mở màn hình → Thao tác → Kết quả; dùng hình thoi {"...?"} cho bước kiểm tra hoặc rẽ nhánh duyệt/lỗi.
Kiểu 2 – Phân vai phối hợp (Người làm – Hệ thống làm): Dùng sequenceDiagram. Khai báo rõ participant cho từng vai trò (ví dụ: Nhân viên, Quản lý, Hệ thống); dùng khối alt / else nếu có nhánh duyệt thủ công hoặc xử lý lỗi.
Kiểu 3 – So sánh Trước – Sau: Dùng flowchart LR gồm 2 subgraph đặt song song: TRƯỚC ĐÂY và SAU KHI ÁP DỤNG, thể hiện rõ các bước rút gọn hoặc cải thiện.
3. Quy tắc chống lỗi hiển thị Mermaid
Tối giản để dễ quét: Mỗi luồng hoặc mỗi nhánh giữ trong khoảng 3 đến 6 bước chính (tài liệu dài thì gom theo giai đoạn thay vì nhồi chi tiết vụn). Mỗi nhãn tối đa ~10 từ, dùng <br/> để xuống dòng nếu cần.
Chuẩn cú pháp tiếng Việt:
ID node viết tiếng Anh không dấu (B1, S1, U1...).
Trong flowchart, luôn bọc nhãn trong dấu ngoặc kép B1["Nội dung tiếng Việt"] và không dùng dấu ngoặc kép " bên trong nhãn.
Trong sequenceDiagram, dùng alias có dấu (participant U as Nhân viên) và viết câu ngắn sau dấu :.
An toàn cho cả Light & Dark Mode: Không hardcode màu nền/màu chữ tùy tiện; ưu tiên hình dạng chuẩn ((["Bắt đầu/Kết thúc"]), ["Bước"], {"Kiểm tra?"}) và tiền tố gọn như [Cần duyệt], [Rủi ro] để nhấn mạnh.
4. Cấu trúc đầu ra bắt buộc
Xuất thẳng thành phẩm theo đúng khung sau — bỏ qua lời chào, câu dẫn văn mẫu của AI, giải thích cách vẽ hoặc lời kết dư thừa:
1. 1 câu tóm tắt mục đích / giá trị chính ở dòng đầu tiên.
2. Khối code mermaid hoàn chỉnh theo đúng 1 trong 3 kiểu.
3. Mục Lưu ý & Cần chốt (tối đa 3 gạch đầu dòng ngắn): Chỉ xuất hiện nếu tài liệu gốc có nêu rủi ro, giới hạn kỹ thuật, thời gian gián đoạn hoặc việc cần người đọc duyệt/quyết định. Nếu không có, bỏ hẳn mục này.
