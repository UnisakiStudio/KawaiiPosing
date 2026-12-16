# Lịch sử thay đổi

## [3.2.1] - Chưa phát hành

- Đã chuyển các prefab tích hợp của Kawaii Sitting và Sleep Together vào gói VPM tương ứng của từng sản phẩm.

## [3.2.0] - 2026-11-22

### Đã thêm

- Inspector, thao tác chỉnh sửa, hộp thoại cài đặt, tên tư thế chuẩn và menu VRChat được tạo nay hiển thị bằng 30 ngôn ngữ.
- Thống nhất lựa chọn ngôn ngữ cho Inspector và menu trò chơi. Ban đầu dùng ngôn ngữ máy tính; lựa chọn gần nhất cũng dùng trong các dự án khác của cùng người dùng hệ điều hành.
- Có thể mở README, lịch sử thay đổi và hướng dẫn ngoại tuyến bằng ngôn ngữ đã chọn.
- Cung cấp tên hiển thị của 128 tư thế chuẩn và mô tả từng tính năng theo thuật ngữ hiện có.

### Tương thích

- Giữ thiết lập avatar hiện có, tên tùy chỉnh, tham chiếu tài nguyên, mã định danh tham số và phương thức lưu giấy phép.

## [3.1.2] - 2026-11-09

- Có thể bật/tắt khóa đầu qua “Thiết lập → Tự khóa đầu khi nằm ngửa” trong menu EX dù “Độ cao chân” tắt. Mục bị mất ở bản trước trở lại sau cập nhật và dựng.
- Hỗ trợ Unisaki Posing System 3.1.2. Sửa mặt vẫn hướng lên sau khi đứng dậy từ nằm sấp khi dùng “Giảm méo tư thế do xoay đầu”.

Cập nhật Kawaii Posing Tool lên 3.1.2 qua ALCOM / VCC. Cũng cần Unisaki Posing System 3.1.2. Nếu từng dùng tạo trước, nhấn “Cập nhật dữ liệu tạo trước”, lưu Scene, dựng và tải avatar lên lại.

## [3.1.1] - 2026-11-08

- “Độ cao sàn” và “Lật người” đã bật nay xuất hiện trong “Thiết lập” của menu EX VRChat ngay cả khi “Lật đối xứng” tắt.
- Dù đã đổi thứ tự, xóa hoặc đổi tên tư thế ở bản cũ, chuyển động lật người đúng vẫn được kế thừa cho “Duỗi chân”, “Thư thái” và “Co một gối”. Cũng kế thừa sau Unpack hoàn toàn nếu nhận diện được tư thế gốc. Giữ tư thế tự tạo, Lật người bạn tự tắt và chuyển động nghiêng thay thế.
- Sửa lỗi avatar thoáng nằm sấp khi được chọn trong VRChat. Cũng sửa lỗi thoáng nằm ngửa khi nhảy mà chỉ chọn nằm sấp. Có thể tắt đổi bằng nhảy qua “Tính năng → Tiện ích → Nhảy để đổi tư thế nằm”. Mặc định bật.
- Nếu tham chiếu Animator Controller tư thế chung bị mất sau cập nhật và có thể khôi phục, hiển thị cảnh báo rồi tạo lại từ thiết lập. Giữ cả tham chiếu Controller dùng chung bởi nhiều avatar.
- Có thể đặt Prefab chính thức từ menu thêm công cụ dù bạn có lưu Prefab riêng cùng tên “可愛いポーズ” (Kawaii Posing).
- Khi chọn “Thêm 添い寝ツール” nhưng không tìm thấy 添い寝ツール cần tích hợp, công cụ hướng dẫn sản phẩm cần cài trước.

Cập nhật cả Kawaii Posing Tool và Unisaki Posing System lên 3.1.1 bằng ALCOM / VCC. Nếu từng dùng tạo trước, nhấn “Cập nhật dữ liệu tạo trước” trên “可愛いポーズ” (Kawaii Posing) trong Scene rồi lưu Scene. Để áp dụng trong VRChat, dựng và tải avatar lên lại.

## [3.1.0] - 2026-11-07

- Trong 85 tư thế đi kèm, 53 tư thế tự chỉnh chi bằng IK theo vóc dáng avatar.
- Tư thế nằm ngửa “Duỗi chân”, “Thư thái” và “Co một gối” hỗ trợ Lật người theo nghiêng đầu.
- Điều chỉnh vị trí và hướng avatar bằng Chế độ chụp. Có thể chọn đồng bộ vị trí/hướng và hiển thị đầu mình khi chụp.
- “Độ cao sàn” di chuyển toàn thân lên xuống tối đa 3m, dùng riêng với “Độ cao chân”.
- Thêm hoạt ảnh thở, thiết lập ngừng đung đưa mặc định khi chờ và giảm méo tư thế do hướng cổ.
- Kiểm tra tính năng dùng và mức tham số trong Inspector. Hỗ trợ tìm tư thế, thêm hàng loạt, sắp xếp và xem trước đơn giản trong Scene.
- Tăng tốc chuyển đứng, khom và ngồi trong chế độ máy tính.
- Cải thiện cảnh báo tạo trước sau đổi thiết lập, tải khi cuộn Inspector và dừng lâu lúc dọn kết quả được tạo.
- Hỗ trợ Unisaki Posing System 3.1.0.

## [3.1.0-beta.2] - Beta mở (2026-11-05)

- Bắt đầu phát hành beta mở qua GitHub Releases và VPM. Trong 85 tư thế, 53 tự chỉnh chi bằng IK theo vóc dáng.
- Hỗ trợ gói chung 3.1.0-beta.2. Cải thiện hiển thị thay đổi sau tạo trước, tải khi cuộn Inspector và dừng lúc dọn kết quả.

## [3.1.0-beta.1] - Beta mở (2026-11-04)

- Hỗ trợ Unisaki Posing System 3.1.0-beta.1.
- Đổi chuyển tư thế thường trong chế độ máy tính sang một lần đánh giá. Có hiệu lực cho dựng thường và tạo trước; VR và điều kiện đặc biệt giữ đường xử lý cũ.
- Nhận diện dữ liệu tạo trước từ alpha.3 trở về trước là cần cập nhật.
- Giữ góc nhìn khi đổi Độ cao sàn lúc chụp, rồi trở về Độ cao sàn mới nhất khi kết thúc chụp.
- Áp dụng cải tiến đến alpha.3 về nhập tự động, hiệu chỉnh chuyển động nhập và quản lý Controller được tạo.

## [3.1.0-alpha.2] - Bản thử kín (2026-10-26)

### Sửa và thay đổi

- Cập nhật hệ thống tư thế chung lên 3.1.0-alpha.2 và áp dụng sửa debug.
- Mở rộng Độ cao sàn lên xuống 3m. 50% là độ cao gốc và ban đầu.
- Thêm tư thế mặc định/tùy chỉnh khi chưa chọn vào hiệu chỉnh chụp và Độ cao sàn.
- Sửa các vấn đề hiệu chỉnh thủ công, tư thế trùng tên, tư thế ban đầu và Lật người của thiết lập sẵn cũ.

## [3.1.0-alpha.1] - Trước công bố

### Đã thêm

- Thêm hiệu chỉnh chi tự động (IK) theo vóc dáng.
- Thêm ON/OFF IK toàn bộ/từng tư thế và ghi vào hoạt ảnh hiệu chỉnh.
- Tư thế nằm ngửa “Duỗi chân”, “Thư thái” và “Co một gối” hỗ trợ Lật người theo nghiêng đầu.
- Thêm thiết lập Lật người từng tư thế và chỉ định hoạt ảnh nghiêng.
- Thêm Chế độ chụp điều chỉnh tiến về trước và xoay.
- Thêm đồng bộ Chế độ chụp. Chỉ cục bộ 0 bit, đồng bộ 16 bit.
- Thêm giữ đầu avatar mình hiển thị trong Chế độ chụp.
- Thêm “Độ cao sàn” nâng toàn thân gồm đầu.
- Thêm hoạt ảnh thở, cường độ và menu ON/OFF trong trò chơi.
- Thêm Tắt đung đưa khi đứng yên của VRChat.
- Thêm Giảm méo tư thế do xoay đầu.
- Thêm ngăn đầu gối gập ngược và góc gập tối thiểu.
- Thêm ON/OFF từng tính năng và hiển thị mức dùng ExpressionParameters.
- Thêm xem trước đơn giản trong Scene, tìm tư thế, thêm hàng loạt và chỉ định vị trí đích.
- Thêm lịch sử thay đổi trong Inspector.

### Đã thay đổi

- Sắp Inspector thành 3 thẻ “Tính năng”, “Tư thế” và “Thiết lập avatar”.
- Sắp vị trí chi tiết thở, nhập chuyển động riêng và thiết lập sẵn.
- Giảm lặp hoạt ảnh tạo cho Độ cao chân.
- Thêm xác nhận khi cập nhật ảnh tư thế và gom cảnh báo vào “Kiểm tra thiết lập”.
- Bỏ menu thêm mới bản 8bit, thống nhất chọn tính năng trên Prefab thường. Giữ tham chiếu cũ.
- Hỗ trợ Unisaki Posing System 3.1.0-alpha.1. Đổi phiên bản VRChat Avatars SDK tối thiểu thành 3.10.4.

### Đã sửa

- Sửa nhập tên bị chuyển sang tư thế khác và chi tiết đóng khi sắp xếp.
- Sửa xem trước chồng, lệch vị trí đặt và lỗi ở một số avatar.
- Sửa cập nhật cảnh báo/trạng thái tạo trước sau đổi thiết lập và một số lỗi dựng.

## [3.0.13] - 2026-09-22
- Cập nhật PosingSystem lên 3.0.17, sửa lệch vị trí ngang tư thế do đổi tỷ lệ đều toàn avatar.
- Thêm bỏ qua riêng lẻ hoặc tất cả cảnh báo tự bước tại chỗ, chưa tạo trước và đổi thiết lập.
- Sửa nhập hoạt ảnh một lần không phù hợp khi nhập thủ công chuyển động di chuyển.

## [3.0.12] - 2026-09-15
- Thêm thiết lập sẵn avatar (ルリエ).

## [3.0.11] - 2026-09-09
- Thêm thiết lập sẵn avatar (メルヴィ, ミダリス).
- Sửa thay chuyển động của thiết lập sẵn うらら.

## [3.0.10] - 2026-08-31
- Cập nhật PosingSystem lên 3.0.11 để sửa tạo trước thất bại trên NDMF mới nhất và ngoại lệ lúc hiển thị lỗi.

## [3.0.9] - 2026-08-29
- Cập nhật PosingSystem lên 3.0.10 để giảm tải nạp thiết lập sẵn và đánh giá biểu tượng Hierarchy.
- Sửa lỗi tạo trước khi cùng avatar có nhiều hệ thống tư thế.

## [3.0.8] - 2026-08-26
- Cập nhật PosingSystem lên 3.0.9 để sửa Avatar xem trước không hợp lệ sau xử lý NDMF, gây `Avatar is null` khi Play.

## [3.0.7] - 2026-08-18
- Cập nhật PosingSystem lên 3.0.8 để sửa khả năng dữ liệu tư thế sai khi hiệu chỉnh lại độ cao.

## [3.0.6] - 2026-08-12
- Thêm thiết lập sẵn avatar (うらら, ウェンディ, カザリス, カプリィナ, キリサメ, シウシウ, ハンカ, フィユエ, プラム, マヨ, ミサキ, ラシューシャ, ルルネ).

## [3.0.5] - 2026-03-17
- Thêm thiết lập sẵn avatar (アズキ, あのめあ, イメリス, うささき, 京狐, ここあ, コロネ, サフィー, しずく, しらつめ, ソフィナ, ソラハ, デルタフレア, トラス, ナナセノワール, ナユ, ネメシス, フレア, プラチナ, 真央, 真冬, むんき, めいゆん, ヨル, ラスク, リーファ, りりか, 竜胆, ルゼブル, ヴェール).

## [3.0.4] - 2026-01-31
- Thêm thiết lập sẵn avatar (クマリ, イチゴ, エルシオン, ラムネ, リルモワ, サバラム, Lapwing).

## [3.0.3] - 2026-01-11
- Cải thiện chức năng cài/xóa giấy phép.

## [3.0.2] - 2026-01-04
- Sửa xử lý giấy phép bản Mac và Linux.

## [3.0.1] - 2025-12-28
- Thêm thiết lập sẵn avatar (セレスティア, まめひなた, しお, 愛莉, ライム, ショコラ, ミルフィ).

## [3.0.0] - 2025-12-28
- Thêm tạo trước.
- Thêm Hiệu chỉnh hoạt ảnh.
- Thêm thiết lập sẵn.
- Cho phép thêm vào dự án bằng unitypackage.
- Thêm thiết lập sẵn avatar (マヌカ, しなの, 桔梗, 萌, ミルティナ, キプフェル, シフォン, ルミナ, エク, みみのこ).

## [2.2.5] - 2025-05-08
- Giải quyết tương thích với một số công cụ.

## [2.2.4] - 2025-04-04
- Sửa tư thế không đổi ở một số avatar và phiên bản ModularAvatar.

## [2.2.3] - 2025-03-13
- Sửa chuyển động bất thường ở một số avatar, như nhảy của 森羅.
- Sửa giá trị ban đầu Tắt cử chỉ đôi khi sai.

## [2.2.2] - 2025-03-06
- Sửa lỗi ở một số môi trường.

## [2.2.1] - 2025-02-05
- Sửa Unity bị sập.
- Thêm phiên bản vào tên công cụ hiển thị trong NDMF Console.

## [2.2.0] - 2025-02-02
- Thêm tắt cử chỉ và dùng hình bàn tay hoạt ảnh.
- Thêm dữ liệu hình bàn tay cho mọi tư thế.

## [2.1.6] - 2025-02-02
- Sửa tư thế hỏng khi dùng cùng một số công cụ.
- Sửa lỗi do một số thiết lập.

## [2.1.5] - 2024-12-10
- Giải quyết xung đột với một số công cụ.
- Thêm nút xóa bản Unitypackage.
- Xóa Prefabs tích hợp 三点だいしゅきツール vì đã có bản VCC.

## [2.1.4] - 2024-12-08
- Sửa lỗi ở một số avatar.
- Sửa không dùng được Khóa chân do xung đột công cụ/avatar.
- Sửa tư thế avatar trở lại mặc định VRC trong chế độ máy tính.

## [2.1.3] - 2024-12-01
- Sửa không đổi được tư thế khi dùng với avatar/công cụ sử dụng sai kiểu VRMode.
- Thêm hiển thị NDMF-Console khi công cụ xung đột do khác kiểu tham số.

## [2.1.2] - 2024-12-01
- Thêm giải thích trong NDMF-Console vì lỗi công cụ khác gây lỗi Unisaki Posing System khi dựng avatar.
- Sửa lỗi dựng ở một số avatar.
- Cải thiện hành vi ngay sau nạp avatar.
- Bỏ xử lý di chuyển gốc avatar vì có thể khiến không hoạt động trên một số avatar.

## [2.1.1] - 2024-11-20
- Sửa không dựng được.

## [2.1.0] - 2024-11-20
- Giải quyết chân/hông chìm xuống đất trong chế độ máy tính để mọi tư thế hiển thị đẹp.
- Thêm đổi tư thế bỏ qua độ cao đầu.
- Thêm chế độ không tạo biểu tượng để tải avatar Quest lên.
- Thêm một số cảnh báo khi avatar có vấn đề.
- Giải quyết xung đột khóa với AFK hoặc công cụ khóa tay khác.
- Thêm tự khóa cổ khi nằm ngửa.
- Đổi ExpressionsMenu: tách chọn tư thế vào thư mục và đưa nhóm khóa lên đầu.

## [2.0.0] - 2024-11-14
### Đã sửa
- Chuyển thành gói VPM để hỗ trợ VCC.
- Sửa bản 8bit dùng 17bit.

## [1.15.0] - 2024-11-04
### Đã sửa
- Sửa lỗi và trục trặc.

## [1.14.0] - 2024-07-05
### Đã sửa
- Sửa vấn đề khi dùng VRCFury.

## [1.13.0] - 2024-04-11
### Đã sửa
- Thêm thiết lập tích hợp với “ごろ寝システムEX”.

## [1.12.0] - 2024-03-31
### Đã sửa
- Sửa không dùng được công cụ ở một số trạng thái ExMenu.
- Thêm lật đối xứng vào thiết lập.
- Sửa tư thế mèo.
- Thêm ５ tư thế nằm nghiêng.

## [1.11.0] - 2024-03-12
### Đã sửa
- Sửa tư thế bất thường khi đầu cao.

## [1.10.0] - 2024-03-10
### Đã sửa
- Thêm chức năng tư thế đứng với 15 tư thế.
- Sửa chân tự động chuyển động ở một số avatar/môi trường.
- Thêm bản ExpressionParameters8bit.

## [1.9.0] - 2024-03-05
### Đã sửa
- Sửa chân tự động chuyển động ở một số avatar.
- Thống nhất WriteDefaults.
- Thêm ７ tư thế khom và ８ tư thế ngồi.

## [1.8.0] - 2024-02-25
### Đã sửa
- Sửa tải lên thất bại khi dùng ModularAvatar1.9.0 trở lên.
- Nay yêu cầu ModualrAvatar1.9.0 trở lên.

## [1.7.0] - 2024-02-23
### Đã sửa
- Thêm đổi ngưỡng cao đầu từng loại tư thế.
- Sửa tư thế/chân bất thường, như khi nhảy, ở một số avatar.
- Giảm bit ExpressionParameter dùng từ 54 xuống 16bit.

## [1.6.0] - 2024-02-20
### Đã sửa
- Sửa không chuyển được sang ngồi trong chế độ VR.

## [1.5.0] - 2024-02-18
### Đã sửa
- Trong chế độ máy tính, có thể dùng tư thế ngồi ngay cả khi giữ phím C.

## [1.4.0] - 2024-02-17
### Đã sửa
- Sửa không dùng được tích hợp 添い寝 nếu không dùng tích hợp 三点だいしゅき.
- Sửa chân bị khóa khi nhảy.

## [1.3.0] - 2024-02-16
### Đã sửa
- Sửa số lượng VRCContactSender/Receiver được đặt bất thường.

## [1.2.0] - 2024-02-16
### Đã sửa
- Sửa lỗi dựng khi tải lên.

## [1.1.0] - 2024-02-15
### Đã sửa
- Sửa mặc định bất thường khi dùng nhiều Prefabs.
- Sửa thiết lập tích hợp 可愛い座り bị sai.

## [1.0.0] - 2024-02-14
### Phát hành
