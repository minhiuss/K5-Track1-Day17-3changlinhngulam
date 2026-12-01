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

## 3. Conversation Guide (bản nhóm đã dùng để phỏng vấn)

Dưới đây là bản v0 mà cả ba thành viên mang đi phỏng vấn thật. Bản chỉnh sau phỏng vấn (v1) và lý do sửa nằm ở [conversation-guide.md](conversation-guide.md).

### Tiêu chí tuyển người

Chúng tôi cần nói chuyện với người đã **họp nhóm (học hoặc làm việc) trong vòng 7 ngày gần đây, rồi sau đó phải theo dõi ai làm việc gì**.

**Recruitment check** (chỉ để lọc người, không tính là evidence): "Trong 7 ngày gần đây bạn có họp nhóm không? Sau họp có việc nào được chia cho bạn hoặc cho người khác không?" Nếu không, cảm ơn và đổi người.

### Lời mở đầu

"Mình đang tìm hiểu cách các nhóm làm việc sau những buổi họp. Mình không bán hay giới thiệu gì cả, chỉ muốn nghe chuyện thật của bạn; không có câu trả lời đúng hay sai. Mình có thể ghi âm để nghe lại cho đủ ý, chỉ dùng để học, không chia sẻ công khai. Bạn đồng ý cho mình ghi âm không?" (Chỉ ghi âm khi họ đồng ý.)

### 4 câu hỏi

**Câu 1 – Story opener (kể câu chuyện gần nhất)**
"Kể mình nghe về buổi họp nhóm gần nhất của bạn: họp về chuyện gì, có những ai, và họp xong thì chuyện gì xảy ra tiếp theo?"

**Câu 2 – Hành vi: bạn biết việc của mình bằng cách nào?**
"Sau buổi họp đó, làm thế nào bạn biết mình phải làm gì và hạn khi nào? Bạn đã ghi lại ở đâu, hay ai nhắn cho bạn?"

**Câu 3 – Khó khăn, workaround, hậu quả (câu có thể làm giả thuyết yếu đi)**
"Kể mình nghe lần gần nhất sau họp mà bạn hoặc ai đó không chắc ai làm việc gì, quên hạn, hoặc làm sai việc. Lúc đó bạn đã làm gì để xử lý, và việc đó mất bao lâu hoặc kéo theo hậu quả gì?"
*Nếu họ nói chưa từng gặp chuyện như vậy: ghi lại nguyên văn. Đây là evidence cho thấy pain có thể nhỏ.*

**Câu 4 – Câu "đáng sợ": biên bản có ai đọc không?**
"Buổi họp gần nhất đó có ai ghi lại biên bản hoặc ghi chú chung không? Nếu có thì ai làm, và sau đó bạn đã mở lại nó bao nhiêu lần, vào lúc nào?"
*Nếu không ai ghi, hoặc ghi xong không ai mở lại: giả thuyết "biên bản giúp ích" yếu đi. Không cố cứu giả thuyết.*

### Probe bank (chỉ dùng khi cần đào sâu)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Lần gần nhất trước đó là khi nào?"

### Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi quay lại việc họ đang làm hiện tại |
| Câu chung chung / lời hứa tương lai ("thường thì…", "mình sẽ…") | Anchor | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng hoặc feature request | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" |

### Lưu ý khi phỏng vấn

- Không cho người được phỏng vấn xem solution; không nhắc "AI", "tự động ghi biên bản", "nhắc việc".
- Không hỏi "bạn có muốn / có dùng không". Chỉ hỏi chuyện đã xảy ra.
- Nói ít, nghe nhiều, ghi facts trước, diễn giải sau; ghi lại ít nhất một exact quote.
- Ghi tên và cách liên lạc người được phỏng vấn (họ thử prototype ở Day 19).

### Lịch sử chỉnh sửa (điền sau phỏng vấn)

| Sửa gì | Vì sao |
|---|---|
| TODO | TODO |

## 4. Insight Summary

*Kết quả của 3 cuộc phỏng vấn với người ngoài nhóm. Chưa đủ để kết luận "validated".*

### 4.1 Bảng gom insight

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết: ủng hộ / bác bỏ / chưa rõ |
|---|---|---|---|
| Hiếu (P1) | *"họp xong thì mọi người out chứ không ai nói với ai là cần phải làm điều gì cụ thể."* Rồi: *"Hôm sau mình nhắn nhóm hỏi lại khi nào hết hạn thì mới biết là vào thứ Sáu."* | Việc và hạn không được chốt rõ lúc kết thúc họp, user phải hỏi lại sau | Ủng hộ A |
| Hiếu (P1) | *"Có bạn trong nhóm viết biên bản vào group chat nhưng trông rất dài và thường không ai muốn đọc cả."* | Biên bản có tồn tại nhưng dài nên bị bỏ qua, user dùng ghi chú riêng | Ủng hộ B; làm yếu giả định "có biên bản là đủ" |
| Hoàng (P2) | *"Thật ra có một số cái là mình cũng không rõ là khi nào mới là hạn ấy, lúc đấy mình cũng quên mất không hỏi lại leader."* (01:50) | Hạn có thể không được nói rõ ngay trong lúc họp; user không hỏi lại | Ủng hộ A (barrier nằm trong lúc họp) |
| Hoàng (P2) | *"Hôm gần nhất thì không có bạn ạ."* (03:22, nói về việc có người ghi lại không) | Họp nhanh/đột xuất thì không có biên bản nào | Ủng hộ A; B không áp dụng được ở buổi này |
| Huy (P3) | *"Sau buổi họp mình mở lại tin nhắn đó đúng một lần... Thì sau đó tin nhắn bị trôi nên mình không mở lại nữa."* | Dù đã có tóm tắt ngắn, nó chỉ được mở một lần rồi trôi; sát hạn mới phát hiện hai người hiểu nhầm phần số liệu (mất ~20 phút tìm lại, ~2 tiếng làm bù) | Ủng hộ B ở dạng "có nhưng không dùng"; làm yếu giả định "tạo biên bản đầy đủ là đủ" |

### 4.2 Đối chiếu nhanh

1. **Lặp lại ở ≥2 người:** (a) có sự cố làm trùng hoặc làm bù tốn khoảng 2 tiếng (Hiếu, Huy); (b) biên bản/tóm tắt có sẵn nhưng không được dùng đúng cách (Hiếu, Huy); (c) tự ghi hoặc tự nhớ riêng thay vì dựa vào biên bản (Hiếu, Hoàng).
2. **Được ủng hộ:** A (việc/hạn không được chốt rõ): Hiếu, Hoàng. B (có thông tin nhưng không dùng): Hiếu, Huy. **Chưa ai bác bỏ** giả thuyết nào, nhưng cũng chỉ có 3 người cùng nhóm tuổi học viên.
3. **Bất ngờ:** không phải ai cũng có biên bản (Hoàng); biên bản ngắn kiểu tóm tắt Zalo vẫn không ngăn được hiểu nhầm (Huy); lỗi có thể nằm ngay trong lúc giao việc miệng.
4. **Vẫn chỉ là giả định:** tần suất thật của sự cố; chi phí khi ở môi trường đi làm; người dùng có dùng và tin một danh sách việc do AI tạo hay không (chưa hề được hỏi, vì không cho xem solution).

### 4.3 Insight Summary

1. **Việc và hạn thường không được chốt rõ khi họp kết thúc, nên người nhận việc phải tự nhớ hoặc hỏi lại.** *"họp xong thì mọi người out chứ không ai nói với ai là cần phải làm điều gì cụ thể."* (Hiếu, P1) · *"...lúc đấy mình cũng quên mất không hỏi lại leader."* (Hoàng, P2)
2. **Có biên bản chưa đủ: biên bản dài hoặc tin nhắn dễ trôi thì không ai dùng lại.** *"...trông rất dài và thường không ai muốn đọc cả."* (Hiếu, P1) · *"...tin nhắn bị trôi nên mình không mở lại nữa."* (Huy, P3)
3. **Hậu quả thật nhưng ở mức vài tiếng, không phải thảm họa.** Làm trùng hoặc làm bù mất khoảng 2 tiếng (Hiếu, P1: *"mất khoảng 2 tiếng và kết quả là bị làm trùng"*; Huy, P3: hai bạn thức thêm gần 2 tiếng).

**Giả thuyết của nhóm: chưa đủ bằng chứng.** Pain (quên/hiểu nhầm việc và hạn sau họp) xuất hiện ở cả 3 người, nhưng chỉ 3 cuộc phỏng vấn nên chưa thể kết luận. Giả định "chỉ cần tạo biên bản đầy đủ là đủ" bị làm yếu đi.

**Ẩn số còn lại:** (1) Sự cố xảy ra thường xuyên cỡ nào và có tốn hơn vài tiếng không? (2) Người dùng có mở và tin một danh sách việc ngắn, có người chịu trách nhiệm, thay vì một biên bản dài? (3) Trưởng nhóm và người viết biên bản (actor khác) có cùng pain không? Cần hỏi thêm hoặc thử ở Day 19.

## 5. Reflection

### Đỗ Minh Hiếu – 2A202603402

*(Bản nháp dựa trên transcript của chính lượt phỏng vấn này, có sự hỗ trợ của Claude; Hiếu cần nghe lại bản ghi và sửa cho đúng cảm nhận của mình. Xem AI Support Log.)*

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?** Mình thấy biên bản không phải chỗ nghẽn: nhóm của user vẫn có người viết biên bản trong group chat và ghi vào Google Doc, nhưng user *"lướt qua đúng phần của mình"* và *"không mở"* Google Doc. Giả thuyết ban đầu (có biên bản là đủ để mọi người biết việc và hạn) bị làm yếu đi; ủng hộ hơn là Pain B (có thông tin nhưng không dùng). Hậu quả có thật nhưng nhỏ: làm trùng phần số liệu, mất khoảng 2 tiếng.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?** Câu giúp nhất là câu hỏi lần gần nhất có người không biết phải làm gì, quên deadline hay làm sai việc; nó cho ra câu chuyện làm trùng 2 tiếng. Chỗ mình dẫn dắt: có câu gộp nhiều ý và Có/Không ("có ghi lại ở đâu hay có ai nhắn cho ông không?"), và chen nhận xét "Ây da… miscommunication" thay vì hỏi tiếp. Chỗ bỏ lỡ tín hiệu: user nói có bạn ghi vào Google Doc nhưng không mở, mình không hỏi vì sao không mở; và dừng sớm sau câu về biên bản, chưa hỏi mở lại mấy lần.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?** Hỏi ai: thêm một người ở vai trưởng nhóm hoặc người viết biên bản, vì họ có thể có pain khác người nhận việc. Hỏi gì: mỗi lượt một câu ngắn, bỏ câu Có/Không; thêm câu "Vì sao bạn không mở Google Doc đó?" và "Ghi chú riêng của bạn gồm những gì?".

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

## 6. AI Support Log

- Claude (Claude Code) hỗ trợ Hiếu: giải thích cấu trúc bài lab, gợi ý cách chuyển solution directive thành capability trung tính, tạo khung repo/checklist.
- Hiếu tự viết capability trung tính (Chặng 1); Claude chỉ nhận xét và gợi ý hướng sửa.
- Claude KHÔNG tạo dữ liệu phỏng vấn hay quote. Interview Record và các quote của Hiếu được trích từ transcript thật (`interview/2A202603402-transcript.md`, từ bản ghi `interview/2A202603402-recording.m4a`).
- Hiếu nhờ Claude soạn nháp phần Problem Hypothesis Brief (mục Evidence, chốt giả thuyết, Parking Lot), Conversation Guide v1 và Practice Reflection sau đó tự kiểm tra lại. Claude cũng merge hai nhánh của Hoàng và Huy vào main, giữ nguyên nội dung của hai bạn. Claude cũng soạn nháp Insight Summary (mục 4) và viết lại Reflection của Hiếu theo câu hỏi mới của Chặng 4, từ ba bản Interview Record và transcript thật của nhóm; bảng và nhận định cần cả nhóm rà soát lại.
- Antigravity hỗ trợ Hoàng (`2A202603357`): chép lời nguyên văn sang `interview/2A202603357-transcript.md`, tổng hợp facts & exact quotes từ file ghi âm thật (`interview/2A202603357-recording.m4a`) vào `interview/2A202603357-notes.md` và gợi ý nháp Practice Reflection để Hoàng rà soát lại. Toàn bộ dữ kiện, câu nói trích dẫn và lỗi phỏng vấn đều lấy từ bản thu âm thực tế, không tự bịa dữ liệu.
- Điểm AI hời hợt/sai và cách nhóm sửa: Ban đầu khung câu hỏi nháp (Câu 1: *“họp xong chuyện gì xảy ra tiếp theo?”* và các câu ghép nhiều vế do AI hỗ trợ soạn ở v0) nghe trên giấy có vẻ ổn nhưng khi Hoàng mang đi hỏi thật thì người nghe bị khựng lại hỏi *“tức là sao bạn nhỉ?”*; nhóm đã phát hiện qua thực hành và tách lại thành câu ngắn, cụ thể hơn ở bản Conversation Guide cuối.
- Nguyễn Quang Huy: sử dụng Gemini để tổng hợp yêu cầu từng chặng của bài lab, dùng AI để diễn đạt ý đầy đủ hơn.
