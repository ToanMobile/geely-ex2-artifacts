# Changelog

Nội dung file này **lên thẳng màn hình Cập nhật** của cả hai app: `publish-artifacts.sh` đọc mục
đúng version đang phát hành rồi ghi vào `releaseNotes` của `artifacts/update.json` (xe tự kiểm tra
bản mới) và `artifacts/apps.json` (kho ứng dụng trên điện thoại).

**Khuôn bắt buộc — script dò theo đúng dòng tiêu đề này:**

```
## CarConnect 1.0.59
- Gạch đầu dòng viết cho CHỦ XE đọc, không phải cho lập trình viên
```

Quy ước:

- Tiêu đề phải là `## <Tên app> <VERSION_NAME>` — `CarConnect` hoặc `PhoneConnect`, version khớp
  `app/version.properties`. Sai khuôn thì script rơi về chuỗi cũ `"CarConnect v1.0.58(158)"` và
  màn Cập nhật lại trống trơn như trước.
- Viết bằng **ngôn ngữ người dùng**: "kính tự hé khi mở cửa" chứ không phải "sửa `DoorPosDecoder`".
- Ngắn gọn — popup trên xe và thẻ trên điện thoại đều hẹp. Vài gạch đầu dòng là đủ; chi tiết kỹ
  thuật để trong `docs/` và trong KDoc.
- Mục mới thêm lên **trên cùng**.
- **Đừng xoá mục cũ**: file đã tích luỹ từ 30/08 (đính chính 14/09/2026), `publish-artifacts.sh` dò đúng mục `## <Tên app> <VERSION_NAME>`. Không đụng các mục bản trước đó.

## CarConnect 1.6.5

- ✨ Mới: Xe gui kem tep JSON canh WAV len voice-samples
- ✨ Mới: Bucket voice-samples nhan JSON cua xe; sync va don dep giu JSON o xe-json/<may>/
- 🐛 Sửa lỗi: Đổi _TRANSCRIPT_ASSERTIONS_DUOC_PHEP sang tuple tránh TypeError khi gặp mảng/object
- 🐛 Sửa lỗi: Kiểm chặt flags/command rỗng, cấm trùng khoá JSON và bắt lỗi UTF-8 hỏng
- 🐛 Sửa lỗi: No JSON khong giu hon mau moi; 401/403 cua JSON la tu choi (#250, #251)
- 🐛 Sửa lỗi: Download new CarConnect builds from the private signer

## CarConnect 1.6.4

- ✨ Mới: Nói "mở <tên>" mà không khớp lệnh hay ứng dụng nào thì xe tìm trên YouTube; câu có "dẫn đường" hoặc "tìm đường" thì mở bản đồ chỉ đường
- 🐛 Sửa lỗi: Lệnh cửa, kính, đèn, điều hoà… nghe không rõ thì xe đứng im, không mở nhầm YouTube
- 🐛 Sửa lỗi: Dịch vụ nền của app bớt bị treo khi ghi số liệu chẩn đoán và theo dõi Wi-Fi

## CarConnect 1.6.3

- 🐛 Sửa lỗi: Siết an toàn câu ghép, dấu hỏi và FastCommit cho lệnh tắt nguồn

## CarConnect 1.6.2

- ✨ Mới: Mở lại lệnh tắt nguồn bằng giọng nói và tính năng yêu thích (bắt buộc số P)
- ✨ Mới: Chuyển Durable Object sang WebSocket Hibernation API và vá 8 hạng mục audit

## CarConnect 1.6.1

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## CarConnect 1.6.0

- **🎙️ Ra lệnh giọng nói siêu nhanh & chính xác hơn (đã đo trên xe Geely EX2):** Khởi động bộ nhận lệnh gần như tức thì khi mở xe — nạp kho lệnh rút từ **19,5–50,4 giây** xuống còn **0,33 giây** (**nhanh hơn 59–152×**); khớp & xử lý lệnh chỉ còn **5,7 ms** trung bình / **76,6 ms** chậm nhất (so với đỉnh **1,8–3,5 giây** trước đây, nhanh hơn **23–45×**); đồng thời cải thiện đánh thức *"Hi Geely"* ổn định trong cabin và chuẩn hoá thêm nhiều biến thể giọng vùng miền.
- **🪟 Hé kính & hướng gió chuẩn xác hơn:** Nói *"hé kính"* / *"hé kính bên tài"* mở đúng 10% (không còn mở nhầm 100% khi nghe méo); hiểu tự nhiên *"lấy gió mặt"*, *"gió mặt và chân"*, *"lấy gió trong"*, lệnh loại trừ *"bỏ …"*, chặn kéo nhầm sấy kính sang mở kính và mở Google Maps chính xác hơn khi cabin có tiếng trò chuyện.
- **🖼️ Hình nền động từ điện thoại:** Hỗ trợ nhận video hình nền động từ PhoneConnect và tự trả về hình nền gốc khi tắt hoặc vào Chế độ bảo dưỡng.
- **⚡ Dải năng lượng & dùng thử 7 ngày:** Đồng bộ lượng điện tiêu thụ (kWh) từ mốc sạc gần nhất lên widget nổi và điện thoại; mở gói dùng thử 7 ngày cho chủ xe mới.
- **👆 Cử chỉ vuốt viền màn hình (tuỳ chọn):** Bật/tắt chủ động trong phần Cài đặt (mặc định tắt khi cập nhật để không ảnh hưởng thao tác vuốt gốc của xe).
- **🛡️ Tăng độ ổn định nút nổi, chia đôi & khởi động:** Nút nổi tự phục hồi ngay khi xe thức dậy hoặc bị hệ thống gỡ tạm thời, thanh chia đôi ẩn/hiện tức thì đúng theo màn hình chia đôi, khắc phục mất giọng nói/nút nổi sau khởi động lạnh và hoàn thiện bảo vệ trong Chế độ bảo dưỡng.

## CarConnect 1.5.7

- **🎙️ Ra lệnh giọng nói nhanh và ổn định hơn:** Khởi động bộ nhận lệnh gần như tức thì sau khi mở xe, phản hồi lệnh nhanh hơn rõ rệt và cải thiện khả năng đánh thức *"Hi Geely"* ổn định trong cabin.
- **🪟 Hiểu lệnh tự nhiên và an toàn hơn:** Nói *"hé cửa kính"* (không cần nói số phần trăm) xe tự hé 10%; nói *"bỏ …"* để loại trừ hoặc huỷ nhanh; chặn nhầm khi nghe méo giữa nâng/hạ kính và giữ yên lặng khi không chắc chắn.
- **🖼️ Hình nền động từ điện thoại:** Hỗ trợ nhận video hình nền động từ PhoneConnect và tự trả về hình nền gốc khi tắt hoặc vào Chế độ bảo dưỡng.
- **⚡ Dải năng lượng & dùng thử 7 ngày:** Đồng bộ lượng điện tiêu thụ (kWh) từ mốc sạc gần nhất lên widget nổi và điện thoại; mở gói dùng thử 7 ngày cho chủ xe mới.
- **👆 Cử chỉ vuốt viền màn hình (tuỳ chọn):** Bật/tắt chủ động trong phần Cài đặt (mặc định tắt khi cập nhật để không ảnh hưởng thao tác vuốt gốc của xe).
- **🛡️ Tăng độ ổn định khởi động & vận hành:** Khắc phục tình trạng mất giọng nói hoặc nút nổi sau khi khởi động lạnh, tối ưu chia đôi 2 ứng dụng và hoàn thiện bảo vệ trong Chế độ bảo dưỡng.

## CarConnect 1.5.6

- ✨ Mới: Chặn trên chờ bảng mỗi lượt và bắn telemetry cảnh báo voice_table_wait khi > 2 s (#479-2)
- ✨ Mới: Nối usedSinceChargeKwh sang CarStatusMessage.usedKwh và đồng bộ ChargeStore (#409-s2)
- ⚡ Nhanh hơn: Single-flight bảng parser & GrammarSnap (=1 bản dựng) và mồi parser trước snap (#479-1)
- 🐛 Sửa lỗi: Siết thêm 3 chốt fail-closed từ audit đối kháng cho lenhHeCuaMacDinh
- 🐛 Sửa lỗi: Dẫn xuất từ vị trí từ SLOT_WINDOW_SPOTS, kiểm dấu đầy đủ và gắn parserTier
- 🐛 Sửa lỗi: Thu hẹp chốt veto lenhHeCuaMacDinh và cập nhật ảnh đối chiếu + bảng prebuilt
- 🐛 Sửa lỗi: Mặc định lệnh hé cửa không nói phần trăm là hé 10%
- 🐛 Sửa lỗi: Nối luật nghe 'bỏ …' vào phiên KWS, lệnh kép và cổng xác nhận (#477 2/3)

## CarConnect 1.5.5

- ⚡ Nhanh hơn: Tối ưu Native Docked V2 (Opus+Grok), script đo xe thật & cập nhật CHANGELOG 1.5.4
- 🐛 Sửa lỗi: Xử lý race AcProgramRunner.stop và đồng bộ 5 test/golden/manifest để mở cổng release dev
- 🐛 Sửa lỗi: Khắc phục mất giọng nói & nút nổi sau cold-boot (Direct Boot + phục hồi MainActivity + retry addView)
- 🐛 Sửa lỗi: Siết ngưỡng Soft-Fusion kws_v18 từ (0,45 / 2,45) lên (0,55 / 3,50) sau đo xe thật 02/12 + audit Grok 4.7
- 🐛 Sửa lỗi: Sửa race mic chết voice, gió trong/ngoài và dọn gió kẹt khi tắt sấy kính/gương (audit Opus+Grok, CHƯA ĐO TRÊN XE)

## CarConnect 1.5.4

- **🎙️ Ra lệnh giọng nói siêu nhanh & khởi động tức thì (đã đo trên đầu xe Geely EX2):** Nạp danh sách lệnh khi mở máy rút từ **19,5–50,4 giây** xuống còn **0,33 giây** (nhanh hơn 59–152×); thời gian khớp & xử lý lệnh giảm từ đỉnh **1,8–3,5 giây** xuống **5,7 ms** (trung bình) / **76,6 ms** (chậm nhất trên 14.503 câu, nóng máy 71–81°C vẫn **81,7 ms**, 0 câu vượt 300 ms).
- **🔊 Nâng cấp đánh thức "Hi Geely" thế hệ mới (Soft-Fusion):** Nhận diện nhạy và ổn định hơn trong cabin, giảm kích nhầm.
- **🪟 Chia đôi màn hình 2 ứng dụng thế hệ mới (Native Docked — đang giữ cờ thử nghiệm, đã đo 11/11 trên đầu xe):** Mở cặp 2 ứng dụng rút từ **~5,6 giây** xuống còn **~0,7 giây** (`676–751 ms`), đổi tỷ lệ `1:2` / `1:1` / `2:1` rút từ **> 2,2 giây** xuống **63–95 ms**, hỗ trợ vuốt nhanh đổi tỷ lệ, đổi chỗ Trái ⇄ Phải tức thì không cần mở lại, cuộn YouTube cạnh Waze mượt **~57–59 FPS** và 0 crash hệ thống.
- **🛡️ Tăng độ ổn định & bảo vệ an toàn:** Siết các chốt an toàn giọng nói, giữ trọn thanh Dock 112 px & camera 360 AVM luôn ưu tiên toàn màn hình khi chia đôi.

## CarConnect 1.5.3

- 🐛 Sửa lỗi: Sửa 3 lỗi xe thật (ẩn widget chia đôi, chống cắt chết voice giữa câu, gió trong/ngoài) + hardening vòng 9-13

## CarConnect 1.5.2

- ✨ Mới: Triển khai kế hoạch nâng cấp Mochi + PA3 mở rộng slot tự nhiên (CHƯA ĐO TRÊN XE)
- 🐛 Sửa lỗi: Vá 3 guard + 4 lỗi P1 vòng 8 và đồng bộ admin-keys.html trước release dev

## CarConnect 1.5.1

- **❄️ Điều hoà thông minh theo cảm giác ("Nóng quá" / "Lạnh quá"):** Nói *"nóng quá"* xe tự bật máy lạnh nếu đang tắt hoặc giảm 2°C nếu máy lạnh đang bật; đối xứng khi nói *"lạnh quá"* (tăng 2°C khi máy lạnh đang bật).
- **🌬️ Nhận diện giọng nói Lấy gió trong / Lấy gió ngoài chính xác hơn:** Chặn đảo chiều nhầm giữa gió trong và gió ngoài, bổ sung nhiều cách nói tự nhiên (*"mở/đổi sang/cho gió trong/ngoài"*) và xử lý tốt hơn biến thể nghe méo trong cabin.
- **🪟 Sấy kính & sấy gương chuẩn xác hơn:** Không còn bị kéo nhầm sang mở/đóng cửa kính khi gọi sấy/sưởi kính lái hoặc sấy gương chiếu hậu; hiểu tự nhiên các lệnh bật, tắt, đóng, ngắt sấy kính và sấy gương.

## CarConnect 1.5.0

- **⭐ Tính năng yêu thích (1 chạm nhiều thao tác):** Tự gộp 2–3 thao tác thường dùng thành một nút bấm nhanh trên widget nổi (bố cục mới 6 ô gọn gàng, đưa *Đóng tất cả app* xuống cuối).
- **⚡ Thẻ năng lượng chi tiết trên widget nổi:** Hiển thị mức tiêu thụ trung bình (kWh/100 km, khớp đồng hồ xe) và tổng lượng kWh đã dùng từ lần sạc gần nhất.
- **⏻ Tắt nguồn xe an toàn theo chuẩn gốc:** Hỗ trợ tắt nguồn từ widget nổi, *Tính năng yêu thích* hoặc điện thoại — luôn kiểm tra xe đang ở số P trước khi thực hiện.
- **🎙️ Trợ lý giọng nói "Hi Geely" chính xác & ít bật nhầm hơn:** Nâng cấp bộ nhận diện "Hi Geely" giảm kích nhầm khi trò chuyện trong xe, lọc tiếng chuông xi-nhan tốt hơn.
- **🎵 Mở YouTube & phát nhạc chuẩn xác hơn:** Bấm phát video YouTube chính xác cả toàn màn hình lẫn chia đôi với VietMap; sửa câu lệnh phát nhạc tiếp và báo rõ "Chưa phát được bài" khi Spotify / YouTube Music chưa phát được.
- **🖼️ Tuỳ chọn góc mở cửa sổ nổi PiP (Trái / Phải)** và cải thiện độ ổn định khi chia đôi màn hình.
- **🌐 Hỗ trợ song ngữ Tiếng Việt & Tiếng Anh:** Đổi ngôn ngữ giao diện trực tiếp trong phần Cài đặt.
- **🛠️ Sửa lỗi & tối ưu:** Hiển thị trạng thái khoá cửa trên widget nổi chuẩn xác hơn, cập nhật tính thời gian đến nơi (ETA) ổn định hơn và gọn lại phần điều hoà cho đúng với Geely EX2.

## CarConnect 1.4.13

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## CarConnect 1.4.12

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## CarConnect 1.4.11

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## CarConnect 1.4.10

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## CarConnect 1.4.9

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## CarConnect 1.4.8

- 🐛 Sửa lỗi: Lệnh sau wake nghe bằng mic lọc như 1.4.5, gỡ chốt giữ MIC thô (CHƯA ĐO TRÊN XE)

## CarConnect 1.4.7

- 🐛 Sửa lỗi: WAV lên máy chủ đúng file, đủ âm, không âm cuộc gọi, nhãn train đúng (audit 27/11, CHƯA ĐO TRÊN XE)

## CarConnect 1.4.6

- ✨ Mới: Xe chỉ gửi WAV giúp train 2 model + nguồn clip wake mới (CHƯA ĐO TRÊN XE)
- ✨ Mới: Chạy MLP wake kws_v14a ở chế độ BÓNG cạnh kws_v12 (chỉ telemetry, CHƯA ĐO TRÊN XE)
- ✨ Mới: Tầng 2 wake chạy bóng bằng model voice_v9
- ✨ Mới: Đưa Đóng tất cả app xuống cuối và thêm nút Tính năng yêu thích
- ✨ Mới: Floater — tiêu thụ trung bình kWh/100 km trong thẻ năng lượng
- 🐛 Sửa lỗi: Floater: thêm cờ isDoorLockKnown cho ô khoá cửa trên widget nổi
- 🐛 Sửa lỗi: Lọc chuông xi-nhan điện tử cho VAD và RNNoise

## CarConnect 1.4.5

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## CarConnect 1.4.4

- ✨ Mới: Log train wake + ASR — đoạn suýt nổ, mẫu số nổ/giờ, x_mode, đời model ASR
- ✨ Mới: Floater — thẻ năng lượng dưới ô Mở cốp trước + icon frunk
- 🐛 Sửa lỗi: Thẻ năng lượng — làm tròn SOC/km an toàn với NaN/vô cực/số âm

## CarConnect 1.4.3

- ✨ Mới: Gom 15/11 — wake kws_v12 r4 + voice sau #390 + no_speech sau đoạn bỏ (CHƯA ĐO TRÊN XE)
- ✨ Mới: Voice im lặng thì popup báo lý do theo ngữ cảnh + sửa review sau #389
- ✨ Mới: Cỡ chữ toàn app ở Cài đặt → Chung
- ✨ Mới: Nút voice vô-lăng là công tắc — popup đang hiện thì bấm tắt như nút X
- 🐛 Sửa lỗi: Voice bấm mic im 2 s thì tắt im; sai lệnh chỉ ghi "Không đúng lệnh" rồi tắt liền
- 🐛 Sửa lỗi: Telemetry ghi lý do xác minh màn dẫn đường Google Maps hỏng

## CarConnect 1.4.2

- ✨ Mới: Model ASR voice_v9 (ft8a_w75) + R1 + R3' — đời 2, ghim sha256, nâng cấp xe đã cài (KHÔNG merge trước publish)
- ✨ Mới: Nút X huỷ lượt nghe trên popup voice
- 🐛 Sửa lỗi: Clip wake +1 s sau lúc nổ, telemetry nguồn âm/bước nổ, test gác chống tự kích
- 🐛 Sửa lỗi: Giọng nói hiểu câu hỏi trần "quãng đường đi được" sau wake
- 🐛 Sửa lỗi: Giọng nói nhận "bật/tắt rời xe" và "bật/tắt đổ đèo"

## CarConnect 1.4.1

- ✨ Mới: Wake "Hi Geely" đổi sang kws_v7 (ít nổ nhầm hơn) + clip wake 5 s
- ✨ Mới: Widget nổi thêm Mở cốp trước (cốp sau tạm ẩn) và cỡ chữ 5 mức
- 🐛 Sửa lỗi: Khoá cửa báo "chưa rõ" + sạc/ignition đọc mỗi nhịp
- 🐛 Sửa lỗi: Token sai gửi lặp lại chỉ đếm một lần; QR bỏ khoá một lần mỗi cửa sổ
- 🐛 Sửa lỗi: QR ghép đôi bỏ khoá đoán token ở mỗi nhịp, ghim lời gọi bằng guard
- 🐛 Sửa lỗi: Mở QR ghép đôi trên màn xe thì bỏ khoá đoán token

## CarConnect 1.4.0

- 🐛 Sửa lỗi: Nhiet do ngoai troi dong bo o main, 15 phut mot lan; ghi lai REG-GUARD-03
- 🐛 Sửa lỗi: Nạp speed sau tự biên dịch, giảm tải vẽ Cài nhanh, bỏ cổng số P khi cài

## CarConnect 1.3.10

- 🐛 Sửa lỗi: Nhiet do ngoai troi dong bo o main, 15 phut mot lan; ghi lai REG-GUARD-03
- 🐛 Sửa lỗi: Nạp speed sau tự biên dịch, giảm tải vẽ Cài nhanh, bỏ cổng số P khi cài

## CarConnect 1.3.9

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## CarConnect 1.3.8

- 🐛 Sửa lỗi: Thu hẹp khoảng trống đáy toàn bộ màn hình CarConnect sát dock Flyme 112px

## CarConnect 1.3.7

- 🐛 Sửa lỗi: Thu gọn FlymeDockHeight 112dp xóa khoảng trống 56dp dưới màn hình và đồng bộ làm tròn nhiệt độ/pin half-up

## CarConnect 1.3.6

- 🐛 Sửa lỗi: Sửa lệch 1 độ nhiệt độ/1% pin, cập nhật ngoài trời realtime và chặn KWS wake nhầm ở 1.3.3

## CarConnect 1.3.5

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## CarConnect 1.3.4

- ✨ Mới: Cải thiện đường thu mic/DSP/AEC chống sập gain xi-nhan và thêm bộ xuất dữ liệu fine-tune 65M
- ✨ Mới: Tăng tỉ lệ nhận diện khẩu lệnh giọng nói đợt 3
- ⚡ Nhanh hơn: Tối ưu độ mượt 60fps toàn diện và bổ sung baseline-prof.txt cho CarConnect
- 🐛 Sửa lỗi: Khắc phục triệt để các phát hiện audit đợt 2 và đợt 3

## CarConnect 1.3.3

- ✨ Mới: Nâng cấp parseCompound cho câu lệnh kép và bổ sung telemetry comfort
- ✨ Mới: Phiên bản model STT, giữ bản cũ và quay lại được
- ✨ Mới: Lệnh bật/tắt chế độ "Siêu bền bỉ" của pin (chỉ trên xe)
- ✨ Mới: Bộ đo một lệnh do-kho.py + báo cáo HTML, cập nhật skill voice
- ⚡ Nhanh hơn: Tối ưu toàn trình độ trễ nhận lệnh và phản hồi giọng nói đợt 2
- 🐛 Sửa lỗi: Đóng trọn gói 13 thẻ giọng nói, dẫn đường, hội thoại, clip Kokoro v13 và 4 test kho lệnh (#30, #83, #97, #98, #114, #115, #125, #155, #159, #173, #175, #182, #277)
- 🐛 Sửa lỗi: Chống lặp phím media, bảo cố cài đặt/relay, tự nối lại VHAL và sửa giao diện xe (#96, #98, #115, #137, #139, #153, #156, #157, #158, #159, #161, #164)
- 🐛 Sửa lỗi: Giữ nguyên hợp đồng dây bắt buộc, package MicroG gốc và chuyển fallback JAVA_HOME sang merge-gate (#118, #160, #162)

## CarConnect 1.3.2

- ✨ Mới: Bộ thu tín hiệu cốp điện và gương độ trong bản debug
- ✨ Mới: Lượt bấm tay trượt thì xe tự mở tai một lần, khỏi bấm lại
- ✨ Mới: Bảo dưỡng ẩn cả icon Car Connect
- ✨ Mới: "mở camera 4 mắt" mở app AuresEyes
- 🐛 Sửa lỗi: Giọng nói hiểu thêm 5 khuôn câu im có bằng chứng trên kho WAV 1.3.x
- 🐛 Sửa lỗi: GrammarSnap không nói nốt câu cụt, không bịa động từ, không bịa sấy kính
- 🐛 Sửa lỗi: Câu "nhận thời tiết thế nào" (STT đọc nhầm "hiện") không còn bị đáp "chưa có địa điểm"
- 🐛 Sửa lỗi: Hai nhãn tự động đóng băng hành vi 1.3.0 chuyển observe/must_reject

## CarConnect 1.3.1

- **🎙️ "Hi Geely" ít bật nhầm hơn**: xe chỉ thức khi nghe đúng câu "Hi Geely" (kể cả "Hai Geely", "Hey Geely"); không còn thức khi nghe "OK / Hello / Alo Geely", "xe ơi", "này xe". Trên 2.738 lượt ghi thật, số lần xe tưởng là gọi giảm từ 127 xuống 98, và mọi cách đọc "Hi Geely" đã thử vẫn nhận. Nếu thấy xe khó thức dậy hơn trước, hãy báo lại.
- **🅿️ "Chế độ chờ khi rời xe"**: nói "bật/tắt chế độ rời xe" hay "trừ khi rời xe" xe cũng hiểu; câu nghe nhầm "bắt chế độ chờ khi rời xe" nay xe im thay vì bật giữ điện.
- **🪟 Kính và cửa sổ trời**: câu chỉ có con số phần trăm không còn bị hiểu thành lệnh kính; nói "cửa sổ trời / nóc xe" không còn thành lệnh kính hay mở cốp (xe im).
- **⚡ Màn Trạng thái** hiện luồng năng lượng của xe; **nút Play/Pause trên cửa sổ PIP** chỉ điều khiển đúng ứng dụng đang ở PIP.
- **💳 Gói Trọn đời 2.960.000 ₫** (giảm 25% từ 3.950.000 ₫) ở màn kích hoạt.
- **🔬 Bản dev để thu log**: thêm số liệu ẩn để đo CPU lúc chờ gọi và mạng 4G; không đổi cách dùng.

## PhoneConnect 1.6.5

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.6.1

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.6.0

- **🖼️ Quản lý & gửi hình nền động lên xe:** Hỗ trợ gửi hình nền ảnh/video trực tiếp sang màn hình xe, tự chuyển đổi định dạng ảnh trên iPhone và sửa lỗi hiển thị danh sách hình nền động.
- **⚡ Đồng bộ mức tiêu thụ điện (kWh):** Hiển thị lượng điện đã dùng từ mốc sạc gần nhất đồng nhất trên cả Android và iOS.
- **🎁 Dùng thử 7 ngày & ổn định kết nối:** Hỗ trợ kích hoạt dùng thử 7 ngày, tối ưu bộ nhớ khi xử lý ảnh/tệp trên iOS và cải thiện độ ổn định đồng bộ dữ liệu với đầu xe.

## PhoneConnect 1.5.7

- **🖼️ Quản lý & gửi hình nền động lên xe:** Hỗ trợ gửi hình nền ảnh/video trực tiếp sang màn hình xe, tự chuyển đổi định dạng ảnh trên iPhone và sửa lỗi hiển thị danh sách hình nền động.
- **⚡ Đồng bộ mức tiêu thụ điện (kWh):** Hiển thị lượng điện đã dùng từ mốc sạc gần nhất đồng nhất trên cả Android và iOS.
- **🎁 Dùng thử 7 ngày & ổn định kết nối:** Hỗ trợ kích hoạt dùng thử 7 ngày, tối ưu bộ nhớ khi xử lý ảnh/tệp trên iOS và cải thiện độ ổn định đồng bộ dữ liệu với đầu xe.

## PhoneConnect 1.5.6

- ✨ Mới: Ưu tiên hiển thị usedKwh từ mốc sạc trên Android & iOS (#409-s2)

## PhoneConnect 1.5.5

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.5.1

- **🔄 Đồng bộ phiên bản 1.5.1 với đầu xe CarConnect:** Cập nhật danh mục câu lệnh giọng nói mặc định mới nhất (điều hoà theo cảm giác nóng/lạnh, lấy gió trong/ngoài, sấy kính & sấy gương) đồng bộ cùng đầu xe.

## PhoneConnect 1.5.0

- **❄️ Lối tắt (Shortcut) mở điều hoà từ xa:** Ghim nút 1 chạm ngay màn hình chính điện thoại để bật làm mát xe nhanh không cần mở sâu ứng dụng.
- **⚡ Theo dõi tiêu thụ điện năng:** Xem mức tiêu thụ kWh/100 km và tổng lượng kWh đã dùng từ lần sạc gần nhất, đồng bộ trên cả Android và iOS.
- **⏻ Tắt nguồn xe từ xa an toàn:** Gửi lệnh tắt nguồn xe trực tiếp từ điện thoại (xe chỉ thực hiện khi đang ở số P).
- **🌐 Hỗ trợ song ngữ Tiếng Việt & Tiếng Anh:** Chuyển đổi ngôn ngữ linh hoạt, đồng bộ trải nghiệm giữa Android và iOS.

## PhoneConnect 1.4.13

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.12

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.11

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.10

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.9

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.8

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.7

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.6

- ✨ Mới: Shortcut mở điều hoà từ xa

## PhoneConnect 1.4.5

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.4

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.3

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.4.1

- 🐛 Sửa lỗi: Khoá cửa báo "chưa rõ" + sạc/ignition đọc mỗi nhịp
- 🐛 Sửa lỗi: Thông điệp cuối khi cài CarConnect nói đúng
- 🐛 Sửa lỗi: Sau cài CarConnect compile speed đúng thứ tự + dialog → bottom sheet

## PhoneConnect 1.4.0

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.3.10

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.3.9

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.3.8

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.3.7

- 🐛 Sửa lỗi: Thu gọn FlymeDockHeight 112dp xóa khoảng trống 56dp dưới màn hình và đồng bộ làm tròn nhiệt độ/pin half-up

## PhoneConnect 1.3.6

- 🐛 Sửa lỗi: Sửa lệch 1 độ nhiệt độ/1% pin, cập nhật ngoài trời realtime và chặn KWS wake nhầm ở 1.3.3

## PhoneConnect 1.3.5

- 🔄 Cải tiến nhỏ và tăng độ ổn định.

## PhoneConnect 1.3.4

- 🐛 Sửa lỗi: Giữ kênh cập nhật thử nghiệm cho role test và chống giật Home khi sai token
- 🐛 Sửa lỗi: Gia cố ma trận tình huống biên điều hoà và mở xe từ xa
- 🐛 Sửa lỗi: Bỏ qua mở xe khi xe đã mở sẵn và gia cố an toàn điều hoà từ xa

## PhoneConnect 1.3.3

- ✨ Mới: Chỉnh nhiệt độ, mức quạt và làm mát/sưởi nhanh điều hoà từ xa, chống kẹt khoá kênh Cloud 4G
- 🐛 Sửa lỗi: Giữ nguyên hợp đồng dây bắt buộc, package MicroG gốc và chuyển fallback JAVA_HOME sang merge-gate (#118, #160, #162)
- 🐛 Sửa lỗi: Vá lỗ hổng ADB/ECDSA, đua luồng socket, lọc HEIC và đối xứng UI (#151, #128, #160, #161)
- 🐛 Sửa lỗi: Bật desugaring SDK 28, đồng bộ QuickInstall v23, sửa contrast Light và che PII logcat (#157, #160, #162, #163, #164, #118)
- 🐛 Sửa lỗi: Ký A_AUTH đúng giao thức adbd + khoá 524 byte bền, chặn lệnh nguy hiểm tách toán tử, một CarProtocolClient trên iOS
- 🐛 Sửa lỗi: Sửa crash iPad, chọn BT SPP và đối xứng iOS
- 🐛 Sửa lỗi: Các lỗi P2, P3 còn lại của chế độ điều khiển từ xa
- 🐛 Sửa lỗi: Keepalive Cloud không chạy lại sau khi xe từ chối auth, chụp token một lần cho phiên

## PhoneConnect 1.3.2

- 🐛 Sửa lỗi: Cloud 4G giữ được kết nối, tự tìm đúng endpoint của xe

## PhoneConnect 1.3.1

- **🔄 Cập nhật cùng nhịp với CarConnect 1.3.1**: thêm máy tính thời gian sạc và nhắc rút súng sạc (chỉ trên điện thoại); nhắc nhở vẫn huỷ được khi chuông tới muộn; lệnh từ xa iCar không còn báo thành công giả; không còn nối lại bằng mã cũ.

## CarConnect 1.3.0

- **🎵 Ứng dụng nghe nhạc, bản đồ không còn bị xe dọn khi ra nền**: danh sách ứng dụng được xe giữ chạy nền nay lấy từ danh sách Cài nhanh và tự cập nhật theo từng bản CarConnect, nên mọi ứng dụng Cài nhanh (kể cả YouTube Music bản Morphe) không còn bị màn hình chính của xe dọn sau khoảng 30 giây. Sau khi cài bản này, màn hình chính của xe có thể tự khởi động lại một lần. Lưu ý: nếu YouTube Music tự đứng ở trạng thái đang tải giữa bài thì đó là lỗi tải nhạc của chính ứng dụng, bản này chưa sửa phần đó.
- **❄️ "Làm lạnh nhanh" và "làm lạnh thoải mái" bật điều hoà đúng**: trước đây hai lệnh này có thể tắt điều hoà đang mở. Nay xe đọc trạng thái trước và chỉ bật khi điều hoà đang tắt; lệnh "bật điều hòa" khi đã bật cũng không còn làm tắt.
- **🧭 Chỉ đường bằng giọng nói với Waze không còn chạm lung tung lên màn hình**: xe chỉ mở Waze tới địa điểm rồi để Waze tự dẫn đường, không còn bấm các điểm cố định trên màn hình; khi chưa tìm được toạ độ của địa điểm (ví dụ xe không có mạng), Waze chỉ mở ở màn tìm kiếm để bạn tự chọn kết quả. Hộp thoại "Chúc bạn chuyến đi an toàn" của Waze nay do bạn bấm OK.

## CarConnect 1.2.9

- **🎙️ Chờ nghe "Hi Geely" nhẹ máy hơn**: Xe chờ bằng mic thô và chỉ bật bộ lọc ồn khi nghe thấy gọi, nên CPU lúc chờ giảm hơn một nửa trong lần đo trên xe. Nếu thấy xe khó thức dậy hơn trước, hãy báo lại để chỉnh.
- **🎯 Bớt đánh thức nhầm**: Câu "Hi Geely" bị nghe nhầm từ tiếng nói khác giảm khoảng một nửa trong thử nghiệm với kho âm thanh thật.
- **🅿️ Bật/tắt "chế độ chờ khi rời xe" bằng giọng nói**, xe đọc lại kết quả bằng giọng.
- **⚖️ Nói "tắc cân bằng điện tử" hay "hỗ trợ đổ đèo"** xe hiểu đúng; nói "nhà riêng" không còn bị hiểu thành lệnh kính.
- **⏭️ Phím Next/Prev trên vô lăng** chỉ chuyển đúng một bài, không nhảy ba bài như trước.
- **📥 Gỡ ứng dụng từ điện thoại** không còn làm các lệnh sau (nhiệt độ, kính…) phải chờ.
- **⚡ Xe tự tối ưu ứng dụng sau mỗi lần cài** để Maps, YouTube chạy mượt hơn; cài ứng dụng khi bản cũ ký khác thì xe tự gỡ bản cũ rồi cài.

## PhoneConnect 1.2.9

- **🔄 Cập nhật cùng nhịp với CarConnect 1.2.9**: không có thay đổi giao diện.

## CarConnect 1.2.8

- **🗺️ Google Maps trống bản đồ thì xe chỉ cách sửa**: Mở Google Maps từ mục Ứng dụng khi microG chưa đăng nhập tài khoản Google, xe hỏi "Đăng nhập Google" và mở thẳng màn đăng nhập. Chọn "Để sau" rồi bấm mở lần nữa nếu vẫn muốn vào Maps.

## PhoneConnect 1.2.8

- **🔐 Đăng nhập iCar được cất an toàn hơn trên iPhone**: Mã đăng nhập iCar và số điện thoại nay lưu trong Keychain, không còn nằm trong bản sao lưu iCloud. Bản cũ tự chuyển sang, không phải đăng nhập lại. Trên Android không có gì thay đổi.

## CarConnect 1.2.7

- **📦 YouTube và YouTube Music trong Cài nhanh dùng bản Morphe**: Cài xong, xe tự gỡ bản Anddea cũ để khỏi trùng biểu tượng (dữ liệu của bản cũ sẽ mất). Không còn báo "Cần cập nhật" giả cho hai ứng dụng này.
- **📥 Tải ứng dụng bị đứt giữa chừng thì tải lại**: Không còn cài nhầm file tải thiếu.
- **🔑 MicroG chuyển sang bản mới 7.2.1** trong Cài nhanh.
- **🎵 Phím Phát/Tạm dừng trên vô lăng** mở YouTube Morphe trước khi nhạc chưa phát.
- **📶 Điều khiển từ xa qua 4G**: Khi xe không nối được, xe ghi lại lý do để dễ tìm nguyên nhân.
- **📡 Điều khiển từ xa qua 4G tự bật**: Xe có bản quyền là sẵn sàng điều khiển từ xa, không phải vào Cài đặt bật tay; mỗi xe có khoá bí mật riêng, điện thoại vẫn quét mã QR một lần. Không dùng thì tắt ở Cài đặt → Kết nối → "Điều khiển từ xa qua 4G" — xe nhớ lựa chọn này.

## PhoneConnect 1.2.7

- **🔗 Thoát app vẫn giữ kết nối với xe**: Dùng 4G (Cloud), Wi-Fi hay Bluetooth đều giữ kết nối khi bạn ra khỏi app; điện thoại hiện một thông báo thường trực. Nếu xe im lặng quá 10 phút thì tự dừng. Có thể tắt ở công tắc "Tự động kết nối chạy nền" trong Cài đặt.
- **📶 Ghi lại lúc mất kết nối** để tìm nguyên nhân 4G bị rớt.

## CarConnect 1.2.6

- **🎙️ Xe nói đúng việc cần làm khi chia đôi màn hình chờ khởi động lại**: Đã bật chia đôi nhưng chưa khởi động lại đầu xe thì xe nói "Chia đôi màn hình chờ khởi động lại xe", không còn nói "chưa bật chia đôi màn hình" khiến phải bấm kích hoạt lại vô ích.
- **🛠️ Xe nói rõ khi đang ở chế độ bảo dưỡng**: Gọi một ứng dụng đang bị tạm ẩn vì chế độ bảo dưỡng, xe nói "Xe đang ở chế độ bảo dưỡng" thay vì "Đã bỏ qua".

## PhoneConnect 1.2.6

- Cùng số phiên bản với CarConnect, không có thay đổi mới cho điện thoại.

## CarConnect 1.2.5

- **🎙️ Hỏi và ra lệnh ESC / Auto Hold / hỗ trợ đổ đèo bằng giọng**: Xe trả lời trạng thái cân bằng điện tử, Auto Hold, hỗ trợ đổ đèo bằng giọng thu sẵn (19 câu mới cho cả hai giọng), và nghe lệnh bật/tắt cân bằng điện tử, hỗ trợ đổ đèo.
- **❄️ "Làm mát nhanh" / "làm lạnh nhanh"**: Một câu là xe đặt nhiệt độ thấp nhất và quạt mạnh nhất.
- **🌡️ Thẻ nhiệt độ và quạt trên tab Điều hoà theo đúng số của xe**: Không còn kẹt ở số vừa bấm khi xe không đổi giá trị.
- **📷 "Mở / tắt camera 360"**: Mở và đóng đúng camera gốc của xe.
- **🗺️ Dẫn đường Google Maps bằng giọng**: Chỉ báo thành công khi màn dẫn đường đã lên thật.
- **🔄 Màn Cập nhật**: Bản thử nghiệm không còn hiện lại thông báo "có bản mới" trùng với bản đang dùng.
- **🛋️ Cảnh nghỉ ngơi**: Từ chối bật khi xe đang chạy.
- **🔒 Riêng tư**: Clip giọng bị loại không còn gửi tiếng trò chuyện trong cabin lên máy chủ.
- **🛠️ Ổn định hơn**: Sửa các lỗi chia đôi màn hình, ghi nhận sự kiện xe không bị đăng ký hai lần, cầu nối điện thoại không mất tín hiệu kết thúc, trang Cài đặt gọn lại.

## PhoneConnect 1.2.5

- **🧳 Mở cốp sau hỏi xác nhận**: Không còn báo "đã gửi" khi điện thoại đang mất kết nối với xe; các nút tác động lớn chống bấm đúp trong 1 giây.
- **🔗 Kết nối bền hơn**: Dòng dữ liệu rác không bị coi là dữ liệu xe, kết nối được đóng sạch khi mở lỗi.
- **🗑️ Xoá chuyến đi**: Danh sách luôn được làm mới sau mỗi lần xoá.
- **📡 Tìm xe trong mạng nội bộ chạy nền**: Sửa lỗi khiến việc tự tìm xe không hoạt động đúng.
- **📤 Chia sẻ tệp**: Sửa lỗi làm ứng dụng bị thoát khi chia sẻ.

## CarConnect 1.2.4

- **⚡ Trợ lý giọng nói phản hồi nhanh**: Rút ngắn thời gian phản hồi (lệnh điều hòa thực thi nhanh ~100ms); tự động nhận lệnh ngay khi người lái dứt lời và giảm độ trễ xử lý.
- **🎵 Tìm bài hát & Dẫn đường liên tiếp**: Hỗ trợ gọi đổi bài hát liên tục (*"Mở bài Cắt đôi nỗi sầu"* ➔ đổi tiếp *"Mở nhạc Đan Trường"*...) hoặc đổi lộ trình dẫn đường liên tiếp trên Vietmap Live, Google Maps, Waze; giải phóng tài nguyên âm thanh nhanh hơn để sẵn sàng cho lệnh kế tiếp.
- **🎯 Định tuyến ứng dụng thông minh theo ngữ cảnh (Smart Context Routing)**: Trợ lý giọng nói hiểu ý người lái — khi ra khẩu lệnh dẫn đường hoặc nghe nhạc mà không nêu tên app, xe sẽ **tự động ưu tiên thực thi ngay trên ứng dụng đang hiển thị trên màn hình** (dù đang chạy toàn màn hình hay chia đôi); nếu trên màn hình không có app tương ứng nào đang mở, xe mới dùng **ứng dụng mặc định** đã cấu hình trong Cài đặt.
- **🗣️ Bật lại từ khóa "Hi Geely" & Thực thi rảnh tay**: Khôi phục khả năng gọi xe rảnh tay tức thì với mô hình nhận diện siêu nhẹ (<140 KB), phản hồi dưới 50ms. Bãi bỏ các câu hỏi xác nhận rườm rà khi xe đang chạy: khẩu lệnh hạ kính, đổi chế độ thể thao, phanh tái sinh... được thực thi ngay.
- **🪟 Hé kính cửa đối diện thông minh**: Khi mở cửa bên này (cửa tài), xe tự động hạ hé nhẹ kính ở cửa đối diện cùng hàng (kính phụ) để triệt tiêu áp suất nén khí, giúp đóng cửa êm ái như hít và không bị tức màng nhĩ; đóng cửa lại kính tự động kéo kín hoàn toàn. Không lo bụi hay mưa hắt vào người, hỗ trợ 3 mức hé tùy chọn (7%, 10%, 20%).
- **🚗 Khôi phục chuẩn xác chế độ lái (Nhớ chế độ lái)**: Tự động phát hiện xe rơi về mặc định ECU (Comfort) sau khi mở máy, chủ động khôi phục lại đúng chế độ lái Eco/Sport mà người dùng đã lưu trước đó, không còn lo bị trôi cấu hình sau mỗi lần tắt máy.
- **📱 Đa nhiệm chia đôi màn hình 2.0 (Siêu mượt 60 FPS)**: Đang chia đôi 2 app, tắt 1 bên thì app còn lại tự động bung trọn màn hình ngay lập tức, không còn bị kẹt nửa màn hình; giữ vững bố cục chia đôi khi Google Maps dẫn đường; vuốt chia đôi 60 FPS tự căn chuẩn tỷ lệ (30:70, 50:50, 70:30); thêm nút "Reset màn hình" cứu hộ 2 bước an toàn; tự động khôi phục chia đôi khi ứng dụng quay lại từ PiP.
- **🔘 Phím vô-lăng chuyển bài chuẩn xác**: Điều khiển Next / Previous trên vô-lăng chuyển bài mượt mà dứt khoát trên YouTube, YouTube Music, Spotify, SmartTube, không còn bị nhảy cóc 2 bài; khắc phục triệt để lỗi SmartTube bị dừng ở 0:00 và tối ưu luồng chạm tự tránh phím nổi của Spotify.
- **🛡️ Chế độ bảo dưỡng xe (Maintenance Mode)**: Tạm ẩn các ứng dụng bên thứ ba để bảo vệ dữ liệu cá nhân khi giao xe đi bảo dưỡng/rửa xe; trợ lý giọng nói phản hồi thông minh "xe đang bảo dưỡng" khi có người cố tình ra lệnh mở app.
- **🛑 Cập nhật OTA an toàn 2 tầng**: Bảo vệ hệ thống bằng điều kiện an toàn nghiêm ngặt — bản cập nhật tải ngầm tự động nhưng chỉ được phép cài đặt khi xe đang đỗ (về số P hoặc vận tốc 0 km/h), ngăn chặn hoàn toàn nguy cơ gián đoạn khi đang lái xe.
- **📦 Cập nhật danh mục Cài nhanh**: Cập nhật Spotify Premium, YouTube Premium, YouTube Music Premium, Waze, TikTok Lite tối ưu cho màn xe.
- **🔥 Hướng tới trải nghiệm lái xe hạn chế chạm màn hình (Hands-Free Driving)**: Nâng cấp trải nghiệm tiện ích rảnh tay khi di chuyển — hỗ trợ đổi lộ trình dẫn đường liên tục trên **Google Maps, Waze, Vietmap Live** và tìm kiếm phát nhạc trên **YouTube Music, YouTube, Spotify** bằng giọng nói; giảm thiểu tối đa thao tác chạm bấm trên màn hình, giúp các bác tài tập trung quan sát và lái xe an toàn hơn.
- **💡 Cách cập nhật**: Các bác mở ứng dụng CarConnect trên xe ➔ vào Cài đặt ➔ bấm Kiểm tra cập nhật (hoặc nhận file cài trực tiếp từ điện thoại qua ứng dụng PhoneConnect). Chúc các bác luôn có những chuyến đi vui vẻ và an toàn!

## PhoneConnect 1.2.4

- **🪟 Đồng bộ cấu hình tiện ích xe**: Bổ sung công tắc điều khiển Hé kính cửa đối diện và theo dõi trạng thái chế độ lái, nhiệt độ thời gian thực ngay trên điện thoại.
- **🔗 Ghép đôi 1 chạm siêu tốc**: Tự nhận diện và gửi yêu cầu ghép đôi qua Wi-Fi / Bluetooth, xe hiện mã xác nhận 4 số to rõ, chạm "Cho phép" trên màn hình xe là xong.
- **🖼️ Đổi hình nền màn hình xe trực tiếp**: Chọn ảnh từ thư viện điện thoại, tự động chuyển chuẩn tỷ lệ 1920×1080 và đổi ngay trên màn hình xe mà không cần chạm vào xe.
- **🍏 Đồng bộ 100% Android & iOS**: Tách biệt kênh phát hành riêng cho iOS (TestFlight / App Store); tối ưu hóa kết nối Hotspot & Bluetooth SPP bền bỉ, tiết kiệm pin điện thoại tối đa.
- **🔥 Tiện ích giải trí & dẫn đường rảnh tay**: Phối hợp hỗ trợ dẫn đường (Google Maps, Waze, Vietmap Live) và phát nhạc (YouTube Music, YouTube, Spotify), giảm thiểu thao tác bấm trên màn hình khi lái xe.

## CarConnect 1.2.3

- **Thử nghiệm nội bộ (Developer Channel)**: Bản phát hành thử nghiệm kênh Dev v1.2.3(1203).

## PhoneConnect 1.2.3

- **Thử nghiệm nội bộ (Developer Channel)**: Bản phát hành thử nghiệm kênh Dev v1.2.3(1203).

---

## CarConnect 1.2.2

- **Cơ chế cập nhật OTA an toàn (Two-Stage Pipeline)**: Bảo vệ hệ thống xe bằng điều kiện an toàn nghiêm ngặt — bản cập nhật tải ngầm tự động nhưng chỉ được phép cài đặt khi xe đang đỗ (về số P hoặc vận tốc 0 km/h), ngăn chặn hoàn toàn nguy cơ gián đoạn khi đang lái xe.
- **Tối ưu hóa trợ lý giọng nói (Voice Assistant)**: Nâng cấp bộ lọc tiếng ồn cabin, chống nuốt từ khẩu lệnh, đồng thời hoàn thiện phản hồi lệnh điều khiển điều hòa, giải trí và dẫn đường chính xác, tự nhiên.
- **Tự động bảo toàn phiên chia đôi màn hình (Split-Screen & PIP)**: Giữ vững bố cục chia đôi màn hình khi ứng dụng mở chế độ Picture-in-Picture hoặc khi khởi chạy ứng dụng thứ ba.
- **Ổn định kết nối và điều phối phím vô lăng**: Khắc phục hiện tượng nhảy bài hoặc mất bắt phím trên vô lăng cho YouTube, Spotify và Zing MP3.

## PhoneConnect 1.2.2

- **Tách biệt và tối ưu kênh cập nhật iOS**: Hỗ trợ phiên bản riêng cho iPhone qua App Store & TestFlight, đảm bảo đồng bộ hoàn hảo với hệ sinh thái xe mà không bị lệch nhịp phê duyệt kho ứng dụng.
- **Tăng tốc phản hồi lệnh điều khiển từ xa**: Giảm thiểu độ trễ kết nối TCP :44700 và Bluetooth SPP khi gửi lệnh điều hòa, mở cốp và kiểm tra thông tin xe.
- **Bảo toàn trạng thái đa nhiệm & giao diện**: Đồng bộ 100% logic hiển thị và giao diện người dùng theo chuẩn CarConnect v1.2.2 trên xe.
- **Two-Stage Safe OTA Integration (EN)**: Coordinated safe update checks ensuring in-car installation only triggers when parked.
- **iOS Independent Channel & Stability (EN)**: Dedicated release track for iOS TestFlight / App Store with optimized remote command responsiveness.

## CarConnect 1.2.1

- **Nút bài tiếp / bài trước trên vô-lăng**: YouTube chuyển bài trở lại. Spotify, YouTube Music và SmartTube vẫn chỉ nhảy một bài.
- **Không còn bảng nổi khi điện thoại nối hoặc ngắt.** Trạng thái điện thoại nằm ở thanh trên.
- **Bảo toàn chế độ chia đôi màn hình khi ra lệnh dẫn đường Google Maps**: Khắc phục triệt để lỗi Google Maps tự động bung ra toàn màn hình và phá vỡ phiên chia đôi khi người lái ra lệnh chỉ đường bằng giọng nói. Google Maps giờ đây cập nhật lộ trình mới mượt mà và luôn giữ đúng vị trí nửa màn hình bên cạnh các ứng dụng khác (YouTube, Spotify...).
- **Kích hoạt phím Next / Prev trên vô lăng khi phát YouTube**: Khắc phục lỗi nút chuyển bài (Next) và lùi bài (Previous) trên vô lăng không phản hồi khi đang xem YouTube hoặc YouTube ReVanced / Morphe. Xe tự động điều hướng tín hiệu phím nhạc tới đúng trình phát YouTube trên màn hình xe.
- **Tối ưu hóa và chống nhảy bài kép (double-skip)**: Hoàn thiện cơ chế điều khiển phím phương tiện, bảo vệ các ứng dụng nghe nhạc trực tuyến (Spotify, Zing MP3, SmartTube, YouTube Music) luôn chuyển bài mượt mà chuẩn xác.

## PhoneConnect 1.2.1

- **Đồng bộ điều khiển phương tiện với đầu xe**: Nâng cấp khả năng đồng bộ trạng thái phát nhạc và video từ màn hình xe (YouTube, Spotify, Zing MP3...), phản hồi điều khiển chuyển bài (Next / Previous) và tạm dừng mượt mà, tức thì.
- **Tối ưu hóa kết nối & phản hồi lệnh từ xa**: Cải thiện độ ổn định kết nối Wi-Fi/Hotspot và Bluetooth SPP, giảm thiểu độ trễ khi gửi lệnh bật/tắt điều hòa, khóa cửa và điều chỉnh chế độ lái.
- **Bảo toàn trạng thái đa nhiệm**: Đồng bộ hóa hiển thị và các thao tác điều khiển tương thích hoàn toàn với bản cập nhật CarConnect 1.2.1 trên xe.
- **Nâng cao hiệu năng & tiết kiệm pin**: Tinh chỉnh các tiến trình lắng nghe socket ngầm, giúp ứng dụng duy trì kết nối bền bỉ với xe mà không làm nóng máy hay hao pin điện thoại.
- **Vehicle Media Control Sync (EN)**: Seamlessly sync media playback state (YouTube, Spotify, Zing MP3...) from the car screen with responsive Next/Previous and Play/Pause controls.
- **Remote Commands & Connectivity Optimization (EN)**: Enhanced Wi-Fi Hotspot & Bluetooth SPP connection stability, minimizing latency for remote HVAC, door lock, and driving mode controls.
- **Multitasking State Parity (EN)**: Full compatibility and UI state parity with the CarConnect 1.2.1 update on your car.
- **Battery & Performance Boost (EN)**: Optimized background socket listeners for reliable connectivity without overheating or excess phone battery consumption.

## CarConnect 1.2.0

- **Khắc phục triệt để lỗi trợ lý giọng nói tự kích hoạt khi đàm thoại & tối ưu nhận diện "Hi Geely"**: Nâng cấp thuật toán lọc từ khoá KWS tầng 2, loại bỏ hoàn toàn hiện tượng xe tự động bật "Đang nghe..." khi người ngồi trong xe nói chuyện đời thường, đồng thời hỗ trợ đầy đủ các biến âm lướt nhẹ khi người lái nói ở âm lượng đàm thoại bình thường mà không cần hét lớn.
- **Cải tiến trợ lý giọng nói chuyển chế độ lái Eco linh hoạt**: Mở rộng nhận diện tự nhiên hàng loạt biến thể khẩu lệnh chuyển sang chế độ tiết kiệm năng lượng ("đổi sang eco", "thay đổi sang chế độ eco", "chuyển sang lái tiết kiệm", "đổi chế độ tiết kiệm"...), phản hồi tức thì và chính xác.
- **Nâng cấp kho ứng dụng Cài nhanh**: Cập nhật nguồn tải tốc độ cao và ổn định cho Waze Mod và YouTube Morphe phiên bản mới nhất, tự động nhận diện gói ứng dụng tương đương và kiểm tra điều kiện cài đặt MicroG thông minh.
- **Tối ưu hóa độ ổn định toàn hệ thống**: Hoàn thiện cơ chế cấp phép dùng thử và tinh chỉnh hiệu năng đa nhiệm trên màn hình xe.

## PhoneConnect 1.2.0

- **Đồng bộ phiên bản 1.2.0 với xe**: Đồng bộ toàn diện hệ thống điều khiển và danh mục ứng dụng cài nhanh mới nhất với màn hình xe.
- **Cải thiện kết nối và trải nghiệm người dùng**: Tối ưu hóa phản hồi lệnh điều khiển từ xa và nâng cao độ mượt mà khi tương tác.

## CarConnect 1.1.9

- **Tự động toàn màn hình khi tắt 1 ứng dụng chia đôi**: Khi đang chia đôi 2 ứng dụng, nếu tắt 1 ứng dụng thì ứng dụng còn lại tự động bung ra toàn màn hình ngay lập tức, không còn bị kẹt nửa màn hình.
- **Khắc phục lỗi ứng dụng mở mới bị hiển thị dạng cửa sổ nổi**: Tự động dọn dẹp sạch sẽ các vùng cửa sổ chia đôi cũ, giúp ứng dụng mở mới từ màn hình chính luôn hiển thị trọn vẹn toàn màn hình.
- **Kéo vạch chia đôi siêu mượt mà 60 FPS**: Tối ưu hóa phản hồi cảm ứng mượt mà khi di chuyển vạch chia đôi, tích hợp cơ chế tự động căn chỉnh thông minh vào các tỷ lệ chuẩn (30:70, 50:50, 70:30), bảo vệ trải nghiệm xem video và bản đồ không bị gián đoạn.
- **Thêm nút "Reset màn hình" trên bảng tiện ích nổi**: Hỗ trợ xử lý nhanh các tình huống kẹt cửa sổ, khôi phục giao diện xe về trạng thái chuẩn với cơ chế chạm 2 bước xác nhận an toàn chống bấm nhầm khi đang lái xe.

## PhoneConnect 1.1.9

- **Đồng bộ phiên bản 1.1.9 với đầu xe**: Nâng cao độ ổn định kết nối và đồng bộ trạng thái hiển thị nhiều cửa sổ với hệ thống xe.

## CarConnect 1.1.8

_(Bỏ số 1.1.7 để nhảy lên 1.1.8 đồng bộ cùng phiên bản PhoneConnect 1.1.8 = mã 1108.)_

- **Nhận diện giọng nói "Hi Geely" siêu nhẹ và tức thì**: Tích hợp mô hình nhận diện từ khóa chuyên dụng mới siêu nhẹ (chỉ ~140 KB), phản hồi cực nhanh dưới 50ms, bảo vệ tuyệt đối bản quyền.
- **Tiết kiệm pin và giải phóng tải phần cứng xe**: Tối ưu gom khung âm thanh 160ms giúp giảm 50% số lần xử lý và khóa luồng nền chạy trên lõi phụ, giữ màn hình xe luôn mượt mà 60 FPS khi đang dẫn đường bản đồ.
- **Không nuốt âm, không rụng chữ**: Bộ đệm âm thanh thông minh 2 giây lưu trọn vẹn giọng nói khi ra lệnh liền mạch "Hi Geely mở điều hòa 24 độ", xe hiểu ngay không cần ngắt quãng.
- **Bảo mật tệp và chống lỗi nguồn điện**: Cơ chế lưu trữ nguyên tử chống hỏng tệp khi tắt mở xe đột ngột, phân quyền bảo mật cấp hệ thống chống sao chép trái phép.

## PhoneConnect 1.1.8

- **Đồng bộ toàn diện với hệ thống xe bản 1.1.8**: Tối ưu kết nối điều khiển xe từ xa qua mạng nội bộ Hotspot và Bluetooth SPP ổn định cao.
- **Tối ưu trải nghiệm điều khiển tức thì**: Cải tiến hàng đợi lệnh điều hòa, kính cửa và chế độ lái, tự động gửi lại khi vừa nối lại xe.

## CarConnect 1.1.6

- **Ghép đôi 1 chạm với điện thoại**: popup toàn màn hình "<máy> muốn ghép đôi · mã XXXX — Từ chối / Cho phép"; chỉ nhận qua Wi‑Fi/Bluetooth, 1 yêu cầu/lúc, khoá 5 phút sau 3 lần từ chối.
- **Hình nền từ điện thoại đổi ngay trên màn hình xe** (trước đây launcher Flyme bỏ qua ảnh chưa đăng ký): ô hình nền của CarConnect trong bộ sưu tập ROM — đăng ký 1 lần (chạm "Áp dụng" trên xe), sau đó mọi ảnh gửi lên tự chuyển 1920×1080 và áp ngay, không chạm.
- **Bộ nhận dạng giọng nói tải về có tiến độ rõ ràng**: xe nâng cấp từ bản 1.0.x phải tải lại bộ nhận dạng tiếng Việt (56 MB). Nay màn Giọng nói và Cài đặt ➔ Cập nhật hiện % đang tải, nói rõ "xe chưa có mạng" thay vì "thử lại sau ít phút", có nút Tải lại; mất mạng giữa chừng thì lần sau tải tiếp, không tải lại từ đầu.
- **Gọi "Hi Geely" nhận nhiều giọng hơn**: xe từng bác oan cách gọi của khách (nghe thành "hi gi li"); nay nhận đúng và không còn báo "Lệnh không chính xác" khi bạn vừa gọi xong chưa kịp ra lệnh.
- **Nói câu có ngắt vẫn hiểu trọn**: "máy lạnh … hai lăm độ" (ngắt giữa chừng) nay đặt đúng 25 °C thay vì chỉ bật điều hoà.
- **Lấy gió trong / gió ngoài giữ đúng trạng thái**: nói "gió ngoài" khi xe đã gió ngoài không còn bị lật ngược; thêm cách nói "mở tuần hoàn", "đóng gió trong".
- **Sấy gương** đọc/ghi đúng kênh xe (bản trước có thể lỗi im lặng).
- **Cập nhật ứng dụng không còn chặn khi xe đang chạy**; bản tải dở được giữ lại tới khi cài xong.
- Kỹ thuật: thêm số đo tải bộ nhận dạng, lượt gọi Hi Geely được chấp nhận/bác, và lưu mẫu 2 giây mỗi lần gọi (khi bật "gửi mẫu giọng nói") để huấn luyện bộ nhận gọi tên tiếng Việt.

## PhoneConnect 1.1.7

_(Bỏ số 1.1.6: mã 1106 đã public dưới tên 1.1.5; tên nhảy lên 1.1.7 = mã 1107.)_

- **Ghép đôi 1 chạm** (cả Android lẫn iOS): không cần quét QR khi đã nối Wi‑Fi/Bluetooth — bấm "Ghép đôi 1 chạm", xe hiện hộp xác nhận to với mã 4 số, chạm "Cho phép" trên xe là xong. QR vẫn giữ để ghép từ xa.
- Hình nền: chọn ảnh trong danh sách trên xe → hộp xem trước "Đặt hình nền này ngay" (iOS giống Android); xe đổi ngay, app đánh dấu đúng ảnh đang dùng. Ảnh chụp dọc không còn bị xoay ngang.
- iOS: hết 2 khối trắng thừa cuối trang Nhạc & Hình nền; các hộp xác nhận trên trang con hiện đúng chỗ.
- Ra lệnh khi chưa nối được xe: lệnh được xếp hàng và tự gửi khi nối lại (lệnh kính/khoá cửa chỉ giữ 5 phút để an toàn).
- Đồng bộ mã lệnh với xe bản 1.1.6.
- **Chế độ lái & hồi năng: chạm là đổi ngay**, không còn hộp thoại hỏi lại trên điện thoại (chỉ ra lệnh bằng giọng nói xe mới hỏi).
- Nút nào xe báo chưa đọc được tín hiệu sẽ có dòng nhắc, lệnh vẫn được gửi (không khoá nút).
- Quét mã QR: mã sai hoặc đã hết hạn nay báo ngay và cho quét tiếp, không còn đứng im; rung nhẹ khi quét trúng.
- Giờ "Đỗ lúc" giữ đúng thời điểm đỗ, không còn bị cập nhật liên tục khi xe đứng yên.
- Mở khoá cửa: vì lý do an toàn xe chỉ nhận mở khoá bằng chìa/tay nắm cửa (đo thật 19/09) — bấm trong app nay chỉ nhắc, không gửi lệnh; thêm nút "Đã khóa / Mở khóa" rõ ràng ở Điều khiển.
- iPhone: xe đổi mạng/đổi IP nay tự tìm lại (trước phải mở lại app); hết hiện tượng rớt nối 35 giây sau khi ra nền; giờ "Đỗ lúc" không còn bị ghi đè khi mất Wi‑Fi tại chỗ đỗ.
- Cloud 4G (iPhone): sửa phiên cũ hết hạn vẫn mở kênh thứ hai chen phiên mới.
- Xoay màn hình không còn mất trang đang mở; xoá bản ghi sổ bảo dưỡng phải xác nhận.
- **iPhone (đồng bộ 100 % với Android)**: gửi nhạc/hình nền lên xe chạy được (trước đây xe luôn từ chối); kết nối Cloud 4G tự nối lại sau khi rớt; báo rõ khi xe từ chối token và có nút "Quét QR ngay"; Kho ứng dụng & Cài nhanh cài thật (tải, kiểm chữ ký/SHA, đẩy lên xe, báo đúng kết quả), quản lý ứng dụng trên xe đủ Ẩn/Hiện/Mở/Gỡ; ảnh chọn từ Photos, xem thumbnail, nghe thử nhạc; gửi tệp lớn không còn tốn RAM và có tiến độ thật; kiểm tra cập nhật iOS an toàn (xác minh chữ ký, ép cập nhật khi cần) và mở đúng TestFlight; app luôn tiếng Việt; token bảo mật lưu trong Keychain.

## CarConnect 1.1.5

- **🗺️ Google Maps tích hợp tối ưu mượt mà 60 FPS**: Tự động chuyển sang chế độ 2D siêu nhẹ, tắt toà nhà 3D và giao thông nặng nề, xoay theo hướng xe và tắt hiệu ứng chuyển động toàn hệ thống ngay khi cài đặt — phản hồi tức thì 0ms, không còn lag giật.
- **🎧 YouTube Music & Spotify chạy ngầm bất tử**: Nghe nhạc xuyên suốt cả chuyến đi! Chuyển sang app khác hoặc ẩn xuống nền xe không bao giờ bị hệ thống tự động tắt nhạc giữa chừng như trước.
- **📱 Chia đôi màn hình vừa dẫn đường vừa nghe nhạc**: Thoải mái mở song song Vietmap Live / Google Maps bên cạnh YouTube / Spotify. Nhạc vẫn phát ngầm liên tục, đặc biệt xe tự động giảm nhỏ âm lượng nhạc thông minh mỗi khi có thông báo tốc độ hoặc cảnh báo phạt nguội.
- **🔘 Phím nổi đa năng tiện ích (Quick Floater)**: Nút nổi thông minh kéo thả mọi vị trí trên màn hình. Đang xem bản đồ chỉ cần chạm nhẹ là chỉnh ngay chế độ lái (Sport/Comfort/Eco), mức hồi năng, quạt gió điều hoà hoặc tắt đen màn hình nghỉ ngơi mà không cần bấm thoát ra ngoài.
- **🎵 Phím vô-lăng chuyển bài chuẩn xác**: Nút chuyển bài tới/lui trên vô-lăng nhận diện hoàn hảo với YouTube Music, YouTube và Spotify — bấm một nấc đổi đúng một bài, không còn bị nhảy cóc 2 bài liên tiếp (Spotify gói Free không hỗ trợ lùi bài do giới hạn từ app).
- **🗣️ Xác nhận giọng nói rảnh tay**: Khi xe hỏi lại để xác nhận an toàn (hạ kính, đổi chế độ lái lúc đang chạy), xe sẽ tự động mở mic chờ nghe. Các bác chỉ cần nói tự nhiên "có" / "phải" / "dạ" hoặc "không" / "hủy" mà không cần bấm lại nút nói trên vô-lăng.
- **🧭 Mở app & bản đồ thông minh hơn**: Nói "khởi động YouTube" xe hiểu là mở app (không còn bị nghe nhầm thành đóng app); nói "mở maps" mở đúng bản đồ (không mở nhầm VTV Go); nói "mở nhạc YouTube" mở chuẩn YouTube Music; lệnh chia đôi màn hình ("chia hai ứng dụng Google Maps và YouTube") nhận diện mượt mà kể cả khi có từ đệm.
- **📍 Google Maps giữ định vị GPS ổn định**: Không còn hiện tượng mất vị trí, đứng yên chấm xanh sau mỗi lần tắt / bật lại máy xe.
- **🛡️ Ổn định hệ thống**: Trợ lý giọng nói hoạt động bền bỉ, không còn bị ngắt đột ngột mỗi khi xe tự động đổi giao diện sáng / tối (khi bật đèn pha hoặc vào hầm).
- **🔤 Tên ứng dụng hiển thị chuẩn**: Toàn bộ ứng dụng đều hiển thị tên tiếng Việt rõ ràng, dễ nhìn, không còn hiện mã gói kỹ thuật (com.google...).
- **💡 Cách cập nhật**: Các bác mở ứng dụng CarConnect trên xe ➔ vào Cài đặt ➔ bấm Kiểm tra cập nhật (hoặc nhận file cài trực tiếp từ điện thoại qua ứng dụng PhoneConnect). Chúc các bác luôn có những chuyến đi vui vẻ và an toàn!

## PhoneConnect 1.1.5

- Đồng bộ mã lệnh và tối ưu Google Maps trực tiếp trong APK, gỡ bỏ các nút bấm thừa và tinh chỉnh giao diện mượt mà.

## CarConnect 1.1.4

- **YouTube Music & Spotify chạy ngầm không bị tắt**: Nhạc phát xuyên suốt, chuyển app hay ẩn xuống nền không bao giờ bị hệ thống ngắt giữa chừng.
- **Chia đôi màn hình vừa dẫn đường vừa nghe nhạc**: Vừa mở Vietmap Live / Google Maps vừa mở YouTube / Spotify song song, âm thanh phát liền mạch không ngắt quãng (tự động giảm nhỏ tiếng nhạc khi có cảnh báo giao thông/phạt nguội).
- **Phím nổi đa năng (Widget nổi Quick Floater)**: Nút nổi thông minh kéo thả trên màn hình, chạm là chỉnh nhanh chế độ lái, mức hồi năng, quạt gió điều hoà, hoặc tắt đen màn hình mà không cần thoát bản đồ.
- **Phím chuyển bài trên vô-lăng đã chạy với YouTube Music, YouTube và Spotify** — bấm tiến/lùi là đổi bài, không nhảy hai bài. (Spotify gói Free không cho lùi bài — giới hạn của Spotify.)
- **Xe hỏi lại thì cứ nói "có" / "phải" / "dạ"**: câu hỏi xác nhận (mở kính, đổi chế độ lái khi đang chạy) nay đứng yên chờ bạn trả lời và xe tự mở mic — không phải bấm nút nói nữa. Muốn hủy thì nói "không" hoặc "hủy".
- **Hiểu đúng hơn khi mở app**: "khởi động YouTube" không còn bị hiểu thành đóng app; "mở maps" không còn mở nhầm VTV Go; "mở / nghe nhạc YouTube" mở YouTube Music; "mở Google Maps", "mở YouTube Music" mở đúng bản đang cài trên xe.
- **Chia đôi màn hình bằng giọng nói dễ tính hơn**: "chia hai ứng dụng Google Maps *và* YouTube" mà xe nghe chệch chữ nối ("là", "rồi", "qua"…) vẫn hiểu.
- **Google Maps không còn mất định vị sau khi tắt/bật xe**: xe tự bật lại cài đặt vị trí mỗi lần khởi động (chỉ khi trên xe có cài Maps).
- **Chọn kênh Ổn định / Thử nghiệm không còn tự tải bản mới** — chạm ô kênh chỉ để xem, muốn tải thì bấm "Tải về & cài đặt". Nút "Kiểm tra cập nhật" vẫn tải và cài luôn như cũ.
- **Trợ lý giọng nói không còn tắt đột ngột** khi màn hình xe đổi sáng/tối (lỗi của bản 1.1.3).
- Tên ứng dụng hiện đúng tên người đọc được, không còn hiện tên kỹ thuật kiểu "com.google…".
- Ghi chú: tính năng gọi "Hi Geely" **vẫn đang tắt** như bạn đã tắt trước đó; bản này chưa có nút bật/tắt (đang bổ sung), muốn đổi thì báo để chỉnh từ máy tính. Ghi chú của bản 1.1.3 nói bản đó bật lại là chưa đúng.

## PhoneConnect 1.1.4

- Bản đồng bộ số hiệu với xe. Không có thay đổi nào trên điện thoại.

## CarConnect 1.1.3

- **Xe không còn tự ý làm việc khác khi nghe nhầm**: nói "mở cốp xe" từng bị hiểu thành "mở chốt xe",
  "dừng sạc" từng thành "dừng phát" (tắt nhạc). Nay gặp những câu này xe **im và hỏi lại** thay vì
  làm bừa. Mở rộng cho cả các câu về tốc độ, độ sáng, khử sương và giờ giấc.
- **"Sấy kính" hiểu lại bình thường**: bản thử trước đó vô tình chặn nhầm chính câu này.
- **"Xác nhận" và "chốt cửa" không còn bị nghe nhầm** sang chuyện sạc pin / cốp xe.
- **Micro không còn bị bỏ quên khi bấm nói lúc xe đang khởi động**: trước đây nếu thả nút nói sớm
  trong lúc xe chưa sẵn sàng, micro có thể ở trạng thái mở ngầm. Nay luôn được đóng đúng lúc.
- **Xe thôi chỉnh chế độ lái / hồi năng lượng lúc đang ngủ**: mỗi lần khởi động hoặc thức giấc, xe
  từng thử ghi lại các thiết lập này kể cả khi máy chưa nổ — vừa không có tác dụng vừa tốn điện.
  Nay chỉ làm khi xe thật sự sẵn sàng; lúc anh ngồi trong xe chưa nổ máy thì vẫn chỉnh được như cũ.
- **Nút "Tối ưu Google Maps cho đầu xe"**: chỉnh sẵn Maps cho màn hình xe (bỏ nghiêng 3D và lớp giao
  thông cho đỡ giật). Bấm trong Cài đặt → Màn hình & hệ thống, hoặc tự chạy sau khi cài Maps.
- **Có bộ nhận dạng "Hi Geely" mới, nhẹ hơn cho máy** — nhưng tính năng nghe gọi tên vẫn **ĐANG TẮT**
  vì trước đó anh đã tắt trong Cài đặt; bản cập nhật KHÔNG tự bật lại lựa chọn đó. Muốn dùng thì bật ở
  hiện CHƯA có nút bật/tắt nào trên xe lẫn trên điện thoại (xem mục 1.1.4).
  (Đính chính 16/09: câu ở bản phát hành đầu ghi nhầm là "bản này bật lại" — sai, xem mục 1.1.4.)

## PhoneConnect 1.1.3

- **Quét QR ghép đôi xong là dùng được ngay**: trước đây sau khi quét, thẻ cài đặt vẫn trỏ về địa chỉ
  xe cũ nên hay báo lỗi kết nối cho tới khi mở lại app.
- **Nút "Tối ưu Google Maps cho đầu xe"** trong màn Ứng dụng, chỉnh Maps trên xe ngay từ điện thoại.
- Nhiệt độ điều hòa chỉnh từ điện thoại dùng chung giới hạn với xe (17–32 °C), không còn lệch.

## CarConnect 1.1.2

- **"Điều hòa mát nhất" không còn bị hiểu thành nóng nhất**: xe khách 14/09 nói câu này, xe đặt 32 °C
  và đọc "Nhiệt độ 32 độ"; "bật điều hòa mức thấp nhất" từng thành quạt MẠNH NHẤT, "làm nóng nhanh"
  từng thành bật lạnh. Nay xe không bao giờ đảo mát ↔ nóng, thấp ↔ cao khi phải đoán câu gần đúng
  (im rồi hỏi lại còn hơn làm ngược), và có sẵn các câu "điều hòa/máy lạnh mát nhất, lạnh nhất,
  mức thấp nhất, làm ấm nhanh".
- **Lạnh nhất là 17 °C (mức "Lo" của xe), không phải 16**: bản cũ gửi 16 nên xe từ chối và báo "Đã bỏ
  qua" (7 lượt trên xe khách 14/09). Nói "mười sáu độ" xe vẫn hiểu và đặt 17; điện thoại/màn hình xe
  cũng không cho chỉnh dưới 17.
- "Chuyển sang chế độ comford" (xe nghe sai chữ cuối của comfort) nay hiểu lại như bản 1.0.67, vẫn hỏi
  xác nhận trước khi đổi chế độ lái.

## CarConnect 1.1.1

- **Giọng nói sau khi cập nhật không còn "Đang xử lý…" hàng phút**: 1.1.0 đổi sang mô hình nhận
  dạng mới nên xe khách phải tải lại (~vài phút); trong lúc tải, bản cũ để việc tải chiếm luôn
  luồng xử lý giọng nói — bấm nói là treo tới khi tải xong (đo trên xe khách 14/09: 5,6 phút).
  Nay tải chạy luồng riêng; tải lỗi (xe vừa boot chưa có Wi-Fi) tự thử lại giãn dần 30 s → 10 phút
  và tải ngay khi có mạng trở lại — cả mô hình chính lẫn mô hình "Hi Geely".
- **Hết toast "Vui lòng kết nối điện thoại với xe bằng cáp dữ liệu USB…" khi bấm nút nói trên
  vô-lăng**: toast này của phần mềm CarPlay trong xe, app nay tự tắt riêng toast của phần mềm đó
  lúc khởi động (CarPlay/Android Auto vẫn dùng bình thường, chỉ mất mấy toast phụ như "Đã kết nối").
- **Chưa có mô hình nhận dạng (đang tải sau cập nhật) thì xe báo "Đang tải model nhận dạng giọng nói, chưa nghe
  được"** và KHÔNG tạm dùng nhận dạng đám mây thay thế (chủ xe chốt 14/09) — giọng nói trong cabin không bay lên
  máy chủ trong lúc chờ; chọn "Trực tuyến" trong Cài đặt thì vẫn dùng đám mây như cũ.
- Lượt nói đầu tiên ngay sau khi app khởi động không còn chờ bảng kéo câu dựng xong (tối đa 2,5 s
  rồi dùng câu nghe thô).
- **Điều khiển từ xa qua 4G nay ký từng lệnh**: xe chỉ nhận lệnh có chữ ký đúng khoá relay, gửi
  trong vòng 5 phút và không lặp lại — kẻ lạ vào được kênh cũng không giả được điện thoại của bạn.
  **Phải cập nhật CẢ xe lẫn PhoneConnect lên 1.1.1**; điện thoại bản cũ sẽ nhận thông báo
  "Cập nhật PhoneConnect để dùng điều khiển từ xa".
- **Khoá relay phải đủ mạnh**: nhập khoá ngắn hơn 16 ký tự hex thì xe từ chối và báo rõ; nút sinh
  khoá / mã QR nay tạo khoá 32 ký tự.
- **Cài app, tắt máy, đóng mọi ứng dụng, sửa kho câu lệnh từ điện thoại luôn cần mã bảo vệ (QR)**
  kể cả khi công tắc "Yêu cầu token" đang tắt — lệnh điều hoà, kính, cửa… vẫn như cũ.
- Kho câu lệnh giọng nói tải từ điện thoại không còn nhận được lệnh nguy hiểm (gỡ app, tắt máy…).
- **Bản cập nhật phải có chữ ký của chủ dự án**: xe chỉ tải bản mới khi danh mục cập nhật (GitHub
  hoặc máy chủ) mang chữ ký đúng khoá; ai chiếm được máy chủ hay kho GitHub cũng không ép được xe
  cài bản lạ. Thiếu chữ ký thì xe im, không tải.
- **Gọi "Hi Geely" rồi nói lệnh một hơi nay nhận đúng** ("hi geely giảm quạt gió" trước đây bị
  bỏ vì xe tưởng thiếu câu gọi).
- **Xe hỏi "mở kính lái?" mà bạn nói "đóng đi" thì xe hỏi lại**, không còn hiểu là đồng ý rồi hạ
  kính; câu trả lời ngược chiều lần hai thì xe bỏ qua.
- **"Mở cả bốn cửa" / "mở 4 cửa" = hạ bốn kính** (chủ xe chốt 13/09); kho câu lệnh tự cập nhật
  các câu đã đổi nghĩa dù xe đã lưu bản cũ.
- **Cửa sổ hỏi-đáp không còn nghe nhầm chuyện trong cabin**: sau khi xe hỏi "đi đâu?", câu nói
  không gọi xe / không bấm nút sẽ không bị coi là điểm đến; hết giờ bấm nút thì câu hỏi cũng đóng.
- **Chia đôi màn hình không rơi về kiểu docked** trên xe đã bật freeform (kiểu docked từng làm
  treo hệ thống khi đang chạy 12,6 km/h); app bản đồ không bao giờ bị ép tắt khi thử lại.
- **Tự cập nhật bền hơn**: cài thất bại không còn tải lại 12,7 MB vô hạn (giãn dần, tối đa 3
  lần/ngày); không tự hạ cấp âm thầm; cài ngầm xong không đè màn hình khi xe đang chạy.
- **Kết nối điện thoại**: đứt mạng im lặng 10 phút mới coi là mất kết nối (trước 30 s dễ rớt khi
  xe qua vùng sóng yếu); nhập sai mã bảo vệ 5 lần trong 1 phút thì khoá 5 phút theo máy gửi;
  mỗi máy tối đa 4 kết nối; app hệ thống (bản đồ, SystemUI…) không bị tắt/gỡ từ xa.
- **Riêng tư**: đoạn ghi âm chỉ được lưu khi bạn bấm nút nói (không còn lưu lượt gọi "Hi Geely"
  kèm câu chuyện trước đó); công tắc "Gửi mẫu giọng nói để cải thiện" trong Cài đặt › Giọng nói —
  mặc định tắt; vị trí xe gửi kèm nhật ký nay làm tròn ~1 km.
- **Watchdog không còn tự khởi động lại xe khi bạn chủ động tắt hết module** (tưởng nhầm là
  tiến trình chết); bộ đếm crash không bị đồng hồ xe nhảy giờ làm sai; nút vô-lăng chỉ xử lý đúng
  phím đã cấu hình, bấm liên tiếp có trần.
- **Giữ chế độ lái / hoàn năng lượng lúc xe ngủ**: cổng "xe ngủ + màn tắt" nay hoạt động thật
  (bản cũ đọc trạng thái sai tiến trình nên không bao giờ chặn) — hết loạt lỗi ghi lúc 2–4 giờ
  sáng; ECU từ chối thì thôi, không ghi lặp 9–24 lần mỗi lần thức; ghi VHAL treo quá 0,8 s tự bỏ.
- Chữ trong app và tài liệu nói đúng hành vi: kính điều khiển từ floater/điện thoại đi thẳng,
  không hỏi lại (chủ xe chốt 13/09) — cẩn thận khi xe đang chạy.
- **Xe không còn gửi tiếng cabin lên máy chủ khi không ai gọi** (14/09): trước đây mỗi lượt xe tự
  nghe mà không ra chữ vẫn tải đoạn ghi âm và ghi nhật ký như một lệnh (30/43 lượt trong 24 giờ
  đầu bản 1.1.0 là tiếng ồn cabin); nay chỉ lượt bấm nút / gọi "Hi Geely" mới được ghi, và lượt
  tự nghe rỗng không ngắt nhạc.
- Thức xe không còn kích hoạt hai lần trong cùng một nhịp (nhịp canh 60 s chạy trùng lúc xe vừa
  thức); trạng thái "muốn giữ chế độ lái" chốt một lần khi hẹn, không đọc lại lúc áp.
- Cổng kết nối điện thoại bền hơn: lỗi tạm thời khi nhận kết nối không làm chết cổng 44700 / 8876;
  điện thoại ngắt trước khi gửi mã không bị tính là nhập sai; kết nối treo lúc gửi bị cắt sau 10 s
  thay vì kẹt cả nhịp tim; tối đa 8 kết nối đang chờ mã.
- Nhật ký lỗi gửi máy chủ đếm lại từ đầu mỗi bản (không mang số cũ từ bản trước); sự kiện kích
  hoạt mã không còn kèm tên chủ mã.

## CarConnect 1.1.0

- **Gọi "Hi Geely" đánh thức xe trở lại**: từ bản 11/09 xe chỉ nghe bằng bộ nhận từ khoá mới nên
  câu gọi quen thuộc không còn tác dụng. Nay xe nghe lại bằng đúng cách đã chạy ổn trước đây, bộ
  nhận từ khoá chỉ là lớp cộng thêm; gọi xong xe không mở phiên nghe hai lần.
- **Không đẩy tiếng trong cabin lên đám mây khi rảnh**: khi xe đang ở chế độ nhận dạng trực tuyến,
  lúc không ai gọi xe thì micro không gửi gì ra ngoài.
- **Xe tự báo tình trạng bộ nhận từ khoá** trong nhật ký để lần sau nếu "Hi Geely" không ăn, biết
  ngay là do đâu.
- **Bản 1.0.67/1.0.68 trên các xe khác có tiếng lại**: gói giọng đọc bị mất trên máy chủ từ 08/09
  khiến xe chỉ kêu "bíp" — đã đưa lại, không cần cập nhật app cũng có tiếng.

## CarConnect 1.0.81

- **Xe không còn tự đoán mức quạt khi nghe không rõ**: trước đây có lúc bạn nói một câu không hề
  nhắc con số nào mà xe vẫn tự đặt quạt về mức 1 hoặc mức 3. Nay nghe không rõ thì xe im, không
  đoán bừa.
- **"Giảm độ sáng" nay đúng là giảm sáng**: trước đây câu này làm màn hình **tắt đen hoàn toàn**,
  che cả bản đồ và camera lùi. Nay màn chỉ giảm còn 30 % và vẫn dùng được. Muốn tắt hẳn thì nói
  "tắt màn hình" như cũ.
- **Nhận lệnh nhanh hơn rõ rệt**: đo trên xe khi bấm nút nói, thời gian máy giải mã giảm khoảng
  một nửa.
- **Không còn mất lệnh khi bạn nói câu dài**: câu dài mà máy giải mã hơi lâu thì trước đây bị bỏ
  luôn dù đã nghe đúng; nay xe chờ thêm một chút để trả lời bạn.
- **"Tắt TV Go" nay đóng đúng ứng dụng** thay vì có lúc mở nó lên.

## CarConnect 1.0.79

- **Bấm nút micro ngắt lời xe tức thì (Barge-In)**: khi xe đang nói phản hồi, người lái bấm nút mic trên vô-lăng xe sẽ im lặng ngay và lắng nghe trọn vẹn câu lệnh mới, không bị nuốt âm nửa giây đầu và nhạc không tự ý phát át tiếng người lái.
- **Triệt tiêu hiện tượng đơ CPU khi chạm nút**: bấm nút nhanh hoặc tiếng click cơ học không còn làm nghẽn CPU hay làm tắt nhầm micro.
- **Tránh kích hoạt nhầm**: các câu nói thông thường như "ghi lý do" không còn kích hoạt nhầm tính năng giọng nói.
- **Tối ưu kho dữ liệu**: dọn sạch và đồng bộ dữ liệu kiểm thử thực tế giúp ứng dụng nhẹ hơn và phản hồi ổn định hơn.

## PhoneConnect 1.1.2

- **Xe từ chối vì thiếu mã bảo vệ thì có nút "Quét QR ngay"** (cài APK, đẩy tệp) — không còn phải tự
  mò vào Cài đặt để ghép mã; chụp màn hình xe không còn đòi mã.
- Màn Điều hoà: nhiệt độ thấp nhất chỉnh được là **17 °C** (mức "Lo" của xe) — trước cho kéo xuống 16
  nhưng xe không nhận.
- Máy ảo/thử nghiệm: banner "Có bản cập nhật mới" giả không còn tự bật (chỉ khi bật cờ thử).

## PhoneConnect 1.1.1

- **Điều khiển từ xa qua 4G ký từng lệnh** — cần CarConnect 1.1.1 trên xe; xe bản cũ sẽ hiện
  "Xe chưa cập nhật" trong lịch sử lệnh.
- **Khoá relay**: chỉ lưu khi đủ 16 ký tự hex trở lên, gõ sai định dạng là báo đỏ ngay dưới ô nhập.
- Gỡ lối cài thử ẩn khỏi bản phát hành; tắt sao lưu token/khoá relay lên đám mây của Android.
- **Bản cập nhật phải có chữ ký của chủ dự án** (như CarConnect 1.1.1): danh mục thiếu/sai chữ ký
  thì app không tải; tự cập nhật luôn đòi mã SHA của file APK.
- **Chuyển sang kênh Dev không còn báo "có bản mới" rồi cài thất bại** khi kênh đó chưa có bản
  cao hơn bản đang cài.
- Tra địa chỉ hành trình gửi toạ độ làm tròn ~100 m và giãn cách ≥1 giây khi phải dùng máy chủ
  ngoài; lệnh gửi qua 4G lúc mạng đứt báo lỗi ngay thay vì im lặng.
- Chữ dưới thanh kính: "Kính đi thẳng, không hỏi lại — cẩn thận khi xe đang chạy."
- Kênh 4G: xe trả 3 dòng liên tiếp không qua xác minh chữ ký thì điện thoại ĐÓNG kênh và rơi về
  Wi-Fi/Bluetooth, không giữ kết nối "đã nối" mà bỏ mọi dòng; kho ứng dụng (Cửa hàng) chỉ nhận
  danh mục có chữ ký, như bản cập nhật.

## PhoneConnect 1.1.0

- Đồng bộ theo bản CarConnect 1.1.0. Không có thay đổi nào ở phía điện thoại.

## PhoneConnect 1.0.66

- Đồng bộ theo bản CarConnect 1.0.80. Không có thay đổi nào ở phía điện thoại.

## PhoneConnect 1.0.64

- Bản đồng bộ số hiệu tương thích với ứng dụng trên xe. Không có thay đổi về tính năng hay giao diện.

## CarConnect 1.0.78

- **Sửa nghe nhầm nguy hiểm**: nói "mở cửa sổ" trước đây có lúc bị hiểu thành **mở khoá cửa xe**,
  "mở cốp trước" thành mở cốp sau. Nay khi câu ngắn có thể là phần đầu của một câu dài hơn thì xe
  chờ nghe hết câu. Nói hai lệnh "phát ..." sát nhau cũng không còn gõ lẫn từ khoá cũ vào lượt sau.
- **Tôn trọng lựa chọn tắt micro**: ai đã tắt "nghe liên tục" thì cập nhật xong xe vẫn giữ nguyên
  là tắt. Bản trước lỡ bật lại mà không hỏi — nay không còn.
- **Nghe trọn câu hơn**: không nuốt tiếng đầu khi nói liền tay, và câu ghép như "bật điều hoà và
  đóng kính" tách được thành hai lệnh.
- **Nghe không rõ thì nói rõ lý do**: thay vì im lặng, xe cho biết đang quá ồn, giọng quá nhỏ, hay
  chưa nghe được câu nào.
- **Gọi "Hi Geely" không cần chạm**: xe lắng nghe từ khoá đánh thức liên tục, mặc định bật. Muốn
  xe chỉ nghe khi bấm nút thì tắt mục nghe liên tục trong Cài đặt giọng nói.

## PhoneConnect 1.0.63

- Bản đồng bộ số hiệu với ứng dụng trên xe. Không có thay đổi nào về tính năng hay giao diện.

## CarConnect 1.0.76

- **Chuẩn hóa đa ngôn ngữ toàn diện**: 100% tài nguyên giao diện tiếng Việt & tiếng Anh khớp nhau hoàn hảo.
- **Nâng cấp giao diện điều khiển**: Tối ưu hoá thanh TopBar, thanh Dock Flyme Auto OEM và các thẻ điều khiển trạng thái xe.
- **Tiện ích và cập nhật OTA**: Cải thiện thông báo tiến trình tải và cập nhật phiên bản mới trực quan trên màn hình xe.

## PhoneConnect 1.0.61

- **Chuẩn hóa đa ngôn ngữ song ngữ**: Hoàn thiện 100% giao diện tiếng Việt và tiếng Anh cho tất cả các màn hình điều khiển.
- **Giao diện thẻ cập nhật & nhật ký**: Tối ưu độ tương phản chế độ tối (Dark mode) và làm mới danh mục nhật ký hành trình.
- **Thao tác nhanh mượt mà**: Nâng cấp trải nghiệm điều khiển cửa, kính xe, cốp trước và sổ theo dõi bảo dưỡng điện tử.

## CarConnect 1.0.69

- **Nút nổi truy cập nhanh**: một nút tròn luôn nổi trên màn hình, chạm là ra bảng điều khiển
  nhanh. Kéo thả tự dính mép, tự mờ đi khi không dùng, và tự chọn được những chức năng muốn hiện.
- **Quản lý nhạc & hình nền từ điện thoại**: xem, nghe thử, xoá nhạc và ảnh nền trên xe ngay trên
  điện thoại; đặt hình nền hoặc để xe tự đổi ảnh luân phiên.
- **Điều hoà thêm hướng gió**: chọn thổi mặt, thổi chân, mặt và chân, hay sấy kính. Có thêm chế độ
  **đảo gió tự động** — cứ 90 giây xe tự luân phiên mặt và chân cho đều hơi mát.
- **Mở cốp trước, mở khoá cốp sau** bằng giọng nói hoặc từ điện thoại.
- **Ghép đôi điện thoại bằng mã QR**: khỏi gõ tay địa chỉ IP và mã kết nối. Mã chỉ sống 2 phút rồi
  tự hết hạn cho an toàn.
- **Chế độ bảo dưỡng 1 chạm**: ẩn hết nút nổi và biểu tượng tuỳ biến trước khi mang xe đi bảo hành,
  xong bấm một lần là trả lại y như cũ.
- **Trợ lý hỏi đáp** (mặc định TẮT, bật trong Cài đặt): bấm giữ nút nói rồi hỏi một câu hỏi thật,
  xe trả lời. Nghe nhầm câu lệnh thì xe vẫn nói "chưa hiểu" chứ không trả lời bừa.
- **Tự cập nhật ngầm**: xe tự kiểm tra bản mới 30 phút một lần và chỉ cài khi đã đỗ, không cần mở
  ứng dụng. Thêm phím nhạc trên vô-lăng và biểu tượng nhiệt độ pin trên thanh trạng thái.

## PhoneConnect 1.0.54

- **Quản lý nhạc & hình nền trên xe**: xem danh sách, nghe thử ngay trên điện thoại, xoá bớt, gửi
  bài mới lên xe, đặt ảnh nền hoặc bật tự đổi ảnh luân phiên.
- **Quét mã QR trên xe để ghép đôi**: không phải gõ tay địa chỉ IP, cổng hay mã kết nối nữa.
- **Mất sóng không mất lệnh**: lệnh bấm lúc rớt kết nối được xếp hàng và tự gửi lại khi nối lại được.
- **Nhắc cập nhật rõ ràng hơn**: có bản bắt buộc thì hiện hẳn hộp thoại kèm lý do, không để lỡ.
- Điều khiển thêm hướng gió điều hoà, đảo gió tự động, mở cốp trước và mở khoá cốp sau.

## CarConnect 1.0.65

- **Nghe chính xác hơn**: tắt bộ lọc tiếng ồn và bỏ ràng buộc từ khoá của bản trước — hai thứ này
  đo lại trên kho ghi âm thật thì làm xe nghe **tệ hơn**, và từng khiến xe làm sai lệnh.
- **Hết lỗi đóng nhầm cửa kính**: nói "đóng kính tài lái" trước đây xe đóng **toàn bộ** kính còn lại.
- Nói "tắt tiếng cảnh báo" không còn bị hiểu thành **tắt WiFi**.
- Nói hụt câu kiểu "mở ứng dụng nhé" không còn bị hiểu thành **đóng hết ứng dụng**.
- **Xe đang chạy không còn bị chặn lệnh nào**: chia đôi màn hình, mở 2 ứng dụng, đóng ứng dụng…
  đều làm được khi đang lái. Vẫn hỏi lại trước khi chỉnh kính, chế độ lái và phanh tái sinh.
- Mở bài hát trên YouTube nay ra **thẳng trang kết quả tìm kiếm** thay vì chỉ mở app.

## PhoneConnect 1.0.50

- Đồng bộ theo bản xe mới; không đổi tính năng trên điện thoại.

---

## CarConnect 1.0.59

- Tự hé kính khi mở cửa: **nay chạy được thật**. Trước đây bật công tắc mà kính không bao giờ hạ,
  vì app hiểu sai mã trạng thái cửa của đầu xe nên tưởng cửa lúc nào cũng đang mở.
- Mức hé đổi từ 5% sang **7%** — mô-tơ kính từ chối mọi lệnh dưới 7%, đặt 5% là kính đứng im.
- Công tắc gộp còn **một dòng cho cả 4 cửa** thay vì 4 dòng riêng.
- Gạt công tắc trên màn hình xe nay **hiện sang điện thoại ngay**, không phải đợi kết nối lại.
- Lệnh kính báo kết quả trung thực hơn: trước đây có lúc báo "đã đóng kín" trong khi kính vẫn hở.

## PhoneConnect 1.0.44

- Màn *Cài đặt xe*: mục tự hé kính gộp còn **một dòng cho cả 4 cửa**.
- Không còn gạt được công tắc khi chưa kết nối xe — trước đây gạt xong nó tự nhảy về chỗ cũ.
