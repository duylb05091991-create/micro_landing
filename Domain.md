# Domain:
Micro Lending - Sản phẩm Tín chấp (Unsecured Loan) & Thấu chi (Overdraft)

## Micro Lending - Sản phẩm Tín chấp (Unsecured Loan) & Thấu chi (Overdraft)

**Nó là gì.** Bối cảnh có giới hạn (bounded context) của prototype này là nền tảng Micro Lending cung cấp hai sản phẩm cho vay dành cho khách hàng cá nhân đang đi làm hưởng lương và là khách hàng hiện hữu của ngân hàng: (1) **Tín chấp (Unsecured Loan)** - khoản vay không tài sản đảm bảo với hạn mức tối đa 100 triệu VND và thời hạn tối đa 7 năm; (2) **Thấu chi (Overdraft)** - hạn mức tín dụng xoay vòng gắn với tài khoản lương, cho phép số dư tài khoản âm tối đa bằng hạn mức đã duyệt (tối đa 100 triệu VND), lãi chỉ tính trên số tiền thực tế sử dụng. Prototype bao phủ toàn bộ vòng đời: chấm điểm tín dụng, phê duyệt hạn mức, giải ngân, trả nợ và xem xét nâng hạn mức.

**Ranh giới trong / ngoài.** Trong: phê duyệt hạn mức dựa trên điểm tín dụng và lương, tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC, lãi suất cá nhân hóa, quản lý danh sách trắng & danh sách đen, quản lý khoản vay (lịch trả nợ, nhắc nợ, trả nợ), và hệ thống phê duyệt theo quy tắc kết hợp phân quyền phê duyệt. Ngoài: bất cứ thứ gì không phải là sản phẩm tín chấp hoặc thấu chi cho khách hàng đi làm hưởng lương là khách hàng hiện hữu của ngân hàng (xem Ngoài phạm vi).

**Tác nhân và hệ thống.** Khách hàng (người đi làm hưởng lương, khách hàng hiện hữu của ngân hàng); ngân hàng lõi (sổ cái tài khoản); hệ thống Credit Scoring và CIC (nguồn điểm tín dụng); kho lưu trữ danh sách trắng & danh sách đen; hệ thống quản lý khoản vay (lịch trả nợ, nhắc nợ, xử lý trả nợ); hệ thống phê duyệt (theo quy tắc, theo phân quyền).

**Luồng chính (Happy path).** Khách hàng đăng ký sản phẩm vay (tín chấp hoặc thấu chi) → hệ thống tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC dựa trên lương và lịch sử tín dụng → hệ thống tính hạn mức và lãi suất cá nhân hóa → phê duyệt theo quy tắc được thông qua → phê duyệt theo phân quyền được xác nhận → khoản vay/hạn mức được kích hoạt → khách hàng sử dụng → hệ thống gửi nhắc nợ → khách hàng trả nợ → hệ thống đề xuất nâng hạn mức dựa trên lịch sử thanh toán.

**Các trường hợp từ chối / thất bại / biên.** Khách hàng nằm trong danh sách đen → từ chối. Điểm tín dụng dưới ngưỡng → từ chối hoặc hạ hạn mức. Tỷ lệ nợ trên thu nhập (DTI) vượt ngưỡng → từ chối hoặc hạ hạn mức. Đề xuất nâng hạn mức chỉ khi có lịch sử thanh toán đúng hạn ổn định. Khách hàng trong danh sách trắng được ưu tiên xử lý. Phê duyệt yêu cầu cả quy tắc thông qua lẫn người phê duyệt có thẩm quyền.

**Vì sao quan trọng với mô hình hóa.** Sơ đồ ngữ cảnh và container phải thể hiện một bối cảnh có giới hạn duy nhất với hai sản phẩm (tín chấp và thấu chi) dùng chung các dịch vụ nội bộ: tích hợp điểm tín dụng, phê duyệt và quản lý khoản vay. Sơ đồ tuần tự phải thể hiện bước tích hợp điểm tín dụng trước khi phê duyệt hạn mức, và bước phê duyệt theo phân quyền trước khi kích hoạt.

# Phạm vi (Scope):
- Sản phẩm tín chấp (Unsecured Loan) cho người đi làm hưởng lương
- Sản phẩm thấu chi (Overdraft) cho người đi làm hưởng lương
- Tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC
- Lãi suất cá nhân hóa dựa trên chấm điểm tín dụng
- Quản lý danh sách trắng & danh sách đen
- Quản lý khoản vay: lịch trả nợ, nhắc nợ, xử lý trả nợ
- Hệ thống phê duyệt: quản lý theo quy tắc, phê duyệt theo phân quyền
- Đề xuất nâng hạn mức tự động

## Sản phẩm tín chấp (Unsecured Loan) cho người đi làm hưởng lương

**Nó là gì.** Khoản vay tín chấp (không tài sản đảm bảo) dành cho người đi làm hưởng lương là khách hàng hiện hữu của ngân hàng. Hạn mức vay tối đa 100 triệu VND, thời hạn vay tối đa 7 năm, dựa trên lương và điểm tín dụng. Lãi suất được cá nhân hóa theo điểm tín dụng của từng khách hàng.

**Ranh giới trong / ngoài.** Trong: phê duyệt hạn mức, giải ngân một lần, tính lãi trên dư nợ, trả nợ theo kỳ hạn, xem xét lại hạn mức. Ngoài: các sản phẩm vay khác (thế chấp, vay mua xe, thẻ tín dụng), khách hàng không hưởng lương, khách hàng không phải là khách hàng hiện hữu của ngân hàng.

**Tác nhân và hệ thống.** Khách hàng; ngân hàng lõi (sổ cái tài khoản); hệ thống chấm điểm tín dụng; hệ thống quản lý khoản vay.

**Luồng chính.**

1. Khách hàng đăng ký khoản vay tín chấp.
2. Hệ thống xác thực khách hàng là khách hàng hiện hữu và đang đi làm hưởng lương.
3. Hệ thống tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC.
4. Hệ thống tính hạn mức (tối đa 100 triệu VND), thời hạn (tối đa 7 năm) và lãi suất cá nhân hóa.
5. Hệ thống phê duyệt đánh giá theo quy tắc và chuyển phê duyệt theo phân quyền.
6. Khoản vay được giải ngân.
7. Hệ thống tính lãi trên dư nợ.
8. Khách hàng trả nợ theo kỳ hạn.

**Các trường hợp từ chối / thất bại / biên.** Khách hàng trong danh sách đen → từ chối. Điểm tín dụng quá thấp → từ chối hoặc hạ hạn mức. Khách hàng không hưởng lương → từ chối. Chỉ nâng hạn mức khi có lịch sử thanh toán đúng hạn ổn định. Khách hàng danh sách trắng được ưu tiên xử lý.

**Vì sao quan trọng với mô hình hóa.** Sơ đồ tuần tự phải thể hiện bước chấm điểm tín dụng trước khi phê duyệt hạn mức. Khoản vay tín chấp có vòng đời theo kỳ hạn cố định với lịch trả nợ định kỳ.

## Sản phẩm thấu chi (Overdraft) cho người đi làm hưởng lương

**Nó là gì.** Một hạn mức tín dụng xoay vòng dành cho người đi làm hưởng lương là khách hàng hiện hữu của ngân hàng. Tài khoản lương của khách hàng có thể bị âm tối đa bằng hạn mức đã duyệt, tối đa 100 triệu VND dựa trên lương và điểm tín dụng. Lãi chỉ tính trên số tiền thực tế sử dụng.

**Ranh giới trong / ngoài.** Trong: phê duyệt hạn mức, giải ngân khi số dư âm, tính lãi trên số tiền đã sử dụng, trả nợ, xem xét lại hạn mức. Ngoài: các sản phẩm vay khác (tín chấp, thế chấp, vay mua xe, thẻ tín dụng), khách hàng không hưởng lương, khách hàng không phải là khách hàng hiện hữu của ngân hàng.

**Tác nhân và hệ thống.** Khách hàng; ngân hàng lõi (sổ cái tài khoản); hệ thống chấm điểm tín dụng; hệ thống quản lý khoản vay.

**Luồng chính.**

1. Khách hàng đăng ký hạn mức thấu chi.
2. Hệ thống xác thực khách hàng là khách hàng hiện hữu và đang đi làm hưởng lương.
3. Hệ thống tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC.
4. Hệ thống tính hạn mức (tối đa 100 triệu VND) và lãi suất cá nhân hóa.
5. Hệ thống phê duyệt đánh giá theo quy tắc và chuyển phê duyệt theo phân quyền.
6. Hạn mức được kích hoạt.
7. Khách hàng sử dụng khi số dư âm.
8. Hệ thống tính lãi trên số tiền đã sử dụng.
9. Khách hàng trả nợ theo lịch.

**Các trường hợp từ chối / thất bại / biên.** Khách hàng trong danh sách đen → từ chối. Điểm tín dụng quá thấp → từ chối hoặc hạ hạn mức. Khách hàng không hưởng lương → từ chối. Chỉ nâng hạn mức khi có lịch sử thanh toán đúng hạn ổn định. Khách hàng danh sách trắng được ưu tiên xử lý.

**Vì sao quan trọng với mô hình hóa.** Sơ đồ tuần tự phải thể hiện bước chấm điểm tín dụng trước khi phê duyệt hạn mức. Hạn mức thấu chi là một sản phẩm xoay vòng có vòng đời linh hoạt, khác với khoản vay tín chấp có kỳ hạn cố định.

## Tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC

**Nó là gì.** Tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC để đánh giá mức độ tín nhiệm của khách hàng dựa trên dữ liệu lương và lịch sử tín dụng. Điểm số quyết định hạn mức và lãi suất cá nhân hóa cho cả hai sản phẩm tín chấp và thấu chi.

**Ranh giới trong / ngoài.** Trong: tích hợp điểm tín dụng từ Credit Scoring và CIC, xác minh lương, kiểm tra lịch sử tín dụng, đề xuất hạn mức, tính lãi suất. Ngoài: thẩm định tín dụng thủ công, tự phát triển mô hình chấm điểm nội bộ.

**Tác nhân và hệ thống.** Khách hàng; hệ thống Credit Scoring và CIC (nguồn điểm tín dụng); ngân hàng lõi (dữ liệu lương và giao dịch); kho lưu trữ danh sách trắng & danh sách đen.

**Luồng chính.**

1. Khách hàng đăng ký sản phẩm vay.
2. Hệ thống lấy lương và lịch sử tín dụng từ ngân hàng lõi.
3. Hệ thống tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC.
4. Hệ thống ánh xạ điểm số sang hạn mức và lãi suất.
5. Kết quả được chuyển sang hệ thống phê duyệt.

**Các trường hợp từ chối / thất bại / biên.** Không đủ lịch sử lương → hạ hạn mức hoặc từ chối. Trùng khớp danh sách đen → từ chối. Trùng khớp danh sách trắng → ưu tiên xử lý. Điểm dưới ngưỡng → từ chối.

**Vì sao quan trọng với mô hình hóa.** Việc tích hợp điểm tín dụng là một dịch vụ dùng chung nằm trên luồng đăng ký cho cả hai sản phẩm. Sơ đồ tuần tự phải thể hiện bước tích hợp điểm tín dụng trước khi phê duyệt hạn mức.

## Lãi suất cá nhân hóa dựa trên chấm điểm tín dụng

**Nó là gì.** Lãi suất không cố định mà được cá nhân hóa theo điểm tín dụng của từng khách hàng. Điểm càng cao → lãi suất càng thấp; điểm càng thấp → lãi suất càng cao.

**Ranh giới trong / ngoài.** Trong: tính lãi suất từ điểm tín dụng, hiển thị lãi suất cho khách hàng, áp dụng lãi suất trên khoản vay/hạn mức. Ngoài: lãi suất cố định, lãi suất khuyến mại, thương lượng lãi suất.

**Tác nhân và hệ thống.** Hệ thống chấm điểm tín dụng (đầu vào); hệ thống định giá (tính toán); hệ thống quản lý khoản vay (áp dụng).

**Luồng chính.** Điểm tín dụng được tính → hệ thống định giá ánh xạ điểm số sang lãi suất → lãi suất được áp dụng cho khoản vay/hạn mức → khách hàng nhìn thấy lãi suất trước khi đồng ý.

**Các trường hợp từ chối / thất bại / biên.** Điểm số thay đổi khi xem xét lại → lãi suất có thể thay đổi cho các lần vay mới. Lãi suất cố định tại thời điểm phê duyệt, không phải theo từng lần sử dụng.

**Vì sao quan trọng với mô hình hóa.** Định giá được suy ra từ chấm điểm, không phải một đầu vào riêng. Sơ đồ tuần tự phải thể hiện lãi suất được tính trong luồng phê duyệt.

## Quản lý danh sách trắng & danh sách đen

**Nó là gì.** Một cơ chế phòng chống gian lận. Danh sách trắng chứa các khách hàng đáng tin cậy được ưu tiên xử lý; danh sách đen chứa các khách hàng gian lận hoặc rủi ro cao bị từ chối. Đây là kiểm soát giảm thiểu rủi ro.

**Ranh giới trong / ngoài.** Trong: thêm/sửa/xóa danh sách trắng và danh sách đen, kiểm tra khi đăng ký, ưu tiên xử lý cho danh sách trắng, từ chối cho danh sách đen. Ngoài: quản lý vụ việc gian lận, phát hiện gian lận bằng ML, cơ sở dữ liệu gian lận bên ngoài.

**Tác nhân và hệ thống.** Nhân viên vận hành/rủi ro (quản lý danh sách); luồng đăng ký (kiểm tra danh sách); kho lưu trữ danh sách trắng & danh sách đen.

**Luồng chính.** Khách hàng đăng ký → hệ thống kiểm tra danh sách trắng và danh sách đen → trùng danh sách đen → từ chối; trùng danh sách trắng → ưu tiên xử lý; không trùng → xử lý bình thường.

**Các trường hợp từ chối / thất bại / biên.** Trùng danh sách đen luôn từ chối, bất kể điểm tín dụng. Danh sách trắng không bỏ qua bước chấm điểm tín dụng mà chỉ được ưu tiên. Chỉ nhân viên có thẩm quyền mới được quản lý danh sách.

**Vì sao quan trọng với mô hình hóa.** Kiểm tra danh sách là một cổng chặn ở đầu luồng đăng ký, trước bước chấm điểm tín dụng. Sơ đồ tuần tự phải thể hiện bước kiểm tra này.

## Quản lý khoản vay: lịch trả nợ, nhắc nợ, xử lý trả nợ

**Nó là gì.** Quản lý khoản vay/hạn mức sau khi kích hoạt: tạo lịch trả nợ, gửi nhắc nợ, và xử lý trả nợ cho cả hai sản phẩm tín chấp và thấu chi.

**Ranh giới trong / ngoài.** Trong: tạo lịch trả nợ, gửi thông báo nhắc nợ, xử lý trả nợ, lịch sử thanh toán. Ngoài: tích hợp công ty đòi nợ, thu hồi nợ pháp lý, cơ cấu lại khoản vay.

**Tác nhân và hệ thống.** Khách hàng; hệ thống quản lý khoản vay; dịch vụ thông báo (SMS/push); ngân hàng lõi (hạch toán).

**Luồng chính.**

1. Khoản vay/hạn mức được kích hoạt.
2. Hệ thống tạo lịch trả nợ.
3. Hệ thống gửi nhắc nợ trước ngày đến hạn.
4. Khách hàng thực hiện thanh toán.
5. Hệ thống xử lý và hạch toán khoản thanh toán.
6. Hệ thống cập nhật lịch và lịch sử.

**Các trường hợp từ chối / thất bại / biên.** Trễ hạn → nhắc nợ tăng cường. Xử lý thanh toán thất bại → thử lại có tính chất đảm bảo chỉ xử lý một lần (idempotency). Trả nợ trước hạn → không phạt (theo yêu cầu).

**Vì sao quan trọng với mô hình hóa.** Quản lý khoản vay là một dịch vụ có trạng thái dùng chung với các khả năng con là lịch trả nợ, nhắc nợ và xử lý trả nợ. Sơ đồ tuần tự phải thể hiện bước thông báo và bước hạch toán.

## Hệ thống phê duyệt: quản lý theo quy tắc, phê duyệt theo phân quyền

**Nó là gì.** Hệ thống phê duyệt gồm hai phần. Quản lý theo quy tắc tự động đánh giá hồ sơ dựa trên các quy tắc nghiệp vụ. Phê duyệt theo phân quyền chuyển các hồ sơ vượt qua quy tắc đến người phê duyệt có thẩm quyền dựa trên phân quyền của họ.

**Ranh giới trong / ngoài.** Trong: định nghĩa và đánh giá quy tắc nghiệp vụ, định tuyến phê duyệt, ủy quyền dựa trên phân quyền, thao tác phê duyệt/từ chối. Ngoài: thẩm định thủ công, quy trình phê duyệt bên ngoài.

**Tác nhân và hệ thống.** Khách hàng (người nộp hồ sơ); hệ thống quy tắc (đánh giá); quy trình phê duyệt (định tuyến); người phê duyệt (nhân viên ngân hàng có phân quyền).

**Luồng chính.**

1. Hồ sơ vượt qua bước chấm điểm tín dụng.
2. Hệ thống quy tắc đánh giá theo các quy tắc nghiệp vụ.
3. Quy tắc thông qua → chuyển sang phê duyệt theo phân quyền.
4. Người phê duyệt có thẩm quyền phê duyệt/từ chối.
5. Kết quả được ghi nhận và khoản vay/hạn mức được kích hoạt hoặc bị từ chối.

**Các trường hợp từ chối / thất bại / biên.** Quy tắc không thông qua → tự động từ chối. Quy tắc thông qua → cần phê duyệt thủ công. Người phê duyệt thiếu phân quyền → không thể phê duyệt. Kiểm soát kép cho hạn mức cao.

**Vì sao quan trọng với mô hình hóa.** Hệ thống phê duyệt là một quy trình gồm hai giai đoạn: quy tắc tự động rồi đến phê duyệt thủ công. Sơ đồ tuần tự phải thể hiện cả hai giai đoạn và bước kiểm tra phân quyền.

## Đề xuất nâng hạn mức tự động

**Nó là gì.** Dựa trên lịch sử thanh toán đúng hạn ổn định, hệ thống tự động đề xuất nâng hạn mức cho khách hàng.

**Ranh giới trong / ngoài.** Trong: phân tích lịch sử thanh toán, tạo đề xuất, hiển thị đề xuất cho khách hàng. Ngoài: tự động nâng hạn mức mà không cần sự đồng ý của khách hàng, logic hạ hạn mức.

**Tác nhân và hệ thống.** Hệ thống quản lý khoản vay (lịch sử); hệ thống đề xuất; khách hàng (người nhận).

**Luồng chính.** Khách hàng thanh toán đúng hạn ổn định → hệ thống tạo đề xuất nâng hạn mức → khách hàng nhìn thấy ưu đãi → khách hàng chấp nhận → hạn mức mới được áp dụng.

**Các trường hợp từ chối / thất bại / biên.** Trễ hạn → không có đề xuất. Đề xuất là một lời mời, không tự động. Khách hàng có thể từ chối.

**Vì sao quan trọng với mô hình hóa.** Đây là khả năng đọc/phân tích dựa trên lịch sử thanh toán, không phải một dịch vụ mới. Sơ đồ tuần tự nên thể hiện đây là một truy vấn trên lịch sử.

# Ngoài phạm vi (Out of scope):
- Các sản phẩm vay khác (thế chấp, vay mua xe, thẻ tín dụng)
- Khách hàng không hưởng lương
- Khách hàng không phải là khách hàng hiện hữu của ngân hàng
- Quản lý tài khoản người dùng, đăng ký, đăng nhập, KYC
- Hợp đồng điện tử
- Cổng thanh toán bên ngoài (ví điện tử, thanh toán bên thứ ba)
- Hỗ trợ đa ngôn ngữ

Mỗi mục dưới đây bị loại khỏi prototype này. Không thêm các mục này vào sơ đồ ngữ cảnh, tuần tự hoặc C4 trừ khi phạm vi được mở rộng một cách tường minh.

## Các sản phẩm vay khác (thế chấp, vay mua xe, thẻ tín dụng)

**Nó là gì.** Các sản phẩm cho vay khác như vay thế chấp, vay mua xe, thẻ tín dụng.

**Vì sao loại trừ.** Prototype này chỉ tập trung vào hai sản phẩm tín chấp và thấu chi. Các sản phẩm khác có hồ sơ rủi ro, tài sản đảm bảo và vòng đời khác nhau.

**Cạm bẫy mô hình hóa.** Không vẽ các sản phẩm vay khác trong cùng bối cảnh. Tín chấp và thấu chi là hai sản phẩm duy nhất trong prototype này.

## Khách hàng không hưởng lương

**Nó là gì.** Khách hàng không có thu nhập lương, chẳng hạn như tự kinh doanh, chủ doanh nghiệp, hưu trí hoặc thất nghiệp.

**Vì sao loại trừ.** Sản phẩm hướng đến người đi làm hưởng lương từ 22–35 tuổi. Lương là nguồn xác minh thu nhập và trả nợ chính.

**Cạm bẫy mô hình hóa.** Không thêm luồng xác minh thu nhập phi lương. Prototype giả định chỉ có thu nhập từ lương.

## Khách hàng không phải là khách hàng hiện hữu của ngân hàng

**Nó là gì.** Khách hàng chưa có tài khoản tại ngân hàng.

**Vì sao loại trừ.** Prototype giả định khách hàng đã là khách hàng hiện hữu với dữ liệu lương và giao dịch sẵn có trong ngân hàng lõi. Việc thu hút khách hàng mới nằm ngoài phạm vi.

**Cạm bẫy mô hình hóa.** Không thêm luồng đăng ký, KYC hoặc mở tài khoản. Khách hàng đã tồn tại trong ngân hàng.

## Quản lý tài khoản người dùng, đăng ký, đăng nhập, KYC

**Nó là gì.** Các tính năng tài khoản hướng tới khách hàng: đăng ký, đăng nhập/đăng xuất, xác minh KYC, quản lý hồ sơ, đặt lại mật khẩu.

**Vì sao loại trừ.** Khách hàng là khách hàng hiện hữu của ngân hàng với thông tin đăng nhập đã được ngân hàng quản lý. Prototype bắt đầu sau bước xác thực.

**Cạm bẫy mô hình hóa.** Không thêm tác nhân xác thực hoặc KYC vào sơ đồ tuần tự. Khách hàng đã được xác định danh tính.

## Hợp đồng điện tử

**Nó là gì.** Ký điện tử thỏa thuận vay.

**Vì sao loại trừ.** Prototype không bao gồm chữ ký điện tử hoặc quản lý hợp đồng. Việc kích hoạt khoản vay/hạn mức được giả định nằm trong bước phê duyệt.

**Cạm bẫy mô hình hóa.** Không thêm bước ký hợp đồng vào chuỗi phê duyệt.

## Cổng thanh toán bên ngoài (ví điện tử, thanh toán bên thứ ba)

**Nó là gì.** Tích hợp với các nhà cung cấp thanh toán bên ngoài như ví điện tử hoặc cổng thanh toán bên thứ ba.

**Vì sao loại trừ.** Việc trả nợ được xử lý qua chính tài khoản ngân hàng nội bộ. Không cần tích hợp thanh toán bên ngoài.

**Cạm bẫy mô hình hóa.** Không thêm nhà cung cấp thanh toán bên ngoài vào chuỗi trả nợ. Việc trả nợ là nội bộ.

## Hỗ trợ đa ngôn ngữ

**Nó là gì.** Hỗ trợ nhiều ngôn ngữ trong giao diện người dùng.

**Vì sao loại trừ.** Prototype chỉ hỗ trợ tiếng Việt.

**Cạm bẫy mô hình hóa.** Không thêm thành phần quốc tế hóa (i18n) vào kiến trúc.

# Hàm ý kiến trúc (Architecture implications):
- Tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC nằm trên luồng đăng ký
- Kiểm tra danh sách trắng & danh sách đen là một cổng chặn trước bước chấm điểm tín dụng
- Phê duyệt là quy trình hai giai đoạn: theo quy tắc rồi theo phân quyền
- Quản lý khoản vay là một dịch vụ có trạng thái với các khả năng con là lịch trả nợ, nhắc nợ và xử lý trả nợ
- Nâng hạn mức là một đề xuất được suy ra từ lịch sử thanh toán

## Tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC

**Nó là gì.** Hệ thống tích hợp điểm tín dụng từ các hệ thống Credit Scoring và CIC trên luồng đăng ký, cho phép đưa ra quyết định hạn mức và lãi suất.

**Ranh giới trong / ngoài.** Trong: tích hợp điểm từ Credit Scoring và CIC, ánh xạ hạn mức và lãi suất. Ngoài: tự phát triển mô hình chấm điểm nội bộ.

**Tác nhân và hệ thống.** Luồng đăng ký (người gọi); hệ thống Credit Scoring và CIC (nguồn điểm); ngân hàng lõi (nguồn dữ liệu).

**Luồng chính.** Đăng ký → lấy dữ liệu lương/tín dụng → tích hợp điểm từ Credit Scoring và CIC → ánh xạ hạn mức/lãi suất → trả về.

**Các trường hợp từ chối / thất bại / biên.** Hệ thống Credit Scoring/CIC ngừng hoạt động → không thể tiếp tục hồ sơ (đóng cửa an toàn). Không đủ dữ liệu → điểm thấp hơn.

**Vì sao quan trọng với mô hình hóa.** Sơ đồ tuần tự phải thể hiện cuộc gọi tích hợp điểm tín dụng đồng bộ trên luồng đăng ký, trước bước phê duyệt.

## Kiểm tra danh sách trắng & danh sách đen là một cổng chặn

**Nó là gì.** Một kiểm tra duy nhất ở đầu luồng đăng ký, từ chối khách hàng trong danh sách đen và ưu tiên khách hàng trong danh sách trắng.

**Ranh giới trong / ngoài.** Trong: tra cứu danh sách, từ chối khi trùng danh sách đen, ưu tiên khi trùng danh sách trắng. Ngoài: quản lý vụ việc gian lận, phát hiện gian lận bằng ML.

**Tác nhân và hệ thống.** Luồng đăng ký (người gọi); kho lưu trữ danh sách.

**Luồng chính.** Đăng ký → kiểm tra danh sách → danh sách đen → từ chối; danh sách trắng → ưu tiên; còn lại → bình thường.

**Các trường hợp từ chối / thất bại / biên.** Danh sách đen luôn từ chối. Danh sách trắng không bỏ qua bước chấm điểm.

**Vì sao quan trọng với mô hình hóa.** Thể hiện kiểm tra danh sách là một cổng chặn trước bước chấm điểm, không phải sau.

## Phê duyệt là quy trình hai giai đoạn

**Nó là gì.** Hồ sơ trải qua bước đánh giá theo quy tắc trước, sau đó mới đến bước phê duyệt thủ công theo phân quyền.

**Ranh giới trong / ngoài.** Trong: đánh giá quy tắc, định tuyến, kiểm tra phân quyền, phê duyệt/từ chối. Ngoài: thẩm định thủ công.

**Tác nhân và hệ thống.** Hệ thống quy tắc; quy trình phê duyệt; người phê duyệt.

**Luồng chính.** Quy tắc thông qua → chuyển người phê duyệt → người phê duyệt có phân quyền phê duyệt → kích hoạt.

**Các trường hợp từ chối / thất bại / biên.** Quy tắc không thông qua → tự động từ chối. Không có người phê duyệt có phân quyền → kẹt (cần leo thang).

**Vì sao quan trọng với mô hình hóa.** Thể hiện hai giai đoạn trong sơ đồ tuần tự: quy tắc tự động rồi đến phê duyệt thủ công kèm kiểm tra phân quyền.

## Quản lý khoản vay là một dịch vụ có trạng thái

**Nó là gì.** Sau khi kích hoạt, khoản vay/hạn mức được quản lý qua lịch trả nợ, nhắc nợ và xử lý trả nợ, mỗi bước đều cập nhật trạng thái của khoản vay/hạn mức.

**Ranh giới trong / ngoài.** Trong: tạo lịch, gửi nhắc nợ, hạch toán thanh toán, lịch sử. Ngoài: thu hồi nợ, cơ cấu lại khoản vay.

**Tác nhân và hệ thống.** Khách hàng; quản lý khoản vay; dịch vụ thông báo; ngân hàng lõi.

**Luồng chính.** Kích hoạt → tạo lịch → nhắc nợ → xử lý thanh toán → cập nhật lịch sử.

**Các trường hợp từ chối / thất bại / biên.** Thanh toán thất bại → thử lại có tính chất đảm bảo chỉ xử lý một lần. Trễ hạn → nhắc nợ tăng cường.

**Vì sao quan trọng với mô hình hóa.** Mô hình hóa quản lý khoản vay là một dịch vụ có trạng thái với các chuyển trạng thái rõ ràng, không phải các thao tác không trạng thái.

## Nâng hạn mức là một đề xuất được suy ra từ lịch sử thanh toán

**Nó là gì.** Một khả năng đọc/phân tích xem xét lịch sử thanh toán và tạo ra các ưu đãi nâng hạn mức cho khách hàng đủ điều kiện.

**Ranh giới trong / ngoài.** Trong: phân tích lịch sử, tạo đề xuất, hiển thị ưu đãi. Ngoài: thay đổi hạn mức tự động.

**Tác nhân và hệ thống.** Quản lý khoản vay (lịch sử); hệ thống đề xuất; khách hàng.

**Luồng chính.** Thanh toán ổn định → đề xuất → khách hàng chấp nhận → cập nhật hạn mức.

**Các trường hợp từ chối / thất bại / biên.** Trễ hạn → không có đề xuất. Ưu đãi là tùy chọn.

**Vì sao quan trọng với mô hình hóa.** Đây là một truy vấn trên lịch sử, không phải một dịch vụ mới. Thể hiện đây là đường đọc.