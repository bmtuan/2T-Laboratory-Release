# Changelog

## v0.9.9 — 2026-12-31

**Thêm tác vụ Đổi SEO: thay từ khóa trong tiêu đề và mô tả của nhiều video cùng lúc.**

- Quét video của các kênh hoặc dán ID / link video, nhập từ khóa cần tìm và từ khóa thay thế, xem trước tiêu đề mới rồi chạy. Tác vụ nằm ở menu bên trái, dưới Chèn quảng cáo.
- Có thể chỉ đổi tiêu đề, chỉ đổi mô tả, và chọn thay chỗ đầu tiên hoặc mọi chỗ xuất hiện.
- Video không có từ khóa được giữ nguyên. Tiêu đề mới dài quá 100 ký tự thì app báo lỗi và không gửi lên YouTube.
- Lên lịch: tiêu đề do AI viết giờ ghi năm 2027.

## v0.9.8 — 2026-12-30

- Release v0.9.8
- fix: Muse báo lỗi 401 hoặc không kết nối được khi tạo thumbnail
  - Phiên Muse cũ bị từ chối (401/403): tự làm mới phiên rồi thử lại, chỉ
    báo nạp lại cookie khi vẫn bị từ chối.
  - Mạng chập chờn: thử kết nối lại thêm 2 lần trước khi báo lỗi.
  - Kiểm tra tài khoản: giữ cookie vừa được làm mới kể cả khi kiểm tra lỗi.

## v0.9.7 — 2026-12-30

**Sửa lỗi thumbnail của video này bị gắn nhầm sang video khác.**

- Tạo thumbnail bằng ChatGPT: app không còn gửi nhầm nội dung của video trước khi lần tạo trước bị lỗi giữa chừng.
- Tạo thumbnail bằng Muse: app không còn lấy nhầm ảnh về muộn của video khác. Khi không chắc ảnh thuộc video nào, app thử lại bằng tài khoản hoặc nguồn khác, nên đôi lúc có thể lâu hơn.
- Video đã lên lịch với thumbnail sai không tự đổi lại, bạn cần kiểm tra và thay thumbnail cho các video đó.

## v0.9.6 — 2026-12-28

**Tạo ảnh thumbnail bằng Muse, và dùng nhiều loại tài khoản AI cùng lúc để chạy nhanh hơn.**

- Thêm Muse làm nguồn tạo ảnh thumbnail, bên cạnh Flow · Veo và ChatGPT. Bạn nhập tài khoản Muse ở trang Tài khoản AI, app tự chọn tài khoản còn dùng được và cho tài khoản hết lượt nghỉ.
- Khi lên lịch, có thể chọn nhiều nguồn tạo ảnh cùng lúc. App chia ảnh cho các nguồn và tự chuyển sang nguồn khác nếu một nguồn bị lỗi.
- Muse chạy tối đa 10 tài khoản cùng lúc, bạn có thể chỉnh số này từ 1 đến 50.
- Trang Tài khoản AI chia thành từng tab cho mỗi loại tài khoản. Prompt thumbnail giờ là một trang riêng, nằm ở tab đầu tiên.
- Có nút xóa tất cả tài khoản Muse.

## v0.9.5 — 2026-12-25

**Sửa lỗi không làm mới được kênh, Chrome mở lên báo "bạn không có quyền xem trang này".**

- Khi mã xác minh của kênh hết hạn, app mở Chrome để lấy mã mới nhưng Chrome lại vào nhầm kênh khác cùng tài khoản nên YouTube Studio từ chối. Bản này luôn chuyển sang đúng kênh trước khi lấy mã.
- Các kênh đang bị lỗi này sẽ tự chạy lại được sau khi cập nhật, không cần đăng nhập lại.
- Nếu kênh đã bị xóa hoặc không còn thuộc tài khoản đã lưu, app báo rõ lý do ngay thay vì báo hết thời gian chờ.
- Kênh báo "hết phiên đăng nhập" vẫn cần đăng nhập lại như trước.

## v0.9.4 — 2026-12-23

**Sửa lỗi Licensify Hub báo "Lỗi đọc số" cho mọi kênh.**

- Từ ngày 21/12, YouTube Studio thay đổi cách cung cấp số liệu nên app không còn đọc được lượt xem, doanh thu, sub và giờ xem của kênh. Bản này đọc số liệu theo cách mới của Studio.
- Sau khi cập nhật, app tự gửi lại 35 ngày gần nhất nên những ngày bị thiếu từ 21/12 sẽ được bù đủ trên Hub.
- Số liệu theo tháng của kênh gửi lên Licensify cũng hoạt động lại.
- Kênh báo "hết phiên đăng nhập" vẫn cần đăng nhập lại như trước.

## v0.9.3 — 2026-12-22

**Sửa lỗi tạo thumbnail báo "Executable doesn't exist … playwright install".**

- App giờ mở đúng Google Chrome đã cài trên máy; nếu không mở được thì hiện đúng nguyên nhân thay vì thông báo "playwright install" khó hiểu.
- Tự đóng cửa sổ Chrome ẩn còn sót của tài khoản ChatGPT (do app bị tắt giữa chừng) trước khi tạo ảnh — trước đây trường hợp này làm tạo ảnh thất bại.
- Máy chưa cài Google Chrome sẽ được báo rõ để cài.

## v0.9.2 — 2026-12-22

- **Sửa lỗi tạo thumbnail bằng ChatGPT thất bại khi ChatGPT hiện màn "Verify you are human":** sau vài ngày, Cloudflare yêu cầu xác minh lại và app không tự qua được, nên tạo ảnh báo lỗi chờ quá 60 giây dù tài khoản vẫn đăng nhập. Bản này tự xin lại quyền truy cập (khoảng 15 giây, chạy ẩn) rồi tạo ảnh tiếp, không cần đăng nhập lại.
- Nếu vẫn không qua được, app báo rõ "ChatGPT đang yêu cầu xác minh (Cloudflare)" để bạn thêm lại tài khoản.

## v0.9.1 — 2026-12-19

- **Sửa lỗi cookie kênh hết hạn sau khoảng 2 giờ:** từ 18/12 Google gắn phiên đăng nhập với trình duyệt đã đăng nhập, nên cookie app lấy về chết khoảng 2 giờ sau khi quét. Bản này đăng nhập theo cách không bị gắn, cookie dùng được lâu như trước. Các kênh quét trong ngày 18/12 bằng bản cũ cần **quét lại một lần**.
- **Sửa lỗi một số kênh báo hết hạn dù tài khoản vẫn đăng nhập:** các kênh cùng một tài khoản giờ luôn dùng chung bộ cookie mới nhất. Trước đây làm mới một kênh có thể khiến các kênh còn lại của tài khoản đó báo "Cookie kênh đã hết hạn"; những kênh như vậy tự dùng lại được sau khi cập nhật, không cần đăng nhập lại.
- Nếu Google vẫn gắn phiên với trình duyệt, app giữ Chrome chạy ẩn để gia hạn cookie trong lúc app đang mở.

## v0.9.0 — 2026-12-18

- **Flow render (mới):** flow chỉ gồm hai bước **Ghép nhạc** và **Upload**. Nhạc được ghép liên tục vào footage rồi upload lên kênh, xong là dừng: không chờ YouTube xử lý, không xoá hay chỉnh gì thêm. Video nằm trên kênh ở dạng bản nháp riêng tư, tiêu đề là tên file nhạc.
- **Flow render:** dùng chung một folder output cho mọi kênh; có tuỳ chọn nhạc ngẫu nhiên, chỉ ghép nhạc không upload, và xoá file output sau khi upload xong. Chạy lại sẽ bỏ qua video đã upload, video lỗi upload thì chạy tiếp từ bước Upload mà không render lại.

## v0.8.69 — 2026-12-18

- **Studio › Kênh:** thêm cột **Audio** cho biết kênh có tính năng nhiều bản âm thanh (multi-track audio) hay không: tích xanh là có, x đỏ là không. Bấm **Check Audio** để kiểm tra (không mở Chrome), bấm tiêu đề cột để sắp xếp, rê chuột vào biểu tượng để xem chi tiết.
- **Studio › Kênh:** cột Cookie chỉ còn hiện Còn hạn / Hết hạn, cột Gmail chỉ còn hiện địa chỉ; ngày hết hạn, email khôi phục và lần quét cuối xem bằng cách rê chuột. Cột tên kênh gọn lại, cột Nhóm không còn cắt chữ "Chưa phân nhóm".
- **Studio › Tài khoản:** thêm ô tìm kiếm theo gmail, tên, email khôi phục hoặc tên kênh của tài khoản.

## v0.8.68 — 2026-12-17

- **Sidebar:** tốc độ mạng giờ hiện theo Mbps (cùng đơn vị với speedtest.net) thay cho MB/s. Tải xuống (↓) màu xanh lá, tải lên (↑) màu xanh dương cho dễ phân biệt.

## v0.8.67 — 2026-12-17

- **Sidebar:** hiển thị thêm tốc độ tải xuống (↓) và tải lên (↑) của máy, cập nhật mỗi 2 giây. Đây là tốc độ mạng của cả máy, không riêng 2T Lab.

## v0.8.66 — 2026-12-17

- **Quét kênh:** khi Google đòi xác minh bảo mật sau đăng nhập, app chờ trang xác minh xử lý xong rồi tự thử lại thêm một lần. Nếu Google vẫn đòi, app chờ bạn hoàn tất xác minh trên cửa sổ Chrome (tối đa 5 phút) rồi tự quét tiếp các kênh còn lại.
- **Quét kênh:** tài khoản còn kênh chưa qua xác minh giờ hiện "Quét lỗi" kèm lý do và hướng dẫn quét lại, không còn báo xong với chỉ 1 kênh. Các kênh đã lấy được vẫn được lưu.

## v0.8.65 — 2026-12-16

- **Thumbnail Lên lịch:** ID video YouTube gốc giờ được đọc từ tên file gốc mà Studio lưu, nên vẫn vẽ lại đúng thumbnail video gốc kể cả khi tiêu đề đã bị đổi ở lần chạy trước. Chỉ khi tên file không có ID mới xét tiêu đề, rồi mới tới ảnh Google.

## v0.8.64 — 2026-12-16

- **Thumbnail khi lên lịch:** ở chế độ "Giống ảnh Google", nếu tên file gốc kết thúc bằng ID video YouTube gốc trong ngoặc vuông (ví dụ `… [vi] [z8J9fjKIGEM]`), app lấy thumbnail của video đó làm ảnh tham chiếu để vẽ lại. Không có ID hoặc không tải được thumbnail thì vẫn dùng ảnh Google như trước.

## v0.8.63 — 2026-12-11

- **Chọn kênh:** bỏ hàng ô tích theo nhóm thêm ở bản 0.8.62; bộ chọn kênh trở lại như trước.
- **AI viết tiêu đề / phản hồi bình luận:** khi model AI dùng hết giới hạn token, app báo rõ nguyên nhân thay cho lỗi "Phản hồi AI không đúng định dạng: Expecting value".
- **AI với model mới:** sửa lỗi "AI HTTP 400" khi app gọi lại AI ở mức suy luận thấp nhất với model GPT‑6.

## v0.8.62 — 2026-12-11

- **Chọn kênh theo nhóm:** bộ chọn kênh (Phản hồi bình luận, Add âm, Set ads, Flow…) có thêm hàng ô tích theo nhóm. Tích vào nhóm nào là chọn luôn toàn bộ kênh của nhóm đó, tích được nhiều nhóm liên tiếp.
- **Khởi động cùng Windows:** Cài đặt có mục mới "Tự mở 2T Lab khi đăng nhập Windows" (mặc định tắt). Bật lên để sau khi máy khởi động lại, app tự mở và các lịch Auto add âm chạy tiếp.

## v0.8.61 — 2026-12-11

- **Tạo ảnh Flow:** sửa lỗi không tạo được ảnh/thumbnail bằng Google Flow ("app không gửi RPC") sau khi Flow đổi cách sinh ảnh. Bản cũ còn làm tốn quota vì Flow tự sinh ảnh rác ở mỗi lần thử, nên cập nhật sớm.
- **Tài khoản Flow:** đọc đúng loại tài khoản (Ultra / Pro / Normal) sau khi Flow bỏ nhãn cạnh avatar. "Làm mới phiên" giờ cập nhật luôn loại tài khoản khi gói thay đổi.

## v0.8.59 — 2026-12-11

- **Thumbnail Flow:** cập nhật theo các model ảnh mới của Google Flow. Mặc định dùng Nano Banana 3 (ảnh 2K), hết quota thì tự chuyển sang Nano Banana 2.1 rồi Nano Banana 2 Lite. Không còn phụ thuộc Nano Banana Pro, model Flow sẽ gỡ ngày 22/12.

## v0.8.58 — 2026-12-11

- **License:** bật fake IP / VPN không còn làm mất license hay báo vượt số máy nữa. Lần đầu mở bản này nên tắt fake IP để app chuyển máy đã kích hoạt sang cách nhận diện mới.
- **AI:** sửa lỗi "device_fingerprint must be longer than or equal to 8 characters" khi tạo tiêu đề lúc đang bật fake IP.
- **Auto add âm:** lịch có ngôn ngữ riêng chỉ add đúng các ngôn ngữ của lịch. Track lỗi của ngôn ngữ khác vẫn được xoá nhưng không add lại.

## v0.8.57 — 2026-12-10

- **Auto add âm:** lịch có thể chạy vào giờ cố định mỗi ngày (một hoặc nhiều mốc, ví dụ 08:00 và 20:30) thay vì theo chu kỳ N giờ. App tắt lúc đến giờ thì chạy bù một lần khi mở lại.
- **Auto add âm:** khi bật "Add cả ngôn ngữ còn thiếu", mỗi lịch có thể dùng ngôn ngữ riêng cho mọi kênh của lịch thay vì ngôn ngữ đã cài cho từng kênh. Chỉ áp dụng cho lịch đó, ngôn ngữ của kênh giữ nguyên.

## v0.8.56 — 2026-12-08

- **Auto add âm:** quét đủ video đang có bản âm lỗi. "Số video mỗi kênh" giờ là số video có bản lỗi được lấy về, tool quét tiếp các trang sau của kênh thay vì chỉ lọc trong N video đầu tiên.
- **Auto add âm:** thêm tuỳ chọn "Add cả ngôn ngữ còn thiếu của kênh": ngoài các bản lỗi, video chưa từng có bản lồng tiếng của ngôn ngữ đã cài cho kênh cũng được lấy về và add ngôn ngữ đó.
- **Add âm / Auto add âm:** bản âm lỗi vì video đã có bản lồng tiếng từ trước (TRACK_ALREADY_EXISTS) không còn bị coi là YouTube chặn: được xoá và add lại như mọi bản lỗi khác.

## v0.8.55 — 2026-12-07

- **Add âm / Auto add âm:** thứ tự add giờ chọn một trong các cách: không ưu tiên, ưu tiên video public gần nhất, ưu tiên video ít bản thành công nhất, ưu tiên video có views 48h cao nhất (số liệu 48 giờ lấy từ YouTube Studio). Lịch và cấu hình cũ đang bật "ưu tiên video public gần nhất" hoặc "ít bản thành công nhất" được giữ nguyên.
- **Add âm:** không còn treo khi upload file đứng (báo lỗi sau 60 giây thay vì 10 phút); bản âm bị YouTube từ chối ngay sau khi add được tính là lỗi kèm lý do; ngôn ngữ đang xử lý hoặc bị YouTube chặn vì đã tồn tại thì không upload lại.
- **Add âm:** lỗi không kèm thông báo giờ hiện tên lỗi thay vì để trống.

## v0.8.54 — 2026-12-05

- **Lên lịch:** danh sách kênh được phân trang (24 / 48 / 96 kênh mỗi trang), chọn nhanh cả trang hoặc tất cả kênh đang lọc.
- **Lên lịch:** mỗi kênh có nút xem lịch, hiện số video công khai, đã lên lịch, nháp, riêng tư, không công khai và danh sách video đã lên lịch theo từng ngày.
- **Studio:** bảng Kênh và bảng Tài khoản được phân trang (50 / 100 / 200 dòng mỗi trang); ô chọn ở đầu bảng chọn các dòng của trang đang xem, muốn chọn hết thì bấm "Chọn cả…" trên thanh đã chọn.

## v0.8.53 — 2026-12-04

- **Chèn quảng cáo:** "Vạch đầu cuối" giờ đặt vạch ở đầu video và ở đúng cuối video như khi làm tay trong YouTube Studio; thêm ô Số vạch đầu / Số vạch cuối (mặc định 1, nhiều vạch thì cách nhau 1 mili giây).
- **Add âm:** đọc cả file nhạc nằm trong các folder con của folder nhạc.

## v0.8.52 — 2026-12-04

- **Thumbnail AI:** tạo được thumbnail bằng ChatGPT bên cạnh Flow — chọn ở "Thumbnail bằng AI" trong Lên lịch. Tab mới Studio → Tài khoản AI gộp tài khoản Flow và ChatGPT vào một trang (thêm nhiều tài khoản ChatGPT bằng cách đăng nhập trong Chrome, app xoay vòng giữa các tài khoản), và cho sửa prompt tạo thumbnail dùng chung cho cả hai; không sửa thì dùng prompt gốc.

## v0.8.51 — 2026-12-04

- **Auto add âm:** thêm tuỳ chọn "Xoá bản mô tả nếu có" trong Nâng cao. Khi bật, video được xoá + add lại sẽ bị xoá mọi bản mô tả (kể cả bản đang tốt) và không add lại bản mô tả nào. Tuỳ chọn lưu riêng theo từng lịch.

## v0.8.50 — 2026-12-02

- **Báo cáo kênh:** số liệu kênh được gửi lên Licensify Hub ngay sau khi quét hoặc xóa kênh (khoảng 2 phút sau), không phải chờ 6 giờ nữa. Nếu gửi không thành công (chưa có kênh, KEY chưa được nhập, mất mạng) thì app tự thử lại sau 30 phút.

## v0.8.49 — 2026-12-02

- **Báo cáo kênh:** app tự gửi số liệu theo ngày của từng kênh (lượt xem, giờ xem, doanh thu) lên Licensify Hub, chạy nền cùng chu kỳ thống kê kênh (6 giờ). Lần đầu lấy bù khoảng 2 năm, sau đó cập nhật 35 ngày gần nhất. Chỉ gửi con số và trạng thái kênh, không gửi cookie, không mở trình duyệt.

## v0.8.48 — 2026-11-26

- **Quét kênh:** gặp kênh đã bị xóa (Studio chuyển sang trang kháng nghị `channel-appeal`) thì bỏ qua và quét tiếp các kênh còn lại, không dừng giữa chừng nữa. Ở trang chọn kênh sau đăng nhập, kênh bị xóa cũng được bỏ qua để chọn kênh khác; log cuối ghi rõ các kênh đã bị xóa.

## v0.8.47 — 2026-11-23

- **Flow add âm / Flow xóa back:** bấm vào job "Đang chạy" hoặc "Đang chờ" trên thanh hàng đợi giờ mở đúng job đó: khung phải hiện danh sách video và log của job, khung trái hiện cấu hình job đó đã chạy (chỉ xem). Bấm "Quay lại cấu hình" để về form cấu hình của bạn.

## v0.8.46 — 2026-11-23

- **Quét kênh:** khi đã đăng nhập xong mà Google vẫn bắt xác minh lại mật khẩu cho kênh (thường gặp ở kênh thương hiệu), app tự nhập lại mật khẩu, tự điền 2FA / email khôi phục nếu tài khoản có lưu, rồi lấy lại thông tin kênh. Trước đây kênh quét xong vẫn không chạy được tác vụ. Nếu xác minh không xong trong 3 phút, kênh vẫn được lưu và có thể quét lại sau.

## v0.8.45 — 2026-11-23

- **Add âm / Auto add âm:** chỉnh được ở phần Nâng cao số video xử lý đồng thời mỗi kênh (mặc định 3, tối đa 20) và số âm add cùng lúc mỗi video (mặc định 10, tối đa 30). Mỗi lịch Auto add âm giữ giá trị riêng. Tăng thì nhanh hơn nhưng dễ bị YouTube giới hạn.
- **Danh sách lịch:** bỏ cột "Kết quả lần cuối" làm vỡ bảng khi tên video dài; xem chi tiết lần chạy bằng nút Xem chi tiết.

## v0.8.44 — 2026-11-23

- **Auto add âm chạy theo lịch:** tạo nhiều lịch, mỗi lịch có tên, danh sách kênh, cấu hình (loại video, số video mỗi kênh, tuỳ chọn), chu kỳ và bật/tắt riêng. Tạo và sửa ở tab Cấu hình (ô Lịch → "+ Lịch mới"), có Quét bản lỗi, Lưu cấu hình và Chạy ngay; khung bên phải chỉ hiện các lần chạy của lịch đang xem.
- **Tab Danh sách lịch:** theo dõi mọi lịch, khung tô màu theo trạng thái (xanh dương: đang chạy, xanh lá: chạy dưới 3 giờ trước, vàng: 3–6 giờ, đỏ: hơn 6 giờ), kèm giờ chạy gần nhất, giờ cập nhật cấu hình và kết quả lần cuối.
- **Lưu ý:** bỏ chế độ tự chạy theo kênh chọn tay ở trang Auto add âm cũ. Nếu trước đây bạn dùng chế độ này, hãy tạo một lịch mới với các kênh đó.
- **Auto add âm quét mọi folder nhạc kênh từng dùng** khi Add âm / Flow add âm, nên video upload trước đó vẫn tìm được nhạc ở folder cũ. Có thể thêm hoặc bỏ folder cho từng kênh ở tab Cấu hình.
- **Cảnh báo khi đóng app** nếu đang có lịch Auto add âm bật (lịch chỉ chạy khi app đang mở).

## v0.8.43 — 2026-11-21

- **Flow add âm / Flow xóa back** có thêm tuỳ chọn "Xoá file output khi video đã xong hết các bước": file video đã render bị xoá ngay khi video hoàn tất. Video bị lỗi vẫn giữ file để chạy lại không phải render lại. Footage và nhạc gốc không bị xoá.

## v0.8.42 — 2026-11-21

- **Auto add âm** có badge màu trên sidebar: xanh dương khi đang chạy, xanh lá nếu lần add âm gần nhất dưới 3 tiếng, vàng từ 3 đến dưới 6 tiếng, đỏ từ 6 tiếng trở lên.

## v0.8.41 — 2026-11-19

- **Auto add âm** bỏ qua các kênh chưa có folder nhạc và chỉ cảnh báo, các kênh còn lại vẫn chạy bình thường (trước đây cả lượt chạy bị chặn).

## v0.8.40 — 2026-11-19

- **Add âm / Auto add âm**: nút ✕ để bỏ từng kênh khỏi danh sách (Auto add âm sẽ không xử lý kênh đó ở lần tự chạy sau). Folder nhạc và ngôn ngữ của kênh vẫn được giữ.

## v0.8.39 — 2026-11-19

- **Flow add âm / Flow xóa back**: nút ✕ để bỏ từng kênh khỏi danh sách và nút "Bỏ chọn tất cả" (folder đã chọn của kênh vẫn được giữ).
- **Flow xóa back**: hiện số video đã xoá (và số lỗi) cạnh tên mỗi kênh.

## v0.8.38 — 2026-11-19

- **Kết nối backend** ổn định hơn: nếu backend dừng ngoài ý muốn, app tự khởi động lại và kết nối lại, không phải tắt mở app. Không còn bị "Mất kết nối" khi máy đang render và upload nặng.

## v0.8.37 — 2026-11-18

- **Flow xóa back** không còn mất folder nhạc khi chuyển qua lại với Flow add âm (trước đây config của flow này bị lưu đè lên flow kia). Kênh đang trống folder sẽ tự lấy lại folder từ lần chạy gần nhất.

## v0.8.36 — 2026-11-18

- **Lịch sử xóa back** có phân trang: chọn 50/100/200 dòng mỗi trang, chuyển trang bằng số trang hoặc nút trước/sau. Số dòng, "Xoá đang lọc" và số video mỗi ngày giờ tính trên toàn bộ bộ lọc.

## v0.8.35 — 2026-11-17

- **Quét kênh** tự chọn kênh lại ở bảng chọn kênh hiện ngay sau khi đăng nhập (bỏ qua mục "No channel"), không phải bấm tay nữa.

## v0.8.34 — 2026-11-16

- **Quét kênh** nhận ra đúng mục "không có kênh" ở mọi ngôn ngữ giao diện YouTube (tiếng Thái "ไม่มีช่อง", tiếng Nga, ...), không còn bấm nhầm vào tài khoản Google chưa có kênh.

## v0.8.33 — 2026-11-16

- **Báo phiên bản mới**: app tự kiểm tra cập nhật lúc mở và mỗi giờ một lần.
  - Có bản mới thì mục **Cài đặt** ở thanh bên sáng lên: icon đổi màu, có chấm đỏ và nhãn **Mới**.
  - Vào Cài đặt là thấy sẵn ghi chú bản mới và nút **Tải và cài đặt**, không cần bấm kiểm tra.

## v0.8.32 — 2026-11-16

- **Auto add âm** tự chạy "Xoá + add lại" theo chu kỳ cho các kênh đã chọn, mặc định **4 giờ** một lần.
  - Bật / tắt bằng ô **Tự động chạy mỗi N giờ** trên trang; bên cạnh hiện thời điểm lần chạy tới.
  - Số giờ chỉnh trong **Nâng cao** (0.5 – 168 giờ).
  - Chạy cả khi không mở trang, miễn là app đang mở; bấm chạy tay thì chu kỳ tính lại từ lần đó.
  - Bỏ qua lượt khi đang có lần chạy dở hoặc chưa kênh nào có folder nhạc.

## v0.8.31 — 2026-11-16

- **Phản hồi bình luận**: AI trả lời bằng đúng ngôn ngữ của người bình luận; bình luận không rõ ngôn ngữ thì trả lời bằng tiếng Anh.
  - Không rõ ngôn ngữ: chỉ có emoji, ký hiệu, con số, tên riêng, quá ngắn hoặc trộn nhiều ngôn ngữ.

## v0.8.30 — 2026-11-15

- **Thumbnail "Giống ảnh Google"**: chữ trong ảnh (nếu có) giờ bắt buộc cùng ngôn ngữ với tiêu đề video và ảnh tham chiếu.
- Sửa lỗi **quét kênh** làm kênh bị đổi nhóm:
  - Kênh đang ở nhóm nào thì giữ nguyên nhóm đó khi quét / quét lại tài khoản.
  - Nhóm chọn lúc quét chỉ áp cho kênh chưa có nhóm.
  - **Đăng nhập lại** trên một dòng kênh không gán nhóm nữa; kênh mới tìm thấy nằm ở "Chưa phân nhóm".

## v0.8.29 — 2026-11-14

- Sửa lỗi **quét kênh** của tài khoản: ở trang chọn kênh sau khi đăng nhập, đôi khi app bấm nhầm vào mục "Không có kênh" (tài khoản Google chưa có kênh).
  - Giờ chờ danh sách tải xong rồi chọn kênh thật đầu tiên; mục "Không có kênh" / "No channel" không bao giờ bị bấm.
  - Tài khoản có mục đầu là kênh thật thì vẫn quét như cũ.
  - Tài khoản không có kênh nào thì báo lỗi rõ ràng thay vì bấm vào mục đó.

## v0.8.28 — 2026-11-14

- **Chèn quảng cáo**: tick **Vạch đầu cuối** thì không cần nhập mốc cố định nữa.
  - Để trống mốc: video chỉ nhận quảng cáo đầu và cuối, không có quảng cáo giữa video.
  - Video quá ngắn, không mốc nào nằm trong thời lượng: vẫn được chèn quảng cáo đầu / cuối thay vì báo lỗi.
  - Áp dụng cho cả phần chèn quảng cáo của **Lên lịch**.

## v0.8.27 — 2026-11-13

- Sửa lỗi **quét kênh** của tài khoản: khi đăng nhập Studio mở vào kênh gần cuối danh sách, các kênh ở đầu danh sách bị bỏ sót.
  - Giờ luôn chờ danh sách chuyển kênh tải xong, bắt đầu từ kênh đầu tiên rồi đi lần lượt xuống dưới.
  - Quét xong mà vẫn thiếu kênh thì tự quét bổ sung các mục còn thiếu.

## v0.8.26 — 2026-11-13

- Tác vụ mới **Xóa back** (menu Tác vụ): theo dõi kênh và xoá video mới ngay khi YouTube bắt đầu kiểm tra bản quyền, giống trang "Xóa - Back" của Reup Automation.
  - Quét lại toàn bộ video các kênh đã chọn mỗi N giây (mặc định 10), chạy tới khi bấm Dừng.
  - Chỉ xoá video được thấy trước khi kiểm tra bản quyền xong; video đã kiểm tra xong từ trước không bị đụng tới.
  - Giới hạn số video xoá cùng lúc; mỗi video chỉ thử xoá một lần, kênh hết hạn cookie thì ngừng theo dõi.
  - Video đã xoá (kể cả xoá lỗi) lưu ở tab **Lịch sử** của trang, chung với Flow xóa back.

## v0.8.25 — 2026-11-13

- Tác vụ mới **Phản hồi bình luận** (menu Tác vụ): trả lời các bình luận kênh chưa phản hồi trong Studio.
  - Câu trả lời do AI viết (đúng ngôn ngữ của bình luận, có thể thêm ghi chú về kênh) hoặc chọn ngẫu nhiên từ danh sách câu mẫu.
  - Tuỳ chọn thả tim và thích bình luận sau khi trả lời.
  - Giới hạn số bình luận mỗi kênh, nghỉ ngẫu nhiên giữa hai lần trả lời; AI lỗi thì dùng câu dự phòng hoặc bỏ qua bình luận đó.

## v0.8.24 — 2026-11-12

- **Thêm tài khoản Flow: sửa lỗi Google chặn đăng nhập** — Chrome mở như trình duyệt thường nên không còn báo "This browser or app may not be secure". Đăng nhập Google xong, app tự đóng cửa sổ Chrome và lấy email, loại tài khoản (Ultra / Pro / Normal) và cookie.

## v0.8.23 — 2026-11-12

- Release v0.8.23
- feat: stat
- feat: stop hard-coding the AI model, let Licensify pick it
  - Send no "model" to /ai/v1/chat/completions: the admin picks the model on
    Licensify's AI page, so switching models needs no app release.
  - The out-of-tokens warning logs the model actually used, read from the
    X-Licensify-Model response header.
  Requires a Licensify backend that accepts requests without a model (deploy the
  backend first).

## v0.8.22 — 2026-11-10

- **Bỏ tính năng profile Chrome** — không còn nút "Mở", xoá profile hay mục "Trình duyệt tài khoản" trong Cài đặt. App chỉ lưu thông tin đăng nhập Gmail (mật khẩu mã hoá) để "Quét lại" / "Đăng nhập lại" kênh. Thư mục profile cũ của các bản trước được xoá khi khởi động; profile "Profile N" mà bản 0.8.21 đã tạo trong Chrome thì giữ nguyên, bạn tự xoá trong Chrome nếu muốn.
- **Quét kênh giống Reup Automation từng bước** — cùng URL đăng nhập, cùng cờ Chrome, cùng cách duyệt danh sách chuyển kênh (bấm mục kế sau kênh đang active). Mục tiêu là hành vi với Google không khác gì Reup, vốn không bị khoá tài khoản.
- **Duyệt đủ mọi kênh của tài khoản** — thêm lượt quét ngược các kênh nằm phía trên kênh Studio mở vào (cách của Reup bỏ sót), và chờ Studio thực sự chuyển kênh sau mỗi lần bấm nên không ghi nhầm kênh cũ. Log job ghi rõ "Đã quét M kênh từ N mục" để đối chiếu.

## v0.8.21 — 2026-11-09

- **Tài khoản Google ít bị Google khoá hơn** — đưa cách làm việc với Google về mức của TV Automation:
  - Quét tài khoản lần lượt, mỗi lúc chỉ một cửa sổ Chrome, nghỉ ngẫu nhiên 2–5 giây giữa hai tài khoản. Bỏ tuỳ chọn "Quét cùng lúc" và xếp cửa sổ.
  - Không gọi `accounts.google.com/ListAccounts`, không lưu cookie Google cấp tài khoản nữa (cookie đã lưu ở bản cũ được xoá khi nâng cấp). Tên và ảnh tài khoản là của kênh đầu tiên.
  - Không nạp cookie vào profile Chrome. Quét luôn chạy trên Chrome tạm của Selenium, tách hẳn phiên trong profile khỏi cookie Studio app giữ.
  - Sau khi quét app không tự gọi Studio. Số subscriber chỉ lấy khi bấm nút; hộp "Kênh" của tài khoản đọc từ số liệu đã lấy và có nút "Lấy số liệu". Các kiểm tra hàng loạt chạy tối đa 2 kênh cùng lúc.
- **Profile Chrome là profile thật** — nút "Mở" tạo một "Profile N" ngay trong User Data của Chrome đang cài (hiện trong trình chọn profile của Chrome, đặt tên theo email), do chính Chrome tạo, không qua Selenium. Lần mở đầu vào trang đăng nhập Google đã điền sẵn email, có nút sao chép mật khẩu; các lần sau vào Gmail (đổi được ở Cài đặt → Trình duyệt tài khoản). Thư mục profile cũ của bản trước bị xoá một lần khi khởi động, nên cần đăng nhập Gmail lại cho các profile.
- **Xoá tài khoản hàng loạt** — chọn nhiều tài khoản rồi bấm "Xoá" trên thanh chọn; tài khoản đang mở Chrome được giữ lại và báo riêng.
- **"Đăng nhập lại" dùng được với kênh do Reup Automation quét** — thông tin đăng nhập được ghi lên dòng kênh trong channels.db (đúng cột Reup dùng); kênh chỉ có login do Reup ghi vẫn đăng nhập lại được từ 2T Lab. Xoá tài khoản xoá cả login đó, kênh và cookie Studio vẫn giữ.

## v0.8.20 — 2026-11-08

- **Thêm tài khoản: chỉ mở một cửa sổ Chrome mỗi lần** — bỏ tuỳ chọn "Quét cùng lúc" trong hộp thoại Thêm tài khoản Google; các tài khoản được đăng nhập và quét lần lượt. Quét lại ở trang Tài khoản vẫn chọn được số cửa sổ.

## v0.8.19 — 2026-11-06

- **Lên lịch: sửa cột Lồng tiếng bị tràn** — số liệu Lồng tiếng / Mô tả không còn đè lên cột Giờ đăng; hai dòng thống kê thẳng hàng (cũng gọn hơn ở bảng Add âm).

## v0.8.18 — 2026-11-06

- **Lên lịch: tuỳ chọn "có lồng tiếng, không bản nào lỗi"** — chỉ quét video đã có bản lồng tiếng (hoặc mô tả lồng tiếng) và không có bản nào bị YouTube từ chối / xử lý thất bại. Bật cùng "ít nhất n bản lồng tiếng" thì video phải đủ n bản xử lý xong và không có bản lỗi.

## v0.8.17 — 2026-11-05

- **Tác vụ mới: Auto add âm** — quét các kênh đã chọn, chỉ liệt kê video có bản lồng tiếng hoặc bản lồng tiếng mô tả bị lỗi (cột Ghi chú ghi rõ bản nào lỗi). Bấm "Xoá + add lại" để xoá các bản lỗi rồi add lại đúng ngôn ngữ và loại đó bằng nhạc cùng thời lượng trong folder nhạc của kênh; bản còn tốt giữ nguyên. Mặc định quét video Công khai.
- **Xoá bản lồng tiếng xử lý quá lâu** — tuỳ chọn mới ở Add âm và Auto add âm: bản đang xử lý quá 4 giờ được xoá rồi add lại. Số giờ chỉnh trong mục Nâng cao.
- **Cột "Âm hiện có"** — rê chuột để xem mỗi bản đang xử lý đã chờ bao lâu.

## v0.8.16 — 2026-11-05

- **Add âm: phân biệt bản lồng tiếng và bản lồng tiếng mô tả** — cột "Âm hiện có" (Add âm, Lên lịch) hiện riêng hai dòng Lồng tiếng / Mô tả với số bản xong, đang xử lý, lỗi; rê chuột để xem từng ngôn ngữ theo loại. Bấm Quét lại để thấy đúng loại.
- **Add âm: add lại đúng bản bị xoá** — mỗi ngôn ngữ, bản lồng tiếng và bản mô tả được xét riêng: bản lồng tiếng bị xoá / lỗi được add lại mà vẫn giữ bản mô tả, và ngược lại. Trước đây chỉ cần một bản bất kỳ còn tốt là cả ngôn ngữ bị bỏ qua.
- **Add âm: tuỳ chọn "Ưu tiên video public gần nhất"** — video public được xử lý trước, video mới public nhất đi đầu, các loại video khác xếp sau.

## v0.8.15 — 2026-11-04

- **Lên lịch: bố cục mới dễ nhìn hơn** — kênh và tuỳ chọn xếp ở trên (thu gọn được), bảng video dùng toàn bộ chiều rộng với cột Kênh riêng; loại video, quảng cáo và trạng thái hiện dạng chip màu. Đặt giờ hàng loạt chuyển lên ngay trên bảng, thêm lọc bảng theo kênh.
- **Lên lịch: bảng kênh dạng thẻ** — mỗi kênh hiện trạng thái lịch hôm nay (đã có / chưa có, tô vàng kênh chưa có), số video trong bảng, số video đã lên lịch sẵn trên YouTube và lịch xa nhất. Có tìm kênh và lọc theo nhóm.
- **Lên lịch: cột Lồng tiếng thống kê như Add âm** — quét luôn lấy thông tin lồng tiếng, cột hiện số bản đã xử lý xong / đang xử lý / lỗi, rê chuột xem từng ngôn ngữ.

## v0.8.14 — 2026-11-04

- **Lên lịch: đặt giờ hàng loạt theo từng kênh** — khi chọn nhiều kênh, mỗi kênh có dãy lịch riêng: video đầu của từng kênh vào đúng ngày bắt đầu, video kế tiếp của kênh đó cách N ngày. Trước đây các video bị xếp nối đuôi nhau qua mọi kênh, nên kênh sau phải chờ hết lịch của kênh trước.

## v0.8.13 — 2026-11-04

- **Flow add âm: sửa dứt điểm lỗi báo thất bại dù đã add xong** — tìm ra nguyên nhân thật: trình biên dịch của bản cài đặt dịch sai một câu lệnh trong bước add, nên bản 0.8.12 vẫn báo "thất bại cả N ngôn ngữ" dù mọi track đã lên YouTube. Chạy từ mã nguồn thì không gặp nên các bản trước không bắt được. Đã viết lại câu lệnh và kiểm chứng trên bản biên dịch.

## v0.8.12 — 2026-11-04

- **Flow add âm / Add âm: hết báo thất bại dù track đã lên** — theo đúng cách TV Automation xử lý: YouTube nhận đăng ký track là tính xong; lỗi khi đẩy file âm chỉ ghi log, không đánh dấu thất bại và không add lại.
- **Flow: xem trước clip ngay khi chọn folder** — vừa chọn folder footage, khung bên phải hiện bảng clip sẽ xử lý (xen kẽ giữa các kênh như lúc chạy), kèm ghi chú kênh thiếu folder hoặc folder trống. Có nút chuyển qua lại với job gần nhất.
- **Bảng video của job có cột Kênh** riêng thay cho chữ nhỏ dưới tên video.

## v0.8.11 — 2026-11-03

- **Flow add âm: không add lại track đã lên** — khi request add báo lỗi, flow hỏi YouTube trước; track của ngôn ngữ đó đã có thì tính thành công ngay, không add thêm lần nào. Chỉ thử lại khi track thật sự chưa có.

## v0.8.10 — 2026-11-03

- **Flow add âm: hết báo thất bại dù đã add thành công** — khi request add track lỗi sau khi YouTube đã nhận (ví dụ upload file âm bị timeout), flow nay thử lại tối đa 4 lần như tác vụ Add âm; lần thử lại thấy track "đã có" sẽ tính là thành công.
- **Add âm: bỏ video chỉ trong đợt chạy** — bấm thùng rác chỉ loại video khỏi kết quả quét đang xem; bấm **Add âm** từ kết quả đó sẽ bỏ qua chúng. Không còn ghi nhớ sang lần sau: quét lại sẽ liệt kê đủ.

## v0.8.9 — 2026-11-03

- **Add âm: nút thùng rác chỉ bỏ video khỏi danh sách** — sửa lại so với v0.8.8: bấm thùng rác trên một dòng chỉ loại video đó khỏi kết quả quét, **không xoá video trên YouTube**. Video đã loại được ghi nhớ, các lần quét / add sau tự bỏ qua; khối "Đang bỏ qua N video" có nút **Quét lại tất cả** để bỏ loại trừ.

## v0.8.8 — 2026-11-03

- **Add âm: xoá video ngay trong bảng quét** — rê chuột lên dòng video, bấm thùng rác để xoá vĩnh viễn video đó trên YouTube (có hộp xác nhận). Dòng đã xoá được gạch ngang và lưu lại trong job. Chỉ dùng khi job đã chạy xong.
- **Kênh: chép tên kênh** — bôi đen được tên kênh trong bảng, hoặc bấm biểu tượng sao chép cạnh tên khi rê chuột.

## v0.8.7 — 2026-11-03

- **Add âm: xoá tất cả bản lồng tiếng hiện có** — mục "Bản lồng tiếng hiện có, trước khi thêm" cho chọn một trong ba: giữ nguyên, xoá bản lỗi / đang xử lý (như trước), hoặc **xoá tất cả bản hiện có** rồi thêm lại đủ các ngôn ngữ đã cấu hình.

## v0.8.6 — 2026-11-03

- **Sửa quét kênh bị sót** — tài khoản nhiều kênh trước đây có thể chỉ quét được 1–2 kênh khi Chrome còn đăng nhập (Studio mở vào kênh dùng lần cuối nên các kênh đứng trước bị bỏ qua). Giờ quét duyệt đủ mọi mục trong danh sách chuyển kênh và chờ Studio chuyển xong mới lấy thông tin. Log job ghi "Đã quét N kênh từ M mục" để đối chiếu.

## v0.8.5 — 2026-11-03

- **Lịch sử xóa back: cột "Đã qua"** — số ngày kể từ lúc xoá video, tô màu theo mốc: dưới 10 ngày đỏ, 10–20 ngày vàng, trên 20 ngày xanh. Rê chuột xem số ngày chính xác.

## v0.8.4 — 2026-11-03

- **Add âm: cột "Âm hiện có"** — bảng video hiện số audio track của từng video bằng icon: tích xanh đã xử lý, vòng xoay đang xử lý, X đỏ lỗi, kèm số ngôn ngữ còn thiếu. Rê chuột xem từng ngôn ngữ và trạng thái gốc của Studio.
- **Add âm: quét không cần folder nhạc** — nút **Quét + ghép** chỉ cần kênh và loại video. Chưa chọn folder nhạc vẫn quét được video và âm hiện có, chỉ chưa ghép. Nút **Add âm** vẫn yêu cầu folder nhạc và ngôn ngữ.

## v0.8.3 — 2026-11-03

- **Flow xóa back: Lịch sử xoá trong app** — không ghi file txt vào folder output nữa. Mỗi video sau khi xoá được lưu lại và xem ở tab **Lịch sử** ngay trên trang Flow xóa back.
  - Lọc theo hôm nay / 7 ngày / 30 ngày / tất cả, theo kênh, theo trạng thái; tìm theo video id, nhạc hoặc file gốc; nhóm theo ngày.
  - Ghi cả các lần **xoá lỗi** (video vẫn còn trên kênh) kèm link để xoá tay.
  - Nút **Xuất CSV** theo bộ lọc đang chọn (mở được bằng Excel) và **Dọn cũ** để xoá dòng cũ hơn 90 ngày.
  - Tab tự cập nhật khi flow đang chạy xoá thêm video.
- **Kênh: cột Subs** — số subscriber của từng kênh lấy từ YouTube Studio (không mở Chrome), rê chuột xem thêm số video, lượt xem và thời điểm lấy.
  - Tự lấy ngay sau khi quét tài khoản; nút **Lấy subs** trên thanh công cụ, thanh chọn hàng loạt và từng dòng để cập nhật lại.
  - Kết quả được nhớ giữa các lần mở app; mở hộp "Kênh của tài khoản" cũng cập nhật vào cột.
- **Kênh: sắp xếp theo cột** — bấm tiêu đề Subs, Advanced hoặc Nhóm để sắp xếp tăng / giảm, bấm lần nữa để bỏ. Kênh chưa có số liệu hoặc chưa phân nhóm luôn nằm cuối.

## v0.8.2 — 2026-11-03

- Kích hoạt: hiển thị thêm số kênh đã quét của license trên máy này.
- Cải thiện bước kiểm tra license định kỳ và sau khi quét tài khoản.

## v0.8.1 — 2026-11-03

- Cài đặt → Cập nhật phần mềm: ghi chú phiên bản mới hiển thị đúng định dạng Markdown (đậm, danh sách, link) thay vì chữ thô.
- Đóng gói: `npm version` đồng bộ cả phiên bản trong backend/uv.lock.

## v0.8.0 — 2026-11-03

- **Tài khoản: profile Chrome riêng cho từng tài khoản** — mỗi tài khoản Google có một profile Chrome riêng, đăng nhập một lần dùng mãi.
  - Quét đăng nhập chạy trên profile của tài khoản, lưu tên / ảnh Google và cookie dự phòng.
  - Nút **Mở trình duyệt** bật Chrome thật với profile của tài khoản (mặc định vào Gmail); chưa có profile thì tự tạo từ cookie đã lưu.
  - Cài đặt: chọn thư mục chứa profile và trang mở mặc định; xoá profile theo từng tài khoản.
  - Xem chi tiết các kênh của tài khoản: link, tên, logo, số subscriber.
  - Quét tài khoản chạy tối đa 8 tài khoản cùng lúc, cửa sổ Chrome tự xếp trên màn hình.
- **Hàng đợi job** — thêm job mới khi đang có job chạy, job cùng loại xếp hàng chờ; thanh hàng đợi ở trang tác vụ để xem / dừng từng job.
  - Cài đặt: chỉnh số job chạy song song theo từng loại tác vụ, đổi được ngay khi đang chạy.
  - Không cho hai job cùng loại xử lý cùng một kênh; Flow add âm giữ input riêng mỗi job.
- **Lên lịch: quét trạng thái quảng cáo** — bước đặt lịch không còn tự bật quảng cáo và đặt mốc tự động. Video đang bật quảng cáo lúc quét được chèn mốc theo đúng cấu hình như tác vụ Chèn quảng cáo.
  - Thêm nút **Xoá hết** video khỏi bảng.
- Add âm, Flow add âm: nhớ folder nhạc và preset ngôn ngữ theo kênh, dùng chung giữa hai trang.
- Lên lịch, Chèn quảng cáo: tiêu đề video dài cắt ở giữa, nới cột checkbox cho dễ bấm.

## v0.7.0 — 2026-11-03

- **Tác vụ mới: Lên lịch** — đặt giờ công khai cho video nháp / riêng tư / không công khai (port trang "Lên lịch" của Reup Automation).
  - Quét video chưa có lịch của nhiều kênh, tuỳ chọn chỉ giữ video có ít nhất n bản lồng tiếng thành công; thấy số video mỗi kênh đã lên lịch sẵn.
  - Nhập giờ từng video hoặc "Đặt giờ hàng loạt" (ngày bắt đầu + khung giờ + cách nhau N ngày). YouTube tự công khai khi tới giờ, không cần mở app.
  - "Kiểm tra lịch hôm nay" đánh dấu kênh hôm nay chưa có video lên lịch hay công khai.
  - Bật AI để viết lại tiêu đề 80-99 ký tự và mô tả (cần license đã kích hoạt), và tạo thumbnail 1280x720 bằng Google Flow (prompt từ tiêu đề hoặc giống ảnh Google) trong cùng lượt lên lịch.
- **Tác vụ mới: Chèn quảng cáo** — đặt mốc quảng cáo giữa video (port trang "Set Ads" của YoutubeAutomationZ).
  - Quét video theo quyền riêng tư của nhiều kênh, hoặc dán ID / link video.
  - Mốc cố định `hh:mm:ss` (chip, bấm để bỏ) hoặc cách đều mỗi N phút; mốc vượt thời lượng video tự bị bỏ.
  - Tuỳ chọn **Vạch đầu cuối** (quảng cáo đầu và cuối video) và bật quảng cáo cho video trước khi chèn.
- **Studio → Tài khoản Flow** — quản lý tài khoản Google Flow dùng tạo thumbnail ngay trong app, kho dùng chung với Reup Automation: thêm (đăng nhập Google trong Chrome), làm mới phiên, bật / tắt, xoá.
- Trang Kênh: cột **Check Advanced** hiện trạng thái Advanced features (cơ bản / bậc trung / nâng cao) của từng kênh, kiểm tra được hàng loạt.
- Ẩn cửa sổ cmd nháy lên khi render gọi ffprobe / ffmpeg.
- Link tải bản mới nhất cố định: `releases/latest/download/2T.Lab_x64-setup.exe`.

## v0.6.1 — 2026-11-02

- **Sửa lỗi kích hoạt license**: bộ cài v0.6.0 mang theo backend cũ (v0.3.0) dùng product khác nên key 2T Lab bị báo "License không hợp lệ: invalid_license" và thiếu tác vụ Add âm. Bản này đóng gói đúng backend 0.6.1. Ai đã cài v0.6.0 chỉ cần cập nhật rồi kích hoạt lại.
- Quy trình đóng gói: `npm run desktop:build` giờ tự biên dịch backend trước khi build Tauri, không thể lệch phiên bản nữa.

## v0.6.0 — 2026-11-02

- **Tác vụ mới: Add âm** — thêm audio track cho video đã có sẵn trên kênh (port trang "Thêm âm thanh" của Reup Automation).
  - Quét video theo loại: nháp / riêng tư / đã lên lịch / không công khai / công khai.
  - Ghép mỗi video với file nhạc lệch thời lượng ít nhất (trong ngưỡng) ở folder nhạc của kênh, rồi tải nhạc gốc lên làm audio track cho từng ngôn ngữ.
  - Bỏ qua ngôn ngữ đã có bản thành công; tuỳ chọn xoá bản lỗi / đang xử lý trước khi thêm, chỉ lấy video có bản lỗi / đang xử lý, thêm cả bản descriptive.
  - "Quét + ghép" chỉ xem trước cặp ghép, không đụng tới YouTube.
  - Mỗi lần add thành công được ghi vào `audio_history.db` dùng chung để bộ giám sát của Reup add lại đúng file.
- Đổi tên hai tác vụ cũ thành **Flow add âm** và **Flow xóa back**.
- Quy trình phát hành: build trên máy, notes đăng ở repo 2T-Laboratory-Release; app tự kiểm tra bản cập nhật.

## v0.5.0 — 2026-11-02

- Release: version theo tag, đăng bản cập nhật ở repo public
  - Version 0.4.0. Nguồn duy nhất là package.json gốc: tauri.conf.json đọc
    thẳng từ file đó, scripts/sync-version.cjs chép sang frontend, backend,
    Cargo.toml và Cargo.lock.
  - Push tag vX.Y.Z là đủ để phát hành: workflow ghi version theo tag rồi mới
    build; build trên máy cũng lấy version từ tag trên HEAD nếu có.
  - Updater đọc latest.json từ bmtuan/2T-Laboratory-Release; workflow tạo
    release nháp ở repo đó bằng secret RELEASE_TOKEN (repo source giữ private).
