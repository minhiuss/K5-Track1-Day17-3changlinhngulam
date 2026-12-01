# K5-Track1-Day17 – 3changlinhngulam

## 1. Case đã chọn

**Case 6 – Meeting notes: Biên bản và chia việc tự động.** Thành viên: xem [TEAM.md](TEAM.md).

Solution directive (tóm tắt): khi họp online, AI ghi âm và chép lời; khi họp xong, AI viết biên bản (ý chính, quyết định), nhận ra ai nhận việc gì và hạn khi nào, gửi biên bản + danh sách việc vào nhóm chat, nhắc từng người trước hạn. Thành viên sửa biên bản/danh sách việc ngay trong nhóm chat.

Capability trung tính: sau cuộc họp, mọi người có thể biết nội dung cuộc họp, biết các quyết định, công việc và deadline của từng người.

## 2. Problem Hypothesis Brief

*Tất cả nội dung dưới đây là hypothesis trước khi phỏng vấn, chưa phải fact và chưa được "validated".*

**Chuỗi:** Solution (AI đăng biên bản + danh sách việc vào nhóm chat) → thành viên mở và đọc → tin và sửa chỗ AI ghi sai → làm theo danh sách + nhắc việc thay vì ghi chú riêng → Outcome: việc được làm đúng hạn, ít phải hỏi lại "ai làm gì, khi nào".

**Actor điều tra trước:** thành viên họp nhóm online (nhận việc), vì họ là người trực tiếp quên hoặc làm sai việc/deadline. Các actor khác: người viết biên bản, trưởng nhóm theo dõi tiến độ, người phụ thuộc kết quả của nhóm.

**Situation & Job:** Khi họp online xong, thành viên đang cố nhớ lại deadline và công việc cần làm bằng cách xem lại ghi chép của mình.
**JTBD:** Khi họp xong, tôi muốn biết công việc và deadline của mình để có thể làm đúng việc và đúng thời hạn.

**Pain Hypothesis A (barrier: thông tin không được chốt/ghi lại):** Khi đang họp online, thành viên gặp khó khăn trong việc nắm rõ việc và deadline của mình vì việc và hạn không được nói rõ hoặc không kịp ghi lại trong lúc họp, dẫn đến làm sai hoặc trùng việc với người khác, hoặc trễ thời hạn.
**Pain Hypothesis B (barrier: có thông tin nhưng không được dùng):** Khi họp xong, thành viên gặp khó khăn trong việc nắm rõ việc và deadline của mình vì biên bản do người khác viết quá dài nên không đọc kỹ, dẫn đến bỏ sót phần việc hoặc hạn của mình và phải nhắn hỏi lại.
**Chọn điều tra trước: A**, vì nếu A đúng thì ảnh hưởng tới tiến độ cá nhân và tiến độ chung của nhóm.

**Evidence cần tìm:**

| Cần kiểm tra | Làm nhóm tin hơn | Làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| Situation có thật | Kể được một buổi họp gần đây kết thúc mà việc/hạn chưa rõ | Kể rằng họp xong ai cũng biết rõ việc và hạn của mình |
| Pain có ý nghĩa | Có chi phí cụ thể (làm lại, làm trùng, trễ hạn, bị nhắc) | "Hơi phiền thôi", chưa từng mất gì |
| Workaround tồn tại | Đã tự làm gì đó (ghi riêng, nhắn hỏi lại, mở lại tin cũ) và tốn công | Không làm gì cả, hoặc cách hiện tại đã đủ ổn |
| Consequence tồn tại | Kể được một sự cố thật: mất bao lâu, ai bị ảnh hưởng | Không nhớ sự cố nào |
| Pattern có lặp | Nhớ nhiều lần tương tự | Chỉ một lần duy nhất |

**Điều gì phải đúng để giả thuyết đứng vững:** tình huống lặp lại, có hậu quả đếm được, và cách người ta đang dùng chưa đủ tốt.
**Điều gì có thể làm sai/bác bỏ:** người được hỏi nói họ luôn biết rõ việc và hạn, hoặc ghi chú riêng đã đủ và chưa từng gây mất mát; hoặc biên bản có sẵn nhưng vấn đề vẫn xảy ra (khi đó barrier không nằm ở việc thiếu biên bản).

**Solution Parking Lot:**

| # | Hướng giải quyết | AI / Không AI |
|---|---|---|
| 1 | AI chép lời và tóm tắt cuộc họp | AI |
| 2 | AI trích việc + hạn rồi nhắc từng người | AI |
| 3 | 2 phút cuối buổi họp: người chủ trì đọc lại "ai làm gì, khi nào" | Không AI |
| 4 | Bảng việc chung (Trello/Sheet) cập nhật ngay trong lúc họp | Không AI |
| 5 | Luân phiên người ghi chép + mẫu 3 dòng (việc / người / hạn) | Không AI |
| 6 | Bot nhắc deadline theo lịch đã nhập, không cần hiểu cuộc họp | Không AI (rule-based) |

## 3. Conversation Guide (phiên bản cuối)

Bản đầy đủ (v1, sau 3 cuộc phỏng vấn): [conversation-guide.md](conversation-guide.md).

**Big 3:**
1. Sau họp, người nhận việc biết việc và hạn của mình bằng cách nào, và có đúng không? (hành vi)
2. Lần gần nhất có sự cố quên hạn / làm sai / làm trùng: tốn gì, xử lý ra sao? *(câu "đáng sợ": nếu không ai kể được sự cố, pain có thể nhỏ)*
3. Nếu đã có biên bản hoặc ghi chú chung, có ai mở lại không, vào lúc nào? *(câu "đáng sợ": nếu có mà không dùng, biên bản không phải barrier)*

**Story opener (v1):** "Kể mình nghe về buổi họp nhóm gần nhất của bạn. Lúc buổi họp đó kết thúc, cả nhóm đã chốt các việc cần làm tiếp theo như thế nào?"

**Đã sửa gì và vì sao (từ 3 cuộc phỏng vấn):**

| Sửa gì | Vì sao |
|---|---|
| Story opener đổi từ "họp xong thì chuyện gì xảy ra tiếp theo?" sang câu quá khứ neo vào lúc họp kết thúc | Người được hỏi (Hoàng) không hiểu ý và phải hỏi lại |
| Tách câu gộp 3–4 ý thành 1 câu chính + probe riêng | Câu gộp khiến trả lời chung chung hoặc phải hỏi lại (Hoàng, Hiếu) |
| Bỏ "Theo bạn sẽ để lại hậu quả gì?", luôn Anchor "lần gần nhất" trước khi hỏi hậu quả | Câu tương lai cho ra câu trả lời giả định, không phải sự kiện (Hoàng) |
| Bỏ các câu Có/Không và bình luận chen ngang ("đúng không?", "đây là miscommunication") | Mớm lời và diễn giải thay vì đào hành vi (Hoàng, Hiếu) |
| Thêm probe: "Lúc giao việc, người giao đã chốt rõ ai làm gì và hạn khi nào chưa?" | Lỗi có thể nằm ngay trong lúc họp, không chỉ sau họp (Hoàng) |
| Thêm probe: "Vì sao đã xác nhận / đã có ghi chú mà vẫn hiểu nhầm hoặc không mở lại? Chuyện này lặp lại mấy lần?" | Bỏ lỡ tín hiệu ở phỏng vấn của Huy và Hiếu |
| Hỏi câu tuyển người (recruitment check) riêng ở đầu buổi | Hiếu và Hoàng bỏ sót bước này |

## 4. Practice Reflection

### Đỗ Minh Hiếu – 2A202603402

*(Bản nháp dựa trên transcript của chính lượt phỏng vấn này, có sự hỗ trợ của Claude; Hiếu cần nghe lại bản ghi và sửa cho đúng cảm nhận của mình. Xem AI Support Log.)*

1. **Câu hỏi nào giúp user kể một tình huống cụ thể?** Câu hỏi "lần gần nhất sau một buổi họp mà ông hoặc ai đó không biết phải làm gì, quên deadline hay làm sai việc thì nhóm xử lý thế nào và hậu quả gì?" giúp user kể việc tuần trước hai người cùng làm phần số liệu vì ai cũng tưởng người kia chưa làm, mất khoảng 2 tiếng. Câu mở đầu về buổi họp gần nhất cũng cho ra chi tiết cụ thể: họp 40 phút trên Meet, 4 người, họp xong không ai nói ai làm gì.
2. **Chỗ nào cần làm tốt hơn?** (a) Có câu gộp nhiều ý và có phần Có/Không ("Ông có ghi lại ở đâu hay có ai nhắn cho ông không?"). (b) Chen nhận xét của mình ("Ây da… cái này gọi là miscommunication") thay vì hỏi tiếp. (c) Bỏ lỡ tín hiệu: user nói có bạn ghi vào Google Doc nhưng không mở, mình không hỏi vì sao không mở. (d) Kết thúc sớm sau câu về biên bản, chưa hỏi mở lại bao nhiêu lần và ghi chú riêng của user gồm những gì.
3. **Nhóm đã sửa Conversation Guide ở đâu và vì sao?** Xem bảng ở mục 3: đổi story opener sang thì quá khứ, tách câu gộp, bỏ câu tương lai và câu Có/Không, thêm probe về việc chốt việc/hạn trong lúc họp và probe "vì sao đã có ghi chú mà vẫn không dùng". Lý do: các lỗi này xuất hiện trong cả ba cuộc phỏng vấn của nhóm.

### Lê Văn Hoàng – 2A202603357

1. **Câu hỏi giúp user kể tình huống cụ thể:**
   - Hiệu quả nhất là pha phản xạ **Anchor** ở Câu 4 (`03:27`: *“Cái hôm gần nhất, cái hôm gần nhất đi!”*) khi P2 bắt đầu trả lời chung chung (*“tùy hôm có người ghi, có hôm họp nhanh…”*), nhờ đó chốt được sự thật cụ thể là buổi họp Build Phase gần nhất **không hề có ai ghi biên bản**.
   - Ngoài ra, Câu 2 và Câu 3 đã giúp P2 bộc lộ hai chi tiết thực tế quan trọng: bạn chỉ tự nhớ trong đầu không ghi chép ra ngoài, và ngay trong lúc họp **deadline nhiều khi không được nêu (state) rõ ràng** nên rời họp là quên hỏi lại leader.
2. **Chỗ cần làm tốt hơn ở lần phỏng vấn thật:**
   - **Đặt câu hỏi giả định/tương lai làm lệch dữ liệu sang suy đoán (`02:52`):** Khi P2 đang kể chuyện thường quên hạn ở Câu 3, mình lại hỏi *“Theo bạn thấy thì đấy **sẽ** để lại hậu quả gì?”*, khiến P2 trả lời bằng câu giả định (*“**sẽ** ảnh hưởng tiến độ… **sẽ** bị khiển trách”*) thay vì kể lại một lần trễ hạn thực tế đã xảy ra và mất bao lâu để khắc phục.
   - **Hỏi câu đánh giá/dẫn dắt Có–Không (`01:15` & `01:55`):** Hỏi *“Buổi họp đó ok chứ? Thành công như mong đợi chứ?”* làm người nghe bối rối hỏi ngược lại (*“Ok tức là thế nào nhỉ?”*), và câu *“Tức là bạn không cần phải ghi lại đúng không?”* hơi mớm lời xác nhận thay vì hỏi mở.
   - **Đọc câu hỏi gộp nhiều vế & kết thúc sớm (03:36):** Đọc liền 3–4 ý trong một lượt hỏi làm người nghe phải hỏi lại nghĩa cụm *“chuyện gì sẽ xảy ra tiếp theo”* (`00:49`), đồng thời bỏ lỡ cơ hội dùng probe đào sâu vào lần gần nhất P2 bị khiển trách. Ngoài ra cần xin phép trước khi bấm thu âm và hỏi rõ câu *Recruitment check* đầu buổi.
3. **Nhóm đã sửa Conversation Guide ở đâu và vì sao:**
   - **Sửa Câu 1 (Story opener):** Bỏ cụm mơ hồ dùng thì tương lai *“họp xong thì chuyện gì xảy ra tiếp theo?”*, đổi thành câu quá khứ neo thẳng vào cuối buổi họp: *“Lúc buổi họp đó kết thúc, cả nhóm đã chốt các việc cần làm tiếp theo như thế nào?”* (vì thực tế P2 không hiểu ý và phải hỏi lại ở `00:49`).
   - **Tách câu gộp nhiều ý (Câu 2, 3, 4) thành 1 câu chính ngắn + các probe lẻ:** Tránh đọc một mạch 3–4 câu hỏi nhỏ khiến người được hỏi trả lời chung chung bằng chữ *“thường xuyên / đôi khi”*; bổ sung nhắc nhở bắt buộc dùng **Anchor** (*“Lần gần nhất chuyện đó xảy ra cụ thể là hôm nào, đã phải xử lý ra sao?”*) trước khi hỏi về hậu quả, tuyệt đối không hỏi *“Theo bạn sẽ để lại hậu quả gì?”*.
   - **Bổ sung probe kiểm tra độ rõ ràng ngay trong lúc họp:** Thêm probe *“Lúc giao việc trong buổi họp đó, người giao đã chốt rõ những thông tin gì (ai làm, hạn cụ thể khi nào)?”*, vì phỏng vấn cho thấy gốc rễ quên hạn có thể nằm ngay từ lúc họp chưa chốt deadline rõ ràng chứ không chỉ do thiếu biên bản sau họp.

### Nguyễn Quang Huy – 2A202603768

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   - Nhóm người dùng không cần một file biên bản dài; họ chỉ nhắn tóm tắt vài gạch đầu dòng vào Zalo rồi thả tim xác nhận.
   - Dù đã có tin nhắn tóm tắt, sự cố vẫn xảy ra vì tin nhắn nhanh bị trôi và user chỉ mở lại đúng 1 lần lúc bắt đầu làm, dẫn đến hai bạn hiểu nhầm phần tổng hợp số liệu và sát hạn mới phát hiện. Điều này ủng hộ giả thuyết về thông tin bị trôi/thiếu kiểm tra chéo, nhưng làm yếu giả định rằng chỉ cần tạo "biên bản đầy đủ" là đủ giải quyết.

2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   - **Hiệu quả:** Câu 3 (*lần gần nhất có người không chắc việc*) mở ra câu chuyện thật có hậu quả rõ (mất 20 phút tìm tin nhắn cũ và gọi họp lại, 2 bạn thức thêm gần 2 tiếng làm bù); Câu 4 (*mở lại ghi chú bao nhiêu lần*) cho thấy rõ thực tế tin nhắn bị trôi.
   - **Bỏ lỡ tín hiệu:** Bỏ lỡ cơ hội hỏi kỹ hơn khi user nhắc vụ 2 bạn hiểu nhầm số liệu (chưa hỏi thêm vì sao đã thả tim xác nhận trên Zalo mà vẫn hiểu nhầm, và tình huống này lặp lại bao nhiêu lần).

3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   - **Hỏi ai:** Hỏi thêm trực tiếp người làm nhóm trưởng( hoặc thành viên nhận việc) để thấy rõ công sức theo dõi tiến độ.
   - **Hỏi gì:** Hỏi thêm "Vì sao đã thả tim xác nhận phần việc của mình mà vẫn bị hiểu nhầm?"

## 5. AI Support Log

- Claude (Claude Code) hỗ trợ Hiếu: giải thích cấu trúc bài lab, gợi ý cách chuyển solution directive thành capability trung tính, tạo khung repo/checklist.
- Hiếu tự viết capability trung tính (Chặng 1, mục 1); Claude chỉ nhận xét và gợi ý hướng sửa.
- Claude KHÔNG tạo dữ liệu phỏng vấn hay quote. Interview Record và các quote của Hiếu được trích từ transcript thật (`interview/2A202603402-transcript.md`, từ bản ghi `interview/2A202603402-recording.m4a`).
- Hiếu nhờ Claude soạn nháp phần Problem Hypothesis Brief (mục Evidence, chốt giả thuyết, Parking Lot), Conversation Guide v1 và Practice Reflection của Hiếu do hết giờ. Các phần này là nháp có thể sai/hời hợt: Hiếu cần nghe lại bản ghi và sửa Reflection theo cảm nhận của mình. Claude cũng merge hai nhánh của Hoàng và Huy vào main, giữ nguyên nội dung của hai bạn.
- Antigravity hỗ trợ Hoàng (`2A202603357`): chép lời nguyên văn sang `interview/2A202603357-transcript.md`, tổng hợp facts & exact quotes từ file ghi âm thật (`interview/2A202603357-recording.m4a`) vào `interview/2A202603357-notes.md` và gợi ý nháp Practice Reflection để Hoàng rà soát lại. Toàn bộ dữ kiện, câu nói trích dẫn và lỗi phỏng vấn đều lấy từ bản thu âm thực tế, không tự bịa dữ liệu.
- Điểm AI hời hợt/sai và cách nhóm sửa: Ban đầu khung câu hỏi nháp (Câu 1: *“họp xong chuyện gì xảy ra tiếp theo?”* và các câu ghép nhiều vế do AI hỗ trợ soạn ở v0) nghe trên giấy có vẻ ổn nhưng khi Hoàng mang đi hỏi thật thì người nghe bị khựng lại hỏi *“tức là sao bạn nhỉ?”*; nhóm đã phát hiện qua thực hành và tách lại thành câu ngắn, cụ thể hơn ở bản Conversation Guide cuối.
- Nguyễn Quang Huy: sử dụng Gemini để tổng hợp yêu cầu từng chặng của bài lab, dùng AI để diễn đạt ý đầy đủ hơn.
