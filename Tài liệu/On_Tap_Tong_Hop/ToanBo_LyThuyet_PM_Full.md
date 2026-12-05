# TÀI LIỆU TOÀN BỘ LÝ THUYẾT QUẢN LÝ DỰ ÁN PHẦN MỀM (PMBOK® 6th Edition – Full 14 Chương)

> **Hướng dẫn dành cho AI (Antigravity):**
> Tài liệu này gộp đầy đủ **100% kiến thức lý thuyết môn Quản lý Dự án Phần mềm** của người dùng, gồm 2 phần lớn:
> - **PHẦN A – TỔNG HỢP CỐT LÕI TIẾNG VIỆT & ÁNH XẠ DỰ ÁN:** Hệ thống hóa toàn bộ khái niệm trọng tâm, giải nghĩa thuật ngữ Anh – Việt, sơ đồ quy trình, công thức tính toán (`PERT`, `CPM`, `EVM`, tài chính) và bảng liên hệ thực tế.
> - **PHẦN B – TOÀN VĂN CHI TIẾT 14 BỘ SLIDE GỐC TIẾNG ANH (`PM3_02` → `PM3_15`, tổng 1.674 trang slide):** Giữ nguyên nội dung chi tiết từng trang (`[Slide X]`), bao gồm đầy đủ 49 quy trình PMI, toàn bộ **ITTO (Inputs, Tools & Techniques, Outputs)**, định nghĩa, bảng phân biệt và ví dụ gốc trong slide để tra cứu chính xác mọi câu hỏi lý thuyết, trắc nghiệm hay bài tập tình huống.

---

# PHẦN A: BẢN TỔNG HỢP LÝ THUYẾT CỐT LÕI (TIẾNG VIỆT DỄ HIỂU)

# Cẩm Nang Cốt Lõi Môn Quản Lý Dự Án Phần Mềm (Từ Con Số 0)

Tài liệu này chắt lọc toàn bộ **hơn 1.400 trang slide tiếng Anh** trong thư mục `Slide PM (full)` (biên soạn theo chuẩn quốc tế **PMBOK® Guide – 6th Edition** của Viện Quản lý Dự án Hoa Kỳ PMI) thành một bức tranh mạch lạc bằng tiếng Việt, đồng thời chỉ rõ từng lý thuyết đang được áp dụng ở đâu trong `BaoCao_TLMS_Nhom10_v17.docx` (*Hệ thống Quản lý Vòng đời Đồ án và Khóa luận Sinh viên – TLMS*).

> [!IMPORTANT]
> **Bí quyết nắm môn học trong 1 câu:** Quản lý dự án theo chuẩn PMI không phải là tự nghĩ ra cách làm cảm tính, mà là **lập ra một bản kế hoạch chuẩn (Baseline)** cho Phạm vi – Thời gian – Chi phí, sau đó **đo lường thực tế so với kế hoạch** và **kiểm soát mọi thay đổi qua quy trình chính thức (Change Request)** để đưa dự án về đích đúng cam kết.

---

## Phần 1. Bức Tranh Toàn Cảnh & Khung Nền Tảng
*Tài liệu gốc:* `PM3_02_Project Management Framework_v1.0-6.pdf` và `PM3_03_Project Management Process_v1.0-4.pdf`

### 1.1. Dự án (Project) là gì? Khác gì Vận hành (Operation)?
- **Project (Dự án):** Một nỗ lực **tạm thời** (*temporary* — có ngày bắt đầu và ngày kết thúc rõ ràng) nhằm tạo ra một sản phẩm, dịch vụ hoặc kết quả **duy nhất** (*unique*), được làm rõ dần theo thời gian (*progressive elaboration*).
- **Operation (Vận hành):** Công việc lặp đi lặp lại hằng ngày để duy trì hệ thống sau khi bàn giao.
- *Ví dụ trong báo cáo TLMS:* Việc đội dự án xây dựng web TLMS từ `05/10/2026` đến khi đóng dự án `05/05/2027` là **Project**. Sau ngày `05/05/2027`, Trung tâm CNTT tiếp nhận hệ thống để duy trì chạy mỗi học kỳ là **Operation**.

| Khái niệm mở rộng | Ý nghĩa cốt lõi |
| :--- | :--- |
| **Project Management** | Áp dụng kiến thức, kỹ năng, công cụ và kỹ thuật vào các hoạt động để đạt yêu cầu dự án. |
| **Program (Chương trình)** | Nhóm các dự án **có liên quan chặt chẽ** với nhau, quản lý chung để đạt lợi ích mà quản lý lẻ từng dự án không có được. |
| **Portfolio (Danh mục đầu tư)** | Tập hợp các dự án, chương trình và vận hành (không nhất thiết liên quan kỹ thuật) nhằm đạt **mục tiêu chiến lược kinh doanh** của tổ chức. |
| **PMO (Project Management Office)** | Phòng ban chuẩn hóa quy trình quản lý dự án trong tổ chức. Có 3 mức quyền lực tăng dần: **Supportive** (hỗ trợ biểu mẫu, kiểm soát thấp) → **Controlling** (yêu cầu tuân thủ, kiểm soát vừa) → **Directive** (trực tiếp cử PM quản lý dự án, kiểm soát cao). |

### 1.2. Môi trường tổ chức & Vòng đời dự án
1. **Cấu trúc tổ chức (Organizational Structure) — Quyết định quyền lực của PM:**
   - **Functional (Chức năng):** Nhân viên thuộc các phòng chuyên môn (CNTT, Đào tạo...), trưởng phòng nắm quyền, PM hầu như không có quyền (chỉ như điều phối viên).
   - **Matrix (Ma trận — Weak / Balanced / Strong):** Nhân viên vừa báo cáo cho trưởng phòng chuyên môn, vừa làm cho PM. Quyền của PM tăng dần từ *Weak* → *Balanced* → *Strong*.
   - **Projectized (Theo dự án):** Lập đội riêng chuyên trách cho dự án, **PM có quyền cao nhất** với nhân sự và ngân sách.
2. **Hai đầu vào luôn xuất hiện khi lập kế hoạch (EEF & OPA):**
   - **EEF (Enterprise Environmental Factors — Yếu tố môi trường doanh nghiệp):** Những thứ khách quan bên ngoài đội dự án không tự sửa được mà phải tuân theo (văn hóa trường/công ty, quy định pháp lý, hạ tầng máy chủ sẵn có, phần mềm quản lý PMIS).
   - **OPA (Organizational Process Assets — Tài sản quy trình tổ chức):** "Kho báu nội bộ" giúp làm dự án nhanh hơn (biểu mẫu template, quy trình chuẩn, dữ liệu lịch sử các dự án cũ, bài học kinh nghiệm *Lessons Learned*).
3. **Vòng đời phát triển (Project Life Cycle):**
   - **Predictive (Dự đoán / Waterfall - Thác nước):** Chốt rõ phạm vi, lịch trình, chi phí ngay từ đầu; làm tuần tự Phân tích → Thiết kế → Code → Test → Triển khai. *(Dự án TLMS chọn cách này vì ngày go-live `05/04/2027` gắn cứng với đợt bảo vệ khóa luận, ngân sách nhà trường cần đường cơ sở cố định để duyệt chi, nhưng có kết hợp làm Prototype giao diện và UAT sớm để giảm rủi ro).*
   - **Iterative / Incremental / Adaptive (Agile):** Phạm vi linh hoạt, chia thành nhiều vòng lặp ngắn (Sprint) bàn giao từng phần sản phẩm chạy được khi yêu cầu ban đầu còn mờ mịt.

### 1.3. "Bản đồ 5 × 10" của toàn bộ môn học (49 Quy trình)
Toàn bộ 14 bộ slide bạn có được tổ chức xoay quanh ma trận **5 Nhóm Quy trình (Process Groups)** cắt ngang qua **10 Lĩnh vực Kiến thức (Knowledge Areas)** tạo thành 49 quy trình chuẩn của PMI:

```mermaid
flowchart LR
    I["1. Initiating (Khởi tạo: Xin phép bắt đầu)"] --> P["2. Planning (Lập kế hoạch: Chốt Baseline)"]
    P --> E["3. Executing (Thực thi: Làm ra sản phẩm)"]
    E --> MC["4. Monitoring & Controlling (Giám sát & Kiểm soát)"]
    MC -->|Điều chỉnh qua CR| P
    MC -->|Hành động khắc phục| E
    MC --> C["5. Closing (Đóng dự án: Nghiệm thu & Lưu bài học)"]
```

- **5 Nhóm Quy trình (Làm theo trình tự quản lý):**
  1. **Initiating (Khởi tạo):** Định nghĩa dự án ở mức cao, xác định các bên liên quan, ký **Project Charter** để chính thức trao quyền cho PM.
  2. **Planning (Lập kế hoạch):** Trả lời trọn vẹn *Làm cái gì? Khi nào xong? Hết bao nhiêu tiền? Ai làm? Rủi ro gì?* để khóa **Baseline**.
  3. **Executing (Thực thi):** Huy động đội ngũ, viết code, tích hợp, đảm bảo chất lượng, truyền thông để tạo ra sản phẩm (*Deliverables*).
  4. **Monitoring & Controlling (Giám sát & Kiểm soát):** Diễn ra **song song suốt dự án** — đo lường tiến độ/chi phí thực tế so với Baseline, kiểm tra chất lượng, nghiệm thu phạm vi và duyệt thay đổi.
  5. **Closing (Kết thúc):** Nghiệm thu cuối cùng, bàn giao sang vận hành, thanh quyết toán hợp đồng, tổng kết bài học kinh nghiệm (*Lessons Learned*) và giải phóng đội dự án.

> [!TIP]
> **Tránh nhầm lẫn kinh điển:** **5 Nhóm Quy trình KHÔNG PHẢI là các giai đoạn kỹ thuật** (như Phân tích, Thiết kế, Code, Test). Trong một giai đoạn kỹ thuật lớn, cả 5 nhóm quy trình quản lý này đều có thể lặp lại!

---

## Phần 2. Nhạc Trưởng Điều Phối & Quản Lý Các Bên Liên Quan
*Tài liệu gốc:* `PM3_04.Project Integration Management_v1.0-4.pdf` và `PM3_13.Project Stakeholder Management_v1.1.pptx`
*(Tương ứng với **Chương 2** trong báo cáo TLMS)*

### 2.1. Quản lý Tích hợp (Integration Management — Slide `PM3_04`)
Nếu các mảng khác (Phạm vi, Lịch, Chi phí...) do chuyên gia từng mảng tính toán, thì **Integration Management là việc riêng của Project Manager (PM)** để khâu tất cả thành một chỉnh thể thống nhất. Bốn khái niệm sống còn cần nhớ:

1. **Business Case & Lựa chọn dự án:** Lý do kinh tế/nghiệp vụ giải thích *tại sao dự án này đáng đầu tư* trước khi dự án bắt đầu.
2. **Project Charter (Văn kiện / Điều lệ dự án — Mục 2.8 báo cáo):**
   - Do **Project Sponsor (Nhà tài trợ — Ban Giám đốc Học viện)** ký ban hành.
   - Là "giấy khai sinh" chính thức của dự án và **trao thẩm quyền cho PM** sử dụng nguồn lực tổ chức (ví dụ trong TLMS: PM Lê Huy Đức được tự duyệt khoản chi ≤ 30 triệu VNĐ/hạng mục; vượt ngưỡng phải trình Sponsor).
   - Chứa mục tiêu cấp cao, các sản phẩm bàn giao chính (*Key Deliverables D01–D07*), mốc chính (*Milestones M-01 đến M-07*), ngân sách trần (`1.200 triệu VNĐ`), rủi ro tổng thể, và đi kèm **Assumption Log** (Sổ ghi Giả định `A01–A08` cần xác minh & Ràng buộc `C01–C05` cố định).
3. **Project Management Plan & 3 Đường cơ sở (Triple Baselines — Mục 2.12 báo cáo):**
   - Bản kế hoạch tổng thể gộp mọi kế hoạch thành phần và khóa **3 Đường cơ sở (Baselines)**: **Scope Baseline** (Phạm vi), **Schedule Baseline** (Lịch trình), **Cost Baseline** (Chi phí).
   - Khi đã khóa Baseline, không ai được tự ý sửa kế hoạch gốc nếu chưa qua quy trình duyệt thay đổi!
4. **Perform Integrated Change Control (Kiểm soát thay đổi tích hợp — Quy trình CR):**
   - Khi có yêu cầu thay đổi (thêm tính năng, lùi lịch, vượt dự toán...), **tuyệt đối không làm ngay**, mà phải đi theo đúng luồng chuẩn PMI:
     1. Ghi nhận **Change Request (Phiếu yêu cầu thay đổi – CR)**.
     2. **Đánh giá tác động chéo (Impact Analysis):** Sửa phạm vi này thì lịch trượt mấy ngày? Tốn thêm bao nhiêu tiền? Ảnh hưởng rủi ro/chất lượng thế nào?
     3. Trình cấp có thẩm quyền hoặc **CCB (Change Control Board — Ban kiểm soát thay đổi / Sponsor / Product Owner)** phê duyệt (*Approve / Reject / Defer*).
     4. Chỉ khi được **Approve** mới cập nhật lại Baseline, thông báo các bên và triển khai.
   - Phân biệt 3 loại hành động trong yêu cầu thay đổi:
     - **Corrective Action (Hành động khắc phục):** Chỉnh lại cách làm để kéo hiệu suất dự án đang lệch về lại đúng kế hoạch.
     - **Preventive Action (Hành động phòng ngừa):** Làm trước để ngăn dự án lệch kế hoạch trong tương lai.
     - **Defect Repair (Sửa lỗi):** Sửa hoặc làm lại một thành phần sản phẩm không đạt tiêu chuẩn chất lượng.
   - Dòng chảy dữ liệu giám sát: **WPD (Work Performance Data — số đo thô:** đã code xong 3 màn hình, chi 50 triệu) → phân tích so với kế hoạch thành **WPI (Work Performance Information — thông tin có ngữ cảnh:** chậm 2 ngày, CPI = 0.9) → đóng gói thành **WPR (Work Performance Reports — báo cáo tuần/tháng gửi lãnh đạo)**.

### 2.2. Quản lý Các bên liên quan (Stakeholder Management — Slide `PM3_13`)
- **Stakeholder là ai?** Bất kỳ cá nhân, nhóm hoặc tổ chức nào **ảnh hưởng đến** hoặc **bị ảnh hưởng bởi** dự án (tích cực lẫn tiêu cực). *Trong TLMS: Ban Giám đốc, Phòng Đào tạo, các Khoa/Giảng viên, Sinh viên, Trung tâm CNTT, Thư viện, Đội dự án.*
- **Hai công cụ phân tích bắt buộc phải biết (Mục 2.10 báo cáo):**
  1. **Power–Interest Grid (Lưới Quyền lực – Quan tâm):**
     - **Quyền lực Cao – Quan tâm Cao → Manage Closely (Quản lý chặt chẽ):** Nhà tài trợ, Phòng Đào tạo, CNTT, các Khoa.
     - **Quyền lực Cao – Quan tâm Thấp → Keep Satisfied (Giữ hài lòng):** Thư viện (nắm đầu vào dịch vụ đạo văn nhưng ít quan tâm các phân hệ khác).
     - **Quyền lực Thấp – Quan tâm Cao → Keep Informed (Thông tin đầy đủ):** Sinh viên.
     - **Quyền lực Thấp – Quan tâm Thấp → Monitor (Theo dõi định kỳ).**
  2. **Stakeholder Engagement Assessment Matrix (Ma trận đánh giá mức gắn kết):**
     - Đo khoảng cách giữa mức hiện tại **`C` (Current)** và mức mong muốn **`D` (Desired)** trên 5 nấc:
       - `Unaware` (Không biết) → `Resistant` (Phản đối/Ngại đổi mới) → `Neutral` (Trung lập) → `Supportive` (Ủng hộ) → `Leading` (Dẫn dắt).
     - *Ví dụ TLMS:* Giảng viên có thể ngại đổi từ Excel/Zalo sang hệ thống mới, nên phải mời xem nguyên mẫu (Prototype) sớm và cho cấu hình công thức điểm theo khoa để kéo từ `Neutral/Resistant` sang `Supportive`.

---

## Phần 3. "Tam Giác Sắt" Cốt Lõi: Phạm Vi – Lịch Trình – Chi Phí
*(Đây là xương sống lập kế hoạch của môn học và là 3 phần đầu của **Chương 3** báo cáo TLMS)*

### 3.1. Quản lý Phạm vi (Scope Management — `PM3_05_Project Scope Management_v1.0-3.pdf`, Mục 3.1 báo cáo)
> [!NOTE]
> **Mục tiêu của Quản lý Phạm vi:** Đảm bảo dự án bao gồm **tất cả các công việc cần thiết, và CHỈ những công việc cần thiết** để hoàn thành dự án thành công.

1. **Phân biệt Product Scope vs. Project Scope:**
   - **Product Scope (Phạm vi sản phẩm):** Các tính năng, đặc tính của phần mềm (ví dụ: TLMS có 19 yêu cầu chức năng `FR-01` đến `FR-19`, phản hồi < 2 giây).
   - **Project Scope (Phạm vi dự án):** Toàn bộ công việc phải làm để tạo ra sản phẩm đó (bao gồm cả khảo sát, lập kế hoạch, viết tài liệu, kiểm thử tải, đào tạo 2 giờ/nhóm, hỗ trợ 30 ngày sau go-live).
2. **Collect Requirements & RTM (Thu thập yêu cầu & Ma trận truy vết):**
   - Dùng phỏng vấn, workshop liên khoa, khảo sát, nguyên mẫu (*Prototyping*).
   - **RTM (Requirements Traceability Matrix — Ma trận truy vết yêu cầu):** Bảng nối từng mã yêu cầu (`FR-xx`) từ **Nguồn gốc nhu cầu ↔ Gói công việc WBS ↔ Màn hình thiết kế ↔ Ca kiểm thử (Test Case)**. Giúp đảm bảo không tính năng nào bị bỏ quên và không làm thừa tính năng không ai xin!
3. **Project Scope Statement (Bản tuyên bố phạm vi):** Chốt chi tiết sản phẩm bàn giao, tiêu chí chấp nhận (*Acceptance Criteria*) và cực kỳ quan trọng là **Project Exclusions (Ngoài phạm vi)** — ghi rõ những gì dự án *KHÔNG làm* (ví dụ TLMS không mua server, không mua bản quyền đạo văn, không làm app mobile riêng).
4. **WBS (Work Breakdown Structure — Cấu trúc phân rã công việc) & WBS Dictionary:**
   - Chia nhỏ công việc dự án theo cấu trúc cây phân cấp hướng kết quả bàn giao (*Deliverable-oriented*), không để sót việc (**Quy tắc 100%**).
   - Cấp thấp nhất của WBS gọi là **Work Package (Gói công việc)** — đủ nhỏ để ước lượng thời gian, chi phí và giao người chịu trách nhiệm. *(Trong báo cáo TLMS: 8 giai đoạn → 24 gói kiểm soát → 61 hoạt động).*
   - **WBS Dictionary (Từ điển WBS):** Tài liệu đi kèm giải thích chi tiết từng mã WBS làm gì, ai làm, đầu ra và tiêu chí hoàn thành là gì.
   - **Scope Baseline = Project Scope Statement + WBS + WBS Dictionary.**
5. **Ba cặp khái niệm cực hay bị hỏi khi bảo vệ / thi:**
   - **Scope Creep (Trượt phạm vi):** Phạm vi phình to âm thầm do chiều khách thêm thắt tính năng nhỏ lẻ mà không qua phiếu CR, không thêm tiền/thời gian.
   - **Gold Plating (Mạ vàng):** Đội dự án tự ý làm thêm tính năng "tưởng là tốt" khách không yêu cầu → **PMI cấm tuyệt đối** vì tốn nguồn lực và sinh lỗi mới.
   - **Validate Scope vs. Control Quality:**
     - *Control Quality (QC):* Đội dự án **tự kiểm tra nội bộ** xem sản phẩm có đúng đặc tả kỹ thuật, hết bug chưa → tạo ra *Verified Deliverables*.
     - *Validate Scope:* Làm cùng **Khách hàng / Người dùng (qua UAT)** để ký biên bản **chấp nhận nghiệm thu chính thức** → tạo ra *Accepted Deliverables*. *(Thường làm QC trước rồi mới làm Validate Scope).*

### 3.2. Quản lý Lịch trình (Schedule Management — `PM3_06_Project Schedule Management_v1.0-5.pdf`, Mục 3.2 báo cáo)
Từ các Work Package trong WBS, ta phân rã tiếp thành các **Activities (Hoạt động)** cụ thể để xếp lịch:

1. **Sơ đồ mạng PDM (Precedence Diagramming Method) — 4 kiểu quan hệ phụ thuộc:**
   - **FS (Finish-to-Start — Phổ biến nhất):** Việc A xong thì việc B mới bắt đầu (ví dụ: Thiết kế xong mới Code).
   - **SS (Start-to-Start):** A bắt đầu thì B bắt đầu.
   - **FF (Finish-to-Finish):** A xong thì B mới xong.
   - **SF (Start-to-Finish — Hiếm gặp):** A bắt đầu thì B mới kết thúc.
   - **Lead (Đẩy sớm):** B bắt đầu sớm khi A chưa xong hẳn. **Lag (Độ trễ chờ):** A xong phải chờ một khoảng rồi B mới bắt đầu.
2. **Ước lượng thời lượng (Estimating Activity Durations):**
   - **Analogous (Tương tự):** Nhìn dự án cũ tương tự để đoán nhanh (nhanh nhưng kém chính xác nhất).
   - **Parametric (Tham số):** Nhân theo công thức định mức (ví dụ: số màn hình × số ngày/màn hình).
   - **Three-Point / PERT (Ước lượng 3 điểm):** Tính đến rủi ro bằng Lạc quan ($O$), Khả dĩ nhất ($M$), Bi quan ($P$) — xem công thức ở Phần 5.
   - **Bottom-up (Từ dưới lên):** Ước lượng tỉ mỉ từng hoạt động nhỏ nhất rồi cộng ngược lên (tốn công nhất nhưng chính xác nhất).
3. **Phương pháp Đường găng (CPM — Critical Path Method):**
   - **Critical Path (Đường găng):** Chuỗi hoạt động **dài nhất** xuyên suốt sơ đồ mạng dự án, quyết định **thời gian ngắn nhất** có thể hoàn thành dự án. *(Trong TLMS: đường găng dài `125 ngày làm việc`).*
   - **Total Float / Slack (Độ dự trữ thời gian):** Số ngày một việc có thể trễ mà **không làm trễ ngày kết thúc dự án** (hoặc đường găng).
   - Trên đường găng, **Float = 0!** Nghĩa là bất kỳ việc nào trên đường găng trễ 1 ngày thì ngày go-live lập tức bị đẩy lùi 1 ngày (nếu không có dự phòng lịch). Ngược lại, chuỗi không nằm trên đường găng có `Float > 0` (như Tình huống 1 trong báo cáo: gói 5.6–5.7 có Float 10 ngày, nên CNTT giao dữ liệu chậm 8 ngày vẫn chưa làm trễ ngày go-live!).
4. **Hai kỹ thuật Nén lịch (Schedule Compression) khi đường găng bị trễ:**

| Kỹ thuật | Cách làm | Hệ quả đánh đổi | Ví dụ trong báo cáo TLMS |
| :--- | :--- | :--- | :--- |
| **Crashing** | Bổ sung thêm nguồn lực (thêm lập trình viên/tester, tăng ca) vào các việc trên đường găng để rút ngắn ngày. | **Tăng chi phí trực tiếp.** | Thuê thêm kiểm thử viên tạm thời để đẩy nhanh giai đoạn kiểm thử. |
| **Fast Tracking** | Cho các việc trên đường găng vốn làm nối tiếp (FS) chuyển sang **chạy gối đầu / song song một phần**. | **Tăng rủi ro phải làm lại (Rework)**, không nhất thiết tăng chi phí ngay. | Chạy song song hoạt động kiểm thử bảo mật/sao lưu `6.2.2` với chuẩn bị UAT `6.3.1` (Tình huống 2). |

### 3.3. Quản lý Chi phí (Cost Management — `PM3_07_Project Cost Management_v1.0-4.pdf`, Mục 3.3 báo cáo)
1. **Độ chính xác của ước lượng theo giai đoạn:**
   - **ROM (Rough Order of Magnitude — Ước lượng sơ bộ lúc khởi tạo):** Sai số rộng từ `-25%` đến `+75%`.
   - **Budget Estimate:** Sai số `-10%` đến `+25%`.
   - **Definitive Estimate (Ước lượng chi tiết khi lập WBS rõ ràng):** Sai số hẹp `-5%` đến `+10%`.
2. **Cấu trúc Ngân sách chuẩn PMI (Cực kỳ quan trọng — Giải mã con số 783 / 843 / 903 triệu của TLMS!):**

```mermaid
flowchart TD
    A["Chi phí các hoạt động / gói WBS (TLMS: 783 triệu VNĐ)"] --> B["+ Contingency Reserve: Dự phòng rủi ro đã biết R1-R10 (TLMS: 60 triệu VNĐ)"]
    B --> C["= COST BASELINE / BAC (Đường cơ sở chi phí: 843 triệu VNĐ - PM được quyền quản lý)"]
    C --> D["+ Management Reserve: Dự phòng quản lý cho rủi ro chưa biết (TLMS: 60 triệu VNĐ)"]
    D --> E["= COST BUDGET (Tổng dự toán: 903 triệu VNĐ, nằm dưới trần Charter 1.200 triệu)"]
```

- **Contingency Reserve (Dự phòng rủi ro — nằm TRONG BAC):** Dành cho **"Known-Unknowns"** (những rủi ro đã nhận diện trước trong Sổ rủi ro như `R1–R10`). Khi rủi ro xảy ra, PM được chủ động trích dùng theo thẩm quyền (như Tình huống 1, 2, 3, 5).
- **Management Reserve (Dự phòng quản lý — nằm NGOÀI BAC):** Dành cho **"Unknown-Unknowns"** (sự cố bất ngờ chưa từng lường tới trong Sổ rủi ro). PM **không được tự tiêu**, muốn dùng phải trình **Nhà tài trợ (Sponsor)** phê duyệt; khi duyệt xong thì khoản đó mới được cộng vào nâng BAC lên (đúng như **Tình huống 4**: lập trình viên `BE02` nghỉ ốm đột xuất 3 tuần chưa có mã rủi ro, phải xin Sponsor rút `16,40 triệu` từ dự phòng quản lý!).
- Một số khái niệm chi phí khác trong slide: **Sunk Cost (Chi phí chìm)** — tiền đã tiêu trong quá khứ, *tuyệt đối không tính vào khi quyết định có tiếp tục dự án hay không*; **Opportunity Cost (Chi phí cơ hội)** — giá trị của phương án tốt nhất bị bỏ qua khi chọn dự án này.

---

## Phần 4. Chất Lượng, Nguồn Lực, Giao Tiếp, Rủi Ro & Mua Sắm

### 4.1. Quản lý Chất lượng (Quality Management — `PM3_08_Project Quality Management_v1.0-3.pdf`)
- **Quality (Chất lượng) vs. Grade (Cấp độ):** *Quality* là mức độ đáp ứng yêu cầu (nhiều lỗi = chất lượng thấp — không bao giờ chấp nhận được). *Grade* là cấp độ nhiều hay ít tính năng cao cấp (phần mềm ít tính năng nhưng chạy mượt, không bug là *Low Grade, High Quality* — hoàn toàn chấp nhận được).
- **Phòng ngừa hơn kiểm tra (*Prevention over Inspection*):** Chi phí ngăn lỗi từ lúc thiết kế rẻ hơn gấp nhiều lần chi phí sửa lỗi khi khách hàng đã dùng (*Cost of Nonconformance*).
- **Phân biệt QA (Manage Quality) vs. QC (Control Quality):**
  - **Manage Quality / QA (Đảm bảo chất lượng — thuộc nhóm Executing):** Tập trung vào **Quy trình (Process)**, kiểm toán chất lượng (*Quality Audit*) để xây dựng niềm tin rằng làm đúng quy trình thì sản phẩm đầu ra sẽ tốt.
  - **Control Quality / QC (Kiểm soát chất lượng — thuộc nhóm Monitoring & Controlling):** Tập trung vào **Sản phẩm (Product)**, chạy kiểm thử (Unit Test, Load Test, Security Test) để phát hiện bug cụ thể (ví dụ **Tình huống 3**: thử tải phát hiện truy vấn chậm `3,4 giây` > ngưỡng `2 giây` nên phải sửa index và cache).

### 4.2. Quản lý Nguồn lực (Resource Management — `PM3_09_Project Resource_Management_v1.2.pdf`, Mục 3.4 báo cáo)
1. **Ma trận trách nhiệm RACI (ai làm việc gì cho từng gói WBS):**
   - **R – Responsible:** Người trực tiếp bắt tay làm công việc.
   - **A – Accountable:** Người chịu trách nhiệm giải trình cuối cùng và ký duyệt kết quả (**Quy tắc vàng: Mỗi công việc chỉ có DUY NHẤT 1 người giữ chữ `A`!**).
   - **C – Consulted:** Chuyên gia được hỏi ý kiến tham vấn (giao tiếp 2 chiều).
   - **I – Informed:** Người được thông báo kết quả (giao tiếp 1 chiều).
2. **5 giai đoạn phát triển đội nhóm của Tuckman:**
   - **Forming** (Hình thành, còn bỡ ngỡ) → **Storming** (Sóng gió, bất đồng quan điểm) → **Norming** (Ổn định quy tắc phối hợp) → **Performing** (Hiệu suất cao, tự chủ) → **Adjourning** (Giải tán khi đóng dự án).
3. **Điều phối tải nguồn lực (Resource Optimization):**
   - **Resource Leveling (San bằng nguồn lực):** Khi một người bị giao quá tải (ví dụ > 8h/ngày), dời lịch công việc để giảm quá tải → **có thể làm kéo dài đường găng**.
   - **Resource Smoothing (Làm mượt nguồn lực):** Chỉ dịch chuyển công việc trong phạm vi **Float** sẵn có → **không làm thay đổi đường găng**.
4. **5 kỹ thuật giải quyết xung đột (Conflict Resolution):**
   - **Collaborate / Problem Solving (Hợp tác / Giải quyết vấn đề — TỐT NHẤT, Win-Win):** Cùng tìm gốc rễ vấn đề để ra giải pháp thoả mãn các bên.
   - **Compromise / Reconcile (Thỏa hiệp — Lose-Lose nhẹ):** Mỗi bên nhượng bộ một chút.
   - **Smooth / Accommodate (Xoa dịu):** Nhấn mạnh điểm chung, tạm gác điểm bất đồng để giữ hòa khí.
   - **Force / Direct (Áp đặt — Win-Lose):** Dùng quyền lực quyết định ngay (chỉ dùng khi khẩn cấp).
   - **Withdraw / Avoid (Rút lui / Né tránh):** Trì hoãn chưa giải quyết.

### 4.3. Quản lý Truyền thông (Communication Management — `PM3_10.Project_Communication_Management_v1.1.pdf`)
- PM dành tới **75% – 90% thời gian** cho giao tiếp!
- **Công thức tính số kênh giao tiếp (Communication Channels)** khi có $N$ người liên quan:
  $$\text{Số kênh} = \frac{N \times (N - 1)}{2}$$
  *(Ví dụ: Nhóm 4 người có $\frac{4 \times 3}{2} = 6$ kênh; nhưng lên 12 người là $\frac{12 \times 11}{2} = 66$ kênh! Khi thêm người mới, hãy tính hiệu số kênh tăng thêm).*
- **3 phương thức truyền thông:**
  - **Interactive (Tương tác 2 chiều tức thời):** Họp trực tiếp, workshop, gọi điện.
  - **Push (Đẩy thông tin tới người nhận cụ thể):** Gửi email báo cáo tháng, thông báo nhắc hạn (đảm bảo đã gửi nhưng chưa chắc họ đã đọc).
  - **Pull (Người đọc tự vào kho lấy khi cần):** Thư mục tài liệu chung, cổng thông tin, kho học liệu (dùng cho lượng người lớn).

### 4.4. Quản lý Rủi ro (Risk Management — `PM3_11.Project Risk Management_v1.1.pptx`)
- **Rủi ro (Risk) vs. Vấn đề (Issue):**
  - **Risk:** Sự kiện **chưa chắc chắn ở tương lai**, nếu xảy ra sẽ ảnh hưởng tiêu cực (*Threat — Nguy cơ*) hoặc tích cực (*Opportunity — Cơ hội*) đến mục tiêu dự án.
  - **Issue:** Sự kiện **đã xảy ra rồi ở hiện tại**, phải giải quyết ngay lập tức! *(Trong Chương 4 báo cáo: khi đến hạn `30/10/2026` mà CNTT chưa giao xong dữ liệu, giả định `A02` và rủi ro `R2` chính thức biến thành **Issue**).*
- **Quy trình chuẩn:** Lập kế hoạch → Nhận diện rủi ro (ghi vào **Risk Register** kèm người giữ trách nhiệm *Risk Owner* và dấu hiệu cảnh báo sớm *Risk Trigger*) → **Phân tích định tính** (chấm điểm Xác suất × Tác động để xếp hạng ưu tiên Cao/Trung bình/Thấp) → **Phân tích định lượng** (tính tiền kỳ vọng $\text{EMV} = \text{Xác suất} \times \text{Mức thiệt hại tiền}$) → Lập kế hoạch ứng phó → Thực thi & Giám sát.
- **5 Chiến lược ứng phó với Rủi ro Tiêu cực (Threats):**
  1. **Escalate (Báo cáo vượt cấp):** Vượt thẩm quyền của PM thì chuyển lên Sponsor xử lý.
  2. **Avoid (Né tránh):** Triệt tiêu hoàn toàn nguyên nhân hoặc đổi kế hoạch để xác suất = 0%.
  3. **Transfer (Chuyển giao):** Chuyển hậu quả tài chính sang bên thứ ba (mua bảo hiểm, thuê ngoài hợp đồng trọn gói).
  4. **Mitigate (Giảm thiểu):** Giảm xác suất xảy ra hoặc giảm mức thiệt hại (ví dụ: làm workshop liên khoa sớm, làm Prototype, viết Adapter mô phỏng).
  5. **Accept (Chấp nhận):** Biết rủi ro nhưng không can thiệp trước; *Active Acceptance* là lập sẵn quỹ dự phòng rủi ro (*Contingency Reserve*); *Passive Acceptance* là khi nào xảy ra mới xử lý (*Workaround*).
  *(Với Cơ hội tích cực - Opportunities, 5 chiến lược đối xứng là: Escalate, Exploit, Share, Enhance, Accept).*
- **Residual Risk (Rủi ro còn sót lại)** sau khi đã giảm thiểu vs. **Secondary Risk (Rủi ro thứ cấp mới nảy sinh)** trực tiếp do việc thực hiện biện pháp ứng phó gây ra.

### 4.5. Quản lý Mua sắm (Procurement Management — `PM3_12.Project Procurement Management_v1.1.pptx`)
- Quyết định đầu tiên: **Make-or-Buy Analysis** (Tự làm nội bộ hay đi thuê/mua ngoài?). *Trong TLMS: phần mềm tự phát triển nội bộ, phần cứng & bản quyền đạo văn nhà trường cấp ngoài phạm vi, chỉ mua sắm 7 gói dịch vụ hỗ trợ nhỏ `NL01–NL07`.*
- **3 loại hợp đồng cốt lõi (Phân bổ rủi ro giữa Người mua – Buyer và Người bán – Seller):**
  1. **Fixed-Price / FFP (Hợp đồng giá cố định trọn gói):** Phạm vi đã cực kỳ rõ ràng. **Seller chịu rủi ro chi phí cao nhất** (làm lố tiền tự chịu).
  2. **Time & Material — T&M (Theo thời gian và vật tư):** Thuê chuyên gia/nhân sự tạm thời theo ngày công × đơn giá (giống cách tính bổ sung `BE03` 12 ngày công × 1,1 triệu/ngày ở Tình huống 4). Rủi ro chia sẻ, cần giới hạn trần.
  3. **Cost-Reimbursable — CR (Hoàn trả chi phí thực tế + phí thưởng):** Dùng khi phạm vi nghiên cứu rất mơ hồ. **Buyer chịu rủi ro chi phí cao nhất**.

---

## Phần 5. Bộ Công Thức "Ăn Điểm" & Đạo Đức Nghề Nghiệp
*Tài liệu gốc:* `PM3_14.Project Formular_v1.1.pdf` và `PM3_15.Professional and Social Responsibility_v1.0-5.pdf`

### 5.1. Công thức Ước lượng 3 điểm (Three-Point Estimation / PERT)
Với $O$ (Optimistic – Lạc quan), $M$ (Most Likely – Khả dĩ nhất), $P$ (Pessimistic – Bi quan):
- **Phân phối Tam giác (Triangular):**
  $$E = \frac{O + M + P}{3}$$
- **Phân phối Beta / PERT (Chuẩn dùng trong báo cáo TLMS):**
  $$E = \frac{O + 4M + P}{6}, \qquad \sigma \text{ (Độ lệch chuẩn)} = \frac{P - O}{6}$$

### 5.2. Công thức Quản lý Giá trị Thu được (EVM — Earned Value Management)
EVM tích hợp cả **Phạm vi – Lịch trình – Chi phí** để bắt bệnh sức khỏe dự án tại bất kỳ thời điểm nào. Bạn chỉ cần nắm **3 con số gốc**:
- **`BAC` (Budget at Completion):** Tổng ngân sách đường cơ sở của cả dự án (TLMS: `843 triệu`).
- **`PV` (Planned Value):** Theo lịch kế hoạch, tính đến hôm nay **đáng lẽ phải làm được** lượng việc trị giá bao nhiêu tiền?
- **`EV` (Earned Value):** Thực tế hôm nay đã **hoàn thành được** lượng việc trị giá bao nhiêu tiền? ($\text{EV} = \% \text{ hoàn thành thực tế} \times \text{Ngân sách kế hoạch của việc đó}$).
- **`AC` (Actual Cost):** Thực tế hôm nay đã **rút ví chi ra** bao nhiêu tiền?

> [!TIP]
> **Mẹo nhớ toàn bộ công thức EVM trong 5 giây không bao giờ nhầm:**
> 1. **`EV` LUÔN ĐỨNG ĐẦU** trong cả 4 công thức đánh giá!
> 2. Hỏi về **Lịch trình (Schedule)** thì ghép với **`PV`**. Hỏi về **Chi phí (Cost)** thì ghép với **`AC`**.
> 3. **Variance (Phương sai `V`)** là phép **TRỪ** (dương `> 0` là TỐT, âm `< 0` là XẤU). **Index (Chỉ số `I`)** là phép **CHIA** (`> 1` là TỐT, `< 1` là XẤU)!

| Chỉ số | Công thức | Cách đọc kết quả ngay lập tức |
| :--- | :--- | :--- |
| **SV** (Schedule Variance) | $\text{SV} = \text{EV} - \text{PV}$ | `< 0`: Chậm tiến độ (*Behind schedule*) · `> 0`: Vượt tiến độ |
| **CV** (Cost Variance) | $\text{CV} = \text{EV} - \text{AC}$ | `< 0`: Lố ngân sách (*Over budget*) · `> 0`: Tiết kiệm hơn dự kiến |
| **SPI** (Schedule Performance Index) | $\text{SPI} = \frac{\text{EV}}{\text{PV}}$ | `< 1`: Chậm tiến độ (1 đồng thời gian chỉ làm ra `< 1` đồng việc) · `> 1`: Nhanh hơn lịch |
| **CPI** (Cost Performance Index) | $\text{CPI} = \frac{\text{EV}}{\text{AC}}$ | `< 1`: Đội vốn (bỏ 1 đồng chỉ thu về `< 1` đồng giá trị) · `> 1`: Hiệu quả chi phí tốt |
| **EAC** (Estimate at Completion — Dự báo tổng tiền lúc xong) | $\text{EAC} = \frac{\text{BAC}}{\text{CPI}}$ *(nếu hiệu suất hiện tại giữ nguyên)*<br>$\text{EAC} = \text{AC} + (\text{BAC} - \text{EV})$ *(nếu lệch vừa rồi chỉ là cá biệt)*<br>$\text{EAC} = \text{AC} + \text{ETC}_{\text{bottom-up}}$ *(ước lượng lại phần việc còn lại)* | Cho biết khi kết thúc dự án dự kiến sẽ tốn tổng cộng bao nhiêu tiền (như bảng điều chỉnh Tình huống 3). |
| **ETC** (Estimate to Complete) | $\text{ETC} = \text{EAC} - \text{AC}$ | Số tiền **còn cần chi thêm từ hôm nay** cho đến lúc xong dự án. |
| **VAC** (Variance at Completion) | $\text{VAC} = \text{BAC} - \text{EAC}$ | Dự báo cuối dự án sẽ dư (`> 0`) hay thiếu (`< 0`) tiền so với `BAC`. |
| **TCPI** (To-Complete Performance Index) | $\text{TCPI} = \frac{\text{BAC} - \text{EV}}{\text{BAC} - \text{AC}}$ | Hiệu suất chi phí cần đạt ở chặng còn lại để về đích đúng `BAC` (`> 1`: phải thắt lưng buộc bụng vất vả hơn; `< 1`: dư dả thoải mái). |

- **Các chỉ số tài chính chọn dự án (trong `PM3_04` & `PM3_14`):**
  - **NPV (Net Present Value — Giá trị hiện tại ròng):** Quy dòng tiền tương lai về hiện tại trừ vốn đầu tư; `NPV > 0` là lời, càng cao càng tốt.
  - **IRR (Internal Rate of Return — Tỷ suất hoàn vốn nội bộ):** Càng cao càng tốt.
  - **Payback Period (Thời gian hoàn vốn):** Càng ngắn càng nhanh thu hồi vốn.

### 5.3. Đạo đức & Trách nhiệm Nghề nghiệp (Slide `PM3_15`)
Bộ quy tắc đạo đức của PMI dựa trên **4 trụ cột**:
1. **Responsibility (Trách nhiệm):** Dám chịu trách nhiệm về quyết định của mình, bảo vệ thông tin mật, tuân thủ pháp luật (ví dụ ràng buộc `C05` trong TLMS: không đưa dữ liệu điểm/khóa luận thật ra dịch vụ ngoài chưa cấp phép).
2. **Respect (Tôn trọng):** Lắng nghe, không lạm quyền, tôn trọng quyền sở hữu trí tuệ và bản quyền phần mềm.
3. **Fairness (Công bằng):** Khách quan, minh bạch, công khai xung đột lợi ích (*Conflict of Interest*), không thiên vị nhà thầu hay bộ phận nào.
4. **Honesty (Trung thực):** Báo cáo trung thực tiến độ, chi phí và chất lượng dù tin xấu; **không bao giờ sửa số liệu hay tự hạ tiêu chí nghiệm thu để giả vờ đạt tiến độ**.

---

## Phần 6. Bản Đồ Đối Chiếu Trực Tiếp Vào Báo Cáo Dự Án TLMS
Để bạn tự tin 100% khi đọc báo cáo hoặc trả lời vấn đáp của giảng viên, dưới đây là cách **Nhóm 10** đã biến lý thuyết tiếng Anh thành từng mục trong `BaoCao_TLMS_Nhom10_v17.docx`:

| Phần trong Báo cáo TLMS | Lý thuyết Slide áp dụng | Điểm mấu chốt bạn cần nắm khi trình bày / bảo vệ |
| :--- | :--- | :--- |
| **Chương 2 (Mục 2.1 – 2.9):** Charter, Giả định & Ràng buộc | `PM3_02`, `PM3_04` (*Develop Project Charter*, *Assumption Log*) | Phân biệt rõ **Mục tiêu dự án** (điều kiện đóng dự án ngày `05/05/2027`: đủ chức năng Must, tải `< 2s`, uptime `99,5%`) với **Mục tiêu lợi ích vận hành** (giảm 50% thời gian hành chính — đo sau dự án). Giả định `A01–A08` phải có hạn xác minh; sai giả định sẽ thành Issue/Risk. |
| **Chương 2 (Mục 2.10):** Các bên liên quan & Truyền thông | `PM3_13` (*Power-Interest Grid*, *Engagement Matrix*), `PM3_10` | Lưới Quyền lực – Quan tâm xếp 4 bên vào ô *Quản lý chặt chẽ*; Ma trận `C → D` giải quyết tâm lý ngại thay đổi của giảng viên và sự thiếu thông tin của sinh viên. |
| **Chương 3 – Mục 3.1:** Quản lý Phạm vi *(Nguyễn Đình Quang Huy)* | `PM3_05` (*Collect Requirements, RTM, Scope Statement, WBS, Validate & Control Scope*) | Từ 19 yêu cầu chức năng (`FR`) xây dựng **WBS 8 giai đoạn – 24 gói kiểm soát – 61 hoạt động**, Từ điển WBS, Ma trận truy vết **RTM** và biểu mẫu **Phiếu CR** để chặn *Scope Creep*. |
| **Chương 3 – Mục 3.2:** Quản lý Lịch trình *(Lê Huy Đức)* | `PM3_06`, `PM3_14` (*PDM FS, PERT 3 điểm, Critical Path, Float, Schedule Compression*) | Đường găng dài **125 ngày làm việc**, có **4 ngày dự phòng lịch** trước ngày go-live `05/04/2027` và chuẩn bị sẵn 2 phương án nén lịch A, B nâng xác suất đúng hạn theo PERT lên ~80%. |
| **Chương 3 – Mục 3.3:** Quản lý Chi phí *(Trương Khánh Hợp)* | `PM3_07`, `PM3_11`, `PM3_14` (*Cost Baseline, Contingency vs Management Reserve, EVM*) | Chi phí cơ sở `783 triệu` + Dự phòng rủi ro `60 triệu` (`R1–R10`) = **BAC `843 triệu`**; cộng Dự phòng quản lý `60 triệu` = **Dự toán `903 triệu`** (dưới trần `1.200 triệu`). |
| **Chương 3 – Mục 3.4:** Quản lý Nguồn lực *(Phạm Chí Hiếu)* | `PM3_09` (*Skill Matrix, RACI, Resource Histogram, Team Development*) | Đội 12 vị trí (5 nòng cốt + 7 mở rộng), tổng **635 ngày công**, lập ma trận **RACI** chuẩn (mỗi việc 1 chữ `A`) và theo dõi biểu đồ tải nhân sự theo tuần. |
| **Chương 4 – TH1:** CNTT giao SSO & dữ liệu chậm 8 ngày | `PM3_06` (*Float*), `PM3_11` (*Risk Trigger → Issue*) | Chuỗi `5.6 → 5.7` có **Float = 10 ngày**, chậm 8 ngày chỉ ăn vào Float (còn 2 ngày), **không chạm đường găng**, không cần CR đổi mốc Charter, trích `4,80 triệu` từ dự phòng `R2`. |
| **Chương 4 – TH2:** Khoa đổi quy chế chấm điểm giữa chừng *(Quang Huy)* | `PM3_04` (*Integrated Change Control – CR-01*), `PM3_05`, `PM3_06` (*Fast Tracking*) | Tách bạch phần cấu hình sẵn (`FR-13`) và chức năng mới (`FR-08` → phải lập **CR-01**). Vì gói `5.4.3` nằm trên **đường găng (Float = 0)** làm trượt 3 ngày, nhóm dùng **Fast Tracking** (biện pháp nén lịch A) để kéo lịch về đúng hạn, trích `12,40 triệu` từ `R1, R4, R7`. |
| **Chương 4 – TH3:** Thử tải chậm 3,4s (> 2s) | `PM3_08` (*Control Quality / Defect Repair*), `PM3_14` (*EAC, VAC*) | Đây là **sửa lỗi chất lượng trong phạm vi (Defect Repair)** chứ không phải CR, tuyệt đối không hạ tiêu chí Charter. Sửa query/cache song song `6.2.2`, dùng 1 ngày dự phòng lịch và `7,30 triệu` từ `R6, R5`. |
| **Chương 4 – TH4:** Backend nghỉ ốm đột xuất 3 tuần lúc cao điểm | `PM3_09` (*Resource Replacement, RACI*), `PM3_07` (*Management Reserve*) | Rủi ro chưa có trong Sổ rủi ro (*Unknown-Unknown*) trên đường găng → phải xin **Nhà tài trợ** duyệt `16,40 triệu` từ **Dự phòng quản lý (ngoài BAC)** thuê `BE03` tạm thời, đổi `A` sang `TL01` và cập nhật thêm `R11` vào Sổ rủi ro. |
| **Chương 4 – TH5:** Dịch vụ kiểm tra đạo văn chưa sẵn sàng *(Quang Huy)* | `PM3_05` (*Validate Scope – Chấp nhận có điều kiện*), `PM3_04` (*CR-02*) | Không tự mua bản quyền vì vi phạm ngoài phạm vi (`C03`). Xây **Adapter + dịch vụ mô phỏng + nhập thủ công tạm**, lập **CR-02** xin Nhà tài trợ duyệt tiêu chí nghiệm thu có điều kiện, chi `4,60 triệu` từ `R3`. |


---

# PHẦN B: TOÀN VĂN CHI TIẾT 14 BỘ SLIDE LÝ THUYẾT GỐC (PM3_02 ĐẾN PM3_15)

## Mục lục Phần B (14 Bộ Slide Gốc)
- **PM3_02** – Chương 02: Project Management Framework (Khung Quản lý Dự án) *(File gốc: `PM3_02_Project Management Framework_v1.0-6.pdf`, 74 trang)*
- **PM3_03** – Chương 03: Project Management Process (5 Nhóm Quy trình & 49 Quy trình) *(File gốc: `PM3_03_Project Management Process_v1.0-4.pdf`, 41 trang)*
- **PM3_04** – Chương 04: Project Integration Management (Quản lý Tích hợp Dự án) *(File gốc: `PM3_04.Project Integration Management_v1.0-4.pdf`, 174 trang)*
- **PM3_05** – Chương 05: Project Scope Management (Quản lý Phạm vi Dự án) *(File gốc: `PM3_05_Project Scope Management_v1.0-3.pdf`, 157 trang)*
- **PM3_06** – Chương 06: Project Schedule Management (Quản lý Lịch trình / Tiến độ) *(File gốc: `PM3_06_Project Schedule Management_v1.0-5.pdf`, 169 trang)*
- **PM3_07** – Chương 07: Project Cost Management (Quản lý Chi phí Dự án) *(File gốc: `PM3_07_Project Cost Management_v1.0-4.pdf`, 145 trang)*
- **PM3_08** – Chương 08: Project Quality Management (Quản lý Chất lượng Dự án) *(File gốc: `PM3_08_Project Quality Management_v1.0-3.pdf`, 131 trang)*
- **PM3_09** – Chương 09: Project Resource Management (Quản lý Nguồn lực Dự án) *(File gốc: `PM3_09_Project Resource_Management_v1.2.pdf`, 156 trang)*
- **PM3_10** – Chương 10: Project Communication Management (Quản lý Truyền thông Dự án) *(File gốc: `PM3_10.Project_Communication_Management_v1.1.pdf`, 93 trang)*
- **PM3_11** – Chương 11: Project Risk Management (Quản lý Rủi ro Dự án) *(File gốc: `PM3_11.Project Risk Management_v1.1.pptx`, 207 trang)*
- **PM3_12** – Chương 12: Project Procurement Management (Quản lý Mua sắm / Đấu thầu) *(File gốc: `PM3_12.Project Procurement Management_v1.1.pptx`, 137 trang)*
- **PM3_13** – Chương 13: Project Stakeholder Management (Quản lý Các bên liên quan) *(File gốc: `PM3_13.Project Stakeholder Management_v1.1.pptx`, 110 trang)*
- **PM3_14** – Chương 14: Project Formula (Tổng hợp Công thức PERT, EVM, Dự báo & Tài chính) *(File gốc: `PM3_14.Project Formular_v1.1.pdf`, 40 trang)*
- **PM3_15** – Chương 15: Professional and Social Responsibility (Đạo đức & Trách nhiệm Nghề nghiệp) *(File gốc: `PM3_15.Professional and Social Responsibility_v1.0-5.pdf`, 40 trang)*

---

## PM3_02 – Chương 02: Project Management Framework (Khung Quản lý Dự án)
*Nguồn file gốc: `PM3_02_Project Management Framework_v1.0-6.pdf` (74 slides)*

#### [Slide 1]
Project Management
Framework

#### [Slide 3]
Objectives
•
Enterprise Environment Factor
– PMIS
•
Organizational Process Asset
•
Definition of a project and
Constraints
•
Organizational Structure
– Matrix (Strong, Weak, Balanced)
– Functional
– Projectized
– Project-based organization
– Organizational Hierarchy
– Tight matrix
•
Project Life Cycle
– Predictive, Incremental, Iterative,
Adaptive
•
Work Performance Data and
Information
•
Stakeholder Management
•
Operational work
•
PMO (Supportive, Controlling,
Directive)
•
Program, Portfolio Management

#### [Slide 4]
Content
1. Project
2. Program & Portfolio
3. Project Management
Office
4. Operation
5. Project Manager
6. Organizational influence
on Project Management
7. Project Life Cycle
8. Project Element

#### [Slide 5]
1. Project

#### [Slide 6]
> Overview
• A project is a temporary endeavor undertaken to create
a unique product, service or result
Temporary
endeavor
Progressively
elaborated
Unique (product,
service, result)

#### [Slide 7]
> Overview
Has unique
purpose
It is temporary
Progressive
elaboration
Requires
Resources from
various areas
Initiate by
customer or
Sponsor
Uncertainty

#### [Slide 8]
> Overview
• When project will end?
– Terminated – due to change in strategy or many not be feasible
– Stopped – When need for project no longer exist
• Project’s are authorized because of
– Marketing Demand
Strategic & business need
– Social need
Customer request
– Legal Requirement
Environment Consideration
– …
…

#### [Slide 9]
> Project Management
• The application of knowledge, skills, tools & techniques
to project activities to meet project requirements.

#### [Slide 10]
> Project Management
Advantages
• Better control of financial, physical and human resource
• Improved customer relations
• Shorter development times
• Lower cost & Higher profit margins
• Improved productivity
• Better internal coordination
• Higher quality and increased reliability

#### [Slide 11]
> Project Management

#### [Slide 12]
> Project Management

#### [Slide 13]
> Project Management
• A project is a temporary endeavor undertaken to create unique product,
service or result
Project
• The application of knowledge, skills, tool & techniques to project activities to
meet project requirements
Project Management
• The Person assigned by the Performing Organization to lead the team to
achieve the project Objectives
Project Manager

#### [Slide 14]
2. Program & Portfolio

#### [Slide 15]
> Program Overview
•
Is a group of related projects that has
related output
•
Attributes
– Decreased risk
– Economics of scale
– Align projects direction & improve co-
ordination
– Focus on inter-dependencies between
projects
•
Need program manager’s coordination
and management activities
Project
Project4
Project2
Project6
Project
Project7
Program
Sub
Program
Project 1
Project 2
Project 3

#### [Slide 16]
> Examples about program

#### [Slide 17]
> Program Management vs Program Manager
• The application of knowledge, skills, tool & techniques to program
activities to meet program requirements
• Obtain benefits and control not available by Managing Projects
individually
Program Management
• Provides leaderships and direction for the project managers heading
the project in the program
• Focus on Benefits
• Decreased risk
Program Manager

#### [Slide 18]
> Portfolio Overview
•
Is a group of related program,
individual project and other related
operation work
•
Attributes
– Helps
achieve
specific
strategic
business goals, Enhance benefits to
Organization
– Reduce risks
– Optimize use of resources
– Include Operations
– Not necessarily directly related
between projects
Portfolio
Sub Portfolio
Project
Program
Project
Program
Project
Project
Operations

#### [Slide 19]
> Examples about portfolio

#### [Slide 20]
> Organizational Project Management
• OPM
is
strategy
execution framework
– Support practices to
consistently and
predictably deliver
org. strategy
– Produce better
performance, results,
and sustainable
competitive
advantage

#### [Slide 21]
3. Project Management Office (PMO)

#### [Slide 22]
> Overview
•
PMO is a department in the organization. It is a management
structure
that
standardizes
project-related
governance
processes & facilities sharing of resources, methodologies, tool
& techniques

#### [Slide 23]
> Overview
• Policies, Methodologies, templates and lessons learned. It has low control.
Supporting
• Requires compliance; train others, assist with tools. It has moderate control.
Controlling
• Provide PM for projects; Takes control; Manage directly; Responsible for
result of these projects. It has high control.
Directive
• PMO can take one of several different forms:

#### [Slide 24]
> Overview
•
Identifying & developing Project Management
methodology, practices & standards
•
Monitoring compliance with Project Management
standard policies, procedures, and templates via
project audits.
•
Developing and managing project policies,
procedures, templates and other shared
documentation (organization process assets)
•
Coaching, mentoring, training and oversight
•
Coordinating communication across projects
•
Managing shared resources across all the projects

#### [Slide 25]
> Overview
• More …
– Be part of the Change Control Board
– Be Stakeholder
– Prioritize projects
– Recommend the termination of projects when appropriate
– Help gather lesson learned and make available to other projects
– More heavily involved during project initiating than later in the
project

#### [Slide 26]
> vs Project Manager
PM
• Focuses on project
objectives
• Controls assigned project
resources
• Manages constraints of
individual projects
PMO
• Manages major program
scope changes to better
achieve business objectives
• Optimizes use of shared
resource across projects
• Manages methodologies,
standards,
risk/opportunities, metrics
& interdependencies

#### [Slide 27]
Henry Ford
“Obstacle are those
frightful things you
see when you take
your eyes off your
goal.”

#### [Slide 28]
4. Operation

#### [Slide 29]
> Overview
• Is on-going endeavors
that product repetitive
output, with resources
assigned to perform
same set of tasks
according to standards
institutionalized in a
product life cycle
Introduction
Growth
Maturity
Decline
PLC
Product
Life Cycle

#### [Slide 30]
> Distinct Project with Operation

#### [Slide 31]
> Distinct Project with Operation
PROJECT
•
Attain its objectives and
terminate
•
Create own character,
organization and goals
•
Unique product or service
•
Uses Heterogeneous team
•
Are Temporary (has start &
end date)
•
Catalyst for change
OPERATION
•
Sustain the business
•
Semi permanent charter
organization and goals
•
Standard product or service
•
Uses Homogeneous teams
•
On going activity that
produces repetitive output
•
Maintain status quo

#### [Slide 32]
5. Project Manager

#### [Slide 33]
> Overview
Management Skills
• Planning
• Meeting Management
• Time Management
• Organizing
• Controlling
Interpersonal Skills
• Leadership
• Communication
• Influence
• Motivation
• Negotiation
• Team Building
• The person assigned by Performing Organization to lead
team that is responsible for achieving project objective.

#### [Slide 34]
> Overview
Reports to
• Functional Manager
• Program Manager
• Portfolio Manager
• PMO Manager
• Operation Manager
Works with
• Business, System Analyst
• Quality Assurance Manager
• Subject Master Expert
• Vendor, Project Staff
• PMO
• PM often has lot of responsibility and lacks of real
authority. He often negotiate with management/function
manager for resources.

#### [Slide 35]
> Overview
• PM need to involve project team members in the
planning process.
• Identifies and document conflicts of project objectives
with organization strategy as soon as possible.
• Show consider every processes to determine if they are
needed for individual projects
• Must balance the constraints and tradeoff, effectively
communicate the info (including bad news) to sponsor
for informed decisions

#### [Slide 36]
> Authority
• In control of the project all the time
• Authorized to spend the approved project budget
• Authorized to make all project execution decisions
• Empowered to use resources

#### [Slide 37]
6. Organizational influence
on Project Management

#### [Slide 38]
> Overview
Organization Culture & Style
Organization Communication
Organizational Structures
Organizational Process Assets (OPA)
Enterprise Environment Factors (EEF)

#### [Slide 39]
> Overview
• Organization Communication
– Project management success is highly dependent on an effective
organizational communication style.
– Existing communication culture will impacts projects
– Electronic Communication
• E-mail
• Texting (text chatting); Instant messaging (SMS)
• Telephone / Fax
• Social media
• Video and web conferencing

#### [Slide 40]
> Overview
•
Organization Culture & Style
– It is a system of shared assumptions, values, and beliefs, which
governs how people behave (dress, act, & perform job) in
organizations
– Examples
• Shared visions, mission, values, beliefs, & expectations
• Regulations, policies, methods, & procedures
• Motivation & reward systems
• Risk tolerance
• View of leadership, hierarchy, & authority relationships
• Code of conduct, work ethic, & work hours
• Operating environments

#### [Slide 41]
> Overview
• Organizational structures
– It define a hierarchy within an organization.
– It identifies each job, its function & where it reports to.
– It determines how information flows in the company.
• Organization Types
– Functional
– Projectized
– Matrix (Week, Strong, Balanced)
– Composite

#### [Slide 42]
• Functional Organization
> Organization Type

#### [Slide 43]
• In functional Organization
– Project Expeditor
• Staff assistant
• Communication Coordinator
• Can not make or enforce decisions
– Project Coordinator
• Similar to Project Expeditor.
• Some power & authority to make decisions
• Reports to higher level managers
> Organization Type

#### [Slide 44]
Advantages
Highly specialized expertise.
Easier management of
specialists
Resource grouping by
specialties
Clear reporting relationships.
Team member reports to one
supervisor.
Well defined career path.
Disadvantages
More emphasis of functional
specialty, result in harming
project.
Difficulty in balancing project
versus real work.
Slow in delivering outcome.
PM has little of no authority.
No career path in project
management.
> Organization Type
• Functional Organization

#### [Slide 45]
• Projectized Organization
> Organization Type

#### [Slide 46]
Advantages
New work /enhancement is
organized by Projects
PM gets resources from different
functions & can hire its own
Team works only on project work
PM has its own full time support
staff
PM has full control on budget &
Resources, Fully responsible for
outcome.
Communication is vertical.
Disadvantages
No home
Duplication of work &
facilitates
In-efficient resource utilization.
Project isolation
Projectitis
> Organization Type
• Projectized Organization

#### [Slide 47]
• Matrix Organization: Strong, Weak, Balanced
> Organization Type
•
* Tight Matrix:
has nothing to
do with a matrix
organization

#### [Slide 48]
• Matrix Organization: Strong, Weak, Balanced
> Organization Type

#### [Slide 49]
• Matrix Organization: Strong, Weak, Balanced
> Organization Type

#### [Slide 50]
Advantages
Efficient resource sharing
Flexible & Dynamic
Focused on Project Goals
Easy team member
reassignment
Disadvantages
Power struggle between
PM & Functional
Manager
Groupities
Excessive Overhead
> Organization Type
• Matrix Organization
• How to overcome disadvantages of matrix structure ?

#### [Slide 51]
• Composite Organization
> Organization Type
Very effective
resource
utilization
High flexibility in
meeting
requirements

#### [Slide 52]
• Authority Matrix
> Organization Type

#### [Slide 53]
> Organizational Process Asset
Processes and Procedures
Policies
Procedures
Standard template
Guideline
Corporate knowledge base
Historical information of
projects
Lessons Learnt
Stakeholder Register
Risk Register

#### [Slide 54]
> Enterprise Environment Factor
External Enterprise
Government regulation
Market conditions
Infrastructure
External political conditions
• It refer to conditions, not under the control of the project
team, that influence, constrain, or direct the project
Internal Enterprise
Organizational culture
Type of organizational
structure
Internal political conditions
Available resources
PMIS: Project Management
Information System

#### [Slide 55]
Edgar Schein
“The only thing of real
importance that leaders
do is to create and
manage culture”

#### [Slide 56]
7. Project Life Cycle

#### [Slide 57]
> Overview
• A project life cycle is a collection of project phases. It is
a performing organizations or departments project
methodology.
– Ex: Software development project phases: Requirement ->
Design -> Implement -> Test -> Deployment
• Project phase is a collection of logically related project
activities that results in one or more deliverables. These
are industry specific.
• Project Management Process – what you need to do to
mange the work

#### [Slide 58]
> Overview
• Plan Driven
– Predictive life cycle (Waterfall or traditional life cycle)
• Change Driven
– Iterative, incremental or adaptive life cycle

#### [Slide 59]
> Overview
• Characteristic

#### [Slide 60]
> Overview
• Phase to phase relationship
Sequential
Overlapping

#### [Slide 61]
> Project Management Process
• A management process group (process group) is what
you need to do to manage the work
• In PMBOK 5th
– Initiating
– Planning
– Executing
– Monitoring and Controlling
– Closing
• Compare with Project Life Cycle?

#### [Slide 62]
8. Project Elements

#### [Slide 63]
> Project Constraints
• The 6 project constraints are similar to this 6 legged robot.
Each leg represents a constraint, and an issue with any of
the constraints may impact the entire project

#### [Slide 64]
> Project Stakeholder
• Stakeholder is an individual, group, or organization who
may affect, be affected by outcome of a project.
– May be actively involved in the project
– May have interests that may be positively or negatively affected by
outcome of the project.
– Different stakeholders may have competing expectations that
might create conflicts within the project
• Stakeholders identification is a continuous process.
• Stakeholder has varying level of responsibility

#### [Slide 65]
> Project Stakeholder

#### [Slide 66]
> Project Team
Project
Management
Staff
Project Staff
Supporting
Experts (SME)
User or
customer
representatives
Sellers
Business
partner
members
Business
partners
Project
Management
Office
• Project Team: a set of individuals who support the project
manager in performing the work of the project to achieve
its objectives. PM is the Leader

#### [Slide 67]
> Project Team
• Project Team composition is based on factors such as
– Organizational culture, Scope & Location
– The relationship between PM & the team varies depending on
the authority of PM
Fulltime
Part-
time

#### [Slide 68]
> Project Governance
• The alignment of project objectives with the strategy of
the larger organization by the project sponsor and
project team.
• A project’s governance is defined by and is required to fit
within the larger context of the program or organization
sponsoring it, but is separate from organizational
governance

#### [Slide 69]
> Project Information
Work Performance
Data
• The raw
observations and
measurements
identified during
activities
performed to carry
out the project
work
Work Performance
Information
• The performance
data collected from
various controlling
processes, analyzed
in context and
integrated based on
relationships across
areas;
Work Performance
Reports
• A compilation of
work performance
information for
consumption
purpose such as
status or decision
making

#### [Slide 70]
> Other concept
• Project Success
– Measured in terms of completing project within constraints of
scope, quality, schedule, budget, resources and risks.
• Responsibility of PM
– The PM is responsible and accountable for setting realistic and
achievable boundaries for the project .
– To accomplish project within the approved baselines
• Cost baseline
• Schedule baseline
• Scope baseline

#### [Slide 71]
Nikos Kazantzukis
“In order to succeed,
we must first believe
that we can.”

#### [Slide 72]
Summary
•
Enterprise Environment Factor
– PMIS
•
Organizational Process Asset
•
Definition of a project and
Constraints
•
Organizational Structure
– Matrix (Strong, Weak, Balanced)
– Functional
– Projectized
– Project-based organization
– Organizational Hierarchy
– Tight matrix
•
Project Life Cycle
– Predictive, Incremental, Iterative,
Adaptive
•
Work Performance Data and
Information
•
Stakeholder Management
•
Operational work
•
PMO (Supportive, Controlling,
Directive)
•
Program, Portfolio Management

#### [Slide 73]
Next Objectives
• What is done during each of
the project management
process groups
–
Initiating
–
Planning
–
Executing
–
Monitoring and Controlling
–
Closing
• What you do not do but
should do in your real
world during each of the
project management
process groups.

#### [Slide 74]
Thank you

---

## PM3_03 – Chương 03: Project Management Process (5 Nhóm Quy trình & 49 Quy trình)
*Nguồn file gốc: `PM3_03_Project Management Process_v1.0-4.pdf` (41 slides)*

#### [Slide 1]
Project Management
Process

#### [Slide 3]
Objectives
• What is done during each of
the project management
process groups
–
Initiating
–
Planning
–
Executing
–
Monitoring and Controlling
–
Closing
• What you do not do but
should do in your real
world during each of the
project management
process groups.

#### [Slide 4]
Content
1. 49 Processes
–
Type of processes
2. 5 Process Groups
– Initiating
– Planning
– Executing
– Monitoring & Controlling
– Closing
3. 10 Knowledge Areas

#### [Slide 5]
1. 49 Processes

#### [Slide 6]
> Overview
• A set of interrelated actions & activities performed to
create a pre-specified product, service or result

#### [Slide 7]
> Overview
• For project to be successful, Project team should:
– Select appropriate processes as per project objective
– Use defined approach that can be adapted to meet requirements
– Establish & maintain communication & engagement with
stakeholders
– Comply with requirement to meet stakeholder needs and
expectations
– Balance competing constraints

#### [Slide 8]
> Type of Process
• Ensure effective flow of Project throughout its life cycle
• Encompasses Tools & techniques involved in applying skills &
capabilities
Project Management Processes
• Specify & create projects product.
• Defined by product life cycle and vary by application area as well as
phases of the project life cycle
Product Oriented Processes

#### [Slide 9]
> 49 Processes of PMI

#### [Slide 10]
2. 5 Process Groups

#### [Slide 11]
> Overview
• A logical grouping of project management inputs, tools
and techniques, and outputs
– Initiating (Start)
– Planning (Plan)
– Executing (Do)
– Monitoring & Controlling
(Check – Act)
– Closing (Stop)

#### [Slide 12]
> Overview

#### [Slide 13]
> Overview
All process groups
can be conducted in
a each project
phase.
It is not Project life
cycle Phases
Has clear
dependencies
In-depended of
application area or
Industry focus.
Large complex
projects are split
into the phases.
Initiation
processes carried
out in each
phases

#### [Slide 14]
> Initiating Process Group
New Project or Project Phase
Project Manager is selected
Project charter is approved
Scope is Defined
• It define a new project or a new phase of an existing
project by obtaining authorization to start the project or
phase
Finance /budget is
committed
Stakeholders are identified
Stakeholder expectations &
understood

#### [Slide 15]
> Initiating Process Group
• There are two processes in this process group.

#### [Slide 16]
> Initiating Process Group
• Steps (follow Rita Chart)
1. Select project manager
2. Determine company culture
and existing system
3. Collect processes, procedure
and historical information
4. Divide large projects into
phases
5. Understand the business
case
6. Uncover initial requirements,
assumptions, risks, constraints, and
existing agreements
7. Assess project and product
feasibility within the given
constraints
8. Create measureable objectives
9. Develop project charter
 Next slide

#### [Slide 17]
> Initiating Process Group
• Steps (follow Rita Chart)
10. Identify stakeholder and
determine their
expectations, influence and
impact
11. Request changes
12. Develop assumption log
13. Develop stakeholder
register

#### [Slide 18]
> Planning Process Group
Establish scope
Refine objectives
Defining products to be
produced
Define work required
• It is the place where the PM, project teams decides what
they want, how to do, when to do, who to do, money
needed, time needed and so on.
Sequencing work (schedule)
Estimating the resource(
effort) & finalize schedule
Estimating costs (budget)

#### [Slide 19]
> Planning Process Group

#### [Slide 20]
> Planning Process Group
• Steps (follow Rita Chart)
1.Determine development
approach, life cycle and how
you will plan for each
knowledge area
2.Determine and prioritize
requirements
3.Create project scope statement
4.Assess what to purchase and
create procurement documents
5.Determine planning team
6.
Create WBS and WBS Dictionary
7.
Create activity list
8.
Create network diagram
9.
Estimate resource requirements
10. Estimate duration and cost
11. Determine critical path
12. Develop schedule
13. Develop budget
 Next slide

#### [Slide 21]
> Planning Process Group
• Steps (follow Rita Chart)
14. Determine quality
standards, processes and
metrics
15. Determine team charter and
all roles and responsibilities
16. Plan communications and
stakeholder engagement
17. Perform risk identification
qualitative and quantitative
risk analysis, risk response
planning
18. Go back - iteration
19. Finalize procurement strategy and
documents
20. Create change and configuration
management plan
21. Finalize all management plans
22. Develop realistic and sufficient
project mgnt plan and baseline
23. Gain formal approval of the plan
24. Hold kickoff meeting
25. Request changes

#### [Slide 22]
> Executing Process Group
Directing and managing project
execution
Establishing and manage the
project team.
Coordinating people and
resources
Monitoring team performance
• Processes performed to complete work defined in PMP to
satisfy project specification.
Procurement
Distributing information
Performing quality
assurance activities

#### [Slide 23]
> Executing Process Group

#### [Slide 24]
> Executing Process Group
• Steps (follow Rita Chart)
1.Execute work according to the
PM Plan
2.Produce product deliverables
(product scope)
3.Gather work performance data
4.Request changes
5.Implement only approved
changes
6.Continuously improve; perform
progressive elaboration
7.Follow processes
8. Determine whether quality plan
and process are correct and
effective
9. Perform quality audits and issue
quality report
10.Acquire final team and physical
resource
11.Manage people
12.Evaluate team and individual
performance; provide training
 Next slide

#### [Slide 25]
> Executing Process Group
• Steps (follow Rita Chart)
13.Hold team building activities
14.Give recognition and rewards
15.Use issue logs
16.Facilitate conflict resolution
17.Release resource as work is
completed
18.Send and receive information
and solicit feedback
19.Report on project performance
20.Facilitate stakeholder engagement
and manage expectation
21.Hold meetings
22.Evaluate sellers; negotiate and
contract with sellers
23.Use and share project knowledge
24.Executing contingency plan
25.Update PM plan and project
documents

#### [Slide 26]
> Monitoring & Controlling Process Group
Involves tracking, reviewing, and
regulating project progress
Includes status reporting, progress
measurement, and forecasting
Reports on scope, schedule, cost,
resources, quality, and risks
Controls project and project
document changes
• Those processes required to track, review, and regulate the
progress and performance of the project; identify any areas
in which changes to the plan are required; and initiate the
corresponding changes
Includes control of scope,
schedule, costs, and risks
Formalizes acceptance of
deliverables (called scope
verification)
Records quality control results

#### [Slide 27]
> Monitoring & Controlling Process Group

#### [Slide 28]
> Monitoring & Controlling Process Group
•
Steps (follow Rita Chart)
1. Take action to monitor and
control the project
2. Measure performance against
the performance measurement
baseline
3. Measure performance against
other metrics in the PM plan
4. Analyze and evaluate
performance
5. Determine if variances warrant
a corrective action or other
change request(s)
6. Influence the factors that cause
changes
7. Request changes
8. Perform integrated change control
9. Approve or reject changes
10.Update the PM plan and project
documents
11.Inform stakeholders of the results
of change requests
 Next slide

#### [Slide 29]
> Monitoring & Controlling Process Group
• Steps (follow Rita Chart)
12. Monitor stakeholder
engagement
13. Confirm configuration
compliance
14. Create forecasts
15. Gain acceptance of interim
deliverables from the
customer
17. Perform quality control
18. Perform risk review,
reassessments, and audits
19. Manage, evaluate and close
procurements
20. Evaluate use of physical
resources

#### [Slide 30]
> Closing Process Group
Obtaining acceptance by the
customer or sponsor (approval to
close).
Releasing people and resources.
Reporting on team performance and
lessons learned
Updating or finalizing documents,
project records, and results.
• Processes performed to terminate formally all activities of a
project or project phase, & transfer of completed product
to others or to close a cancelled project.
Close procurements.
Storing or archiving
information.
Formally close project or
phase

#### [Slide 31]
> Closing Process Group

#### [Slide 32]
> Closing Process Group
• Steps (follow Rita Chart)
1.Confirm work is done to
requirement
2.Complete final procurement
closure
3.Gain final acceptance of
product
4.Complete final closure
5.Hand-off completed product
6.Solicit customer’s feedback about
the project
7.Complete final performance
reporting
8.Index and archive records
9.Gather final lessons learned and
update knowledge bases.

#### [Slide 33]
It’s true
• Don’t try to remember processes
• Try to understand each process
• Try explain it to others … It will firm your
understanding

#### [Slide 34]
W. Edwards Deming
“If you can’t describe
what you are doing as
a process, you don’t
know what you’re
doing”

#### [Slide 35]
3. 10 Knowledge Areas

#### [Slide 36]
> Overview
• Area of project management defined by its knowledge
requirements & described in terms of its component
processes, practices, inputs, outputs, tools, and techniques

#### [Slide 37]
> Overview

#### [Slide 38]
> Overview

#### [Slide 39]
Summary
• What is done during each of
the project management
process groups
–
Initiating
–
Planning
–
Executing
–
Monitoring and Controlling
–
Closing
• What you do not do but
should do in your real
world during each of the
project management
process groups.

#### [Slide 40]
Next Objectives
• Integration management
process
• Integrated change control
• Process for making changes
• Project management plan
• Project charter
• Business case
• Project selection
• Project documents
• Corrective action
• Prevention action
• Defect repair
• Project manager’s role as
integrator
• Constraints and
assumptions
More…

#### [Slide 41]
Thank you

---

## PM3_04 – Chương 04: Project Integration Management (Quản lý Tích hợp Dự án)
*Nguồn file gốc: `PM3_04.Project Integration Management_v1.0-4.pdf` (174 slides)*

#### [Slide 1]
Project Integration
Management

#### [Slide 3]
Objectives
• Integration management
process
• Integrated change control
• Project management plan
• Project charter
• Business case
• Project selection
• Corrective & preventive
action
• Defect repair
• Configuration management
system
• Change control system
• Change control board
• Cost-benefit analysis
> Next Slide

#### [Slide 4]
Objectives
• Kick off meeting
• Work authorization system
• Project statement of work
• Net present value
• Internal rate of return
• Payback period
• Present value
• Baselines
• Opportunity cost
• Sunk cost
• Depreciation
• Change management plan
• Configuration management
plan

#### [Slide 5]
Content
1. Project Integration Management
2. Develop Project Charter
3. Develop Project Management Plan
4. Direct and Manage Project Work
5. Manage Project Knowledge
6. Monitor and Control Project Work
7. Perform Integrated Change Control
8. Close Project or Phase
9. Other Concepts

#### [Slide 6]
1. Project Integrated
Management

#### [Slide 7]
> Overview
• Define processes needed to identify, define, combine, unify,
& coordinate the various processes & Project Management
activities
• Includes characteristics of unification, consolidation,
articulation & integrative actions that are crucial to project
successful completion
– Unification: Making single Process
– Consolidation: Joining multiple processes
– Articulation: Collect data from different processes convert into
meaningful information, reports.
– Integrative actions: - to bring together or incorporate (parts) into a
whole.

#### [Slide 8]
> Overview
• Integration is the key central activity in project management
• Project Integration Management is specific to PM and can
not be delegated or transferred.
• PM must consolidate & Integrate many action on day to
day basis (Changing requirements, resources, new
requirements etc.)
• Integration managements processes holds entire project
together

#### [Slide 9]
> Key concepts
•
Ensure the deliverable due dates of the product, service.
•
Provide project management plan to achieve project objectives.
•
Ensure the creation & the use of appropriate knowledge.
•
Manage the performance and changes.
•
Make integrated decisions regarding key changes.
•
Measure & monitor the project’s progress and take appropriate
action to meet project objectives.
•
Collect & analyze the data, and communicate to relevant
stakeholders.
•
Complete all the work & formally closing each phase, contract,
and the project.
•
Manage phase transitions.

#### [Slide 10]
> Trends & Emerging Practices
• Use of automated tools: PMIS/automated tools to collect,
analyze information
• Use of visual management tools: provides a real-time
overview of the project status, facilitates knowledge transfer
• Project knowledge management: identify knowledge
throughout project life cycle & transfer it to the target
audience
• Expanding the project manager ‘s responsibilities:
manage interfaces with various functional & operational
departments & senior management personnel
• Hybrid methodologies: agiles, business analysis
techniques …

#### [Slide 11]
> Tailoring Considerations
• What is an appropriate project life cycle?
• What phases should comprise the project life cycle?
Project life cycle
• What development life cycle and approach is appropriate for the product,
service or result?
• Is a predictive or adaptive approach appropriate?
• If adaptive, should the product be developed incrementally or iteratively?
• Is a hybrid approach best?
Development life cycle

#### [Slide 12]
> Tailoring Considerations
• What management processes are most effective based on the organizational culture and the
complexity of the project?
Management approaches
• How will knowledge be managed in the project to foster a collaborative working environment?
Knowledge management
• How will change be managed in the project?
Change
• What control boards, committees, and other stakeholders are part of the project?
• What are the project status reporting requirements?
Governance

#### [Slide 13]
> Tailoring Considerations
• What information should be collected throughout and at the
end of the project?
• How will historical information and lessons learned be made
available to future projects?
Lesson learned
• When and how should benefits be reported: at the end of the
project or at the end of each iteration or phase?
Benefits

#### [Slide 14]
> Considerations for Agile/Adaptive Environment
•
Engage team members as local
domain experts in integration
management.
•
Team members determine how plans
& components should integrate.
•
Control of the detailed product
planning & delivery is delegated to the
team.
•
PM focus on building a collaborative
decision-making environment &
ensuring the team has the ability to
respond to changes.

#### [Slide 15]
> Processes
4.1 Develop
project
charter
4.2. Develop
project
managemen
t plan
4.3. Direct
and Manage
Project work
4.4. Manage
project
knowledge
4.5. Monitor &
Control Project
Work
4.6 Perform
Integrated Change
Control
4.7 Close Project or
Phase

#### [Slide 16]
> Processes
Initiating
Planning
Executing
Monitoring &
Controlling
Closing
4.2. Develop
Project
Management Plan
4.3. Direct & Manage
Project Work
4.5. Monitor and Control
Project Work
4.6. Perform Integrated
Change Control
4.1. Develop Project
charter
4.7. Close Project
Or Phase
4.4. Manage Project
Knowledge

#### [Slide 17]
2. Develop Project Charter

#### [Slide 18]
> Overview
• Formally authorizes a existence of a project,
& provide PM authority to apply
organizational resources to project
activities.
– Authorizes a project
– Provide PM authority
– Gets resources to perform activities
• Issued & signed by Project initiator or
sponsor (External project authority -
Customer, Dept. head, PMO etc.)

#### [Slide 19]
> Overview
• Project charter
– Broad but, sufficiently detailed
– Is Project Kick-off document
– PM should be assigned as early as possible. Preferably, while
Charter is defined or prior to planning
– Contains
• Business Need
+ High level requirements
• Summary Milestones
+ Summary Budget
• High level risks
+ Project Manager assignment
• Stakeholder list
+ Deliverables
• Assumption
+ Constraints
• Measurable project objectives

#### [Slide 20]
> ITTO

#### [Slide 21]
> Process Flow

#### [Slide 22]
> Input

#### [Slide 23]
> Input
1.
Business document

Business case
– A documented economic feasibility study used to establish
validity of the benefits of a selected project
– Used as a basis for the authorization of further project
management activities.
– It describes necessary information from a business standpoint to
determine whether project is worth investment.
– Written by
•
Project initiator
•
Sponsor
•
Stakeholder

#### [Slide 24]
> Input
1.
Business document (cont.)
Business case (cont.)
–
It contains
•
Business background
•
Business Benefits
•
Assumption & Constraints
•
GAP analysis, Cost Benefit analysis
•
Expected Cost, ROI
–
Identify Business need
–
Establishes feasibility
–
Establishes business value & importance (Cost-benefit analysis)

#### [Slide 25]
> Input
1.
Business document (cont.)
Business case (cont.)
– Project selection approach
• Benefit measurement methods (Comparative approach)
Murder board (a panel of people who try to shoot down a new
project idea)
Peer review , Scoring models , & Economic models
• Constrained optimization methods (Mathematical approach)
• Linear programming , Integer programming: Allocating limited
resources in optimal way
• Dynamic programming, Multi-objective programming
• Programming - not referring to computer programing but it
means planning

#### [Slide 26]
> Input
1. Business document (cont.)
Business case (cont.)
– Project selection approach (cont.)
• Economic models
– Present Value; Net Present Value
– Internal rate of return
» Project has the higher the IRR number, the better
– Payback period
» The length of time it takes for the org to recover investment
» Project with the shorter payback period is the best choice
– Cost-benefit analysis
» Project with the higher benefit cost ratio is the best choice

#### [Slide 27]
> Input
1. Business document (cont.)
Business case (cont.)
– The business case is created as a result of one or more of the
following:
• Market demand
• Organizational need
• Customer request
• Technological advance
• Legal requirement
• Ecological impacts
• Social need

#### [Slide 28]
> Input
2. Agreements
–
Any document or communication that defines the initial
intentions for a project
–
Agreement forms
•
Contract
•
Memorandum of Understanding (MOU’s)
•
Service Level Agreements (SLA)
•
Letter of agreements
•
Letter of intents
•
Verbal Agreement
•
Email or other written agreements

#### [Slide 29]
> Input
3.
Enterprise Environmental Factors (EEF)
–
Governmental standards; Industry standards
–
Regulations
–
Project management information system
–
Organizational culture and structure, and Marketplace conditions
–
Organizational governance framework
–
Stakeholders’ expectations and risk thresholds
4.
Organizational Process Assets (OPA)
–
Organizational standard processes, policies
–
Portfolio, program, and project governance framework
–
Monitoring and reporting methods
–
Templates
–
Historical information and lesson learned

#### [Slide 30]
> Tool & Technique

#### [Slide 31]
> Tool & Technique
1. Expert Judgment
–
Assess input used to develop project charter
–
Applied to all technical & management details during this process
–
Experts are
•
Subject Matter Experts
•
Other units within the organization
•
Consultants
•
Other Stakeholders (including customer)
•
Professional and technical associations
•
Industry groups
•
Project Management Office

#### [Slide 32]
> Tool & Technique
2. Data gathering
–
It help’s group of people understand
their common objectives & assists
them to achieve these objectives.
–
It guides development of project
charter
–
Data-gathering techniques
•
Brainstorming
•
Focus groups
•
Interviews

#### [Slide 33]
> Tool & Technique
3.
Interpersonal & team skills
–
Conflict management: help bring stakeholders into alignment on:
•
Objectives
•
Success criteria
•
High-level requirements
•
Project description
•
Summary  milestone
•
…
–
Facilitation: ability to effectively guide a group event to a successful
decision, solution, or conclusion
–
Meeting management
•
Preparing the agenda
•
Ensuring that key stakeholder group is invited
•
Preparing & sending the follow-up minutes and actions

#### [Slide 34]
> Tool & Technique
4. Meeting
–
Meetings are held with key stakeholders to identify:
•
Project objectives
•
Success criteria
•
Key deliverables
•
High-level requirements
•
Summary  milestone
•
…

#### [Slide 35]
> Output

#### [Slide 36]
> Output
1. Project charter
– Formally authorizes a project & provide PM with
authority to apply organizational resources to project
– It contains
• Project purpose or justification, measurable
objectives & success criteria’s
• High level requirements
• High level project description
• High level risks
• Assumptions and constraints

#### [Slide 37]
> Output
1. Project charter
– It contains (cont.)
• Summary milestone schedule
• Summary budget
• Stakeholder list
• Project approval requirements
• Assign Project manager
• Name and authority of the sponsor or other
person(s) authorizing the project charter
– Refer to Template\2.2_Project Charter.doc

#### [Slide 38]
> Output
2. Assumption Log
– Record all assumptions and constraints throughout the
project life cycle
– It contains
• Operational assumptions
• Task assumptions

#### [Slide 39]
3. Develop Project Management Plan

#### [Slide 40]
> Overview
• With the help of project management team, PM prepare
– Baseline (Scope, Cost, Schedule)
– Describe how to Direct & Manage resources
– Describe how to Monitor & control resources
– Describe how to manage changes
– Report structure, frequency
– Document assumptions & decisions
– Describe how to manage the stakeholder
communication

#### [Slide 41]
> Overview
• The process of defining, preparing, coordinating &
integrating subsidiary plans
• It is a central document that defines the basis of all project
work

#### [Slide 42]
> Overview
• Subsidiary plans & 3 baselines

#### [Slide 43]
> Overview
• The Project Management Plan
– defines how the project is executed, monitored and
controlled, and closed
– contains scope, schedule, and cost baselines, against
which the PM will need to report project performance
• Scope baseline: Scope statement, Work breakdown structure
(WBS) and WBS dictionary
• Schedule baseline: The agreed-upon schedule, including the
start and end date, milestones
• Cost baseline: The time-phased cost budget

#### [Slide 44]
> Overview
• Deviations from baselines are often due to incomplete risk
identification and risk management
• Look at your Project management plan to see how you
planned to handle such a problem
• Remember difference of following concepts
– Project management plan – define HOW work will be
performed
– Project schedule – define activities/milestones on
timeline

#### [Slide 45]
> ITTO

#### [Slide 46]
> Process Flow

#### [Slide 47]
> Input

#### [Slide 48]
> Input
1. Project charter
–
It acts as a starting point for initial planning
–
It contains:
•
Purpose or Justification; Measurable objectives;
•
High level requirements; High level project description;
•
Summary milestone; Summary budget; Stakeholder list;
•
High level risks; Assumptions and constraints; Project approval
requirements; Assigned project manager,
•
Responsibility and authority level;
•
Name and authority of the sponsor or other person(s) authorizing the
project charter
–
Refer more at Template\2.2_Project Charter.doc

#### [Slide 49]
> Input
2. Outputs from other processes
–
Any baselines & subsidiary plans that are output from other
planning processes are input to Project Management Plan
–
All knowledge area management plans
–
All Baselines - Scope, Cost & Schedule
–
Document updates - e.g. Risk Register
–
Requirements

#### [Slide 50]
> Input
3.
Enterprise Environmental Factors (EEF)
–
Governmental standards; Industry standards
–
Regulations
–
Project management body of knowledge for vertical market
–
Organizational culture and structure, and Marketplace conditions
–
Organizational governance framework
–
Infrastructure
4.
Organizational Process Assets (OPA)
–
Organizational standard processes, policies
–
Process definitions
–
Change control procedures
–
Templates
–
Monitoring and reporting methods
–
Historical information and lesson learned

#### [Slide 51]
> Tool & Technique

#### [Slide 52]
> Tool & Technique
1. Expert Judgment
–
Experts are
•
Technical expertise
+Quality management expertise
•
HR & Training Expertise +Configuration management
expertise
–
Do activities such as
•
Tailor process
•
Develop technical and management details
•
Determine resources and skill levels
•
Define level of configuration management
•
Work prioritization

#### [Slide 53]
> Tool & Technique
2. Data gathering
–
It helps group of people understand their common objectives
& assists them to achieve these objectives.
–
It guides development of project management plan
–
Data-gathering techniques
•
Brainstorming
•
Checklist
•
Focus group
•
Interview

#### [Slide 54]
> Tool & Technique
3. Interpersonal & team skills
–
Conflict
management:
bring
diverse
stakeholders
into
alignment on all aspects of the project management plan
–
Facilitation: ensure that
•
Participants achieve a mutual understanding
•
All contributions are considered
•
conclusions or results have full buy-in according to the
decision process established for the project
–
Meeting management: develop, unify, and agree on the
project management plan

#### [Slide 55]
> Tool & Technique
4. Meeting
–
Purpose:
•
Discuss the project approach
•
Determine how work will be executed to accomplish the
project objectives
•
Establish the way the project will be monitored and controlled
–
Kick-off meeting:
•
Communicate the objectives of project
•
Gain the commitment of the team
•
Explain the roles & responsibilities of each stakeholder

#### [Slide 56]
> Output

#### [Slide 57]
> Output
1. Project management plan
– Describes how project will be executed, monitored and
controlled.
– It integrates & consolidates all the subsidiary plans and
baselines from planning processes.
– Project management plan contains:
• Project Approach / Phases
• Process Tailoring Details
+ Project Baselines
• Subsidiary Plans
+ Integrated Change control
• Performance Reporting
+ Supporting Documents

#### [Slide 58]
> Output
1.
Project management plan (cont.)
– It may also include the following:
• Project Lifecycle & applicable processes for each phase
• How work will be executed to meet project objectives
• How integrity of project baseline will be maintained
• Requirements and techniques for communication among
stakeholders
• Key management reviews for content, the extent of, and
timing to address, open issues and pending decisions
• Change & Configuration management plans

#### [Slide 59]
> Output
1. Project management plan (cont.)
– It will document Process Tailoring
• Select Project Management processes for each phase
• Level of process implementation
• Description of selected process Tools & Techniques

#### [Slide 60]
> Output
1. Project management plan (cont.)
– Supporting documents / other project documents
• Project Agreements/ contacts
• Seller Information
• Project forecasts
• Activity lists
• Project estimates
• Performance assessments
– Refer to Template\3.35_Project Management Plan.doc

#### [Slide 61]
4. Direct And Manage Project Work

#### [Slide 62]
> Overview
• This is about executing the plan. Performing actual work
• Activities involved
– Direct resources
+ Manage resources
– Manage Vendor
+ Train resources
• Results in
– Deliverables (Prototype, Software build, tested application)
• Focus on delivering project results to achieve project
objectives
• PM must spend only necessary efforts, time & resources

#### [Slide 63]
> Overview
• The process of performing work defined in Project
management plan to achieve the project’s objectives.
• It related to overall management of project work

#### [Slide 64]
> Overview
• Activities involved
– Perform activities to accomplish requirements
– Create project deliverables
– Obtain, manage & use resources
– Provide Staff, training, establish & manage project
communication
– Generate project data ( Cost, schedule, progress and quality)
– Manage risks; Manage sellers and suppliers
– Manage stakeholders; Document Lesson learned
– Issue change requests; Implements standards

#### [Slide 65]
> ITTO

#### [Slide 66]
> Process Flow

#### [Slide 67]
> Input

#### [Slide 68]
> Input
1. Project management plan
–
Describes how project will be executed, monitored and
controlled
–
It integrates & consolidates all the subsidiary plans and
baselines from planning processes
–
Refer the previous process in “Develop project
management plan”
–
Refer to Template\3.35_Project Management Plan.doc

#### [Slide 69]
> Input
2. Project documents
–
Change log: contains the status of all change requests.
–
Lesson learned register: improve the performance of the
project and to avoid repeating mistakes
–
Milestone list: shows the scheduled dates for specific
milestones
–
Project communications:
• Performance reports
• Deliverable status
• Other information generated by the project

#### [Slide 70]
> Input
2. Project documents (cont.)
–
Project schedule: includes list of work activities, durations,
resources, planned start and finish dates …
–
Requirements traceability matrix: links product
requirements to the deliverables that satisfy them.
–
Risk register: provides information on threats and
opportunities.
–
Risk report: provides information on sources of overall
project risk along with summary information on identified
individual project risks.

#### [Slide 71]
> Input
3. Approved change requests
– It is output of Perform Integrated change Control process.
– Approved CR’s are scheduled & implemented by project team,
& can impact any area of PMP.
– Can also modify Policies, PMP, Procedures, Costs, or budgets
or revise schedules

#### [Slide 72]
> Input
4. Enterprise Environmental Factors (EEF)
–
Organizational structure, culture, management practices, and
sustainability
–
Infrastructure
–
Stakeholder risk thresholds
5. Organizational Process Assets (OPA)
–
Organizational standard processes, policies
–
Issue and defect management procedures
–
Change control and risk control procedures
–
Historical information and lesson learned

#### [Slide 73]
> Tool & Technique

#### [Slide 74]
> Tool & Technique
1. Expert judgment
–
It is applied to all technical and management details
during this process
–
Experts about
•
Technical knowledge
•
Cost & budget management
•
Legal and procurement
•
Legislation and regulations
•
Organizational governance

#### [Slide 75]
> Tool & Technique
2. Project management information system
– Helps to store, retrieve & distribute project documents.
Track resource utilization
– Manage Change requests - Input, Review & approval
– Automate information gathering & reporting on KPI
– Provide access to:
• Scheduling Tool or Work Authoring system
• Configuration Management system
• Information collection & distribution system
• Interface to other Automated online systems

#### [Slide 76]
> Tool & Technique
3. Meetings
– Meeting Types
• Information Exchange (WSR, Team status meetings)
• Brainstorming, Option evaluation or Design
• Decision making (Steering committee, CCB meetings)
– Meetings should not be mixed
– Should have well defined Agenda, Objective & timeframe
– Minutes of the meeting should be document and stored
– Most effective when all participants are face to face

#### [Slide 77]
> Output

#### [Slide 78]
> Output
1. Deliverables
–
Any unique and verifiable product, result or a capability
to perform the service
–
This is required to be produced to complete process,
phase or project
–
They are typically tangible components completed to
meet the project objective
•
Elements of PMP
+ Requirements documents
•
Completed component + Signed Contract
•
Constructed building

#### [Slide 79]
> Output
1. Deliverables (cont.)
–
Produce deliverable
•
During the execution process
–
Verify deliverable
•
To meet quality standards
–
Validate deliverable
•
For final Customer acceptance

#### [Slide 80]
> Output
2. Work performance data
–
Raw observations and measurements identified during activities
being performed to carry out the project work
–
Data is gathered through work execution and passed to the
controlling processes of each process area for further analysis

#### [Slide 81]
> Output
3.
Issue log
–
Help the project manager effectively track & manage issues,
ensuring that they are investigated and resolved.
•
Issue type
•
Who raised the issue and when
•
Description
•
Priority
•
Who is assigned to the issue
•
Target resolution date
•
Status
•
Final solution.

#### [Slide 82]
> Output
4. Change requests
–
Formal proposal to modify any document, deliverables
or baseline
–
This process has Approved CR as Input & CR as output
–
Change request
•
Corrective action
•
Preventive action
•
Defect repair
•
Updates

#### [Slide 83]
> Output
5.
Project management plan updates
–
Elements of the project management plan that may be
updated
•
Management plan of Scope, Requirement, Schedule, Cost, Quality,
Human resource, Communication, Stakeholder and Project
baselines, Process improvement plan, Procurement management
plan
6.
Project document updates
–
May be updated
•
Requirement documentation, Project logs, Risk register and
Stakeholder register
7.
Organizational process assets updates

#### [Slide 84]
5. Manage Project Knowledge

#### [Slide 85]
• Project knowledge management is about turning into
practice learning from experience in order to capture, share
and save knowledge in time.
> Overview
• Key benefit:
– Prior  organizational knowledge is
leveraged to produce or improve the
project outcomes.
– Knowledge created by the project is
available to support organizational
operations & future projects or
phases.

#### [Slide 86]
• Definition: The process of using existing knowledge and
creating new knowledge to achieve the project’s objectives
& contribute to organizational learning.
• This process is performed throughout the project.
> Overview

#### [Slide 87]
> Types of Knowledge
Explicit knowledge
•Data, information
•Documents
•Records
•Files
Tacit knowledge
•Experience
•Thinking
•Competence
•Commitment
Objective & rational knowledge that
can be expressed in words, sentences,
numbers, or formulas (context-free)
Subjective & experiential
knowledge that can not be
expressed in words,
sentences, numbers, or
formulas (context-specific)

#### [Slide 88]
> ITTO

#### [Slide 89]
> Process Flow

#### [Slide 90]
> Input

#### [Slide 91]
> Input
1. Project management plan
–
Describes how project will be executed, monitored and
controlled
–
It integrates & consolidates all the subsidiary plans and
baselines from planning processes

#### [Slide 92]
> Input
2. Project documents
Lesson learned
The knowledge gained
from the process of
performing the project
Project team assignments
Type of competencies and
experience available in the
project
Resource Breakdown
Structure
A breakdown of the
resources required to
complete the project, by
category and type
Stakeholder Register
A prioritized list of all of
the project’s stakeholders
and the pertinent
information about them

#### [Slide 93]
> Input
3. Deliverables
–
Any unique and verifiable product, result or a capability
to perform the service
–
This is required to be produced to complete process,
phase or project
–
They are typically tangible components completed to
meet the project objective
•
Elements of PMP
+ Requirements documents
•
Completed component + Signed Contract
•
Constructed building

#### [Slide 94]
> Input
4. Enterprise Environmental Factors (EEF)
–
Organizational, stakeholder, and customer culture
–
Geographic distribution of facilities and resources
–
Organizational knowledge experts
–
Legal and regulatory requirements and/or constraints
5. Organizational Process Assets (OPA)
–
Organizational standard policies, processes, and procedures
–
Personnel administration
–
Organizational communication requirements
–
Formal knowledge-sharing and information-sharing procedures

#### [Slide 95]
> Tool & Technique

#### [Slide 96]
> Tool & Technique
1. Expert judgment
–
Experts about
•
Knowledge management
•
Information management
•
Organizational learning
•
Knowledge & information management tools
•
Relevant information from other projects

#### [Slide 97]
> Tool & Technique
2. Knowledge management
– Helps to connect people so they can work together to
create new knowledge, share tacit knowledge, and
integrate the knowledge of diverse team members
• Networking
• Communities of practice
• Virtual meetings
• Work shadowing
• Discussion forums
• Seminars/Conferences
• Workshops
• Storytelling
• Knowledge fairs & cafes
• Trainings

#### [Slide 98]
> Tool & Technique
3. Information management
– Helps to create & connect people to information by sharing
simple, unambiguous, codified explicit knowledge
• Lesson learned register
• Library services
• Information gathering (web searches/reading published articles)
• Project management information system (PMIS)
– Can be enhanced by adding an element of interaction (ex:
“contact me” function helps users can get in touch with the
originators)

#### [Slide 99]
> Tool & Technique
4.
Interpersonal & Team skills
– Active
listening:
reduces
misunderstandings
and
improves
communication and knowledge sharing.
– Facilitation: guides a group to successful decision, solution, or
conclusion.
– Leadership: communicate the vision & inspire the project team to
focus on the knowledge objectives.
– Networking: establishes and creates the conditions to share tacit
and explicit knowledge.
– Political awareness: plan communications based on the project
environment as well as the organization’s political environment.

#### [Slide 100]
> Output

#### [Slide 101]
> Output
1. Lessons learned register
–
Record challenges, problems, realized risks and
opportunities, or other content.
•
Category & description of the situation
•
Impact
•
Recommendation
•
Proposed action
–
Knowledge can be documented using videos, pictures,
audios, or other suitable means.

#### [Slide 102]
> Output
2. Project management plan updates
–
Any component of the project management plan may be
updated as a result of this process
•
Management plan of Scope, Requirement, Schedule, Cost,
Quality, Resource, Communication, Stakeholder and Project
baselines, Process improvement plan, Procurement management
plan
3. Organizational process assets updates
–
Some of new knowledge that is created during the
project is codified, embedded in deliverables, or
embedded in improvements to processes & procedures

#### [Slide 103]
6. Monitor and Control Project Work

#### [Slide 104]
> Overview
• Tracking, reviewing, & reporting progress to meet
performance objectives defined in project management plan
• It allows stakeholder to understand current state of project,
steps taken, budget, schedule & scope forecasts
• Activities PM need to do
– Continuous improvement (Analyze variance & recommend)
– Continuously Monitor Project work (Resources, Task status)
– Collect project status data & measure against schedule (CPI,
SPI, EV)

#### [Slide 105]
> Overview
•
Monitoring
– Collect, measure information
– Compare planned vs actuals
– Analyzing variances
– Evaluating trends
•
Controlling
– Recommending corrective,
preventive actions

#### [Slide 106]
> Overview
• Comparing actual project performance against the project
management plan
• Assess performance to determine whether any corrective or
preventive actions are indicated
• Identify new risks. Analyze, track, & monitor existing project
risks. Ensure risk response is executed.
• Maintain an accurate, timely information base (status
reports)

#### [Slide 107]
> Overview
• Provide information (not data) to
support status reporting, progress
measurement, and forecasting.
• Provide forecasts to update current
cost and current schedule
information
• Monitor implementation of approved changes as they occur
• Provide appropriate reports on project progress

#### [Slide 108]
> Overview
• Direct & Manage
– Focus on execution
– Focus on work completion
– PM needs directing & delegating skills
• Monitor & Control
– Focus on monitoring & controlling
– Ensure work is done in right way
– PM needs oversight & correction skills

#### [Slide 109]
> ITTO

#### [Slide 110]
> Process Flow

#### [Slide 111]
> Input

#### [Slide 112]
> Input
1. Project management plan
–
Subsidiary
plans,
baselines
and
refer
to
Template\3.35_Project
Management Plan.doc
2. Project document
 Schedule forecast
–
Derived from progress against the schedule baseline & computed
Estimate
To
Complete (ETC),
Schedule
Variance
(SV),
Schedule
Performance Index (SPI)

#### [Slide 113]
> Input
2. Project document (cont.)
Cost forecasts
–
Derived from progress against the cost baseline and computed
estimates to complete (ETC), Cost Variance (CV), Cost Performance
Index (CPI)
–
EAC & BAC are compared to see if project is still within tolerance
ranges or change request is required

#### [Slide 114]
> Input
2. Project document (cont.)
–
Assumption log
–
Basis of estimates
–
Issue log
–
Lessons learned register
–
Milestone list
–
Quality reports
–
Risk register
–
Risk report

#### [Slide 115]
> Input
3. Work performance information
–
WPI is the performance data collected from various
controlling processes.
–
Analyzed in context, and integrated based on relationships
across various areas.
–
However, WPI is correlated and contextualized, and provides
a sound foundation for project decisions.

#### [Slide 116]
> Input
4.
Agreements
–
Any document or communication that defines the initial intentions of
a project
–
Agreement forms
•
Contract
•
Memorandum of Understanding (MOU’s)
•
Service Level Agreements (SLA)
•
Letter of agreements
•
Letter of intents
•
Verbal Agreement
•
Email or other written agreements
5.
Enterprise Environmental Factors
6.
Organizational Process Assets

#### [Slide 117]
> Tool & Technique

#### [Slide 118]
> Tool & Technique
1. Expert judgment
–
Used by Project Management team to interpret the
information provided by monitor & control process.
–
The PM in collaboration with team, determines the
action required to ensure that project performance
matches expectations

#### [Slide 119]
> Tool & Technique
2. Data analysis
–
Used to evaluate, analyze or forecasts potential
outcomes based on the possible variations of the
project variables & there relationship with other
variables
•
Alternatives analysis
•
Cost-benefit analysis
•
Earned value analysis
•
Root Cause Analysis
•
Trend analysis
•
Variance analysis

#### [Slide 120]
> Tool & Technique
3. Decision making
Voting
– Unanimity
– Majority
– Plurality

#### [Slide 121]
> Tool & Technique
4. Meetings
–
Attendees include project manager, project team and
appropriate stakeholders
–
Meetings should be prepared with a well-defined
agenda, purpose, objective, and time frame
–
Should be documented with meeting minutes and
action items.
–
Virtual meetings can be held using audio/video
conferencing tools

#### [Slide 122]
> Output

#### [Slide 123]
> Output
1. Work performance reports
–
WPR are the representation of work performance information
compiled in Project documents, intended to generate decisions,
actions or awareness

#### [Slide 124]
> Output
2. Change requests
–
As a result of comparing planned results to Actuals, Change
Requests may be issues to expand, adjust or reduce the
project scope, quality, schedule or cost baselines.
•
Corrective action
•
Preventive action
•
Defect repairs
•
Updates

#### [Slide 125]
> Output
3. Project management plan updates
–
Changes identified may effect the overall PM plans and
baselines
4. Project document updates
–
Schedule & cost forecasts,
–
Issue log
–
Lessons learned register, and
–
Risk register

#### [Slide 126]
7. Performance Integrated Change
Control

#### [Slide 127]
> Overview
• Perform Integrated Change Control is the process of
reviewing all change requests; approving changes and
managing changes to deliverables, organizational process
assets, project documents, and the project management
plan; and communicating their disposition
• Any stakeholder can request changes on the project
• Always look at project objective
• Coordinate changes across the project
• Ensure changes are controlled

#### [Slide 128]
> Overview
• Reviewing all CR’s, approving changes & managing changes
to deliverables, OPA, project documents & PMP
• It allows documented changes within project to be
considered in a integrated fashion while reducing a project
risk

#### [Slide 129]
> Overview
• Perform change control “step by step”
1.
Change is requested (M&C , D&M process)
2.
Create change request
3.
Analyze change request by PM & Team
4.
Chang control board (CCB) decide on CR
•
Rejected
•
Request more information
•
Accepted
5.
Communicate decision
6.
Implement change by D&M process

#### [Slide 130]
> Overview
• Change control board (CCB)
– A formally chartered group responsible for reviewing, evaluating,
approving, delaying, or rejecting changes to the project, & for
recording & communicating.
– Change request is changed status by CCB
• New
• Denied
• Returned for information
• Delay
• Approved

#### [Slide 131]
> Overview
• Change control
– A process whereby modifications to documents, deliverables, or
baselines associated with the project are identified, documented,
approved, or rejected
• Change control system
– A set of procedures that describes how modifications to the project
deliverables and documentation are managed and controlled
• Change control tools
– Manual or automated tools to assist with change and/or configuration
management. At a minimum, the tools should support the activities of
the CCB

#### [Slide 132]
> Overview
• Configuration management system
– A subsystem of the overall project management system. It is a
collection of formal documented procedures used to apply technical
& administrative direction and surveillance to
– Identify & document: functional & physical characteristics of a
product or component
– Control: Any changes to such characteristics
– Record & report: Each change & its implementation status
– Support: Audit of the products, results, or components to verify
conformance to requirements

#### [Slide 133]
> ITTO

#### [Slide 134]
> Process Flow

#### [Slide 135]
> Input

#### [Slide 136]
> Input
1. Project management plan
–
Describes how project will be executed, monitored and
controlled
–
Provide information to compare CR against various plans,
baselines & project objectives
•
Scope baseline
Schedule baseline
•
Cost baseline
–
Change management plan
•
Provide details about change management process,
procedure to be followed. Also, detailed about change
control system

#### [Slide 137]
> Input
2. Project documents
–
Basis of estimates:
•
How the duration, cost, and resources estimates were
derived and can be used to calculate the impact of the
change in time, budget, and resources
–
Requirements traceability matrix
•
Helps assess the impact of the change on the project
scope
–
Risk report
•
Presents information on sources of overall and individual
project risks involved by the change requested

#### [Slide 138]
> Input
3. Work performance reports (WPR)
–
WPR may contain data in graphical forms
–
Monitor & Control Project Work  Work performance
reports  Perform Integrated Change Control

#### [Slide 139]
> Input
4. Change requests
–
Formal proposal to modify any document, deliverables or
baseline
–
Refer to Template\4.3_Change Request.doc

#### [Slide 140]
> Input
5. Enterprise Environmental Factors
–
Legal restrictions
–
Government or industry standards
–
Regulations
–
Organizational governance framework
–
Contracting and purchasing constraints
6. Organizational Process Assets
–
Change Control procedures
–
Procedures for approving & issuing change authorization
–
Configuration management knowledge base

#### [Slide 141]
> Tool & Technique

#### [Slide 142]
> Tool & Technique
1. Expert judgment
–
Experts discuss & analyze changes, also may be a part of
CCB to decide outcome of the Change request
2. Change control tools
–
Tools are used to manage the change requests and the
resulting decisions
–
Additional considerations should be made for
communication to assist the CCB members in their duties as
well as distribute the decisions to the appropriate
stakeholders.
–
Be able manual or automated tools

#### [Slide 143]
> Tool & Technique
3.
Data analysis
–
Alternatives analysis: used to assess the requested changes and
decide which are accepted, rejected, or need to be modified to be
finally accepted
–
Cost-benefit analysis: determine if the requested change is worth
its associated cost.
4.
Decision making
–
Voting: unanimity, majority, or plurality
–
Autocratic decision making: one individual takes the responsibility
for making the decision for the entire group
–
Multicriteria decision analysis: uses a decision matrix to provide a
systematic analytical approach to evaluate the requested changes
according to a set of predefined criteria

#### [Slide 144]
> Tool & Technique
5.
Meetings
–
Change control meetings
–
Change Control Board (CCB) is responsible for meeting -
Review, approve/Reject the Change.
–
CCB may also review Configuration Management activities.
–
CCB decisions are formally documented & shared

#### [Slide 145]
> Output

#### [Slide 146]
> Output
1. Approved change requests
–
Approved CR will be implemented by Direct and Manage
process groups
–
Change request life cycle
1.
Submit change request to PM
2.
Evaluate CR (Approve or Reject)
3.
Detailed evaluation (Impact, Option Analysis, Recommendation)
4.
Present in CCB (Reject, Approve or Defer)
5.
Update plan & documents, communicate
6.
Implement change
7.
Communicate to stakeholder

#### [Slide 147]
> Output
2. Project management plan updates
–
Any subsidiary plans and baselines that are subject to formal
Change control Process
–
Changes to baselines should only show the changes from
the current time forward. Past performance may not be
changed. This protects the integrity of the baselines and the
historical data of past performance
3. Project document updates
–
All documents subject to formal Change control Process

#### [Slide 148]
Robin Sharma
“Success is less about
luck and more about
practice”

#### [Slide 149]
8. Close Project or Phase

#### [Slide 150]
> Overview
• The process of finalizing all activities across all of the PMP
Groups to formally complete the project or phase
• It provides lesson learned, the formal ending of the project
work, and release of organization resources to pursue new
endeavors

#### [Slide 151]
> Overview
• Project managers focuses on
– Reviewing all prior information from the previous phase
closures.
– Reviews scope baseline to ensure completion before
considering the project closed.
– Ensure all project work is completed & project has met its
objectives.
– Establishes the procedures to investigate & document reasons
for actions taken if a project is terminated before completion.
– For successful closure, PM has to engage all concern
stakeholders

#### [Slide 152]
> Overview
• Project managers focuses on
– Process includes all planned activities necessary for
administrative closure of the project or phase
– Actions and activities includes:
• Satisfying completion or exit criteria.
• Transfer project’s products or services to operations.
• Collect project or phase records
• Audit project success or failure
• Gather lessons learned
• Archive project information

#### [Slide 153]
> ITTO

#### [Slide 154]
> Process Flow

#### [Slide 155]
> Input

#### [Slide 156]
> Input
1.
Project charter
–
Document of the project success criteria, the approval requirements,
and who will sign off on the project
2.
Project management plan
–
PMP becomes the agreement between the project manager &
sponsor, defining what constitutes the project completion
3.
Project documents
4.
Accepted deliverables
–
Approved
product
specifications,
delivery
receipts,
&
work
performance documents. Partial or interim deliverables may also be
included for phased or cancelled projects
5.
Business documents
–
Business case: document business need and the cost benefit analysis
–
Benefits management plan: outline the target benefits of the project

#### [Slide 157]
> Input
6. Agreements
–
Contains the requirements for formal procurement closure
7. Procurement documentation
–
Used for lessons learned information and as a basis for
evaluating contractors for future contracts
8. Organizational process assets
–
Project or phase closure guidelines or requirements
–
Configuration management knowledge base

#### [Slide 158]
> Tool & Technique

#### [Slide 159]
> Tool & Technique
1.
Expert judgment
–
Experts ensures Project or phase closures is performed to appropriate
standards. Expertise is available through - other PM within
organization, PMO, Professional or Technical associations
2.
Data analysis
–
Document analysis:
•
Assessing avaible documentation for lesson learned & knowledge
sharing
–
Regression analysis:
•
Analyze interrelationships between different project variables for
performance improvement
–
Trend analysis:
–
Variance analysis:
•
Compare what was initially planned and the end result

#### [Slide 160]
> Tool & Technique
3. Meetings
–
This may include project team members and other
stakeholders, involved in or affected by the project.
Types of meetings include, but are not limited to
lessons learned, closeout, user group, and review
meetings.

#### [Slide 161]
> Output

#### [Slide 162]
> Output
1. Project documents updates
–
All project documents may be updated and marked as final versions
as a result of project closure.
2. Final product, service or result transition
–
This output refers to Transition of Final product, service or result that
project was Authorized to produce.
–
In case of a phase closure, it refers to intermediate product, service or
result of that phase

#### [Slide 163]
> Output
3. Final report
–
Summary level description of the project or phase.
–
Scope objectives vs evidence that the completion criteria were met.
–
Quality objectives vs actual milestone delivery dates, and reasons for
variances
–
Cost objectives vs actual costs, and reasons for any variances
–
Summary of the validation information
–
Schedule objectives vs actual delivery, and reasons for variances.
–
How the final product, service, or result achieved the business needs
identified in the business plan
–
Summary of any risks or issues encountered and how they were
addressed

#### [Slide 164]
> Output
4. Organizational process assets updates
–
Project files: PMP; scope, cost, schedule, and project calendars; risk &
other registers; CM documentation; planned risk response actions;
and risk impact.
–
Project or phase closure documents: formal documentation that
indicates completion of the project or phase & the transfer of the
completed project or phase deliverables to others.
–
Historical information & lessons learned information: that has been
recommended for use by future projects

#### [Slide 165]
Nikos Kazantzukis
“In order to succeed,
we must first believe
that we can.”

#### [Slide 166]
9. Other Concepts

#### [Slide 167]
> Concepts
• Contract Closure
–
A contract is closed upon reaching the end of the contract, or when
a contract is terminated before the work is completed.
–
Termination is usually done by buyer - if the work is no longer
required, or if the work performed is not acceptable.
–
The seller may still need to be compensated for the work completed,
as per clauses in contract.
–
In multi-phase projects, Close Procurements closes appropriate
contract(s) for that phase of project. Thus, process may be repeated
many times in a project.
–
Unresolved claims may be subject to litigation after Close
Procurements is completed.
–
A complete set of indexed contract documentation is prepared -
Output of Close Procurements

#### [Slide 168]
> Concepts
• Contract Closure vs Project closure
– Procurement Closure may be done multiple times ( once for
each contract) during the lifecycle of a project.
– Administrative Closure is only done once per phase, or for the
entire project.
– Project closure is not complete without procurement closure.
– Product acceptance is carried out using the Close Project or
Phase process.
– The contracts are closed using each Close Procurement
process

#### [Slide 169]
> Concepts
• Opportunity cost
– This term refers to the opportunity given by selecting one
project over another
– The opportunity cost is the value of the project not selected
• Sunk cost
– Sunk costs are expended costs. It should not be considered
when deciding whether to continue with a troubled project
• Depreciation
– Straight Line Depreciation
– Accelerated Depreciation
(Refer to https://www.oldschoolvalue.com/blog/valuation-methods/straight-line-and-
accelerated-depreciation-methods)

#### [Slide 170]
Summary
• Integration management
process
• Integrated change control
• Project management plan
• Project charter
• Business case
• Project selection
• Corrective & preventive
action
• Defect repair
• Configuration management
system
• Change control system
• Change control board
• Cost-benefit analysis
> Next Slide

#### [Slide 171]
Summary
• Kick off meeting
• Work authorization system
• Project statement of work
• Net present value
• Internal rate of return
• Payback period
• Present value
• Baselines
• Opportunity cost
• Sunk cost
• Depreciation
• Change management plan
• Configuration management
plan

#### [Slide 172]
Next Objectives
• Scope management process
• Scope baseline
• Project scope statement
• WBS – WBS dictionary
• Requirement traceability
matrix
• Work package, Product
scope
• Product analysis
• Verified deliverable
• Brainstorming
• Nominal group technique
• Delphi technique
• Group decision making
• Requirement categories
• Context diagram
• Prototype
• Observation
> And More…

#### [Slide 173]
Thank you

#### [Slide 174]
Relaxing …

---

## PM3_05 – Chương 05: Project Scope Management (Quản lý Phạm vi Dự án)
*Nguồn file gốc: `PM3_05_Project Scope Management_v1.0-3.pdf` (157 slides)*

#### [Slide 1]
Project Scope
Management

#### [Slide 3]
Objectives
•
Scope management process
•
Scope baseline
•
Project scope statement
•
WBS – WBS dictionary
•
Requirement traceability matrix
•
Work package, Product scope
•
Product analysis
•
Verified deliverable
•
Brainstorming
•
Nominal group technique
•
Delphi technique
•
Group decision making
•
Requirement categories
•
Context diagram
•
Prototype
•
Observation
•
Gold platting & Scope Creep

#### [Slide 4]
Content
1. Project Scope Management
2. Plan Scope Management
3. Collect Requirements
4. Define Scope
5. Create Work Breakdown Structure
6. Validate Scope
7. Control Scope
8. Other Concepts

#### [Slide 5]
1. Project Scope
Management

#### [Slide 6]
> Overview
• Scope definition
– The sum of the products, services and results to be provided as a
project
– Project includes all work required, and only the work required, to
complete the project successfully

#### [Slide 7]
> Overview
Project scope
• The work performed to deliver
a product, service, or result
with specified features &
functions.
• Project scope statement
• WBS & WBS dictionary
Product scope
• The features and functions that
characterize a product, service,
or result
• Product requirements
• Product specification

#### [Slide 8]
> Predictive vs Adaptive in Scope management
Predictive
Adaptive
• Deliverables are defined at the beginning of
the project & any changes to the scope are
progressively managed
• Deliverables are developed over multiple
iterations where a detailed scope is defined
and approved for each iteration when it begins.
•Collect Requirements, Define Scope, and
Create WBS are performed toward the
beginning of the project and updated as
necessary
•Validate Scope occurs with each deliverable or
phase review and Control Scope is an ongoing
process
•Collect Requirements, Define Scope, and
Create WBS are repeated for each iteration.
•Validate Scope and Control Scope are
repeated for each iteration.
•Scope baseline is used as a basic for
comparison while performing Validate Scope
and Control Scope
•Backlog (including product requirements &
user stories) reflect current needs of project.

#### [Slide 9]
> Overview
• Completion of the project scope is measured against the
project management plan
• Completion of the product scope is measured against the
product requirements
• The stakeholder needs to get involved early on during
planning (sometimes initiating as well) and to provide
inputs about quality of deliverables so that Control Quality
can assess the performance and recommend necessary
changes.

#### [Slide 10]
> Overview
• Scope management required to ensure that the projects
include all the work require and ONLY the work required to
complete the project successfully
• Importance of scope
– Project team needs clear understanding of the work
– Documentation is key to delivery
– All documents should be accepted (sign-off)
– Clear change control process must be followed for any
changes

#### [Slide 11]
> Trends & Emerging Practices
•
Collaboration with business analysis professionals to:
–
Determine problems & identify business needs;
–
Identify & recommend viable solutions for meeting those needs;
–
Elicit, document & manage stakeholder requirements in order to meet business &
project objectives
–
Facilitate the successful implementation of the product, service, or end result of the
program or project
•
Business analyst should be assigned to resources with sufficient
business analysis skills & expertise.
•
The project manager is responsible for ensuring that requirements-
related work are performed on time and within budget & deliver value
•
The relationship between a project manager and a business analyst
should be a collaborative partnership

#### [Slide 12]
> Trends & Emerging Practices
• A project will have a higher likelihood of being successful if
project managers and business analysts fully understand each
other’s roles and responsibilities to successfully achieve project
objectives!!!

#### [Slide 13]
> Tailoring of Scope Management
• Does the organization have formal or informal knowledge and
requirements management systems?
• What guidelines should the project manager establish for
requirements to be reused in the future?
Knowledge & requirements management
• Does the organization have existing formal or informal validation and
control-related policies, procedures, and guidelines?
Validation & control

#### [Slide 14]
> Tailoring of Scope Management
• Does the organization use agile approaches in managing projects?
• Is the development approach iterative or incremental?
• Is a predictive approach used?
• Will a hybrid approach be productive?
Development approach
• Are there areas of the project with unstable requirements?
• Do unstable requirements necessitate the use of lean, agile, or other adaptive techniques until they
are stable and well defined?
Stability of requirements
• Does the organization have formal or informal audit and governance policies, procedures and
guidelines?
Governance

#### [Slide 15]
> Considerations for Agile/Adaptive Environment
•
Spend less time trying to define and agree on scope in the early
stage of the project.
•
Spend more time establishing the process for its ongoing
discovery and refinement.
• Build and review prototypes and release versions in order to
refine the real requirements.
• Scope is defined and redefined throughout the project.

#### [Slide 16]
> Processes
5.1 Plan Scope
Management
5.2. Collect
Requirements
5.3. Define Scope
5.4. Create WBS
5.5 Validate Scope
5.6 Control Scope

#### [Slide 17]
> Processes
Initiating
Planning
Executing
Monitoring &
Controlling
Closing
5.1. Plan Scope
Management
5.4. WBS
5.5. Validate Scope
5.3. Define Scope
5.2. Collect Requirement
5.6. Control Scope

#### [Slide 18]
2. Plan Scope Management

#### [Slide 19]
> Overview
• Process create a scope management plan that documents
how the project scope will be
– Defined
- Developed
– Monitored
- Controlled
– Verified
• This plan helps reduce the risk of project scope creep
• It provides guidance & direction on how scope will be
managed throughout the project lifecycle

#### [Slide 20]
> ITTO

#### [Slide 21]
> Process Flow

#### [Slide 22]
> Input

#### [Slide 23]
> Input
1. Project charter
–
It provides the project context to plan the scope
–
Provides high-level project description and product
characteristics from the project statement of work
2. Project management plan
–
Approved subsidiary plans of PMP are used such as
•
Stakeholder engagement plan
•
Communication management plan
•
Risk management plan
•
And other subsidiary plans.
–
It influence approach taken for planning & managing scope

#### [Slide 24]
> Input
3. Enterprise Environmental Factors
– Organization culture
– Infrastructure
– Resources
– Personnel administration
– Marketplace condition
4. Organizational Process Assets
– Policies & Procedures
– Historical information
– Lessons Learned

#### [Slide 25]
> Tool & Technique

#### [Slide 26]
> Tool & Technique
1. Expert Judgment
–
Input received from knowledgeable
& experienced parties in developing
scope management plans
–
It can be provided by group or
person with specialized, education,
knowledge, skills etc.

#### [Slide 27]
> Tool & Technique
2. Data Analysis
Alternatives analysis
– Various ways of collecting requirements,
elaborating the project and product scope, creating
the product, validating the scope, and controlling
the scope are evaluated.

#### [Slide 28]
> Tool & Technique
3. Meetings
–
Project team may attend meetings
•
Project manager
•
Sponsor
•
Selected team members
•
Selected stakeholders
–
Any one with scope related responsibilities should
attend meetings

#### [Slide 29]
> Output

#### [Slide 30]
> Output
1. Scope management plan
– Contains how to
• Prepare detailed project scope statement
• Enables the creation of the WBS
• Establishes how WBS will be maintained and approved
• How formal acceptance of deliverables will be
obtained
• How requests for changes will be controlled &
processed

#### [Slide 31]
> Output
2. Requirement management plan
– The requirements management plan is a component of the
project management plan that describes how
requirements will be analyzed, documented, and managed
– Components of Requirement management plan
• How to requirements activities will be planned, tracked &
reported; Configuration Management to initiate, track &
report changes.
• Product metrics that will be used and the rationale for
using; Which requirement attributes will be captured on
traceability matrix
Refer to Template\3.3_Requirements Management Plan.doc

#### [Slide 32]
3. Collect Requirement

#### [Slide 33]
> Overview
• Requirements are a set of demands, necessitates,  needs,
constraints highlighted by the stakeholders
• Who collects requirements
– Project Manager, Business analyst, Project Team.
• Who provides requirements
– Sponsor, Business users, IT operations, other stakeholder
• Define and documenting stakeholder's needs and
requirements to meet the project objectives
• It provides the basis for defining & managing the project
scope including product scope.

#### [Slide 34]
> Overview
•
The most difficult
part of requirement
gathering is not the
act of recording what
the users wants, it is
the exploratory
development activity
or helping users to
figure out what they
want. (Story)

#### [Slide 35]
> Overview
• Requirements classification
– Business requirements
– Stakeholder requirements
– Solution requirements
– Transition requirements
– Project requirements
– Quality requirement

#### [Slide 36]
> Overview
• Solution requirements are further grouped into
Functional requirements
• Describe the behavior of the
product
Non-functional
requirement
• Describe the environmental
conditions or qualities required
for the product to be effective

#### [Slide 37]
> Overview
• Step by step in collect requirement
1. Conduct elicitation activities
2. Document elicitation results
3. Categorize requirements
4. Prioritize requirements
5. Specify and model requirements

#### [Slide 38]
> ITTO

#### [Slide 39]
> Process Flow

#### [Slide 40]
> Input

#### [Slide 41]
> Input
1. Project charter
–
It provides the project context to plan the scope and high-level
description of the product.
–
Provides project description
–
Provides product characteristics.
Refer to Template\2.2_Project Charter.doc

#### [Slide 42]
> Input
2.
Project management plan

Scope management plan
–
How scope will be defined, developed, monitored, controlled and verified
–
It provides clarify as to how project teams will determine which type of
requirements need to be collected for the project
–
Refer to “Plan scope management” process

Requirement management plan
–
The requirements management plan is a component of the project
management plan that describes how requirements will be analyzed,
documented, and managed
–
Refer to “Plan scope management” process for detail

Stakeholder engagement plan
–
Understand stakeholder communication requirements
–
Level of stakeholder engagement
–
Helps to ensure stakeholder participation

#### [Slide 43]
> Input
3.
Project documents
Assumption log
–
Identified assumptions about the product, project, environment,
stakeholders, and other factors that can influence requirements
Lesson learned register
–
Provide information on effective requirements collection techniques
Stakeholder register
–
Identify stakeholder who can provide information on requirements
–
Capture major stakeholder requirements
–
Capture key expectations.
Refer to Template\2.3_Stakeholder Register.doc

#### [Slide 44]
> Input
4.
Business document

Business case
– A documented economic feasibility study used to establish
validity of the benefits of a selected project
– Used
as a basis
for the authorization
of
further
project
management activities.
– It describes necessary information from a business standpoint to
determine whether project is worth investment.
– Written by
•
Project initiator
•
Sponsor
•
Stakeholder

#### [Slide 45]
> Input
4. Business document (cont.)
Business case (cont.)
–
It contains
•
Business background
•
Business Benefits
•
Assumption & Constraints
•
GAP analysis, Cost Benefit analysis
•
Expected Cost, ROI
–
Identify Business need
–
Establishes feasibility
–
Establishes business value & importance (Cost-benefit analysis)

#### [Slide 46]
> Input
4.
Business document (cont.)
Business case (cont.)
– Project selection approach
• Benefit measurement methods (Comparative approach)
Murder board (a panel of people who try to shoot down a new
project idea)
Peer review , Scoring models , & Economic models
• Constrained optimization methods (Mathematical approach)
• Linear programming , Integer programming: Allocating limited
resources in optimal way
• Dynamic programming, Multi-objective programming
• Programming - not referring to computer programing but it
means planning

#### [Slide 47]
> Input
4. Business document (cont.)
Business case (cont.)
– Project selection approach (cont.)
• Economic models
– Present Value; Net Present Value
– Internal rate of return
» Project has the higher the IRR number, the better
– Payback period
» The length of time it takes for the org to recover investment
» Project with the shorter payback period is the best choice
– Cost-benefit analysis
» Project with the higher benefit cost ratio is the best choice

#### [Slide 48]
> Input
4. Business document (cont.)
Business case (cont.)
– The business case is created as a result of one or more of the
following:
• Market demand
• Organizational need
• Customer request
• Technological advance
• Legal requirement
• Ecological impacts
• Social need

#### [Slide 49]
> Input
5. Agreements
–
Any document or communication that defines the initial
intentions of a project
–
Agreement forms
•
Contract
•
Memorandum of Understanding (MOU’s)
•
Service Level Agreements (SLA)
•
Letter of agreements
•
Letter of intents
•
Verbal Agreement
•
Email or other written agreements

#### [Slide 50]
> Input
6. Enterprise Environment Factors
–
Organization’s culture
–
Infrastructure
–
Personnel administration
–
Marketplace conditions
7. Organizational Process Assets
–
Policies and procedures
–
Historical information and lessons learned repository with
information from previous projects

#### [Slide 51]
> Tool & Technique

#### [Slide 52]
> Tool & Technique
1. Expert judgement
– Expertise from individuals or groups
• Business analysis
• Requirements elicitation
• Requirements analysis
• Requirements documentation
• Project requirements in previous similar projects
• Diagramming techniques
• Facilitation
• Conflict management.

#### [Slide 53]
> Tool & Technique
2. Data gathering
Interviews
– An interview is a formal or
informal approach to elicit
information from
stakeholders by talking to
them directly
• Spontaneous questions
• Obtain confidential
information

#### [Slide 54]
> Tool & Technique
2.
Data gathering
Focus groups
–
Bring together prequalified stakeholders & SME to understand
their expectations & attitudes.
–
Trained moderator develop a discussion by asking predefined
questions.
–
Discussion is focused around a topic.
–
Pros
•
Has fix agenda
•
More structured
–
Cons
•
Trained moderator required
•
Less control

#### [Slide 55]
> Tool & Technique
2. Data gathering
Brainstorming
• To
generate
and
collect
Multiple
ideas
related
to
project
and
product
requirements
• Brainstorming stages
Problem
Identification
Idea
Generation
Idea Selection
(decision
making)
Implementat
ion

#### [Slide 56]
> Tool & Technique
2. Data gathering
Questionnaires and surveys
–
These are written set of
questions designed to quickly
accumulate information from
large number of respondents
–
Most
appropriate
with
varied
audiences
–
Used when Quick turnaround is
needed
–
Used
when
respondents
are
geographically dispersed
–
Statistical analysis is appropriate

#### [Slide 57]
> Tool & Technique
2. Data gathering

Benchmarking
–
Comparing actual or planned practices, such as processes &
operations, to those of comparable organizations
–
Used
•
Identify best practices
•
Generate ideas for improvement
•
Basis for measuring performance
–
The organizations compared during benchmarking can be
internal or external

#### [Slide 58]
> Tool & Technique
3. Data analysis
Document analysis
–
Elicit requirements by analyzing existing documentation
–
Identifying information relevant to requirements

#### [Slide 59]
> Tool & Technique
4. Decision making
– Multi-criteria decision analysis
• Utilizes a decision MATRIX to provide a systematic analytical approach
for establishing criteria, such as risk levels, uncertainty, to evaluate &
rank ideas
• It is most applicable to solving problems that are characterized as a
choice among alternatives.
Dividing the decision into
smaller
Analyzing each part
Integrating the parts to
produce a solution

#### [Slide 60]
> Tool & Technique
4. Decision making (cont.)
– Multi-criteria decision analysis

#### [Slide 61]
> Tool & Technique
4. Decision making (cont.)
–
Voting
•
Unanimity: EVERYONE agrees on a single course of action.
(Delphi technique)
•
Majority: Agree more than 50 % of the members of the group
•
Plurality: LARGEST block in a group decides, even if a majority
is not achieved
•
Dictatorship: ONE individual makes the decision for the group
–
Autocratic decision making: one individual takes responsibility
for making the decision for the group

#### [Slide 62]
> Tool & Technique
5. Data presentation
– Techniques that are used to generate ideas within a group of
stakeholders.
– Several group activities can be organized to identify product &
project requirements.
• Brainstorming
• Affinity diagrams (KJ method)
• Nominal group techniques
• Idea/mind mapping
• Multi-criteria decision

#### [Slide 63]
> Tool & Technique
5. Data presentation(cont.)
– Affinitive diagram (KJ method)
• Allows
large numbers
of
ideas to be CLASSIFIED into
groups
for
review
and
analysis
• Step by step to implement
Identify
problem
List Idea /
issues
Create
affinities
Identify
groups
Analyze
results
• USE IT: Going Through Large Volumes of Data. Stimulate Idea Generation & new
Patterns of Thinking
• AVOID IT: When the data sets available are small in number (less than 15)

#### [Slide 64]
> Tool & Technique
6. Interpersonal & Team Skills
Nominal group techniques
• Nominal group techniques: Enhances brainstorming with a
VOTING process used to rank most useful ideas for further
brainstorming or for prioritization
• Use it
– When some group members are much more vocal than
others.
– When some group members think better in silence.
– When the group does not easily generate quantities of ideas.
– When all or some group members are new to the team.
– When the issue is controversial or there is heated conflict

#### [Slide 65]
> Tool & Technique
6. Interpersonal & Team Skills (cont.)
Nominal group techniques (cont.)

#### [Slide 66]
> Tool & Technique
6. Interpersonal & Team Skills (cont.)

Observations (job shadowing)
–
Provides a direct way of viewing individuals
in their environment performing their jobs
& carrying out processes
–
Generally Observer see what he expects to
see
–
Hawthorne Effect: Short term improvement
in observing worker
–
Helpful for dealing with processes, when
people that use product have difficulty or
are reluctant to articulate their
requirements.

#### [Slide 67]
> Tool & Technique
6.
Interpersonal & Team
Skills (cont.)
Facilitated workshop
– Joint Application
Design/Development (JAD)
•
Software development
industry
•
Bring SME & development
team together to define
the product requirements
– Quality function deployment
(QFD)
– User story

#### [Slide 68]
> Tool & Technique
7. Context diagrams
–
Visually depict the product scope by showing a business system
(process, computer system), & how people & other systems
interact with it.
–
Show inputs/output to business system
•
Actor(s) providing input
•
Outputs from business system
•
& actor(s) receiving output
–
No technical knowledge is required to understand
–
Can benefit a wide audience

#### [Slide 69]
> Tool & Technique
8. Prototypes
–
A working model of the expected product. Early feedback on
requirements. Tangible, it allows real experiment

#### [Slide 70]
> Output

#### [Slide 71]
> Output
1. Requirements documentation
–
It describes how individual requirements meet the business need for
the project
–
Components of requirements documentation can include, but, are not
limited to:
•
Business requirements
•
Stakeholder requirements
•
Solution requirements
•
Project requirements
•
Transition requirements
•
Quality requirements
•
And Requirements assumptions, dependencies, and constraints

#### [Slide 72]
> Output
2. Requirements traceability matrix (RTM)
–
RTM is a grid that links product requirements to
deliverables that satisfy them.
–
Ensure each requirement adds business value by linking it
to business objectives.
–
Track requirements throughout project life cycle
–
Provides a structure for managing changes to the product
scope
Refer to Template\3.4_Requirement Tracebility Matrix.doc

#### [Slide 73]
> Output
2. Requirements traceability matrix (cont.)
– Tracing includes, but is not limited to, tracing requirements for
the following
• Business needs, opportunities,
goals, and objectives
• Project objectives
• Project scope/WBS deliverables
• Product design
• Product development
• Test strategy and test scenarios
• High-level requirement to more detailed requirements

#### [Slide 74]
Napoleon Hill
“What the mind can
conceive it can
achieve”

#### [Slide 75]
4. Define Scope

#### [Slide 76]
> Overview
• Process of developing a detailed description of the project
and product
• Describes project, service or result boundaries by defining
which of requirements collected will be included &
excluded

#### [Slide 77]
> Overview
Provide detailed understanding of
requirements to be delivered as
part of project
Provide description of Product,
Service or results
Define Requirements - Inclusion &
Exclusion
Develop final project scope
statement

#### [Slide 78]
> ITTO

#### [Slide 79]
> Process Flow

#### [Slide 80]
> Input

#### [Slide 81]
> Input
1. Project charter
– Formally authorizes a project & provide PM with authority to apply
org. resources to project activities
– It contains
• Project Purpose or Justification
• Measurable objectives & success criteria
• High level requirements,
• High level project description
• High level risks, Stakeholder list
• Project approval requirements
• Refer to Template\2.2_Project Charter.doc

#### [Slide 82]
> Input
2. Project management plan
Scope management plan
–
It defines boundaries &
framework to define the
project scope
–
Define how control requests
for changes will be
processed
Define scope
New/Change
Requirement
Raise change
request
Perform
integrated
change
control
Elaborate
scope

#### [Slide 83]
> Input
3.
Project documents
Assumption log
– Assumptions and constraints
Requirement documents
– This documentation will be used to select the requirements that
will be included in the project
– It describes how individual requirements meet the business need
for the project
– Refer to Template\3.2_Requirements Documentation.doc
Risk register
– Contain response strategies that may affect project scope

#### [Slide 84]
> Input
4. Enterprise Environment Factors
– Organization’s culture
– Infrastructure
– Personnel administration
– Marketplace
5. Organizational  Process Assets
–
Policies, procedure & templates
–
Project files from previous projects
–
Lesson learned

#### [Slide 85]
> Tool & Technique

#### [Slide 86]
> Tool & Technique
1. Expert judgment
–
It is often used to analyze the information used to develop
the project scope statement
–
Examples
•
Subject master experts
•
Consultants & Contractors
•
Stakeholders, including customers or sponsors
•
Etc.

#### [Slide 87]
> Tool & Technique
2. Data analysis
Alternatives analysis
– Evaluate ways to meet the requirements and the objectives
identified in the charter

#### [Slide 88]
> Tool & Technique
3. Decision making
– Multi-criteria decision analysis
• Utilizes a decision MATRIX to provide a systematic analytical approach
for establishing criteria, such as risk levels, uncertainty, to evaluate &
rank ideas
• It is most applicable to solving problems that are characterized as a
choice among alternatives.
Dividing the decision into
smaller
Analyzing each part
Integrating the parts to
produce a solution

#### [Slide 89]
> Tool & Technique
4. Interpersonal & Team Skills:
Facilitation
–
Objective is to develop a consensus for defining scope
–
Cross functional team members are involved, can quickly defining
cross functional requirements

#### [Slide 90]
> Tool & Technique
5. Product analysis
– Product analysis can be an effective tool evaluate product.
Especially, when product is output of the project
– Improve the project teams understanding of the Product
– Translating
high-level
product
descriptions
into
tangible
deliverables
– Examples
• Product breakdown
System analysis
• Requirement analysis
System engineering
• Value engineering
Value analysis

#### [Slide 91]
> Output

#### [Slide 92]
> Output
1. Project scope statement
– It is the description of the project scope major deliverables,
assumptions & constraints

#### [Slide 93]
> Output
2. Project document updates
–
Project documents updates are required due to change in
scope
–
Project documents
that
may
be updated
include
•
Stakeholder register
•
Requirement documents
•
Requirement traceability matrix
•
Assumption log

#### [Slide 94]
5. Create Work Breakdown Structure

#### [Slide 95]
> Overview
• Subdividing project
deliverables &
project work into
smaller, more
manageable
components

#### [Slide 96]
> Overview
• Work break down structure
– Subdivide project’s deliverables & scope
– Its hierarchical
– Helps to accomplish project objectives
– Work package: lowest level of WBS
– 100% Rule:
• WBS contains 100% of the project scope no additional
tasks are added
• It contains all project deliverables
• If something is not in WBS then it is not a part of the
project

#### [Slide 97]
> Overview
• How WBS is created & used?
Define project scope
Decompose scope
Create work packages
Assign to project team
members

#### [Slide 98]
> Overview
• Control account
– Management control point where scope, budget, actual cost,
& schedule are integrated & compared to earned value
Work package
Planning package
Control account
Project
Project
Control
account 1
Planning
Package 1
Work
package 1
Planning
package 2
Control
account 2
Planning
Package 3
Work
package 2

#### [Slide 99]
> Overview
• Planning packages
– A work breakdown structure component below the control
account with known work content but without detailed
schedule activities
Work
package
Planning
package
Control
account
Project
Project
Control
account 1
Planning
Package 1
Work
package 1
Planning
package 2
Control
account 2
Planning
Package 3
Work
package 2
– Control accounts are placed
at selected management
points in the WBS
– Each control account may
include one or more planning
& work packages
– Each of the work packages
should be associated with
only one control account

#### [Slide 100]
> Overview
• Work packages
– The work defined at the lowest level of the work breakdown
structure for which cost and duration can be estimated and
managed
Work
package
Planning
package
Control
account
Project
Project
Control
account 1
Planning
Package 1
Work
package 1
Planning
package 2
Control
account 2
Planning
Package 3
Work
package 2

#### [Slide 101]
> Overview
• WBS Dictionary
– Provides detailed deliverables, activity, & scheduling
information about each component in the WBS
– WBS Dictionary
• Code of account identifier
• Description of the work
• Responsibilities
- Milestones
• Resources
- Cost
– Refer to Template\3.8_WBS Dictionary.doc

#### [Slide 102]
> ITTO

#### [Slide 103]
> Process Flow

#### [Slide 104]
> Input

#### [Slide 105]
> Input
1.
Project management plan
Scope management plan
–
It specifies how to create the WBS from the detailed project scope
statement and how the WBS will be maintained and approved
2.
Project documents
Project scope statement
–
It describes the work that will be performed and the work that is
excluded.
–
It also describes the specific internal or external restrictions or
limitations that may affect the execution of the project
Requirements documentation
– It describes how individual requirements meet the business need
for the project
– Refer to the previous process

#### [Slide 106]
> Input
3. Enterprise environmental factors
–
Industry specific WBS standards
4. Organizational process assets
–
Policies, procedure & templates
–
Project files from previous projects
–
Lesson learned

#### [Slide 107]
> Tool & Technique

#### [Slide 108]
> Tool & Technique
1. Expert Judgment
2. Decomposition
–
Dividing and subdividing project scope & project
deliverables in to smaller & more manageable parts
–
If work is decomposed to greater level of details, the ability
to plan, manage & control work is enhanced
–
Excessive decomposition lead to non-productive
management efforts, inefficient use of resources, decrease in
efficiency
–
May not be possible for a deliverable or subcomponent that
will be accomplished for into the future

#### [Slide 109]
> Tool & Technique
2. Decomposition (cont.)
–
100% rule: The total of the work at lowest levels should roll up to
the higher levels so that nothing is left out
–
WBS decomposed down through Work packages

#### [Slide 110]
> Tool & Technique
2. Decomposition (cont.)
–
WBS decomposed down through Phase

#### [Slide 111]
> Tool & Technique
2. Decomposition (cont.)
–
WBS decomposed by major deliverables

#### [Slide 112]
> Output

#### [Slide 113]
> Output
1. Scope baseline
–
Approved
version
of
a
scope statement, WBS &
its
associated
WBS
dictionary
–
This can be changed only
through
formal
change
control procedures
–
It is used as a basis for
comparison

#### [Slide 114]
> Output
1. Scope baseline
a)
Project scope statement
b)
Work breakdown structure (WBS)
• The WBS is a hierarchical decomposition
of the total scope of work to be carried
out by the project team to accomplish the
project objectives and create the required
deliverables
• The WBS is finalized by assigning each
work package to a control account and
establishing a unique identifier for that
work package from a code of accounts

#### [Slide 115]
> Output
1. Scope baseline (cont.)
•
WBS > Control Accounts
o Each item in WBS need to be estimated, resourced, budgeted and controlled.
If management need to measures performance (budget &  time), WBS shall
be linked to accounting system.
o Each element at each level of the WBS is generally assigned a unique
identifier
o Unique identifiers are normally taken from organization’s code of accounts to
track cost by category
o Normally control account is placed in WBS for this purpose
o Each control account may have more than one work package but one work
package shall only be linked to one control account
c)
WBS dictionary: refer to Template\3.8_WBS Dictionary.doc

#### [Slide 116]
> Output
2. Project document updates
–
Creation of WBS may update project documents
–
Any updates has to follow integrative change control
processes and updates related document

#### [Slide 117]
6. Validate Scope

#### [Slide 118]
> Overview
• The process of formalizing acceptance of the completed
project deliverables
• This process brings objectivity to the acceptance process
and increases the chance of final product, service, or
result acceptance by validating each deliverable
• This process is primarily concerned with acceptance of the
deliverables
• Control Quality is generally performed before Validate
Scope, although the two processes may be performed in
parallel

#### [Slide 119]
> ITTO

#### [Slide 120]
> Process Flow

#### [Slide 121]
> Input

#### [Slide 122]
> Input
1. Project management plan
Scope management plan
–
Specifies how to obtain formal acceptance of the completed
project deliverables + the scope baseline
Requirement management plan
–
Describes how the project requirements are validated
Scope baseline
–
Scope baseline is compared to actual results to determine if a
change, corrective action, or preventive action is necessary

#### [Slide 123]
> Input
2. Project documents
Lesson learned register
Quality reports
–
Quality assurance issues managed or escalated by the team
–
Recommendations for improvement
–
Summary of findings from the Control Quality process
Requirements documentation
–
List all the project, product, and other types of requirements for
the project and product, along with their acceptance criteria
Requirements traceability matrix
–
Links requirements to their origin and tracks them throughout the
project life cycle

#### [Slide 124]
> Input
3. Verified deliverables
–
Project deliverables that are completed and checked for the
correctness through the Control Quality process
4. Work performance data
– Including degree of compliance with requirements, number of
nonconformities,
severity
of
nonconformities,
or
number
of
validation cycles performed

#### [Slide 125]
> Input
Deliverable expected –
Planning phase
• Project management plan
• Scope plan
• Scope baseline
• Requirement documentation
• Requirements
• Acceptance criteria’s
• Req. Traceability matrix
Product service or result
delivered – Build phase
• Verified deliverables
• Control Quality
• Ready for approval
• Work performance data
• Non-conformance details

#### [Slide 126]
> Tool & Technique

#### [Slide 127]
> Tool & Technique
1. Inspection
–
Includes
activities
such
as
measuring,
examining,
&
validating to determine whether work & deliverables meet
acceptance criteria
–
Inspection are sometimes called reviews, product reviews,
audits and walkthroughs

#### [Slide 128]
> Tool & Technique
1. Inspection (cont.)
Deliverable expected vs Actual deliverable
Customer validation
Compare with requirements/specifications
(actuals with expected)
Identify & Document non conformance

#### [Slide 129]
> Tool & Technique
2. Decision making
Group decision-making techniques
–
Group discuss & reaches conclusion after scope validation
–
When the validation is performed by the project team and
other stakeholders

#### [Slide 130]
> Output

#### [Slide 131]
> Output
1. Accepted deliverables
–
Deliverables that MEET the acceptance criteria are formally signed
off and approved by the customer or sponsor
–
Formal documentation received from customer or sponsor
acknowledging formal acceptance of the deliverables
–
This is forwarded to the Close Project or Phase process
2. Work performance information
–
It includes information about project progress, such as which
deliverables that have started, finished or which have been
accepted

#### [Slide 132]
> Output
3. Change requests
–
The completed deliverables that have NOT been formally
accepted are documented, along with the reasons for non-
acceptance of those deliverables
–
These change requests have to follow Perform Integrated Change
Control process
4. Project document updates
–
Any document that defines the product or report status or
product completion

#### [Slide 133]
Napoleon Hill
“The way of success
is the way of
continuous pursuit
of knowledge”

#### [Slide 134]
4. Control Scope.

#### [Slide 135]
> Overview
• Monitoring the status of the project and product scope
and managing changes to the scope baseline
• It allows the scope baseline to be maintained throughout
the project
• Change is inevitable; therefore some type of change
control process is mandatory for every project
• Controlling project scope ensures all requested changes &
recommended corrective or preventive actions are
processed through the Perform Integrated Change Control
process

#### [Slide 136]
> Overview
• Control Scope is also used to manage the actual changes
when they occur and is integrated with other control
processes such as Perform Integrated change control,
Monitor & Control project work AVOID SCOPE SCREEP

#### [Slide 137]
> ITTO

#### [Slide 138]
> Process Flow

#### [Slide 139]
> Input

#### [Slide 140]
> Input
1. Project management plan
– Scope baseline, Scope management plan, change management
plan, configuration management plan and requirement
management plan

#### [Slide 141]
> Input
2. Project documents
Lesson learned register
Requirements documentation
–
Requirements
should
be
unambiguous,
traceable,
complete,
consistence and acceptable to all stakeholders
–
Refer to Template\3.2_Requirements Documentation.doc
Requirements traceability matrix
–
Help to detect the impact of any change or deviation from the
scope baseline on the project objectives
–
Refer to Template\3.4_Requirement Tracebility Matrix.doc

#### [Slide 142]
> Input
3. Work performance data
–
Number of change request received, number of request
accepted and number of deliverables produced
4. Organizational process assets
–
Existing formal or informal scope
–
Control related policies
–
Procedures, Guideline
–
Monitoring & reporting template

#### [Slide 143]
> Tool & Technique

#### [Slide 144]
> Tool & Technique
1.
Data analysis
Variance analysis
–
Determine cause & degree of
difference between baseline &
actual performance
–
Help deciding whether
corrective or preventive action
is required
Trend analysis
–
Examine project performance over time to determine if
performance is improving or deteriorating

#### [Slide 145]
> Output

#### [Slide 146]
> Output
1. Work performance information
–
How the project scope is performing compared to scope
baseline. How they impact schedule & cost, forecast future
scope performance
2. Change requests
– Can be result of analysis of scope performance. Change
requests can include preventive or corrective actions, defect
repairs, or enhancement requests.
3. Project management plan updates
– Scope management plan
– Scope baseline and other baseline updates

#### [Slide 147]
> Output
4. Project document updates
–
Lesson learned register
–
Requirements document
–
Requirement traceability matrix

#### [Slide 148]
8. Other Concepts

#### [Slide 149]
> Key concepts
• Scope creep
– Scope creep may also be called creep of
scope or the uncontrolled expansion to
product or project scope without adjustments
to time, cost, and resources.
– Scope creep can occur for a number of
reasons, including:
• Poorly defined requirements
• Poor change control process
• Not managing scope baselines
• Lack of stakeholder engagement

#### [Slide 150]
> Key concepts
• Scope creep (cont.)
– How to 5 Steps to Preventing Scope
Creep
• Understand the Outcome
• Be Critical of Your Client’s Ideas
• Clearly Define the Scope of Works
• Price Right
• Get It in Writing

#### [Slide 151]
> Key concepts
• Gold Plating
– Gold plating means intentionally adding extra features or functions
to the products which were not included in the scope statement
– Usually gold plating is performed by either the project team or the
project manager with no additional cost to the client
– Following are a few causes of gold plating:
• Team member may add extra functions to prove his abilities to
the project manager.
• Project manager may add extra functions to earn credit from the
client or the top management.
• Sometimes it is performed to divert the attention of the client
from the defects in the product

#### [Slide 152]
> Key concepts
• Gold Plating (cont.)
– It sounds good to everyone, it is bad for the project team and the
project manager in the long run
– How to Avoid Gold Plating
• You should never allow team member to add any extra function
or features to the product without approval.
• As a project manager you should also avoid it.
• You must establish proper communication lines within the project
team.

#### [Slide 153]
Process Interaction

#### [Slide 154]
Summary
•
Scope management process
•
Scope baseline
•
Project scope statement
•
WBS – WBS dictionary
•
Requirement traceability matrix
•
Work package, Product scope
•
Product analysis
•
Verified deliverable
•
Brainstorming
•
Nominal group technique
•
Delphi technique
•
Group decision making
•
Requirement categories
•
Context diagram
•
Prototype
•
Observation
•
Gold Platting & Scope creep

#### [Slide 155]
Next Objectives
•
Schedule management process
•
Schedule baseline
•
Schedule compression
– Crashing
– Fast tracking
•
Network diagram
•
Dependencies
•
Precedence diagramming
method (PDM)
•
Critical path
• Three-point estimating
• Monte Carlo analysis
• Bar charts
• Milestone charts
• Schedule model
• Resource optimization
• Critical path method
• Rolling wave planning
And more.

#### [Slide 156]
Thank you

#### [Slide 157]
Relaxing …

---

## PM3_06 – Chương 06: Project Schedule Management (Quản lý Lịch trình / Tiến độ)
*Nguồn file gốc: `PM3_06_Project Schedule Management_v1.0-5.pdf` (169 slides)*

#### [Slide 1]
Project Schedule
Management

#### [Slide 3]
Objectives
•
Schedule management process
•
Schedule baseline
•
Schedule compression
– Crashing
– Fast tracking
•
Network diagram
•
Precedence diagramming
method (PDM)
•
Critical path
•
Float (Slack)
• Three-point estimating
• Monte Carlo analysis
• Delphi technique
• Bar charts
• Milestone charts
• Schedule model
• Schedule management plan
• Resource optimization
 Next slide

#### [Slide 4]
Objectives
• Critical path method
• Leads and Lags
• Resource breakdown
structure (RBS)
• Reserve analysis
• Padding
• Analogous estimating
• Parametric estimating
• Heuristics
• Resource requirements
• Activity attributes
• Re-estimating
• Rolling wave planning
• GERT

#### [Slide 5]
Content
1. Project Schedule Management
2. Plan Schedule Management
3. Define activities
4. Sequence activities
5. Estimate activity durations
6. Develop schedule
7. Control schedule

#### [Slide 6]
1. Project Schedule
Management

#### [Slide 7]
> Key concepts
• Project scheduling provides a detailed plan that represents how
and when the project will deliver the products, services, and
results defined in the project scope.
• Project scheduling serves as a tool for communication, managing
stakeholders’expectations, and as a basis for performance
reporting.
• The detailed project schedule should remain flexible throughout
the project to adjust for knowledge gained, increased
understanding of the risk, and value-added activities.

#### [Slide 8]
> Key concepts

#### [Slide 9]
> Overview
• Provide scheduling framework
• Develop a schedule
• Finalize deliverable delivery dates
• Prepare base for budgeting
• Control project schedule

#### [Slide 10]
> Trends & Emerging Practices
• Iterative scheduling with a backlog - rolling wave planning based
on adaptive life cycles.
– The requirements are documented in user stories that are then
prioritized and refined just prior to construction
– The product features are developed using time-boxed periods of
work
• On-demand scheduling
– Do not rely on a schedule that was developed previously for the
development of the product or product increments
– Pull work from a backlog or intermediate queue of work to be done
immediately as resources become available.

#### [Slide 11]
> Tailoring of Schedule Management
• What is the most appropriate life cycle approach that allows for a detailed schedule?
Life cycle approach
• What are the factors influencing durations, such as the correlation between resource availability and
productivity?
Resource availability
• How will the presence of project complexity, technological uncertainty, product novelty, pace or progress
tracking, impact the desired level of control?
Project dimensions
• Is technology used to develop, record, transmit, receive, and store project schedule model information and is
it readily accessible?
Technology support

#### [Slide 12]
> Considerations for Agile/Adaptive Environment
• Adaptive approaches use iterative scheduling and on-demand,
pull-based scheduling.
• To address the full delivery life cycle for larger, enterprise-wide
systems, a range of techniques utilizing a predictive approach,
adaptive approach, or a hybrid of both, may need to be adopted.
• To be successful in using adaptive approaches, project manager
will need to be familiar with the tools and techniques to
understand how to apply them effectively.

#### [Slide 13]
> Processes
6.1 Plan Schedule
Management
6.2. Define activities
6.3. Sequence
activities
6.4 Estimate activity
durations
6.5 Develop schedule
6.6 Control schedule

#### [Slide 14]
> Processes
Initiating
Planning
Executing
Monitoring &
Controlling
Closing
6.1. Plan Schedule
Management
6.2. Define activities
6.3. Sequence activities
6.4. Estimate activity
durations
6.5. Develop Schedule
6.6. Control
Schedule

#### [Slide 15]
2. Plan Schedule Management

#### [Slide 16]
> Overview
• The process of establishing policies, procedures, &
documentation for planning, developing, managing,
executing, & controlling the project schedule
• Provide guidance & direction on how the project schedule
will be managed

#### [Slide 17]
> ITTO

#### [Slide 18]
> Process Flow

#### [Slide 19]
> Input

#### [Slide 20]
> Input
1. Project charter
–
Summary Milestone Schedule
–
Project approval requirements
2. Project management plan
–
Scope management plan: describes how the scope will be
defined and developed
–
Development approach: help define the scheduling approach,
estimating techniques, scheduling tools, and techniques for
controlling schedule

#### [Slide 21]
> Input
3. Enterprise Environmental Factors
–
Org. culture & structure can all influence schedule
–
Resource availability & skills
–
Scheduling tool
–
Published commercial information – resource productivity
–
Organizational work authorization systems
4. Organizational Process Assets
–
Schedule Template, Historical information and scheduling related
lessons learned
–
Monitoring, reporting tools, schedule control tools
–
Related policies, procedures, guidelines such as Project closure
guideline, Change Control Procedures, Risk Control Procedures, …

#### [Slide 22]
> Tool & Technique

#### [Slide 23]
> Tool & Technique
1. Expert Judgment
2. Data analysis
Alternatives analysis
–
Choosing option for estimate, optimizing & controlling schedule
–
Scheduling Methodology
–
Scheduling techniques
•
Fast Tracking or Crashing
+ Lead & Lags
•
Rolling wave planning
–
Resource optimizing techniques
•
Resource Levelling
+ Resource Smoothing
–
Schedule performance review techniques
•
Earn Value Management

#### [Slide 24]
> Tool & Technique
3. Meetings
–
Project team may attend meetings
•
Project manager
•
Sponsor
•
Selected team members
•
Selected stakeholders
–
Any one with scope related responsibilities should attend
meetings
–
Project team should conduct or hold the meeting to develop
the schedule management plan

#### [Slide 25]
> Output

#### [Slide 26]
> Output
1. Schedule management plan
– It establishes criteria & activities for developing, monitoring
and controlling the project schedule.
• Project Schedule Model Development & maintenance
• Scheduling techniques
• Resource optimizing techniques
• Schedule control thresholds
• Rules of performance measurement
• Reporting formats
• Level of Accuracy
• Unit of measurement

#### [Slide 27]
> Output
1. Schedule management plan (cont.)
– Rules of performance measurement
• Earned value management (EVM) rules
• Physical measurement rules
– Ex: Schedule management plan may specify
• Rules for establishing percentage complete
• Rules for Control accounts
• Earned value measurement techniques (Baselines,
fixed-formula, % complete, etc.)

#### [Slide 28]
Steve Jobs

#### [Slide 29]
3. Define activities

#### [Slide 30]
> Overview
• Consider Project to laydown 50 KM water Pipeline in
difficult terrain
• It is huge task & will involve lot of planning & coordination
• How do we execute this ?
 Start identifying all activities of each work package in
WBS
 Also, think about the key milestones.

#### [Slide 31]
> Overview
• Identifying & documenting specific actions to be
performed to produce project deliverables
• It break down work packages into activities that provide a
basis for estimating, scheduling, executing, monitoring &
controlling project work

#### [Slide 32]
> ITTO

#### [Slide 33]
> Process Flow

#### [Slide 34]
> Input

#### [Slide 35]
> Input
1. Project management plan

Schedule management plan
–
The key input from SMP is the prescribed level of details
necessary to manage the work.
–
Guideline to define activities (e.g. max duration)
–
Organizational policies & procedure

Scope baseline
–
Project scope statement
–
WBS
–
WBS dictionary

#### [Slide 36]
> Input
2. Enterprise Environmental factors
–
Organizational culture & structure
–
published Commercial information
–
Project Management Information System (PMIS)
3. Organizational process assets
–
Lessons learned about activity list
–
Standardized processes
–
Templates with standard activity list
–
Activity planning & definition related policies, procedures &
guidelines

#### [Slide 37]
> Tool & Technique

#### [Slide 38]
> Tool & Technique
1. Expert judgment
–
Person experienced & skilled in developing detailed
•
Project scope statement
•
WBS
–
Who’s should define activities
•
Person responsible to execute them

#### [Slide 39]
> Tool & Technique
2. Decomposition
–
A technique used for
dividing & sub-diving the
project scope &
deliverables in smaller,
more manageable parts

#### [Slide 40]
> Tool & Technique
3. Rolling wave planning
–
An iterative planning technique in
which work to be accomplished in
near term is planned in details,
while work in future is planned at
a higher level.
–
It is a form of progressive
elaboration.
–
As more is known in near term,
work packages can be
decomposed further
4. Meeting

#### [Slide 41]
> Output

#### [Slide 42]
> Output
1. Activity List
–
A list of all activities that will be performed on project. Also,
unique id & description for each activity
–
Complete activity list helps in accurate estimation & project
schedule
–
Refer to Template\3.9_Activity List.doc

#### [Slide 43]
> Output
2. Activity attributes
–
During the initial stages of the project, they include
•
Activity identifier (ID)
+ WBS ID
•
Activity label or name
•
When completed they may include
•
Refer to Template\3.10_Activity Attributes.doc

#### [Slide 44]
> Output
3. Milestone list
–
A milestone is a significant point in project.
–
Used for setting schedule goals & monitoring progress
–
Maybe mandatory (contractual), or just guidance.
–
Zero duration & no resources

#### [Slide 45]
> Tool & Technique
4.
Change requests
–
Progressive elaboration of deliverables into activities may
reveal work that was not initially part of the project baselines.
5.
Project management plan updates
–
Schedule baseline
•
Changes to delivery dates or other significant schedule
milestones
–
Cost baseline
•
Changes to the cost baseline are incorporated in response
to approved changes in schedule activities

#### [Slide 46]
4. Sequence Activities

#### [Slide 47]
> Overview
• The process of identifying and documenting relationships
among the project activities
• It defines the logical sequence of work to obtain the greatest
efficiency, given all project constraints

#### [Slide 48]
> ITTO

#### [Slide 49]
> Process Flow

#### [Slide 50]
> Input

#### [Slide 51]
> Input
1. Project management plan

Schedule management plan
–
It identifies scheduling method & tools to be used for
the project, which will guide how the activities may be
sequenced.

Scope baseline
–
Project scope statement
–
WBS
–
WBS dictionary

#### [Slide 52]
> Input
2.
Project documents
Activity list
– All schedule activities required which are to be sequenced
– Dependencies & constraints can influence sequencing
Activity attributes
– It describes necessary sequence of events or defined
predecessor & successor activities
Milestone list
–
It will have schedule date for specific milestone, which may
influence the way activities are sequenced.
Assumption log

#### [Slide 53]
> Input
3. Enterprise environment factors
–
Govt. or Industry standards, PIMS, scheduling tool, Work
authorization system
4. Organizational process assets
–
Scheduling methodology, activity planning related policies,
procedures guidelines.

#### [Slide 54]
> Tool & Technique

#### [Slide 55]
> Tool & Technique
1. Precedence diagramming method (PDM)
–
It is a method of constructing a project schedule
network diagram that uses boxes(nodes), to represent
activities & connects them with arrows that show
dependencies
•
Activities are represented by boxes.
•
Arrows show relationships between activities
•
More popular than ADM method & used by PM
software
•
Better at showing different types of dependencies

#### [Slide 56]
> Tool & Technique
1. Precedence diagramming method (PDM)
–
It is a method of constructing a project schedule
network diagram that uses boxes(nodes), to represent
activities & connects them with arrows that show
dependencies
•
Activities are represented by boxes.
•
Arrows show relationships between activities
•
More popular than ADM method & used by PM
software
•
Better at showing different types of dependencies

#### [Slide 57]
> Tool & Technique
1. Precedence diagramming method (PDM)

#### [Slide 58]
> Tool & Technique
1. Precedence diagramming method (PDM)
–
Logical relationships
•
Finish to Start (A-FS->B): Task B can not start until
Task A finishes
•
Start to Start (A –SS->B): Task B can not start until
Task A starts
•
Finish to Finish (A-FF->B): Task B can not finish until
Task A finishes
•
Start to Finish (A-SF->B): Task B can not finish until
Task A starts

#### [Slide 59]
> Tool & Technique
2. Dependency determination & Integration
– Internal dependency
• Precedency relationship defined between two project
activities
• Done by internal team member. Inside project team control
– External dependency
• Relationships between project and non-project activities
• Activities are done by external people
• Outside project control

#### [Slide 60]
> Tool & Technique
2. Dependency determination & Integration
– Mandatory dependency
• Also known as Hard logic
• Legally or contractually required
• Inherent in the nature of work
– Discretionary dependency
• Could be more one way to define the sequence between 2
activities
• Based on best practices
• Defined by project team

#### [Slide 61]
> Tool & Technique
3. Leads and lags
– Lead: It is amount of time where successor activity can be
advanced with regard to predecessor activity.
– Lag: It is amount of time whereby a successor activity will be
delayed with regard to a predecessor activity.
•
Note: The project management team determines the dependencies that
may require lead or lag to accurately define the logical relationship

#### [Slide 62]
> Tool & Technique
3. Leads and lags

#### [Slide 63]
> Tool & Technique
4. Project management information system (PMIS)
– Scheduling software helps
• Plan, organize, and adjust the sequence of the
activities
• Insert the logical relationships, lead and lag values
• Differentiate the different types of dependencies

#### [Slide 64]
> Output

#### [Slide 65]
> Output
1. Project schedule network
diagrams
– It is a graphical
representation of logical
relationship between
activities
– Shows dependencies
among schedule activities

#### [Slide 66]
> Output
2. Project document updates
–
Activity lists
•
New activities identified during sequencing
–
Activity attributes
•
New attribute identified
•
Change in attributes of older activities
–
Milestone List
–
Risk register: Risk identify due to dependencies
–
Schedule management plan
•
Any change in scheduling process

#### [Slide 67]
5. Estimate activity durations

#### [Slide 68]
> Overview
• Estimating number of work periods needed to complete
each activity with estimated resources
– Estimating
– Work periods per activity
– With estimated resources
• It is a major input to Develop Schedule process

#### [Slide 69]
> Overview
• Efforts
– Labor units required to complete activity; Expressed in Hours, Days or
Weeks
• Duration (Work days or work weeks)
– Total time (work periods) to complete the activities based on the
resources availability; Does not include holidays & waiting periods
• Elapsed time
– Calendar time required to complete activities based on resource
availability & including holidays
• Example: Painting a house
– Effort: 20 days; Duration: 10 days with 2 resources; Elapsed time: 15
days (includes 2 weekends & 1 day holiday by resources)

#### [Slide 70]
> ITTO

#### [Slide 71]
> Process Flow

#### [Slide 72]
> Input

#### [Slide 73]
> Input
1.
Project management plan
2.
Project documents
Activity list
–
List of all activities under each work package
Activity attributes
–
Additional details of activities and provides the PRIMARY DATA
INPUT, which are useful for estimation
Resource requirements
–
The types and quantities of resources required for each activity in a
work package; Aggregated to determine resource estimation for
each work package
Resource calendars

#### [Slide 74]
> Input
2. Project documents (cont.)
Risk register
–
Concerns with results or Risk analysis & response planning
–
Refer to Template\3.29_Risk Register.doc
Resource breakdown structure
–
Hierarchical representation of resources by category or type
–
Used for searching resources
Assumption log
Lesson learned register
Project team assignments

#### [Slide 75]
> Input
3. EEF
–
Duration estimating databases & other reference data
–
Productivity metrics
–
Published commercial information
–
Location of team members
4. OPA
–
Historical duration information
–
Project calendars
–
Scheduling methodology
–
Lessons learned

#### [Slide 76]
> Tool & Technique

#### [Slide 77]
> Tool & Technique
1. Expert judgment
–
All estimations should be done by Experts.
–
Expert can be internal or external.
–
Complex project need many experts.
–
Uses experience of similar projects or instinct.
–
Experts are
•
SME
•
Technical Lead
•
Solution Architect
•
Quality expert

#### [Slide 78]
> Tool & Technique
2. Analogous estimating
–
Estimate duration of activity using historical data from a
similar activity or a project
–
Uses historical information, expert judgment
–
Think “analogy” – something similar
–
Relatively quick, low cost but less accurate
–
It is gross value estimation approach
–
Parameters used:
•
Duration; Budget; Size; Weight; Complexity

#### [Slide 79]
> Tool & Technique
2. Analogous estimating (cont.)
–
Used when:
•
Limited information is available
•
Similar project information available
•
Experienced estimator

#### [Slide 80]
> Tool & Technique
3. Parametric estimating
–
Algorithm is used to calculate duration based on
Historical data & project parameters
–
Uses statistical relationship between historical data &
other variables
–
Can be highly accurate based on:
•
Accurate historical data.
•
Sophistication & scalability of model.
•
Quantifiable parameters

#### [Slide 81]
> Tool & Technique
4. Three point estimating
–
Estimate duration by applying an average of optimistic, pessimistic
& most likely estimates when there is uncertainty in estimates
–
This is also called as PERT techniques (Program Evaluation and
Review Technique). PERT formulas are as below
–
Triangular Distribution = (O + M + P) / 3
–
Beta Distribution (Weighted average) = (O + 4M + P) / 6

#### [Slide 82]
> Tool & Technique
4. Three point estimating (cont.)
–
Standard deviation represents the distance a given point is
from the mean. It is also called sigma, or s.
–
SD = (P – O)/6
–
This is really
an approximation
of standard deviation.
SD calculation/formula
in Quality theories like
Six Sigma is different

#### [Slide 83]
> Tool & Technique
4. Three point estimating (cont.)
–
Variance Formula is used if you trying to get the estimate for the
whole project
–
Activity variance (AV) = SD * SD
–
Steps
•
Get the total of the estimates for all activities along the critical path
•
Take the variance for each activity
•
Sum them up across the whole project
•
Take the square root
–
AV is square root of sum of total activity variance
–
SD for project as a whole is sum of all AV’s

#### [Slide 84]
> Tool & Technique
5. Bottom-up estimating
–
Estimate project duration or cost by aggregating the
estimates of the lowerlevel components of the WBS
6. Data analysis
Reserve analysis
–
Contingency reserves (time reserves or buffers or
associated with the “known-unknowns) are used in
schedule to account schedule uncertainty
–
Management reserves are intended to address the
“unknown-unknowns” that can affect a project. It is not
included in the schedule baseline, but it is part of the
overall project duration requirements

#### [Slide 85]
> Tool & Technique
6.
Data analysis (cont.)
Reserve analysis (cont.)
–
PM has to use reserve to protect baseline & constantly reduce
or eliminate it. Quantitative analysis like Monte Carlo can be
used to identify reserves
–
Reserve can be @
•
Activity Level
Work package level
•
Can be fixed amount
Can be % of the estimates
Alternatives analysis
–
Compare various levels of resource capability or skills;
scheduling compression techniques; different tools (manual
versus automated); and make, rent, or buy decisions regarding
the resources.

#### [Slide 86]
> Tool & Technique
7.
Decision making
Group decision-making techniques
–
Assessment process with multiple alternatives with an expected
outcome in the form of future actions
–
Brainstorming: To generate and collect Multiple ideas related
to estimation
–
Delphi Techniques: Structured communication technique
developed as systematic, interactive forecasting method which
relies on a panel of experts
–
Nominal group techniques: Enhances brainstorming with a
VOTING process used to rank the most useful ideas for further
brainstorming or for prioritization

#### [Slide 87]
> Tool & Technique
8. Meetings
Agile approach
–
Hold on the first day of iteration
–
Participants: product owner, Scrum team, project manager
–
Breakdown user stories to low-level tasks, with estimates
in hours, and then validates that the estimates are
achievable based on team capacity over the duration
(iteration).

#### [Slide 88]
> Output

#### [Slide 89]
> Output
1.
Duration estimates
–
It is important to properly communicate estimates
–
Estimates should be given in range
–
State the confidence level
–
Refer to Template\3.15_Activity Duration Estimates.xls
2.
Basic of estimates
– Basis of the estimate (how it was developed)
– Assumptions & Constraints
– Range of possible estimates
– Confidence level of the final estimate
– Risks influencing estimate

#### [Slide 90]
> Output
3. Project document updates
– Include but are not limited to
•
Activity attributes
•
Assumptions log made in developing the activity duration
estimate, such as skill levels and availability as well as a
basis of estimates for durations
•
Lesson learned register

#### [Slide 91]
Bill Cosby
“In order to succeed,
your desire for success
should be greater than
your fear of failure”

#### [Slide 92]
6. Develop Schedule

#### [Slide 93]
> Overview
• Enter
– Use existing Schedule model(template)
– Update with information from previous
processes (Activity, sequencing, resources,
Duration etc.)
• Optimize
– Developed Project schedule model
– Optimize schedule by Resource
leveling/smoothing, resource
crashing/Fast tracking etc.

#### [Slide 94]
> Overview
• Analyzing activity sequences, durations, resource
requirements & schedule constraints to create project
schedule model
• It generates schedule model with planned dates for
completing project activities

#### [Slide 95]
> ITTO

#### [Slide 96]
> Process Flow

#### [Slide 97]
> Input

#### [Slide 98]
> Input
1. Project management plan
Schedule management plan
– Scheduling method or How the schedule to be calculated
– Tool to be used & Schedule model etc.
Scope baseline
– Scope statement
– WBS
– WBS dictionary

#### [Slide 99]
> Input
2.
Project documents
Activity list
– List of all activities to be included in the schedule model
– Refer to Template\3.9_Activity List.doc
Activity Attributes
– Detailed activity information that will be helpful to develop
schedule
– Refer to Template\3.10_Activity Attributes.doc
Project schedule network diagrams
–
Graphically shows activity dependencies
–
Shows predecessors and successors

#### [Slide 100]
> Input
2.
Project documents (cont.)
Resource requirements
–
Resource type & quantity
Resource calendars
–
Holidays, resource vacations, resource availability
Duration estimates
–
Work periods required to complete each activity
Risk register
–
Schedule, estimation & resources related risks
Project team assignments
–
Resource allocations & commitment to specific activities

#### [Slide 101]
> Input
3.
Agreements
–
Vendors may have an input to the project schedule as they
develop the details of how they will perform the project
work to meet contractual commitments
4.
EEF
–
Communication channel details,
–
Scheduling tool
–
Standards
5.
OPA
–
Schedule methodology
–
Project Calendar

#### [Slide 102]
> Tool & Technique

#### [Slide 103]
> Tool & Technique
1. Schedule network
analysis
–
Technique of
identifying Early &
Late start dates, as
well as Early & Late
finish dates
–
Helps to develop &
optimize project
schedule model

#### [Slide 104]
> Tool & Technique
1. Schedule network analysis (cont.)
–
Develop project schedule network diagram
–
Path 1: ABCDH = 185 days
–
Path 2: ABEFH = 120 days
–
Path 3: ABGH = 100 days

#### [Slide 105]
> Tool & Technique
1. Schedule network analysis (cont.)
–
Various analytical techniques are used to perform
Schedule Network Analysis & optimize schedule
•
Critical path method
•
Critical chain method
•
What-if analysis
•
Resource optimization

#### [Slide 106]
> Tool & Technique
2. Critical path method
–
Critical path
•
Sequence of activities that represents longest path
through the project
•
Critical path is the shortest possible project duration

#### [Slide 107]
> Tool & Technique
2. Critical path method (cont.)
–
Method used to estimate minimum project duration
–
Determine amount of scheduling flexibility (Float) on the logical
network paths
–
Step by step
•
Calculates Early start, Early finish, Late start & Late finish dates.
•
Performing a forward & backward pass analysis through the
schedule network.
•
Does not consider resource limitations
–
Slack (Float): Defines how long non-critical activities can be
delayed without delaying

#### [Slide 108]
> Tool & Technique
2. Critical path method (cont.)
–
ES = EF of immediately
preceding activity + 1
–
LS: Latest activity can start
without delaying project
–
EF = (ES + Duration) – 1
–
LF = (LS + Duration) - 1

#### [Slide 109]
> Tool & Technique
2. Critical path method (cont.)
–
Calculate ES, EF, LS, LF using Forward & Backward pass:

#### [Slide 110]
> Tool & Technique
2. Critical path method (cont.)
–
Calculate ES, EF, LS, LF using Forward & Backward pass:

#### [Slide 111]
> Tool & Technique
2. Critical path method (cont.)
–
Lets calculate ES, EF, LS, LF for remaining activities:

#### [Slide 112]
> Tool & Technique
2. Critical path method (cont.)
–
Lets calculate ES, EF, LS, LF for remaining activities:

#### [Slide 113]
> Tool & Technique
2. Critical path method (cont.)
–
Lets calculate ES, EF, LS, LF for remaining activities:

#### [Slide 114]
> Tool & Technique
2. Critical path
method (cont.)
– Slack or float are
same
– Amount of time
activity can be
delayed Without
delaying
next
activity
– Total float TF =
LF – EF = LS – ES
– Free Float = Earliest (ES of next Activity - ES of
current Activity) - Duration of current activity

#### [Slide 115]
> Tool & Technique
2. Critical path
method (cont.)
– Activity B: FF = 5
– 1 – 4 = 0, this
activity can not
be delayed
– Activity D: FF =
14 – 5 – 3 = 6,
this activity can
be delayed
without delaying
subsequent
activity
 Hence, Float & Free float are not same

#### [Slide 116]
> Tool & Technique
2. Critical path method (cont.)
–
Difference between Total & Free float
Total float
• Total amount of time activity can
be delayed Without delaying
Project finish date
• TF= Late Start - Early Start
• TF= Late Finish - Early Finish
Free float
• Amount of time activity can be
delayed Without delaying next
activity
• FF = Earliest ES of next activity –
ES of current activity – Duration
of current activity

#### [Slide 117]
> Tool & Technique
3.
Resource optimization
–
How to allocate resources in a way to bring maximum output
–
Resource Levelling
•
Start and finish dates are adjusted based on resource
constraints
•
Goal is to balance demand for resources with the available
supply
–
Resource smoothing
•
Adjusts schedule activities
•
Ensure requirements for resources do not exceed certain
predefined resource limits
•
May not be able to optimize all resources

#### [Slide 118]
> Tool & Technique
3.
Resource optimization (cont.)
–
Resource Levelling
•
Notice Change in Duration (Critical path changed)
•
Timelines extended to adjust resource constraint
–
Resource smoothing
•
Critical path is not changed & completion date is same
•
Activities may be delayed within their free & total float

#### [Slide 119]
> Tool & Technique
4.
Data analysis
–
What-If Scenario Analysis
•
Evaluating scenarios to predict their effect on schedule
•
Achieved by performing Network analysis
•
Used to assess feasibility of project schedule under adverse
conditions
•
Used in contingency & response planning
•
Step by step
– Enter schedule in Scheduling tool
– Enter various scenarios
– Simulate-Scenario

#### [Slide 120]
> Tool & Technique
4.
Data analysis (cont.)
–
Simulation (Monte Carlo)
•
Monte Carlo is the most common simulation technique
•
It calculate multiple project durations with different sets of activity
assumptions
•
Uses probability distributions constructed from 3 Point estimates
to account for uncertainty

#### [Slide 121]
> Tool & Technique
5. Leads and lags
– Lead: It is amount of time where successor activity can be
advanced with regard to predecessor activity.
– Lag: It is amount of time whereby a successor activity will
be delayed with regard to a predecessor activity.

#### [Slide 122]
> Tool & Technique
5. Leads and lags (cont.)

#### [Slide 123]
> Tool & Technique
6. Schedule compression
–
Reduce schedule duration without reducing project
scope
–
Adhere to schedule constraints, imposed dates, or
other schedule objectives

#### [Slide 124]
> Tool & Technique
6. Schedule compression (cont.)
–
Crashing: Shorten schedule duration for least cost by
adding resources
–
Fast tracking: Activities done in sequence are performed in
parallel for at least some portion of their duration

#### [Slide 125]
> Tool & Technique
6. Schedule compression (cont.)
–
Difference between Crashing & Fast tracking
Crashing
• Adding resources
• Increases cost
• Works with activity on
critical path
Fast tracking
• May result in rework
• Increase Risk
• Assign activity with
negative float

#### [Slide 126]
> Tool & Technique
7. Project
management
information system (PMIS)
Scheduling tool
–
It
contain
schedule
model
&
expedite
scheduling process
–
It generate start and
finish dates based on
the inputs of activities,
resources,
activity
durations etc.

#### [Slide 127]
> Tool & Technique
8.
Agile release planning
–
High-level summary timeline of the release schedule (typically 3
to 6 months) based on the product roadmap and the product
vision for the product’s evolution
–
Determines the number of iterations or sprints in the release
–
Defines which feature will be available at the end of each
iteration

#### [Slide 128]
> Tool & Technique
8.
Agile release planning (cont.)

#### [Slide 129]
> Output

#### [Slide 130]
> Output
1. Schedule baseline
–
The approved version of a schedule model that can be
changed only through formal change control
procedures.
–
It is approved by stakeholders as the schedule baseline
–
Approved baseline dates are compared to the actual to
determine variance.
–
The schedule baseline is a component of the project
management plan

#### [Slide 131]
> Output
2. Project schedule
– Presents linked activities with planned dates, durations,
milestones, & resources in the form of Presentation
– It is not completed until resources are assigned
– Should be completed along with PM plan
– Schedule may be summary or in detail
– Presented in Graphical formats - Below three forms (bar
charts, milestone charts, schedule network diagram)

#### [Slide 132]
> Output
3. Schedule data
– Supporting data generated during preparation of the schedule
•
Milestones
+ Schedule activities
•
Activity attributes
•
Assumptions
+ Constraints
– Resource requirements by time period, often in the form of a
resource histogram
– Alternative schedules, such as best-case or worst-case, not
resource-leveled, or resource-leveled, with or without imposed
dates; and
– Scheduling of contingency reserves

#### [Slide 133]
> Output
4. Project calendars
–
A calendar that identifies working days and shifts that
are available for scheduled activities
–
Identify available work days
–
Marked holidays
–
Multiple Project calendars may be used
–
Get updated throughout the project
–
May identify need of maintaining resource calendars

#### [Slide 134]
> Output
5. Change requests
–
Modifications to the project scope or project schedule may
result in change requests to the scope baseline, and/or
other components of the project management plan
6. Project management plan updates
–
Update Schedule Management plan: If any change is
identify in project schedule management
–
Updated include but are not limited to
•
Schedule baseline
•
Schedule management plan

#### [Slide 135]
> Output
7.
Project document updates
–
Activity attributes
•
Update to include revised resource requirements
–
Assumption log: duration, resource utilization, sequencing…
–
Duration estimates
–
Lesson learned register: efficient & effective techniques. in developing
the schedule model
–
Resource requirements
•
Resource leveling can have a significant effect on preliminary
estimates for the types and quantities of resources required.
–
Risk register
•
Opportunities
•
Threats

#### [Slide 136]
7. Control Schedule

#### [Slide 137]
> Overview
• Determine: The current status of the project schedule
• Monitor: If the project schedule has changed
• Influence: The factors that create schedule changes
• Managing: The actual changes as they occur & minimize
Risks

#### [Slide 138]
> Overview
• Control Schedule is part of Perform Integrated Change
Control process
– Review, Manage &
approve changes
– Changes can be to
completed or planned
work

#### [Slide 139]
> Overview
• If any agile approach is utilized, control schedule is
concerned with below
– Determining current status of project schedule by comparing total
amount of work delivered & accepted against estimates of work
completed for elapsed time cycle
– Conducting retrospective reviews (scheduled reviews to record
lessons learned) for correcting processes and improving, if required
– Reprioritizing the remaining work plan (backlog)
– Determining the rate at which the deliverables are produced,
validated, and accepted (velocity) in given time per iteration
– Determining that the project schedule has changed
– Managing the actual changes as they occur

#### [Slide 140]
> Overview
• Monitoring the status of project activities to update project
progress & manage changes to schedule baseline to achieve
plan
• It provides the means to recognize the deviation from the
plan, & take corrective & preventive actions & thus minimize
the risk.

#### [Slide 141]
> ITTO

#### [Slide 142]
> Process Flow

#### [Slide 143]
> Input

#### [Slide 144]
> Input
1. Project management plan
– Schedule Management Plan
• How to manage Schedule
• How to control Schedule
– Schedule baselines
• Planned & actual dates
• Used for comparisons
– Scope baselines
– Performance measurement baselines

#### [Slide 145]
> Input
2.
Project documents
Project schedule
–
Presents linked activities with planned dates, durations, milestones, &
resources in the form of Presentation
–
Having most recent data is key to control the schedule
•
Latest version of the document
•
Latest activity details (start & completed activity dates)
Project calendars
–
Identify available work days
–
Marked holidays
–
Multiple Project calendars may be used
–
Get updated throughout the project
–
May identify need of maintaining resource calendars

#### [Slide 146]
> Input
2.
Project documents (cont.)
Schedule data
–
All information which are useful to control schedule
activities
–
It is constantly reviewed & updated
•
List of activities & attributes
•
Milestones
•
Assumptions
•
Constraints
Resource Calendars
Lesson learned register

#### [Slide 147]
> Input
3. Work performance data
–
The raw observations & measurements
identified during execution of activities
–
It is the raw data of the project’s status 
actual cost; actual duration
4. Organizational process assets
–
Schedule control related organizational
policies
–
Schedule control tools
–
Monitoring & reporting methods used
in organization

#### [Slide 148]
> Tool & Technique

#### [Slide 149]
> Tool & Technique
1. Data analysis
Performance reviews
–
It measure, compare, & analyze schedule performance
–
E.g., Actual start & finish dates, % complete & remaining
duration for work in progress
–
Determine any Deviation from the plan
–
Help take corrective & preventive action
–
Methods as
•
Trend Analysis
+ Earn value management
•
Critical chain method + Critical path method

#### [Slide 150]
> Tool & Technique
1. Data analysis (cont.)
Trend analysis
•
Examines project performance over time
•
Determine whether performance is improving or
deteriorating
•
Detect Trends in work performance data
•
Valuable for understanding current performance & for
comparison to future performance goals.

#### [Slide 151]
> Tool & Technique
1. Data analysis (cont.)
Earned value analysis
•
Schedule & Cost performance measurements
•
As per PMI this is best technique to measure project performance
•
Percentage complete method
–
Comparing planned activity dates against actual dates.
–
Identify variances between baseline & actuals
–
Difficult to estimate & may not provide actual picture
•
Schedule performance measurements (SV & SPI)
–
Schedule variance (SV)
–
Schedule performance index (SPI)
–
Assess the magnitude of variation to baseline

#### [Slide 152]
> Tool & Technique
1. Data analysis (cont.)
Interation burndown chart
•
Tracks the work that remains to be completed in the iteration backlog

#### [Slide 153]
> Tool & Technique
1. Data analysis (cont.)
Variance analysis
•
Looks at variances in planned versus actual start and finish dates,
planned versus actual durations, and variances in float.
What-if scenario analysis
•
Process of evaluating scenarios in order to predict their effect
•
This is achieved by performing Network analysis
•
Used to assess the feasibility of project schedule under adverse
conditions,
•
Also used in preparing contingency & response plans

#### [Slide 154]
> Tool & Technique
2.
Critical path Method
•
Comparing progress along critical path can help
determine schedule status.
•
The variance on critical path will have a direct impact
on the project end date

#### [Slide 155]
> Tool & Technique
3. Project management information system (PMIS)
–
Software used for project planning, scheduling, resource allocation,
change management , communication etc.
–
Also used for collaboration and communication
•
Project planning; Task management; Document sharing and
collaboration; Calendar and contact sharing; Risk and issue
management
Control costs and schedule
• Baseline comparison
• SV, SPI and CV, CPI
• Cash flow management
Monitor & Inform
• Schedule progress
• Missed milestones
• Changes to Critical path

#### [Slide 156]
> Tool & Technique
3. Project management information system (PMIS) (cont.)
Scheduling tool
–
It contain the schedule model and expedite the
scheduling process.
–
It generate start and finish dates based on the inputs of
activities, network diagrams, resources and activity
durations

#### [Slide 157]
> Tool & Technique
4. Resource optimization
–
It primarily focus on how to allocate resources in a way
to bring maximum output
–
Resource Levelling
•
Start and finish dates are adjusted based on resource constraints
•
Goal is to balance demand for resources with the available supply
–
Resource Smoothing
•
Adjusts activities of a schedule model
•
Ensure requirements for resources on project do not exceed
certain predefined resource limits

#### [Slide 158]
> Tool & Technique
5. Leads and Lags
–
Lead: It is amount of time where successor activity can be
advanced w.r.t. predecessor activity
–
Lag: It is amount of time whereby a successor activity will be
delayed w.r.t. a predecessor activity

#### [Slide 159]
> Tool & Technique
6. Schedule compression
–
Crashing
•
Shorten the schedule duration for the least incremental
cost by adding resources
–
Fast tracking
•
Activities or phases normally done in sequence are
performed in parallel for at least a portion of their
duration

#### [Slide 160]
> Output

#### [Slide 161]
> Output
1. Work performance information
– The calculated SV and SPI for the WBS components (Control
account, work package)
– Documented and communicated to stakeholders
2. Schedule forecasts
– Predictions of projects future conditions & events
– Projects execution data is constantly analyzed which results in
WPI.
– Forecasts are updated and reissued based on WPI

#### [Slide 162]
> Output
3. Change requests
– Modifications to the project
scope or project schedule
may result in change requests
• Schedule baseline
• Scope baseline
• Components of PMP

#### [Slide 163]
> Output
4. Project management plan updates
–
Schedule baseline
- Schedule management plan
–
Cost baseline                     - Performance measurement baseline
5. Project document updates
–
Assumption log
–
Basic of estimates
–
Lessons learned register
–
Project schedule
–
Resource calendars
–
Risk register
–
Schedule data

#### [Slide 164]
Process Interaction

#### [Slide 165]
Summary
•
Schedule management process
•
Schedule baseline
•
Schedule compression
– Crashing
– Fast tracking
•
Network diagram
•
Precedence diagramming
method (PDM)
•
Critical path
•
Float (Slack)
• Three-point estimating
• Monte Carlo analysis
• Delphi technique
• Bar charts
• Milestone charts
• Schedule model
• Schedule management plan
• Resource optimization
 Next slide

#### [Slide 166]
Summary
• Critical path method
• Leads and Lags
• Resource breakdown
structure (RBS)
• Reserve analysis
• Padding
• Analogous estimating
• Parametric estimating
• Heuristics
• Resource requirements
• Activity attributes
• Re-estimating
• Rolling wave planning
• GERT

#### [Slide 167]
Next Objectives
• Cost management process
• Earned value measurement
• Cost baseline
• Cost budget
• Performance measurement
baseline
• Estimating
• Rough order of magnitude
estimate
• Definitive estimate
• Budget estimate
• Reserve analysis
• Contingency reserves
• Management reserves
• Cost of Quality
• Control thresholds
• Return on investment (ROI)
 And More

#### [Slide 168]
Thank you

#### [Slide 169]
Relaxing …

---

## PM3_07 – Chương 07: Project Cost Management (Quản lý Chi phí Dự án)
*Nguồn file gốc: `PM3_07_Project Cost Management_v1.0-4.pdf` (145 slides)*

#### [Slide 1]
Project Cost
Management

#### [Slide 3]
Objectives
• Cost management process
• Earned value measurement
• Cost baseline
• Cost budget
• Performance measurement
baseline
• Estimating
• Rough order of magnitude
estimate
• Definitive estimate
• Budget estimate
• Reserve analysis
• Contingency reserves
• Management reserves
• Cost of Quality
• Control thresholds
• Return on investment (ROI)
• Discounted cash flow

#### [Slide 4]
Content
1. Project Cost Management
2. Plan Cost Management
3. Estimate Costs
4. Determine Budget
5. Control Costs

#### [Slide 5]
1. Project Cost
Management

#### [Slide 6]
> Overview
• It includes processes involved in estimating, budgeting, &
controlling costs so that project can be completed within
approved budget
• PM must make sure their projects are well defined, have
accurate time, cost estimates & have a realistic budget

#### [Slide 7]
> Overview
•
It is primarily concerned with the cost of the resources needed to
complete project activities.
•
PM should consider the effect of project decisions on the
subsequent recurring cost of using, maintaining & supporting
the product, service, or result of the project.
•
Different stakeholders measure project costs in different ways
and at different times.
•
In some special cases, Project Cost Management may address
additional processes & numerous general financial management
techniques.
– Return on investment (ROI)
– Discounted cast flow
– Investment payback analysis

#### [Slide 8]
> Overview
Direct costs
• Costs that can be directly
related to producing the
deliverable of the project
• E.g., Salaries, hardware &
software purchased for the
project
Indirect costs
• Costs that are not directly
related to deliverable of the
project, but are not directly
related to performing project
• E.g., Rent, Electricity, Internet
and office supplies

#### [Slide 9]
> Overview
• Variable costs
– Change with the amount of Production.
– E.g., cost of input material changes as per volume of
production
– If you want to increase the production volume, you will
need to increase input materials, resulting in increased
input cost

#### [Slide 10]
> Overview
• Fixed costs
– Do not change with production
– E.g., Rent, initial setup costs, monthly salary
– Initial factory setup cost & machines cost stays same,
irrespective of factory is fully used to its potential or not

#### [Slide 11]
> Overview
• Internal Rate of Return (IRR) [Discounted Cash flow]
– It is a project selection technique that takes a
comparative approach for project selection.
– Interest rate received for an investment consisting of
payments & income that occur at regular periods.
– Select Project with higher IRR

#### [Slide 12]
> Overview
• Project 1
– Invest in Call Center
– Investment of 5 million
– Return 10% per year
Result
– 10% of 5,000,000 =
500,000.
– 4 * 500,000 =
2,000,000
• Project 2
– Invest in Software firm
– Investment of 5 million
– Return 9% per year
Result
– 9% of 5,000,000 =
450,000.
– 4 * 450,000 =
1,800,000

#### [Slide 13]
> Overview
•
Project 1
– Invest in Call Center
– Investment of 5 million
– Return 5% first year
– Return 10% next 3 years
Result
– Y1: 5% of 5,000,000 = 250,000.
– Y2,3,4: 10% of * 5,000,000 =
500,000
– 250,000 + (500,000*3) =
1,750,000
• Project 2
– Invest in Software firm
– Investment of 5 million
– Return 9% for 4 year
Result
– 9% of 5,000,000 =
450,000.
– 4 * 450,000 =
1,800,000

#### [Slide 14]
> Overview
• Payback Period
– The time it takes to recover your investment in the
project before you start accumulating profit
– Less payback period is better

#### [Slide 15]
> Overview
Internal Rate of Return
• Interest rate received for an
investment consisting of
payments and income that
occur at regular periods
Payback Period
• The time it takes to recover
your investment in the
project before you start
accumulating profit

#### [Slide 16]
> Overview
• Sunk cost
– Money that has been spent in the past
– When deciding what projects to invest in or continue, you
should not include sunk costs
– Sunk costs should be forgotten
– E.g., Advertisement , Marketing study & Research

#### [Slide 17]
> Overview
• Opportunity cost
– The potential cost in choosing one project over another
– The cost of not chosen initiative/project
– Examples
• Project 1: Build resort Cost: $20 million
• Project 2: Build a hotel Cost: $22 million
 If you decide to build a resort  The opportunity
cost of not building hotel is $22 million

#### [Slide 18]
> Overview
Straight-Line
Depreciation
• It is the default method
used to gradually
reduce the carrying
amount of a fixed asset
over its useful life
Double Declining Balance
• The double declining balance
depreciation method is an accelerated
depreciation method that counts
twice as much of the asset’s book
value each year as an expense
compared to straight-line
depreciation.

#### [Slide 19]
> Overview
• Cash flow
– Refers to the movement of cash into or out of the project
– Can restrict/delay execution of the project

#### [Slide 20]
> Overview
Benefit Cost ratio (BCR)
It indicates how much benefit
(as %) you will get for each
unit of cost that you will
invest
BCR = Benefit / Cost
BCR < 1 is bad.
BCR &> 1 is good.
The project with the bigger
BCR is the better one
Also, called as profitability
index
Cost Benefit ratio -CBR
Compares costs to
benefits
CBR = Cost/Benefit
CBR &> 1 is bad
CBR < 1 is good
The project with the
smaller CBR is the better
one

#### [Slide 21]
> Overview
• Project selection: Select project with
– Higher: Internal Rate of Return (IRR)
– Higher: Benefit Cost Ratio (BCR)
– Lower: Pay back period (PBP)

#### [Slide 22]
> Trends & Emerging practices
Traditional EVM
• Schedule variance (SV)
Earned value – Planned value
• Schedule performance
index (SPI)
Earned value / Planned value
New EVM
• Schedule variance (SV)
Earned schedule – Actual time
• Schedule performance
index (SPI)
Earned schedule / Actual time
SV >= 0 : ahead schedule/on schedule
SV < 0   : behind schedule
SPI >= 1: ahead schedule/on schedule
SPI < 1   : behind schedule

#### [Slide 23]
> Tailoring of Cost Management
•Does the organization have a formal knowledge management and financial databases repository that a project manager is required
to use and is readily accessible?
Knowledge management
•Does the organization have existing formal or informal cost estimating and budgeting-related policies, procedures & guidelines?
Estimating & budgeting
•Does the organization use earned value management in managing projects?
Earned value management
•Does the organization use agile methodologies in managing projects?
•How does this impact cost estimating?
Use of agile approach
•Does the organization have formal or informal audit and governance policies, procedures & guidelines?
Governance

#### [Slide 24]
> Considerations for Agile/Adaptive environment
• Lightweight estimation methods can be used to generate
a fast, high-level forecast of project labor costs, which can
then be easily adjusted as changes arise.
• Detailed estimates are reserved for short-term planning
horizons in a just-in-time fashion.
• In cases of high-variability projects with strict budgets, the
scope & schedule are more often adjusted to stay within
cost constraints.

#### [Slide 25]
> Processes
7.1 Plan Cost
Management
7.2. Estimate Costs
7.3. Determine Budget
7.4. Control Cost

#### [Slide 26]
> Processes
Initiating
Planning
Executing
Monitoring &
Controlling
Closing
7.1. Plan Cost Management
7.2. Estimate Costs
7.3. Determine Budget
7.4. Control
Costs

#### [Slide 27]
George Herbert
“Good words are
worth much, and
cost little”

#### [Slide 28]
2. Plan Cost Management

#### [Slide 29]
> Overview
• How PM will plan and execute the Cost management
activities
– Cost planning is very critical
– Starts early in the project
– Involves Estimating, Budgeting & controlling
– Report cost (Cash flow) to concern stakeholders
• Establishes Policies, procedures & documentation for
planning, managing, expending & controlling project costs
• It provides guidance and direction on how the project costs
will be managed throughout the project

#### [Slide 30]
> ITTO

#### [Slide 31]
> Process Flow

#### [Slide 32]
> Input

#### [Slide 33]
> Input
1. Project charter
–
Provides the summary budget
–
Approval requirements that will influence the management of
the project costs
2. Project management plan
–
Schedule management plan
–
Risk management plan

#### [Slide 34]
> Input
3. Enterprise environment factors
–
Market conditions, Currency exchange rates.
–
Published commercial information (resource cost)
–
Project management information system.
–
Organizational culture and structure.
4. Organizational Process Assets
–
Existing cost policies, procedures, and guidelines (e.g.,
invoicing process)
–
Financial controls procedures.
–
Historical information and lessons learned (e.g., past cost
escalation issues)
–
Financial databases (E.g., internal resource rates)

#### [Slide 35]
> Tool & Technique

#### [Slide 36]
> Tool & Technique
1. Expert Judgment
–
It provides valuable insight on costing method
–
Apply experience & information from prior similar
projects
–
Examine & compare different approaches (Cost of
Quality, Cost benefit analysis etc.)
–
Suggest best approach

#### [Slide 37]
> Tool & Technique
2. Data analysis
Alternatives analysis
–
Planning may involve choosing strategic options to fund
•
Self-funding
- Funding with equity
- Funding
with debt
–
Analyze ways to finance resources:
•
Make
- Buy
- Rent
- Lease
–
Financial Techniques used for analysis
•
Payback period
Return on Investment (ROI)
•
Internal Rate of Return
Net Present Value (NPV)
–
PM may not be involved in financial decisions

#### [Slide 38]
> Tool & Technique
3. Meetings
–
Meetings will be used to discuss
how to manage cost
–
Project Manager, Sponsor,
selected project team members,
selected stakeholders, anyone
with responsibility for costs

#### [Slide 39]
> Output

#### [Slide 40]
> Output
1. Cost management plan
–
How the project costs will be planned, structured, and
controlled
•
Guidelines to establish Cost baseline
•
Cost change control procedures
•
Details about all three processes
•
Funding decisions
•
Guidelines for dealing with fluctuating cost
•
Roles & responsibilities for cost related activities

#### [Slide 41]
> Output
1. Cost management plan (cont.)
–
Unit of measure
•
Resources : Staff hours, days or lump sum cost
•
Road construction project: Kilometer or Miles
–
Level of precision
•
Degree to which cost estimate will be rounded
•
E.g., 100.49 => 100 or 99.85 => 100
–
Level of accuracy
•
Acceptable range (+ or - 10%)
•
Initial-Rough order of magnitude(-25% to 75%)
•
later - Definite estimate -5 to +10%

#### [Slide 42]
> Output
1. Cost management plan (cont.)
–
Organizational procedure link
•
WBS provide framework for cost management
•
Helps maintain consistency in estimations
•
Control Account - Code linked to accounting system
–
Control Thresholds
•
Agreed amount of variation to be allowed
•
1% Schedule variance to schedule baseline
–
Reporting Formats
•
Agreed reporting format to share cost reports, Cash-flow’s
etc.

#### [Slide 43]
> Output
1. Cost management plan (cont.)
–
Rules for Performance Measurement
•
Define points in WBS -> Measure Control Accounts
performance.
•
Established EVM techniques (Weighted milestones, fixed
formula, % complete)
•
Specify tracking methodologies (Calculating EAC)
•
Used in Performance based contracts.
–
Additional details
•
Details like how the project will be funded.
•
Description of strategic funding choices.
•
Procedure to manage currency fluctuation

#### [Slide 44]
> Output
1. Cost management plan (cont.)
–
Life cycling costing
•
Broader view of Project Cost Management
•
Consider effect of cost decisions on using,
maintaining & supporting the product, service or
result of the project
•
Life cycle costing together with value engineering can
improve decision making
•
Used to reduce cost and execution time

#### [Slide 45]
3. Estimate Costs

#### [Slide 46]
> Overview
• Scope is key for estimating cost
• Estimation can be done at activity or
work package level
• Estimate activity resource is linked to
cost estimation
• PM has to consider all types costs
– Resources (Human, Equipment,
Hardware, Software)
– Facilitates
– Direct & indirect cost

#### [Slide 47]
> Overview
• Cost estimates are predictions that is
based on the information available at
that time
• Cost trade-offs and risk should be
considered (Make or Buy decision)
• It should be reviewed & refined
during course of project to reflect
additional details as it become
available
• Assumptions should be continuously
tested

#### [Slide 48]
> Overview
• The process of developing an
APPROXIMATION of the monetary
resources needed to complete project
activities
• It determines the amount of cost
required to complete project work
• SCHEDULE MANAGEMENT  COST
MANAGEMENT

#### [Slide 49]
> Overview
• Communicating estimates & setting
expectations
– Do not communicate single
number estimate
– Give range of estimate mentioning
type & degree off confidence

#### [Slide 50]
> ITTO

#### [Slide 51]
> Process Flow

#### [Slide 52]
> Input

#### [Slide 53]
> Input
1. Project management plan
Cost management plan
–
Define how project costs will be planned, structured,
and controlled
–
Define how each Cost Management Process is executed
–
Specify preferred method or techniques to be used
–
Provides below key details

#### [Slide 54]
> Input
1.
Project management plan
Cost management plan
Quality management plan
Scope baseline
–
Scope Statement
•
Project Scope (Inclusion & exclusions)
•
Assumptions and constraints
–
WBS
•
Activity groups in to deliverables or work packages
•
WBS provide framework for cost management
–
WBS Dictionary
•
Control account; Deliverable details; Resources

#### [Slide 55]
> Input
2. Project documents
Project schedule
– Cost estimation is linked to the estimate activity
resources process
– You can get resources assigned to activities along with
it’s quantity & duration from project schedule
– Cost is always time bound, hence its important to know
when these activities are scheduled

#### [Slide 56]
> Input
2.
Project document (cont.)
Risk register
– Examine cost & schedule related risks
– Reserve should be planned to mitigate & inspect Risks
– Potential benefits from the positive risk should be considered
Lesson learned register
Resource requirements

#### [Slide 57]
> Input
3.
EEF
– Internal EEF
•
Internal Human resource rates; HR policies - Terms &
conditions; Organizational culture & structure.
– External EEF
•
Market condition; Published Commercial information
databases (Rates, inflation); Exchange rates
4.
OPA
– Existing cost policies, procedures, and guidelines (e.g., invoicing
process)
– Financial controls procedures.
– Historical information and lessons learned (e.g., past cost escalation
issues)
– Financial databases (Old project finance details)

#### [Slide 58]
> Tool & Technique

#### [Slide 59]
> Tool & Technique
1.
Expert Judgment
2.
Analogous estimating
–
Estimate cost of the activity using historical data from a similar
activity or a project
•
Think “Analogy”: Something similar
•
Uses values: Cost, budget/measures (size, weight) &
complexity
•
Relies on: Actual cost of previous, similar projects
•
Used when: Limited amount of information available
•
Uses historical information: For expert judgment
•
Everything is less: Less costly, less time consuming, less
accurate

#### [Slide 60]
> Tool & Technique
2. Analogous estimating (cont.)
–
Used when:
•
Only limited information available.
•
Similar project information available
•
Experienced estimator
–
In this scenarios – Information available is
•
Computer configurations
•
Computer installation duration: 30 min
•
No of computer configured: 20

#### [Slide 61]
> Tool & Technique
Advantages
- Quick
- No need to identify activities
- Less costly to create
- Cost constraints created by
management during project
initiation gives PM data to
evaluate project feasibility
- Management can put cap on
the overall project cost
Disadvantages
- Less accurate
- Estimation is done based on
limited information & high level
understanding of the project
- Require considerable experience
- Possibility of infighting to gain
biggest piece of the budget without
being able to justify the need.
- Extremely difficult to estimate
projects with high uncertainty
- Does not consider difference
between projects
2. Analogous estimating (cont.)

#### [Slide 62]
> Tool & Technique
3.
Parametric estimating
–
Sophisticated algorithm are used to calculate Cost based on
Historical data & multiple quantifiable parameters
–
Uses statistical relationship
•
Between historical data & other variables
–
Can produce higher levels of accuracy
•
Depending upon the sophistication of algorithm or tools.
•
Underlying data built into the model
–
Can be applied to
•
A total project or segments of a project.
•
In conjunction with other estimating methods

#### [Slide 63]
> Tool & Technique
3. Parametric estimating (cont.)
–
Most industries has their own estimation model
–
Example
•
Software Parametric Cost Models
–
Function Point Models
–
COCOMO II (COnstructive COst MOdel ) Model
–
SLOC (Source lines of code) Model

#### [Slide 64]
> Tool & Technique
3. Parametric estimating (cont.)
–
Example

#### [Slide 65]
> Tool & Technique
4. Bottom up estimating
–
Estimating project cost by aggregating the estimates
of the lower-level components of the WBS.
–
When
an
activity
cannot
be estimated
with
confidence, the work within activity is decomposed
further.
–
These estimates are then aggregated into a total cost
for each of the activity (Summarized or Rolled-up to
higher level)

#### [Slide 66]
> Tool & Technique
5. Three-point estimates
–
A technique used to estimate cost by applying an average of
optimistic, pessimistic & most likely estimates
–
Used when there is uncertainty with the individual activity
estimates
•
Optimistic (O): Based on analysis of the best-case
scenario
•
Most likely (M) :Based on realistic effort assessment for
required work & any predicted expenses (or ML)
•
Pessimistic (P):  Based on analysis of the worst-case
scenario

#### [Slide 67]
> Tool & Technique
5. Three-point estimates (cont.)
–
This is also called as PERT techniques (Program
evaluation and review technique). PERT formulas are as
below
–
Triangular Distribution = (O + M + P) / 3
–
Beta Distribution (weighted average) = (O + 4M + P) /
–
Standard Deviation (SD) = (P – O) / 6
–
Activity variance = SD ^ 2

#### [Slide 68]
> Tool & Technique
6.
Data Analysis
Alternatives analysis
–
Evaluate identified options in order to select which options
or approaches to use to execute and perform the work of the
project
Reserve analysis
–
Contingency Reserve
•
It is a budget within cost baseline that is allocated for
identified & accepted risks (known-unknowns)
–
Management Reserve
• Reserved for unforeseen risks (unknown unknowns)
related to the work that is within scope of the project

#### [Slide 69]
> Tool & Technique
6. Data Analysis (cont.)
Reserve
Analysis (cont.)

#### [Slide 70]
> Tool & Technique
6.
Data Analysis (cont.)

Reserve analysis (cont.)
–
Contingency Reserve
•
It is a budget within cost baseline that is allocated for
identified & accepted risks (known-unknowns)
•
Allocation can be for specific activity/ Project, or both.
•
Allocation can be % of the estimated cost or a fixed
number Quantitative analysis.
•
Contingency can be reduced, or eliminated.
•
Contingency should be clearly documented.
•
It is a part of the cost baseline & overall funding
requirements

#### [Slide 71]
> Tool & Technique
6.
Data Analysis (cont.)
Reserve analysis (cont.)
–
Management Reserve
•
It is project budget withheld for management control
purposes
•
Reserved for unforeseen work that is within scope of the
project (unknown unknowns)
•
Not included in the cost baseline
•
But is part of the overall project budget and funding
requirements
•
When management reserve used, it is added to cost
baseline, thus requiring an approved change to cost
baseline

#### [Slide 72]
> Tool & Technique
6. Data Analysis
Cost of quality
–
Cost of quality should be included in estimate
–
Assumptions about costs of quality is used to prepare
activity cost estimate
7. Project management information system (PMIS)
–
Assist , simplify, facilitate estimations & helps in rapid
alternative estimations
–
E.g., Project Management software’s: Ms-Project,
Primavera; spreadsheets, and statistical tools

#### [Slide 73]
> Tool & Technique
8. Decision making
Voting
–
Team based estimation approach. Helps to get commitment
on emerging estimates.
–
Required to improve estimation accuracy.
–
Brainstorming & Delphi or nominal group techniques.

#### [Slide 74]
> Output

#### [Slide 75]
> Output
1. Cost estimates
–
Estimation of probable costs required to complete each
activity (summary form or in detail)
–
Contain contingency reserve
–
Cost of activities
•
Direct cost
•
Indirect cost
•
Variable cost
•
Fixed cost

#### [Slide 76]
> Output
2. Basis of estimates
–
Supporting documentation detailing how cost estimate was derived
–
Documentation contain:
•
The basis of estimate
•
All assumptions made
•
Any known constraints
–
Estimation may be indication of
•
Range of possible estimates: - e.g., AED 1,000 (±10%)
•
Confidence/Accuracy level
–
Rough order of magnitude  ROM (25 to +75%)  During project
initiation
–
Definite (5 to +10%)  after baseline

#### [Slide 77]
> Output
2. Basis of estimates (cont.)
–
Rough order of magnitude
(ROM)
•
Low confidence
•
Early estimates
•
Analogous estimate
•
Unknown project
•
-25% to +75%
–
Definitive estimate
•
High confidence
•
When
scope/requirement
s are clear
•
Bottom up
estimate
•
Repetitive project
•
-5% to +10%
3.
Project documents updates
–
Assumption log
–
Lesson learned register
–
Risk register

#### [Slide 78]
Napoleon Hill
“What the mind can
conceive it can
achieve”

#### [Slide 79]
4. Determine budget

#### [Slide 80]
> Overview
• Aggregating the estimated costs of individual activities or
work packages to establish an authorized cost baseline
Activity cost estimates + Contingency Reserve
 Cost Baseline
• Determines the cost baseline against which project
performance can be monitored and controlled

#### [Slide 81]
> ITTO

#### [Slide 82]
> Process Flow

#### [Slide 83]
> Input

#### [Slide 84]
> Input
1. Project management plan
Cost management plan
–
Define how project costs will be planned, structured,
and controlled
–
Provide information about how to execute determine
Budget Process
–
Specify preferred method or techniques to be used
–
Provides below key details
Resource management plan

#### [Slide 85]
> Input
1. Project management plan (cont.)
Scope baseline
–
Scope statement
•
Project Scope (Inclusion & exclusions)
•
Assumptions and constraints
–
WBS
•
Activity grouped into deliverables or work packages
•
WBS provide framework for cost management
–
WBS Dictionary
•
Control account
- List of Deliverables
•
Resources

#### [Slide 86]
> Input
2. Project documents
Cost estimates
– Estimation of the probable costs required to complete
project work. (summary form or in detail)
– Step by step
1) Cost estimate for each activity
2) Activity Grouping
3) Cost estimate for each Work package

#### [Slide 87]
> Input
2. Project documents (cont.)
Basis of estimates
–
The supporting documentation that provide a clear &
complete understanding of how cost estimate was derived
–
Documentation consist of
•
Method of estimations
•
All assumptions
•
Any known constraints
•
Scope of Work

#### [Slide 88]
> Input
2. Project documents (cont.)
Project schedule
–
Schedule provide overall timeline with milestones
–
Cost is always time bound, hence its important to
know when these activities are scheduled.
–
Information can be used to determine aggregated
cost for specific period & payment milestones.

#### [Slide 89]
> Input
2.
Project documents (cont.)
Resource calendars
–
Identifies the working days and shifts on which each specific
resource is available.
–
Provides details about when & how long identified project
resource will be available.
–
Helps to determine resource cost
Risk register
–
Examine cost & schedule related risks
–
Reserve should be planned to mitigate & inspect Risks
–
Potential benefits from the positive risk should be considered

#### [Slide 90]
> Input
3. Business documents
–
Business case
–
Benefits management plan
4. Agreements
–
Provide information about contracted resource costs
like Human resource cost, equipment costs etc.
–
Provide payment milestone of each contractual
agreements.
–
Project can have one or more agreements

#### [Slide 91]
> Input
5. Enterprise environment factors
– Exchange rates
6. Organizational process assets
– Existing cost policies, procedures, and guidelines (e.g.,
Budget approval process)
– Financial controls procedures.
– Cost Budgeting tools.
– Financial reporting methods/templates

#### [Slide 92]
> Tool & Technique

#### [Slide 93]
> Tool & Technique
1. Expert judgment
–
Guided by experience in an
application area, Knowledge Area,
discipline, industry, or similar
project
–
PM may apply experience &
information from prior similar
projects
–
Consultants, SME or financial
experts can provide budgeting
expertise

#### [Slide 94]
> Tool & Technique
2. Cost aggregation
– Accumulation of costs based on WBS structure.
– Considers distribution of payments with regard to
schedule base line
– Cost estimates are aggregated by
• Work packages
• Control accounts
• Entire project.

#### [Slide 95]
> Tool & Technique
2. Cost aggregation (cont.)
– Control account (CA): It is a management control point where scope,
cost and schedule are integrated
– It is placed at the selected management points in the WBS
– It has unique code , which can be linked to accounting system

#### [Slide 96]
> Tool & Technique
3.
Data analysis
Reserve analysis
–
Management reserve
•
Project budget withheld for management control purposes
•
Reserved for unforeseen work that is within scope of the project
(unknown unknowns)
•
Not included in the cost baseline
•
Part of overall project budget & funding requirements
–
Contingency reserve
•
Budget within cost baseline
•
Allocated for identified & accepted risks (known-unknowns)
•
Contingency should be clearly documented
•
Part of the cost baseline & overall funding requirements

#### [Slide 97]
> Tool & Technique
3. Data analysis (cont.)
Reserve analysis (cont.)

#### [Slide 98]
> Tool & Technique
4. Historical information review
–
Any historical relationships that result in parametric estimates
or analogous estimates
–
It uses project characteristics (parameters) to develop
mathematical models to predict total project costs
–
Simple
•
Home construction -> Cost per square meter
–
Complex
•
Software development Model
•
Multiple adjustment factors, each of which has numerous points
within it.
•
E.g., Code, integrations, function point, data migration

#### [Slide 99]
> Tool & Technique
4. Historical
information
review
(cont.)
–
Reliable when
•
Accurate
Historical
information is available
•
Quantifiable parameters
•
Scalable models (Can work
with Large, small or phases
of the projects)

#### [Slide 100]
> Tool & Technique
5. Funding limit reconciliation
–
The expenditure should be reconciled with any funding
limits on the commitment of funds for the project
–
A variance between funding limits and planned
expenditures will sometimes necessitate rescheduling of
work
–
This
is
accomplished
by
placing
imposed
date
constraints for activities

#### [Slide 101]
> Tool & Technique
5. Funding limit reconciliation (cont.)
–
Project is moving fast ahead of schedule & hence spending more
than planned.
–
However, management has Imposed Quarterly Funds limit on
project.
–
Hence project has to re-schedule & slow down.

#### [Slide 102]
> Tool & Technique
6. Financing
–
Financing entails acquiring funding for projects
–
If project is funded externally, the funding entity may
have certain requirements that are required to be met

#### [Slide 103]
> Output

#### [Slide 104]
> Output
1. Cost baseline
–
Approved version of time-phased project budget,
excluding any management reserves
–
It is used as a basis for comparison to actual expenditure

#### [Slide 105]
> Output
2. Project funding requirements
–
Total funding requirements derived from cost baseline
–
Funding often occurs in incremental amounts that are not
continuous, and may not be evenly distributed
–
The total funds required
•
Cost baseline
–
Project expenditures
–
Contingency reserves
•
Management reserves (if any)
–
It may also refer to source(s) of the funding
3.
Project document updates

#### [Slide 106]
5. Control Cost

#### [Slide 107]
> Overview
• Frequency of measurement
• Activity cost
• WBS components (Control accounts)
• Total project cost
• Don’t Include unapproved change cost
• Influence factor affecting cost baselines
• Manage changes & cost overrun

#### [Slide 108]
> Overview
•
Influencing The factors that create changes to baseline
•
Ensuring All change requests are acted on in a timely manner
•
Managing The actual changes when and as they occur
•
Ensuring That cost expenditures do not exceed the authorized
funding by period, WBS ,activity, in total
•
Monitoring Cost performance to isolate and understand variances
•
Monitoring Work performance against funds expended
•
Preventing Unapproved changes reported or resource usage;
•
Informing Appropriate stakeholders of all approved changes and
associated cost;
•
Bringing Expected cost overruns within acceptable limits

#### [Slide 109]
> Overview
• Monitoring the status of the project to update the project costs
& managing changes to the cost baseline
• Provides the means to recognize variance from the plan in order
to take corrective action and minimize risk

#### [Slide 110]
> ITTO

#### [Slide 111]
> Process Flow

#### [Slide 112]
> Input

#### [Slide 113]
> Input
1. Project management plan
–
Cost baseline
–
Cost management plan
–
Performance measurement baseline
2. Project documents
3. Project funding requirements
–
Include projected expenditures plus anticipated
liabilities (Cost baseline with management reserves)

#### [Slide 114]
> Input
4. Work performance data
– It includes progress information (started/ finished
activities, their progress) ,costs authorized and incurred
5.
OPA
– Existing policies, procedures, and guidelines; Cost
control tools; Monitoring and reporting methods

#### [Slide 115]
> Tool & Technique

#### [Slide 116]
> Tool & Technique
1.
Expert judgement
2.
Data analysis
Earned value analysis (EVA)
–
It combines SCOPE, SCHEDULE, & RESOURCE measurements to
assess project performance and progress
–
It integrates the scope ,cost & schedule baselines, to form the
performance baseline
–
Planned value (PV): It is authorized budget planned for work to be
accomplished
–
Actual cost (AC): Realized cost incurred for the work performed on
an activity during a specific time period
–
Earned value (EV): A measure of work performed expressed in
terms of the budget authorized

#### [Slide 117]
> Tool & Technique
2. Data analysis (cont.)
Earned value analysis(cont.)
–
Earned
value
Calculation
based
on
the
Percentage
completion
 Earn Value (EV)
•
Day 1: 10,000
•
Day 2:   8,000

#### [Slide 118]
> Tool & Technique
2. Data analysis (cont.)
Earned value analysis (cont.)
–
EV Calculation based on planned vs actual work done
 Earn Value (EV)
•
Day 1: 9,000
•
Day 2: 10,000

#### [Slide 119]
> Tool & Technique
2.
Data analysis (cont.)
Earned value analysis (cont.)
–
Schedule variance (SV)
•
SV is a measure of schedule performance on a project
–
Cost variance (CV)
•
It measure of cost performance on a project.
•
It indicates relationship of performance to costs spent
–
Schedule performance index (SPI)
•
SPI is a measure of progress achieved compared to progress
•
planned
–
Cost performance index (CPI)
•
CPI is a measure of value of work completed compared to actual
cost

#### [Slide 120]
> Tool & Technique
2. Data analysis (cont.)
Earned value analysis (cont.)

#### [Slide 121]
> Tool & Technique
2. Data analysis (cont)
–
Variance Analysis
•
Determining cause & degree of difference between
baseline & actual performance
–
Compare cost performance of activities overrunning &
under running budget
–
Determining cause & degree of variance relative to cost
baseline
»
Cost Variance: CV = EV - AC
»
Schedule Variance: SV = EV - PV
»
Variance at completion: VAC = BAC - EAC

#### [Slide 122]
> Tool & Technique
2. Data analysis (cont.)
–
Trend Analysis
•
Uses mathematical models to forecast future
outcomes based on historical data
–
Uses past performance (historical results) with
variance over time
–
Compare future performance goals in the form of BAC
versus EAC and completion dates.
–
Examines performance over time is improving or
deteriorating.

#### [Slide 123]
> Tool & Technique
2. Data analysis (cont.)
Reserve analysis
–
Monitor status of contingency & management reserves.
–
Determine, if these reserves are still needed or not.
–
If not then free up the reserves.
–
Determine, if additional reserves need to be requested

#### [Slide 124]
> Tool & Technique
2.
Data analysis (cont.)
Forecasting
–
Prediction of conditions & events in project’s future based
on information & knowledge available during forecast
–
ETC - Estimate to complete
•
Expected cost to finish all remaining project work
–
EAC - Estimate at completion
•
Expected total cost of completing all work expressed as
“sum of actual cost to date” & “Estimate to complete”
•
Forecasted estimate for total cost of the Project

#### [Slide 125]
> Tool & Technique
2. Data analysis (cont.)
Forecasting (cont.)
–
ETC - Estimate to complete
•
Expected total cost of completing all work expressed
as “sum of actual cost to date” & “Estimate to
complete”
•
Consider forecasted EAC, If BAC is no longer viable
•
EAC involves projections of project’s future based on
current performance
•
Key input is work performance data

#### [Slide 126]
> Tool & Technique
2.
Data analysis (cont.)
Forecasting (cont.)
–
ETC - Estimate to complete
•
EAC based on Budgeted Rate
–
Absorb the Variance (originally planed budgeted rate)
•
EAC based on Current Progress
–
Take the ongoing project trend (CPI & SPI or only CPI)
•
EAC - Erroneous scenario
–
Re-estimate the remaining portion
–
Original estimates were fundamentally flowed

#### [Slide 127]
> Tool & Technique
2.
Data analysis (cont.)
Forecasting (cont.)
–
ETC - Estimate to complete
•
EAC based on Budgeted Rate
–
EAC = AC + (BAC – EV)
•
EAC based on Current Progress
–
Based on CPI: EAC = BAC / CPI
–
Based on CPI&SPI: EAC = AC + [(BAC – EV)/(CPI * SPI)]
•
EAC - Erroneous scenario
–
EAC=AC + Bottom-up ETC

#### [Slide 128]
> Tool & Technique
2.
Data analysis (cont.)

Forecasting (cont.)
–
Estimate to complete (ETC)

#### [Slide 129]
> Tool & Technique
2. Data analysis (cont.)
Forecasting (cont.)
–
VAC (Variance at completion)
•
Projection of budget difference between BAC & EAC
•
VAC shows whether project is forecasted to finish
under or over budget
–
VAC = BAC - EAC
–
VAC % = EAC / BAC

#### [Slide 130]
> Tool & Technique
3. To-complete performance index (TCPI)
– TCPI is measure of Cost Performance that is required to be
achieved in order to meet a specified management goal
– Ratio of “cost to finish outstanding work”, to “remaining budget”
– If BAC is no longer viable, then forecasted EAC should be
approved to use in the TCPI calculation

#### [Slide 131]
> Tool & Technique
3. To-complete performance index (TCPI) (Cont.)

#### [Slide 132]
> Tool & Technique
3. To-complete performance index (TCPI) (Cont.)
TCPI ?

#### [Slide 133]
> Tool & Technique
TCPI ?
3. To-
complete
performa
nce index
(TCPI)
(Cont.)

#### [Slide 134]
> Tool & Technique
3. To-complete performance index (TCPI)
–
If TCPI < 1  Project is in a comfortable position.
–
If TCPI > 1  Project have to perform with better cost
performance than past.
–
if TCPI = 1  Project can continue with same cost
performance.

#### [Slide 135]
> Tool & Technique
4. Project management information system (PMIS)
–
Calculate earn value
–
Display graphical trends & calculate SPI & CPI
–
Show variances
–
Forecast a range of possible final project results

#### [Slide 136]
> Output

#### [Slide 137]
> Output
1. Work performance information
–
The
performance
data
collected
from
various
controlling processes, analyzed in context & integrated
based on relationships across areas
•
From results of Earn value calculation
•
Variances (CV, SV & VAC)
•
Performance indicators (SPI, CPI)
•
All information to be documented & communicated to
stakeholders.

#### [Slide 138]
> Output
2. Cost forecasts
–
Calculated EAC value & ETC value is documented and
communicated to stakeholders
•
EAC – Estimate at completion
•
ETC – Estimate to completion
3. Change requests
–
A formal proposal to modify any document, deliverable, or
baseline
–
Analysis of project performance may result in a CR to cost
baseline or other components of PMP

#### [Slide 139]
> Output
3. Change requests (cont.)
–
Cost baseline changes are mainly due to
•
Behind schedule or Over budget
•
Activity Resource change
•
Change in Cost estimate
•
Risk realization or new risks
–
Preventive CR To improve future performance
–
Corrective CR Re-alignment of performance

#### [Slide 140]
> Output
4. Project management plan updates
–
Cost management plan
–
Cost baseline. :in response to approved changes in scope,
activity resources, or cost estimates. Cost management plan.
changes to control thresholds or specified levels of accuracy
required
–
Performance measurement baseline
5. Project document updates
–
Cost estimates, Basis of estimates, Assumption log, Lesson
learned register, Risk register.

#### [Slide 141]
Process Interaction

#### [Slide 142]
Summary
• Cost management process
• Earned value measurement
• Cost baseline
• Cost budget
• Performance measurement
baseline
• Estimating
• Rough order of magnitude
estimate
• Definitive estimate
• Budget estimate
• Reserve analysis
• Contingency reserves
• Management reserves
• Cost of Quality
• Control thresholds
• Return on investment (ROI)
• Discounted cash flow

#### [Slide 143]
> Next Objectives
•
Quality Management Process
•
Definition of quality
•
Quality metrics
•
Quality Management Plan
•
Process Improvement Plan
•
Continuous improvement
•
Benchmarking
•
Process analysis
•
Quality audits
•
Design of experiments
•
Statistical sampling
•
Seven basic quality tools
•
Quality checklist
•
Prevention over inspection
•
Gold plating
 And more…

#### [Slide 144]
Thank you

#### [Slide 145]
Relaxing …

---

## PM3_08 – Chương 08: Project Quality Management (Quản lý Chất lượng Dự án)
*Nguồn file gốc: `PM3_08_Project Quality Management_v1.0-3.pdf` (131 slides)*

#### [Slide 1]
Project Quality
Management

#### [Slide 3]
Objectives
•
Quality Management Process
•
Definition of quality
•
Quality metrics
•
Quality Management Plan
•
Process Improvement Plan
•
Continuous improvement
•
Benchmarking
•
Process analysis
•
Quality audits
•
Design of experiments
•
Statistical sampling
•
Seven basic quality tools
•
Quality checklist
•
Prevention over inspection
 Next slide

#### [Slide 4]
Objectives
•
Gold plating
•
Just in time (JIT)
•
Standard deviation
•
Total quality management
(TQM)
•
Responsibility for quality
•
Impact of poor quality
•
Cost benefit analysis
•
Cost of quality
•
Marginal analysis
•
Population
•
Sample
•
Normal distribution
•
Mutually exclusion
•
Statistical independence
•
Quality theorists
•
Quality assurance tools and
techniques

#### [Slide 5]
Content
1. Project Quality Management
2. Plan Quality Management
3. Manage Quality
4. Control Quality
5. Relationship
–
QA vs. QC
–
Control Scope vs. Validate Scope

#### [Slide 6]
1. Project Quality Management

#### [Slide 7]
> Overview
• Quality is a degree to which project fulfils requirements.
• Quality management (ISO 9000:2005)
– Coordinated activities to direct and control an organization with regard to
Quality.
• ISO 9001:2008 is the applicable standard for Quality
Management System

#### [Slide 8]
> Overview
What is Quality?
• Conformance
– Product requirement
• Results
– Adhere to requirement
• No deviation
– requirement
• No rework – do it right the first time
• Zero Defects – no defects

#### [Slide 9]
> Overview
• Evolution of Quality Management

#### [Slide 10]
> Overview
Quality vs. Grade
• Quality of a product is a measure of how closely it
matches its intended purpose.
• Grade is a measure of the value people put on a product.
– Different technical characteristics.

#### [Slide 11]
> Overview
Who is effected by
Quality?
• Customer
• Project Manager
• Management
• Project Team
• End users
 Low quality is always
a problem; low grade
may not be.

#### [Slide 12]
> Overview
Precision vs. Accuracy
Project manager team should determine the proper level of
accuracy and precision for quality
• Accurate but not Precise
– Accuracy: refers to how far you are from the true value
• Precise but not Accurate
– Refers to how close do you get to the same value if you repeated
the exercise several times.

#### [Slide 13]
> Overview
• Just In Time (JIT)
– Just when they are needed or just before they are needed (almost
no warehouse)
• 80/20 principle -Joseph Juran
– 80% of outcomes can be attributed to 20% of causes
• Zero Defects - Philip Crosby
– Management-led program to eliminate defects in industrial
production.
– Cost of poor quality, prevention over inspection and zero defects.
– Quality is “conformance to requirements”

#### [Slide 14]
> Overview
• Gold plating
– Giving the customer extras
• Marginal analysis
– Looking for the point where benefits/revenue to be received from
improving quality EQUALS the incremental cost to achieve that
quality

#### [Slide 15]
> Quality Theories
Total Quality Management
• Comprehensive & structured approach to organizational
management that seeks to improve quality of products
& services.
• Customer focused - objective is to consistently improve
Customer satisfaction
• Continuous on-going refinements in response to
continuous feedback.
• Everyone is involved

#### [Slide 16]
> Quality Theories
International Standard Organization (ISO)
• Provide guidance & tools, to ensure products & services
consistently meet customer’s requirements, and that
quality is consistently improved.
– Customer Satisfaction
– Prevention over inspection
– Continuous improvement
– Management Responsibility
– Cost of Quality (COQ)

#### [Slide 17]
> Quality Theories
International Standard Organization (ISO) (cont.)
•
There are various ISO standards & certifications
•
The project quality management as described in PMI
PMBOK®, is intended to be compatible with ISO.

#### [Slide 18]
> Overview
• Process Improvement Models

#### [Slide 19]
> Quality Theories
Capability Maturity Model Integration (CMMI)
• Improve overall software quality (design, development
and deployment

#### [Slide 20]
> Quality Theories
Six sigma by Bill Smith at Motorola
• It helps in Process control
• It refines process to get rid of human error & outside
influences.
• Uses precise measurements & continuous refinements.

#### [Slide 21]
> Quality Theories
Six sigma
(cont.)
• Quality
Level
* DPMO: Defects Per
Million Opportunities

#### [Slide 22]
> PMI’s philosophy
• Low quality is always a problem; low grade may not be.
• Failure to meet the quality requirements can have serious
negative consequences for any or all of the project’s
stakeholders.
• Prevention is preferred over inspection.

#### [Slide 23]
> Overview
•
Project team may need a working knowledge of statistical control
processes
– Prevention (keeping errors out of the process) vs Inspection (keeping errors
out of the hands of the customer)
– Attribute sampling (the result either conforms or does not conform) vs
Variable sampling (the result is rated on a continuous scale that measures
the degree of conformity)
– Tolerances (specified range of acceptable results) vs Control limits
(boundaries of common variation in a statistically stable process or process
performance)

#### [Slide 24]
> Overview
•
Cost of quality (COQ)
– Prevent nonconformance to requirements
– Appraise the product or service for conformance to requirements
– Rework (Fail to meet requirement)
•
Failure costs are also called the cost of poor quality.
•
Defect prevention is prefered because of the benefits over the life of the
product.
•
Decisions about the COQ are often the concern of program
management, portfolio management, the PMO, or operations

#### [Slide 25]
> Overview
•
Five levels of increasingly effective quality management:
– Let the customer find the defects.
– Detect and correct the defects before the deliverables are sent to the
customer as part of the quality control process.
– Use quality assurance to examine and correct the process itself and not just
special defects.
– Incorporate quality into the planning and designing of the project and
product.
– Create a culture throughout the organization that is aware and committed to
quality in processes and products.

#### [Slide 26]
> Trends & Emerging Practices
•
Customer satisfaction
– Understand, evaluate, define, and manage requirements so that customer
expectations are met.
– Combination of conformance to requirements & fitness for use.
•
Continual improvement
– Plan-do-check-act (PDCA) cycle
– Quality improvement initiatives
•
Management responsibility
– Provide suitable resources at adequate capacities
•
Mutually beneficial partnership with suppliers
– Prefer long-term relationships over short-term gains
– Create value for each other, enhances the joint responses to customer needs and
expectations, optimizes costs and resources.

#### [Slide 27]
> Tailoring of Quality Management
• What quality policies and procedures exist in the organization?
• What quality tools, techniques, and templates are used in the organization?
Policy compliance and auditing
• Are there any specific quality standards in the industry that need to be applied?
• Are there any specific governmental, legal, or regulatory constraints that need to be taken into consideration?
Standards and regulatory compliance
• How will quality improvement be managed in the project?
• Is it managed at the organizational level or at the level of each project?
Continuous improvement
• Is there a collaborative environment with stakeholders and suppliers?
Stakeholder engagement

#### [Slide 28]
> Considerations for Agile/Adaptive Environments
•
Frequent quality and review steps built in throughout the project rather
than toward the end of the project
•
Recurring retrospectives regularly check on the effectiveness of the
quality processes.
•
Focus on small batches of work to uncover inconsistencies and quality
issues earlier in the project life.

#### [Slide 29]
> Processes
8.1. Plan Quality
Management
8.2. Manage Quality
8.3. Control Quality

#### [Slide 30]
> Processes
Initiating
Planning
Executing
Monitoring &
Controlling
Closing
8.1. Plan Quality
Management
8.2. Manage Quality
8.3. Control Quality

#### [Slide 31]
> Processes

#### [Slide 32]
Dr. W.Edwards Deming
“Quality begins with
the intent which is
fixed by
management.”

#### [Slide 33]
2. Plan Quality Management

#### [Slide 34]
> Overview
• Identifying quality requirements & standards for project
& it’s deliverables, & documenting how project will
demonstrate compliance with quality requirements.
• It provides guidance & direction on how quality will be
managed & validated throughout Project.

#### [Slide 35]
> ITTO

#### [Slide 36]
> Process Flow

#### [Slide 37]
> Input

#### [Slide 38]
> Input
1. Project Charter
– It contains
• High-level project description
• Product characteristics
• Project approval requirements
• Measurable project objectives
• Success criteria
• …

#### [Slide 39]
> Input
2. Project Management Plan
– Scope baseline
• Work Breakdown Structure
• WBS Dictionary
• Schedule baseline
– Cost baseline,
– Other management Plans
(Refer to Template\3.35_Project Management Plan.doc)

#### [Slide 40]
> Input
3. Project documents
Stakeholder Register
– Identifying those stakeholders possessing a particular
interest or having impact on the quality
(Refer to Template\2.3_Stakeholder Register.doc)
Risk Register
– Contains threats & opportunities that may impact
quality requirements.
(Refer to Template\3.29_Risk Register.doc)

#### [Slide 41]
> Input
3. Project documents (cont.)
Requirements Documentation
– Captures requirements that project should meet pertaining to
stakeholders expectations
– Project ( including product) & quality requirements.
(Refer to Template\3.2_Requirements Documentation.doc)
Requirements Traceability Matrix
– Links product requirements to deliverables and helps to ensure
each requirement in the requirements documentation is tested
Assumption log
– Assumptions & constraints regarding quality requirements and
standard compliance

#### [Slide 42]
> Input
4. EEF
– Government Agency regulations.
– Rules, standards & guidelines.
– Geographic distribution.
– Organizational structure.
– Marketplace condition.
– Working or operating conditions.
– Culture perceptions.
5. OPA
– Organizational quality, policies, procedures and guidelines
– Quality templates: check sheets, traceability matrix,…
– Historical Database & Lesson learned

#### [Slide 43]
> Tool & Technique

#### [Slide 44]
> Tool & Technique
1. Expert judgement
– Expertise from individuals or groups in:
• Quality assurance
• Quality control
• Quality measurements
• Quality improvements
• Quality systems.

#### [Slide 45]
> Tool & Technique
2. Data gathering
 Benchmarking
• Comparing actual or planned
practices, such as processes &
operations, to other organizations.
• Identify best practices, generate
ideas for improvement, and
provide a basis for measuring
performance.
• The organizations compared can
be internal or external.

#### [Slide 46]
> Tool & Technique
2. Data gathering (cont.)
Brainstorming:
– Gather data creatively from a group of team members or subject matter
experts to develop the quality management plan that best fits the upcoming
project
Interviews
– Project and product quality needs and expectations, implicit and explicit,
formal and informal, can be identified by interviewing experienced project
participants, stakeholders, and subject matter experts

#### [Slide 47]
> Tool & Technique
3. Data analysis
Cost-benefit analysis
– All cost incurred over the life of a Product
• Preventing non-conformance to the requirements.
• Appraising conformance to the requirements.
• Failing to meet requirements (reworks).

#### [Slide 48]
> Tool & Technique
3. Data analysis (cont.)
Cost of Quality

#### [Slide 49]
> Tool & Technique
3. Data analysis (cont.)
Cost of Quality

#### [Slide 50]
> Tool & Technique
4. Decision making
– Multi-criteria decision analysis
• Utilizes a decision MATRIX to provide a systematic analytical approach
for establishing criteria, such as risk levels, uncertainty, to evaluate &
rank ideas
• It is most applicable to solving problems that are characterized as a
choice among alternatives.
Dividing the decision into
smaller
Analyzing each part
Integrating the parts to
produce a solution

#### [Slide 51]
> Tool & Technique
5. Data presentation
• Flowcharts (or process
map)
– A graphical representation
of a process showing
relationships among
process steps.
– It transforms one or more
input to one or more
outputs.
– Flowcharts display
sequence of steps.

#### [Slide 52]
> Input
5. Data presentation (cont.)
– Logical data model
• Data is represented in business language and
independent of any specific technology.

#### [Slide 53]
> Input
5. Data presentation (cont.)
– Matrix diagram
• Help find the strength of relationships among different
factors, causes, and objectives that exist between the
rows and columns that form the matrix.
– Mind mapping
• Consolidates
ideas
created
through
individual
brainstorming sessions into a single map to reflect
commonality and differences in understanding and to
generate new ideas.

#### [Slide 54]
> Input
6. Test & Inspection planning
– During planning phase, determine:
• How to test or inspect the product, deliverable, or
service to meet the stakeholders’ needs and
expectations
• How to meet the goal for the product ‘s
performance and reliability

#### [Slide 55]
> Tool & Technique
7. Meetings
• Quality related meetings are attended by
– the project sponsor,
– project management,
– selected project team member,
– selected stakeholders,
– team members
that are responsible for quality of the project.

#### [Slide 56]
> Output

#### [Slide 57]
> Output
1. Quality Management Plan
– Quality management plans explains how organizations
quality policies will be implemented. Depending on
project, plan can be very detailed or simple
– Planned should be reviewed early. Sharper focus on
projects value proposition. (Cost of Quality, Cost benefit
analysis)
– Details how Quality requirements are captured

#### [Slide 58]
> Output
1. Quality Management Plan
– Should refer to Quality management standard followed
by product.
– Temple for Quality Management Plan
(refer to Template\3.21_Quality Management Plan.doc)

#### [Slide 59]
> Output
2. Quality Metrics
– Description of a project/product attribute & how to
measure it.
– They are used to directly translate customer needs
into acceptable performance measures in both
products and processes
– The metrics & tolerance level for variation is set in
Quality plan.
(refer to Template\3.22_Quality Metrics.doc)

#### [Slide 60]
> Output
3. Project Management Plan Updates
– Risk management plan:
•
Decisions on the quality management approach may
require changes to manage risk
– Scope baseline:
•
The scope baseline may change if specific quality
management activities need to be added
4. Project Document Updates
– Risk register
– Requirement traceability matrix
– Lesson learned register
– Stakeholder register

#### [Slide 61]
Anthony “Tony” Robbins
“Quality questions create
a quality life. Successful
people ask better
questions, and as a result,
they get better answers.”

#### [Slide 62]
3. Manage Quality

#### [Slide 63]
> Overview
• Process of auditing quality
requirements & results from quality
control measurements to ensure
appropriate quality standards &
operational definitions are used.
• It facilitates the improvement of
quality processes.
• Ensure Quality Standards &
Operational Definitions are used

#### [Slide 64]
> ITTO

#### [Slide 65]
> Process Flow

#### [Slide 66]
> Input

#### [Slide 67]
> Input
1. Project Management Plan
Quality Management Plan
•
Contains plan for quality assurance and process
improvement.
•
Refer to Template\3.21_Quality Management Plan.doc

#### [Slide 68]
> Input
2. Project documents
Quality Metrics
•
It will tells what we need to measure and what are the allowable
variation for our measurements
Quality Control Measurements
•
Documented results of control quality activities (measurements
taken in Control Quality Process)
•
Measurements are used as input for Quality Assurance.
•
Evaluate effectiveness of quality assurance process.
Lesson learned register
Risk report

#### [Slide 69]
> Input
3. Organizational Process Assets
• Policies, procedures, and guidelines
• Quality templates such as check sheets, traceability matrix, test
plans, test documents, and others
• Results from previous audits
• Lessons learned repository from similar projects

#### [Slide 70]
> Tool & Technique

#### [Slide 71]
> Input
1. Data gathering
Checklist
– Verify that a set of required
steps has been performed or
to
check
if
a
list
of
requirements
has
been
satisfied

#### [Slide 72]
> Input
2. Data analysis
Alternatives analysis
– Select which different quality options or approaches
are most appropriate
Document analysis
– Analysis of different documents produced as part of
the output of project control processes to focus on
processes that may be out of control

#### [Slide 73]
> Input
2. Data analysis (cont.)
Process analysis
– Identifies opportunities for process improvements
– Examines problems, constraints, and non-value-
added activities that occur during a process
Root cause analysis (RCA)
– Determine the basic underlying reason that causes a
variance, defect, or risk
3. Decision making
multicriteria decision analysis

#### [Slide 74]
> Tool & Technique
4. Data representation
• Affinity Diagram: Classifying large number of ideas into
groups

#### [Slide 75]
> Tool & Technique
4. Data representation
(cont.)
• Interrelationship
Digraph: Provide a
process for creative
problem-solving in
moderately complex
scenarios that
possess logical
relationships.

#### [Slide 76]
> Tool & Technique
4. Data representation
(cont.)
•
Process Decision
Program Chart
(PDPC): Used to
understand a goal in
relation to steps for
getting to goal. It
identifies what might
go wrong in a plan
under development.

#### [Slide 77]
> Tool & Technique
4. Data representation (cont.)
•
Tree Diagram: A systematic
diagram of decomposition, used to
visualize parent-to-child
relationships.
– Issue is addressed at high level &
you need to move to specific details.
– Used when analyzing processes in
detail.
– Used when probing for the root
cause of a problem.
– Can be used as a communication
tool.

#### [Slide 78]
> Tool & Technique
4. Data representation (cont.)
•
Matrix Diagram
– It shows relationship between factors, causes, and objectives.
– It provides a compact way of representing many-to-many
relationships of varying strength.

#### [Slide 79]
> Tool & Technique
4. Data
representation (cont.)
•
Prioritization
Matrices:
– To prioritize
tasks, issues or
possible options
based on
known,
weighted
criteria.

#### [Slide 80]
> Tool & Technique
4. Data representation (cont.)
Cause and Effect Diagram (Fishbone or Ishikawa diagrams)
– It traces complaints about quality problems.
– Help you find the root cause of a problem.
– Uses brainstorming
• Identify problem
• Work out major factors involved
• Identify possible cause
• Analyze diagram
– Major causes are further investigated
– 5 whys technique  root cause of the Quality

#### [Slide 81]
> Tool & Technique
4.
Data
presentation
(cont.)
• Flowcharts (or process
map)
– A graphical representation
of a process showing
relationships among
process steps.
– It transforms one or more
input to one or more
outputs.
– Flowcharts display
sequence of steps.

#### [Slide 82]
> Tool & Technique
4. Data presentation (cont.)
• Histogram
– Summarize the distribution of a data set.
– Graphical representation of distribution of numerical data.
– Each bar represents characteristic of a problem & height represents its
frequency

#### [Slide 83]
> Tool & Technique
4.Data presentation
(cont.)
• Histogram
– Process in control
• Distribution of data is
based on a bell curve.
– Process out of control
• Distribution of data is
based on a flat curve

#### [Slide 84]
> Tool & Technique
4. Data presentation
(cont.)
• Pareto Diagram
– Is a histogram that can help
you identify & prioritize
problem areas.
– Pareto analysis (80-20 rule),
means that, 80% of
problems are often due to
20% of the causes.
– When to use Pareto
Charts?

#### [Slide 85]
> Tool & Technique
4. Data presentation (cont.)
•
Control Chart
– Control Charts developed by
Walter A. Shewhart
– Graphic display that illustrates
results of a process over time.
– Determine whether a process
is in control or out of control.
– Prevent defects, rather than to
detect or reject them.
(refer to References\FSOFT_Guideline
Assessment and Analysis Tools.docx)

#### [Slide 86]
> Tool & Technique
4. Data presentation (cont.)
• Control chart (cont.)
– Sigma is another name for standard deviation & indicates how much
variance from mean has been established as permissible in the
process. Level of quality is indicated by 3 or 6 sigma.

#### [Slide 87]
> Tool & Technique
4. Data presentation (cont.)
• Control chart (cont.)

#### [Slide 88]
> Tool & Technique
4. Data presentation
(cont.)
• Control chart (cont.)

#### [Slide 89]
> Tool & Technique
4. Data presentation (cont.)
• Control chart (cont.)
– All points are between UCL & LCL.
Also called as normal Cause.
– 99.97% points (3 sigma) fall within
the control limits
– 4 standard deviations from mean

#### [Slide 90]
> Tool & Technique
4. Data
presentation
(cont.)
•
Control chart
(cont.)
– Variations
may be
caused by
differences in
machines,
workers
overtime, etc.
Identify the
root cause

#### [Slide 91]
> Tool & Technique
4. Data presentation (cont.)
• Scatter Diagram (scatter plot / graph, correlation chart)
– Predict how change in an independent variable will change a
dependent variable
– Show if there is a relationship between two variables.
– Usually first variable is independent & second is dependent on first.
– Useful when one variable is easy to measure & other is not.
– Closer data points are to a diagonal line, stronger relation.

#### [Slide 92]
> Tool & Technique
4. Data presentation (cont.)
• Scatter Diagram (cont.)
– Three types of correlation
• No correlation
• Moderate correlation
• Strong correlation
– Both moderate & strong correlation
can be positive or negative

#### [Slide 93]
> Tool & Technique
4. Data presentation (cont.)
• Scatter Diagram (cont.)
– Positive Moderate Correlation
Positive Strong Correction

#### [Slide 94]
> Tool & Technique
4. Data presentation (cont.)
• Scatter Diagram (cont.)
– Negative Moderate Correlation          Negative Strong Correction

#### [Slide 95]
> Tool & Technique
4. Data
presentation
(cont.)
Seven Basic
quality tools

#### [Slide 96]
> Tool & Technique
5. Audits
• It are independent reviews of the quality processes &
procedures.
• It can done randomly or can be scheduled based or can
be carried externally or internally.
• It can confirm implementation of
– Approved changes
– Corrective actions
– Preventive action
– Defect repairs
Refer to Template\4.6_Quality Audit.doc

#### [Slide 97]
> Output
6. Design For X
– Design for X (DfX) is a set of technical guidelines that may be
applied during the design of a product for the optimization of a
specific aspect of the design.
– X in DfX can be different aspects of product development:
•
reliability, deployment, assembly, manufacturing, cost, service,
usability, safety, and quality
7. Problem Solving
– Defining the problem
– Identifying the root-cause
– Generating possible solutions
– Choosing the best solution
– Implementing the solution
– Verifying solution effectiveness

#### [Slide 98]
> Output
8. Quality Improvement Methods
– PDCA (Plan-do-check-act)
– Six Sigma

#### [Slide 99]
> Output

#### [Slide 100]
> Output
1.
Quality Reports
•
Quality management issues escalated by the team
•
Recommendations for process, project & product improvements
•
Corrective actions recommendations
•
Summary of findings from the Control Quality process
2.
Test & Evaluation Documents
•
Evaluate the achievement of quality objectives
3.
Change requests
•
It related to corrective, preventive, and defect repair are made.
Update
4.
Project management plan
5.
Project documents

#### [Slide 101]
Marcus Aurelius
“The happiness of
your life depends
upon the quality of
your thoughts.”

#### [Slide 102]
4. Control Quality

#### [Slide 103]
> Overview
• Monitoring & recording results of executing quality
activities to assess performance & recommend necessary
changes.
• Identifying causes of poor process/product quality &
recommend action
• Validating that project deliverables & work to meet the
requirements.
• Prevention
– It is about keeping errors out of process

#### [Slide 104]
> Overview
• Inspection
– It is about keeping errors out of hands of the customer
• Attribute Sampling
– The result of an attribute either conforms or does not conforms
• Tolerance
– Tolerance is a specified range of acceptable results
• Variable Sampling
– The result of variable is on continuous scale with a degree of
conformity
• Control Limits
– Control Limits is about specifying boundaries for a stable process.

#### [Slide 105]
> ITTO

#### [Slide 106]
> Process Flow

#### [Slide 107]
> Input

#### [Slide 108]
> Input
1.
Project management plan
Quality management plan
–
Refer to Template\3.21_Quality Management Plan.doc
2.
Project documents
Quality Metrics
– It describes how project or products attributes will be measured.
– Examples
• Function Points
• Mean time between failures (MTBF)
• Mean time to repair (MTTR)
Refer to Template\3.22_Quality Metrics.doc
Lesson learned register
– Improve quality control
Test & Evaluation documents
– evaluate achievement of the quality objectives

#### [Slide 109]
> Input
3. Approved change requests
– The changes requested may include defect repairs which needs to
quality controlled and verified.
4. Deliverables
–
Deliverables are validated in Control Quality process.
5.
Work performance data
– The data gathered from actual, which can include planned Vs actual
schedule performance, cost performance and technical performance.
6.
EEF
– Project management information system; quality management
software; governmental agency regulations; rules, standards, and
guidelines specific
7.
OPA
– Organization’s quality policies, defect reporting procedure, and
communication policy

#### [Slide 110]
> Tool & Technique

#### [Slide 111]
> Tool & Technique
1. Data gathering

Checklists
–
Manage the control quality activities in a structured manner

Check sheets
–
Organize acts in a manner that will facilitate the effective collection of
useful data about a potential quality problem.

#### [Slide 112]
> Tool & Technique
1. Data gathering (cont.)

Statistical sampling
– Choosing few items as a sample from a larger group of items.
– Sample is taken to measure controls and verify quality.
– Sample frequency and sizes should be determined during the
Plan Quality Management process.

Questionnaires and Surveys
– Gather data about customer satisfaction after deployment of the
product or service
– The cost regarding defects identified in the surveys may be
considered external failure costs in the COQ mode

#### [Slide 113]
> Tool & Technique
2. Data analysis

Performance reviews
– Measure, compare, and analyze the quality metrics defined by
the Plan Quality Management process against the actual results.

Root cause analysis (RCA)
– Indentify source of defects
3. Inspection
–
Inspection refers to the examination of the product in order to
determine whether it according to the documented standards
(review, peer reviews, audits, or walkthroughs). Inspections are also
used to validate defect repairs.

#### [Slide 114]
> Tool & Technique
4. Testing/Product Evaluations
–
Provide objective information about the quality of the product
or service under test in accordance with the project
requirements
–
Unit testing, integration testing, black-box, white-box, interface
testing, regression testing, Alpha testing, etc
5. Data Representation
–
These were explained in Manage Quality section > Tools &
Techniques
6. Meetings
–
Approved change requests review
•
All the approved change requests are reviewed to verify they
are implemented as approved

#### [Slide 115]
> Tool & Technique
6. Meetings (cont.)
–
Retrospectives/lesson learned
•
Successful elements in the project/phase
•
What could be improved
•
What to incorporate in the ongoing project and what in
future projects
•
What to add to the organization process assets.

#### [Slide 116]
> Output

#### [Slide 117]
> Output
1. Quality control measurements
– Documented results of Control Quality activities
2. Verified deliverables
– Goals of Control Quality is to verify the correctness of
deliverables.
– Deliverables are either verified or rejected.
– The verified deliverables becomes input to Validate Scope
process where they are formally accepted or rejected.

#### [Slide 118]
> Output
3. Work performance information
–
WPI is performance related data that is output to many
monitoring and controlling processes
–
This is used in Monitor & control project work for further
analysis
–
WPI will show:
•
Projects achievement against requirements.
•
Information about rejections, Reasons for the rejections.
•
Rework required.
•
Need for change in quality processes.

#### [Slide 119]
> Output
4. Change requests
– Change requests in the form of rework, repair, change to
management plan etc. are made.
Update
5. Project Management Plan
–
Quality Management Plan  can be updated
6. Project Documents
–
Issue log, Lesson learned register, Risk register, Test &
evaluation documents

#### [Slide 120]
Anthony “Tony” Robbins
“Goals are like
magnets. They’ll attract
the things that make
them come true.”

#### [Slide 121]
5. Relationship
QA vs. QC
Control Scope vs. Validate Scope

#### [Slide 122]
> Relationship between QC & QA

#### [Slide 123]
> Relationship between QC & QA

#### [Slide 124]
> Relationship between Control Quality
& Validate Scope

#### [Slide 125]
> Relationship between Control Quality
& Validate Scope

#### [Slide 126]
Albert Einstein
“Everybody is a genius.
But if you judge a fish by
its ability to climb a tree it
will live its whole life
believing that it is stupid”

#### [Slide 127]
Process Interaction

#### [Slide 128]
Summary
•
Quality Management Process
•
Definition of quality
•
Quality metrics
•
Quality Management Plan
•
Process Improvement Plan
•
Continuous improvement
•
Benchmarking
•
Process analysis
•
Quality audits
•
Design of experiments
•
Statistical sampling
•
Seven basic quality tools
•
Quality checklist
•
Prevention over inspection
 Next slide

#### [Slide 129]
Summary
•
Gold plating
•
Just in time (JIT)
•
Standard deviation
•
Total quality management
(TQM)
•
Responsibility for quality
•
Impact of poor quality
•
Cost benefit analysis
•
Cost of quality
•
Marginal analysis
•
Population
•
Sample
•
Normal distribution
•
Mutually exclusion
•
Statistical independence
•
Quality theorists
•
Quality assurance tools and
techniques

#### [Slide 130]
Next Objectives
•
Resource Management
Process
•
HR responsibilities, power of
PMs
•
Resource Management Plan
•
Staffing Management Plan
•
Recognition and reward
systems
•
Team building
•
Conflict resolution techniques
•
Team, Personnel Performance
assessment
•
Project Performance
Appraisals
•
Responsibility assignment
matrix
•
Organizational, Resource
breakdown structure
•
Resource histogram
•
Motivation theory
More …

#### [Slide 131]
Thank you

---

## PM3_09 – Chương 09: Project Resource Management (Quản lý Nguồn lực Dự án)
*Nguồn file gốc: `PM3_09_Project Resource_Management_v1.2.pdf` (156 slides)*

#### [Slide 1]
Project Resource
Management

#### [Slide 3]
Objectives
•
Resource management process
•
Resource responsibilities for project managers
•
Resource management plan
•
Recognition and reward system
•
Team building
•
Conflict resolution techniques
•
Team performance assessment
•
Issue log
•
Responsibility assignment matrix (RAM)
•
RACI chart
•
Organization breakdown structure
•
Resource breakdown structure
•
Resource histogram
•
Team charter
•
Motivation
•
Training need of team member
•
Management and leadership styles
•
Power of project manager
•
Emotional intelligence
•
Influencing
•
Problem-solving method
•
Source of conflict
•
Pre-assignment
•
Negotiation
•
Multi-criteria decision analysis
•
Colocation
•
Virtual team
•
Communications technology
•
Tuckman ladder

#### [Slide 4]
Content
1. Project Resource Management overview
2. Project Resource Management processes
• 9.1 Plan Resource Management
• 9.2 Estimate Activity Resources
• 9.3 Acquire Resources
• 9.4 Develop Team
• 9.5 Manage Team
• 9.6 Control Resources
3. Summary

#### [Slide 6]
1. Project
Resource Management overview

#### [Slide 7]
> Overview
•
Includes the processes to identify, acquire, and manage the resources needed for the
successful completion of the project.
•
Ensure that the right resources will be available to the project manager and project
team at the right time and place.

#### [Slide 8]
> Overview

#### [Slide 9]
> Key concepts
•
The project team consists of individuals with assigned roles and
responsibilities who work collectively to achieve a shared project goal
•
The project manager should be both leader and manager of the
project team.

#### [Slide 10]
> Key concepts
•
As a leader, the project manager is also responsible for proactively
developing team skills and competencies while retaining and
improving team satisfaction and motivation.
•
Physical resource management is concentrated in locating and using
the physical resources (material, equipment, and supplies, for example)
needed for successful completion of the project in an efficient and
effective way. In order to do that, organizations should have data on
resource demands (now and in the reasonable future), resource
configurations that will be required to meet those demands, and the
supply of resources

#### [Slide 11]
> Trends & Emerging Practices
• Resource management methods
– LEAN management
– Justin-time (JIT) manufacturing
– Kaizen
– Total productive maintenance (TPM)
– Theory of constraints (TOC)
• Emotional intelligence (EI)
– Inbound (e.g.,self-management and self-awareness)
– Outbound (e.g., relationship management) competencies

#### [Slide 12]
> Trends & Emerging Practices
• Self-organizing teams
– Agile approaches
– Team functions with an absence of centralized control
– PM provides the team with the environment and support needed
and trusts the team to get the job done
• Virtual teams/ distributed teams
– Not collocated at the same site
– Communication technology: email, audio conferencing, social media,
web-based meetings, and video conferencing

#### [Slide 13]
> Tailoring of Resource Management
•What is the diversity background of the team?
Diversity
•What is the physical location of team members and physical resources?
Physical location
•What special resources are needed in in the industry?
Industry-specific resources
•How will team members be acquired for the project?
•Are team resources fulltime or part-time on the project?
Acquisition of team members

#### [Slide 14]
> Tailoring of Resource Management
• How is team development managed for the project?
• Are there organizational tools to manage team
development or will new ones need to be established?
• Will the team need special training to manage diversity?
Development and management of team
• What life cycle approach will be used on the project?
Life cycle approaches

#### [Slide 15]
> Considerations for Agile/Adaptive environments
• Projects with high variability benefit
– Self-organizing teams with generalizing specialists
– Agreements for fast supply and lean methods are critical to
controlling costs and achieving the schedule
• Collaboration
– Boost  productivity
– Facilitate innovative problem solving
– Facilitate accelerated integration of distinct work activities
– Improve communication
– Increase knowledge sharing
– Provide flexibility of work assignments

#### [Slide 16]
> Processes
9.1. Plan Resource
Management
9.2. Estimate
Activity Resources
9.3. Acquire
Resources
9.4. Develop Team
9.5. Manage Team
9.6. Control
Resources

#### [Slide 17]
> Processes
Initiating
Planning
Executing
Monitoring &
Controlling
Closing
9.1. Plan Resource
Management
9.2. Estimate Activity
Resources
9.3. Acquire Resources
9.4. Develop Team
9.5. Manage Team
9.6. Control Resources

#### [Slide 18]
> Processes
Plan Resource Management
• Defining how to estimate, acquire, manage, and utilize physical and team resources.
Estimate Activity Resources
• Estimating team resources and the type and quantities of material, equipment, and supplies necessary to perform project work
Acquire Resources
• Obtaining team members, facilities, equipment, materials, supplies, and other resources necessary to complete project work
Develop Team
• Improving competencies, team member interaction, and the overall team environment to enhance project performance
Manage Team
• Tracking team member performance, providing feedback, resolving issues, and managing team changes to optimize project
performance
Control Resources
• Ensuring that the physical resources assigned and allocated to the project are available as planned, as well as monitoring the
planned versus actual use of resources, and performing corrective action as necessary

#### [Slide 19]
2. Project
Resource Management processes

#### [Slide 20]
9.1 Plan Resource Management

#### [Slide 21]
> Overview - TBD
• Identifying & documenting
– project roles,
– responsibilities,
– required skills,
– reporting relationships,
– creating a staffing engagement plan
• It establishes project organization charts, & staffing
management plan, including timetable of staff
acquisition & release

#### [Slide 22]
> Overview
• Defining how to estimate, acquire, manage, and use
team and physical resources
• The key benefit of this process is that it establishes the
approach and level of management effort needed for
managing project resources based on the type and
complexity of the project
• This process is performed once or at predefined
points in the project

#### [Slide 23]
> ITTO
Source: page 312, PMBOK 6th Edition

#### [Slide 24]
> Process Flow
Source: page 313,
PMBOK 6th Edition

#### [Slide 25]
> Input

#### [Slide 26]
> Input
.1 Project Charter
– High-level project description and requirements
– Key stakeholder list
– Summary milestones
– Preapproved financial resources
.2 Project Management Plan
– Quality management plan
– Scope baseline
(Refer to Template\3.35_Project Management Plan.doc)

#### [Slide 27]
> Input
.3 Project Document
– Project schedule: shows the timeline for needed resources
– Requirements document: dictate the type and amount of
resources needed
– Risk register: contains the threats and opportunities that
may impact to resource planning
– Stakeholder register: identifies stakeholders who have a
particular interest in or an impact on resources needed for
the project

#### [Slide 28]
> Input
.4 Enterprise Environmental Factors (EEF)
– Organizational culture and structure,
– Geographic distribution of facilities and resources,
– Existing resources competencies and availability, and
– Marketplace conditions

#### [Slide 29]
> Input
.5 Organizational Process Assets (OPA)
– Human resource policies and procedures,
– Physical resource management policies and procedures,
– Safety policies,
– Security policies,
– Templates for the resource management plan, and
– Historical information for similar projects.

#### [Slide 30]
> Tool & Technique

#### [Slide 31]
> Tool & Technique
.1 Expert Judgment
– Negotiating for the best resources
– Talent management & personnel development
– Determining the preliminary effort level needed
– Determining reporting requirements
– Estimating lead times required for acquisition, based on lessons learned
and market conditions
– Identifying risks associated with resource acquisition, retention & release
plans;
– Complying with applicable government & union regulations
– Managing sellers and the logistics effort to ensure materials & supplies
are available when needed.

#### [Slide 32]
> Tool & Technique
.2 Data Representation
– Ensure each work package has clear owner
– Each member has clear understanding of their role and responsibilities
– Three types of formats exist to document team member roles and
responsibilities:
Hierarchical
Matrix
Text-oriented

#### [Slide 33]
> Tool & Technique
.2 Data Representation (cont.)
• Hierarchical chart types
– Work breakdown Structure (WBS)
– Organizational breakdown structure (OBS)
– Resource breakdown structure

#### [Slide 34]
.2 Data Representation (cont.)
Matrix-based charts or Responsibility assignment matrix (RAM)
– It is a grid that shows project resources assigned to each work package.
– Illustrate connections between work packages & project team members
– Ensures that there
is only one person
accountable for a task
RACI stands for:
Responsible,
Accountable,
Consult
Inform)
> Tool & Technique

#### [Slide 35]
> Tool & Technique
.2 Data Representation (cont.)
• Text Oriented Formats
– Team member responsibilities that require detailed
descriptions can be specified in text-oriented formats
– Documents describes: Responsibilities, Authority,
Competencies, Qualifications.

#### [Slide 36]
> Tool & Technique - TBR
.3 Organizational Theory
• Tuckman’s team building theory

#### [Slide 37]
> Tool & Technique
.3 Organizational Theory
• Provides information regarding the way in which people,
teams, and organizational units behave
• Effective use of common techniques identified in
organizational theory can shorten the amount of time, cost,
and effort needed to create the Plan Resource Management
process outputs and improve planning efficiency.

#### [Slide 38]
> Tool & Technique
.4 Meetings
• The project team may hold meetings to plan resource
management for the project

#### [Slide 39]
> Output

#### [Slide 40]
> Output
.1 Resource management plan
– Provides guidance on how project resources should
be categorized, allocated, managed and released
– It may be divided to:
• Team management plan
• Physical resource management plan

#### [Slide 41]
> Output
.1 Resource management plan (cont)
Includes:
– Identification of resources
– Acquiring resources
– Roles and Responsibilities
• Role
• Authority
• Responsibility
• Competence
– Project organization charts
– Project team resource management
– Training
– Team development
– Resource control
– Recognition plan

#### [Slide 42]
> Output
.2 Team charter
– Establish the team values, agreements, and operating
guidelines for the team
• Team values,
• Communication guidelines,
• Decision-making criteria and process,
• Conflict resolution process,
• Meeting guidelines, and
• Team agreements.

#### [Slide 43]
> Output
.3 Project Documents Updates
– Assumption log:
• Assumptions
regard
the
availability,
logistics
requirements & location of physical resources as
well as the skill sets & availability of  team
resources.
– Risk register:
• Risk associated with team and physical resource
availability or other known resource-related risks
• Refer to Template\3.29_Risk Register.doc

#### [Slide 44]
> Summary
• TBD

#### [Slide 45]
9.2 Estimate Activity Resources

#### [Slide 46]
> Overview
• Estimating team resources and the type and quantities of
materials, equipment, and supplies necessary to perform
project work
• The key benefit of this process is that it identifies the type,
quantity, and characteristics of resources required to
complete the project
• This process is performed periodically throughout the
project as needed.

#### [Slide 47]
> Overview - TBR
• Key Factors
– Complexity
– Resource skills
– Resource availability
– History of performing
similar task
Note: estimate activity resource is
closely coordinated with the estimate
cost process (from Cost Management)

#### [Slide 48]
> ITTO
Source: page 321, PMBOK 6th Edition

#### [Slide 49]
> Process Flow

#### [Slide 50]
> Input
Source: page 321, PMBOK 6th Edition

#### [Slide 51]
> Input
.1 Project management plan
–
Resource management plan: It defines the approach to
identify the different resources needed and methods to
quantify the resources needed for each activity and
aggregates this information.
–
Scope baseline:  It identifies the project and product scope
necessary to meet the project objectives.

#### [Slide 52]
> Input
.2 Project documents
–
Activity attributes: provide the primary data source for use in
estimate team and physical resources required for each activity on
activity list (e.g: resource requirement, imposed dates, activity
location, assumption, and constraints)
Refer to Template\3.10_Activity Attributes.doc
–
Activity list: identifies the activities that will need resources
–
Assumption log: productivity factors, availability, cost estimates,
and approaches to work that will influence the nature and number
of team and physical resources.
–
Cost estimates
•
Cost of resource may impact resource selection from the
quantity and skill level perspectives
•
Refer to Template\3.19_Cost Estimating Worksheet.xls

#### [Slide 53]
> Input
.2 Project documents (cont.)
–
Resource calendars
•
Identifies working days, shifts, start and end of normal
business hour, weekend and public holiday when each
specific resource is available.
•
Details about when & how long identified project resource
will be available
•
Remember: Resource may be material, human resources,
equipment, etc.
–
Risk register
•
Risk events may impact resource selection and availability.
•
Refer to Template\3.29_Risk Register.doc

#### [Slide 54]
> Input
.3 Enterprise environmental factors
•
Resource location,
•
Resource availability,
•
Team resource skills,
•
Organizational culture,
•
Published estimating data, and
•
Marketplace conditions.
.4 Organizational process assets
•
Policies and procedures regarding staffing,
•
Policies and procedures relating to supplies and equipment, and
•
Historical information regarding types of resources used for similar
work on previous projects.

#### [Slide 55]
> Tool & Technique
Source: page 321, PMBOK 6th Edition

#### [Slide 56]
> Tool & Technique
.1 Expert judgment
–
Expertise should be considered from individuals or
groups with specialized knowledge or training in team
and physical resource planning and estimating.

#### [Slide 57]
> Tool & Technique
.2 Bottom-up estimating
–
Team and physical resources are estimated at the
activity level and then aggregated to develop the
estimates for work packages, control accounts, and
summary project levels.
–
Need to insert picture here

#### [Slide 58]
> Tool & Technique
.3 Analogous estimating
– Use information regarding resources from a previous similar
project as the basis for estimating a future project.
– It is used as quick estimating method and can be used when the
project manager can only identify a few top levels of the WBS.
.4 Parametric estimating
– Use an algorithm or a statistical relationship between historical data
and other variables to calculate resource quantities needed for an
activity, based on historical data and project parameters
– Example: If an activity needs 4,000 hours of coding and it needs to
finish it in 1 year, it will require two people to code (each doing
2,000 hours a year).

#### [Slide 59]
> Tool & Technique
.5 Data analysis
• Alternatives analysis:
oEvaluate identified options in order to select the
options or approaches to use to execute and perform
the work of the project
oMany activities have multiple options for
accomplishment
oImportant: with defined constraints

#### [Slide 60]
> Tool & Technique
.6 Project management information system (PMIS)
–
Include resource management software
–
Help plan, organize, and manage resource pool and develop
resource estimates
–
Depend on the sophistication of software, resource breakdown
structures, resource availability, resource rates and various resource
calendars can be defined to assist in optimizing resource utilization

#### [Slide 61]
> Tool & Technique
.7 Meetings
–
Plan meeting:
• Estimate the resources needed per activity
• Level of effort (LoE)
• Skill level of the team resources
• Quantity of the materials needed
–
Participants
• Project manager
• Project sponsor
• Selected project team members
• Selected stakeholders (function managers, others as needed)

#### [Slide 62]
> Output

#### [Slide 63]
> Output
Source: page 321, PMBOK 6th Edition

#### [Slide 64]
> Output
.1 Resource requirements
–
Identify the types and quantities of resources required for
each work package or activity in a work package
–
Determine the estimated resources for each work package,
each WBS branch, and the project as a whole
–
The amount of detail and the level of specificity of the
resource requirement descriptions can vary by application
area
–
Include assumptions that were made in determining which
types of resources are applied, their availability, and what
quantities are needed

#### [Slide 65]
> Output

#### [Slide 66]
> Output
.2 Basic of estimates
•
Method used to develop the estimate
•
Resources used to develop the estimate (such as information from
previous similar projects)
•
Assumptions associated with the estimate
•
Known constraints
•
Range of estimates
•
Confidence level of the estimate
•
Documentation of identified risks influencing the estimate

#### [Slide 67]
> Output
.3 Resource breakdown structure
–
Hierarchical representation of resources by
categories and types
–
Categories:
•
Labor
•
Material
•
Equipment
•
Supplies
–
Types:
•
Skill level
•
Grade level
•
Require certifications
–
Resource breakdown structure is useful for
organizing & reporting project schedule data
with resource utilization information

#### [Slide 68]
> Output

#### [Slide 69]
> Output
.4 Project document updates
–
Activity attributes: updated with the resource requirements
–
Assumption log:
•
Updated with assumptions regarding the types and
quantities of resource required
•
Any resource constraints are entered, including collective
agreements, continuous hours of operation, planned
leave, etc
–
Lesson learn register: updated with techniques  that were
efficient and effective in develop resource estimates and
information on those techniques that were not efficient and
effective

#### [Slide 70]
> Summary
TBD

#### [Slide 71]
9.3 Acquire Resources

#### [Slide 72]
> Overview
•
Obtaining team members, facilities, equipment, materials,
supplies, and other resources necessary to complete project work
•
The key benefit of this process is that it outlines and guides the
selection of resources and assigns them to their respective activities.
•
This process is performed periodically throughout the project as
needed.

#### [Slide 73]
> Key factors
•
The project manager or project team should effectively negotiate
and influence others who are in a position to provide the required
team and physical resources for the project.
•
Failure to acquire the necessary resources for the project may
affect project schedules, budgets, customer satisfaction, quality,
and risks.
•
If the team resources are not available due to constraints, the
project manager or project team may be required to assign
alternative resources, perhaps with different competencies or costs.

#### [Slide 74]
> ITTO
Source: page 328, PMBOK 6th Edition

#### [Slide 75]
> Process Flow
Source: page 329,
PMBOK 6th Edition

#### [Slide 76]
> Input
Source: page 328, PMBOK 6th Edition

#### [Slide 77]
> Input
.1 Project Management Plan
•
Resource management plan: provides guidance on how to acquire
resources for project
•
Procurement management plan: has information regarding resources that
will be acquired from outside the project
•
Cost baseline: provides the overall budget for the project activities
.2 Project Documents
•
Project schedule: shows the activities and their planned start and end
dates to help determine when the resources need to be available and
acquired
•
Resource calendars: document the time periods that each resource
needed for the project is available for the project
•
Resource requirements: identify which resource need to be acquired
•
Stakeholder register: may reveal stakeholders’ needs or expectations for
specific resources to be used on the project that need to be considered in
the Acquire Resources process

#### [Slide 78]
> Input
.3 Enterprise Environmental Factors (EEF)
•
Existing information on organizational resources including
availability, competence levels, and prior experience for team
resources and resource costs;
•
Marketplace conditions;
•
Organizational structure; and
•
Geographic locations
.4 Organizational Process Assets (OPA)
•
Policies and procedures for acquiring, allocating, and assigning resources to the
project;
•
Historical information and lessons learned repository.

#### [Slide 79]
> Tool & Technique
Source: page 328, PMBOK 6th Edition

#### [Slide 80]
> Tool & Technique
.1 Decision Making
• Multi-Criteria Decision Analysis: Criteria are developed and
used to rate or score potential resources:
– Availability
– Cost
– Ability
– Experience
– Knowledge
– Skills
– Attitude
– International factors

#### [Slide 81]
> Tool & Technique
.2 Interpersonal & Team Skills
– Negotiation:
• Functional managers
• Other project management teams
• External organization and supplier
.3 Pre-assignment
– Physical or team resources for a project are determined in
advance.
– Often define in Project Charter

#### [Slide 82]
> Tool & Technique
.4 Virtual Teams
• Groups of people with a
shared goal who fulfill
their roles with little or
no time spent meeting
face to face

#### [Slide 83]
> Tool & Technique
.4 Virtual Teams
• When team member in difference location
• Remote expertise, mobility limitation
• Difference shifts
• Reduce travel expense
• Require extra effort in communications

#### [Slide 84]
> Output
Source: page 328, PMBOK 6th Edition

#### [Slide 85]
> Output
.1 Physical Resource Assignments
– Records the material, equipment, supplies, locations, and other
physical resources that will be used during the project
.2 Project Team Assignments
– Records the team members and their role and responsibilities =>
staffing is considered complete
– Project team directory
– Memos to team members
– Names inserted into other parts of the project management plan,
such as project org. charts and schedules
Refer to Template\4.7_Team Directory.doc

#### [Slide 86]
> Output
.3 Resource Calendars
•
Person’s availability, start-end date, holidays,
•
Schedule constraints: Time zone, Work hours, Vacation time, local
holidays, commitments to other projects
.4 Change requests
•
Are processed for review and disposition through the Perform
Integrated Change Control process
.5 Project management plan updates
•
Resource management plan
•
Cost baseline

#### [Slide 87]
> Output
.6 Project documents updates
•
Lesson learned register
•
Project schedule
•
Resource breakdown structure
•
Resource requirements
•
Risk register
•
Stakeholder register
.7 Enterprise environment factors updates
•
Resource availability within the organization, and
•
Amount of the organization’s consumable resources that have been used
.8 Organizational process assets updates
•
Acquiring, assigning and allocating resources

#### [Slide 88]
Nikos Kazantzukis
“In order to succeed,
we must first believe
that we can.”

#### [Slide 89]
Summary
TBD

#### [Slide 90]
9.4 Develop Team

#### [Slide 91]
> Overview
• Improving competencies, team member interaction,
and the overall team environment to enhance project
performance.
• The key benefit of this process is that it results in
improved teamwork, enhanced interpersonal skills and
competencies, motivated employees, reduced attrition,
and improved overall project performance.
• This process is performed throughout the project.

#### [Slide 92]
> ITTO
Source: page 336, PMBOK 6th Edition

#### [Slide 93]
> Process Flow
Source: page 337,
PMBOK 6th Edition

#### [Slide 94]
> Key factors
• High team performance can be achieved by employing
these behaviors:
– Using open and effective communication,
– Creating team-building opportunities,
– Developing trust among team members,
– Managing conflicts in a constructive manner,
– Encouraging collaborative problem solving, and
– Encouraging collaborative decision making.

#### [Slide 95]
> Key factors
• Objectives of development team:
– Improving the knowledge and skills team members and increase
their ability to complete project deliverable
– Improving feeling of trust and agreement: raise morale, lower
conflict, increase teamwork
– Creating a dynamic, cohesive and collaborative team culture
– Empowering the team to participate in decision making and take
ownership

#### [Slide 96]
> Key factors
Tuckman Ladder model

#### [Slide 97]
> Inputs
Source: page 336, PMBOK 6th Edition

#### [Slide 98]
> Input
.1 Project management plan
–
Resource management plan: provides guidance on providing project team
member rewards, feedback, additional training, and disciplinary actions as a result
of team performance assessments and other forms of project team management
–
Team performance assessment criteria
.2 Project documents
–
Lessons learned register: Lessons learned earlier in the project with regard to
developing the team can be applied to later phases in the project to improve team
performance.
–
Project schedule: defines how and when to provide training to the project team
and develop the competencies required at different phases. It identifies the need for
team development strategies based on variations, if any, during the project
execution.
–
Project team assignments: identify the team and member roles and
responsibilities.

#### [Slide 99]
> Input
.2 Project documents (cont)
–
Resource calendars: identify times when the project team members can participate
in team development activities. It also helps illustrate team availability during the
entire project.
–
Team charter: is where the team operating guidelines are documented. The team
values and operating guidelines provide the structure that describes how the team
will operate together.
.3 Enterprise Environment Factors
•
Human resource management policies
•
Team member skills, competencies, and specialized knowledge
•
Geographic distribution of team members
.4 Organizational Process Assets
•
Historical
information
and
the
lessons
learned
repository

#### [Slide 100]
> Tool & Techniques
Source: page 336, PMBOK 6th Edition

#### [Slide 101]
> Tool & Technique
.1 Co-location
– Also refer to as “tight matrix”
– Place many or all of the most active
project team member in the same
physical location
– War room
.2 Virtual teams
– Online team environment
– Team can store files, use conversations threads to discuss issues,
and keep a team calendar

#### [Slide 102]
> Tool & Technique
.3 Communication technology
• Shared portal
• Video conferencing
• Audio conferencing
• Email/ chat

#### [Slide 103]
> Tool & Technique
.4 Interpersonal & Team skills
– Conflict management
– Influencing
– Motivation
– Negotiation
– Team building

#### [Slide 104]
> Tool & Technique
.4 Interpersonal & Team skills
– Motivation
• McGregor’s Theory of X and Y
• Maslow’s Hierarchy of Need
• McClelland’s Theory of Need
• Herzberg’s Two-Factor Theory of Motivation

#### [Slide 105]
> Tool & Technique
Theory X
• Stresses the importance of strict
supervision and external rewards
and penalties
• Manager adopts Authoritarian
style.
Theory Y
• Highlights the motivating role of
job satisfaction and allows scope
for workers to approach tasks
creatively.
• Manager adapts Facilitative style.
McGregor’s Theory of X and Y

#### [Slide 106]
> Tool & Technique
Maslow’s Hierarchy of Need
– Motivation theory
– All
human
needs
fall
in
a
hierarchy have 5 levels

#### [Slide 107]
> Tool & Technique
McClelland’s Theory of Need

#### [Slide 108]
> Tool & Technique
Herzberg’s Two-Factor Theory of Motivation:
– Hygiene Factors:
• Working conditions
• Salary
• Personal life
• Relationship at work
• Security
• Status
– Motivation agents:
• Responsibility
• Self-actualization
• Professional growth
• Recognition

#### [Slide 109]
> Tool & Technique
.5 Recognition and rewards
–
Be made, formally or informally, during the process of managing the project team through project
performance appraisals
–
Consider cultural differences, Recognition & Rewards are  the best forms of power. Penalty is worst
–
Money is viewed as a tangible aspect of any reward system, but intangible rewards could be
equally or even more effective
–
Team members are motivated by an opportunity to grow, accomplish, and apply their professional
skills to meet new challenges
.6 Training
–
Enhance the competencies of the project team members.
–
It can be formal or informal
•
Classroom
•
Online
•
Computer-based
•
On Job Training
•
Mentoring/ Coaching

#### [Slide 110]
> Tool & Technique
.7 Individual & team assessments
– Help project manager and project team insight into areas of
strengths and weaknesses
– Various tools such as: attitudinal surveys, specific assessments,
structured interviews, ability tests, and focus groups
Refer to Template\4.9_Team Performance Assessment.doc
.8 Meetings
– Discuss and address pertinent topics for developing the team
– Types: project orientation meetings, teambuilding meetings,
team development meetings, …

#### [Slide 111]
> Outputs
Source: page 336, PMBOK 6th Edition

#### [Slide 112]
> Output
.1 Team performance assessments
– PM team makes informal or formal assessment of the project
team’s effectiveness
– Team assessments can identify training  needs
Refer to Template\4.9_Team Performance Assessment.doc

#### [Slide 113]
> Output
.2 Change Requests
•
Carry out the Develop Team process
•
Recommendation corrective or preventive actions
•
PM needs to submit a change request and follow Perform
Integrated Change Control process
.3 Project Management Plan Updates
–
Resource management plan

#### [Slide 114]
> Output
.4 Project Document Updates
•
Lesson learn register
•
Project schedule
•
Project team assignments
•
Resource calendars
•
Team charter
.5 Enterprise Environment Factors Updates
•
Employee development plan records
•
Skill assessments
.6 Organization Process Assets Updates
–
Training requirements
–
Personal assessment

#### [Slide 115]
9.5 Manage Team

#### [Slide 116]
> Overview
• Manage Team is the process of tracking team member
performance, providing feedback, resolving issues, and
managing
team
changes
to
optimize
project
performance.
• The key benefit of this process is that it influences team
behavior, manages conflict, and resolves issues.
• This process is performed throughout the project.

#### [Slide 117]
> ITTO
Source: page 345, PMBOK 6th Edition

#### [Slide 118]
> Process Flow
Source: page 346, PMBOK 6th Edition

#### [Slide 119]
> Inputs
Source: page 345, PMBOK 6th Edition

#### [Slide 120]
> Inputs
.1 Project Management Plan
•
Resource management plan: provides guidance on how project team
resource should be managed and eventually released
.2 Project Documents
–
Issue log
–
Lessons learned register
–
Project team assignments
–
Team charter
.3 Work Performance Report
–  Includes results from schedule control, cost control, quality control
and scope validation

#### [Slide 121]
> Inputs
.4 Team performance Assessments
•
Makes formal or informal assessments of the project team’s
performance.
•
Actions can be taken to resolve issues, modify communication,
address conflict, and improve team interaction.
.5 Environment Environmental Factors
•
Human resource policies
.6 Organizational Process Assets
•
Certificates of appreciation,
•
Corporate apparel, and
•
Other organizational perquisites.

#### [Slide 122]
> Tool & Techniques
Source: page 345, PMBOK 6th Edition

#### [Slide 123]
> Tool & Technique
.1 Interpersonal & Team skills
– Conflict management
• Conflicts force a search for alternatives, need openness, not
personal, focus on present and future
• Sources of conflict:
#1: Schedule
#2: Project priority
#3: Resources
#4: Technical opinions
#5: Administrative procedures
#6: Cost
#7: Personality

#### [Slide 124]
> Tool & Technique
.1 Interpersonal & Team skills
– Conflict resolution techniques:
• Collaborating (problem-solving): the parties openly discuss differences
and try to incorporate multiple viewpoints to arrive at a consensus.
Collaboration leads to a win-win situation.
• Compromising (reconciling): involves finding solutions that bring some
degree of satisfaction to both parties. This is a lose-lose situation, since no
party gets everything. Did yon know that compromise is not the best
choice, but rather second to collaborating?
• Withdrawal (avoidance): the parties retreat or postpone a decision on a
problem. Withdrawal is not usually the best choice for resolving conflict,
though there may be situations where it is necessary.
• Smoothing (accommodating): includes making some concession, and it
emphasizes agreement rather than differences of opinion. It does not
result in a permanent or complete resolution of the conflict.
• Forcing (directing): involves pushing one viewpoint at the expense of
another. It is win-lose situation.

#### [Slide 125]
> Tool & Technique
.1 Interpersonal & Team skills
– Conflict resolution techniques:
• Collaborating (problem-solving): this technique choices as
generally best. But take more time and effort
• Compromising (reconciling): is not the best choice, but rather
second to collaborating 

#### [Slide 126]
> Tool & Technique
Conflict resolution technique examples:
Description
Type of
Resolving
"Do  it my way!"
Forcing
"Let's calm down and get the  job done!"
Smoothing
“Let  us do a little of what both of you suggest”
Compromising
“Let's deal with this issue next week"
Withdrawal
“Sandy  and Amanda, both of you want this project to cause  as  little distraction to your
departments as possible. With that in mind, I am sure we can come  to an agreement  on
the purchase of equipment  and what is best for  the project."
Smoothing
"Sandy, you say that the project should include the purchase of new computers,  and
Amanda, you say that the project can use existing equipment. I suggest we perform the
following test on the existing equipment  to determine if it needs to be replaced."
Confronting
“Let's what everyone thinks,  and try to reach a  consensus”
Collaborating

#### [Slide 127]
> Tool & Technique
.1 Interpersonal & Team skills
– Conflict resolution techniques:
• Collaborating (problem-solving): this technique choices as
generally best. But take more time and effort
• Compromising (reconciling): is not the best choice, but rather
second to collaborating 

#### [Slide 128]
> Tool & Technique
1. Interpersonal & Team skills
– Decision making:
• Focus on goals to be served,
• Follow a decision-making process,
• Study the environmental factors,
• Analyze available information,
• Stimulate team creativity, and
• Account for risk
– Emotional intelligence: is the ability
identify,
access
and
manage
the
personal emotions of oneself or other
people

#### [Slide 129]
> Tool & Technique
1.
Interpersonal & Team skills
– Influencing:
• Ability to be persuasive;
• Clearly
articulating
points
and
positions;
• High levels of active and effective
listening skills;
• Awareness of, and consideration for, the
various perspectives in any situation;
and
• Gathering
relevant
information
to
address issues and reach agreements
while maintaining mutual trust.
– Leadership: is the ability to lead a team and
inspire them to do their jobs well

#### [Slide 130]
> Tool & Technique
Management and Leadership styles:
– Directing
– Facilitating
– Coaching
– Supporting
– Influencing
– Delegating
– Consultative
– Consensus
– Democratic/ participative
– Bureaucratic
– Analytical
– Charismatic
– Autocratic
– Consultative-autocratic
– Laissez-faire
– Driver

#### [Slide 131]
> Tool & Technique
A Project Manager may yield authority over the project team in one of the following ways:
– Formal (Legitimate) - Power due to Project Managers position
– Reward – Power stems from giving rewards.
– Penalty (Coercive) – Power due to afraid of the power the Project Manager holds.
– Expert (Technical) – Comes from being technical or project management expert.
– Referent – Power of charisma and fame. Make another person liking/respecting the
Project Manager.
The best forms of power: EXPERT and REWARD.
Earned on your own: EXPERT
The worst choice: PENALTY
Derived from position in the company: FORMAL, REWARD and PENALTY.

#### [Slide 132]
> Tool & Technique
.2 Project management information system (PMIS)
– Resource management software
– Scheduling software
• Manage & coordinate team members across project
activities

#### [Slide 133]
> Outputs
Source: page 345, PMBOK 6th Edition

#### [Slide 134]
> Outputs
.1 Change Requests
–
Refer to Template\4.3_Change Request.doc
.2 Project management updates
–
Resource management plan
–
Schedule baseline
–
Cost baseline
.3 Project documents updates
–
Issue log
–
Lesson learn register
–
Project team assignments
.4 Enterprise environment factors updates
–
Input to organization performance appraisals
–
Personnel skill

#### [Slide 135]
9.6 Control Resources

#### [Slide 136]
> Overview
• Ensuring that the physical resources assigned and
allocated to the project are available as planned, as well
as monitoring the planned versus actual utilization of
resources and taking corrective action as necessary.
• The key benefit of this process is ensuring that the
assigned resources are available to the project at the
right time and in the right place and are released when
no longer needed.
• This process is performed throughout the project.

#### [Slide 137]
> Overview
Control Resources is concerned with:
– Monitoring resource expenditures,
– Identifying and dealing with resource shortage/surplus in a timely manner,
– Ensuring that resources are used and released according to the plan and
project needs,
– Informing appropriate stakeholders if any issues arise with relevant
resources,
– Influencing the factors that can create resources utilization change, and
– Managing the actual changes as they occur.
Any changes needed to the schedule or cost baselines can be approved
only through the Perform Integrated Change Control process

#### [Slide 138]
> ITTO
Source: page 352, PMBOK 6th Edition

#### [Slide 139]
> Process Flow
Source: page 353,
PMBOK 6th Edition

#### [Slide 140]
> Inputs
Source: page 352, PMBOK 6th Edition

#### [Slide 141]
> Input
.1 Project Management Plan
–
Resource management plan: how physical resources should be used,
controlled, and eventually released
.2 Project Documents
–
Issue log
–
Lessons learned register
–
Physical resource assignments
–
Project schedule
–
Resource breakdown structure
–
Resource requirements
–
Risk register

#### [Slide 142]
> Input
.3 Work Performance Data
–
Data on project status such as the number and type of resources that
have been used
.4 Agreements
– Made within the context of the project are the basic of all resources external to
the organization and should define procedures when new, unplanned resource
are needed or when issues arise with current resources
.5 Organizational Process Assets
–
Policies regarding resource control and assignment
–
Escalation procedures for handling issues within the performing
organization
–
Lessons learned repository from previous similar projects

#### [Slide 143]
> Tool & Techniques
Source: page 352, PMBOK 6th Edition

#### [Slide 144]
> Tool & Technique
.1 Data analysis
– Alternative analysis:
• Many schedule activities have alternative methods of
accomplishment
• Analyze focus on:
Various level of resource capability or skills
Different size or type of machines
Different tools (hand versus automated)
Make – rent – or buy decisions regarding the
resource

#### [Slide 145]
> Tool & Technique
.1 Data analysis (cont.)
– Cost-benefit analysis:
• Determine the best corrective action in terms of cost in
case of project deviations
– Performance reviews:
• Measure, compare, and analyze planned resource
utilization to actual resource utilization
– Trend analysis:
• Determine the resources needed at upcoming stages of
the project based on current performance information

#### [Slide 146]
> Tool & Techniques
Re-Check
•Problem fixed or
not?
Solve
•Choose the
suitable solution
Analyze
•Find root-cause
Investigate
•Collect data
Define
•Break problem to
smaller,
manageable
problems
Identify
•Identify specific
problem
.2 Problem solving

#### [Slide 147]
> Tool & Technique
.3 Interpersonal & Team skills
– Negotiation
– Influencing
.4 Project management information systems (PMIS)
– Resource management software
– Scheduling software
• Ensure that the right resources are working on the right activities at
the right time and place

#### [Slide 148]
> Outputs
Source: page 352, PMBOK 6th Edition

#### [Slide 149]
> Output
.1 Work performance Information
– Includes information on HOW the project work is progressing by comparing
resources requirements and resource allocation to resource utilization
across the project activities
– This comparison can show gaps in resource availability that need to be
addressed
.2 Change Requests
– Refer to Template\4.3_Change Request.doc
.3 Project management plan update
– Resource management plan
– Schedule baseline
– Cost baseline

#### [Slide 150]
> Output
.4 Project documents updates
– Assumption log
– Issue log
– Lesson learn register
– Physical resource requirement
– Resource breakdown structure
– Risk register

#### [Slide 151]
Albert Einstein
“Everybody is a genius.
But if you judge a fish by
its ability to climb a tree it
will live its whole life
believing that it is stupid”

#### [Slide 152]
Summary
•
"Resources" refers to more than just human resources; it also includes materials,
equipment, supplies, and anything else needed to complete the project.
•
Creating a recognition and reward system is an important resource management
function, and such systems are a required part of project management
•
The project manager is responsible for improving the competencies of team members so
they are able to perform the work on the project most effectively.
•
The project manager's resource management activities are formal and require
documentation.
•
There should be clear roles and responsibilities on the project.

#### [Slide 153]
Thank you

#### [Slide 154]
Back-Up

#### [Slide 155]
> Key concepts & PMI’s philosophy
• Halo effect
– The assumption that because the person is good at technical, he will
be good as a project manager
• Arbitration
– A method to resolve conflict. A neutral party hears and resolve a
dispute
• Perquisites (Perks)
– Some employees receives special rewards e.g. parking spaces, corner
offices, executive dining
• Training is usually paid for by the organization, not project

#### [Slide 156]
> Key concepts & PMI’s philosophy
• Fringe Benefits
– Standard benefits formally given to all employees, such as insurance,
education benefits and profit benefits
• PM responsibilities
– Negotiate with resource manager for optimal available resources
– Make sure all roles and responsibilities on the project are clearly assigned
– Understand team members’ needs for training related to their work on the
project, and make sure they get the training
– Create recognition & rewards system
– Form the team as an effective group
– Proactively develop team skills and competencies while retaining and
improving team satisfaction and motivation.

---

## PM3_10 – Chương 10: Project Communication Management (Quản lý Truyền thông Dự án)
*Nguồn file gốc: `PM3_10.Project_Communication_Management_v1.1.pdf` (93 slides)*

#### [Slide 1]
Project Communication
Management

#### [Slide 3]
Objectives
•
Communications management process
•
Communications management plan
•
Flow of communication
•
Communication types
–
Formal/informal written
–
Formal/informal verbal
•
Communication models
–
Interactive
–
Noise
–
Effective communication
–
Nonverbal
–
Verbal
–
Active listening
–
Effective listening
–
Feedback
•
Communications technology
•
Communication methods
–
Interactive communication
–
Push communication
–
Pull communication
•
Meetings
•
Communication channels
•
Project reporting
–
What should be reported
–
Types of reports
•
Communication blockers
•
Monitoring communications

#### [Slide 4]
Content
1. Project Communication Management overview
2. Project Communication Management processes
•
10.1 Plan Communication Management
•
10.2 Manage Communications
•
10.3 Monitor Communications
3. Summary

#### [Slide 6]
1. Project Communication
Management overview

#### [Slide 7]
> Overview
• 90% of project management time is spent in
communicating
• 50% of communication is non-verbal
• Project communication skills
–
Listening
Questioning
–
Educating
Persuading
–
Fact-Finding
Setting Expectations
–
Motivating
Coaching
–
Resolving Conflict
Summarizing
–
Negotiating

#### [Slide 8]
> Overview
• Includes the processes necessary to ensure that the
information needs of the project and its stakeholders are
met through development of artifacts and implementation
of activities designed to achieve effective information
exchange.
• Project Communications Management consists of two parts:
– The first part is developing a strategy to ensure communication is
effective for stakeholders.
– The second part is carrying out the activities necessary to
implement the communication strategy.

#### [Slide 9]
> Overview
Information is exchanged by many mechanisms:
– Written form: either physical or electronic
– Spoken: either face-to-face or remote
– Formal or informal: as in formal papers or social media
– Through gestures: tone of voice and facial expressions
– Through media: pictures, actions or even just the
choice of words
– Choice of words: the is often more than one word to
express an idea

#### [Slide 10]
> Overview
Communication activities have many dimensions :
– Internal/ External
– Formal/ Informal
– Hierarchical focus :
• Upward
• Downward
• Horizontal
– Official/ Unofficial
– Written/ Oral

#### [Slide 11]
> Overview
5Cs of written communications:
– Correct grammar and spelling
– Concise expression and elimination of excess word
– Clear purpose and expression directed to the needs of
the reader
– Coherent logical flow of ideas
– Controlling flow of words and ideas

#### [Slide 12]
> Overview
Communication skills
– Listening actively
– Awareness of cultural and personal differences
– Identifying, setting, and managing stakeholder expectations
– Enhancement of skills
Persuading
Motivating
Coaching
Negotiating
Resolving conflict

#### [Slide 13]
> Overview
Effective communication:
– Clarity on the purpose of the communication
– Understanding as much as possible about the receiver of the
communications, meeting needs, and preferences;
– Monitoring and measuring the effectiveness of the communications

#### [Slide 14]
> Overview

#### [Slide 15]
> Key concepts & PMI’s philosophy
• It don't wait to communication good/ bad news
• The sender has the responsibility to ensure the receiver
correctly understand the message
• It’s very important to the ultimate success of the project
• The project manager spends 90% of his time in
communication
• The quality of your project is the quality of your
communication

#### [Slide 16]
> Key concepts & PMI’s philosophy
• Project manager is primarily responsible for
communication
• Major source of problems in projects arise due to poor
communication
• Communication may be a mixture of formal and informal,
written and verbal, but it is always proactive and
thorough
• Project manager shall emphasize on communications
which will result in positive outcomes rather than
information dumping

#### [Slide 17]
> Trends & Emerging Practices
• Inclusion of stakeholders in project reviews
– Regular and timely reviews of stakeholder community
• Inclusion of stakeholders in project meetings
– Often include short, daily standup meetings achievements and
issues of the previous day, and plans for the current day’s work
• Increased use of social computing
– Social media services, personal devices
• Multifaceted approaches to communication
– Communicate to stakeholders from different generations and
cultures

#### [Slide 18]
> Tailoring Considerations
• Are the stakeholders internal or external to the organization, or both?
Stakeholders
• What is the physical location of team members?
• Is the team colocated?
• Is the team in the same geographical area?
• Is the team distributed across multiple time zones?
Physical location
• What technology is available to develop, record, transmit, retrieve, track, and store communication
artifacts?
• What technologies are most appropriate and cost effective for communicating to stakeholders?
Communications technology

#### [Slide 19]
> Tailoring Considerations
• Language is a main factor to consider in communication activities. Is one
language used?
• Or are many languages used?
• Have allowances been made to adjust to the complexity of team members
from diverse language groups?
Language
• Does the organization have a formal knowledge management repository?
• Is the repository used?
Knowledge management

#### [Slide 20]
> Considerations for Agile/Adaptive Environments
• Motivate streamlining team member access to
information
• Frequent team checkpoints
• Colocation team members as much as possible
• Post project artifacts in a transparent fashion &
hold regular stakeholder reviews

#### [Slide 21]
> Processes
10.1 Plan
Communication
Management
10.2 Manage
Communications
10.3 Monitor
Communications

#### [Slide 22]
> Processes
Initiating
Planning
Executing
Monitoring &
Controlling
Closing
10.1 Plan
Communication
Management
10.2 Management
Communications
10.3 Monitor
Communications

#### [Slide 23]
2. Project Communication
Management processes

#### [Slide 24]
10.1 Plan Communication
Management

#### [Slide 25]
> Overview
• Developing an appropriate approach & plan for project
communications based on stakeholder’s information
needs & requirements, & available organizational assets
• It identifies & documents approach to communicate
most effectively & efficiently with stakeholders
– Effective communication
– Efficient communication
• What and when to communicate is important.
• It must be seriously planned in the early phases of the
project.

#### [Slide 26]
> Overview
• Inadequate communication
planning leads to
– Delay in message delivery
– Communication of information to
wrong audience
– Insufficient communication to
stakeholders
– Misunderstanding or
misinterpretation of message
communicated

#### [Slide 27]
> Overview
Information needs & methods of distribution may vary widely.
Following are the Important considerations:
– Who needs what information
– Who is Authorized to share
– When they will need information
– Where the information should be stored
– What format information should be used
– How the information can be retrieved
– Cultural considerations

#### [Slide 28]
> ITTO
Source: page 366, PMBOK 6th Edition

#### [Slide 29]
> Process Flow
Source: page 367,
PMBOK 6th Edition

#### [Slide 30]
> Inputs
Source: page 366, PMBOK 6th Edition

#### [Slide 31]
> Input
.1 Project Charter
–
Stakeholder list
–
Roles and responsibilities of the stakeholders
.2 Project Management Plan
–
Resource management plan: Provides guidance on how team resources will be categorized,
allocated, managed, and released. Team members and groups may have communication
requirements that should be identified in the communications management plan
–
Stakeholder engagement plan: identifies the management strategies required to effectively
engage stakeholders. These strategies are often fulfilled via communications.
–
How project will be executed, monitored and controlled (Refer to Template\3.35_Project
Management Plan.doc)
.3 Project Documents
–
Requirements documentation: can include project stakeholder communications.
–
Stakeholder register: is used to plan communications activities with stakeholders.

#### [Slide 32]
> Input
.4 Enterprise Environmental Factors (EEF)
– Organizational culture, political climate, and governance framework;
– Personnel administration policies;
– Stakeholder risk thresholds;
– Established communication channels, tools, and systems;
– Global, regional, or local trends, practices, or habits; and
– Geographic distribution of facilities and resources.
.5 Organizational Process Assets (OPA)
–
Organizational policies and procedures for social media, ethics, and security;
–
Organizational policies and procedures for issue, risk, change, and data management;
–
Organizational communication requirements;
–
Standardized guidelines for development, exchange, storage, and retrieval of
information;
–
Historical information and lessons learned repository; and
–
Stakeholder and communications data and information from previous projects.

#### [Slide 33]
> Tool & Techniques
Source: page 366, PMBOK 6th Edition

#### [Slide 34]
> Tool & Technique
.1 Expert Judgment
– Politics and power structures in the organization;
– Environment and culture of the organization and other customer
organizations;
– Organizational change management approach and practices;
– Industry or type of project deliverables;
– Organizational communications technologies;
– Organizational
policies
and
procedures
regarding
legal
requirements of corporate communications;
– Organizational policies and procedures regarding security; and
– Stakeholders, including customers or sponsors.

#### [Slide 35]
> Tool & Technique
.2 Communication Requirements Analysis
–
Determines the information needs of the project stakeholders. These requirements are defined by
combining the type and format of information needed with an analysis of the value of that
information.
–
Sources:
•
Stakeholder information and communication requirements from within the stakeholder register
and stakeholder engagement plan;
•
Number of potential communication channels or paths, including one-to-one, one-to-many,
and many-to-many communications;
•
Organizational charts;
•
Project organization and stakeholder responsibility, relationships, and interdependencies;
•
Development approach;
•
Disciplines, departments, and specialties involved in the project;
•
Logistics of how many persons will be involved with the project and at which locations;
•
Internal information needs (e.g., when communicating within organizations);
•
External information needs (e.g., when communicating with the media, public, or contractors);
and
•
Legal requirements.

#### [Slide 36]
> Tool & Technique - TBR
2. Communication Requirements Analysis
(cont.)
• Communication Channels
– With each added stakeholder, communication
needs can grow rapidly
– Communication Channel Formula:
[N(N-1)]/2
Where N: No. of peoples in team

#### [Slide 37]
> Tool & Technique
3. Communication Technology
– It is used to transfer information among Project
stakeholders.
– Factors affect choice of comm. Technology
• Urgency of the need for information
• Availability of Technology
• Ease of use
• Project environment
• Sensitivity & confidentiality of the Data

#### [Slide 38]
> Tool & Technique
.4 Communication Models
• Basic sender/ receiver communication model:
– Describes communication as a process and consist of two parties,
define as the sender and receiver.
– Sequence of steps:
• Encode
• Transmit message
• Decode

#### [Slide 39]
> Tool & Technique
Sender/ Receiver responsibilities:
• Sender Responsibility
– Ensure Information communicated is clear & complete
– Confirm the communication is correctly understood
– Sender need to be aware of below communication factors: Nonverbal
(Body language); Para lingual; Words
• Receiver Responsibility
– Ensure Information is received in entirety
– Understood correctly
– Acknowledged and responded appropriately

#### [Slide 40]
> Tool & Technique
.4 Communication Models (cnt)
• Interactive communication model:
– describes communication as a process consisting of two parties, the
sender and receiver, but recognizes the need to ensure that the
message has been understood.
– The additional steps in an interactive communication model are:
• Acknowledge
• Feedback/ response

#### [Slide 41]
> Tool & Technique

#### [Slide 42]
> Tool & Technique
.5 Communication Methods
• There are several communication methods that are used to
share information among project stakeholders
Interactive
• Between 2 or more
parties
• Multi directional
• Most efficient way
Push
• Sent to specific
recipients
• Distributed
• Not sure
understood?
Pull
• Used for large
volume
• Large audiences
• Recipient to access
contents at own
discretion

#### [Slide 43]
> Tool & Technique
.5 Communication Methods

#### [Slide 44]
> Tool & Technique
.5 Communication Method (cont.)
•
Interpersonal communication. Information is exchanged between
individuals, typically face-to-face.
•
Small group communication. Occurs within groups of around three to
six people.
•
Public communication. A single speaker addressing a group of people.
•
Mass communication. There is a minimal connection between the
person or group sending the message and the large, sometimes
anonymous groups for whom the information is intended.
•
Networks and social computing communication. Supports emerging
communication trends of many-to-many supported by social computing
technology and media.

#### [Slide 45]
> Tool & Technique
.6 Interpersonal & Team Skills
•
Communication styles assessment
– Assess communication styles and identify the preferred
communication method, format, and content for planned
communication activities
•
Political awareness
– Plan communications based on the project environment as well as the
organization’s political environment
•
Cultural awareness
– Understanding of the differences between individuals, groups, and
organizations and adapting the project’s communication strategy in
the context of these differences

#### [Slide 46]
> Tool & Technique
.7 Data Representation
• Stakeholder engagement assessment matrix
– Displays gaps between current and desired engagement levels
of individual stakeholders
– C: current engagement level
– D: desired engagement level

#### [Slide 47]
> Tool & Technique
.8 Meeting
• Planning session is
commonly facilitated
through meetings, which
may be conducted face to
face or online and in
different locations, such as
the project site or the
customer’s site

#### [Slide 48]
> Outputs
Source: page 366, PMBOK 6th Edition

#### [Slide 49]
> Output
.1 Communication management plan
• How project communications will be planed, structured,
implemented and monitored for effectiveness
• Includes guidelines and templates for project status
meeting, project team meeting, e-meetings and email
messages.
Refer to Template\3.27_Communications Management Plan.doc

#### [Slide 50]
> Output
.2 Project Management Plan Updates
– Stakeholder engagement plan
•
Reflect any processes, procedures, tools, or techniques that
affect the engagement of stakeholders in project decisions
and execution
.3 Project Documents Updates
– Project schedule: updated to reflect communication activities
– Stakeholder register: updated to reflect communication plan

#### [Slide 51]
LEE IACOCCA
“You can have brilliant
ideas, but if you can’t
get them across, your
ideas won’t get you
anywhere”

#### [Slide 52]
10.2 Manage Communications

#### [Slide 53]
> Overview
• Manage Communications is the process of ensuring
timely and appropriate collection, creation, distribution,
storage, retrieval, management, monitoring, and the
ultimate disposition of project information.
• The key benefit of this process is that it enables an
efficient and effective information flow between the
project team and the stakeholders.
• This process is performed throughout the project.

#### [Slide 54]
> Overview
• The Manage Communications process identifies all
aspects of effective communication, including choice of
appropriate technologies, methods, and techniques.
• In addition, it should allow for flexibility in the
communications activities, allowing adjustments in the
methods and techniques to accommodate the changing
needs of stakeholders and the project.

#### [Slide 55]
> Overview
• Techniques & Consideration for effective communications
Management:
– Sender & Receiver model
– Choice of Media
– Writing style
– Meeting management
– Presentation
– Facilitation
– Active listening

#### [Slide 56]
> ITTO
Source: page 379, PMBOK 6th Edition

#### [Slide 57]
> Process Flow
Source: page 366,
PMBOK 6th Edition

#### [Slide 58]
> Inputs
Source: page 379, PMBOK 6th Edition

#### [Slide 59]
> Input
.1 Project Management Plan
–
Resource Management Plan: describes the communications
that are needed for management of team or physical resources
–
Communication Management Plan: describes how project
communications will be planned, structured, monitored, and
controlled
–
Stakeholder Engagement Plan: describes how stakeholders
will be engaged through appropriate communication strategies

#### [Slide 60]
> Input
.2 Project Documents
–
Change log: is used to communicate changes and approved, deferred, and
rejected change requests to the impacted stakeholders.
–
Issue log: information about issues is communicated to impacted
stakeholders.
–
Lessons learned register: lessons learned earlier in the project with regard
to managing communications can be applied to later phases in the project
to improve the efficiency and effectiveness of communications and the
communication process.
–
Quality report: information in the quality report includes quality issues,
project and product improvements, and process improvements.
–
Risk report: presents information on sources of overall project risk,
together with summary information on identified individual project risks.
–
Stakeholder register: identifies the individuals, groups, or organizations
that will need various types of information

#### [Slide 61]
> Input
.3 Work Performance Reports
–
Project performance and status information
.4 Enterprise Environmental Factors (EEF)
– Organizational culture, political climate, and governance
framework;
– Personnel administration policies;
– Stakeholder risk thresholds;
– Established communication channels, tools, and systems;
– Global, regional, or local trends and practices or habits; and
– Geographic distribution of facilities and resources.

#### [Slide 62]
> Input
.5 Organizational Process Assets (OPA)
– Corporate policies and procedures for social media, ethics, and
security;
– Corporate policies and procedures for issue, risk, change, and
data management;
– Organizational communication requirements;
– Standardized guidelines for development, exchange, storage,
and retrieval of information
– Historical information from previous projects, including the
lessons learned repository.

#### [Slide 63]
> Tool & Techniques
Source: page 379, PMBOK 6th Edition

#### [Slide 64]
> Tool & Technique
.1 Communication Technology
Factors that influence the technology include whether the team
is collocated, the confidentiality of any information that needs to
be shared, resources available to the team members, and how the
organization’s culture influences the way in which meetings and
discussions are normally conducted.
.2 Communication Methods
The choice of communication methods should allow flexibility
in the event that the membership of the stakeholder community
changes or their needs and expectations change.

#### [Slide 65]
> Tool & Technique
.3 Communication Skills
–
Communication competence: is a combination of tailored communication
skills that considers factors such as clarity of purpose in key messages,
effective relationships and information sharing, and leadership behaviors.
–
Feedback: is information about reactions to communications, a deliverable, or
a situation.
–
Nonverbal: includes appropriate body language to transmit meaning through
gestures, tone of voice, and facial expressions.
–
Presentations: is the formal delivery of information and/or documentation.
.4 Project Management Information System
–
Electronic project management tools
–
Electronic communications management
–
Social media management

#### [Slide 66]
> Tool & Technique
.5 Project Reporting
– Is the act of collecting and distributing project information.
– Is distributed to many groups of stakeholders and should be
adapted to provide information at an appropriate level, format,
and detail for each type of stakeholder.

#### [Slide 67]
> Tool & Technique
.5 Project Reporting
Status report
Progress report
Trend report
Forecasting report
Variance report
Earned value report
Lessons learned documentation

#### [Slide 68]
> Tool & Technique
.6 Interpersonal & Team Skills
–
Active listening
–
Conflict management
–
Cultural awareness
–
Meeting management
•
Prepare & distribute the agenda stating the objectives of the meeting.
•
Ensure the meetings start and finish at the published time.
•
Ensure the appropriate participants are invited and attend.
•
Stay on topic.
•
Manage expectations, issues, and conflicts during the meeting.
•
Record all actions and those who have been allocated the responsibility for completing the
action.
–
Networking
–
Political awareness
.7 Meetings
–
Supports the actions defined in the communication strategy and communications plan

#### [Slide 69]
> Outputs
Source: page 379, PMBOK 6th Edition

#### [Slide 70]
> Output
.1 Project Communications
–
Performance reports
•
Status report
•
Progress report
•
Trend report
•
Forecasts
•
Variance report
–
Deliverables status
–
Schedule progress
–
Cost incurred
–
Presentation
–
Other information required by stakeholders

#### [Slide 71]
> Output
.2 Project management plan updates
– Communications management plan: when changes are made to the
project communications approach as a result of this process, these
changes are reflected in the project communications plan.
– Stakeholder
engagement
plan:
stakeholder
communication
requirements and agreed-upon communications strategies are updated
as a result of this process.
.3 Project documents updates
–
Issue Log
–
Lesson learned register
–
Project schedule
–
Risk register
–
Stakeholder register

#### [Slide 72]
> Output
.4 Organization Process Assets updates
–
Project records
•
Correspondence
•
Memos
•
Meeting minutes
•
Other documents used on the project
–
Plan and ad-hoc project reports and presentations

#### [Slide 73]
10.3 Monitor Communications

#### [Slide 74]
> Overview
•
Ensuring the information needs of the project and its stakeholders
are met.
•
The key benefit of this process is the optimal information flow as
defined in the communications management plan and the
stakeholder engagement plan.
•
This process is performed throughout the project.

#### [Slide 75]
> ITTO
Source: page 388, PMBOK 6th Edition

#### [Slide 76]
> Process Flow
Source: page 389,
PMBOK 6th Edition

#### [Slide 77]
> Inputs
Source: page 388, PMBOK 6th Edition

#### [Slide 78]
> Input
.1 Project Management Plan
– Resource management plan: can be used to understand the
actual
project
organization
and
any
changes
through
understanding of roles and responsibilities and the project
organization charts.
– Communications management plan: contains the current plan
for collecting, creating, and distributing information in a timely
manner. It identifies the team members, stakeholders, and the
work involved in the communication process.
– Stakeholder engagement plan: identifies the communication
strategies that are planned to engage stakeholders.

#### [Slide 79]
> Input
.2 Project documents
– Issue log: provides the project’s history, a record of stakeholder
engagement issues, and how they were resolved.
– Lessons learned register: lessons learned earlier in the project
can be applied to later phases in the project to improve
communication effectiveness.
– Project
communications:
provides
information
about
communications that have been distributed

#### [Slide 80]
> Input
.3 Work performance data
– Contains data on the types and quantities of communications
.4 Enterprise environment factors
– Organizational culture, political climate, and governance
framework;
– Established communication channels, tools, and systems;
– Global, regional, or local trends, practices, or habits; and
– Geographic distribution of facilities and resources.

#### [Slide 81]
> Input
.5 Organizational process assets
– Corporate policies and procedures for social media, ethics, and
security;
– Organizational communication requirements;
– Standardized guidelines for development, exchange, storage, and
retrieval of information;
– Historical information and lessons learned repository from previous
projects; and
– Stakeholder and communications data and information from
previous projects.

#### [Slide 82]
> Tool & Techniques
Source: page 388, PMBOK 6th Edition

#### [Slide 83]
> Tool & Technique
.1 Expert Judgment
.2 Project Management Information System (PMIS)
– Provides set of standard tools for project manager to capture,
store & distribute information (Cost, schedule, progress and
performance)
– Also, helps in Reports consolidation & Reports distribution
– Examples: Microsoft Project, FI 2.0

#### [Slide 84]
> Tool & Technique
.3 Data Representation
– Stakeholder engagement assessment matrix can provide
information about the effectiveness of the communications
activities.
– This is achieved by reviewing changes between desired and
current engagement and adjusting communication as necessary
4. Interpersonal & Team Skills
– Observation/ conversation enables the project manager to
identify issues within the team, conflicts between people, or
individual performance issues

#### [Slide 85]
> Tool & Technique
.5 Meeting
– Rule of meeting
• Before the meeting
• During the meeting
• After the meeting

#### [Slide 86]
> Outputs
Source: page 388, PMBOK 6th Edition

#### [Slide 87]
> Output
.1 Work Performance Information
–
Includes information on how project communication is performing
by comparing the communications that were implemented
compared to those that were planned.
–
It also considers feedback on communications, such as survey
results on communication effectiveness.
.2 Change Request
–
Revision of stakeholder communication requirements, including
stakeholders’ information distribution, content or format, and
distribution method; and
–
New procedures to eliminate bottlenecks.
–
Refer to Template\4.3_Change Request.doc

#### [Slide 88]
> Output
.3 Project documents updates
–
Issue log: may be updated with new information on issues raised,
their progress, and resolution.
–
Lessons learned register: may be updated with causes of issues,
reasons behind the corrective actions chosen, and other
communication lessons learned as appropriate.
–
Stakeholder register: may be updated with revised stakeholder
communication requirements.

#### [Slide 89]
Process Interaction

#### [Slide 90]
Summary
•
Communication management
process
•
Communication management
plan
•
Performance reporting
– Status report
– Progress report
– Trend report
– Forecasting report
– Variance report
– Earned value report
– Lessons learned documentation
•
Communication models
– Effective communication
– Nonverbal
– Paralingual
– Active listening
– Feedback
– Noise
•
Communication types
– Formal/Informal written
– Formal/Informal verbal
 Next slide

#### [Slide 91]
Summary
• Communication technology
• Communication channels
• Communication methods
– Interactive communication
– Push communication
– Pull communication
• Control of communications
• Rules for meeting
• Communication blockers

#### [Slide 92]
Thank you

#### [Slide 93]
Relaxing …

---

## PM3_11 – Chương 11: Project Risk Management (Quản lý Rủi ro Dự án)
*Nguồn file gốc: `PM3_11.Project Risk Management_v1.1.pptx` (207 slides)*

#### [Slide 1]
Project Risk Management

#### [Slide 3]
Objectives
Definition of risk management
Risk management process
Threats
Opportunities
Risk factors
Risk appetite
Risk threshold
Risk averse
Inputs to risk management
Risk register
Risk management plan
Risk report
Risk categories
Risk breakdown structure (RBS)
Overall project risk
Individual project risk
Types of risk
Probability and impact matrix
Risk urgency assessment
Risk response strategies
 Next slide

#### [Slide 4]
Objectives
Residual risks
Contingency plans
Fallback plans
Risk owner
Secondary risks
Risk trigger
Workarounds
Reserve analysis
Risk reviews
Risk audits
Simulation
Checklist analysis
Assumption and constraint analysis
Docurnentat1on reviews
Risk data quality assessment
Prompt list
Monte Carlo analysis
SWOT analysis
Sensitivity analysis
Decision tree
Expected value
Expected monetary value
Common risk management mistakes
Representations of risk uncertainty

#### [Slide 5]
Content
Project Risk Management overview
Project Risk Management processes
11.1 Plan Risk Management
11.2 Identify Risks
11.3 Perform Qualitative Risk Analysis
11.4 Perform Quantitative Risk Analysis
11.5 Plan Risk Responses
11.6 Implement Risk Responses
11.7 Monitor Risks
Summary

#### [Slide 7]
1. Project RiskManagement overview

#### [Slide 8]
> Overview
It Includes the processes of conducting the Risk Management planning, identification, analysis, response planning, & controlling risk on a projects
Goal of risk management is to be more proactive & less reactive
Goal of project risk management are to increase the likelihood and impact of positive events, and decrease the likelihood and impact of negative events in the project
Plan
Identify
Analyze
Respond
Control

#### [Slide 9]
> Overview
What is a Risk?
Risk is an uncertain event or condition that if occurs, has a positive or negative effect on one or more project objectives such as scope, schedule, cost and quality

#### [Slide 10]
> Overview
Example
Family going on a Vacation; Hit by a risk, how they will respond in absence of risk planning or with plan in hand.
Family going on Vacation => Car without fuel => Tire Puncture

#### [Slide 11]
> Overview
Example
Risk Planning
Family discuss risks & plan it
Identify Risk
Car Breakdown		- Lost key
Accident				- Change in weather (Rain)
Out of Fuel
Analyze Qualitative
Analyze Quantitative

#### [Slide 12]
> Overview
Example (cont.)
Risk/ Respond: With Proper Risk planning & response in place, family is enjoying vacation
Risk
Response
Owner
Car breakdown
Prepare Garage list
 Call garage & get Tire Replaced
Father
Out of fuel
Prepare Gas-station list
 Get Fuel from nearby Gas-Station
Mother
Rain
Plan indoor activities
Son

#### [Slide 13]
> Overview - TBDelete
Type of risks
Pure Risk (hazard)
Risk with potential loss only
Ex. Fire, theft, personal injury
Business Risk (speculative risk)
Risk with potential loss or gain
Ex. A new hardware costs less (or more) than you budgeted for!

#### [Slide 14]
> Overview
Why risk management?
A PM work should not focus on dealing with problems; it should focus on preventing them.
How would it feel to say: "No problem! We anticipated this, and we have a plan in place that will resolve it.
Performing risk management helps prevent many problems & helps make other problems less likely
Failure of PM to assess project risks is a major cause of project’s failure

#### [Slide 15]
> Overview
Why risk management? (cont.)
A negative project risk that has occurred is considered an issue
Risks with negative consequences are called threats
Risks with positive consequences are called opportunities
Yes, risk can be good! Stop thinking of risk as bad, & start thinking in terms of opportunities!
Anticipate problems thereby making you proactive then reactive
Minimize project surprises

#### [Slide 16]
> Overview
Source: page 396, PMBOK 6th Edition

#### [Slide 17]
> Key concepts
Two level of risk in project: Individual project risk, Overall project risk
Project Risk Management processes address both levels:
Individual project risk is an uncertain event or condition that, if it occurs, has a positive or negative effect on one or more project objectives.
Overall project risk is the effect of uncertainty on the project as a whole, arising from all sources of uncertainty including individual risks, representing the exposure of stakeholders to the implications of variations in project outcome, both positive and negative.

#### [Slide 18]
> PMI’s philosophy
Risk can be positive or Negative
PM has to constantly monitor risks & responds it
Risk may change during course of project lifecycle
Changes may result in closing risk or open up new Risks
Risk Planning is iterative process
It should be initiated early in the project lifecycle
Unplanned response (workaround)
It is a response to a threat that has occurred, for which a prior response had not been planned or was not effective

#### [Slide 19]
> Trends & Emerging Practices
Non-event risks
Variability risk: uncertainty exists about some key characteristics of a planned event or activity or decision
Monte Carlo analysis
Ambiguity risk: uncertainty exists about what might happen in the future
Expert external
Benchmarking

#### [Slide 20]
> Trends & Emering practices
Project resilience
Right level of budget and schedule contingency for emergent risks
Flexible project processes that can cope with emergent risk while maintain project goals
Empowered project team with clear objectives
Frequent review of early warning signs
Clear input from stakeholders
Integrated risk management
Coordinated approach to enterprise-wide risk management

#### [Slide 21]
> Tailoring Considerations
Project size
Does the project’s size in terms of budget, duration, scope, or team size require a more detailed approach to risk management?
Project complexity
Is a robust risk approach demanded by high levels of innovation, new technology, commercial arrangements, interfaces, or external dependencies that increase project complexity?
Or is it small enough to justify a simplified risk process?
Is the project simple enough that a reduced risk process will suffice?

#### [Slide 22]
> Tailoring Considerations
Project importance
How strategically important is the project?
Development approach
Is this a waterfall project where risk processes can be followed sequentially and iteratively, or does the project follow an agile approach where risk is addressed at the start of each iteration as well as during execution?
Is the level of risk increased for this project because it aims to produce breakthrough opportunities, addresses significant blocks to organizational performance, or involves major product innovation?

#### [Slide 23]
> Consideration for Agile/ Adaptive environments
Frequent reviews of incremental work products and cross-functional project teams to accelerate knowledge sharing and ensure that risk is understood and managed.
Risk is considered when selecting the content of each iteration, and risks will also be identified, analyzed, and managed during each iteration.
Work may be reprioritized as the project progresses, based on an improved understanding of current risk exposure.

#### [Slide 24]
> Processes
11.1 Plan Risk Management
11.3. Perform Qualitative Risk Analysis
11.4. Perform Quantitative Risk Analysis
11.2. Identify Risks
11.5 Plan Risk Responses
11.6 Implement Risk Responses
11.7 Monitor Risks

#### [Slide 25]
> Processes
11.1 Plan Risk Management
11.2 Identify Risks
11.3 Perform Qualitative Risk Analysis
11.4 Perform Quantitative Risk Analysis
11.5 Plan Risk Responses
11.7 Monitor
Risks
11.6 Implement Risk Responses
Initiating
Planning
Executing
Monitoring & Controlling
Closing

#### [Slide 26]
T.S Eliot
“Only those who will risk going too far can possibly find out how far one can go”

#### [Slide 27]
2. Project RiskManagement processes

#### [Slide 28]
11.1 Plan Risk Management

#### [Slide 29]
> Overview
Defining how to conduct risk management activities for a project
Ensures the degree, type & visibility of risk management commensurate with risks & importance of project
This process is performed once or at predefined points in the project
It defines:
Visibility
Resources
Documentation
Communication

#### [Slide 30]
> ITTO
Source: page 401, PMBOK 6th Edition

#### [Slide 31]
> Process Flow
Source: page 402,
PMBOK 6th Edition

#### [Slide 32]
> Inputs
Source: page 401, PMBOK 6th Edition

#### [Slide 33]
> Input
.1 Project charter
High level inputs:
Risks
Project description
Project requirement

#### [Slide 34]
> Input
2. Project management plan
In planning risk management, all approved subsidiary management plans and baselines should be taken into consideration in order to make the risk management plan consistent with them.
The risk management plan is also a component of the project management plan.
The project management plan provides baseline or current state of risk-affected areas including scope, schedule, and cost

#### [Slide 35]
> Input
.3 Project Documents
Stakeholder Register
It provides critical information about project stakeholders
Helps to identify potential impact on project base on their roles and attitude
.4 Enterprise environment factors
Can influence the Plan Risk Management process include but are not limited to overall risk thresholds set by the organization or key stakeholders.

#### [Slide 36]
> Input
.5 Organizational Process Assets
Organizational risk policy;
Risk categories, possibly organized into a risk breakdown structure;
Common definitions of risk concepts and terms;
Risk statement formats;
Templates for the risk management plan, risk register, and risk report;
Roles and responsibilities;
Authority levels for decision making
Lessons learned repository from previous similar projects.

#### [Slide 37]
> Tool & Techniques
Source: page 401, PMBOK 6th Edition

#### [Slide 38]
> Tool & Technique
.1 Expert Judgment
Familiarity with the organization’s approach to manage risk
Tailoring risk management to the specific needs of a project
Types of risk that are likely to be encountered on projects in the same area

#### [Slide 39]
> Tool & Technique
.2 Data Analysis
Understand & define the overall Risk management context
Risk Strategic scoring sheets
Engage & map issues, commitment & ownership
These assessments helps proper resource allocation
Stakeholder Risk Attitude
Strategic Risk exposure of project
Risk management context

#### [Slide 40]
> Tool & Technique
.3 Meetings
Invite selected team members, other stakeholders, experts, anyone responsible for risk management to the meetings
Define high level plans for
conducting Risk management
activities. Review Risk contingency
reserve & Assign risk management responsibility
Analyze available input (templates, categories etc.) & tailor to you risk management

#### [Slide 41]
> Outputs
Source: page 401, PMBOK 6th Edition

#### [Slide 42]
> Output
.1 Risk management plan
Risk strategy
Methodology (HOW?)
Roles & Responsibilities (WHO?)
Funding
Timing
Risk categories (Risk Breakdown Structure)
Stakeholder risk appetite
Definitions of risk probability & impacts
Probability & impacts matrix
Reporting format
Tracking
Refer to Template\3.28_Risk Management Plan.doc

#### [Slide 43]
> Output
.1 Risk management plan
Risk strategy: general approach to managing risk on this project.
Methodology: defines the specific approaches, tools, and data sources that will be used to perform risk management on the project.
Roles and responsibilities: defines the lead, support, and risk management team members for each type of activity described in the risk management plan, and clarifies their responsibilities.
Funding: identifies the funds needed to perform activities related to Project Risk Management. Establishes protocols for the application of contingency and management reserves.
Timing: defines when and how often the Project Risk Management processes will be performed throughout the project life cycle, and establishes risk management activities for inclusion into the project schedule.

#### [Slide 44]
> Output
.1 Risk management plan (cont)
Risk categories (Risk Breakdown Structure)

#### [Slide 45]
> Output
.1 Risk management plan (cont)
Stakeholder risk appetite: determines the acceptable level of overall project risk exposure, and they are also used to inform the definitions of probability and impacts to be used when assessing and prioritizing individual project risks.
Definitions of risk probability & impacts

#### [Slide 46]
> Output
.1 Risk management plan (cont)
Definitions of risk probability & impacts
Source: page 407, PMBOK 6th Edition

#### [Slide 47]
> Output
.1 Risk management plan (cont)
Probability & impacts matrix

#### [Slide 48]
> Output
.1 Risk management plan (cont)
Reporting formats: define how the outcomes of the Project Risk Management process will be documented, analyzed, and communicated. This section of the risk management plan describes the content and format of the risk register and the risk report, as well as any other required outputs from the Project Risk Management processes.
Tracking: documents how risk activities will be recorded and how risk management processes will be audited.
Refer to Template\3.28_Risk Management Plan.doc

#### [Slide 49]
Andre Gide
“We can never discover new continents until we have the courage to lose sight of all coasts”

#### [Slide 50]
11.2 Identify Risks

#### [Slide 51]
> Overview
Identifying individual project risks as well as sources of overall project risk, and documenting their characteristics.
The key benefit of this process is the documentation of existing individual project risks and the sources of overall project risk. It also brings together information so the project team can respond appropriately to identified risks.
This process is performed throughout the project.

#### [Slide 52]
> Overview
Risk Identification is an iterative process
Consistent format to ensure each risk is understood clearly & unambiguously
Ownership & Responsibility - Project team should be involved in the process
The more participants involved in
the process will help to identify
more risks

#### [Slide 53]
> ITTOs
Source: page 409, PMBOK 6th Edition

#### [Slide 54]
> Process Flow
Source: page 410, PMBOK 6th Edition

#### [Slide 55]
> Inputs
Source: page 409, PMBOK 6th Edition

#### [Slide 56]
> Input
.1 Project management plan
Requirements management plan: may indicate project objectives that are particularly at risk.
Schedule management plan: may identify areas that are subject to uncertainty or ambiguity.
Cost management plan: may identify areas that are subject to uncertainty or ambiguity.
Quality management plan: may identify areas that are subject to uncertainty or ambiguity, or where key assumptions have been made that might give rise to risk.
Resource management plan: may identify areas that are subject to uncertainty or ambiguity, or where key assumptions have been made that might give rise to risk.

#### [Slide 57]
> Input
.1 Project management plan
Risk management plan: provides information on risk-related roles and responsibilities, indicates how risk management activities are included in the budget and schedule, and describes categories of risk.
Scope baseline: includes deliverables and criteria for their acceptance, some of which might give rise to risk.
Schedule baseline: may be reviewed to identify milestones and deliverable due dates that are subject to uncertainty or ambiguity, or where key assumptions have been made that might give rise to risk.
Cost baseline: may be reviewed to identify costs or funding requirements that are subject to uncertainty or ambiguity, or where key assumptions have been made that might give rise to risk.

#### [Slide 58]
> Input
.2 Project Documents
Assumption log: assumptions and constraints recorded in the assumption log may give rise to individual project risks and may also influence the level of overall project risk.
Cost estimates: provide quantitative assessments of project costs, ideally expressed as a range, indicating the degree of risk, where a structured review of the documents may indicate that the current estimate is insufficient and poses a risk to the project.
Duration estimates: provide quantitative assessments of project durations, ideally expressed as a range, indicating the degree of risk, where a structured review of the documents may indicate that the current estimate is insufficient and poses a risk to the project.
Issue log: issues recorded in the issue log may give rise to individual project risks and may also influence the level of overall project risk.

#### [Slide 59]
> Input
.2 Project Documents (cont)
Lessons learned register: lessons learned about risk identified from earlier phases of the project are reviewed to determine whether similar risks might recur during the remainder of the project.
Requirements documentation: lists the project requirements and allows the team to identify those that could be at risk.
Resource requirements: provide quantitative assessments of project resource requirements, ideally expressed as a range, indicating the degree of risk, where a structured review of the documents may indicate that the current estimate is insufficient and poses a risk to the project.
Stakeholder register: indicates which individuals or groups might participate in identifying risks to the project. It also details those individuals who are available to act as risk owners.

#### [Slide 60]
> Input
.3 Agreement
Milestone dates, contract type, acceptance criteria, and awards and penalties can present threats or opportunities
.4 Procurement documentation
Complexity & detailing should be consistent with value of & Risk associated with procurement
.5 Enterprise environmental factors
Published material, including commercial risk databases or checklists,
Academic studies,
Benchmarking results, and
Industry studies of similar projects.

#### [Slide 61]
> Input
.6 Organizational process assets
Project files, including actual data,
Organizational and project process controls,
Risk statement formats, and
Checklists from previous similar projects.

#### [Slide 62]
> Tool & Technique
Source: page 409, PMBOK 6th Edition

#### [Slide 63]
> Tool & Technique
.1 Expert Judgment
.2 Data Gathering
Brainstorming
Facilitator (Risk Management expert) manages & assist the team
RBS used as main framework to guide discussions
Goal is to creates list of Risks
Involve Project team & other experts
It can be Free-form or can be mass interview

#### [Slide 64]
> Tool & Technique
.2 Data Gathering
Checklists
Risk checklists are developed based on historical information and knowledge that has been accumulated from similar projects and from other sources
Interviews
Interviewing experts, stakeholders, experienced PM

#### [Slide 65]
> Tool & Technique
.3 Data Analysis
Root cause analysis:
Reorganizing the identified risk by their root cause may help identify more risks

#### [Slide 66]
> Tool & Technique
.3 Data Analysis
Assumption and constraint analysis:
Explores the validity of assumptions and constraints to determine which pose a risk to the project.
Threats may be identified from the inaccuracy, instability, inconsistency, or incompleteness of assumptions.

#### [Slide 67]
> Tool & Technique
.3 Data Analysis
SWOT analysis: examines the project from each of the strengths, weaknesses, opportunities, and threats (SWOT) perspectives to increase the breadth of identified risks by including internally generated risks.
Strengths are the characteristics of your organization that will help you achieve your project's objective.
Weaknesses are the characteristics of your organization that will limit your project's ability to achieve its objective.
Opportunities are elements in the external environment that could be taken advantage of to achieve the project's objective.
Threats are elements in the external environment that could negatively impact the project's ability to achieve its objective.

#### [Slide 68]
> Tool & Technique
SWOT analysis for large-scale
transportation projects
SOURCE

#### [Slide 69]
> Tool & Technique
.3 Data Analysis
Document analysis: risks may be identified from a structured review of project documents, including, but not limited to, plans, assumptions, constraints, previous project files, contracts, agreements, and technical documentation

#### [Slide 70]
> Tool & Technique
.4 Interpersonal and Team Skills
Facilitation improves the effectiveness of many of the techniques used to identify individual project risks and sources of overall project risk.
.5 Prompt Lists
A prompt list is a predetermined list of risk categories that might give rise to individual project risks and that could also act as sources of overall project risk. The prompt list can be used as a framework to aid the project team in idea generation when using risk identification techniques.

#### [Slide 71]
> Tool & Technique
.6 Meetings
Most risk workshops include some form of brainstorming, but other risk identification techniques may be included depending on the level of the risk process defined in the risk management plan. It is also essential to ensure that the right people participate in the risk workshop.

#### [Slide 72]
> Outputs
Source: page 409, PMBOK 6th Edition

#### [Slide 73]
> Output
.1 Risk Register
List of identified risks: identified risks are described in as much detail as required to ensure unambiguous understanding.
Potential risk owners: where a potential risk owner has been identified during the Identify Risks process, the risk owner is recorded in the risk register.
List of potential risk responses: where a potential risk response has been identified during the Identify Risks process, it is recorded in the risk register.

#### [Slide 74]
> Output
.1 Risk Register

#### [Slide 75]
> Output
.2 Risk Report
Sources of overall project risk, indicating which are the most important drivers of overall project risk exposure;
Summary information on identified individual project risks, such as number of identified threats and opportunities, distribution of risks across risk categories, metrics and trends, etc

#### [Slide 76]
> Output
.3 Project Documents Updates
Assumption log: new assumptions may be made, new constraints may be identified, and existing assumptions or constraints may be revisited and changed.
Issue log: should be updated to capture any new issues uncovered or changes in currently logged issues.
Lessons learned register: can be updated with information on techniques that were effective in identifying risks to improve performance in later phases or other projects.

#### [Slide 77]
11.3 Perform Qualitative Risk Analysis

#### [Slide 78]
> Overview
It is the process of prioritizing risks for further analysis by assessing & combining their probability of occurrence & impact
It enables PM to reduce the level of uncertainty and to focus on high-priority risks
Identified Risks  Qualitative Analysis  Prioritized Risk

#### [Slide 79]
> Overview
Perform Qualitative Risk Analysis
Prioritize Risks as High, Medium & Low
Based on relative probability or likelihood of occurrence, the corresponding impact on project objectives if the risks occur
Perform Quantitative Risk Analysis
Identify the numerical values in terms of cost, timeline for each Risk Perform Quantitative Risk

#### [Slide 80]
> Overview
Identify most important Risks
Prioritize Risks
Rapid & cost effective
Focus project resources & energy on priority Risks
Depends on Risk response timeframe
The Perform Qualitative Risk Analysis process is performed regularly throughout the project life cycle

#### [Slide 81]
> ITTO
Source: page 419, PMBOK 6th Edition

#### [Slide 82]
> Process Flow
Source: page 420,
PMBOK 6th Edition

#### [Slide 83]
> Inputs
Source: page 419, PMBOK 6th Edition

#### [Slide 84]
> Input
.1 Project management plan
Risk management plan
Roles & Responsibilities for conduct risk management
Budget for risk management 
Schedule Activities for risk management 
Risk Category 
Definition of Probability & Impact Matrix
Probability and impact matrix
Stakeholders’ risk thresholds

#### [Slide 85]
> Input
.2 Project Documents
Assumption log: is used for identifying, managing, and monitoring key assumptions and constraints that may affect the project. These may inform the assessment of the priority of individual project risks.
Risk register: contains details of each identified individual project risk that will be assessed during this process.
Stakeholder register: this includes details of project stakeholders who may be nominated as risk owners.

#### [Slide 86]
> Input
.3 Enterprise Environmental Factors
Industry studies of similar projects,
Published material, including commercial risk database or checklists.
.4 Organizational Process Assets
Include information from similar completed projects.

#### [Slide 87]
> Tool & Techniques
Source: page 419, PMBOK 6th Edition

#### [Slide 88]
> Tool & Technique
.1 Expert Judgment
Expertise should be considered from individuals or groups with specialized knowledge or training in previous similar projects, and qualitative risk analysis.
.2 Data Gathering
Structured or semi-structured interviews can be used to assess the probability and impacts of individual project risks, as well as other factors

#### [Slide 89]
> Tool & Technique
.3 Data Analysis
Risk data quality assessment
Evaluates the degree to which the data about individual project risks is accurate and reliable as a basis for qualitative risk analysis.
Risk data quality may be assessed via a questionnaire measuring the project’s stakeholder perceptions of various characteristics, which may include completeness, objectivity, relevancy, and timeliness.

#### [Slide 90]
> Tool & Technique
.3 Data Analysis
Risk probability and impact assessment:
Risk probability assessment considers the likelihood that a specific risk will occur.
Risk impact assessment considers the potential effect on one or more project objectives such as schedule, cost, quality, or performance.

#### [Slide 91]
> Tool & Technique
.3 Data Analysis
Risk probability and impact assessment

#### [Slide 92]
> Tool & Technique
.3 Data Analysis
Assessment of other risk parameters: other characteristics may include: urgency, proximity, dormancy, manageability, controllability, detectability, connectivity, strategic impact, propinquity

#### [Slide 93]
> Tool & Technique
.4 Interpersonal & Team Skills
Facilitation
.5 Risk categorization
Risk can be categorized by source/Root cause etc.
Useful in developing Risk Response
Categorized by Source-RBS, Area of Project – WBS or by Project Phase

#### [Slide 94]
> Tool & Technique
.6 Data representation
Probability and impact matrix
Specifics combination of Probability & Impact that leads to rating the Risk as High, Moderate or Low
Separate Matrix (Cost, Scope, Schedule & Quality)
Depends on How Risk need to be weighted
Opportunities & threats can be handled in same Matrix
We can quickly see priority of risks & determine response

#### [Slide 95]
> Tool & Technique
.6 Data representation (cont.)
Probability and impact matrix

#### [Slide 96]
> Tool & Technique
.6 Data representation (cont.)
Hierarchical charts
Using more than two
Parameters
.7 Meetings
Specialized meeting (risk
workshop)
Review previous risk
Probability and impact assessment

#### [Slide 97]
> Outputs
Source: page 419, PMBOK 6th Edition

#### [Slide 98]
> Output
.1 Project Documents Updates
Assumption log: new assumptions may be made, new constraints may be identified, and existing assumptions or constraints may be revisited and changed.
Issue log: should be updated to capture any new issues uncovered or changes in currently logged issues.

#### [Slide 99]
> Output
.1 Project Documents Updates
Risk register: may include assessments of probability and impacts for each individual project risk, its priority level or risk score, the nominated risk owner, risk urgency information or risk categorization, and a watch list for low-priority risks or risks requiring further analysis.
Risk report: is updated to reflect the most important individual project risks (usually those with the highest probability and impact), as well as a prioritized list of all identified risks on the project and a summary conclusion.

#### [Slide 100]
InspirationBoost.com
“TAKE RISK
IF YOU WIN, YOU WILL BE HAPPY
IF YOU LOSE, YOU WILL BE WISE”

#### [Slide 101]
10.4 Perform quantitative risk analysis

#### [Slide 102]
> Overview
Numerically analyzing the effect of identified risks (that have been prioritized by the Perform Qualitative Risk Analysis process) on overall project objectives
Prioritized Risk		Quantitative	     Impact on project
(Qualitative Analysis)	   Analysis			     objectives
It produces quantitative risk information to support decision making

#### [Slide 103]
> Overview
Purpose of this process:
Determine which risk events warrant a response
Determine overall project risk (risk exposure)
Determine quantified probability of meeting project objectives
Determine cost and schedule reserves
Identify risks requiring the most attention
Create realistic & achievable cost, schedule, or scope targets

#### [Slide 104]
> Overview
This process can be skipped if Risks doesn’t require this approach
PM may not consider this process due to insufficient data to develop analysis models
There is no need to perform in depth Risk analysis for every project.
PM should exercise expert judgment to decide on the need.
Availability of Time & budget should be consider to decide

#### [Slide 105]
> ITTO
Source: page 428, PMBOK 6th Edition

#### [Slide 106]
> Process Flow
Source: page 419,
PMBOK 6th Edition

#### [Slide 107]
> Inputs
Source: page 428, PMBOK 6th Edition

#### [Slide 108]
> Input
.1 Project management plan
Risk management plan
Defines projects Risk Management Roadmap
Proposed processes & Methods
Resource, Schedule & Budget requirements
Stakeholder - Roles & Responsibilities
Risk Categorization
Scope baseline
Schedule baseline
Cost baseline

#### [Slide 109]
> Input
.2 Project Documents
Assumption log: may form inputs to the quantitative risk analysis if they are assessed as posing a risk to project objectives. The effect of constraints may also be modeled during a quantitative risk analysis.
Basis of estimates: used in the planning of the project may be reflected in variability modeled during a quantitative risk analysis process.
Cost estimates: provide the starting point from which cost variability is evaluated.
Cost forecasts: may be compared to the results of a quantitative cost risk analysis to determine the confidence level associated with achieving these targets.
Duration estimates: provide the starting point from which schedule variability is evaluated.

#### [Slide 110]
> Input
.2 Project Documents
Milestone list: significant events in the project define the schedule targets against which the results of a quantitative schedule risk analysis are compared, in order to determine the confidence level associated with achieving these targets
Resource requirements: provide the starting point from which variability is evaluated.
Risk register: contains details of individual project risks to be used as input for quantitative risk analysis.
Risk report: describes sources of overall project risk and the current overall project risk status.
Schedule forecasts: may be compared to the results of a quantitative schedule risk analysis to determine the confidence level associated with achieving these targets.

#### [Slide 111]
> Input
.3 Enterprise Environmental Factors
Industry studies of similar projects,
Published material, including commercial risk databases or checklists.
.4 Organizational Process Assets
Include information from similar completed projects.

#### [Slide 112]
> Tool & Techniques
Source: page 428, PMBOK 6th Edition

#### [Slide 113]
> Tool & Technique
.1 Expert judgment
.2 Data gathering:
Techniques used to collect, organize, and present data and information
Interviewing
Experience & Historical data
Quantify probability & impact of Risk
Data based on Expert Opinion
.3 Interpersonal & Team Skills
Facilitation

#### [Slide 114]
> Tool & Technique
.4 Representations of Uncertainty
Where the duration, cost, or resource requirement for a planned activity is uncertain, the range of possible values can be represented in the model as a probability distribution.
This may take several forms: triangular, normal, lognormal, beta, uniform, or discrete distributions
Example
If you toss a coin, it will either show heads or the tails
50% chance of showing head & 50% chance of showing tail  The probability of showing heads or tails is 50% (or 1/2)

#### [Slide 115]
> Tool & Technique
.5 Data analysis
Simulation: are typically performed using a Monte Carlo analysis. When running a Monte Carlo analysis for cost risk, the simulation uses the project cost estimates. When running a Monte Carlo analysis for schedule risk, the schedule network diagram and duration estimates are used. An integrated quantitative cost-schedule risk analysis uses both inputs. The output is a quantitative risk analysis model.

#### [Slide 116]
> Tool & Technique
.5 Data analysis
Simulation
Source: page 433, PMBOK 6th Edition

#### [Slide 117]
> Tool & Technique
.5 Data analysis
Sensitivity analysis:
Helps to determine which individual project risks or other sources of uncertainty have the most potential impact on project outcomes. It correlates variations in project outcomes with variations in elements of the quantitative risk analysis model.
One typical display of sensitivity analysis is the tornado diagram

#### [Slide 118]
> Tool & Technique
.5 Data analysis
Sensitivity analysis:
Source: page 434, PMBOK 6th Edition

#### [Slide 119]
> Tool & Technique
.5 Data analysis
Decision tree analysis
Are used to support selection of the best of several alternative courses of action.
Is evaluated by calculating the expected monetary value of each branch, allowing the optional path to be selected.
Influence diagrams: represent a project or situation within the project as a set of entities, outcomes, and influences, together with the relationships and effects between them.

#### [Slide 120]
> Tool & Technique
.5 Data analysis
Decision tree analysis
Source: page 435, PMBOK 6th Edition

#### [Slide 121]
> Tool & Technique
Expected Monetary Value (EVM):
It calculates average outcomes when the future includes scenarios that may or may not happen
It is used to convert the risk into a number
Assists PM calculate the contingency reserve
Helps compare a risk with other risks
It helps in selecting the choice which involves less money to manage the risks. In general, it can be used to select profitable business scenario or solution

#### [Slide 122]
> Tool & Technique
Expected Monetary Value (EVM): EVM = Probability x Impact

#### [Slide 123]
> Tool & Technique
Expected Monetary Value (EVM)
For example, you have a risk and you have identified two risk response strategies to manage this risk. How will you select the best strategy?
Calculate amount based on percentage
Calculate the Net node value
Calculate value of each options by adding all chances
Select the better value as preferred option: EMV

#### [Slide 124]
> Tool & Technique
Expected Monetary Value (EVM)
Decide weather to build new CAR manufacturing plant or upgrade existing based on demand

#### [Slide 125]
Decision tree example
Simple to understand & interpret
Can be combined with other techniques
Can include EMV information
> Tool & Technique

#### [Slide 126]
> Tool & Technique
Decision tree example

#### [Slide 127]
> Outputs
Source: page 428, PMBOK 6th Edition

#### [Slide 128]
> Tool & Technique
.1 Project Documents Updates
Assessment of overall project risk expose: overall project risk is reflected in two key measures: chances of project success, and degree of inherent variability remaining within the project at the time the analysis was conducted.
Detailed probabilistic analysis of the project: key outputs from the quantitative risk analysis are presented, such as S-curves, tornado diagrams, and critical analysis, together with a narrative interpretation of the results.

#### [Slide 129]
> Tool & Technique
.1 Project Documents Updates
Prioritized list of individual project risks: this list includes those individual project risks that pose the greatest threat or present the greatest opportunity to the project, as indicated by sensitivity analysis.
Trends in quantitative risk analysis results: as the analysis is repeated at different times during the project life cycle, trends may become apparent that inform the planning of risk responses.
Recommended risk responses: the risk report may present suggested responses to the level of overall project risk exposure or key individual project risks, based on the results of the quantitative risk analysis.

#### [Slide 130]
11.5 Plan Risk Responses

#### [Slide 131]
> Overview
Process of developing options, strategies & actions to enhance opportunities & to reduce threats to project objectives
It addresses the risks by their priority by updating budget, schedule & project management plan as needed

#### [Slide 132]
> Overview
Plan what to do about identified risks
Document individual plans. Assign risk Owner
Keep risk response appropriate based on the importance & significance of the risk
Minimize negative risks/ Enhance positive risks

#### [Slide 133]
> Overview
Strategies for threats:
Escalate
Avoid
Transfer
Mitigate
Accept
Strategies for opportunities:
Escalate
Exploit
Share
Enhance
Accept

#### [Slide 134]
> Overview
Secondary risks are risks that arise as a direct result of implementing a risk response
Residual risks that are expected to remain after planned responses have been taken, as well as those that have been deliberately accepted
Workaround. A response to a threat that has occurred, for which a prior response had not been planned or was not effective
Contingency reserve are money added to the project cost estimates by the project manager for uncertain events / risks that might happen (also known as “known unknowns”)

#### [Slide 135]
> Overview
Contingency reserve (cont.)
To manage identified risks
The amount is calculated based on risk management techniques defined in the risk management plan (e.g.  Expected Monetary Value (EMV) or Decision Tree Method)
The project manager has the full authority to make use of the contingency reserve once the risk(s) has/have materialized
Contingency reserve is included in the cost baseline (Cost Baseline = Project Cost Estimate + Contingency Reserve)
Once a risk is not realized, the contingency reserve set aside for that risk would be released

#### [Slide 136]
> Overview
Management reserve are money added to the project overall budget by the senior management for uncertain events that are not even thought of (also known as “unknown unknowns”, i.e. risks not shown in the risk register)
To manage unidentified risks (i.e. risks that cannot be identified through the risk management processes)
The amount is based on the organization policies and/or complexity of the project (usually “guessed”(not scientifically) at 5 – 15% of the total budget)

#### [Slide 137]
> Overview
Management reserve (cont.)
The management reserve is controlled by a representative from senior management (NOT the project manager), prior approval must be sought before utilizing the reserve on the project
Management reserve is NOT included in the cost baseline but in the project overall budget (Project Budget = Cost Baseline + Management Reserve)
The management reserve would be kept until the end of the project

#### [Slide 138]
> ITTO
Source: page 437, PMBOK 6th Edition

#### [Slide 139]
> Process Flow
Source: page 438,
PMBOK 6th Edition

#### [Slide 140]
> Inputs
Source: page 437, PMBOK 6th Edition

#### [Slide 141]
> Input
.1 Project management plan
Resource management plan: is used to help determine how resources allocated to agreed-upon risk responses will be coordinated with other project resources.
Risk management plan: risk management roles and responsibilities and risk thresholds are used in this process.
Cost baseline: has information on the contingency fund that is allocated to respond to risks.

#### [Slide 142]
> Input
.2 Project Documents
Lessons learned register: lessons learned about effective risk responses used in earlier phases of the project are reviewed to determine if similar responses might be useful during the remainder of the project.
Project schedule: is used to determine how agreed-upon risk responses will be scheduled alongside other project activities.
Project team assignments: can show the resources that can be allocated to agreed-upon risk responses

#### [Slide 143]
> Input
.2 Project Documents
Resource calendars: identify when potential resources are available to be allocated to agreed-upon risk responses.
Risk register: contains details of individual project risks that have been identified and prioritized, and for which risk responses are required.
Risk report: presents the current level of overall risk exposure of the project that will inform selection of the risk response strategy.
Stakeholder register: register identifies potential owners for risk responses.

#### [Slide 144]
> Input
.3 Enterprise Environmental Factors
Include the risk appetite and thresholds of key stakeholders.
.4 Organizational Process Assets
Templates for the risk management plan, risk register, and risk report;
Historical database;
Lessons learned repositories from similar projects

#### [Slide 145]
> Tool & Techniques
Source: page 437, PMBOK 6th Edition

#### [Slide 146]
> Tool & Technique
.1 Expert Judgment
Expertise should be considered from individuals or groups with specialized knowledge in:
Threat response strategies,
Opportunity response strategies,
Contingent response strategies,
Overall project risk response strategies.

#### [Slide 147]
> Tool & Technique
.2 Data Gathering
Development of responses to individual project risks and overall project risk may be undertaken during structured or semi-structured interviews with risk owners.
.3 Interpersonal and Team Skills
The use of facilitation improves the effectiveness of developing responses to individual project risks and overall project risk.

#### [Slide 148]
> Tool & Technique
.4 Strategies for threats
It helps to manage Negative impact on Project Objectives
Strategy to manage each Risk should be unique
It should match Risk’s probability & overall impact on the project objectives

#### [Slide 149]
> Tool & Technique
.4 Strategies for threats (cont.)
Escalate
Apply with threats outside of scope/exceed PM ‘s authority.
Escalated risks are managed at the program level, portfolio…, not on the project level.
Escalated threats are recorded in the risk register & not be monitored further by the project team after escalation.

#### [Slide 150]
> Tool & Technique
.4 Strategies for threats (cont.)
Mitigate
Reduce impact or probability of risk to an acceptable threshold
Take early actions to reduce impact/probability
Examples:
Project Staging 				More testing
Prototyping					Redundancy planning
Use more qualified resources

#### [Slide 151]
> Tool & Technique
.4 Strategies for threats (cont.)
Transfer
Shift responsibility of risk consequence to another party. Does NOT eliminate risk
Effective in dealing with financial exposure
Examples
Buy/subcontract: move liabilities
Selecting type of Procurement contracts: Fixed Price
Insurance: liabilities + bonds + Warranties

#### [Slide 152]
> Tool & Technique
.4 Strategies for threats (cont.)
Avoid
Changing the plan to eliminate a risk by avoiding the cause/source of risk
Protect project from impact of risk
Examples
Change the implementation strategy
In-house development (no subcontracting)
Reduce scope to avoid high risk deliverables
Clarify requirement

#### [Slide 153]
> Tool & Technique
.4 Strategies for threats (cont.)
Accept
Risk is acknowledged, response is planned
No action taken unless Risk occurs
Active Acceptance - Develop a contingency plan to execute if the risk occur.
Passive acceptance requires no action except to document the strategy, leaving the project team to deal with the risks as they occur, and to periodically review the threat to ensure that it does not change significantly

#### [Slide 154]
> Tool & Technique
.5 Strategies for opportunities
PM will seek ways to make positive risks or opportunities more likely to occur
Escalate
Exploit
Enhance
Share
Accept

#### [Slide 155]
> Tool & Technique
.5 Strategies for opportunities (cont.)
Escalate
Apply with opportunities outside of scope/exceed PM ‘s authority.
Escalated risks are managed at the program level, portfolio…, not on the project level.
Escalated opportunities are recorded in the risk register & not be monitored further by the project team after escalation.

#### [Slide 156]
> Tool & Technique
.5 Strategies for opportunities (cont.)
Exploit
Ensure opportunity is realized
You do not try, but work hard & ensure opportunity is 100% realized
Examples
Using new technology may result in saving 50% of the development leading organization to complete another initiative
 Staff will be trained on technology & relevant technology expert will be hired

#### [Slide 157]
> Tool & Technique
.5 Strategies for opportunities (cont.)
Enhance
Increase chances of opportunity occurring.
Take proactive action to enhance
Examples
Adding more resources to an activity to finish early
 PM will monitor work closely, Compress schedule by adding resources & doing parallel work etc.

#### [Slide 158]
> Tool & Technique
.5 Strategies for opportunities (cont.)
Share
Not capable of realizing opportunity on your own.
Work with other parties to share Benefits
Examples
Lack of technical capability is not allowing you to bid for a contract, and you want to realize this opportunity
 You will team up with other company expert in technology to apply for contract

#### [Slide 159]
> Tool & Technique
.5 Strategies for opportunities (cont.)
Accept
Willing to take advantage of opportunity if it comes, but not actively pursuing it

#### [Slide 160]
> Tool & Technique
.6 Contingencies response strategies
Contingency plans
Example: There is a risk that rain may fall, which will damage your materials lying in the open
PLAN A: If there is an indication of rain, all materials will be covered with a plastic sheet. Also, after rain, you will bring a blower/vacuum pump to clean & dry wet materials

#### [Slide 161]
> Tool & Technique
.6 Contingencies response strategies (cont.)
Fallback plans
Example: There is a risk that rain may fall, which will damage your materials lying in the open. And Suppose rain continued for a long time than anticipated, leading material to be useless
PLAN B: If material is useless, you will reorder them from a pre-identified supplier & start the work immediately

#### [Slide 162]
> Tool & Technique
.6 Contingencies response strategies (cont.)
Contingency plans
Plan that deals with events that may or may not occur
Fall back plans
Plan that gets Implemented when the contingency plan fails or is not fully effective
This is Risk response plan

#### [Slide 163]
> Tool & Technique
.6 Contingencies response strategies (cont.)
Risk triggers
These are indications that a risk has occurred or is about to occur. Also called as warning signs or risk symptoms
Example:
Change in government regulation
 Engage your Legal team to monitor the status of this regulation. Inform PM if change happens
Events that trigger the response should be documented & tracked

#### [Slide 164]
> Tool & Technique
.6 Contingencies response strategies (cont.)
Risk Owner
Assigned the responsibility of ensuring that risk response is effective.
Also, he may Plan additional risk response if required
Risk Action Owner
Risk owner depute a risk action owner in very large project where it will be difficult for risk owner to manage all risk on its own

#### [Slide 165]
> Tool & Technique
.7 Strategies for Overall Project Risk
Avoid: where the level of overall project risk is significantly negative and outside the agreed-upon risk thresholds for the project.
Exploit: where the level of overall project risk is significantly positive and outside the agreed-upon risk thresholds for the project.
Transfer/ share: if the level of overall project risk is high but the organization is unable to address it effectively, a third party may be involved to manage the risk on behalf of the organization.

#### [Slide 166]
> Tool & Technique
.7 Strategies for Overall Project Risk (cont)
Mitigate/ enhance: changing the level of overall project risk to optimize the chances of achieving the project’s objectives.
Accept: where no proactive risk response strategy is possible to address overall project risk, the organization may choose to continue with the project as currently defined, even if overall project risk is outside the agreed-upon thresholds

#### [Slide 167]
> Tool & Technique
.8 Data Analysis
Alternative analysis: a simple comparison of the characteristics and requirements of alternative risk response options can lead to a decision on which response is most appropriate.
Cost-benefit analysis: if the impact of an individual project risk can be quantified in monetary terms, then the cost-effectiveness of alternative risk response strategies can be determined using cost-benefit analysis
.9 Decision Making
Multi-criteria decision analysis: decision-making techniques can help prioritize risk response strategies

#### [Slide 168]
> Outputs
Source: page 437, PMBOK 6th Edition

#### [Slide 169]
> Output
.1 Change requests
Planned risk responses may result in a change request to the cost and schedule baselines or other components of the project management plan.
.2 Project management plan updates
Schedule management plan, cost management plan, quality management plan, procurement management plan, human resource management plan, scope baseline, schedule baseline and cost baseline

#### [Slide 170]
> Output
.3 Project document updates
Assumptions log
Cost forecasts
Lessons learned register
Project schedule
Project team assignments
Risk register
Risk report

#### [Slide 171]
11.6 Implement Risk Responses

#### [Slide 172]
> Overview
Implementing agreed-upon risk response plans.
It ensures that agreed-upon risk responses are executed as planned in order to address overall project risk exposure, minimize individual project threats, and maximize individual project opportunities.
This process is performed throughout the project

#### [Slide 173]
> ITTO
Source: page 449, PMBOK 6th Edition

#### [Slide 174]
> Process Flow
Source: page 449,
PMBOK 6th Edition

#### [Slide 175]
> Inputs
Source: page 449, PMBOK 6th Edition

#### [Slide 176]
> Input
.1 Project Management Plan
Risk management plan: lists the roles and responsibilities of project team members and other stakeholders for risk management
.2 Project Documents
Lessons learned register: lessons learned earlier in the project with regard to implementing risk responses can be applied to later phases in the project to improve the effectiveness of this process.
Risk register: records the agreed-upon risk responses for each individual risk and the nominated owners for each response plan.
Risk report: includes an assessment of the current overall project risk exposure, as well as the agreed-upon risk response strategy.

#### [Slide 177]
> Input
.3 Organizational Process Assets
Include lessons learned repository from similar completed projects that indicate the effectiveness of particular risk responses.

#### [Slide 178]
> Tool & Techniques
Source: page 449, PMBOK 6th Edition

#### [Slide 179]
> Tool & Technique
.1 Expert judgment
.2 Interpersonal & Team skills
Influencing: encourage nominated risk owners to take necessary action
.3 Project management information system (PMIS)
Schedule/resource/cost software: ensure agreed-upon risk response plans and their associated activities are integrated into the project

#### [Slide 180]
> Outputs
Source: page 449, PMBOK 6th Edition

#### [Slide 181]
> Output
.1 Change Requests
Implementation of risk responses may result in a change request to the cost and schedule baselines or other components of the project management plan.
.2 Project Documents Updates
Issue log: where issues are identified as part of this process, they are recorded in the issue log.
Lessons learned register: is updated with information on challenges encountered when implementing risk responses and how they could have been avoided, as well as approaches that worked well for implementing risk responses.

#### [Slide 182]
> Output
.2 Project Documents Updates
Project team assignments: once the risk responses are confirmed, the necessary resources should be allocated to each action associated with a risk response plan.
Risk register: may be updated to reflect any changes to the previously agreed-upon risk responses for individual project risks that are subsequently made as a result of the Implement Risk Responses process.
Risk report: may be updated to reflect any changes to the previously agreed-upon risk response to overall project risk exposure that are subsequently made as a result of the Implement Risk Responses process.

#### [Slide 183]
11.7 Monitor Risks

#### [Slide 184]
> Overview
Monitoring the implementation of agreed-upon risk response plans, tracking identified risks, identifying and analyzing new risks, and evaluating risk process effectiveness throughout the project
Implementing
Tracking identified risks
Monitoring residual risks
Identifying new risks
It improves efficiency of risk approach & continuously optimize risk responses
This process is performed throughout the project

#### [Slide 185]
> Overview
Key activities
Plan
Identify
Analyze
Monitor
Other activities
Triggers
Residuals risk
Risk effectiveness
Secondary risks

#### [Slide 186]
> Overview
Perform variance & Trend analysis using performance information
Choose alternative strategies (workarounds)
Execute contingency or fallback plan
Update PMP, OPA (Lesson learned)

#### [Slide 187]
> Overview
Determine
Implemented risk responses are effective
Level of overall project risk has changed
Status of identified individual project risks has changed
New individual project risks have arisen
Risk management approach is still appropriate
Project assumptions are still valid
Risk management policies & procedures are being followed
Contingency reserves for cost or schedule require modification
Project strategy is still valid

#### [Slide 188]
> ITTO
Source: page 453, PMBOK 6th Edition

#### [Slide 189]
> Process Flow
Source: page 454,
PMBOK 6th Edition

#### [Slide 190]
> Inputs
Source: page 453, PMBOK 6th Edition

#### [Slide 191]
> Input
.1 Project Management Plan
Risk management plan provides guidance on how and when risks should be reviewed, which policies and procedures should be followed, the roles and responsibilities in the monitoring process, and reporting formats.

#### [Slide 192]
> Input
.2 Project Documents
Issue log: is used to see if any of the open issues have been updated and necessitate an update to the risk register.
Lessons learned register: risk-related lessons from earlier in the project can be applied to later phases in the project.
Risk register: has key inputs that include identified individual project risks, risk owners, agreed-upon risk responses, and specific implementation actions.
Risk report: includes an assessment of the current overall project risk exposure as well as the agreed-upon risk response strategy.

#### [Slide 193]
> Input
.3 Work Performance Data
Contains data on project status such as risk responses that have been implemented, risks that have occurred, risks that are active and those that have been closed out.
.4 Work Performance Reports
Provide information from performance measurements that can be analyzed to provide project work performance information including variance analysis, earned value data, and forecasting data

#### [Slide 194]
> Tool & Techniques
Source: page 453, PMBOK 6th Edition

#### [Slide 195]
> Tool & Technique
.1 Data analysis
Technical performance analysis
Compare technical accomplishments during project execution to the schedule of technical achievement
Technical performance measures
Transaction times
Number of delivered defects
Storage capacity
…
Deviation can indicate the potential impact of threats or opportunities

#### [Slide 196]
> Tool & Technique
.1 Data analysis (cont.)
Reserve analysis
Reserve analysis compares the amount of the contingency reserves remaining to the amount of risk remaining at any time in the project in order to determine if the remaining reserve is adequate
Planned reserve Analysis
Actual used reserves

#### [Slide 197]
> Tool & Technique
.2 Audits
Risk audits may be included during routine project review meetings or may form part of a risk review meeting, or the team may choose to hold separate risk audit meetings.
.3 Meetings
Risk reviews are scheduled regularly and should examine and document the effectiveness of risk responses in dealing with overall project risk and with identified individual project risks

#### [Slide 198]
> Outputs
Source: page 453, PMBOK 6th Edition

#### [Slide 199]
> Output
.1 Work Performance Information
Includes information on how project risk management is performing by comparing the individual risks that have
occurred with the expectation of how they would occur.
.2 Change Requests
May result in a change request to the cost and schedule baselines or other components of the project management plan.

#### [Slide 200]
> Output
.3 Project Management Plan Updates
Any change to the project management plan goes through the organization’s change control process via a
change request

#### [Slide 201]
> Output
.4 Project Documents Updates
Assumption log: is updated with this new information.
Issue log: where issues are identified as part of the Monitor Risks process, these are recorded in the issue log.
Lessons learned register: is updated with any risk-related lessons learned during risk reviews so these can be used on later phases of the project or in future projects.

#### [Slide 202]
> Output
.4 Project Documents Updates (cont)
Risk register: is updated with information on individual project risks generated during the Monitor Risks process.
Risk report: is updated to reflect the current status of major individual project risks and the current level of overall project risk

#### [Slide 203]
> Output
.5 Organizational Process Assets Updates
Templates for the risk management plan, risk register,
Risk report; and risk breakdown structure

#### [Slide 204]
Summary
Definition of risk management
Risk management process
Threats
Opportunities
Risk factors
Risk appetite
Risk threshold
Risk averse
Inputs to risk management
Risk register
Risk management plan
Risk report
Risk categories
Risk breakdown structure (RBS)
Overall project risk
Individual project risk
Types of risk
Probability and impact matrix
Risk urgency assessment
Risk response strategies
 Next slide

#### [Slide 205]
Summary
Residual risks
Contingency plans
Fallback plans
Risk owner
Secondary risks
Risk trigger
Workarounds
Reserve analysis
Risk reviews
Risk audits
Simulation
Checklist analysis
Assumption and constraint analysis
Docurnentat1on reviews
Risk data quality assessment
Prompt list
Monte Carlo analysis
SWOT analysis
Sensitivity analysis
Decision tree
Expected value
Expected monetary value
Common risk management mistakes
Representations of risk uncertainty

#### [Slide 206]
Thank you

#### [Slide 207]
Relaxing …

---

## PM3_12 – Chương 12: Project Procurement Management (Quản lý Mua sắm / Đấu thầu)
*Nguồn file gốc: `PM3_12.Project Procurement Management_v1.1.pptx` (137 slides)*

#### [Slide 1]
Project Procurement Management

#### [Slide 3]
Objectives
Procurement management process
Procurement management plan
Procurement strategy
Types of agreements
Contract types
Advantages/disadvantages of each contract type
Contract change control system
Termination
Bid documents
Make-or-buy analysis
Source selection criteria
Noncompetitive forms of procurement
Types of procurement SOW
Procurement performance review
Claims administration
Closed procurements
Bidder conferences
Proposal evaluation
Risk and contract type
Make-or-buy decisions
 Next slide

#### [Slide 4]
Objectives
Weighting system
Screening system
Independent cost estimates
Incentives
Special provisions
Standard contract
Terms and conditions
Change requests
Breach
Waivers
Claims
Product validation
Procurement conflicts
Procurement audit
Formal acceptance
Records management system
Privity
Qualified seller list
Centralized/decentralized contracting
Price
 Next slide

#### [Slide 5]
Objectives
Profit
Cost
Target price
Sharing ratio
Ceiling price
Letter of Intent
Presentations
Nondisclosure agreement
What makes a legal contract
Force majeure

#### [Slide 6]
Content
Project Procurement Management overview
Project Procurement Management processes
12.1 Plan Procurement Management
12.2 Conduct Procurement
12.3 Control Procurement
Other Concepts

#### [Slide 7]
1. Project Procurement Management overview

#### [Slide 8]
> Overview
Project Procurement Management includes the processes necessary to purchase or acquire products, services, or results needed from outside the project team. The organization can be either the buyer or seller of the products, services, or results of a project
It includes the contract management and change control processes required to develop and administer contracts or purchase orders issued by authorized project team members.
It also includes controlling any contract issued by an outside organization (the buyer) that is acquiring deliverables from the project from the performing organization (the seller), and administering contractual obligations placed on the project team by the contract.

#### [Slide 9]
> Overview
Procurement management
Plan Procurement Management
Conduct Procurements
Control Procurements
Procurement management is applied to:
Internal work orders
Formal agreements
Contracts between organization units

#### [Slide 11]
> Overview
The winner bidder may manage the works as project:
The buyer becomes the customer to subcontractors, suppliers, and service providers and is therefore a key project stakeholder from the seller’s perspective.
The seller’s project management team may be concerned with all the processes involved in performing the work or providing the services.
Terms and conditions of the contract and the procurement statement of work (SOW) become key inputs to many of the seller’s management processes. The contract can actually contain the inputs (e.g., major deliverables, key milestones, cost objectives) or it can limit the project team’s options (for example, buyer approval of staffing decisions is often required on IT integration projects). The procurement SOW may have other names, such as the technical statement of work.
The seller itself may become a buyer of lower-tiered products, services, and materials from subcontractors and suppliers.

#### [Slide 12]
> Overview
Contract (cont.)
Legally binding document
Can be referred to Court
Refer to other documents
Contract Review
Ensure scope is adequately described (Product, service etc.)
Review price, contract terms & conditions, legal risks & legal language
Goes through extensive approval process

#### [Slide 13]
> Overview
Contract Review (cont.)
Make or Buy
Buy: Outsourcing
Key procurement factors
Cost
Repeat Procurement
Follow process for each contract
Can be based on strategic direction
To manage a risk
Materials availability
Delivery (milestones)
Even smallest of project where you acquire resources from other dept. can be considered as Verbal contract
Required Cost Benefit Analysis
Quality
Payments

#### [Slide 14]
> Overview
Organizations Procurement policies
Procurement policies; Rules, Regulations & procedures
Vendor selection board; Negotiation team; Signing authority
Mandatory involvement - Contract, Legal and Procurement departments
Centralized
Contract manager is assigned to project
Expertize & Centralized support
Less overhead
Purchase/Contracting & Legal dept. is responsible
Decentralized
Standard process
Volume discounts
Dedicated to project

#### [Slide 15]
> Overview
Organizations Procurement policies > Centralized
Advantages
Procurement manager will work on many projects, hence less understanding of unique needs of project
Contracting team may get training, opportunity for continuous improvement & shared lessons learned
Procurement manager with higher level of expertise
Disadvantages
Standardized procurement practices allows efficiency & improve understanding
Clearly defined career path
It may be difficult for PM to obtain contracting help when needed

#### [Slide 16]
> Overview
Organizations Procurement policies > Decentralized
Advantages
No home once the project is completed.
Difficult to maintain high level of contracting expertise.
Duplication of work & inefficient use of procurement resources.
Little standardization of process between different projects.
No career path
Dedicated Procurement manager
Disadvantages
PM has easier access contracting expertise
Procurement manager has more loyalty to the project
Procurement manager has better understanding of the project

#### [Slide 17]
> Key concepts
Project Manager’s role in procurement
Understand contract terms and conditions, Involved in contract negotiation
Make sure the contract contains all the scope of work and all the project management
Identify risks & incorporate risk mitigation in contract
Help tailor the contract to the unique needs of the project
Align schedule of the contract and schedule of the project and include the time for complete procurement process into project 's schedule
Know the procurement process and make sure procurement process done smoothly
Work with contract manager to manage contract changes
Make sure all the work in the contract is done

#### [Slide 18]
> Contract Type
Represents a mutually binding agreement. Obligates seller to provide specified product, service or result. Obligates buyer to pay for it.
There are three contract types
Fixed price contract
Reimbursable contract
Time & material contract

#### [Slide 19]
> Contract Type
Fixed price contract
Need well defined scope
Fixed Price, additional cost is beared by seller
Risk is on the seller
Profit is not disclosed to the buyer
Also called as Lump sum or Firm fixed price
PO - Purchase order
Simplest form of FP contract

#### [Slide 20]
> Contract Type
Fixed price contract (cont.)
Advantages
Seller may charge more on change orders
Seller may try not to complete some work if they begin to lose money
More work for buyer to write detailed procurement SOW
Can be more expensive if scope is unclear to compensate increased risk
Less work for Buyer to manage
Disadvantages
Seller has strong incentive to control cost
Companies has experience & have good understanding of scope
Buyer knows total price

#### [Slide 21]
> Contract Type
Fixed price contract (cont.)
FPIF – Fixed price incentive fees contract
Incentive fees
Cost based on Performance incentive
Performance criteria - work to be done faster, cheaper or better
Cost calculated by Formula based on negotiated cost & total target cost
Profit share in savings – Example: 80% buyer & 20% seller
Price = Cost + Incentive Fees
Ex. Price = 1M + For every month early project is finished, an additional 10,000 is paid to seller

#### [Slide 22]
> Contract Type
Fixed price contract (cont.)
FPAF – Fixed price award fees contract
Award fees
Similar to Incentive Fees
Award fee (bonus) paid based on the performance
Total award amount may be determined in advance
Amount may be apportioned based on the performance
Sometime award paid is judged subjectively. (Buyers decision)
Price = Cost + Award Fees
Ex. Price = 1M + For every month early the project is finished, an additional 10,000 is paid to the seller, with max award of 50,000

#### [Slide 23]
> Contract Type
Fixed price contract (cont.)
FP-EPA – Fixed price with Economic Price Adjustment contracts
Economic price adjustment
Used in contract with long duration when there is uncertainties about future economic conditions
Price linked to economic indicators, Government data etc.
Similar name: Fixed price with prospective price redetermination
Price = Cost + Cost related to Economic Price adjustment
Price = 1M + cost increase will be allowed in year 2 for specific materials based on commodity index
Purchase Order – is the simplest type of fixed-price contract.
Example: Contract = 30 linear meters of wood at $9 per meter.

#### [Slide 24]
> Contract Type
Cost reimbursable contract (cost plus)
Scope is not exactly defined
Cost can not be estimated accurately
Price is paid, based on the costs incurred to build the product
Buyer need to track cost preferably though accounting system
Risk is on the buyer

#### [Slide 25]
> Contract Type
Cost reimbursable contract (cont.)
Advantages
Requires auditing sellers’ invoices
More work for buyer to manage
Seller has moderate incentive to control costs
The total price is unknown
Simpler procurement SOW
Disadvantages
Less work to define procurement SOW compared to FP contract
Less costly than FP as seller does not have to add as much for risk

#### [Slide 26]
> Contract Type
Cost reimbursable contract (cost plus)
CPFF – Cost plus fixed fee contracts
Price = Cost + Fixed Fee (Fee does not vary with actual cost.)
Price = 1M + Fee of 100K
Fee may be adjusted due to change in Procurement SOW based on mutual agreement
CPF – Cost plus fee or CPPC (cost plus percentage of cost)
Price = Cost + Fixed Fee (% of Cost)
Price = 1M + 5% of 1M (Seller will try to increase cost, so that he get higher fees)
Banned in USA
Cost Contract A cost contract is one in which the seller receives no fee (profit). It is appropriate for work performed by nonprofit organizations
Example: Contract = Cost for work and materials. There is no profit.

#### [Slide 27]
> Contract Type
Cost reimbursable contract (cost plus)
CPIF – Cost plus incentive fees contracts
Price = Cost + Incentive Fee (Fee is paid based on achieving performance criteria/target)
Cost = 1M target cost + 50K target fees
Buyer & Seller share saving or overspending.(E.g., 80/20, 80% to buyer & 20% to seller)
CPAF – Cost plus award fee contracts
Price = Cost + Base Fees + Award Fee (based on performance; judged subjectively by buyer)
Price = 800K + 200K + 50 K (Award fee for meeting performance criteria)
Similar to CPIF, except its always potential award

#### [Slide 28]
> Contract Type
Time and Material contract
Used when level of efforts can not be defined
Scope per unit is defined
Buyer pay per-hour/item basis
Risk is on buyer (medium compared to Fixed price and Cost Reimbursable)
Seller has no incentive to control costs
Used for staff augmentation
May be “Not to exceed clause”

#### [Slide 29]
> Contract Type
Time and Material contract (cont.)
Advantages
Seller has profit in every hour billed
Seller has no incentive to control cost
Useful for smaller projects
Required day to day oversight from buyer
Very quick to create
Disadvantages
Smaller duration
Good for staff augmentation

#### [Slide 30]
> Contract Type
Contract related terms
Price: Amount seller charges buyer
Cost: This is how much item cost the seller to create
Profit (fee): Planned in the price, seller provides to the buyer
Target price: Used to compare the final price (actual) with what was expected - It is measure of success
Sharing ratio:
Incentive is usually expressed as ratio. E.g., 90/10 (Buyer/seller)
Describe how cost overrun or saving will be shared
Ceiling price:
The highest price buyer will pay
Used by buyer to encourage seller to control cost

#### [Slide 31]
> Contract Type
Exercises about contract
Question 1: In the CPIF contract, the target cost is estimated at AED 210,000 & the fee at AED 25,000. After the completion of the project, buyer agreed that the cost incurred was AED 200,000. Since the seller cost came in lower than the estimated cost, the seller shares the saving; that is 80% to the buyer & 20% to the seller. Calculate the final fee & final price
Brief Question:
Target cost
210,000
Price
235,000
Target fee
25,000
Sharing ratio
80%buyer/20%seller
Actual cost
200,000
Final Fee??
Final Price??

#### [Slide 32]
> Contract Type
Exercises about contract
Answer 1:
Final fee = Target fee + saving share
= Target fee + (Target cost – Actual cost) * sharing ratio for sellers
= 25,000 + ( 210,000 – 200,000) * 0.2
= 25,000 + 2,000 = 27,000
Final price = Actual cost + final fee
= 200,000 + 27,000 = 227, 000.
Actual cost is lower than the target cost, hence the seller receives more fees

#### [Slide 33]
> Contract Type
Exercises about contract
Question 2: In the FPIF contract, the target cost is estimated at AED 150,000 & the target fee at AED 30,000. After the completion of the project, buyer agreed that the cost incurred was AED 210,000. Since the seller cost came in higher than the estimated cost, the seller shares the added cost; that is 60% to the buyer & 40% to the seller. The ceiling price is AED 200,000. Calculate the final fee & final price, and Point of total assumption
Brief question:
Target cost
150,000
Price
180,000
Target fee
30,000
Sharing ratio
60%buyer/40%seller
Actual cost
210,000
Ceiling price
200,000
Final Fee
??
Final Price
??

#### [Slide 34]
> Contract Type
Exercises about contract
Answer 2:
Final fee = Target fee + seller share
= Target fee + (Target cost – Actual cost) * sharing ratio for sellers
= 30,000 + ( 150,000 – 210,000) * 0.4
= 30,000 – 60,000*0.4 = 6,000
Final price = Actual cost + final fee
= 210,000 + 6,000 = 216, 000 but ceiling price = 200,000  Final price = 200,000.
Actual cost is more than the target cost, hence the seller receives less fees

#### [Slide 35]
> Contract Type
Buyer vs Seller interest
Buyer
Best profit
Highest quality of product / Service
Less risk
Best price
Seller
Best product / service
Less risk

#### [Slide 36]
> Contract Type
Risks in contract type

#### [Slide 37]
> Processes
12.1 Plan Procurement Management
12.2 Conduct Procurement
12.3 Control Procurement

#### [Slide 38]
> Processes
12.1 Plan Procurement Management
12.2 Conduct Procurement
12.3 Control
Procurement
Initiating
Planning
Executing
Monitoring & Controlling
Closing

#### [Slide 39]
> Trends & Emerging Practices
Advances in tools
Online tools: give the buyers a single point where procurements can be advertised and provide sellers with a single source to find procurement documents and complete them directly online
More advanced risk management
Allocate specific risks in contract to those entities most capable of managing them
Changing contracting processes
Contractor works closely with the client in the procurement process to take advantage of discounts through quantity purchases or other special considerations
Use of internationally recognized standard contract forms

#### [Slide 40]
> Trends & emerging practices
Logistics and supply chain management
Management of the flow of materials becomes critical to successful completion
Primary sources/back-up sources of supplies identified early in the project
Technology and stakeholder relations
Use of technology including web cameras (webcams) to improve stakeholder communications and relations
Trial engagements
Engage several candidate sellers for initial deliverables and work products on a paid basis before making the full commitment to a larger portion of the project scope

#### [Slide 41]
> Tailoring of Procurement Management
Complexity of procurement
Is there one main procurement or are there multiple procurements at different times with different sellers that add to the complexity of the procurements?
Physical location
Are the buyers and sellers in the same location or reasonably close or in different time zones, countries, or continents?
Governance and regulatory environment
Are local laws and regulations regarding procurement activities integrated with the organization’s procurement policies?
Availability of contractors
Are there available contractors who are capable of performing the work?
How does this affect contract auditing requirements?

#### [Slide 42]
> Considerations for Agile/Adaptive environments
The collaborative working relationship between buyer & seller lead to a shared risk procurement model
Larger projects may use an adaptive approach for some deliverables:
Governing agreement such as a master services agreement (MSA) may be used for the overall engagement
Adaptive work is placed in an appendix or supplement

#### [Slide 43]
Common Quote
“Focus on studying. I know it’s hard but believe me, it’s going to be worth it”

#### [Slide 44]
2. Project Procurement Management processes

#### [Slide 45]
12.1 Plan Procurement Management

#### [Slide 46]
> Overview
The process of documenting project procurement decisions, specifying the approach, and identifying potential sellers.
Key benefit: whether to acquire outside support, what to acquire, how to acquire it, how much is needed, and when to acquire it.
Plan activities:
Prepare the procurement statement of work (SOW) or terms of reference (TOR).
Prepare a high-level cost estimate to determine the budget
Advertise the opportunity

#### [Slide 47]
> Overview
Plan activities:
Identify a short list of qualified sellers.
Prepare and issue bid documents.
Prepare and submit proposals by the seller.
Conduct a technical evaluation of the proposals including quality.
Perform a cost evaluation of the proposals.
Prepare the final combined quality and cost evaluation to select the winning proposal.

#### [Slide 48]
> Overview
Plan activities:
Determine if procurement is required
Full or partial procurement requirement
Make or Buy Analysis & decision
Identify & evaluate potential sellers
Decide on requirements (How, What, how much, When)
Can influence schedule, estimating & make or buy decision
Includes reviewing risks involved & type of contract

#### [Slide 49]
> ITTO
Source: page 466, PMBOK 6th Edition

#### [Slide 50]
> Process Flow
Source: page 467, PMBOK 6th Edition

#### [Slide 51]
> Inputs
Source: page 466, PMBOK 6th Edition

#### [Slide 52]
> Input
.1 Project Charter
Objectives
Project description
Summary milestones
Pre-approved financial resources
.2 Business Documents
Business case
Benefits management plan

#### [Slide 53]
> Input
.3 Project Management Plan
Scope management plan
Quality management plan
Resource management plan
Scope baseline (details in project scope management)
Project scope statement
Define scope & end product/service.
Provides constraints & assumptions
Provides acceptance criteria
List of deliverables
Work breakdown structure (WBS)
Hierarchical structure of the deliverables
Provides work for outsourcing
Work breakdown dictionary
Description of the work required for each deliverable

#### [Slide 54]
> Input
.4 Project documents
Milestone list: this list of major milestones show when the sellers are required to deliver their results.
Project team assignments: contain information on the skills and abilities of the project team and their availability to support the procurement activities.
Requirements documentation:
Technical requirements that the seller is required to satisfy,
Requirements with contractual and legal implications that may include health, safety, security, performance, environmental, insurance, intellectual property rights, equal employment opportunity, licenses, permits, and other nontechnical requirements.

#### [Slide 55]
> Input
.4 Project documents
Requirements traceability matrix: links product requirements from their origin to the deliverables that satisfy them.
Resource requirements: contain information on specific needs such as team and physical resources that may need to be acquired.
Risk register: provides the list of risks, along with the results of risk analysis and risk response planning. Refer to Template\3.29_Risk Register.doc
Stakeholder register: provides details on the project participants and their interests in the project, including regulatory agencies, contracting personnel, and legal personnel.

#### [Slide 56]
> Input
.5 Enterprise Environmental Factors (EEF)
Marketplace conditions
Products, services, and results in the marketplace
Sellers, including past performance or reputation
Typical terms and conditions for products, services
Unique local requirements
Legal advice regarding procurements
Contract management systems
Multi-tier supplier system of prequalified sellers
Financial accounting and contract payments system

#### [Slide 57]
> Input
.6 Organizational Process Assets (OPA)
Pre-approved seller lists
Formal procurement policies, procedures, and guidelines
Contract types
Fixed-price contracts
Cost-reimbursable contracts
Time & material contracts (T&M)

#### [Slide 58]
> Tool & Techniques
Source: page 466, PMBOK 6th Edition

#### [Slide 59]
> Tool & Technique
.1 Expert Judgment
WHO?
Procurement and purchasing,
Contract types and contract documents, and
Regulations and compliance topics.
TO DO:
To assess the inputs to and outputs
To develop proposals evaluate criteria
Verify Contract terms, conditions and Legal obligations

#### [Slide 60]
> Tool & Technique
.2 Data gathering
Market research
The process of gathering information at conferences, online reviews, and a variety of sources to identify market capabilities
Examination of industry and specific vendor capabilities from various sources
Leverage information gained to identify market capabilities

#### [Slide 61]
> Tool & Technique
.3 Data analysis
Make or Buy
Gathering data about product requirements & analyze them against available alternatives including purchase or internal manufacture.
Reasons to MAKE
Idle resources
Want to control
Confidential information
Reasons to BUY
Capacity and Capability
Exploit Opportunity
Shift risk (cost, time, or scope)

#### [Slide 62]
> Tool & Technique
.3 Data analysis (cont.)
Make or Buy (cont.)
Major factor to consider in the decision
It is important to consider scope of Make vs Buy Analysis; Renting or leasing is good if it is one time need
Purchasing is good when it is long term requirement
One of the main reasons to “buy” is to decrease risk to the project’s constraints. It is better to “make” if:
You have an idle plant or workforce.
You want to retain control.
The work involves proprietary information or procedures
Schedule
Cost
Budget
Contract Type
Proprietary
Information
Skills

#### [Slide 63]
> Tool & Technique
.4 Source selection analysis
Least cost
Qualifications only
Quality-based/highest technical proposal score
Quality and cost-based
Sole source
Fixed budget

#### [Slide 64]
> Tool & Technique
.5 Meetings
Meeting with team to formulate a procurement strategy
Meetings with potential bidders
Discuss approach, potential issues & seller evaluation

#### [Slide 65]
> Outputs
Source: page 466, PMBOK 6th Edition

#### [Slide 66]
> Output
.1 Procurement management plan
Plans describes how goods and services will be acquired from outside
How the procurement processes will be managed from developing procurement documents through contract closure
It contains:
Make or buy decisions	- Managing multiple suppliers & coordination
Type of contracts			- Risk management
Team responsibility		- Form/formal of procurement document
Evaluation criteria			- Procurement SOW
Procurement metrics		- Constraints and assumptions
Coordinating procurement with other project aspects, such as scheduling and performance reporting
Refer to Template\3.33_Procurement Management Plan.doc

#### [Slide 67]
> Output
.2 Procurement strategy
Delivery methods: are different for professional services versus construction projects.
Contract payment types:
Lump sum, firm fixed price, cost plus award fees, cost plus incentive fees, time and materials, target cost, …
Procurement phases: the procurement strategy can also include information on procurement phases.

#### [Slide 68]
> Output
.3 Bid documents
The documents utilized in bid and proposal activities
Request for Information (RFI)
provide various pieces of information related to a product or service or seller capability
Request for Proposal (RFP)
request a detailed proposal on how work will be accomplished with price
Invitation for Bid (IFB)
Same as RFP. (usually a sealed bidding processes used by Govt.)
Request for Quote (RFQ)
request price quotations from prospective sellers of common or standard products or services

#### [Slide 69]
> Output
.4 Procurement statement of work
Developed from the project scope baseline and defines related contract scope
It describes all the procurement item in detail
Written description: Clear, complete, and concise

#### [Slide 70]
> Output
.5 Source selection criteria
Used to compare sellers proposals based on documented selection criteria to rate or score proposals
Some possible source selection criteria are:
Understanding of need, overall or life-cycle cost
Technical capability, risk, Management approach
Technical approach, Warranty, Financial capacity
Production capacity and interest
Business size and type
…
Refer to Template\3.34_Source Selection Criteria.xls

#### [Slide 71]
> Output
.6 Make or buy decision
Decisions made regarding the external purchase or internal manufacture of a product. Formally document the decision
Document
internal
process
Document
external
process

#### [Slide 72]
> Output
.7 Independent cost estimates
Procuring organization may elect to either prepare its own independent estimate or have a cost estimate prepared by an outside professional estimator to serve as a benchmark on proposed responses.
Purpose to verify:
The procurement SOW was deficient or ambiguous
Prospective sellers either misunderstood or failed to respond fully to the procurement SOW

#### [Slide 73]
> Output
.8 Change requests
A decision that involves procuring goods, services, or resources typically requires a change request.
Change Request due to:
More clarity on the work -&> New scope addition
Project duration may change as Vendor selection process takes time
Cost may change based on Vendor & development approach (onsite/ offshore)
May cause Frustration
It will go though Integrated Change control process

#### [Slide 74]
> Output
.9 Project document updates
Lessons learned register
Milestone list
Requirements documentation
Requirements traceability matrix
Risk register
New risk, risk closure, attribute changes.
Stakeholder register
.10 Organizational process assets updates

#### [Slide 75]
> Output
.10 Organizational process assets updates
Include information
on qualified sellers
Source: page 481,
PMBOK 6th Edition

#### [Slide 76]
Anthony “Tony” Robbins
“Goals are like magnets. They’ll attract the things that make them come true.”

#### [Slide 77]
12.2 Conduct Procurements

#### [Slide 78]
> Overview
The process of obtaining seller responses, selecting a seller, and awarding a contract
It provides alignment of internal & external stakeholder expectations through established agreements
Seller list
Evaluate Seller
Selected Seller
Award Contract

#### [Slide 79]
> ITTO
Source: page 482,
PMBOK 6th Edition

#### [Slide 80]
> Process Flow
Source: page 483,
PMBOK 6th Edition

#### [Slide 81]
> Inputs
Source: page 482,
PMBOK 6th Edition

#### [Slide 82]
> Input
.1 Project management plan
Scope management plan: describes how the overall scope of work will be managed, including the scope performed by sellers.
Requirements management plan: describes how requirements will be analyzed, documented, and managed. The requirements management plan may include how sellers will manage the requirements they are under agreement to satisfy.
Communications management plan: describes how communications between buyers and sellers will be conducted.

#### [Slide 83]
> Input
.1 Project management plan
Risk management plan: is a component of the project management plan and describes how risk management activities will be structured and performed for the project.
Procurement management plan: contains the activities to be undertaken during the Conduct Procurements process.
Configuration management plan: defines those items that are configurable, those items that require formal change control, and the process for controlling changes to such items. It includes formats and processes for how sellers will provide configuration management in a way that is consistent with the buyer’s approach.
Cost baseline: includes the budget for the procurement as well as costs associated with managing the procurement process and sellers.

#### [Slide 84]
> Input
.2 Project documents
Lessons learned register: lessons learned earlier in the project with regard to conducting procurements can be applied to later phases in the project to improve the efficiency of this process.
Project schedule: identifies the start and end dates of project activities, including procurement activities. It also defines when contractor deliverables are due.
Requirements documentation: may include:
Technical requirements the seller is required to satisfy,
Requirements with contractual and legal implications that may include health, safety, security, performance, environmental, insurance, intellectual property rights, equal employment opportunity, licenses, permits, and other nontechnical requirements.
Risk register: each approved seller comes with its own unique set of risks, depending on the seller’s organization, the duration of the contract, the external environment, the project delivery method, the type of contracting vehicle chosen, and the final agreed-upon price.
Stakeholder register: contains all of the details about the identified stakeholders.

#### [Slide 85]
> Input
.3 Procurement documentation
Bid documents: include the RFI, RFP, RFQ, or other documents sent to sellers so they can develop a bid response.
Procurement statement of work: provides sellers with a clearly stated set of goals, requirements, and outcomes from which they can provide a quantifiable response.
Independent cost estimates: are developed either internally or by using external resources and provide a reasonableness check against the proposals submitted by bidders.
Source selection criteria: describe how bidder proposals will be evaluated, including evaluation criteria and weights. For risk mitigation, the buyer may decide to sign agreements with more than one seller to mitigate damage caused by a single seller having problems that impact the overall project.

#### [Slide 86]
> Input
.4 Seller proposals
Contains the information that will be used by an evaluation team to select one or more successful bidders (sellers).
Sellers proposal describing complete delivery approach, along with cost
.5 Enterprise environment factors
Local laws and regulations regarding procurements;
Local laws and regulations ensuring that the major procurements involve local sellers;
External economic environment constraining procurement processes;
Marketplace conditions;
Information on relevant past experience with sellers, both good and bad;Prior agreements already in place
Contract management systems.

#### [Slide 87]
> Input
.6 Organizational Process Assets (OPA)
List of pre-selected sellers
Organizational policies
Specific organizational template or guideline
Financial policies and procedures

#### [Slide 88]
> Tool & Techniques
Source: page 482,
PMBOK 6th Edition

#### [Slide 89]
> Tool & Technique
.1 Expert judgment
Proposal evaluation;
Technical or subject matter;
Relevant functional areas such as finance, engineering, design, development, supply chain management, etc.;
Industry regulatory environment;
Laws, regulations, and compliance requirements;
Negotiation.
.2 Advertising
Existing lists of potential sellers can often be expanded by placing advertisements
Some government jurisdictions require public advertising of certain types of procurement items
Most government jurisdictions require public advertising of pending government contracts

#### [Slide 90]
> Tool & Technique
.3 Bidder conferences
Meetings between buyer & sellers
Ensure a clear and common understanding of requirements
No bidders receive PREFERENTIAL treatment
Listen to EVERY question and every answer
Collecting questions from bidders
Arranging field visits

#### [Slide 91]
> Tool & Technique
.3 Bidder conferences (cont.)
In case of delay in proposal submission by one seller  Important considerations
Send details technical documents to Vendor, prior to the meeting
Send outline to the vendor & share actual documents during the meeting
Bring all Vendors together in a single room/single meeting
Meet Vendor individually when they are reluctant to share information

#### [Slide 92]
> Tool & Technique
.4 Data analysis
Proposal evaluation
The process of reviewing proposals provided by suppliers to support contract award decisions
Selection will be done based on seller responses to criteria and as per buyers procurement policies
6 techniques:
Screening system
Past performance history
Weighting system
Independent estimate
Proposal Review
Presentations

#### [Slide 93]
> Tool & Technique
.4 Data analysis (cont.)
Proposal evaluation (cont.)
4 techniques
Independent estimate
A process of using a third party to obtain and analyze information to support prediction of cost, schedule, or other items
If Significant differences found
Procurement SOW is Deficient or Ambiguous
OR Prospective sellers misunderstood & failed to respond fully to the procurement SOW

#### [Slide 94]
> Tool & Technique
.5 Interpersonal & Team Skills
Negotiation
Clarify the structure, requirements, and other terms of the purchases to be reflected in Final contract
Objective of negotiation
Obtain fair and reasonable price
Develop good relationship with the seller

#### [Slide 95]
> Tool & Technique
.5 Interpersonal & Team Skills (cont.)
Negotiations (cont.)
The negotiation tactics
Missing man			+ Delay
Deadline				+ Attack
Withdrawal				+ Fait accompli
Good guy / bad guy	+ Extreme demands
Limited authority		+ Personal insults
Main items to negotiate in following order
Scope	+ Schedule   + Price

#### [Slide 96]
> Outputs
Source: page 482,
PMBOK 6th Edition

#### [Slide 97]
> Output
.1 Selected sellers
Judged: Based on the proposal or bid evaluation
Negotiated: A draft contract will become actual contract when an award is made
Final senior management approval: For all complex, high value, high risk procurements prior to award

#### [Slide 98]
> Output
.2 Agreements
Procurement statement of work or major deliverables;
Schedule, milestones, or date by which a schedule is required;
Performance reporting;
Pricing and payment terms;
Inspection, quality, and acceptance criteria;
Warranty and future product support;
Incentives and penalties;
Insurance and performance bonds;
Subordinate subcontractor approvals;
General terms and conditions;
Change request handling; and
Termination clause and alternative dispute resolution mechanisms.

#### [Slide 99]
> Output
.3 Change requests
Change requests to the project management plan, its subsidiary plans, and other components are processed for review and disposition through the Perform Integrated Change Control process
.4 Project management plan updates
Requirements management plan: there may be changes to project  requirements due to changes identified by sellers.
Quality management plan: sellers may offer alternative quality standards or alternative solutions that impact the quality approaches defined in the quality management plan.
Communications management plan: as sellers are hired, the communications management plan is updated to incorporate their communications needs and approaches.

#### [Slide 100]
> Output
.4 Project management plan updates (cnt)
Risk management plan: each agreement and seller has its own set of risks that may require updates to the risk management plan. Specific risks are incorporated into the risk register.
Procurement management plan: updates may be required depending on the results of the contracting and negotiations processes.
Scope baseline: the project WBS and deliverables documented in the scope baseline are considered when performing procurement activities. Any one or all of these may change during the procurement process.
Schedule baseline: If there are delivery changes created by sellers that impact overall project schedule performance, the baseline schedule may need to be updated and approved to reflect the current expectations.
Cost baseline:  Contractor and materials prices can change frequently during the delivery of a project. These changes can occur because of fluctuating materials and labor prices created by the external economic environment and need to be incorporated into the cost baseline.

#### [Slide 101]
> Output
.5 Project document updates
Lesson learned register
Requirement documentation
Requirement traceability matrix
Resource calendars
Risk register
Stakeholder register
.6 Organizational process assets updates
Listings of prospective and prequalified sellers; and
Information on relevant experience with sellers, both good and bad.

#### [Slide 102]
12.3 Control Procurements

#### [Slide 103]
> Overview
The process of managing procurement relationships, monitoring contract performance, and making changes and corrections to contracts as appropriate
Managing procurement relationships
Monitoring contract performance
Making changes and corrections to contract
It ensures both seller’s & buyer’s performance meets procurement requirements according to agreement.

#### [Slide 104]
> Overview
Buyers obligation
Buyer ensure that they follow through on their own obligations
Quality will suffer if obligations are not met
Schedule/cost will impact if obligation are not meet
Process will ensure adherence to contract/agreements
Major processes where Buyer to focus
Monitor technical performance (Scope management)
Ensure seller meets agreed milestones (Time management)

#### [Slide 105]
> Overview
Major processes where Buyer to focus (cont.)
Ensure project cost is within the Budget (cost management)
Continually Verify Seller delivers agreed quality (quality management)
Contract risk has to be mitigated (Risk mitigation)
Multiple sellers scenario
Buyer
Seller1 (buyer for seller 3)
Seller 3
Seller2

#### [Slide 106]
> ITTO
Source: page 492,
PMBOK 6th Edition

#### [Slide 107]
> Process Flow
Source: page 493,
PMBOK 6th Edition

#### [Slide 108]
> Inputs
Source: page 492,
PMBOK 6th Edition

#### [Slide 109]
> Input
.1 Project management plan
Risk management plan: describes how risk activities created by sellers will be structured and performed for the project.
Procurement management plan: contains the activities to be performed during the Control Procurement process.
Change management plan: contains information about how seller-created changes will be processed.
Schedule baseline: if there are slippages created by sellers that impact overall project performance, the schedule may need to be updated and approved to reflect the current expectations.

#### [Slide 110]
> Input
.2 Project documents
Assumption log: documents the assumptions that have been made during the procurement process.
Lessons learned register: lessons learned earlier in the project can be applied further along in the project to improve contractor performance and the procurement process.
Milestone list: this list of major milestones shows when the sellers are expected to deliver their results.
Quality reports: can identify seller processes, procedures, or products that are out of compliance.
Requirements documentation:
Technical requirements the seller is required to satisfy,
Requirements with contractual and legal implications.

#### [Slide 111]
> Input
.2 Project documents (cont)
Requirements traceability matrix: links product requirements from their origin to the deliverables that satisfy them.
Risk register: each approved seller comes with its own unique set of risks, depending on the seller’s organization, the duration of the contract, the external environment, the project delivery method, the type of contracting vehicle chosen, and the final agreed-upon price.
Stakeholder register: includes information about identified stakeholders, including contracted team members, selected sellers, contracting officers, and other stakeholders who are involved in procurements

#### [Slide 112]
> Input
.3 Agreements
Are understanding between parties, including understanding of the duties of each party.
.4 Procurement Documentation
Includes the statement of work, payment information, contractor work performance information, plans, drawings, and other correspondence.
.5 Approved Change Requests
Include modifications to the terms and conditions of the contract, including the procurement statement of work (SOW), pricing, and descriptions of the products, services, or results to be provided

#### [Slide 113]
> Input
.6 Work Performance Data
Contains seller data on project status such as technical performance; activities that have started, are in progress, or have completed; and costs that have been incurred or committed.
.7 Enterprise Environmental Factors
Contract change control system,
Marketplace conditions,
Financial management and accounts payable system,
Buying organization’s code of ethics.
.8 Organizational Process Assets
Include procurement policies.

#### [Slide 114]
> Tool & Techniques
Source: page 492,
PMBOK 6th Edition

#### [Slide 115]
> Tool & Technique
.1 Expert judgments
Relevant functional areas such as finance, engineering, design, development, supply chain management, etc.;
Laws, regulations, and compliance requirements; and
Claims administration.
.2 Claims administration
The process of processing, adjudicating, and communicating contract claims
Claim administrations helps PM to solves disputes. Disputes in large projects with multiple sellers can be very complex.
How to resolve disputes
Manage according to the terms of contract
Follow documented procedures
It may have to be handled in accordance with alternative dispute resolution (ADR) typically following procedures established in the contract
NOTE: Settlement of all claims and disputes through negotiation is the preferred method

#### [Slide 116]
> Tool & Technique
.3 Data analysis
Performance reviews
Structured review of seller’s progress to deliver project scope & quality, within cost & on schedule
It can include a review of seller-prepared documentation and buyer inspections, as well as quality audits conducted during seller’s execution of the work
Performance review objective:
To identify seller’s performance
Successes or failures
Progress with respect to the Procurement SOW
Contract noncompliance
Allow the buyer to quantify
Seller’s demonstrated ability
Inability to perform work

#### [Slide 117]
> Tool & Technique
.3 Data analysis (cont.)
Earned value analysis (EVM)
SV, CV, SPI, CPI
Trend analysis:
develop forecast estimate at completion (EAC) for cost performance to see if performance is improving or deteriorating.
.4 Inspection
Structured review of the work being performed by the contractor.
.5 Audits
Structured review of the procurement process.

#### [Slide 118]
> Outputs
Source: page 492,
PMBOK 6th Edition

#### [Slide 119]
> Output
.1 Closed procurements
The buyer, usually through its authorized procurement administrator, provides the seller with formal written notice that the contract has been completed
.2 Work performance information
Includes information on how a seller is performing by comparing the deliverables received, the technical performance achieved, and the costs incurred and accepted against the SOW budget for the work performed.

#### [Slide 120]
> Output
Work Performance Data
Work Performance Reports
Control Procurement T&T
- Inspections and Audit
- Change Control System
- Performance Review
Work Performance Information

#### [Slide 121]
> Output
.3 Procurement documentation updates
Includes the contract with all supporting schedules, requested unapproved contract changes, and approved change requests
.4 Change requests
A formal proposal to modify any document, deliverable, or baseline
Change requests
Processed through Integrated Change Control
Requested but unresolved changes which are documented leads to disputes
Change requests going through disputes are not implemented

#### [Slide 122]
> Output
.5 Project management plan updates
Risk management plan: each agreement and seller has its own set of risks that may require updates to the risk management plan.
Procurement management plan: contains the activities to be undertaken during the procurement process.
Schedule baseline: if there are significant schedule changes created by sellers that impact overall project schedule performance, the baseline schedule may need to be updated and approved to reflect the current expectations.
Cost baseline: contractor and material costs can change frequently during the delivery of a project.

#### [Slide 123]
> Output
.6 Project document updates
Lessons learned register: can be updated with techniques that were effective in maintaining the scope, schedule, and cost of the procured items.
Resource requirements: as the work progresses by the contractors, there may be changes to the resource requirements resulting from work being done that is not in accordance with the planned work schedule.

#### [Slide 124]
> Output
.6 Project document updates (cont)
Requirements traceability matrix: the requirements traceability matrix is updated with information on requirements that have been satisfied.
Risk register: each approved seller comes with its own unique set of risks, depending on the seller’s organization, the duration of the contract, the external environment, the project delivery method, the type of contracting vehicle chosen, and the final agreed-upon price.
Stakeholder register: as the work progresses through the execution phase, the contractors and suppliers may change

#### [Slide 125]
> Output
.7 Organizational Process Assets Updates
Payment schedules and requests: all payments should be made in accordance with the procurement contract terms and conditions.
Seller performance evaluation documentation: is prepared by the buyer and documents the seller’s ability to continue to perform work on the current contract, indicates whether the seller can be allowed to perform work on future projects, or rates how well the seller is performing the project work or has performed in the past.

#### [Slide 126]
> Output
.7 Organizational Process Assets Updates (cont)
Prequalified seller lists updates: are lists of potential sellers who are previously qualified
Lessons learned repository: should be archived in the lessons learned repository to improve procurements on future projects.
Procurement file: a complete set of indexed contract documentation, including the closed contract, is prepared for inclusion with the final project files.

#### [Slide 127]
6. Other Concepts

#### [Slide 128]
> Key concepts
Force majeure
a standard disclaimer used in a contract that refers to 'Acts of God'. It describes a situation in which neither the seller nor the purchaser, can be held accountable or responsible for the events
LOI – Letter of intent
The buyer states they intend to hire the seller. This is not legally binding
Privity
The prime contractor can use sub-contractors. Since the sub is contracted to the Prime and not to the buyer, the buyer has no contractual control over the sub

#### [Slide 129]
> Key concepts
Waivers
these are contract statements specifying that rights under the contract may not be waived unless agreed to by both parties. As the project manager, make sure that you do not intentionally or unintentionally give up a right in the contract
Intellectual Property
defines who owns any patents, designs, trademarks, copyrights, orproduct that was developed during the course of the contract
Indemnification or Liability
defines who is responsible for injury, damage, or accidents

#### [Slide 130]
> Key concepts
Non-competitive forms of procurement
Sole source provider is the only provider for the product or service available.
Single source provider is a preferred vendor, usually one that does an exemplary job and provides a high level of service for the particular product or service.

#### [Slide 131]
Process Interaction

#### [Slide 133]
Summary
Procurement management process
Procurement management plan
Contract types
PM’s role in procurement
Procurement documents
Procurement performance review
Make-or-buy analysis
Bidder conferences
Risk and contract type
Source selection criteria
Weighting system
Screening system
Financial closure
Conflict with procurement manager
Procurement audit
Formal acceptance
Negotiation objectives/tactics
 Next slide

#### [Slide 134]
Summary
Privity
Centralized/ decentralized contracting
Price/ Target price/ Ceiling price
Letter of intent
Qualified seller lists
Sharing ratio
Profit
Procurement audit
Procurement file
Force majeure

#### [Slide 135]
Next Objectives
Stakeholder engagement process
Stakeholder
Stakeholder analysis
Stakeholder engagement
Relationships with stakeholders
Stakeholder engagement plan
Stakeholder engagement plan & communications management plan
Power and interest grid
Salience model
> And More.

#### [Slide 136]
Thank you

#### [Slide 137]
Relaxing …

---

## PM3_13 – Chương 13: Project Stakeholder Management (Quản lý Các bên liên quan)
*Nguồn file gốc: `PM3_13.Project Stakeholder Management_v1.1.pptx` (110 slides)*

#### [Slide 1]
Project Stakeholder Management

#### [Slide 3]
Objectives
Stakeholder definition
Stakeholder engagement
Stakeholder management process
Stakeholder engagement plan
Stakeholder involvement
Stakeholder analysis
Stakeholder engagement assessment matrix
Stakeholder register
Stakeholder expectations

#### [Slide 4]
Content
Project Stakeholder Management overview
Project Stakeholder Management processes
13.1 Identify Stakeholders
13.2 Plan Stakeholder Engagement
13.3 Manage Stakeholder Engagement
13.4 Monitor Stakeholder Engagement
Summary

#### [Slide 5]
1. Project StakeholderManagement overview

#### [Slide 6]
> Overview
Who are stakeholders?
Project stakeholders are those entities within or outside an organization which
Have an interest or a gain upon a successful completion of a project
May have a positive or negative influence or impact in the project completion
Project stakeholders are individuals, groups, or organizations who may affect, be affected by, or perceive themselves to be affected by a decision, activity, or outcome of a project

#### [Slide 7]
> Overview
Identifying the people, groups, or organizations that could impact or be impacted by project
To analyze stakeholder expectations & their impact on project, &
To develop appropriate management strategies for effectively engaging stakeholders in project decision and execution

#### [Slide 8]
> Overview
Analyzing & documenting relevant information regarding their interests, involvement, interdependencies, influence, & potential impact on project success.
Lay foundation for project success
Right stakeholder identification is the first step
Knowing your stakeholder, give you ability to manage them
Helps PM to define strategy to manage stakeholders

#### [Slide 9]
> PMI’s philosophy
PMI emphasize on the word “ACTIVELY” when it comes to stakeholder management
PM shall actively manage stakeholders to
Obtain project acceptance
Negotiate and influence stakeholders for decisions favorable to project
Obtain approval for change requests if necessary
Obtain approval on deliverables
Identifying and managing stakeholders make the difference between  success and failure.

#### [Slide 10]
> Overview
The process of identifying and engaging stakeholders is iterative.
Identification, prioritization, and engagement should be reviewed and updated routinely at least when:
The project moves through different phases in its life cycle
Current stakeholders are no longer involved in the work of the project
New stakeholders become members of the project’s stakeholder community
There are significant changes in the organization or the wider stakeholder community

#### [Slide 11]
> Processes
13.1 Identify Stakeholders
13.3 Manage Stakeholder Engagement
13.4 Monitor Stakeholder Engagement
13.2 Plan Stakeholder Engagement

#### [Slide 12]
> Processes
13.2 Plan Stakeholder Engagement
13.3 Manage Stakeholder
Engagement
13.4 Monitor
Stakeholder Engagement
13.1 Identify Stakeholders
Initiating
Planning
Executing
Monitoring & Controlling
Closing

#### [Slide 13]
> Process
Source: page 504, PMBOK 6th Edition

#### [Slide 14]
> Trends & Emerging Practices
Identify all stakeholders.
Ensure that all team members are involved in stakeholder engagement activities.
Review the stakeholder community regularly.
Consult with stakeholders who are most affected by the work or outcomes of the project.
Capturing the value of effective stakeholder engagement, both positive and negative.

#### [Slide 15]
> Tailoring of Stakeholder Management
Stakeholder diversity
How many stakeholders are there?
Complexity of stakeholder relationships
How complex are the relationships within the stakeholder community?
Communications technology
What communication technology is available?
How diverse is the culture within the stakeholder community?
The more networks a stakeholder or stakeholder group participates in, the more complex the networks of information and misinformation the stakeholder may receive
What support mechanisms are in place to ensure that best value is achieved from the technology?

#### [Slide 16]
> Considerations for Agile/Adaptive Environments
To facilitate timely, productive discussion and decision making, adaptive teams engage with stakeholders directly.
Regular interactions with the stakeholder community throughout the project mitigate risk, build trust, and support adjustments earlier in the project cycle.
Agile methods promote aggressive transparency of information sharing to surface as quickly as possible any misalignment, dependency, or other issue.

#### [Slide 17]
2. Project StakeholderManagement processes

#### [Slide 18]
13.1 Identify Stakeholders

#### [Slide 19]
> Overview
The process of identifying project stakeholders regularly and analyzing and documenting relevant information regarding their interests, involvement, interdependencies, influence, and potential impact on project success.
The key benefit of this process is that it enables the project team to identify the appropriate focus for engagement of each stakeholder or group of stakeholders.
This process is performed periodically throughout the project as needed.

#### [Slide 20]
> Overview
Initial Stakeholder Register
Ongoing Stakeholder Identification
Revisit initial stakeholder list
Project stakeholders changes occurs though out project life cycle
Help PM to focus on the stakeholder relationship

#### [Slide 21]
> ITTO
Source: page 507, PMBOK 6th Edition

#### [Slide 22]
> Process Flow
Source: page 508, PMBOK 6th Edition

#### [Slide 23]
> Inputs
Source: page 507, PMBOK 6th Edition

#### [Slide 24]
> Input
.1 Project Charter
Identifies the key stakeholder list. It may also contain information about the responsibilities of the stakeholders.
.2 Business Documents
Business case: identifies the project objectives and identifies an initial list of stakeholders affected by the project.
Benefits management plan: describes the expected plan for realizing the benefits claimed in the business case.

#### [Slide 25]
> Input
.3 Project Management Plan
Communications management plan: includes a source of knowledge about the project’s stakeholders.
Stakeholder engagement plan: identifies the management strategies and actions required to effectively engage stakeholders.
.4 Project Documents
Change log: may introduce a new stakeholder or change the nature of an existing stakeholder’s relationship to the project.
Issue log: records issues that may introduce new stakeholders to the project or change the type of participation of existing stakeholders.
Requirements documentation: can provide information on potential stakeholders.

#### [Slide 26]
> Input
.5 Agreements
The parties of an agreement are project stakeholders. The agreement can contain references to additional stakeholders.
.6 Enterprise Environmental Factors
Organizational culture, political climate, and governance framework;
Government or industry standards (regulations, product standards, and codes of conduct);
Global, regional, or local trends and practices or habits;
Geographic distribution of facilities and resources.

#### [Slide 27]
> Input
.7 Organizational Process Assets
Stakeholder register templates and instructions;
Stakeholder register from previous projects;
Lessons learned repository with information about the preferences, actions, and involvement of stakeholders

#### [Slide 28]
> Tool & Techniques
Source: page 507, PMBOK 6th Edition

#### [Slide 29]
> Tool & Technique
.1 Expert Judgment
Understanding the politics and power structures in the organization,
Knowledge of the environment and culture of the organization and other affected organizations including customers and the wider environment,
Knowledge of the industry or type of project deliverable,
Knowledge of individual team member contributions and expertise.

#### [Slide 30]
> Tool & Technique
.2 Data Gathering
Questionnaires and surveys: can include one-on-one reviews, focus group sessions, or other mass information collection techniques.
Brainstorming: include brainstorming and brain writing

#### [Slide 31]
> Tool & Technique
.3 Data analysis
Stakeholder Analysis
Understand Organization environment
Identify Roles, interests, expectations, influence
Identify Supporters (champions) & Challengers
Assess stakeholder reactions
Leverage relationships
5 steps to analysis stakeholder
1.Identify stakeholders
2.Analyze & Assess
3.Classify or Group
4.Conduct Meetings
5.Document details

#### [Slide 32]
> Tool & Technique
.3 Data analysis (cont.)
Stakeholder Analysis (cont.)
Step 1
Interviews
Workshop meetings
Document review
Expert judgment
1.Identify stakeholders
2.Analyze & Assess
3.Classify or Group
4.Conduct Meetings
5.Document details

#### [Slide 33]
> Tool & Technique
.3 Data analysis (cont.)
Stakeholder Analysis (cont.)
Step 2
Needs & Requirements
Motivate & attitude
Stakeholder potential
Impact on project
Relationship
1.Identify stakeholders
2.Analyze & Assess
3.Classify or Group
4.Conduct Meetings
5.Document details

#### [Slide 34]
> Tool & Technique
.3 Data analysis (cont.)
Stakeholder Analysis (cont.)
Step 3
Power/Interest grid
Power/Influence grid
Influence/Interest grid
Salience mode
1.Identify stakeholders
2.Analyze & Assess
3.Classify or Group
4.Conduct Meetings
5.Document details

#### [Slide 35]
> Tool & Technique
.3 Data analysis (cont.)
Stakeholder Analysis (cont.)
Power/ Interest grid
Document the interests and motivations
Identify conflicting interests
Identify relationships between stakeholders
Determine the level of participation required

#### [Slide 36]
> Tool & Technique
.3 Data analysis (cont.)
Stakeholder Analysis (cont.)
Power/ Influence grid
Document interests & level of influence
Identify stakeholders that can make project unsuccessful
Identify stakeholders whose influence evolves
Determine communication media and style

#### [Slide 37]
> Tool & Technique
.3 Data analysis (cont.)
Stakeholder Analysis (cont.)
Influence/ interest grid

#### [Slide 38]
> Tool & Technique
.3 Data analysis (cont.)
Stakeholder Analysis (cont.)
Salience mode
Power: to influence project (coercive, financial or material, brand or image)
Legitimacy: of relationship & actions in terms of desirability, properness or appropriateness
Urgency: of the requirements in terms of criticality & time sensitivity for stakeholder

#### [Slide 39]
> Tool & Technique
.3 Data analysis (cont.)
Stakeholder Analysis (cont.)
Type of stakeholder
Champions
Neutral
Challenger
Decision maker

#### [Slide 40]
> Tool & Technique
.3 Data analysis (cont.)
Stakeholder Analysis (cont.)
Step 4: Meetings
Step 5: Stakeholder register
Refer to Template\2.3_Stakeholder Register.doc
Document Analysis:
Assess available project documentation & lessons learned from previous projects to identify stakeholders
1.Identify stakeholders
2.Analyze & Assess
3.Classify or Group
4.Conduct Meetings
5.Document details

#### [Slide 41]
> Tool & Technique
.4 Data representation
Power/interest grid, power/influence grid, or impact/influence grid: each of these techniques supports a grouping of stakeholders according to their level of authority (power), level of concern about the project’s outcomes (interest), ability to influence the outcomes of the project (influence), or ability to cause changes to the project’s planning or execution.
Stakeholder cube: provides a model with multiple dimensions that improves the depiction of the stakeholder community as a multidimensional entity and assists with the development of communication strategies.

#### [Slide 42]
> Tool & Technique
.4 Data representation
Salience model: describes classes of stakeholders based on assessments of their power (level of authority or ability to influence the outcomes of the project), urgency (need for immediate attention, either time-constrained or relating to the stakeholders’ high stake in the outcome), and legitimacy (their involvement is appropriate).
Directions of influence: classifies stakeholders according to their influence on the work of the project or the project team itself.
Prioritization: prioritizing stakeholders may be necessary for projects with a large number of stakeholders, where the membership of the stakeholder community is changing frequently, or when the relationships between stakeholders and the project team or within the stakeholder community are complex

#### [Slide 43]
> Tool & Technique
.5 Meetings
Interview
Workshop meetings
Virtual group

#### [Slide 44]
> Outputs
Source: page 507, PMBOK 6th Edition

#### [Slide 45]
> Output
.1 Stakeholder Register
Identification information: name, organizational position, location and contact details, and role on the project.
Assessment information: major requirements, expectations, potential for influencing project outcomes, and the phase of the project life cycle where the stakeholder has the most influence or impact.
Stakeholder classification: internal/external, impact/influence/power/interest, upward/downward/outward/ sideward, or any other classification model chosen by the project manager.
.2 Change Requests
As stakeholder identification continues throughout the project, new stakeholders, or new information about stakeholders, may result in a change request to the product, project management plan, or project documents.

#### [Slide 46]
> Output
.3 Project Management Plan Updates
Requirements management plan: newly identified stakeholders can impact how requirements activities will be planned, tracked, and reported.
Communications management plan: stakeholder communication requirements and agreed-upon communications strategies are recorded in the communications management plan.
Risk management plan: where stakeholder communication requirements and agreed-upon communications strategies affect the approach to managing risk on the project, this is reflected in the risk management plan.
Stakeholder engagement plan: agreed-upon communications strategies for identified stakeholders are recorded in the stakeholder engagement plan.

#### [Slide 47]
> Output
.4 Project Documents Updates
Assumption log: much of the information about the relative power, interest, and engagement of stakeholders is based on assumptions.
Issue log: new issues raised as a result of this process are recorded in the issue log.
Risk register: new risks identified during this process are recorded in the risk register and managed using the risk management processes

#### [Slide 48]
13.2 Plan Stakeholder Engagement

#### [Slide 49]
> Overview
The process of developing approaches to involve project stakeholders based on their needs, expectations, interests, and potential impact on the project.
The key benefit is that it provides an actionable plan to interact effectively with stakeholders

#### [Slide 50]
> Overview

#### [Slide 51]
> ITTO
Source: page 516, PMBOK 6th Edition

#### [Slide 52]
> Process Flow
Source: page 517, PMBOK 6th Edition

#### [Slide 53]
> Inputs
Source: page 516, PMBOK 6th Edition

#### [Slide 54]
> Input
.1 Project Charter
Contains information on the project purpose, objectives, and success criteria that can be taken into consideration when planning how to engage stakeholders.
.2 Project Management Plan
Resource management plan: contain information regarding roles and responsibilities of the team and other stakeholders listed in the stakeholder register.
Communications management plan: the communications strategies for stakeholder management and their implementation plans are both inputs to, and recipients of, information from processes in Project Stakeholder Management.
Risk management plan: may contain risk thresholds or risk attitudes that can assist in the selection of the optimal stakeholder engagement strategy mix

#### [Slide 55]
> Input
.3 Project Documents
Assumption log: contains information about assumptions and constraints and may be linked to specific stakeholders.
Change log: contains changes to the original scope of the project. It usually links to specific stakeholders because they fall into categories of requesting certain changes, making decisions about change requests, or being impacted by the implementation of approved changes.

#### [Slide 56]
> Input
.3 Project Documents (cont)
Issue log: managing and resolving issues contained in the issue log will require additional communications with the stakeholders affected.
Project schedule: the schedule contains activities that may be linked to specific stakeholders as owners or executors.
Risk register: contains the identified risks of the project and usually links them to the specific stakeholders as either risk owners or as subject to risk impact.
Stakeholder register: provides the list of project stakeholders including additional classification data and other information.

#### [Slide 57]
> Input
.4 Agreements
When planning for the engagement of contractors and suppliers, coordination usually involves working with the procurement/contracting group in the organization to ensure contractors and suppliers are effectively managed.
.5 Enterprise Environmental Factors
Organizational culture, political climate, and governance framework;
Personnel administration policies;
Stakeholder risk appetites;
Established communication channels;
Global regional or local trends, practices, or habits;
Geographic distribution of facilities and resources.

#### [Slide 58]
> Input
.6 Organizational Process Assets
Corporate policies and procedures for social media, ethics, and security;
Corporate policies and procedures for issue, risk, change, and data management;
Organizational communication requirements;
Standardized guidelines for development, exchange, storage, and retrieval of information;
Lessons learned repository with information about the preferences, actions, and involvement of stakeholders;
Software tools needed to support effective stakeholder engagement

#### [Slide 59]
> Tool & Techniques
Source: page 516, PMBOK 6th Edition

#### [Slide 60]
> Tool & Technique
.1 Expert Judgment
Politics and power structures in the organization and outside the organization,
Environment and culture of the organization and outside the organization,
Analytical and assessment techniques to be used for stakeholder engagement processes,
Communication means and strategies,
Knowledge from previous projects of the characteristics of stakeholders and stakeholder groups and organizations involved in the current project that may have been involved in previous similar projects.

#### [Slide 61]
> Tool & Technique
.2 Data Gathering
The results of stakeholder analysis are compared with information from other organizations or other projects that are considered to be world class.
.3 Data Analysis
Assumption and constraint analysis: analysis of current assumptions and constraints may be conducted in order to tailor appropriate engagement strategies.
Root cause analysis: identifies underlying reasons for the level of support of project stakeholders in order to select the appropriate strategy to improve their level of engagement.

#### [Slide 62]
> Tool & Technique
.4 Decision Making
Prioritization/ranking. Stakeholder requirements need to be prioritized and ranked, as do the stakeholders themselves. Stakeholders with the most interest and the highest influence are often prioritized at the top of the list
.5 Data Representation
Mind mapping: is used to visually organize information about stakeholders and their relationship to each other and the organization.
Stakeholder engagement assessment matrix: the engagement level of stakeholders can be classified as follows: unaware, resistant, neutral, supportive, leading.

#### [Slide 63]
> Tool & Technique

#### [Slide 64]
> Tool & Technique
.6 Meetings
Experts and project team defines the required engagement level of all stakeholders
This information will be a part of stakeholder engagement plan

#### [Slide 65]
> Outputs
Source: page 516, PMBOK 6th Edition

#### [Slide 66]
> Output
.1 Stakeholder Engagement Plan
The stakeholder engagement plan is a component of the project management plan that identifies the strategies and actions required to promote productive involvement of stakeholders in decision making and execution. It can be formal or informal and highly detailed or broadly framed, based on the needs of the project and the expectations of stakeholders.
The stakeholder engagement plan may include but is not limited to specific strategies or approaches for engaging with individuals or groups of stakeholders.

#### [Slide 67]
13.3 Manage Stakeholder Engagement

#### [Slide 68]
> Overview
Communicating & working with stakeholders to meet their needs/ expectations, address issues as they occur, & foster appropriate stakeholder engagement in project activities throughout project life cycle
It allows PM to increase support & minimize resistance from stakeholders, significantly increasing the chances to achieve project success
Communicating & working with stakeholder
Meet needs, expectations, address issues
Foster stakeholders engagement

#### [Slide 69]
> Overview
Proactively manage stakeholder engagement
Engage stakeholders at appropriate project stage
Re-confirm stakeholders continues commitment
Meet stakeholders expectations through negotiation & communication. Communication is the key.
Anticipate potential concerns & address issues
Clarifying and resolving issues that have been identified

#### [Slide 70]
> ITTO
Source: page 523, PMBOK 6th Edition

#### [Slide 71]
> Process Flow
Source: page 524,
PMBOK 6th Edition

#### [Slide 72]
> Inputs
Source: page 523, PMBOK 6th Edition

#### [Slide 73]
> Input
.1 Project Management Plan
Communications management plan: describes the methods, formats, and technologies used for stakeholder communication.
Risk management plan: describes the risk categories, risk appetites, and reporting formats that can be used to manage stakeholder engagement.
Stakeholder engagement plan: provides guidance and information on managing stakeholder expectations.
Change management plan: describes the process for submitting, evaluating and implementing changes to the project.

#### [Slide 74]
> Input
.2 Project Documents
Change Log
Use to document changes that occur during a project
Communicate Changes & their impact to appropriate stakeholders
Changes will go through Perform Integrated Change Control process

#### [Slide 75]
> Input
.2 Project Documents (cont.)
Issue log: any project or stakeholder concerns are documented in the issue log, as well as any assigned action items associated with managing the issue.
Lessons learned register: lessons learned earlier in the project with regard to managing stakeholder engagement can be applied to later phases in the project to improve the efficiency and effectiveness of this process.
Stakeholder register: provides the list of project stakeholders and any information needed to execute the stakeholder engagement plan

#### [Slide 76]
> Input
.3 Enterprise Environmental Factors
Organizational culture, political climate, and governance structure of the organization;
Personnel administration policies;
Stakeholder risk thresholds;
Established communication channels;
Global, regional, or local trends, practices, or habits;
Geographic distribution of facilities and resources.

#### [Slide 77]
> Input
.4 Organizational Process Assets
Corporate policies and procedures for social media, ethics, and security;
Corporate policies and procedures for issue, risk, change, and data management;
Organizational communication requirements;
Standardized guidelines for development, exchange, storage, and retrieval of information;
Historical information from previous similar projects.

#### [Slide 78]
> Tool & Techniques
Source: page 523, PMBOK 6th Edition

#### [Slide 79]
> Tool & Technique
.1 Expert Judgment
Politics and power structures in the organization and outside the organization;
Environment and culture of the organization and outside the organization;
Analytical and assessment techniques to be used for stakeholder engagement processes;
Communication methods and strategies;
Characteristics of stakeholders, stakeholder groups, and organizations involved in the current project that may have been involved in previous projects;
Requirements management, vendor management, and change management.

#### [Slide 80]
> Tool & Technique
.2 Communication Skills
Conversations, both formal and informal;
Issue identification and discussion;
Meetings;
Progress reporting;
Surveys.

#### [Slide 81]
> Tool & Technique
.3 Interpersonal and Team Skills
Conflict management: the project manager should ensure that conflicts are resolved in a timely manner.
Culture awareness: is used to help the project manager and team to communicate effectively by considering cultural differences and the requirements of stakeholders.
Negotiation: is used to achieve support or agreement that supports the work of the project or its outcomes and to resolve conflicts within the team or with other stakeholders.
Observation/conversation: is used to stay in touch with the work and attitudes of project team members and other stakeholders.
Political awareness: is achieved through understanding the power relationships within and around the project.

#### [Slide 82]
> Tool & Technique
.4 Ground Rules
Defined in the team charter set the expected behavior for project team members, as well as other stakeholders, with regard to stakeholder engagement.
.5 Meetings
Decision-making,
Issue resolution,
Lessons learned and retrospectives,
Project kick-off,
Sprint planning,
Status updates

#### [Slide 83]
> Outputs
Source: page 523, PMBOK 6th Edition

#### [Slide 84]
> Output
.1 Change Requests
As a result of managing stakeholder engagement, changes to the project scope or product scope may emerge.
.2 Project Management Plan Updates
Communications management plan: is updated to reflect new or changed stakeholder requirements.
Stakeholder engagement plan: is updated to reflect new or changed management strategies required to effectively engage stakeholders. .3 Project Documents Updates

#### [Slide 85]
> Output
.2 Project Management Plan Updates (cont)
Issue log: may be updated to reflect an update to, or the development of, an issue log entry.
Lessons learned register: is updated with effective or ineffective approaches to managing stakeholder engagement so that information can be used in the current project or future projects.
Stakeholder register: may be updated based on new information provided to stakeholders about resolved issues, approved changes, and general project status

#### [Slide 86]
13.4 Monitor Stakeholder Engagement

#### [Slide 87]
> Overview
The process of monitoring project stakeholder relationships and tailoring strategies for engaging stakeholders through modification of engagement strategies and plans.
The key benefit of this process is that it maintains or increases the efficiency and effectiveness of stakeholder engagement activities as the project evolves and its environment changes.
Monitoring stakeholder relationship
Adjusting strategies and plans
Engaging stakeholders

#### [Slide 88]
> ITTO
Source: page 530, PMBOK 6th Edition

#### [Slide 89]
> Process Flow
Source: page 531,
PMBOK 6th Edition

#### [Slide 90]
> Inputs
Source: page 530, PMBOK 6th Edition

#### [Slide 91]
> Input
.1 Project Management Plan
Resource management plan: identifies the methods for team member management.
Communications management plan: describes the plans and strategies for communication to the project’s stakeholders.
Stakeholder engagement plan: defines the plan for managing stakeholder needs and expectations.

#### [Slide 92]
> Input
.2 Project Documents
Issue log: documents all the known issues related to the project and stakeholders.
Lessons learned register: can be applied in later phases of the project to improve the efficiency and effectiveness of engaging stakeholders.
Project communications: include the project communications that have been distributed to stakeholders as defined in the communications management plan and the stakeholder engagement plan.

#### [Slide 93]
> Input
.2 Project Documents (cont)
Risk register: contains the identified risks for the project, including those related to stakeholder engagement and interactions, their categorization, and list of potential responses.
Stakeholder register: contains stakeholder information that includes but is not limited to stakeholder identification, assessment, and classification.

#### [Slide 94]
> Input
3 Work Performance Data
Contains data on project status such as which stakeholder are supportive of the project, and their level and type of engagement
.4 Enterprise Environmental Factors
Organizational culture, political climate, and governance framework;
Personnel administration policies;
Stakeholder risk thresholds;
Established communication channels;
Global, regional, or local trends, practices, or habits;
Geographic distribution of facilities and resources

#### [Slide 95]
> Input
.5 Organizational Process Assets
Corporate policies and procedures for social media, ethics, and security;
Corporate policies and procedures for issue, risk, change, and data management;
Organizational communication requirement;
Standardized guidelines for development, exchange, storage, and retrieval of information;
Historical information from previous projects.

#### [Slide 96]
> Tool & Techniques
Source: page 530, PMBOK 6th Edition

#### [Slide 97]
> Tool & Technique
.1 Data Analysis
Alternatives analysis: can be used to evaluate options to respond to variances in the desired results of stakeholder engagement.
Root cause analysis: can be used to determine the basic underlying reason that stakeholder engagement is not having the planned effect.
Stakeholder analysis: helps to determine the position of stakeholder groups and individuals at any particular time in the project.

#### [Slide 98]
> Tool & Technique
.2 Decision Making
Multi-criteria decision analysis: criteria for successful stakeholder engagement are prioritized and weighted to identify the most appropriate choice.
Voting: can be used to select the best response for a variance in stakeholder engagement.
.3 Data Representation
The stakeholder engagement assessment matrix monitors stakeholder engagement through tracking changes in level of engagement for each stakeholder
.4 Communication Skills
Feedback: is used to ensure that the information to stakeholders is received and understood.
Presentations: provide clear information to stakeholders.

#### [Slide 99]
> Tool & Technique
.5 Interpersonal and Team Skills
Active listening: is used to reduce misunderstandings and other miscommunication.
Culture awareness: help the project manager to plan communications based on the cultural differences and requirements of stakeholders and team members.

#### [Slide 100]
> Tool & Technique
.5 Interpersonal and Team Skills (cont)
Leadership: successful stakeholder engagement requires strong leadership skills to communicate the vision and inspire stakeholders to support the work and outcomes of the project.
Networking: ensures access to information about levels of engagement of stakeholders.
Political awareness: is used to understand the strategies of the organization, understand who wields power and influence in this arena, and to develop an ability to communicate with these stakeholders.

#### [Slide 101]
> Tool & Technique
.6 Meetings
Types of meetings include status meetings, standup meetings, retrospectives, and any other meetings as agreed upon in the stakeholder engagement plan to monitor and assess stakeholder engagement levels.
Meetings are no longer limited by face-to-face or voice-to-voice interactions. While face-to-face interactions are ideal, they can be expensive. Teleconferencing and technology bridge the gap and provide numerous ways to connect and conduct a meeting

#### [Slide 102]
> Outputs
Source: page 530, PMBOK 6th Edition

#### [Slide 103]
> Output
.1 Work Performance Information
Includes information about the status of stakeholder engagement, such as the level of current project support and compared to the desired levels of engagement as defined in the stakeholder engagement assessment matrix, stakeholder cube, or other tool.
.2 Change Requests
Include corrective and preventive actions to improve the current level of stakeholder engagement.

#### [Slide 104]
> Output
.3 Project Management Plan Updates
Resource management plan: team responsibilities for stakeholder engagement activities may need to be updated.
Communications management plan: the project’s communication strategies may need to be updated.
Stakeholder engagement plan: information about the project’s stakeholder community may need to be updated.

#### [Slide 105]
> Output
.4 Project Documents Updates
Issue log: information in the issue log indicates stakeholder attitudes and may need to be updated.
Lessons learned register: is updated with information on challenges and how they could have been avoided.
Risk register: may need to be updated with responses to stakeholder risks.
Stakeholder register: is updated with information as a result of monitoring stakeholder engagement

#### [Slide 106]
Nikos Kazantzukis
“In order to succeed, we must first believe that we can.”

#### [Slide 107]
Process Interaction

#### [Slide 108]
Summary
Stakeholder definition
Stakeholder engagement
Stakeholder management process
Stakeholder engagement plan
Stakeholder involvement
Stakeholder analysis
Stakeholder engagement assessment matrix
Stakeholder register
Stakeholder expectations

#### [Slide 109]
Thank you

#### [Slide 110]
Relaxing …

---

## PM3_14 – Chương 14: Project Formula (Tổng hợp Công thức PERT, EVM, Dự báo & Tài chính)
*Nguồn file gốc: `PM3_14.Project Formular_v1.1.pdf` (40 slides)*

#### [Slide 1]
Project Formula

#### [Slide 3]
Objectives
• Three point estimation
– Triangular Distribution
– Beta Distribution
• Earned value management
– Schedule variance
– Cost variance
• Forecasting
– Estimate at completion
– Estimate to completion
– TCPI
• Miscellaneous formulas
– Net present value
– Profit margin
– Internal rate return
– Payback period
– The future value

#### [Slide 4]
Content
1. Three point estimation
2. Earned value management
3. Forecasting
4. Miscellaneous formula

#### [Slide 5]
1. Three point estimate

#### [Slide 6]
> Overview
• Project schedule is the most important task which depends
on the activity estimation done by team.
• Correctness of schedule heavily depends on the accuracy of
the duration of all project activities.
• There are three basic techniques most widely used to
estimate activity duration and build the schedule.
– Analogous Estimating
– Parametric Estimating
– Three Point Estimates

#### [Slide 7]
> Three-Point Estimating
• Accuracy improves by considering estimation uncertainty
and risk using three estimates to define an approximate
range for an activity’s cost.
O - Optimistic
• Based on analysis
of the best-case
scenario
M - Most likely
• Based on realistic
effort assessment for
required work & any
predicted expenses
(or ML)
P – Pessimistic
• Based on analysis
of the worst-case
scenario

#### [Slide 8]
> Formula
• 3 types for calculating three point estimation
Triangular
Distribution
• Estimated
effort = (O +
M + P) /3
Beta distribution
or PERT
• Estimated
effort = (O +
4M + P) /6
Standard Deviation
(SD)
• Estimated =
(P – O)/6

#### [Slide 9]
> Example
• Let us assume that our 3 estimates (Optimistic, Pessimistic &
Most Likely) for Task A were 45 minutes, 225 minutes and 90
minutes respectively
– Task A based on Triangle distribution =(45+225+90)/3 = 120 minutes
– Task A based on PERT = (45+90*4+225)/6 = 105 minutes
• Noted:
– Estimated value at Optimistic < Estimated value at Most Likely <
Estimated value at Pessimistic

#### [Slide 10]
2. Earned Value Management

#### [Slide 11]
> Overview
• It combines SCOPE, SCHEDULE, & RESOURCE
measurements to assess project performance and progress.
• It integrates the scope ,cost & schedule baselines, to form
the performance baseline

#### [Slide 12]
> Overview
PV – Plan Value
• It is authorized
budget planned for
work to be
accomplished. Also
known as Budgeted
Cost of Work
Scheduled (BCWS).
Total of PV (PMB or
BAC)
AC – Actual Cost
• It is the realized cost
incurred for the work
performed on an
activity during a
specific time period
Earned value (EV)
• It is amount of
money earned from
completed work in a
given time. Earned
Value is also known
as Budgeted Cost of
Work Performed
(BCWP).

#### [Slide 13]
> Example
• Earned value Calculation based on the Percentage
completion
• Example of status of task one has
– PV = 10,000
– Percentage complete = 50%
– AC = 6,000
Only 50% of work completed
EV = 50% of PV
EV = 50% of 10,000 = 5,000

#### [Slide 14]
> Example
• Example of status of project
Earned Value of this project = 16,000
Schedule
Plan value
(PV)
Percentage
complete
Actual
cost (AC)
Earned Value (EV
Task 1
10,000
100%
9,000  1 * 10,000 =  10,000
Task 2
8,000
75%
6,000  0.75 * 8,000 = 6,000

#### [Slide 15]
> Variance & Performance index
• SV is a measure of schedule performance on a project.
• EVM & SV are best used with CPM (critical path methodology) scheduling & risk
management
• It indicates when a project is falling behind or is ahead of its baseline schedule
Schedule variance (SV)
• It measure of cost performance on a project
• It indicates relationship of performance to costs spent
Cost variance (CV)
• SPI is a measure of progress achieved compared to progress planned on a project
• It measures how efficiently the project team is using its time
Schedule performance index (SPI)
• CPI is a measure of the value of work completed compared to the actual cost
• It measures the cost efficiency for the work completed
Cost performance index (CPI)

#### [Slide 16]
> Formula
• SV = EV - PV
• CV = EV – AC
• SPI = EV / PV
• CPI = EV / AC

#### [Slide 17]
> Variance & Performance index
Plan value (PV)
Earned Value
(EV)
Actual cost
(AC)
SV = EV – PV
CV = EV - AC
SPI =
EV/PV
CPI =
EV/AC
1,000
1,200
-200
-400
0.8
0.67
1,500
1,200
1,800
-300
-600
0.8
0.67
•
CPI Index
– > 1: Under budget  You are
earning more than the
spending
– < 1: Over budget  You are
earning less than the spending
– = 1: On budget (planned cost)
•
SPI Index
– > 1: Ahead of schedule  More
work has been completed than the
planned work
– < 1: Behind schedule  Less work
is completed than the planned
work
– = 1: On schedule

#### [Slide 18]
Variance & Performance index

#### [Slide 19]
> Variance & Performance index

#### [Slide 20]
Forecasting

#### [Slide 21]
> Overview
• Forecasting is used to come up with a future performance
or result of the project
• It gives project sponsors/management an early visibility on
of what may go wrong and help take preventive decision
– Estimate at Completion (EAC)
– Estimate to Completion (ETC)
– To Complete Performance Index (TCPI)

#### [Slide 22]
> EAC
• Estimate at Completion (EAC)
– As the project progresses, forecast for estimate at completion
(EAC) may develop based on project performance.
– If BAC is no longer viable, forecasted EAC should be
considered.
– EAC involves making projections of conditions & events in
the project’s future based on current performance & other
knowledge.
– Forecasts are generated, updated, and reissued based on
work performance data.
– EACs are typically based on the actual costs incurred for work
completed, plus an estimate to complete (ETC) the remaining
work

#### [Slide 23]
> EAC
• Estimate at Completion (cont.)
– Budgeted Rate
• Absorb the Variance (originally planed budgeted rate)
– Current Progress
• Take the ongoing project trend (CPI & SPI or only CPI)
– Erroneous scenario
• Re-estimate the remaining portion

#### [Slide 24]
> EAC
• Estimate at Completion (cont.)
– Based on budgeted rate or current CPI is abnormal
• EAC = AC + (BAC – EV)
– Based on CPI or CPI will stay the same for the rest of the project
• EAC = AC + (BAC – EV)/CPI = BAC / CPI
– Based on SPI & CPI or both CPI & SPI influence remaining work
• EAC = AC + [(BAC – EV)/(CPI * SPI)]
– Erroneous scenario or original estimate is no longer valid
• EAC = AC + Bottom up estimate

#### [Slide 25]
> ETC & VAC
• Estimate to Completion (ETC)
– ETC tell you, how much money you need to complete the task at
hand
– ETC = BAC - EV
• VAC (Variance at completion) shows whether project is
forecasted to finish under or over budget
– VAC = BAC – EAC
– VAC % = VAC / BAC

#### [Slide 26]
> TCPI
• TCPI (To complete performance index)
– TCPI is the measure of the cost performance that is required to be
achieved with the remaining resources in order to meet a specified
management goal
– Ratio of cost to finish outstanding work to remaining budget
– If BAC is no longer viable, forecasted EAC should be approved, use
in the TCPI calculation

#### [Slide 27]
> TCPI
• TCPI = Work
remaining / Fund
remaining
– Option 1: based
on the BAC
• TCPI = (BAC – EV)
/ (BAC – AC)
= 7,500 / 3,000
= 2.5

#### [Slide 28]
> TCPI
• TCPI = Work
remaining / Fund
remaining
– Option 2: based
on the EAC
• TCPI = (BAC – EV)
/ (EAC – AC)
= 7,500 / 9,000
= 0.83

#### [Slide 29]
> TCPI
• TCPI – To complete performance index
– < 1
• Project is in a comfortable position
– > 1
• Project have to perform with better cost performance than the
past cost performance
– = 1
• Project can continue with the same cost performance

#### [Slide 30]
> Variance Analysis
Compare cost performance over time, schedule activities or work
packages overrunning and under running the budget, and estimated
funds needed to complete work in progress.
Variance analysis is used in EVM for determining cause, impact, and
corrective actions
Cost (CV = EV – AC)
Schedule (SV = EV – PV) VAC = BAC - EAC
An important aspect of project cost control includes determining
the cause and degree of variance relative to the cost baseline and
deciding whether corrective or preventive action is required

#### [Slide 31]
Miscellaneous formulas

#### [Slide 32]
> Concepts
• Net present value (NPV)
– The total present value (PV) of a time series of cash flows
– It is a standard method for using the time value of money to
appraise long-term projects
• Profit = Revenue – Costs
• Profit Margin = Profit / Revenue
• Evaluating efficiency of investment. Bigger ROI is better
– ROI = (Gain – Cost) / Gain

#### [Slide 33]
> Concepts
• Internal Rate of Return
– Interest rate received for an investment consisting of payments and
income that occur at regular periods
– Bigger IRR is better
• Payback period
– The time it takes to recover your investment in the project before
you start accumulating profit
– Smaller payback period is better

#### [Slide 34]
> Concepts
• Money – value depends on time
– Receiving AED 100 today has different meaning than receiving it
after 1 year
– Present value is value as of Today (PV)
– Future value is future value (FV)
• The future value (FV)
– It refers to a method of calculating how much present value (PV) of
an asset or cash will be worth at a specific time in the future
• Future Value = Present Value (1 + interest rate) ^ numbers of
years (FV = PV (1 + R)^ N)

#### [Slide 35]
> Future value
Present Value (PV
= 1,000
Years: 2 years
Interest: 5% (0.05)
• FV = PV (1 + R) ^
N = 100 (1+0.05)
^2 = 1,102.5

#### [Slide 36]
> Present Value
• The present value (PV)
– The value of an expected income(as of date of valuation)
– PV <= FV because money has interest-earning potential
– To calculate PV discount FV by interest rate
PV = FV / [(1 + R)^N]
Future Value (FV =
1,000
Years: 2 years
Interest: 4% (0.04)
PV =
1,000/[(1+0.04)
^2] = 924

#### [Slide 37]
> Others
•
Expected Monetary Value
– EMV for a project is calculated by multiplying the value of each possible
outcome by its probability of occurrence and adding the products
together
– EMV = Probability * Impact
•
Communications Channels
– Number of channels = N * (N – 1) / 2
– N: Number of stakeholders
•
Activity Duration Range
– Beta distribution +/- SD
•
Total Float
– LS – ES = LF - EF

#### [Slide 38]
Summary
• Three point estimation
– Triangular Distribution
– Beta Distribution
• Earned value management
– Schedule variance
– Cost variance
• Forecasting
– Estimate at completion
– Estimate to completion
– TCPI
• Miscellaneous formulas
– Net present value
– Profit margin
– Internal rate return
– Payback period
– Present value
– Future value

#### [Slide 39]
Thank you

#### [Slide 40]
Relaxing …

---

## PM3_15 – Chương 15: Professional and Social Responsibility (Đạo đức & Trách nhiệm Nghề nghiệp)
*Nguồn file gốc: `PM3_15.Professional and Social Responsibility_v1.0-5.pdf` (40 slides)*

#### [Slide 1]
Professional and
Responsibilities

#### [Slide 3]
Content
1. PM’s Code of Ethics and
Professional Conduct & Vision and
Applicability
2. Responsibility / Respect / Honesty
/ Fairness
3. PMI Ethical Decision-Making
Framework
4. Examples

#### [Slide 4]
1. Overview

#### [Slide 5]
Code of
Ethics
Respons
ibility
Respect
Honesty
Fairness
> Overview
• PM’s Code of Ethics and Professional
Conduct (www.pmi.org) , breaks
professional and social responsibility
into Responsibility, Fairness, Respect,
Honesty
• Unethical behavior
– Hurts the project
– Hurts the organization
– Hurts the profession
– Hurts the reputation

#### [Slide 6]
> Overview
• PMI-isms in Professional & Social Responsibility
1. You will not get involved with PMI to promote your
own business
2. You have a duty of loyalty to PMI
3. Give equal access for all to submit a proposal when
handling PMI chapter work
4. Don’t allow anyone to cheat on PMP exam
5. No one will copy PMP exam prep materials
6. No telling questions on the PMP exam
7. Promote PMI and PMP exam in your organization

#### [Slide 7]
> Overview
• Aspirational standards
– Make decisions based on the best interests of the company,
rather than your own best interest. Not put personal gain over
the needs of the project
– Only accept assignments you are qualified to complete
– Deal with problems, fulfill the commitments that you
undertake – do what you say you will do, Do the right thing
– Report unethical behavior and violations
– Protect proprietary information, follow the copyright laws
– Follow the right process

#### [Slide 8]
> Overview
• Mandatory standards
– Uphold the policies, rules, regulations and laws that govern
our work professional and volunteer activities
– Report violations to the code when you have factual proof of
violations to appropriate management & to those affected by
the conduct
– Pursue disciplinary action against an individual who relation
against a person raising ethical concerns

#### [Slide 9]
> Overview
• Common questions related to code of ethics
– Bribes: aren’t always cash. They can be anything ranging from
free trips to tickets to a ball game
– Copyright infringement : it’s never OK to use anything without
permission. Books, articles, music, software... you always need to
ask before using it
– Shortcuts: you might see a question or two that asks if you really
need to follow all of the processes
– Being responsible to the community is even more important
than running a successful project

#### [Slide 10]
> Vision and Purpose
•
The purpose of this Code is to instill confidence in the project
management profession and to help an individual become a
better practitioner. We do this by establishing a profession-wide
understanding of appropriate behavior. We believe that the
credibility and reputation of the project management profession
is shaped by the collective conduct of individual practitioners
•
This Code of Ethics and Professional Conduct will serve as a
catalyst for others to study, deliberate, and write about ethics and
values. Further, we hope that this Code will ultimately be used to
build upon and evolve our profession

#### [Slide 11]
> Persons to Whom the Code Applies
• All PMI members
• Individuals who are not members of PMI but meet one or
more of the following criteria:
– Non-members who hold a PMI certification
– Non-members who apply to commence a PMI certification process
– Non-members who serve PMI in a volunteer capacity

#### [Slide 12]
2. Responsibility / Respect /
Honesty / Fairness

#### [Slide 13]
> Responsibility
• Responsibility is our duty to take ownership for the
decisions we make or fail to make, the actions we take or
fail to take, and the consequences that result
• Aspirational Standards
– We make decisions and take actions based on the best interests of
society, public safety, and the environment
– We accept only those assignments that are consistent with our
background, experience, skills, and qualifications
– We fulfill the commitments that we undertake – we do what we say
we will do

#### [Slide 14]
> Responsibility
• Aspirational Standards (cont.)
– When we make errors or omissions, we take ownership and make
corrections promptly. When we discover errors or omissions caused
by others, we communicate them to the appropriate body as soon
they are discovered. We accept accountability for any issues
resulting from our errors or omissions and any resulting
consequences
– We protect proprietary or confidential information that has been
entrusted to us
– We uphold this Code and hold each other accountable to it

#### [Slide 15]
> Responsibility
• Mandatory Standards
– Regulations and Legal Requirements
• We inform ourselves and uphold the policies, rules, regulations and laws
that govern our work, professional, and volunteer activities
• We report unethical or illegal conduct to appropriate management and,
if necessary, to those affected by the conduct
– Ethics Complaints
• We bring violations of this Code to the attention of the appropriate
body for resolution
• We only file ethics complaints when they are substantiated by facts
• We pursue disciplinary action against an individual who retaliates
against a person raising ethics concerns

#### [Slide 16]
> Respect
• Respect is our duty to show a high regard for ourselves,
others, and the resources entrusted to us. Resources
entrusted to us may include people, money, reputation, the
safety of others, and natural or environmental resources.
• An environment of respect engenders trust, confidence,
and performance excellence by fostering mutual
cooperation—an environment where diverse perspectives
and views are encouraged and valued

#### [Slide 17]
> Respect
• Aspirational Standards
– We inform ourselves about the norms and customs of others and
avoid engaging in behaviors they might consider disrespectful
– We listen to others’ points of view, seeking to understand them
– We approach directly those persons with whom we have a conflict
or disagreement
– We conduct ourselves in a professional manner, even when it is not
reciprocated

#### [Slide 18]
> Respect
• Mandatory Standards
– We negotiate in good faith
– We do not exercise the power of our expertise or position to
influence the decisions or actions of others in order to benefit
personally at their expense
– We do not act in an abusive manner toward others
– We respect the property rights of others

#### [Slide 19]
> Fairness
• Fairness is our duty to make decisions and act impartially
and objectively. Our conduct must be free from competing
self interest, prejudice, and favoritism
• Aspirational Standards
– We demonstrate transparency in our decision-making process
– We constantly reexamine our impartiality and objectivity, taking
corrective action as appropriate
– We provide equal access to information to those who are
authorized to have that information
– We make opportunities equally available to qualified candidates

#### [Slide 20]
> Fairness
• Mandatory Standards
– Conflict of Interest Situations
• We proactively and fully disclose any real or potential conflicts of interest
to the appropriate stakeholders
• When we realize that we have a real or potential conflict of interest, we
refrain from engaging in the decision making process or otherwise
attempting to influence outcomes, unless or until: we have made full
disclosure to the affected stakeholders; we have an approved mitigation
plan; and we have obtained the consent of the stakeholders to proceed

#### [Slide 21]
> Fairness
• Mandatory Standards
– Favoritism and Discrimination
• We do not hire or fire, reward or punish, or award or deny
contracts based on personal considerations, including but not
limited to, favoritism, nepotism, or bribery
• We do not discriminate against others based on, but not limited
to, gender, race, age, religion, disability, nationality, or sexual
orientation
• We apply the rules of the organization (employer, Project
Management Institute, or other group) without favoritism or
prejudice

#### [Slide 22]
> Honesty
• Honesty is our duty to understand the truth and act in a
truthful manner both in our communications and in our
conduct
• Aspirational Standards
– We earnestly seek to understand the truth
– We are truthful in our communications and in our conduct
– We provide accurate information in a timely manner
– We make commitments and promises, implied or explicit, in good
faith
– We strive to create an environment in which others feel safe to tell
the truth

#### [Slide 23]
> Honesty
• Mandatory Standards
– We do not engage in or condone behavior that is designed to
deceive others, including but not limited to, making misleading or
false statements, stating half-truths, providing information out of
context or withholding information that, if known, would render our
statements as misleading or incomplete
– We do not engage in dishonest behavior with the intention of
personal gain or at the expense of another

#### [Slide 24]
3. PMI Ethical Decision-Making
Framework

#### [Slide 25]
> Overview
• The following lists PMI
Ethical Decision Making
Framework steps

#### [Slide 26]
> Step 1
• Assessment: Make sure you have all the facts about the
ethical dilemma and ask these questions:
– Does it abide by the law?
– Does it align with the PMI Code of Ethics and Professional
Conduct?
– Does it agree with your employer’s and client’s code of
ethics and conduct?
– Does it align with your ethical values and those of the
surrounding culture?

#### [Slide 27]
> Step 2
• Alternatives: Consider your choices by asking the
following questions:
– Have you listed possible alternative choices?
– Have you considered pros and cons for each possible
choice?

#### [Slide 28]
> Step 3
• Analysis: Identify your candidate decision and test its
validity with these questions:
– Will your candidate decision have a positive impact or prevent harm
to project managers, PMI staff or volunteers, clients, your
employer’s organization, other stakeholders, the environment, or
future generations?
– Does your candidate decision take cultural differences into account?
– Looking back, will this decision seem like a good idea a year from
now?
– Are you free from external inﬂuence to make this decision?
– Are you in a calm and unstressed state of mind?

#### [Slide 29]
> Step 4
• Application: Apply ethical principles to your candidate
decision by asking these questions:
– Would your choice result in the greatest good?
– Would your choice treat others as you would like to be
treated?
– Would your choice be fair and beneficial to all concerned?

#### [Slide 30]
> Step 5
• Action: Make a decision after considering these questions:
– Are you willing to accept responsibility for your decision?
– Could you make your decision public and feel good about
it?
– Are you ready to act?

#### [Slide 31]
4.Examples

#### [Slide 32]
> Question 1
When checking the calendar of a team member to schedule a
meeting, you see she has scheduled a meeting with a key
stakeholder that you were not informed of. The BEST
approach would be to:
a) Avoid mentioning it to the team member but continue to
watch her activities
b) Notify your boss about the problem
c) Address the concern with the team member's boss
d) Address the concern with the team member

#### [Slide 33]
> Answer 1
• Answer D
• Explanation: Not mentioning the issue to the team member
is withdrawal. Notifying your boss or the team member’s
boss would not be appropriate until you learn the root
cause of the problem. Always look for the choice that deals
with and solves the problem. In this case, the best course of
action is to address your concern with the team member
directly

#### [Slide 34]
> Question 2
You are in the middle of a project when you discover that a software
seller for your project is having major difficulty keeping employees
due to a labor dispute. Many other projects in your company are
also using the company’s services. What should you do?
a)
Attempt to keep the required people on your project
b) Tell the other project managers in your company about the labor
problem
c)
Contact the company and advise that you will cancel the
company’s work on your project unless the labor dispute is
settled
d) Cease doing business with the company

#### [Slide 35]
> Answer 2
•
Answer B
•
Explanation: Attempting to keep the required people on your
project puts your interests over those of your company, so it
cannot be the best choice. There is no indication that the labor
dispute has caused any problems, so there is no need to cancel
this work or to cease doing business with the company. The best
choice would be to inform others in your company about the
labor dispute.

#### [Slide 36]
> Question 3
Three students from another country are working as interns on a project. The
project manager has arranged for some games to play as team-building
activities to help create a close-knit sense of team with the group members.
At the event where the activities are taking place, the three students refuse to
participate, claiming the behavior involved is unacceptable in their country
and they would be very uncomfortable participating. What should the
project manager do?
a)
He should tell the students they need to become familiar with how things
are done in this country and they must play along.
b)
He should excuse the students from playing and arrange to discuss with
them alternative team-building activities they would be more comfortable
with.
c)
He should report the students to their functional manager and request they
be removed from the project since their attitude will have a negative impact
on the project.
d)
He should tell the students they are excused from the activities and to not
attend any team building activities in the future.

#### [Slide 37]
> Answer 3
•
Answer B
•
Explanation: Insisting that the team members participate is forcing
them to do something that is unacceptable in their culture.
Requesting their removal from the project penalizes the team
members for expressing their cultural preferences, which is not a
valid reason to remove them. Excluding them from all future team
building does not show respect for their culture, and would have a
negative impact on the project. Excusing them from playing, and
discussing alternative activities for the whole team with which they
would be more comfortable is best because it demonstrates
respect for cultural differences.

#### [Slide 38]
Summary
• PM’s Code of Ethics and Professional Conduct
• Responsibility
• Respect
• Honesty
• Fairness
• PMI Ethical Decision-Making Framework
• Exam

#### [Slide 39]
Thank you

#### [Slide 40]
Relaxing …