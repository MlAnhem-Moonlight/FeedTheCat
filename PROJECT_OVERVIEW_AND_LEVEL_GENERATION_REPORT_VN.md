# Tổng quan dự án FeedTheCat và phân tích thuật toán sinh level

> **Mục đích:** Tài liệu nền cho báo cáo dự án; mô tả gameplay, thuật toán Map-Elites kết hợp BFS trong `Assets/Script/Map-Elites/BFS_MapElite_Claude`, cách đánh giá khả năng sinh level, các giới hạn đã thấy trong mã và những phương án PCG có thể so sánh.
>
> **Phạm vi đọc:** Mã gameplay tự viết trong `Assets/Script` (Grid, Manager, Item, Reward, UI và Map-Elites), các scene chính (`MainMenu`, `GamePlay`, `TestChoiceLevel`) và cấu hình build. Thư viện đóng gói trong `Packages` và ví dụ TextMesh Pro không được xem là gameplay của nhóm. `README.md` trong checkout gần như để trống. Đây là phân tích repository, không phải xác nhận kết quả đã chạy trong Unity.

## 1. Tóm tắt dự án

FeedTheCat là game puzzle 2D theo lượt trên bàn cờ lưới. Người chơi điều khiển nhân vật (hình ảnh mèo) bằng cách chọn một ô kề, né các NPC có hành vi tuần tra/di chuyển, có thể đi qua ô lấy vật phẩm thưởng và tìm đường tới ô đích. Mỗi lần người chơi đi hợp lệ, các NPC được cập nhật một lượt; va chạm với NPC dẫn đến thua, còn vào ô đích dẫn đến thắng. Level được lưu dưới dạng `LevelData` (ScriptableObject), có thể gồm vị trí bắt đầu, NPC, vật phẩm, đích và danh sách ô chặn.

Ngoài vòng chơi puzzle, project có menu/chọn level, lưu trạng thái đã thắng/đã mở khóa, hệ thống inventory và item tiêu hao/tác động lên NPC (ví dụ stun/charm), cùng màn hình nhận reward. Công cụ sinh level là Editor tool, không phải quy trình tự động chạy mỗi lần vào gameplay.

## 2. Gameplay và dữ liệu level

### 2.1 Luật chơi chính

1. **Bàn cờ:** `BoardGenerator` tạo lưới mặc định 8 hàng × 6 cột (48 ô). Mỗi `GridCell` lưu vị trí, trạng thái người chơi/NPC/item và cờ đích. `LevelManager` áp dữ liệu level lên lưới rồi tạo các entity tương ứng.
2. **Di chuyển người chơi:** click vào một ô kề theo bốn hướng (lên/xuống/trái/phải) mới là bước hợp lệ. Người chơi không thể vào ô đang có NPC hoặc người chơi; ô đích vẫn đi vào được. Sau bước đi, `PlayerController.OnPlayerStep` báo sự kiện để NPC hành động.
3. **NPC:** prefab index 0–3 là NPC đứng yên, chiếm hai ô; 4–5 tuần tra cố định; 6–7 tuần tra theo số bước ngẫu nhiên; 8 chọn hướng ngẫu nhiên. Mỗi người chơi step kích hoạt tối đa một bước quyết định cho từng NPC. NPC không đi vào NPC khác, item hoặc đích; chúng có thể đi vào ô người chơi để gây thua. Random của NPC được seed từ `NPCDef.seed` ở runtime.
4. **Thắng/thua:** vào ô destination sẽ mở UI thắng; NPC chiếm ô người chơi gây UI thua. UI/`GameManager` chịu trách nhiệm cập nhật tiến độ, mở khóa level tiếp theo, lưu trạng thái và chuyển scene.
5. **Vật phẩm:** item trên bàn được thu khi người chơi bước vào ô chứa nó. Hệ thống reward tạo lựa chọn phần thưởng; item tiêu hao có thể tác động lên NPC/inventory. Có trạng thái lưu pickup để tránh sinh reward lặp lại ở level đã nhận.

### 2.2 Biểu diễn và quản lý level

`LevelData` gồm `playerStart`, `destinations`, `blockedCells`, `npcs`, `items`, tên/độ khó và trạng thái mở khóa/thắng/đã nhặt reward. `LevelManager.ApplyLevel()` xóa entity cũ, đưa `blockedCells` và `destinations` vào `BoardGenerator`, tái tạo board rồi spawn NPC/item và đặt player.

Ở mức tổng quan, gameplay là bài toán tìm chuỗi hành động của player trong **môi trường theo thời gian**: vị trí nguy hiểm của NPC thay đổi sau mỗi lượt. Một lối đi tĩnh tới đích chưa đủ để chứng minh level chơi được; chuỗi đó phải an toàn trước lịch di chuyển NPC và, nếu điều kiện chơi bao gồm nhận thưởng, phải ghé item trước khi tới đích.

### 2.3 Vòng lặp một lượt

```text
Player chọn ô kề hợp lệ
		↓
Player cập nhật vị trí và phát OnPlayerStep
		↓
NPC cập nhật theo loại/seed của mình
		↓
Kiểm tra va chạm và trạng thái (ví dụ stun/charm)
		↓
Tiếp tục lượt kế tiếp hoặc kết thúc ở thắng/thua
```

## 3. Map-Elites là gì?

**MAP-Elites** (Multi-dimensional Archive of Phenotypic Elites) là thuật toán tìm kiếm chất lượng-đa dạng, thường xếp vào nhóm Quality-Diversity. Khác với tối ưu hóa chỉ giữ một nghiệm tốt nhất toàn cục, thuật toán:

- mô tả mỗi cá thể bằng một số **đặc trưng hành vi** (behavior descriptors, BD);
- chia không gian đặc trưng thành các ô (bins/niches);
- lưu ở mỗi ô ứng viên có fitness cao nhất tìm được;
- tạo ứng viên mới bằng khởi tạo ngẫu nhiên và/hoặc biến dị từ các elite đang có.

Vì vậy đầu ra dự kiến là một **archive gồm nhiều nghiệm tốt nhưng khác đặc tính**, thay vì một level duy nhất. MAP-Elites không tự biết level “vui”, “đúng luật” hay “không trùng”; định nghĩa BD, fitness và bộ kiểm tra là trách nhiệm của ứng dụng.

## 4. BFS là gì và vì sao dùng được ở đây?

**Breadth-First Search (BFS)** duyệt đồ thị theo từng lớp khoảng cách: từ trạng thái xuất phát, đưa các láng giềng vào hàng đợi FIFO, đánh dấu `visited`, rồi lần lượt xét các trạng thái cách 1, 2, 3… bước. Trên đồ thị không trọng số, BFS tìm được đường đi ngắn nhất theo số cạnh nếu có đường đi.

Trong level puzzle này, BFS không chỉ xét ô trên bàn cờ mà dùng **đồ thị mở rộng theo thời gian**:

- trạng thái của lượt thường là `(row, column, turn)`;
- một chuyển động chỉ hợp lệ nếu ra khỏi biên không, và ô đến không bị danger map của NPC chiếm ở lượt tiếp theo;
- `DangerMapBuilder` mô phỏng NPC cho từng lượt để lập bảng `(turn,row,column)`;
- một BFS riêng kiểm tra điều kiện nhặt item rồi thắng, với trạng thái `(row,column,turn,hasItem)`;
- tìm kiếm có giới hạn mặc định 50 lượt.

BFS phù hợp vì lưới nhỏ (48 ô), số hành động mỗi ô ít và mọi bước đi có cùng chi phí. Nó có thể kiểm tra tính tồn tại của đường an toàn và số lượt tối thiểu trong mô hình mô phỏng. Nếu sau này có bước đi trọng số khác nhau, dùng Dijkstra/A* sẽ hợp lý hơn cho bài toán tối ưu chi phí; nhưng vẫn phải có mô hình trạng thái đúng luật.

## 5. MAP-Elites + BFS trong `BFS_MapElite_Claude`

Đây là pipeline chính được yêu cầu phân tích. Có thể đọc nó như kết hợp hai vai trò:

- **BFS = bộ kiểm định/đo lường:** xác định ứng viên có đường tới đích, có đường vừa lấy item vừa thắng hay không, đồng thời tính một số đặc trưng chơi được.
- **MAP-Elites = bộ tìm kiếm/lưu trữ đa dạng:** tạo ứng viên và giữ elite tốt nhất ở các vùng đặc trưng khác nhau.

### 5.1 Quy trình thực thi

```text
Khởi tạo archive rỗng
	  ↓
Tạo level mới ngẫu nhiên hoặc chọn elite rồi mutate
	  ↓
Kiểm tra overlap (thử tối đa 5 candidate nếu bị chồng ô)
	  ↓
Chạy BFS: tới đích? có thể nhặt item rồi tới đích trong ≤ 50 lượt?
	  ↓
Nếu không đạt: loại; nếu đạt: tính fitness và BD
	  ↓
Đưa vào bin tương ứng nếu bin trống hoặc fitness cao hơn elite cũ
	  ↓
Lặp đủ số iteration → phân loại lại Easy/Medium/Hard → export asset
```

### 5.2 Tạo và biến dị ứng viên

Trong `MAPElitesGenerator`:

- UI Editor mặc định đặt 5.000 iterations.
- Khi archive chưa có elite, candidate được tạo mới ngẫu nhiên. Khi đã có elite, xác suất tạo mới ngẫu nhiên là 40%; còn lại chọn ngẫu nhiên một elite rồi gọi `LevelMutator`.
- Mỗi mutation áp dụng ngẫu nhiên 1–3 thao tác: di chuyển NPC, đổi loại NPC, đổi vị trí đích, player hoặc item, thêm NPC hoặc xóa NPC. Tỉ lệ một số thao tác phụ thuộc độ khó mục tiêu Easy/Medium/Hard.
- Độ khó mục tiêu được lấy theo trọng số 4:2:1 (Easy:Medium:Hard), dùng để hướng số lượng/loại NPC ngay từ lúc tạo, nhưng **không bảo đảm** phân phối kết quả cuối cùng 4:2:1.
- Level ngẫu nhiên có một player start, một destination, một item và số NPC trong khoảng Easy 1–3, Medium 3–5, Hard 5–8. Mutation cho phép 1–8 NPC. NPC loại idle có footprint hai ô.
- Bộ tiện ích kiểm tra/đặt ô tránh đè player, destination, item, vị trí NPC và footprint ô thứ hai của NPC idle; `HasOverlap` là lớp kiểm tra cuối cùng trước khi đánh giá.

**Lưu ý về “chướng ngại”:** generator Claude hiện không sinh tường/ô chặn tĩnh. Ứng viên mới chỉ có thực thể động (NPC) và các điểm player/item/destination. `blockedCells` có trong `LevelData` và được copy khi mutate, nhưng không có thao tác mutation thêm/bớt tường. Do đó không nên mô tả generator hiện tại như đã tạo nhiều cách bố trí tường.

### 5.3 BFS và điều kiện một level được chấp nhận

`BFSSolver.Evaluate()` làm hai kiểm tra:

1. **Solvable tới đích:** BFS thời gian duyệt vị trí người chơi có thể đến mà không trùng ô nguy hiểm ở thời điểm đó. `solvable` là có trạng thái đích trong giới hạn lượt.
2. **Full-clear:** BFS trạng thái mở rộng có `hasItem` để tìm đường vừa đi qua item vừa đến đích. Generator chỉ nhận level khi `solvable == true` **và** `fullClearSolvable == true`; tức mục tiêu thiết kế là có ít nhất một cách lấy reward rồi thắng.

Bộ đo thêm gồm `shortestPath`, `fullClearShortestPath`, `reachableStates`, `branchingFactor`, `deadEndRatio`, `shortestPathCount`, `npcScore` và fitness. Điểm NPC theo loại là idle=1, fixed patrol=2, random-step patrol=4, random-way=6; có cộng phạt số lượng vượt ngưỡng 5.

Fitness trong solver hiện tính theo dạng:

```text
2 × shortestPath
+ min(branchingFactor, 5)
+ 20 × deadEndRatio
− 0.5 × shortestPathCount
```

Ứng viên vào archive được phân bin theo:

- `x = fullClearShortestPath`, kẹp trong 0–19;
- `y = reachableStates / 10`, kẹp trong 0–19;
- `z = số NPC`, kẹp trong 0–9.

Archive có kích thước cấu hình `20 × 20 × 10 = 4.000` ô và chỉ lưu một elite có fitness tốt nhất tại mỗi ô. Sau khi chạy xong, Easy/Medium/Hard được gán lại theo các ngưỡng một phần ba và hai phần ba của điểm `fullClearShortestPath + npcScore` trên archive hiện có.

### 5.4 Lợi ích của kết hợp

| Thành phần | Đóng góp | Không tự giải quyết |
|---|---|---|
| MAP-Elites | Duy trì nhiều vùng đặc trưng; cho phép lấy level ở các mức đường đi/không gian/NPC khác nhau; giảm lệ thuộc một nghiệm tốt nhất | Không chứng minh level đúng luật hoặc vui; không tự chống trùng layout/route nếu BD không đại diện cho chúng |
| BFS | Kiểm tra tồn tại đường an toàn trong mô hình; tìm đường ngắn nhất không trọng số; cung cấp tín hiệu đánh giá khách quan | Không tạo content; không đảm bảo độ vui/độ khó cảm nhận; không thể vượt quá độ chính xác của mô hình NPC |
| Kết hợp | Search có thể giữ elite đa dạng trong khi solver lọc candidate không đạt điều kiện chơi cơ bản | Chỉ bảo đảm theo chính mô hình BFS, không mặc nhiên bằng pass rate ngoài game; đa dạng phụ thuộc descriptor/độ đo |

## 6. Đánh giá mức phù hợp theo tiêu chí dự án

### 6.1 Số lượng level có thể tạo

- **Giới hạn archive lý thuyết:** 4.000 ô.
- **Giới hạn theo số NPC của generator hiện tại:** mức 0 và 9 NPC không được tạo; số NPC phát sinh là 1–8. Vì thế tối đa khoảng **3.200 ô có thể được sử dụng** (20×20×8), nếu mọi tổ hợp bin đều đạt được. Đây vẫn chỉ là giới hạn lý thuyết, không phải số level thực tế.
- Số level thực sự giữ lại có thể thấp hơn nhiều do candidate bị overlap, không solvable, không full-clear hoặc thua fitness elite cùng bin. UI có log các nhóm bị loại và `validLevels`, nhưng repository không kèm log kết quả chạy, archive sinh ra hoặc tập LevelData đầu ra để thống kê.
- Do vậy, từ mã nguồn chỉ có thể kết luận generator **có cơ chế giới hạn/tạo archive**, không thể kết luận đã sinh được bao nhiêu level hữu dụng.

### 6.2 Tỉ lệ pass/winable

- Theo thiết kế, candidate được lưu phải qua cả BFS tới đích và BFS lấy item rồi tới đích trong tối đa 50 lượt. Đây là bộ lọc có ý nghĩa, mạnh hơn sinh ngẫu nhiên không kiểm chứng.
- Không có số liệu thực nghiệm về `accepted / generated`, số pass, hoặc so sánh replay với runtime. `validLevels` trong log là số lần candidate được nhận vào archive, không phải báo cáo tổng số mọi candidate “chơi được” trước khi bị loại bởi elite trong cùng bin.
- Vì vậy **chưa đủ bằng chứng để khẳng định pass rate thực tế**. Tỉ lệ cần được đo bằng benchmark nhiều seed và đối chiếu với gameplay/runtime hoặc người chơi.

### 6.3 Độ trùng lặp và đa dạng

- Archive có thể giữ tối đa một elite cho mỗi descriptor cell, nhưng các descriptor hiện chỉ là độ dài full-clear, số trạng thái tới được theo bucket và số NPC. Chúng không encode hash bố cục, kiểu/seed NPC, cấu trúc đường đi hoặc hành vi của người chơi.
- Cơ chế này không bảo đảm loại các layout gần giống nhau ở những bin khác nhau; qua nhiều lần bấm Generate archive cũng được khởi tạo mới, nên không khử trùng lặp xuyên các lượt chạy.
- `shortestPathCount` trong BFS hiện đếm số **trạng thái đích** tại độ sâu ngắn nhất sau khi gộp trạng thái visited, không đếm được các chuỗi hành động/đường đi khác nhau để tới đích. Vì thế fitness chưa thực sự kiểm soát trùng lặp đường đi khả thi.
- Kiểm tra overlap là kiểm tra va chạm chiếm ô ban đầu, không phải kiểm tra level mới khác các level khác.

**Kết luận phù hợp:** MAP-Elites + BFS là hướng kiến trúc phù hợp để nghiên cứu cho puzzle lưới có NPC di chuyển: MAP-Elites tạo archive quality-diversity, BFS là bộ lọc khả thi nhanh trên board nhỏ. Tuy nhiên, phiên bản trong repository **chưa chứng minh đạt yêu cầu số lượng/pass/không trùng lặp**. Đặc biệt, không có số liệu đầu ra; BFS chưa phản ánh hoàn toàn luật runtime; và tính đa dạng đường đi/bố cục chưa được đo hoặc áp ràng buộc. Vì vậy nên đánh giá hiện tại là **phù hợp ở mức prototype có tiềm năng, chưa đủ cơ sở để coi là giải pháp sản xuất hoàn chỉnh**.

## 7. Rủi ro về độ khớp giữa BFS và gameplay

Các điểm cần làm rõ trong báo cáo và kiểm thử:

1. **Giới hạn 8×6 và 50 lượt:** `BFSSolver`, `DangerMapBuilder`, `EnemySimulator` và utility của generator dùng kích thước 8×6 cố định. Nếu scene/level đổi kích thước, evaluator không tự đồng bộ.
2. **Ô chặn tĩnh:** BFS hiện không xét `LevelData.blockedCells`; generator Claude cũng không phát sinh tường. Nếu sau này đưa blocked cell vào level, cần bổ sung vào BFS và các hàm occupancy.
3. **Item ảnh hưởng đường NPC:** runtime NPC không đi vào ô item, nhưng `EnemySimulator` hiện chỉ mô phỏng occupancy NPC và không nhận danh sách item. Điều này có thể làm quỹ đạo NPC mô phỏng khác runtime.
4. **Các trạng thái item/status:** BFS có mô hình item đã nhặt/chưa nhặt nhưng không mô hình effect Stun/Charm, inventory hay thời lượng status. Nó chứng minh tuyến chơi cơ bản không dùng item chủ động, không phải mọi phương án gameplay.
5. **Đường đi chứ không chỉ ô:** BFS dùng danger map theo turn, có seed NPC và runtime đã có logic khởi tạo RNG theo seed; đây là nền tốt cho tính xác định. Dù vậy cần regression test từng loại NPC để chứng minh update order và random sequence mô phỏng khớp runtime.
6. **Fitness/độ khó:** điểm `shortestPathCount` chưa phải số tuyến; `branchingFactor` và `deadEndRatio` là đặc trưng trạng thái được duyệt, chưa phải đánh giá cảm nhận người chơi. Phân loại theo percentile phụ thuộc tập archive, và các điểm số trùng nhau có thể khiến tỉ lệ Easy/Medium/Hard không cân đúng một phần ba.
7. **Ô đích:** solver coi ô đích là trạng thái kết thúc và xử lý ô đích an toàn; điều này phù hợp ý đồ đích không cho NPC vào, nhưng cần test hồi quy khi luật runtime thay đổi.

## 8. Các thuật toán/chiến lược PCG nên so sánh

Bài toán cụ thể là tạo layout có thể chơi thắng trong môi trường thời gian, có thể lấy item và có nhiều level khác nhau; vì vậy so sánh cần dùng cùng một simulator/solver và cùng ngân sách candidate.

| Phương pháp | Ý tưởng áp dụng | Winability | Đa dạng layout/route | Chi phí & điểm yếu | Mức phù hợp |
|---|---|---|---|---|---|
| **Sinh kiến tạo + “solution-first” + BFS** | Tạo trước tuyến player hợp lệ (start → item → goal), sau đó đặt/chỉnh NPC, cuối cùng replay bằng BFS để kiểm chứng | Cao nếu verifier chính xác và chỉ chấp nhận candidate pass | Trung bình; cần mutation/đổi tuyến để tránh template lặp | Dễ triển khai, tỷ lệ candidate pass tốt; dễ tạo level quá giống hoặc buộc tuyến quá chặt | **Rất phù hợp làm baseline và lớp kiểm soát pass** |
| **Genetic/Search-Based PCG + solver** | Quần thể level, selection/crossover/mutation, fitness gồm độ khó/độ đa dạng; BFS là hard constraint hoặc evaluator | Trung bình–cao nếu loại mọi candidate không pass | Có thể cao, nhưng dễ hội tụ nếu fitness/selection đơn giản | Tốn evaluator, phải thiết kế fitness; tối ưu một điểm có thể mất đa dạng | Phù hợp để tối ưu độ khó/đặc tính sau khi có simulator chuẩn |
| **MAP-Elites + BFS (đang có)** | Lưu elite theo nhiều descriptor bins; mutate elite và xen kẽ random-init; BFS filter | Theo lý thuyết cao trong mô hình; chưa được xác nhận ngoài runtime | Cao về các descriptor đã chọn, nhưng không đồng nghĩa layout/route không trùng | Dễ quan sát archive, hợp mục tiêu có nhiều biến thể; chất lượng bị giới hạn bởi BD, fitness và simulator | **Phù hợp cho mục tiêu quality-diversity; cần sửa/đo parity và novelty** |
| **Constraint Programming / SAT / ASP + solver** | Mã hóa biến vị trí/tile/NPC/đích và ràng buộc không chồng, có đường; giải trực tiếp ràng buộc | Rất cao với ràng buộc tĩnh; với NPC động cần mã hóa trạng thái theo thời gian hoặc hậu kiểm BFS | Có thể lấy nhiều nghiệm bằng blocking clauses/nogoods; phải chủ động cấm nghiệm tương tự | Modeling khó; trạng thái thời gian tăng kích thước bài toán | **Mạnh khi yêu cầu cứng về pass/overlap; tiềm năng kết hợp MAP-Elites** |
| **PCGRL / sinh bằng Reinforcement Learning** | Agent sửa lưới từng bước theo reward passability, độ khó, diversity | Không tự bảo đảm; vẫn cần solver hậu kiểm | Có thể học pattern phong phú; đa dạng phụ thuộc reward/training | Cần dữ liệu/training, tuning reward và giải thích kết quả khó | Hướng nghiên cứu; chưa phải lựa chọn đầu tiên cho game/solver nhỏ này |
| **Wave Function Collapse (WFC)** | Sinh pattern tile dựa trên ràng buộc lân cận và mẫu | Chỉ hỗ trợ cấu trúc cục bộ, không bảo đảm né NPC theo thời gian hoặc tới đích | Tạo biến thể tile tốt | Cần tile/pattern mẫu; phải thêm BFS hậu kiểm; không biểu diễn trực tiếp chiến thuật turn-based | Hợp để sinh hình thái/terrain nếu có tường, không phù hợp làm bộ sinh chính |

### 8.1 So sánh trực quan theo trục mục tiêu

```text
					 Đảm bảo pass theo luật động
							   cao
								↑
	 Constraint + BFS           │       Solution-first + BFS
	 (mô hình mạnh, khó mã hóa)  │       (baseline đề xuất)
								│
 Đa dạng thấp ──────────────────┼──────────────────→ Đa dạng cao
								│
	 Sinh ngẫu nhiên + filter   │       MAP-Elites + solver
	 (đơn giản, nhiều candidate │       (hợp quality-diversity,
	  lỗi phải loại)            │        cần descriptor tốt)
								│
					PCGRL/WFC chủ yếu cần hậu kiểm
							   thấp
```

### 8.2 Hướng kết hợp đề xuất

1. Chuẩn hóa một simulator dùng chung hoặc test tương đương giữa runtime NPC và simulator (seed, thứ tự cập nhật, item occupancy, collision, blocked cells).
2. Giữ BFS như **hard validity filter**: ít nhất một đường tới goal; nếu yêu cầu nhận reward thì có đường item→goal; đặt giới hạn lượt rõ ràng.
3. Thêm `solution-first` hoặc ràng buộc tạo ứng viên để tăng tỷ lệ pass thay vì chỉ sinh ngẫu nhiên rồi loại.
4. Dùng MAP-Elites để tổ chức archive, nhưng mở rộng descriptor: full-clear length, số NPC, độ nguy hiểm/biến thiên theo turn, số tuyến khả thi, cấu trúc vùng/obstacle hoặc khoảng cách hình thái.
5. Tách chỉ số “quality” khỏi “diversity”: quality là độ khó/phù hợp; novelty là khác biệt về bố cục và tuyến. Không dùng số NPC/độ dài đường đơn lẻ làm đại diện cho độ mới.

## 9. Kế hoạch benchmark để có kết luận định lượng

Chạy nhiều lần với seed được ghi lại, cùng ngân sách (ví dụ 5.000 iterations mỗi cấu hình), so sánh MAP-Elites hiện tại với random+filter và solution-first+filter. Lưu CSV/JSON mỗi candidate/accepted level, log phiên bản thuật toán và seed. Các chỉ số tối thiểu:

- **Output count:** candidate thử, candidate không overlap, solvable, full-clear, nhận vào archive, số asset export cuối.
- **Tỉ lệ:** `overlap-free / attempted`, `solvable / overlap-free`, `full-clear / overlap-free`, `accepted / attempted`.
- **Winability runtime:** replay từng path tìm được trong runtime hoặc simulator đã đồng bộ; ghi số sai khác và loại NPC gây sai khác.
- **Đa dạng cấu trúc:** canonical hash của start/goal/item/blocked cells/vị trí-loại NPC; tỷ lệ layout duy nhất và khoảng cách Hamming/Manhattan giữa các layout.
- **Đa dạng giải pháp:** lưu chuỗi hướng hành động (U/D/L/R), so sánh tập route hợp lệ/route ngắn nhất; đo tỷ lệ route trùng và độ tương đồng Jaccard giữa tập route của các level.
- **Chất lượng/độ khó:** shortest và full-clear path, số trạng thái, số nhánh, tỉ lệ dead-end, NPC score; thêm playtest nếu muốn đánh giá độ khó cảm nhận.
- **Phủ archive:** số ô có elite trên tổng ô có thể đạt được, phân bố theo NPC count/difficulty; báo cáo median và khoảng biến thiên qua nhiều seed.

Không nên dùng “archive có tối đa 4.000 ô” thay cho số lượng level đạt yêu cầu. Kết luận pass và uniqueness chỉ được viết sau khi có các phép đo trên.

### 9.1 Quy trình chạy có thể lặp lại

1. Ghi phiên bản project/thuật toán, ngày chạy, cấu hình board, giới hạn lượt, iteration budget và seed. Chạy tối thiểu 5 seed độc lập cho mỗi phương pháp; báo cáo median, min–max và không chỉ chọn lần chạy tốt nhất.
2. So sánh cùng ngân sách iteration và cùng luật lọc cho ba baseline: random + BFS filter, MAP-Elites + BFS hiện tại, và solution-first + BFS filter. Không gộp kết quả các generator khác nhau trong project.
3. Export toàn bộ elite của mỗi lần chạy vào thư mục riêng theo seed/phương pháp; không trộn output giữa các lượt. Giữ file log cùng danh sách asset.
4. Kiểm tra lại từng asset export bằng evaluator độc lập. Sau đó replay trong runtime với NPC seed giống level; ghi pass/fail và nguyên nhân lệch nếu có.
5. Tính trùng cấu trúc bằng canonical representation, bỏ qua tên asset và sắp thứ tự NPC/item trước khi hash. Với route, so sánh tập chuỗi hướng hành động hoặc đồ thị chuyển trạng thái; không dùng `shortestPathCount` hiện tại thay cho số route.
6. Chốt ngưỡng chấp nhận trước khi xem kết quả. Ngưỡng phụ thuộc yêu cầu sản phẩm, nên báo cáo cần ghi rõ ai đặt ngưỡng và lý do, thay vì suy ra ngưỡng sau khi đã thấy dữ liệu.

**Khả năng tái lập hiện tại:** Unity random được dùng xuyên suốt generator nhưng `MAPElitesWindow` chưa có trường seed. Cần thêm seed parameter/ghi log hoặc gọi generation qua harness đặt `UnityEngine.Random.InitState(seed)` trước mỗi lần chạy. Cũng cần lưu output count và các counter theo file, vì `rejectedOverlap` hiện đếm số vòng iteration không tạo được candidate sau tối đa 5 lần thử, không phải tổng số lần tạo candidate bị overlap.

### 9.2 Mẫu bảng kết quả

Điền một dòng cho mỗi seed; thêm các dòng tổng hợp median/min/max. Để phân biệt chất lượng solver với khả năng dùng được thực tế, giữ riêng `BFS full-clear` và `runtime replay pass`.

| Phương pháp | Seed | Iterations | Candidates tạo/thử | Không overlap | BFS tới đích | BFS full-clear | Elite/export | Runtime pass | Layout duy nhất | Route duy nhất | Median route Jaccard |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Random + BFS | — | — | — | — | — | — | — | — | — | — | — |
| MAP-Elites + BFS | — | — | — | — | — | — | — | — | — | — | — |
| Solution-first + BFS | — | — | — | — | — | — | — | — | — | — | — |

| Chỉ số | Công thức / cách tính |
|---|---|
| Tỉ lệ không overlap | Candidate không overlap / tổng candidate tạo thực tế; cần ghi cả số lần retry, không chỉ số outer iteration |
| BFS full-clear rate | Candidate BFS full-clear / candidate không overlap |
| Tỉ lệ nhận vào archive | Elite được lưu hoặc thay thế / tổng candidate đã qua BFS; báo riêng nếu candidate bị từ chối do fitness trong cùng bin |
| Runtime pass rate | Asset replay thắng theo runtime / tổng asset được replay |
| Tỉ lệ layout duy nhất | Số canonical layout hash duy nhất / tổng asset export |
| Tỉ lệ route duy nhất | Số signature route duy nhất / tổng route signature đã đo; định nghĩa rõ là shortest-route hay mọi route tới hạn lượt |
| Route similarity | Jaccard trên tập route giữa từng cặp level; báo median và phân bố, `1` là trùng tập route, `0` là không giao nhau |
| Archive coverage | Số bin có elite / số bin có thể đạt được theo descriptor và cấu hình thực tế |

Vì số đường đi khả thi có thể tăng rất nhanh, việc liệt kê toàn bộ route cần có giới hạn (ví dụ shortest routes hoặc độ sâu tối đa cố định) và phải dùng cùng giới hạn cho mọi generator. Ghi rõ mọi giới hạn trong phần phương pháp.

### 9.3 Mẫu tiêu chí chấp nhận và câu kết luận

| Tiêu chí | Ngưỡng dự án cần xác định trước | Kết quả đo | Đạt/không đạt |
|---|---:|---:|---|
| Số level runtime-pass tối thiểu | — | — | — |
| Runtime pass rate tối thiểu | — | — | — |
| Tỉ lệ layout duy nhất tối thiểu | — | — | — |
| Tỉ lệ route duy nhất tối thiểu | — | — | — |
| Tỉ lệ trùng route tối đa | — | — | — |
| Thời gian sinh tối đa cho ngân sách đã chọn | — | — | — |

**Câu kết luận điền sau benchmark:** “Trên ___ seed, ngân sách ___ iteration/seed, phương pháp ___ tạo trung vị ___ asset runtime-pass (min–max ___–___), runtime pass rate ___%, layout duy nhất ___% và route duy nhất ___%. So với baseline ___, phương pháp ___ [tăng/giảm] ___; do đó [đạt/chưa đạt] ngưỡng đã xác định cho số lượng, playability và uniqueness.”

## 10. Sơ đồ vai trò mã nguồn

| Khu vực | Trách nhiệm |
|---|---|
| `Assets/Script/Grid/PlayerController.cs`, `GridCell.cs`, `NPCMover.cs`, `BoardGenerator.cs` | Di chuyển, ô lưới, NPC, board runtime |
| `Assets/Script/Manager/LevelData.cs`, `LevelManager.cs`, `GameManager.cs`, `SaveManager.cs` | Schema level, spawn/load, tiến độ và persistence |
| `Assets/Script/Item/**`, `Assets/Script/Reward/**` | Item, effect, inventory và reward |
| `Assets/Script/Map-Elites/BFS_MapElite_Claude/MAPElitesGenerator.cs`, `LevelMutator.cs`, `LevelGenUtil.cs`, `MAPElitesArchive.cs`, `LevelDifficultyClassifier.cs`, `MAPElitesWindow.cs` | Candidate generation, mutation, archive, phân loại và Editor UI của nhánh Claude |
| `Assets/Script/Map-Elites/BFS/BFSSolver.cs`, `DangerMapBuilder.cs`, `EnemySimulator.cs`, `SimNPC.cs`, `SimBoard.cs`, `DifficultyResult.cs` | Solver BFS, mô phỏng NPC và chỉ số đánh giá |
| `Assets/Script/Map-Elites/MAPEliteLevelGenerator.cs`, `MAPEliteArchive.cs`, `LevelDifficultySolver.cs`, `LevelCandidateGenerator.cs` | Pipeline generator/solver cũ hơn, cần phân biệt với menu `MAP-Elites Generator BFS Claude` |

**Trạng thái tích hợp:** `MAPElitesWindow` mở từ menu Unity `FeedTheCat/MAP-Elites Generator BFS Claude`. Generator chạy theo yêu cầu trong Editor và có thể export LevelData asset. Đây không phải phần được gọi trong lượt chơi runtime. Project có các generator khác/phiên bản cũ hơn, vì vậy khi báo cáo kết quả phải ghi rõ đang dùng menu/pipeline nào.

## 11. Nguồn tham khảo

Các nguồn sau là nền lý thuyết/đối chiếu; chúng không phải bằng chứng rằng implementation trong repository đã đạt cùng kết quả.

1. Jean-Baptiste Mouret, Jeff Clune. **Illuminating Search Spaces by Mapping Elites.** 2015. arXiv:1504.04909. [https://arxiv.org/abs/1504.04909](https://arxiv.org/abs/1504.04909) — bài gốc về MAP-Elites và archive quality-diversity.
2. Julian Togelius, Emil Kastbjerg, David Schedl, Georgios N. Yannakakis. **Search-Based Procedural Content Generation: A Taxonomy and Survey.** IEEE Transactions on Computational Intelligence and AI in Games, 2011. [https://doi.org/10.1109/TCIAIG.2011.2148116](https://doi.org/10.1109/TCIAIG.2011.2148116) — taxonomy/survey search-based PCG.
3. Gillian Smith, Jim Whitehead, Michael Mateas. **Answer Set Programming for Procedural Content Generation: A Design Space Approach.** IEEE Transactions on Computational Intelligence and AI in Games, 3(3), 187–200, 2011. [https://doi.org/10.1109/TCIAIG.2011.2159515](https://doi.org/10.1109/TCIAIG.2011.2159515) — cơ sở học thuật cho hướng ASP/ràng buộc.
4. Ahmed Khalifa, Philip Bontrager, Sam Earle, Julian Togelius. **PCGRL: Procedural Content Generation via Reinforcement Learning.** AAAI 2020; arXiv:2001.09212. [https://arxiv.org/abs/2001.09212](https://arxiv.org/abs/2001.09212) — nghiên cứu tạo nội dung bằng RL.
5. **WaveFunctionCollapse** (triển khai tham khảo, GitHub). [https://github.com/mxgmn/WaveFunctionCollapse](https://github.com/mxgmn/WaveFunctionCollapse) — sinh mẫu tile theo tính tương thích cục bộ; không phải solver cho hành vi NPC theo lượt.
6. **Breadth-First Search**, CP-Algorithms. [https://cp-algorithms.com/graph/breadth-first-search.html](https://cp-algorithms.com/graph/breadth-first-search.html) — mô tả BFS, thứ tự duyệt và ứng dụng tìm đường ngắn nhất trong đồ thị không trọng số.

## 12. Kết luận ngắn dùng cho báo cáo

FeedTheCat là puzzle lưới theo lượt, nơi người chơi cần tránh NPC chuyển động để đến đích và có thể thu reward. Nhánh `BFS_MapElite_Claude` dùng MAP-Elites để lưu nhiều ứng viên khác nhau theo độ dài tuyến full-clear, số trạng thái reach được và số NPC; BFS mô phỏng nguy hiểm theo turn để loại level không có đường tới đích hoặc không thể vừa lấy item vừa thắng. Cách kết hợp này hợp lý về mặt kiến trúc cho bài toán vừa cần **playability** vừa cần **quality-diversity**.

Tuy nhiên, repository chỉ cung cấp cơ chế và cấu hình, chưa có log benchmark/tập level sinh để chứng minh số lượng, pass rate hoặc uniqueness. Archive tối đa 4.000 ô về mặt cấu hình (khoảng 3.200 ô theo số NPC sinh hiện tại), nhưng đó không phải số level thực tế. Mô hình BFS còn thiếu đối chiếu với một số quy tắc runtime, và các chỉ số hiện tại chưa đo số chuỗi hành động hay độ trùng lặp layout. Vì vậy, kết luận chính xác là: **có tiềm năng và phù hợp làm prototype sinh level có solver-guided quality-diversity; chưa đủ bằng chứng để khẳng định đáp ứng tiêu chuẩn sản phẩm cho số lượng, tính chơi thắng ngoài runtime và độ không trùng lặp.**
