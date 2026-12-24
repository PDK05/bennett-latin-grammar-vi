# Hướng dẫn dịch: Bennett's New Latin Grammar → tiếng Việt

## Đầu vào / đầu ra
- Đầu vào: `chunk-NN.txt`, mỗi dòng là `KEY<TAB>innerHTML` của một đoạn (p / td / h*) trong sách.
- Đầu ra: file JS `out-NN.js` (nếu dài, chia thành `out-NN-a.js`, `out-NN-b.js`, …), dạng:
  ```js
  Object.assign(window.VI, {
  1234: `bản dịch innerHTML`,
  1235: `...`,
  });
  ```
- Chuỗi đặt trong dấu backtick. Nếu nội dung có dấu backtick ` hoặc `${` thì escape thành \` và \${.
- Dòng nào KHÔNG có gì cần dịch (chỉ là chữ/dạng từ Latin, số, ký hiệu, tên viết tắt tác phẩm) thì BỎ QUA, không ghi vào đầu ra.
- Dòng nào có dịch thì phải ghi lại TOÀN BỘ innerHTML của đoạn (cả phần Latin giữ nguyên), vì bản dịch sẽ thay thế hẳn nội dung đoạn đó.
- Kiểm tra cuối: chạy `node -e "global.window={VI:{}};require('<đường dẫn file>');console.log(Object.keys(window.VI).length)"` cho từng file đầu ra; phải chạy không lỗi.

## Quy tắc giữ nguyên
- Giữ nguyên MỌI thẻ HTML và thuộc tính: `<b>`, `<i>`, `<a name="sect23">`, `<a href="#Nt_12">`, `<sup>`, `<br />`, `<font class="sc">`, `&nbsp;`… Không thêm, không bớt anchor.
- Giữ nguyên mọi từ, câu, dạng từ tiếng Latin (thường in **đậm**), kể cả dấu trường độ ā ē ī ō ū ă ĕ ĭ ŏ ŭ và dấu trọng âm ´.
- Giữ nguyên trích dẫn nguồn (vd. `Caes. B.G. 1.2.3`, `Cic. Cat. 1.1`, `Liv.`), số mục §, ký hiệu.
- Viết tắt cách trong bảng biến cách dịch thành tên đầy đủ (12/2026): Nom. → Chủ cách, Gen. → Thuộc cách, Dat. → Dữ cách, Acc. → Tân cách, Voc. → Hô cách, Abl. → Ly cách, Loc. → Phương vị cách; cũng như Sing./Plur. trong tiêu đề cột → dịch thành "Số ít"/"Số nhiều".

## Quy tắc dịch
- Dịch phần giải thích tiếng Anh sang tiếng Việt chuẩn mực, rõ ràng, văn phong sách giáo khoa.
- Câu/từ dịch nghĩa tiếng Anh của ví dụ Latin (thường in *nghiêng*) → dịch sang tiếng Việt, vẫn in nghiêng.
- Khi tác giả bàn về chính từ/cách diễn đạt TIẾNG ANH (so sánh Anh–Latin), giữ từ tiếng Anh in nghiêng và thêm nghĩa tiếng Việt trong ngoặc nếu cần.
- "as," / "as,—" trước ví dụ → "ví dụ," / "ví dụ,—". "i.e." → "tức là", "viz." → "cụ thể là", "etc." → "v.v.", "e.g." → "chẳng hạn", "cf./compare" → "so sánh", "N<font class="sc">OTE</font>" → "L<font class="sc">ƯU Ý</font>", "B.C." → "TCN", "A.D." → "CN".

## Bảng thuật ngữ (dùng thống nhất)
| English | Tiếng Việt |
|---|---|
| Nominative / Genitive / Dative | Chủ cách / Thuộc cách / Dữ cách |
| Accusative / Vocative / Ablative / Locative | Tân cách / Hô cách / Ly cách / Phương vị cách |
| case / declension / First Declension | cách / biến cách / Biến cách thứ nhất |
| conjugation / First Conjugation | lối chia động từ / Lối chia thứ nhất |
| inflection | biến tố |
| stem / root / suffix / prefix / ending | gốc từ / căn tố / hậu tố / tiền tố / đuôi |
| enclitic | tiểu từ phụ tố |
| masculine / feminine / neuter / common gender | giống đực / giống cái / giống trung / giống chung |
| singular / plural | số ít / số nhiều |
| noun / adjective / pronoun / verb / adverb | danh từ / tính từ / đại từ / động từ / trạng từ |
| preposition / conjunction / interjection / particle | giới từ / liên từ / thán từ / tiểu từ |
| Indicative / Subjunctive / Imperative | Chỉ định thức / Giả định thức / Mệnh lệnh thức |
| Infinitive / Participle / Gerund / Gerundive / Supine | Nguyên mẫu / Phân từ / Danh động từ / Tính động từ (gerundive) / Supinum |
| Present / Imperfect / Future | Hiện tại / Quá khứ chưa hoàn thành / Tương lai |
| Perfect / Pluperfect / Future Perfect | Hoàn thành / Quá khứ hoàn thành / Tương lai hoàn thành |
| Active / Passive voice | thể Chủ động / thể Bị động |
| Deponent verbs / Semi-deponent | Động từ dạng bị động nghĩa chủ động (deponent) / bán deponent |
| principal parts | các dạng chính |
| Positive / Comparative / Superlative | Nguyên cấp / So sánh hơn / So sánh nhất |
| Personal / Reflexive / Possessive / Demonstrative pronoun | Đại từ nhân xưng / phản thân / sở hữu / chỉ định |
| Relative / Interrogative / Indefinite pronoun | Đại từ quan hệ / nghi vấn / bất định |
| subject / predicate / object / apposition | chủ ngữ / vị ngữ / tân ngữ / đồng vị ngữ |
| clause / main clause / subordinate clause | mệnh đề / mệnh đề chính / mệnh đề phụ |
| Purpose / Result / Causal / Temporal clause | mệnh đề chỉ Mục đích / Kết quả / Nguyên nhân / Thời gian |
| Conditional sentences / Concessive clauses | Câu điều kiện / mệnh đề Nhượng bộ |
| Indirect Discourse (Ōrātiō Oblīqua) | Lời gián tiếp |
| Indirect question | câu hỏi gián tiếp |
| Sequence of Tenses | Phối hợp thì |
| Ablative Absolute | Ly cách tuyệt đối |
| Ablative of Means / Cause / Manner / Association | Ly cách công cụ / nguyên nhân / cách thức / liên kết |
| Dative of Purpose / Reference | Dữ cách chỉ mục đích / quan hệ |
| Hortatory / Jussive / Optative / Deliberative / Potential / Prohibitive subjunctive | Giả định thức Khuyến khích / Truyền lệnh / Ước nguyện / Cân nhắc / Khả năng / Cấm đoán |
| transitive / intransitive / impersonal verb | ngoại động từ / nội động từ / động từ vô nhân xưng |
| Prosody / quantity / accent / syllable | Thi luật / trường độ / trọng âm / âm tiết |
| long / short / common syllable | âm tiết dài / ngắn / chung |
| foot / verse / metre / caesura / elision | bước thơ / câu thơ / vận luật / chỗ ngắt (caesura) / phép lược âm (elision) |
| Dactylic Hexameter / Pentameter / Iambic Trimeter | Thơ sáu bước dactyl / năm bước / ba nhịp iamb |
| Mutes / Liquids / Nasals / Spirants | âm tắc / âm lỏng / âm mũi / âm xát |
| voiced / voiceless | hữu thanh / vô thanh |
| Word-formation / derivation / compound | Cấu tạo từ / phái sinh / từ ghép |

Văn phong: câu tiếng Việt tự nhiên, rõ ràng như sách giáo khoa; câu ví dụ dịch sát nghĩa nhưng mượt.

## Thuật ngữ bổ sung (đã dùng ở các đoạn trước — giữ thống nhất)
- Giống viết tắt m./f./n./c. → đực / cái / trung / chung (vd. "<b>Lapis</b>, đực, <i>hòn đá</i>").
- termination → đuôi kết; case-ending → đuôi cách; Oblique Cases → các cách gián tiếp.
- Mute-/Liquid-/Nasal-/s-Stems → gốc âm tắc / gốc âm lỏng / gốc âm mũi / gốc s; ĭ-Stems → gốc ĭ; Consonant-Stems → gốc phụ âm.
- Proper/Common/Concrete/Abstract/Collective nouns → danh từ riêng/chung/cụ thể/trừu tượng/tập hợp. Indeclinable → không biến cách. Wanting → Không có.
- Volitive Subjunctive → Giả định thức Ý chí; Clauses of Characteristic → Mệnh đề chỉ Đặc tính; Adversative → Tương phản; Proviso → Điều kiện ràng buộc.
- Implied Indirect Discourse → Lời gián tiếp ngầm; Subjunctive by Attraction → Giả định thức do hấp dẫn (attraction).
- Coördinate Conjunctions → Liên từ đẳng lập; Reciprocal → Đại từ tương hỗ; Intensive Pronoun → Đại từ nhấn mạnh; Pronominal Adjectives → Tính từ đại danh.
- Periphrastic Conjugation → Lối chia uyển ngữ (periphrastic); penult → âm tiết áp chót; antepenult → âm tiết thứ ba từ cuối.
- PART → P<font class="sc">HẦN</font>; CHAPTER → C<font class="sc">HƯƠNG</font>.
- Tiêu đề bảng viết hoa nhỏ: M<font class="sc">ASCULINE</font> → G<font class="sc">IỐNG ĐỰC</font> (tương tự GIỐNG CÁI, GIỐNG TRUNG); SINGULAR./PLURAL. → SỐ ÍT./SỐ NHIỀU.
- Trong câu văn: "Nom. Sing." → "Chủ cách số ít". Ô bảng chỉ có Nom./Gen./… cũng dịch thành tên cách đầy đủ.
- Heteroclites → Danh từ hỗn cách; Heterogeneous → Danh từ dị giống; Defective → khuyết thiếu.
- Cardinals/Ordinals/Distributives/Numeral Adverbs → Số đếm/Số thứ tự/Số phân phối/Trạng từ chỉ số.
- Lỗi gõ trong bản gốc: giữ nguyên, không sửa.
- Tên các cách (đã chốt với người dùng): Chủ cách, Thuộc cách, Dữ cách, Tân cách, Hô cách, Ly cách, Phương vị cách.
- Irregular / Defective / Impersonal Verbs → Động từ bất quy tắc / khiếm khuyết / vô nhân xưng. Finite verb → động từ hữu định.
- Đại từ trong câu dịch ví dụ: I → tôi, you (số ít) → anh/bạn (thou → ngươi), you (số nhiều) → các anh/các bạn, he → anh ta/ông ấy, they → họ.
- Lỗi đánh máy rõ ràng trong phần nghĩa tiếng Anh của bản gốc: dịch theo nghĩa đúng.
- mood → thức; Substantive Clause → Mệnh đề danh từ; Historical Present/Perfect → Hiện tại/Hoàn thành lịch sử.
- Protasis → Mệnh đề điều kiện (Protasis); Apodosis → Mệnh đề kết luận (Apodosis); First/Second/Third Type → Kiểu thứ nhất/hai/ba.
- antecedent → tiền ngữ; correlative → từ tương liên; lit. → nghĩa đen; Cum Inversum → Cum Inversum (cum đảo).
- Principal/Historical Tenses → thì Chính / thì Lịch sử; Principal/Historical Sequence → Phối hợp thì chính / lịch sử; contrary-to-fact → trái thực tế.
- Ly cách: Separation → chỉ sự Tách rời; Source → chỉ Nguồn gốc; Agent → chỉ Tác nhân; Comparison → chỉ sự So sánh; Accompaniment → chỉ sự Đi kèm; Degree of Difference → chỉ Mức độ chênh lệch; Quality → chỉ Phẩm chất; Price → chỉ Giá cả; Specification → chỉ Phương diện.
- Objective Genitive → Thuộc cách tân ngữ; Genitive of the Whole → Thuộc cách chỉ Toàn thể; Attributive/Predicate Adjective → Tính từ Thuộc ngữ / Vị ngữ.
- Chỉ mục tổng quát (GENERAL INDEX → CHỈ MỤC TỔNG QUÁT): dịch đầy đủ đề mục, bỏ viết tắt tiếng Anh ("nom. sing. of 1st decl." → "chủ cách số ít của biến cách thứ nhất", "constr." → "cấu trúc", "w." → "với"); giữ số mục, "f."/"ff." và link. Mục chỉ có Latin + số thì bỏ qua. Tên phép tu từ: tên Việt kèm thuật ngữ gốc trong ngoặc.
- Apodosis → mệnh đề kết luận (apodosis); Protasis → mệnh đề điều kiện (protasis). KHÔNG dùng "mệnh đề kết quả" (dành cho Result clause).

## Thuật ngữ đã thống nhất (2026-12-24)
- Defective → khuyết thiếu (không dùng "khiếm khuyết"); Indeclinable → không biến cách.
- Objective / Subjective Genitive → Thuộc cách Tân ngữ / Thuộc cách Chủ ngữ.
- Synecdochical acc. → tân cách cục bộ; Cognate acc. → tân cách cùng gốc; middle voice → thể trung gian.
- Inceptive/Inchoative → khởi phát; Intensive verb → động từ nhấn mạnh; Denominative → động từ phái sinh từ danh từ; Diminutive → từ giảm nhẹ; Patronymic → tên phụ hệ; Conative → mưu toan; contraction → sự rút gọn.
- Period → chu cú; post-positive → hậu trí; guttural → âm họng; Attributive → định ngữ; Periphrastic → lối chia uyển ngữ.
- Consecutive/Result clause → mệnh đề chỉ Kết quả; Final/Purpose clause → mệnh đề chỉ Mục đích.
- Tu từ: chiasmus → phép đảo chéo; hyperbaton → phép đảo trật tự từ; tmesis → phép tách từ; hendiadys → phép nhất ý nhị từ; asyndeton → phép lược liên từ; polysyndeton → phép đa liên từ; synchysis → lối sắp xếp đan xen; alliteration → phép điệp âm đầu; anastrophe → phép đảo vị trí giới từ.
- Thi luật: thesis → phách mạnh (âm tiết nhận ictus); arsis → phần còn lại của bước thơ; bucolic diaeresis → chỗ ngắt đồng quê.

## Thuật ngữ theo Wikipedia tiếng Việt (2026-12-24)
Có bài trên vi.wikipedia thì dùng tên bài: stem → từ cán (không dùng "gốc"); guttural/velar → âm ngạc mềm; patronymic → phụ danh; metre → nhịp thơ; predicative (Predicate Noun/Adjective/Accusative…) → thuộc ngữ (vị ngữ chỉ dùng cho predicate của câu); onomatopoeia → từ tượng thanh; Italic languages → nhóm ngôn ngữ gốc Ý. Periphrastic → phức hợp ("uyển ngữ" là euphemism). Ngoại lệ do người dùng chốt: tên các cách.
