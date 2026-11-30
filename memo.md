# Teardown sản phẩm AI: Figma

- **Sản phẩm:** Figma (figma.com): công cụ thiết kế giao diện cộng tác, đang thêm AI (Figma AI, Figma Make, Figma agent, Weave, MCP server)
- **Họ tên:** Nguyễn Ngọc Quang
- **Mã học viên:** 2A202603773
- **Ngày làm:** 30/11/2026

### Vì sao chọn Figma

Với hầu hết sản phẩm AI, câu hỏi "model mạnh lên thì sản phẩm còn đứng ở đâu" vẫn chỉ là giả thuyết. Với Figma, nó đang diễn ra ngay lúc này.

**Bị tấn công từ chính nhà cung cấp.** Figma không tự làm model mà thuê của Anthropic, OpenAI, Google. Ngày 17/04/2026, Anthropic ra Claude Design và cổ phiếu FIG giảm khoảng 7% trong ngày; theo một số bài báo, ngay trước đó Mike Krieger (Anthropic) rời HĐQT Figma (*giả định*, chưa tìm được nguồn chính thức). Google cũng chuyển Stitch thành canvas thiết kế "AI‑native". Bên dưới, các startup như Paper (paper.design), Lovable, v0 cùng giành mảng agent thiết kế và dựng prototype. Phần "gõ prompt ra giao diện" mà Figma đang bán, đối thủ nào cũng làm được.

**Nhưng Figma đang giữ những thứ mà một ô chat không có:**

- **Một hệ sinh thái nghề nghiệp.** Designer UI/UX học nghề, làm portfolio và tuyển dụng trên Figma (*giả định*, dựa trên quan sát chứ không có số liệu). Community với UI kit, plugin, file mẫu, cùng hội nghị Config, tạo ra một "ngôn ngữ chung" của ngành. Khoảng 13 triệu MAU, trong đó 2/3 không phải designer: PM, dev, marketer đều đã quen mở file Figma.
- **Dữ liệu của chính doanh nghiệp.** Design system, component, token và nhiều năm lịch sử file của từng công ty nằm trong Figma, cùng với quyền truy cập, SSO và hợp đồng enterprise (95% Fortune 500 dùng Figma). Rời Figma không phải đổi một công cụ, mà là dọn cả một hệ thống đang được sửa hằng tuần.
- **Vị trí giữa design và code.** Qua Dev Mode và MCP server, chính agent code của đối thủ (Claude Code, Cursor) đang đọc Figma để lấy spec. MCP usage tăng 3 lần chỉ trong một quý (Q3/2026).

Bài teardown này vì vậy xoay quanh một câu hỏi: **khi đối thủ đồng thời là nhà cung cấp model, những tài sản nào ở trên thực sự giữ được khách?** Tín hiệu ban đầu là có: NDR vẫn ở 131% vào Q3/2026, sáu tháng sau khi Claude Design ra mắt. §3 sẽ bóc từng lớp để xem lớp nào bền, lớp nào chỉ đang bù cho model yếu.

---

## §1 Timeline: các nước đi lớn

| Thời điểm | Nước đi | Bối cảnh | Vì sao lớn | Link |
|---|---|---|---|---|
| 26/06/2024 | Ra **Figma AI** tại Config 2024. Một tuần sau phải tắt Make Designs vì sinh ra bản gần giống app Weather của Apple | Thương vụ Adobe mua Figma (20 tỷ USD) vừa đổ vỡ 12/2023 | Lần đầu đặt AI vào lõi sản phẩm, và lần đầu thấy lớp "gọi model sinh UI" mỏng đến đâu | [Figma blog](https://www.figma.com/blog/introducing-figma-ai/) · [TechCrunch](https://techcrunch.com/2024/07/02/figma-disables-its-ai-design-feature-that-appeared-to-be-ripping-off-apples-weather-app/) |
| 07/05/2025 | Ra **Figma Make**: prompt → prototype chạy được, chạy trên Claude 3.7 Sonnet | Làn sóng vibe coding (Lovable, v0, Bolt) đang lên | Bước vào sân của app builder AI. Cược vào lớp *giao diện + prompt* | [Giới thiệu Make](https://www.figma.com/blog/introducing-figma-make/) |
| 06/2025 | Ra **Dev Mode MCP server** (beta): Cursor, Claude Code, VS Code đọc thẳng file Figma | Agent code bùng nổ, trong đó có công cụ của chính Anthropic | Figma thành nguồn dữ liệu cho agent của hãng khác. Cược vào lớp *tích hợp + dữ liệu riêng*. Tới Q3/2026, MCP usage tăng 3x QoQ | [Help center](https://help.figma.com/hc/en-us/articles/35281350665623) · [Q3/2026](https://www.sec.gov/Archives/edgar/data/0001579878/000162828026070133/q326pressrelease.htm) |
| 07/2025 | **IPO trên NYSE (FIG).** S‑1 tự ghi AI là rủi ro cho biên lợi nhuận và cho nhu cầu dùng Figma | 13 triệu MAU (Q1/2025) | Số liệu AI phải công khai mỗi quý. Rủi ro "model làm thay" thành văn bản pháp lý | [The Register](https://www.theregister.com/2025/07/01/figma_files_to_go_public/) · [S‑1/A](https://www.sec.gov/Archives/edgar/data/1579878/000162828025035381/figma-sx1a.htm) |
| 12/2025 → 03/2026 | **Thu tiền AI theo mức dùng:** hạn mức credit theo seat, mua thêm khi vượt | Chi phí inference ăn vào biên lợi nhuận | Bỏ "AI miễn phí kèm seat". Người dùng phản ứng mạnh (xem §2) | [Figma blog](https://www.figma.com/blog/updates-to-ai-credits-in-figma/) |
| 24/06/2026 | Config 2026: **Figma agent**, **code layers** (canvas sync với repo), gắn **Weave** (mua lại Weavy 10/2025) vào Design panel | Anthropic ra Claude Design (17/04/2026), cổ phiếu FIG giảm khoảng 7% trong ngày | Trả lời hãng model bằng cách kéo code thật và agent vào canvas. Cược vào lớp *cầu nối design–code* | [AIM](https://analyticsindiamag.com/ai-news/figma-unveils-ai-agents-and-code-native-design-tools-at-config-2026) · [DesignRush](https://news.designrush.com/anthropic-claude-design-launch-figma) |

---

## §2 JTBD và bốn lực

### JTBD chính

> **Khi** đội sản phẩm ra một tính năng mới, **tôi muốn** mọi màn hình, dù do người vẽ hay do AI sinh, đều dùng đúng design system của công ty, **để** sản phẩm vẫn nhất quán khi đội lớn lên và số màn hình do AI sinh ngày càng nhiều.

**Người dùng cụ thể:** product designer trong một công ty phần mềm có design system riêng (khách trả trên 10.000 USD/năm là nhóm Figma báo cáo riêng), cùng PM và frontend dev làm chung.

**Mặt cảm xúc và xã hội:** designer muốn được xem là người giữ chất lượng sản phẩm, không phải người bị AI thay, và muốn kỹ năng Figma của mình vẫn có giá trị khi đi xin việc. Công ty muốn giữ quyền kiểm soát thương hiệu, phân quyền và dữ liệu thiết kế.

**Figma thắng lần đầu thế nào:** trước Figma, đội phải nối Sketch, InVision, Zeplin và gửi file `final_v7_really_final.sketch` qua Slack. Figma gom tất cả về một file trên trình duyệt. Câu hỏi hôm nay không còn là "bỏ Sketch sang Figma" mà là **"có bỏ Figma sang công cụ của hãng model không"**.

**Vì sao AI làm JTBD này khó hơn, không dễ hơn:** AI sinh màn hình rất nhanh, nhưng chỉ nơi chứa design system mới biết màn hình nào là "đúng" với công ty. Sinh càng nhiều, càng cần một nguồn chuẩn.

### JTBD phụ (nảy ra cùng AI)

> **Khi** có một ý tưởng tính năng, **tôi muốn** có ngay một prototype bấm được, **để** thuyết phục sếp hoặc thử với người dùng trước khi tốn công thiết kế chi tiết.

Đây là việc Figma Make, Claude Design, Google Stitch, Lovable, v0 cùng tranh nhau. **Điểm mấu chốt của bài:** JTBD chính là giữ nhất quán cho nhiều người trên một hệ thống chung, còn JTBD phụ là việc một người làm với model. Hai việc có độ dày lớp bọc rất khác nhau (xem §3).

### Bốn lực (cho JTBD chính, xét một đội đang cân nhắc bỏ Figma sang Claude Design hoặc Google Stitch)

| Lực | Cụ thể |
|---|---|
| **Đẩy** (Figma phiền ở đâu) | Hạn mức AI credit hết nhanh, sửa lỗi của AI vẫn bị trừ credit, mua thêm thì đắt ([forum](https://forum.figma.com/share-your-feedback-26/figma-make-ai-credit-limits-not-feasible-51713)). AI của Figma có thể đi sau một bước vì phải chờ model của hãng khác (*giả định*), và từng có vụ Apple Weather (07/2024, [TechCrunch](https://techcrunch.com/2024/07/02/figma-disables-its-ai-design-feature-that-appeared-to-be-ripping-off-apples-weather-app/)) |
| **Kéo** (công cụ của hãng model hút ở đâu) | Model mới nhất có ngay trong ô chat, không cần seat Figma, gõ prompt là ra prototype. Đã trả tiền Claude hoặc Gemini cho việc khác thì dùng luôn (*giả định*) |
| **Thói quen** (giữ ở lại Figma) | Design system, component, hàng nghìn file cũ, plugin và quyền truy cập của cả công ty đều ở trong Figma. Designer đã đầu tư nhiều năm vào kỹ năng Figma. Dev và agent code đã đọc spec qua Dev Mode và MCP |
| **Nỗi lo** (lo khi đổi) | Bản AI sinh ra có đúng thương hiệu không khi không có design system đầy đủ. Mất canvas nhiều người sửa cùng lúc (Claude Design "lacks the multi‑user, real‑time collaboration surface", [DesignRush](https://news.designrush.com/anthropic-claude-design-launch-figma)). Đưa dữ liệu thiết kế cho chính hãng model, trong khi Figma đã cam kết model "not trained on private Figma files" ([blog](https://www.figma.com/blog/introducing-figma-ai/)) |

**Lực mạnh nhất: thói quen, theo nghĩa thói quen đã chuyển thành dữ liệu, quy trình và kỹ năng nằm trong Figma.** Bỏ sang Claude Design hay Stitch nghĩa là bỏ lại design system, lịch sử file, phân quyền và cả kỹ năng của đội. Số liệu khớp với điều này: NDR vẫn 131% ở Q3/2026, tức khách cũ chi nhiều hơn, dù Claude Design đã ra từ tháng 4 ([Q3 press release](https://www.sec.gov/Archives/edgar/data/0001579878/000162828026070133/q326pressrelease.htm)). Ngược lại, với **JTBD phụ** (một người cần prototype nhanh) thì lực kéo của ô chat từ hãng model mạnh nhất: không cần seat, không cần design system, model mới nhất có ngay. Đây đúng là thế Chegg và ChatGPT trong video 02. Forum Figma có người viết sẽ "use Claude Code from now on" sau khi bị giới hạn credit.

---

## §3 Wrapper hay moat

**Tóm tắt:** *wrapper* của Figma là các tính năng AI (Make, First Draft, sinh UI từ prompt): chúng gọi model của hãng khác, và chính các hãng đó đã tự làm được. *Moat* nằm ngoài model: design system của khách, hệ sinh thái người làm UI/UX, engine render tự xây, và cầu nối design–code. Phần AI mỏng, nhưng nó ngồi trên một nền rất dày.

### Bậc 1 · Bóc lớp

| Lớp | Figma có gì | Bằng chứng |
|---|---|---|
| **Model nền** | Chủ yếu đi thuê, bắt đầu tự làm | "Third‑party, out‑of‑the‑box AI models" ([blog 2024](https://www.figma.com/blog/introducing-figma-ai/)); Make chạy trên Claude 3.7 Sonnet. Từ 10/2026, Figma agent dùng thêm model chỉnh sửa design do Figma tự post‑train ([blog 2026](https://www.figma.com/blog/training-a-figma-fluent-editing-model/), xem §4) |
| **Giao diện và prompt** | Ô prompt ở khắp nơi | Make, First Draft, Figma agent, shaders sinh từ prompt ([Config 2026](https://analyticsindiamag.com/ai-news/figma-unveils-ai-agents-and-code-native-design-tools-at-config-2026)) |
| **Quy trình** | Nhiều người, nhiều bước | Sửa cùng lúc, comment, branching, Dev Mode bàn giao, agent skills, code layers sync về repo |
| **Tích hợp** | Ăn sâu vào việc hằng ngày | 95% Fortune 500 dùng Figma ([Fortune](https://fortune.com/2025/07/02/figma-ipo-s-1-filing-growth-profitability-dual-class-share-structure-dylan-field-nyse-fig/)). MCP usage tăng 3x QoQ ([Q3/2026](https://www.sec.gov/Archives/edgar/data/0001579878/000162828026070133/q326pressrelease.htm)) |
| **Hạ tầng kỹ thuật** | Engine render và multiplayer tự xây, hơn 10 năm | Editor C++ chạy bằng WebAssembly, vẽ qua WebGL (2015) rồi WebGPU (2025), không dựng bằng HTML/DOM ([WebGPU](https://www.figma.com/blog/figma-rendering-powered-by-webgpu/) · [multiplayer](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/)) |
| **Dữ liệu riêng** | Design system của từng công ty | Component, token, lịch sử file. Agent của Figma sinh UI *từ component của khách*, thứ một ô chat bên ngoài không có |
| **Đánh giá chất lượng** | Một phần | "Tốt" được định nghĩa bởi design system của khách, nhưng vụ Apple Weather cho thấy Figma từng thiếu lớp kiểm của riêng mình |
| **Kênh và lòng tin** | Mạnh | 13 triệu MAU, 2/3 không phải designer ([The Register](https://www.theregister.com/2025/07/01/figma_files_to_go_public/) · [Config 2025](https://www.figma.com/blog/config-2025-press-release/)). Designer học nghề và đi xin việc bằng Figma (*giả định*); Community, plugin, Config; SSO và phân quyền cho enterprise |
| **Phụ thuộc model** | Thấp | Đổi model dễ (Weave điều phối hơn 20 công cụ, [TechCrunch](https://techcrunch.com/2025/10/30/figma-acquires-ai-powered-media-generation-company-weavy)). Rủi ro thật là nhà cung cấp model cũng là đối thủ |

**Nối với §2:** dữ liệu riêng, quy trình và tích hợp phục vụ JTBD chính. Dữ liệu riêng và hệ sinh thái tạo ra lực thói quen. Giao diện + prompt chỉ phục vụ JTBD phụ.

### Bậc 2 · Thử "model ngày mai"

*Nếu ngày mai model tự sinh được UI và prototype từ prompt, lớp này còn giúp khách ở đâu?*

| Lớp | Nhãn | Vì sao |
|---|---|---|
| Sinh UI, prompt, ghép model | **Bù model yếu** | Claude Design và Stitch đã làm được. Lớp này co lại mỗi lần model mạnh thêm. Riêng giao diện node của Weave có thể sống lâu hơn (*giả định*) |
| Cộng tác nhiều người | **Bền** | Model giỏi đến đâu cũng không thay được 10 người cùng sửa một file với quyền khác nhau. Claude Design "lacks the multi‑user, real‑time collaboration surface" ([DesignRush](https://news.designrush.com/anthropic-claude-design-launch-figma)) |
| Engine render | **Bền, nhưng có thể bị đi vòng** | Model mạnh hơn không làm canvas mượt hơn. Nhưng đối thủ không cần chép: Paper dựng canvas bằng HTML/CSS để "your design exports as code" ([paper.design](https://paper.design/)). AI viết code càng giỏi, khoảng cách design–code của canvas riêng càng lộ rõ. Code layers là câu trả lời của Figma |
| Design system của khách | **Bền, và mạnh lên** | Model càng mạnh càng *cần* dữ liệu này để sinh đúng thương hiệu |
| Dev Mode, MCP, code layers | **Bền, và mạnh lên** | Agent càng nhiều, càng nhiều lượt gọi Figma để lấy spec. Figma thành nguồn sự thật cho agent |
| Kênh, hệ sinh thái, enterprise | **Bền** | Không nằm trong model |
| Đánh giá chất lượng | **Bền nhưng mỏng** | Tiêu chí nằm ở design system của khách, nhưng Figma không có đội chuyên gia chấm như Harvey có luật sư |

### Bậc 3 · Thử "chép trong 6 tháng"

| Lớp bền | Chép có dễ không | Hãng model đã bước vào chưa |
|---|---|---|
| Cộng tác + engine | Không. Cần đội kỹ sư đồ họa giỏi và nhiều năm tối ưu, rồi cả đội khách phải chuyển cùng lúc | Đi vòng thay vì chép: Claude Design (04/2026, [DesignRush](https://news.designrush.com/anthropic-claude-design-launch-figma)) sinh code, Paper dựng canvas bằng HTML/CSS ([paper.design](https://paper.design/)). Đủ cho prototype một người, chưa chứng minh được với file lớn nhiều người sửa |
| Design system của khách | Chép tính năng import thì dễ. Chép *thói quen sửa design system ở đây mỗi tuần* thì khó | Claude Design có thể đọc codebase để lấy phong cách (*giả định*, chưa kiểm trên tài liệu chính thức) |
| MCP, code layers | Giao thức mở, chép dễ. Nhưng dữ liệu thì đang nằm ở Figma | Ngược lại: Claude Code và Cursor đang *dùng* Figma MCP ([hướng dẫn của Figma](https://help.figma.com/hc/en-us/articles/35281350665623)) |
| Kênh và enterprise | Khó với startup, dễ hơn với Anthropic và Google vì họ đã bán enterprise | Có: Claude Design ra mắt cho cả gói Team/Enterprise ([DesignRush](https://news.designrush.com/anthropic-claude-design-launch-figma)). Đây là điểm yếu nhất |

**Cái khó chép là chuỗi, không phải từng lớp.** Claude Design chép phần sinh UI ngay ngày ra mắt. Nhưng chuỗi design system của khách → cả đội sửa trên canvas → agent đọc qua MCP → code layers sync về repo, với một cộng đồng designer đã quen làm việc theo cách đó, thì không chép được trong 6 tháng. Mỗi mắt xích làm mắt xích kia có giá trị hơn.

### Bậc 4 · Kết luận

**Độ dày: vừa tới dày.** Chưa xếp hẳn vào "dày" vì lớp đánh giá chất lượng còn mỏng và hãng model đã có kênh enterprise riêng.

> **Lớp bọc của Figma vừa tới dày**, vì phần sinh giao diện bằng AI chỉ là giá trị loại một (Claude Design, Stitch đã làm được), nhưng design system riêng của khách, canvas nhiều người cùng sửa và cầu nối MCP/code layers sang agent code ghép thành một chuỗi mà model nền không tự có. **Kết luận này sai nếu** trong 4 quý tới NDR của Figma rơi xuống dưới 115% (Q3/2026 là 131%) *trong khi* Claude Design hoặc Google Stitch ra được chế độ nhiều người sửa cùng lúc trên design system import từ Figma. Khi đó chuỗi đã bị tách ra và khách đang mang dữ liệu đi.

---

## §4 Dự đoán (6–12 tháng tới, tới khoảng 11/2027)

Cả hai dự đoán đi ra từ cùng một kết luận ở §3: Figma sẽ **thu tiền ở lớp bền** và **đưa AI vào sâu hơn ở những chỗ chỉ Figma có dữ liệu**.

### Dự đoán 1 (chính): Figma sẽ bán quyền truy cập cho agent tách khỏi seat người

- **Hiện tại:** MCP server đã có hạn mức, nhưng hạn mức gắn với seat người: từ 20 tool calls/tháng ở gói thấp nhất tới 600 tool calls/ngày ở gói cao nhất, và chưa có cách mua thêm ([pricing](https://www.figma.com/pricing/)).
- **Dự đoán:** trong 6–12 tháng, Figma sẽ cho mua lượt MCP/agent *riêng*, không cần thêm seat: tính MCP vào AI credit, bán add‑on cho agent, hoặc ra loại "agent seat".
- **Dựa trên lớp:** *tích hợp (MCP, Dev Mode)* ghép với *dữ liệu riêng (design system)*, hai lớp §3 xếp là "bền, và mạnh lên".
- **Lập luận:**
  1. MCP usage tăng 3x chỉ trong một quý (Q3/2026). Ngày càng nhiều JTBD chính được làm *qua agent của hãng khác*, không qua giao diện Figma.
  2. S‑1 đã cảnh báo AI tích hợp vào phần mềm khác có thể làm giảm nhu cầu dùng Figma. Nếu số người mở Figma giảm còn số agent đọc Figma tăng, thu tiền theo seat sẽ bỏ sót đúng phần đang tăng.
  3. Figma đã chứng minh sẵn sàng thu theo mức dùng: cuộc chuyển sang AI credit 12/2025–03/2026 (§1).
- **Kiểm được nếu:** đến 11/2027, trang pricing của Figma cho phép mua thêm lượt MCP/agent ngoài hạn mức của seat.
- **Sai nếu:** Figma bỏ hẳn hạn mức MCP hoặc giữ nguyên mô hình "muốn thêm lượt thì mua thêm seat". Khi đó Figma đang coi MCP là kênh giữ chân khách, không phải nguồn thu.

### Dự đoán 2 (phụ): Model riêng của Figma sẽ gánh phần lớn việc của Figma agent

- **Hiện tại:** ngày 29/10/2026, Figma công bố đang post‑train một *model chỉnh sửa design* của riêng mình (từ Llama 3.3 70B, nay trên Qwen), chạy trong Figma agent. Model này lo các chỉnh sửa chính xác; model của hãng khác lo sinh ảnh, vector và ý tưởng mới. Figma cho biết phần việc do model riêng đảm nhận "more than doubled" và chi phí trung bình mỗi tin nhắn đã giảm ([Figma blog](https://www.figma.com/blog/training-a-figma-fluent-editing-model/)).
- **Dự đoán:** trong 6–12 tháng, model riêng sẽ trở thành model mặc định cho phần lớn việc của Figma agent (sửa, dựng màn hình từ component có sẵn, áp design system), còn model bên ngoài chỉ giữ phần sinh ý tưởng mới và media.
- **Dựa trên lớp:** biến *dữ liệu riêng* (định dạng file, design system, hàng triệu thao tác sửa) thành lợi thế ở chính lớp *model nền*, lớp mà §3 ghi là "đi thuê".
- **Lập luận:**
  1. Nhà cung cấp model cũng là đối thủ (Claude Design). Tự làm model cho việc lõi giúp Figma bớt phụ thuộc vào họ.
  2. S‑1 đã cảnh báo AI làm giảm biên lợi nhuận. Model nhỏ, chuyên biệt rẻ hơn model frontier, và Figma đã báo chi phí mỗi tin nhắn giảm.
  3. Việc "sửa đúng design system" là việc model bên ngoài làm kém nhất, vì nó không thấy định dạng file và component của khách. Đây đúng là chỗ dữ liệu của Figma có giá trị.
- **Kiểm được nếu:** đến 11/2027, Figma công bố (blog, Config 2027 hoặc báo cáo quý) rằng model riêng xử lý hơn một nửa việc của Figma agent, hoặc đặt tên và đưa nó thành lựa chọn mặc định trong bộ chọn model.
- **Rủi ro cần theo dõi:** muốn model giỏi hơn thì cần dữ liệu thiết kế thật, trong khi Figma đã cam kết model "not trained on private Figma files" ([blog 2024](https://www.figma.com/blog/introducing-figma-ai/)). Cách Figma xử lý ranh giới này sẽ ảnh hưởng trực tiếp tới lòng tin của khách enterprise.

---

## §5 AI log

Công cụ: **Claude Code (Claude Opus 5.5)**, có tìm kiếm và đọc web. Tôi viết nháp §1–§4 và quyết định hướng đi; AI tìm nguồn, kiểm lại và polish câu chữ.

| Việc | Ai làm | Kiểm lại thế nào |
|---|---|---|
| Chọn Figma, chọn hướng phân tích | **Tôi** | Đối chiếu 3 điều kiện của Bước 0; Figma có trong danh sách gợi ý |
| Tìm nguồn ban đầu (Config, IPO, Weavy, AI credits, Claude Design, số liệu quý) | AI | AI mở lại từng link gốc, trích nguyên văn ngày tháng và số liệu. Bỏ chi tiết không kiểm được: model của Make Designs, phí phạt Adobe, "1 triệu WAU" MCP |
| Viết nháp và sửa §1–§4 (timeline, JTBD, moat, dự đoán) | **Tôi** viết nháp, AI gợi ý và soát | Mỗi khẳng định phải có link hoặc ghi *giả định* |
| Mở bài: hệ sinh thái designer UI/UX và dữ liệu doanh nghiệp | **Tôi** đưa ý, AI viết | Số liệu lấy lại từ nguồn đã có ở §1–§3; ý không có nguồn ghi là *giả định* |
| Polish: sửa giọng văn, rút gọn §1 và §3 | AI, tôi duyệt | Đọc lại sau khi rút gọn để chắc không mất lập luận hay link |
| Thêm moat "engine render tự xây" | **Tôi** đưa ý, AI tìm nguồn | AI mở 4 bài blog kỹ thuật của Figma (C++/WebAssembly, WebGL → WebGPU, multiplayer). Bỏ cụm "chi hàng triệu USD" vì không có nguồn |
| Phản biện ý "engine tự render nên hơn HTML" | AI, tôi đồng ý đưa vào bài | Kiểm trang chủ paper.design: canvas HTML/CSS, "your design exports as code" |
| Sửa dự đoán 1 | AI phát hiện, tôi duyệt | Trang pricing (đọc 30/11/2026) cho thấy MCP đã có hạn mức theo seat, nên cách kiểm cũ đã đúng sẵn |
| Thay dự đoán 2 | **Tôi** thấy dự đoán cũ yếu và đưa hướng mới, AI tìm nguồn và viết lại | AI mở bài blog gốc 29/10/2026, trích nguyên văn "more than doubled" |
| Kiểm link trước khi nộp | AI | Chạy kiểm tự động toàn bộ link: tất cả mở được, trừ link SEC và DesignRush chặn truy cập tự động (mở bằng trình duyệt thì được) |
