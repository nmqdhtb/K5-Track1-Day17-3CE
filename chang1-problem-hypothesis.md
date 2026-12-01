# Chặng 1 — Problem Hypothesis Brief

> Mọi nội dung dưới đây là **giả thuyết**, chưa phải fact về user.

**Case đã chọn:** Case 3 — Ví điện tử: Chuyển tiền bằng một câu

---

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

**Solution directive (nguyên văn):**
Trên ví điện tử có ô "Nói hoặc gõ". Người dùng gõ hoặc nói một câu, ví dụ "chuyển 200 nghìn cho Lan tiền cơm hôm qua". AI dùng câu đó, danh bạ và lịch sử chuyển tiền để: 1. Nhận ra người nhận. 2. Điền số tiền và lời nhắn. 3. Hiện màn xác nhận đã điền sẵn. 4. Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.

**Phần đang mô tả giao diện / feature / công nghệ:** ô "Nói hoặc gõ", nhập bằng giọng nói, "AI hiểu câu lệnh", màn xác nhận điền sẵn, PIN/vân tay.

**Capability trung tính:**
Giúp người dùng chuyển đúng số tiền cho đúng người, với ít công sức hơn hiện tại, và vẫn giữ quyền kiểm tra trước khi tiền rời tài khoản.

> Ghi chú: bản nháp đầu ("tạo lệnh chuyển tiền theo ý định của người dùng") vẫn ngầm giả định cách làm là *diễn đạt ý định → máy tạo lệnh*. Bản trên bỏ giả định đó, để mở các hướng khác (VD: không cần nhập gì vì người nhận gửi yêu cầu thanh toán).

**Cách triển khai được giao có phải cách duy nhất không?** Không. Cùng capability có thể đạt được bằng: danh sách người nhận gần đây/yêu thích, QR, link yêu cầu thanh toán, chia bill… (xem Solution Parking Lot).

---

## 2. Change — Chuỗi thay đổi được kỳ vọng

**Solution → User diễn đạt ý định bằng một câu thay vì điền từng trường → User chỉ rà soát và xác nhận lệnh đã điền sẵn → Giao dịch xong nhanh hơn, ít bỏ dở, không sai → Outcome**

Outcome kỳ vọng (team chỉ *ảnh hưởng* được): người dùng chuyển tiền P2P trên ví thường xuyên hơn, ít bỏ dở/trì hoãn, ít chuyển nhầm.

**Các thay đổi được kỳ vọng:**

1. **Thay đổi khả năng:** Người dùng có thể tạo lệnh chuyển tiền mà không cần nhập riêng từng trường thông tin.
2. **Thay đổi hành vi:** Người dùng chuyển từ tìm kiếm người nhận và nhập liệu thủ công sang diễn đạt ý định, kiểm tra và xác nhận lệnh chuyển tiền.
3. **Thay đổi kết quả:** Người dùng hoàn thành giao dịch nhanh hơn, với ít thao tác và công sức hơn, đồng thời duy trì độ chính xác của giao dịch.

**Output vs outcome:**
- *Output (team tạo ra):* ô nhập câu lệnh, lệnh chuyển tiền điền sẵn.
- *Outcome (team chỉ ảnh hưởng):* user thực sự đổi thói quen, tin lệnh điền sẵn, giao dịch nhanh/đúng hơn.

**Giả định ngầm trong chuỗi (cần lộ ra):**
- Luồng chuyển tiền hiện tại *đủ chậm/phiền* để user muốn đổi cách làm.
- Phần tốn công nằm ở **nhập liệu** (tìm người, gõ số tiền), không nằm ở chỗ khác (biết số tiền, xin số tài khoản, nhớ phải trả).
- User **tin** lệnh do máy điền đủ để chỉ liếc qua rồi xác nhận — nếu họ vẫn soát lại từng trường thì thời gian không giảm.
- User sẵn sàng nói to số tiền/tên người ở nơi công cộng.

**Nếu user không thay đổi hành vi** (vẫn bấm vào danh sách gần đây như cũ) → feature tồn tại nhưng outcome không xảy ra.

---

## 3. Actor — Các nhóm người liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Người gửi** (người trả lại tiền) | Trả lại phần tiền cho bạn bè/người thân sau chi tiêu chung, gửi tiền cho gia đình | Mất công tìm người/xin STK, nhập liệu; quên trả; sợ chuyển nhầm | Trả nhanh, đúng, không bị nhắc |
| **Người nhận** (VD: "Lan" — người đã ứng tiền trước) | Đã trả trước cho cả nhóm, chờ mọi người trả lại | Phải nhắc nợ (ngại), phải đối soát ai đã trả, nhận sai số tiền | Nhận đủ tiền sớm, không phải đi nhắc |
| **Người dùng lớn tuổi / ít rành công nghệ** | Chuyển tiền cho con cháu, người thân | Thao tác nhiều bước dễ sai, phải nhờ người khác | Tự làm được |
| **Ví điện tử / ngân hàng** | Vận hành luồng chuyển tiền | Giao dịch bỏ dở, user chuyển sang app khác, chi phí tra soát/khiếu nại chuyển nhầm | Tăng tần suất giao dịch, giảm chi phí hỗ trợ |
| **CSKH** | Xử lý yêu cầu hoàn tiền / chuyển nhầm | Ca khó, khó thu hồi | Ít ca hơn |

**Actor nhóm chọn để điều tra trước:** Người gửi — người trẻ/đi làm thường xuyên trả lại tiền chi tiêu chung (ăn uống, đi chơi) cho bạn bè qua ví/app ngân hàng.

**Vì sao chọn nhánh này:** Đây là người trực tiếp dùng solution và là người phải đổi hành vi để outcome xảy ra; tiêu chí tuyển của case (đã chuyển tiền cho bạn bè/người thân trong 7 ngày) cũng nhắm đúng nhóm này nên dễ tìm interviewee. **Lưu ý:** người nhận ("Lan") có thể mới là người chịu pain chính (phải nhắc nợ, đối soát) — giữ làm nhánh dự phòng, kiểm tra qua Pain Hypothesis B.

---

## 4. Situation & Job

**Chuỗi:**
- *Tình huống bắt đầu:* Đi ăn trưa/tối với bạn bè hoặc đồng nghiệp, một người trả hết hóa đơn.
- → *User muốn hoàn thành:* trả lại đúng phần của mình cho người đã ứng tiền, sớm, để sòng phẳng.
- → *Hiện tại làm như thế nào:* mở app ngân hàng/ví → tìm người nhận trong danh sách gần đây, hoặc nhắn Zalo xin STK/QR → chọn ngân hàng → nhập số tiền (có khi phải tự chia bill) → gõ nội dung → xác thực.
- → *Điểm bắt đầu gặp vướng mắc (giả thuyết):* người nhận không có sẵn trong lịch sử; không biết chính xác phần mình là bao nhiêu; lúc đó đang bận nên để "lát nữa".

**Mô tả Situation & Job:**
Khi vừa đi ăn chung và một người bạn đã trả trước toàn bộ hóa đơn, người dùng đang cố trả lại đúng phần tiền của mình cho người đó bằng cách mở app ngân hàng/ví, tìm hoặc xin số tài khoản, tự nhập số tiền và nội dung rồi xác thực.

**JTBD Hypothesis:**
Khi tôi vừa được bạn trả hộ một khoản chi chung, tôi muốn trả lại đúng phần của mình cho đúng người ngay lúc còn nhớ, để có thể giữ sòng phẳng mà không mất công hay để bạn phải nhắc.

> Job này vẫn tồn tại nếu bỏ AI và ví điện tử khỏi bối cảnh (thời tiền mặt người ta vẫn phải "trả lại tiền cơm").

---

## 5. Pain — Các cách giải thích cạnh tranh

**Pain Hypothesis A — Ma sát nhập liệu:**
Khi cần trả lại tiền chi chung cho bạn, người gửi gặp khó khăn trong việc hoàn tất chuyển khoản nhanh vì phải qua nhiều bước thủ công (tìm/xin số tài khoản, chọn ngân hàng, gõ số tiền và nội dung), dẫn đến việc trì hoãn "lát chuyển", có lúc quên hẳn, hoặc nhập sai.

**Pain Hypothesis B — cách giải thích cạnh tranh — Nhớ và chốt khoản nợ, không phải thao tác chuyển:**
Khi cần trả lại tiền chi chung cho bạn, người gửi gặp khó khăn trong việc trả đúng và đúng lúc vì không chắc phần mình là bao nhiêu và không có gì nhắc họ sau khi rời bàn ăn (còn thao tác chuyển khi đã mở app thì đủ nhanh nhờ danh sách gần đây/QR), dẫn đến trả muộn, trả lệch số tiền, và người ứng tiền phải ngại ngùng đi nhắc.

> Nhánh phụ đã cân nhắc (park lại): **C — Sợ chuyển nhầm**: user soát lại nhiều lần, chụp màn hình gửi xác nhận vì lo trùng tên/sai số 0. Nếu interview cho thấy lo lắng này nổi bật, sẽ quay lại.

**Giả thuyết nhóm chọn để điều tra trước:** **A**

**Lý do chọn:** A là giả định cốt lõi mà solution directive đang đặt cược (bỏ bước nhập liệu sẽ tạo giá trị). Nó cũng dễ bị bác bỏ nhất: nếu user kể rằng việc chuyển cho bạn bè chỉ mất vài giây vì người nhận luôn nằm trong danh sách gần đây, thì A sai và nhóm phải chuyển sang B. Interview vẫn sẽ có câu hỏi để phát hiện tín hiệu của B (trì hoãn vì chưa biết số tiền, bị nhắc nợ).

---

## 6. Evidence — Điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | Kể được một lần cụ thể trong 7 ngày qua: trả lại tiền cho ai, khoản gì, lúc nào | Không nhớ lần nào gần đây; chủ yếu chuyển cho chính mình / trả hóa đơn, không phải bạn bè |
| **Pain có ý nghĩa** | Mô tả được bước làm họ mất thời gian (xin STK, chọn ngân hàng, nhập số); có lần bỏ dở giữa chừng | Mở app → chọn người gần đây → nhập số → xong trong ~15–20 giây, không thấy phiền gì |
| **Workaround tồn tại** | Lưu STK bạn bè trong ghi chú, chụp QR lưu album, nhờ bạn gửi QR qua Zalo, gom nhiều khoản rồi chuyển một lần | Không có workaround nào — vì không có gì cần né |
| **Consequence tồn tại** | Từng quên trả, bị bạn nhắc, chuyển nhầm người/nhầm số phải đi xin lại tiền | Không có hậu quả gì ngoài vài giây chậm |
| **Pattern có lặp** | Xảy ra hàng tuần (ăn trưa văn phòng, đi chơi nhóm); lần trước đó cũng tương tự | Chỉ xảy ra một lần, hiếm khi chuyển cho bạn bè |
| **(Tín hiệu cho B)** | Trì hoãn vì chưa biết phần mình bao nhiêu / chờ người kia báo số; có người dùng app chia bill hoặc nhóm chat để chốt | Số tiền luôn rõ ngay tại bàn, không bao giờ cần nhắc |

---

## 7. Chốt Problem Hypothesis và park solution

**Problem Hypothesis nhóm mang sang Chặng 2:**
Những người thường xuyên trả lại tiền chi chung cho bạn bè/đồng nghiệp (ít nhất vài lần mỗi tháng) gặp ma sát đáng kể khi chuyển khoản vì phải tìm hoặc xin số tài khoản và nhập thủ công số tiền, nội dung; ma sát này khiến họ trì hoãn, đôi khi quên trả hoặc nhập sai.

**Điều gì phải đúng để giả thuyết đứng vững:**
- Việc trả lại tiền cho bạn bè xảy ra thường xuyên (hàng tuần), không phải thi thoảng.
- Một phần đáng kể các lần chuyển rơi vào người nhận *không* có sẵn trong danh sách gần đây, hoặc có các bước nhập liệu mà user thấy phiền.
- Ma sát đó dẫn tới hành vi quan sát được: trì hoãn, quên, bỏ dở, nhập sai — không chỉ là "hơi lâu".

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
- Đa số interviewee chuyển cho bạn bè trong vài giây qua danh sách gần đây/QR và không có workaround hay hậu quả nào → bác bỏ A.
- Lý do trì hoãn/quên là do **chưa biết số tiền** hoặc **không có gì nhắc**, chứ không phải do thao tác → chuyển sang B.
- Pain chính rơi vào **người nhận** (phải nhắc nợ, đối soát) chứ không phải người gửi → đổi actor.
- Nỗi lo lớn nhất là **chuyển nhầm** chứ không phải tốc độ → chuyển sang nhánh C.

**Solution Parking Lot:**

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | Chuyển tiền bằng một câu nói/gõ (directive gốc) | AI |
| 2 | Người ứng tiền gửi **yêu cầu thanh toán / link trả tiền** cho từng người, người gửi chỉ cần bấm xác nhận | Không AI |
| 3 | **Chia bill trong nhóm**: một người nhập tổng tiền, app tự tính phần mỗi người và nhắc người chưa trả | Không AI |
| 4 | Chụp hóa đơn → tự đọc món và gợi ý phần của từng người | AI |
| 5 | Danh sách **người nhận yêu thích** + mẫu chuyển tiền lặp lại (VD: "tiền cơm trưa" với số tiền mặc định) | Không AI |
| 6 | Hiển thị ảnh đại diện/tên chủ tài khoản rõ ràng + cảnh báo khi số tiền bất thường để tránh chuyển nhầm | Không AI |
