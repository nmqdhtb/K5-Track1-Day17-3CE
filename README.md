# Lab Ngày 17 — Từ ý tưởng tính năng đến câu hỏi phỏng vấn

Danh sách thành viên: xem [TEAM.md](TEAM.md). Ghi chép, bản ghi và transcript từng buổi phỏng vấn: xem thư mục [interview/](interview/).

---

## 1. Case đã chọn

**Case 3 — Ví điện tử: Chuyển tiền bằng một câu**

**Solution directive nguyên văn:**
> Trên ví điện tử có ô **“Nói hoặc gõ”**. Người dùng gõ hoặc nói một câu, ví dụ *“chuyển 200 nghìn cho Lan tiền cơm hôm qua”*. AI dùng câu đó, danh bạ và lịch sử chuyển tiền để:
> 1. Nhận ra người nhận.
> 2. Điền số tiền và lời nhắn.
> 3. Hiện màn xác nhận đã điền sẵn.
> 4. Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | Người dùng gõ hoặc nói một câu lệnh chuyển tiền |
| **Input** | Câu lệnh, danh bạ, lịch sử chuyển tiền |
| **AI action** | Hiểu câu lệnh, chọn người nhận, điền số tiền |
| **Output** | Lệnh chuyển tiền đã điền sẵn |
| **User control** | Người dùng xem lại và xác nhận trước khi chuyển |

**Người phù hợp để phỏng vấn (theo đề bài):** trong bảy ngày gần đây đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng.

---

## 2. Problem Hypothesis Brief

> Mọi nội dung dưới đây là **giả thuyết trước khi phỏng vấn**, chưa phải sự thật về người dùng. Bản đầy đủ nằm ở [chang1-problem-hypothesis.md](chang1-problem-hypothesis.md).

### Solution — Capability trung tính
- **Capability trung tính:** Giúp người dùng chuyển đúng số tiền cho đúng người, với ít công sức hơn hiện tại, và vẫn giữ quyền kiểm tra trước khi tiền rời tài khoản.
- "Nói hoặc gõ một câu" chỉ là một cách triển khai; cùng capability có thể đạt được bằng nhiều cách khác không cần AI (xem *Solution Parking Lot* bên dưới).

### Change — Chuỗi thay đổi được kỳ vọng
`Solution (ô nói/gõ)` → `User diễn đạt ý định bằng một câu thay vì điền từng trường` → `User chỉ rà soát và xác nhận lệnh đã điền sẵn` → `Giao dịch xong nhanh hơn, ít bỏ dở, không sai` → `Outcome: chuyển tiền P2P thường xuyên hơn, ít trì hoãn và ít chuyển nhầm`

- **Output (nhóm tạo ra):** ô nhập câu lệnh, màn hình xác nhận đã điền sẵn.
- **Outcome (nhóm chỉ ảnh hưởng được):** người dùng thực sự đổi thói quen, tin lệnh điền sẵn, chuyển nhanh và đúng hơn.
- **Giả định ngầm cần kiểm tra:** (1) luồng hiện tại đủ phiền để người dùng muốn đổi; (2) điểm phiền nằm ở **bước nhập liệu**, không nằm ở chỗ khác; (3) người dùng đủ tin máy để chỉ rà soát nhanh rồi xác nhận; (4) người dùng sẵn sàng nói thông tin giao dịch ở nơi công cộng.

### Actor — Các nhóm người liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| **Người gửi** *(người chuyển trả tiền)* | Trả lại phần tiền chi chung cho bạn bè/người thân | Mất công tìm/xin STK, nhập liệu; quên trả; sợ chuyển nhầm | Trả nhanh, đúng, không bị nhắc |
| **Người nhận** *(người đã trả trước)* | Đã trả trước cho cả nhóm, chờ mọi người trả lại | Ngại đi nhắc nợ, phải đối soát ai đã trả, nhận sai số tiền | Nhận đủ tiền sớm, không phải đi đòi |
| **Người lớn tuổi / ít rành công nghệ** | Chuyển tiền cho con cháu, người thân | Thao tác nhiều bước dễ sai, phải nhờ người khác | Tự thực hiện được |
| **Ví điện tử / ngân hàng** | Vận hành luồng chuyển tiền | Giao dịch bỏ dở, tốn chi phí tra soát khi chuyển nhầm | Tăng tần suất giao dịch, giảm chi phí hỗ trợ |
| **Nhân viên CSKH** | Xử lý khiếu nại, chuyển nhầm | Ca khó, khó thu hồi tiền | Giảm số ca hỗ trợ |

- **Actor chọn điều tra trước:** **Người gửi** (người trẻ/đi làm thường xuyên trả lại tiền chi chung cho bạn bè), vì đây là người trực tiếp dùng tính năng và phải đổi hành vi để outcome xảy ra. *Nhánh dự phòng:* **người đã trả trước** có thể mới là người chịu pain chính — giữ để kiểm tra qua Giả thuyết B.

### Situation & Job
- **Mô tả Situation & Job:** Khi vừa đi ăn chung và một người bạn đã trả trước toàn bộ hóa đơn, người dùng đang cố trả lại đúng phần tiền của mình cho người đó bằng cách mở app ngân hàng/ví, tìm hoặc xin số tài khoản, tự nhập số tiền và nội dung rồi xác thực.
- **JTBD Hypothesis:** Khi tôi vừa được bạn trả hộ một khoản chi chung, tôi muốn trả lại đúng phần của mình cho đúng người ngay lúc còn nhớ, để có thể giữ sòng phẳng mà không mất công hay để bạn phải nhắc.

### Pain — Các cách giải thích cạnh tranh
- **Pain Hypothesis A (Ma sát nhập liệu):** Khi cần trả lại tiền chi chung cho bạn, người gửi gặp khó khăn trong việc hoàn tất chuyển khoản nhanh vì phải qua nhiều bước thủ công (tìm/xin STK, chọn ngân hàng, gõ số tiền và nội dung), dẫn đến trì hoãn "lát chuyển", có lúc quên hẳn hoặc nhập sai.
- **Pain Hypothesis B — cách giải thích cạnh tranh (Nhớ và chốt khoản nợ):** Khi cần trả lại tiền chi chung cho bạn, người gửi gặp khó khăn trong việc trả đúng và đúng lúc vì không chắc phần mình bao nhiêu và không có gì nhắc sau khi rời bàn ăn (còn thao tác chuyển đã đủ nhanh nhờ danh sách gần đây/QR), dẫn đến trả muộn, trả lệch số và người ứng tiền phải ngại ngùng đi nhắc.
- *(Nhánh phụ để dành)* **C — Sợ chuyển nhầm:** người dùng phải soát kỹ nhiều lần vì lo trùng tên hoặc gõ sai số 0.
- **Giả thuyết chọn điều tra trước:** **A**, vì đây là giả định cốt lõi mà solution directive đang đặt cược và cũng dễ bị bác bỏ nhất (nếu người dùng chuyển cho bạn chỉ mất vài giây thì A sai).

### Evidence — Bảng kiểm chứng trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
| :--- | :--- | :--- |
| **Situation có thật** | Kể được một lần cụ thể trong 7 ngày qua: trả lại tiền cho ai, khoản gì, lúc nào | Không nhớ lần nào gần đây; chủ yếu chuyển cho chính mình / trả hóa đơn, không phải bạn bè |
| **Pain có ý nghĩa** | Mô tả được bước mất thời gian (xin STK, chọn ngân hàng, nhập số); có lần bỏ dở giữa chừng | Mở app → chọn người gần đây / quét QR → nhập số → xong trong vài giây, không thấy phiền |
| **Workaround tồn tại** | Lưu STK bạn bè trong ghi chú, chụp QR lưu album, nhờ bạn gửi QR qua Zalo, gom nhiều khoản chuyển một lần | Không có workaround nào vì không có gì cần né |
| **Consequence tồn tại** | Từng quên trả, bị bạn nhắc, chuyển nhầm người/nhầm số phải xin lại tiền | Không có hậu quả gì ngoài vài giây chậm |
| **Pattern có lặp** | Xảy ra hàng tuần (ăn trưa văn phòng, đi chơi nhóm); lần trước đó tương tự | Chỉ xảy ra một lần, hiếm khi chuyển cho bạn bè |
| *(Tín hiệu cho B)* | Trì hoãn vì chưa biết phần mình bao nhiêu / chờ bạn báo số; dùng app chia bill hoặc nhóm chat để chốt | Số tiền luôn rõ ngay tại bàn, không bao giờ cần nhắc |

### Chốt Problem Hypothesis và Solution Parking Lot
- **Problem Hypothesis nhóm mang sang Chặng 2:** Những người thường xuyên trả lại tiền chi chung cho bạn bè/đồng nghiệp (ít nhất vài lần mỗi tháng) gặp ma sát đáng kể khi chuyển khoản vì phải tìm hoặc xin số tài khoản và nhập thủ công số tiền, nội dung; ma sát này khiến họ trì hoãn, đôi khi quên trả hoặc nhập sai.
- **Điều gì phải đúng để giả thuyết đứng vững:**
  - Việc trả lại tiền cho bạn bè xảy ra thường xuyên (hàng tuần), không phải thi thoảng.
  - Một phần đáng kể giao dịch rơi vào người nhận chưa có sẵn trong danh sách gần đây, hoặc có bước nhập liệu gây phiền.
  - Ma sát đó dẫn tới hành vi quan sát được (trì hoãn, quên, bỏ dở, nhập sai), không chỉ là "hơi lâu".
- **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
  - Đa số người được phỏng vấn chuyển cho bạn bè trong vài giây qua danh sách gần đây/QR, không có workaround hay hậu quả → bác bỏ A.
  - Lý do trả chậm/quên là **chưa biết số tiền** hoặc **không có gì nhắc** → chuyển sang B.
  - Pain chính nằm ở **người đã trả trước** (phải đi nhắc, đối soát) → đổi actor.
  - Nỗi lo lớn nhất là **chuyển nhầm** thay vì tốc độ → chuyển sang nhánh C.

**Solution Parking Lot:**

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
| :---: | :--- | :--- |
| 1 | Chuyển tiền bằng một câu nói/gõ (directive gốc) | AI |
| 2 | Người ứng tiền gửi **yêu cầu thanh toán / link trả tiền** cho từng người, người gửi chỉ cần bấm xác nhận | Không AI |
| 3 | **Chia bill trong nhóm**: một người nhập tổng tiền, app tự tính phần mỗi người và nhắc người chưa trả | Không AI |
| 4 | Chụp hóa đơn → tự đọc món và gợi ý phần của từng người | AI |
| 5 | Danh sách **người nhận yêu thích** + mẫu chuyển tiền lặp lại (VD: "tiền cơm trưa" với số tiền mặc định) | Không AI |
| 6 | Hiển thị ảnh đại diện/tên chủ tài khoản rõ ràng + cảnh báo khi số tiền bất thường để tránh chuyển nhầm | Không AI |

---

## 3. Conversation Guide — phiên bản cuối (đã sửa sau phỏng vấn)

> Đây là bản nhóm sẽ dùng cho lần phỏng vấn thật tiếp theo. Bản đã dùng trong 3 buổi phỏng vấn thực hành được giữ nguyên ở [chang2-conversation-guide.md](chang2-conversation-guide.md). Những chỗ đã sửa và lý do được liệt kê ở cuối mục này.
>
> **Vì sao đổi trọng tâm:** Cả 3 người được phỏng vấn đều chuyển tiền cho người quen rất nhanh, bằng mã QR hoặc tài khoản đã lưu sẵn. Điều cả 3 người cùng gặp là để sau rồi quên chuyển (P1, P2, P3). Hai người còn từng chuyển thiếu vì nhớ sai số tiền (P2, P3). Vì vậy bản này tập trung vào việc **vì sao người ta trả chậm hoặc trả sai số tiền**, và vào **người đã trả trước cho cả nhóm**, thay vì các bước thao tác trên app.

### Ba điều quan trọng nhất cần tìm hiểu

| # | Điều cần tìm hiểu | Cần nghe được điều gì | Điều gì khiến nhóm phải xem lại hướng đi |
| :---: | :--- | :--- | :--- |
| 1 | **Vì sao người ta trả chậm hoặc quên trả?** | Một lần cụ thể gần đây không trả ngay: lúc đó đang làm gì, để sau bao lâu, điều gì làm họ nhớ ra | Người được phỏng vấn luôn trả ngay, hoặc lý do trả chậm nằm ở thao tác chuyển tiền → quay lại hướng "thao tác chuyển tiền tốn công" |
| 2 | ⚠️ **Câu có thể làm nhóm đổi hướng: số tiền mỗi người phải trả được chốt và ghi lại thế nào?** | Ai tính số tiền, tính ở đâu (tại bàn, trong nhóm chat, nói miệng); có lần nào trả lệch số không và vì sao | Số tiền luôn rõ ràng, được ghi lại và không ai trả lệch → việc trả sai số tiền không phải vấn đề đáng giải quyết |
| 3 | **Người đã trả trước cho cả nhóm gặp khó khăn gì?** | Họ nhắc mấy lần, nhắc bằng cách nào, theo dõi ai đã trả ra sao, có ngại khi nhắc không | Mọi người tự trả đủ, người trả trước không phải nhắc hay theo dõi gì → gánh nặng này nhỏ, không đáng ưu tiên |

### Kịch bản phỏng vấn

- **Tiêu chí chọn người:** Người trong **7 ngày** gần đây đã đi ăn hoặc đi chơi chung với bạn bè, đồng nghiệp và có chia tiền, **hoặc** là người đã trả trước cho cả nhóm.
- **Câu hỏi kiểm tra trước khi phỏng vấn** *(chỉ để chọn đúng người, không dùng làm bằng chứng)*:
  > "Tuần vừa rồi bạn có đi ăn hay đi chơi chung mà một người trả trước cho cả nhóm không?"
  > → Nếu không có lần nào như vậy, báo giảng viên để đổi người.
- **Lời mở đầu:**
  > "Cảm ơn bạn đã dành 15 phút. Mình đang tìm hiểu cách mọi người chia tiền khi đi ăn, đi chơi chung với bạn bè. Không có câu trả lời đúng hay sai, mình chỉ muốn nghe bạn kể lại những gì đã thực sự xảy ra. Mình có thể ghi âm để xem lại sau không? Bản ghi chỉ dùng trong lớp học, không chia sẻ công khai."
  > *(Bấm ghi âm trước khi hỏi câu xin phép, để lời đồng ý của người được phỏng vấn nằm trong bản ghi.)*
- **Câu mở chuyện:**
  > "Kể mình nghe về **lần gần nhất** bạn đi ăn hay đi chơi chung mà phải chia tiền nhé. Hôm đó ai trả trước?"

**Ba câu hỏi chính:**

| # | Điều cần tìm hiểu | Câu hỏi sẽ dùng |
| :---: | :--- | :--- |
| 1 | Vì sao trả chậm hoặc quên trả | "Lần đó bạn chuyển trả lúc nào? Nếu không chuyển ngay thì lúc đó bạn đang làm gì? Sau đó điều gì làm bạn nhớ ra?" |
| 2 | Số tiền được chốt và ghi lại thế nào | "Số tiền phần bạn hôm đó là bao nhiêu? Ai tính, và tính ở đâu? Có lần nào bạn trả lệch số không? Kể mình nghe lần đó." |
| 3 | Khó khăn của người trả trước | "Lần gần nhất **bạn** là người trả trước cho cả nhóm là khi nào? Sau đó bạn làm gì để lấy lại tiền?" |

- *Câu hỏi thêm, nếu người được phỏng vấn kể về việc chuyển cho người mới không có mã QR (nhà xe, chủ trọ…):* "Lần đó bạn lấy số tài khoản từ đâu? Mất bao lâu? Có lần nào gõ nhầm không?"

**Câu hỏi để hỏi tiếp khi cần làm rõ câu chuyện:**
- "Lúc đó chuyện gì xảy ra tiếp theo?" / "Bạn đã làm gì?" / "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?" / "Bạn đã thử cách nào khác chưa?" / "Việc đó kéo theo chuyện gì?" / "Lần trước đó là khi nào?"
- "Sau khi quên, bao lâu thì bạn nhớ ra? Ai nhắc bạn, và nhắc thế nào?"
- "Lần trả thiếu đó thiếu bao nhiêu? Ai phát hiện ra? Hai bên xử lý thế nào?"
- "Bạn theo dõi ai đã trả, ai chưa trả bằng cách nào? Cho mình xem được không?"

**Cách xử lý khi câu chuyện đi lệch:**

| Người được phỏng vấn | Cách xử lý | Câu nói để quay lại |
| :--- | :--- | :--- |
| Khen ("app này tiện lắm") | Cảm ơn ngắn rồi quay lại câu chuyện | "Cảm ơn bạn! Quay lại hôm đó, sau bước … bạn làm gì?" |
| Nói chung chung hoặc nói về tương lai ("thường thì", "chắc sẽ") | Đưa về một lần cụ thể | "Lần gần nhất chuyện đó xảy ra là khi nào? Kể mình nghe lần đó." |
| Đưa ra ý tưởng tính năng ("giá mà app tự nhắc") | Hỏi ý tưởng đó giải quyết điều gì | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý chuyện đó ra sao?" |

**Những điều người phỏng vấn không làm:**
- Không nhắc tới "hệ thống", "dự án", "ứng dụng ngân hàng", AI, giọng nói hay bất kỳ tính năng nào, kể cả ở lời mở đầu và lời kết.
- Không kể ý tưởng của nhóm và không hỏi "bạn thấy có ổn không" hay "bạn muốn cải thiện gì".
- Không đặt câu hỏi có sẵn đáp án (ví dụ "do A chứ không phải do B đúng không?") và không tóm tắt thay người được phỏng vấn.
- Không hỏi theo kiểu "thường thì", "một tuần mấy lần"; luôn hỏi về một lần cụ thể.
- Giữ một cách xưng hô từ đầu đến cuối buổi.

### Những gì đã sửa so với bản trước phỏng vấn và vì sao

| Chỗ sửa | Lý do (từ 3 buổi phỏng vấn) |
| :--- | :--- |
| Đổi trọng tâm từ "bước nào trong lúc chuyển tiền tốn công" sang **"vì sao trả chậm hoặc quên trả"** và **"số tiền được chốt thế nào"** | Cả 3 người đều chuyển cho người quen rất nhanh, bằng mã QR hoặc tài khoản đã lưu. Điều lặp lại là để sau rồi quên (P1, P2, P3) và nhớ sai số tiền (P2, P3). |
| Thêm câu hỏi về **người đã trả trước** | P2 và P3 đều kể về người ứng tiền trước phải đi nhắc, đi đòi và tự theo dõi ai đã trả. |
| Chỉ chọn người đã **chia tiền chung** trong 7 ngày qua | P1 chủ yếu chuyển tiền trong gia đình, còn lần chuyển cho bạn là cho mượn tiền gấp, chưa phải tình huống chia tiền chung. |
| Câu mở chuyện hỏi thẳng về **một lần chia tiền cụ thể** | Buổi của P2 hỏi theo kiểu "thường thì" nên câu trả lời chung chung. |
| Thêm câu hỏi "Sau đó điều gì làm bạn nhớ ra?" và các câu hỏi tiếp về lần quên, lần trả thiếu | Ở cả 3 buổi, người phỏng vấn chưa hỏi tiếp sau khi người được phỏng vấn kể đã quên hoặc đã trả thiếu. |
| Bỏ các từ "ứng dụng ngân hàng", "dự án", "hệ thống" khỏi lời mở đầu và lời kết | Buổi của P2 lộ chủ đề ngay từ đầu ("ứng dụng ngân hàng"), và cuối buổi P2 có hỏi về "dự án". Cuối buổi của P1 có nhắc "hệ thống của mình". |
| Thêm mục **Những điều người phỏng vấn không làm** | Buổi của P3 có kể ý tưởng và hỏi ý kiến. Buổi của P2 và P3 có câu hỏi gợi sẵn đáp án. |
| Thêm câu hỏi riêng cho trường hợp **chuyển cho người mới không có mã QR** | P3 cho thấy đây là trường hợp duy nhất việc nhập tay còn mất công (ví dụ nhà xe đọc số tài khoản qua điện thoại). |
| Bấm ghi âm trước khi xin phép | Chỉ buổi của P1 ghi lại được lời đồng ý của người được phỏng vấn. Ở buổi của P2 và P3, việc xin phép diễn ra trước khi bấm ghi. |

### Phân công phỏng vấn thực hành đã thực hiện

| Thành viên (Mã HV) | Người được phỏng vấn (Mã) | Đúng người cần tìm |
| :--- | :--- | :---: |
| Nguyễn Ngọc Quang (2A202603773) | P1 — Nguyễn Quang Vũ (2A202603407) | ✅ |
| Nguyễn Minh Quân (2A202603794) | P2 — Đoàn Anh Hùng (2A202603880) | ✅ |
| Nguyễn Thị Hồng Hạnh (2A202603537) | P3 — Trương Anh Đức (2A202604096) | ✅ |

---

## 4. Insight Summary

> Tổng hợp từ 3 buổi phỏng vấn ([2A202603773-notes.md](interview/2A202603773-notes.md), [2A202603794-notes.md](interview/2A202603794-notes.md), [2A202603537-notes.md](interview/2A202603537-notes.md)). Lưu ý: lời khen, nhận xét "khá ổn" hay ý tưởng tính năng của người được phỏng vấn (như P2 gợi ý tạo nhóm có lịch nhắc, P3 nhận xét tính năng giọng nói khi bị lộ ý tưởng) **không được tính là bằng chứng**.

### Bảng gom insight

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm: ủng hộ / bác bỏ / chưa rõ |
| :--- | :--- | :--- | :--- |
| **Nguyễn Ngọc Quang** (2A202603773 · P1 Nguyễn Quang Vũ) | Bạn gửi mã QR trước, P1 mở app quét QR, nhập số tiền và xác nhận chuyển (không cần gõ STK). Chủ yếu chuyển trong gia đình (3 lần/tuần). <br>Nguyên văn: *"Đợt đấy thì mở lên và chuyển tiền nhưng mà lúc đấy thì có thông báo xác nhận của bên ngân hàng bảo là hệ thống đang bận. Thế sau đấy thì tính để lại để chiều tối về chuyển nhưng mà sau đấy thì quên béng đi mất."* | Thao tác chuyển cho người quen nhờ mã QR rất nhanh, không có ma sát nhập liệu. Tuy nhiên, khi bị gián đoạn giữa chừng (lỗi hệ thống) và định để sau thì không có gì nhắc nên quên hẳn. | **Bác bỏ Giả thuyết A** (ma sát nhập liệu); **ủng hộ một phần Giả thuyết B** (để sau rồi quên do không có gì nhắc). |
| **Nguyễn Minh Quân** (2A202603794 · P2 Đoàn Anh Hùng) | Chuyển trả tiền đi chơi cho bạn thường xuyên (50–100 nghìn), không nhắc bước nhập liệu nào phiền. Từng chuyển thiếu tiền (bạn kiểm tra ngay mới phát hiện). Kể chuyện nhà trọ: một người trả tiền nhà cho chủ trọ trước rồi phải đi đòi từng người và khó theo dõi ai đã trả/chưa. <br>Nguyên văn: *"Nhiều lúc em sẽ cứ để đấy rồi xong em sẽ quên, quên mất đi cái việc đấy… mấy ngày sau người ta nhắc lại em mới nhớ chuyển."* | Rào cản không nằm ở thao tác trên app mà ở việc **nhớ phải trả** sau buổi đi chơi. Gánh nặng thực tế dồn lên **người đã trả trước** phải đi nhắc nhiều lần và tự đối soát ai đã trả. | **Bác bỏ Giả thuyết A**; **ủng hộ Giả thuyết B** (quên trả do không có gì nhắc, chuyển thiếu tiền, gánh nặng thuộc về người trả trước). |
| **Nguyễn Thị Hồng Hạnh** (2A202603537 · P3 Trương Anh Đức) | Đã có tiền trả nợ bạn từ 2 ngày trước nhưng đang trong giờ học nên cất máy, tự nhủ "tí về nhà chuyển" rồi quên, hôm sau bạn nhắc mới chuyển. Tài khoản người quen đã lưu sẵn nên chỉ tìm tên, gõ số, bấm chuyển. Từng nhiều lần chuyển thiếu do số tiền chỉ thỏa thuận miệng, không ai ghi lại. Chỉ chậm khi chuyển cho người mới không gửi QR (VD: nhà xe đọc/nhắn STK). <br>Nguyên văn: *"Mình thấy hiện tại… những cái gì mà app ngân hàng đang làm được thì mình thấy không có vấn đề gì lắm."* | Với người quen đã lưu sẵn tài khoản, bước nhập tay không phải rào cản (chỉ phiền khi chuyển cho người mới không có QR). Trả muộn và trả thiếu đến từ việc bị gián đoạn lúc đó rồi quên, và không có chỗ ghi lại số tiền đã chốt miệng. | **Bác bỏ Giả thuyết A** *(trong tình huống chuyển cho người quen)*; **ủng hộ Giả thuyết B** (quên khi bị gián đoạn + trả thiếu vì không ghi lại số tiền). |

### Đối chiếu với giả thuyết

- **Hành vi lặp lại ở ≥ 2 người:** Cả 3/3 người đều chuyển cho người quen rất nhanh (quét QR hoặc chọn tài khoản đã lưu) và đều từng để việc chuyển sang lúc khác rồi quên (P1, P2, P3). 2/3 người (P2, P3) phải chờ bạn nhắc mới chuyển, từng chuyển thiếu tiền và đều nhắc tới việc **người đã trả trước** phải đi đòi/nhắc.
- **Tình trạng từng giả thuyết:** **Giả thuyết A** (ma sát nhập liệu) bị yếu/bác bỏ ở tình huống trả tiền cho người quen. **Giả thuyết B** (nhớ phải trả và chốt số tiền) có tín hiệu ủng hộ rõ hơn. Nhánh **C** (sợ chuyển nhầm do nhập tay) không ai tự nhắc tới.
- **Điều bất ngờ ngoài giả thuyết ban đầu:** (1) Người chịu pain nặng hơn có thể là **người đã trả trước** (phải đi nhắc nợ, theo dõi ai đã trả — chuyện nhà trọ của P2 và bạn cho vay của P3); (2) nguyên nhân quên còn xuất phát từ gián đoạn bất ngờ như lỗi *"hệ thống đang bận"* (P1) hoặc đang học phải cất máy (P3); (3) thao tác nhập tay chỉ thực sự phiền ở tình huống ngoài case chia tiền bạn bè — **chuyển cho người mới không gửi QR** như nhà xe (P3).

### Insight Summary của nhóm

- **Insight 1:** Với người quen, thao tác chuyển khoản hiện tại đã đủ nhanh nhờ mã QR hoặc tài khoản đã lưu nên ma sát nhập liệu không phải rào cản chính — bằng chứng: P3 nói *"Mình thấy hiện tại… những cái gì mà app ngân hàng đang làm được thì mình thấy không có vấn đề gì lắm"*, còn P1 chỉ cần quét mã QR bạn gửi, nhập số tiền và xác nhận.
- **Insight 2:** Trả chậm và quên trả chủ yếu xảy ra khi người dùng bị gián đoạn ngay lúc định chuyển và sau đó không có gì nhắc lại — bằng chứng: P1 kể *"lúc đấy thì có thông báo xác nhận của bên ngân hàng bảo là hệ thống đang bận. Thế sau đấy thì tính để lại để chiều tối về chuyển nhưng mà sau đấy thì quên béng đi mất"*, P2 nói *"Nhiều lúc em sẽ cứ để đấy rồi xong em sẽ quên, quên mất đi cái việc đấy… mấy ngày sau người ta nhắc lại em mới nhớ chuyển"*, và P3 cất máy trong giờ học rồi quên 2 ngày.
- **Insight 3:** Số tiền chỉ chốt miệng không được ghi lại dẫn tới chuyển thiếu và đẩy gánh nặng nhắc nợ, đối soát sang **người đã trả trước** — bằng chứng: P3 nhiều lần chuyển thiếu do số tiền chỉ thỏa thuận miệng không ai ghi lại; P2 cũng từng chuyển thiếu và kể ở nhà trọ người trả trước cho chủ trọ phải đi đòi từng người, khó theo dõi ai đã trả ai chưa.
- **Giả thuyết của nhóm:** **Giả thuyết A bị bác bỏ** trong tình huống trả tiền cho người quen (3/3 chuyển nhanh qua QR hoặc danh sách đã lưu); **Giả thuyết B có tín hiệu ủng hộ nhưng chưa đủ bằng chứng để kết luận (chưa validated)** vì mới có 3 buổi phỏng vấn, P1 chưa thuộc tình huống chia tiền chung, và buổi P2, P3 còn câu hỏi dẫn dắt/lộ ý tưởng.
- **Ẩn số còn lại (cần kiểm tiếp ở vòng fieldwork / ngày 19):**
  - *Góc nhìn trực tiếp của người đã trả trước:* họ nhắc bạn mấy lần, nhắc bằng cách nào, ngại ở mức nào và theo dõi ai đã trả ra sao (3 buổi vừa rồi mới nghe gián tiếp qua P2, P3).
  - *Nguyên nhân cụ thể của việc chuyển thiếu:* ở P2 chưa đào sâu lý do thiếu; ở P3 câu hỏi bị gợi sẵn đáp án nên cần kiểm lại bằng câu hỏi mở.
  - *Hậu quả thực tế sau khi quên trả:* ở P1 chưa hỏi tiếp sau khi quên bao lâu mới nhớ và có ảnh hưởng gì không.
  - *Tần suất và mức độ phiền khi chuyển cho người mới không có QR* (nhà xe, chủ trọ…): liệu đây có phải nhánh duy nhất Giả thuyết A còn đúng không.

---

## 5. Reflection

### Nguyễn Ngọc Quang — 2A202603773 · phỏng vấn P1 (Nguyễn Quang Vũ)

1. **Câu hỏi nào đã giúp người được phỏng vấn kể một tình huống cụ thể?**
   - Câu *"Có lần nào bạn định chuyển trả ai đó mà để một lúc sau mới chuyển, hoặc quên luôn không?"* giúp P1 kể lại một lần cụ thể: P1 mở app định chuyển thì ngân hàng báo *"hệ thống đang bận"*, P1 định để chiều tối về chuyển rồi *"quên béng đi mất"*.
   - Câu mở đầu hỏi về **lần gần nhất** P1 chuyển tiền cho bạn bè cũng hiệu quả. P1 kể lại từng bước: bạn gửi mã QR, P1 quét mã, nhập số tiền rồi xác nhận. Nhờ vậy mình thấy với người quen, việc chuyển tiền diễn ra rất nhanh.

2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   - **Hỏi tiếp khi người được phỏng vấn nhắc tới một chi tiết quan trọng.** Khi P1 nói đã quên chuyển, mình chưa hỏi tiếp sau bao lâu thì P1 nhớ ra, người nhận có phải nhắc không và chuyện đó ảnh hưởng thế nào.
   - **Hỏi hết các ý đã chuẩn bị.** Mình bỏ qua phần hỏi về những lần chuyển nhầm, chuyển thiếu hoặc phải nhắc nhau, và chưa hỏi P1 có hay đi ăn, đi chơi rồi chia tiền với bạn bè không.
   - **Chọn đúng người.** P1 chủ yếu chuyển tiền cho người trong gia đình, còn lần chuyển cho bạn là cho mượn tiền gấp. Đây chưa phải tình huống chia tiền chung mà nhóm muốn tìm hiểu.
   - **Giữ lời lẽ trung lập và nhất quán.** Cuối buổi mình lỡ nói *"hệ thống của mình"*, làm lộ ra rằng nhóm đang làm một sản phẩm. Mình cũng đổi cách xưng hô giữa chừng, từ "anh/em" sang "mình/bạn".

3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   - **Tiêu chí chọn người:** chỉ chọn người đã đi ăn hoặc đi chơi chung và chia tiền với bạn bè trong 7 ngày qua. Lý do: buổi của P1 cho thấy tiêu chí cũ ("có chuyển tiền cho bạn bè hoặc người thân") vẫn chọn trúng người chỉ chuyển tiền trong gia đình.
   - **Câu hỏi về việc trả chậm:** thêm *"Sau đó điều gì làm bạn nhớ ra?"*. Lý do: ở buổi của P1, chính chỗ này mình đã không hỏi tiếp nên không biết chuyện gì xảy ra sau khi P1 quên.
   - **Lời mở đầu và lời kết:** bỏ các từ như "hệ thống", "dự án", "ứng dụng ngân hàng". Lý do: các từ này làm người được phỏng vấn đoán ra sản phẩm nhóm đang làm, và cả buổi của mình lẫn buổi của P2 đều mắc lỗi này.

### Nguyễn Minh Quân — 2A202603794 · phỏng vấn P2 (Đoàn Anh Hùng)

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - P2 chuyển trả tiền đi chơi cho bạn rất thường xuyên (50–100 nghìn) nhưng không thấy phiền ở thao tác nhập liệu (làm yếu Giả thuyết A); cái khó thật sự là *"cứ để đấy rồi quên"* và không có cách nào tự xử lý ngoài chờ bạn nhắc (ủng hộ Giả thuyết B).
   - Điểm mới lớn nhất là **người đã trả trước** (như người đứng ra trả tiền nhà trọ cho chủ trọ thay cả nhóm) mới là người phải đi gọi nhắc từng người và khó theo dõi ai đã trả hay chưa — có thể chính nhóm này mới chịu pain chính.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *Câu hỏi hiệu quả:* *"Đã thử cách nào để hạn chế rơi vào hoàn cảnh đấy chưa?"* làm rõ P2 không có workaround ngoài chờ bị nhắc; *"Bạn bè em có ai gặp vấn đề gì về chuyển khoản không?"* giúp P2 kể câu chuyện chia tiền nhà trọ rất rõ ràng.
   - *Dẫn dắt / bỏ lỡ tín hiệu:* Mở đầu nói *"phỏng vấn ngắn về ứng dụng ngân hàng"* làm lộ chủ đề; hỏi chung chung (*"số tiền bình thường"*, *"mục đích thường là gì"*) thay vì *"lần gần nhất"*; khi P2 nói từng **chuyển thiếu tiền** lại chưa hỏi *"thiếu bao nhiêu, vì sao thiếu"* và chưa hỏi lần quên gần nhất cụ thể; cuối buổi tự tóm tắt thay P2 (*"khá tốn thời gian, khá khó để theo dõi"*) rồi hỏi *"muốn cải thiện gì cho dự án"*, mời P2 nghĩ ra tính năng (tạo nhóm chat và lịch nhắc trên app ngân hàng).
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *Hỏi ai:* Phỏng vấn thêm trực tiếp **người đã trả trước cho cả nhóm** (người ứng tiền ăn chơi hoặc tiền nhà trọ) để nghe gánh nặng nhắc nợ và đối soát từ chính họ.
   - *Hỏi gì:* Dùng lời mở đầu trung tính (không nhắc *"ứng dụng ngân hàng"* hay *"dự án"*); mở chuyện bằng *"Kể anh nghe lần gần nhất đi chơi chia tiền..."*; hỏi đào sâu nguyên nhân lần chuyển thiếu và cách theo dõi ai đã trả; nếu người được hỏi đưa ý tưởng tính năng thì hỏi ngược *"Điều đó giúp em làm gì? Hiện tại em xử lý ra sao?"*.

### Nguyễn Thị Hồng Hạnh — 2A202603537 · phỏng vấn P3 (Trương Anh Đức)

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - **Giả thuyết A bị bác bỏ khi chuyển cho người quen.** P3 tự giải quyết ma sát nhập liệu bằng cách lưu sẵn mọi tài khoản *"từ người thân đến bạn bè rồi đến những cái nhà xe"*, và nói *"nhanh hơn thì ok thôi chứ không thay đổi gì cũng không có vấn đề gì"*. P3 hài lòng với hiện trạng, động lực đổi thói quen thấp.
   - **Giả thuyết B gồm hai pain khác nhau, cần hai hướng giải quyết riêng:**
     - *Quên trả do bị gián đoạn:* có tiền từ 2 ngày trước nhưng đang học nên cất máy, *"tí về nhà chuyển sau"*, bạn nhắc mới nhớ.
     - *Trả thiếu do không có nơi chốt số tiền:* *"nói mồm qua loa thì mình hay bị chuyển thiếu"*.
   - **Ma sát nhập liệu chỉ còn khi người nhận mới không gửi QR** (nhà xe nhắn SMS hoặc đọc số tài khoản qua điện thoại). Đây là chỗ duy nhất việc "đọc thông tin rồi tự điền" có thể có giá trị, nhưng chưa có câu chuyện cụ thể.
   - **Rủi ro cần kiểm chứng:** sau khi bị lộ ý tưởng, P3 lo rằng lúc *"đang bận vội"* thì dễ bị nghe nhầm và chuyển sai. Đây là ý kiến, không phải hành vi, nhưng chỉ ra một mâu thuẫn: **giải pháp nhắm vào lúc người dùng bận, cũng là lúc họ ít kiểm tra màn xác nhận nhất.**

2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - *Hiệu quả:* câu *"lần gần nhất"* và *"có lần nào định chuyển xong quên… lâu sau mới nhớ không?"* mở ra câu chuyện cụ thể nhất (cất máy trong giờ học, bạn nhắc mới chuyển). Câu hỏi về lưu tài khoản làm lộ ra workaround.
   - *Dẫn dắt:* hỏi *"thường là"* thay vì neo vào lần vừa kể; tự đồng tình và kết luận thay (*"bạn thì chắc là sẽ không có chuyển nhầm đâu"*); gợi sẵn đáp án (*"do không ghi note chứ không phải do thao tác nhập đúng không?"*); mô tả ý tưởng, hỏi *"có ok không"* và tự đưa ra nhóm người lớn tuổi. Vì vậy nhận xét *"khá là ổn"* và các ý kiến về voice không tính là bằng chứng. P3 cũng không phản hồi gì về người lớn tuổi.
   - *Bỏ lỡ:* cắt ngang chuyện nhà xe bằng gợi ý QR; chưa đào sâu lần chuyển thiếu gần nhất (thiếu bao nhiêu, ai phát hiện); chưa hỏi vì sao chuyển qua ngân hàng thay vì ví.

3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - *Hỏi ai:*
     - Người trẻ có lần chia tiền chung trong 7 ngày qua (cả người trả lại và người ứng trước).
     - Người hay chuyển cho người nhận mới không có QR (nhà xe, chủ trọ).
     - **Người lớn tuổi (50+) tự chuyển tiền qua app** trong 7 ngày qua. Lý do: người trẻ đã hết ma sát nhờ thói quen lưu tài khoản và dùng QR, nên ma sát có thể phụ thuộc vào mức thành thạo công nghệ. Đây là suy luận, cần kiểm chứng như một giả thuyết riêng.
   - *Hỏi gì:*
     - Không mô tả ý tưởng, không hỏi "có ok không", không kết luận thay người được phỏng vấn.
     - Với người lớn tuổi: *"Lần gần nhất bác chuyển tiền, bác làm những bước nào? Có bước nào phải dừng lại hoặc nhờ người khác không? Bác kiểm tra lại thông tin thế nào?"*
     - **Ủng hộ giả thuyết:** phải nhờ con cháu, ghi số tài khoản ra giấy, bỏ dở, từng nhập sai.
     - **Bác bỏ giả thuyết:** tự chuyển trơn tru qua QR hoặc tài khoản đã lưu; hoặc nỗi lo lớn nhất là chuyển nhầm, lừa đảo. Khi đó để AI tự chọn người nhận có thể khiến họ lo hơn.

---

## 6. AI Support Log

| Việc | Ai dùng | AI đã giúp gì | Chỗ sai hoặc hời hợt, và nhóm đã sửa thế nào |
| :--- | :--- | :--- | :--- |
| **Chặng 1:** Đặt giả thuyết (*Problem Hypothesis Brief*) | Nguyễn Ngọc Quang | Gợi ý cấu trúc chuỗi `Solution → Evidence`, đề xuất cách giải thích cạnh tranh (Giả thuyết B, C) và gợi ý các hướng giải pháp cho Solution Parking Lot. | Bản đầu AI mô tả capability là *"tạo lệnh chuyển tiền theo ý định"*, vẫn ngầm giả định cách làm là nói/gõ để máy tạo lệnh. Nhóm sửa thành capability trung tính (*"chuyển đúng số tiền cho đúng người, ít công sức hơn, vẫn giữ quyền kiểm tra"*), tự chốt kiểm chứng Giả thuyết A trước và giữ nhánh người đã trả trước làm dự phòng. |
| **Chặng 2:** Soạn Conversation Guide | Nguyễn Thị Hồng Hạnh | Chuyển bảng kiểm chứng Evidence thành Big 3, story opener, 3 câu hỏi chính, probe bank và bảng 3 phản xạ xử lý lệch hướng. | Bản AI soạn tập trung mạnh vào "bước nào tốn công" (Giả thuyết A) và câu hỏi *"lấy số tài khoản ở đâu"* dễ gợi ý rằng xin STK là phiền. Nhóm bổ sung lưu ý bỏ vế này khi người dùng chọn từ danh sách gần đây/QR, thêm câu "đáng sợ" kiểm chứng B, và sau phỏng vấn đã tự chỉnh lại guide cho vòng fieldwork tiếp theo. |
| **Chặng 3–4:** Gỡ băng, tổng hợp Insight & hoàn thiện `README.md` | Nguyễn Minh Quân | Hỗ trợ chuyển giọng nói thành chữ từ 3 bản ghi gốc để tạo `interview/*-transcript.md` nguyên văn; rà soát cấu trúc `README.md` theo đủ 6 phần Chặng 4; sắp xếp bảng gom insight, Insight Summary và khung 3 câu Reflection. | - Bản nháp ban đầu ghép nhầm dữ liệu buổi P1 với file ghi âm `2A202603773-recording.m4a`; nhóm đã đối chiếu lại bản ghi gốc đúng người tham gia (P1 Nguyễn Quang Vũ — chuyển qua QR, quên do hệ thống ngân hàng bận, có câu xin phép ghi âm ngay đầu buổi) và cập nhật lại ghi chép, phân công, Insight Summary.<br>- Bản nháp `README.md` ban đầu gộp kết quả sau phỏng vấn vào Mục 2, đặt bản guide đã sửa vào Mục 3, thiếu Mục 4 `Insight Summary` riêng và lệch bộ 3 câu Reflection; nhóm đã tổ chức lại đúng 6 phần chuẩn Chặng 4, đưa bản guide thực tế đã dùng lên đầu Mục 3 và bổ sung bằng chứng nguyên văn vào Mục 4.<br>- Nội dung Reflection sau khi sắp xếp lại theo đúng 3 câu Chặng 4 được từng thành viên rà soát lại theo trải nghiệm thực tế của mình. |
