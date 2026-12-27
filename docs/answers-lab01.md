# Trả lời câu hỏi Lab 01

## 1. Vì sao dùng git mv?
git mv vừa chuyển tệp vừa đưa thay đổi vào staging trong một lệnh. Git nhận ra đây là đổi tên chứ không phải xóa rồi thêm mới, nên xem lại lịch sử cũ của tệp được bằng git log --follow.

## 2. release/lab01 có phải baseline không?
Có. Đây là phiên bản đã chốt để nộp, muốn sửa phải đi qua nhánh hotfix và Pull Request. Tuy nhiên nhánh vẫn có thể di chuyển khi có hotfix, nên muốn định danh chính xác một phiên bản thì cần gắn thêm tag.

## 3. Vì sao không commit thẳng lên master dù làm một mình?
Để master luôn ở trạng thái chạy được. Mỗi thay đổi có Pull Request ghi rõ mục đích và cách kiểm thử, nên dễ xem lại, và nếu sai thì hoàn tác được cả nhóm thay đổi.
