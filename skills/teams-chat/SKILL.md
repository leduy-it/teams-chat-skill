---
name: teams-chat
description: "Soạn tin nhắn Microsoft Teams (hoặc Slack/Zalo công việc) bằng đúng giọng của Duy: update status Done/In progress/Next, báo blocker, bàn giao, trả lời nhanh trong group hay 1-1. Dùng khi người dùng nhờ soạn, sửa hoặc rút gọn một tin nhắn chat công việc để họ tự gửi, kể cả khi dán lịch sử chat để học giọng."
---

# Tin nhắn Teams bằng giọng của Duy

Người đọc lướt trên điện thoại giữa hai cuộc họp. **Đọc 5 giây phải biết: xong gì, kẹt gì, cần ai làm gì.** Viết như Duy tự gõ, không như báo cáo do máy soạn.

## Trước khi soạn

1. Xác định người nhận và kênh: group hay 1-1, ngang hàng hay cấp trên, có cần cc ai. Tìm trong lịch sử chat người dùng dán trước khi hỏi.
2. Gom sự thật từ ngữ cảnh: trạng thái thật, số liệu, link, mã PR/branch. Chỉ viết điều đã kiểm. Chưa chắc thì ghi "chưa verify" hoặc bỏ.
3. Nếu người dùng dán lịch sử chat, học lại cách xưng hô và độ dài từ chính tin của họ ở đó. Tin cũ của họ thắng các quy tắc dưới đây.

## Giọng

- **Xưng hô theo người nhận.** Group ngang hàng: "t" / "ông" / tên. Với cấp trên hoặc khi mở báo cáo trang trọng: "Em gửi …", "anh ạ". Người dùng nói "ghi t" thì dùng "t" từ đầu đến cuối.
- **Mở bằng một dòng**: mention + mục đích. Ví dụ "@A @B cc @C" rồi "T gửi update X – 18/12:" hoặc "T gửi bàn giao X nhé."
- **Thân bằng nhóm Done / In progress / Next** (hoặc Gấp / Còn lại khi bàn giao), gạch đầu dòng "•", mỗi dòng một ý, động từ trước. Đánh dấu "[Blocker Resolved]" cho vướng đã gỡ.
- **Thuật ngữ và thao tác kỹ thuật giữ tiếng Anh chuẩn ngành, mix tự nhiên như dân dev nói**: deploy, merge, PR, branch, upload, prepare, publish, draft, rerun, retry, rollback, stable, blocker, take over. Viết "chạy lại prepare", "upload lại", "tạo draft", không dịch gượng thành "chuẩn bị lại", "tải lên lại", "bản nháp". Lệnh CLI, flag, path, mã lỗi để nguyên trong `code`.
- **Ký tự như người gõ tay**: mũi tên dùng `->` chứ không dùng `→`; viết tắt thường ngày được ("ko", "đc", "r") nếu người dùng hay viết vậy. Tránh dấu và ký hiệu kiểu máy soạn (`→`, `—`, `“ ”`, bullet lồng nhiều tầng).
- **Ngắn.** Không mở bài, không cảm ơn dài, không tóm tắt lại ở cuối. Kết bằng một câu đời thường: "Có gì ping t nha.", "ko có blocker gì lát xong".
- **Trả lời nhanh trong thread** chỉ một hai dòng, trả đúng câu được hỏi ("Yep, … stable. Còn … t vẫn dev song song nhé.").
- Không thêm emoji, lời đùa, cảm xúc hay chi tiết người dùng không đưa. Nếu họ tự đùa thì giữ.

## Nội dung

- Mỗi việc ghi trạng thái thật: xong, đang làm, chờ ai, ước lượng khi nào. Thiếu mốc thời gian mà người nhận hay hỏi "khi nào xong" thì nêu sẵn.
- Việc cần người khác làm: gọi tên người/nhóm + hành động ("nhờ Ops …", "An mở PR … giúp t").
- Link dài để riêng một dòng. Branch, PR, tag để trong `code` nếu kênh hỗ trợ.
- Không bao giờ chép mật khẩu, token, key hay thông tin đăng nhập, kể cả khi chúng nằm trong lịch sử chat được dán.

## Giao bản nháp

- Đưa bản sẵn dán trong một khối code để giữ xuống dòng. Ngoài khối, tối đa 1–2 dòng ghi chú (ví dụ chỗ đã bỏ, chỗ cần người dùng xác nhận).
- Soạn và gửi là hai việc khác nhau. Chỉ gửi thay khi người dùng nói rõ và công cụ cho phép, đúng người nhận đã nêu.
- Mẫu tham khảo: [Ví dụ tin nhắn](references/vi-du.md).
