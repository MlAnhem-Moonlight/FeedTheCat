# Tự động sinh level bằng MAP-Elites + BFS trong FeedTheCat

> **Phạm vi:** đọc mã nguồn tại `Assets/Editor/Map-Elites/**` (editor tool sinh level) và các file gameplay liên quan (`Assets/Script/Grid/*`, `Assets/Script/Manager/LevelData.cs`, `LevelManager.cs`). Tài liệu mô tả **cách thuật toán đang chạy trong mã**, không phải kết quả đo thực nghiệm (project không kèm log/benchmark).
>
> **Đường dẫn chính xác trong repo hiện tại:** `Assets/Editor/Map-Elites/BFS_MapElite_Claude/` và `Assets/Editor/Map-Elites/BFS/` (báo cáo cũ `PROJECT_OVERVIEW_AND_LEVEL_GENERATION_REPORT_VN.md` ghi `Assets/Script/Map-Elites/...` là chưa đúng vị trí).
>
> **Entry point:** menu Unity `FeedTheCat/MAP-Elites Generator BFS Claude` → `MAPElitesWindow`.

---

## 1. Bối cảnh: bài toán sinh level của FeedTheCat

FeedTheCat là puzzle lưới theo lượt trên bàn cờ **8 hàng × 6 cột (48 ô)**. Mỗi level (`LevelData` ScriptableObject) gồm:

| Trường | Ý nghĩa |
|---|---|
| `playerStart` | ô xuất phát của mèo |
| `destinations` | ô đích (chạm vào → thắng) |
| `items` | ô phần thưởng phải đi qua để "full clear" |
| `npcs` | danh sách `NPCDef` (vị trí, `prefabIndex`, `seed`, `fixedSteps`, `min/maxRandomSteps`) |
| `blockedCells` | ô chặn tĩnh (generator hiện **không** sinh ra) |
| `levelName` | được gắn tiền tố `Easy_/Medium_/Hard_` |

Vòng lặp một lượt (`PlayerController.MoveTo` → `GridCell.SetOccupiedByPlayer` → `PlayerController.OnPlayerStep` → `NPCMover.OnPlayerMoved`):

```text
Player chọn ô kề (Manhattan = 1, ô trống/không NPC)
        ↓
Player dịch chuyển → phát OnPlayerStep → StatusEffectSystem.Tick()
        ↓
Từng NPC phản ứng: Stun (đứng yên) / Charm (đi về ô chỉ định) / AI gốc
        ↓
NPC vào ô Player  → thua      Player vào ô đích → thắng
```

Điểm mấu chốt khiến bài toán khó: **NPC di chuyển theo lượt**. Một đường đi "trống" trên bản đồ tĩnh chưa đủ để level chơi được — đường đó phải an toàn theo *lịch* di chuyển của NPC, và nếu yêu cầu nhận thưởng thì phải ghé item **rồi** mới tới đích.

Có 9 loại NPC (`prefabIndex` → `NPCMover.ConfigureFromPrefabIndex`):

| Index | Loại | Hành vi | Chiếm ô |
|---|---|---|---|
| 0–3 | Idle Up/Down/Left/Right | đứng yên tuyệt đối | **2 ô** theo hướng mặt |
| 4–5 | PatrolFixed H/V | đi thẳng `fixedSteps` bước rồi đảo hướng | 1 |
| 6–7 | PatrolRandomSteps H/V | đi `rng.Next(min,max+1)` bước rồi đảo hướng | 1 |
| 8 | RandomDirection | đổi hướng ngẫu nhiên khi hết bước | 1 |

---

## 2. Hai thuật toán, hai vai trò

### 2.1 MAP-Elites — bộ *tìm kiếm & lưu trữ đa dạng*

MAP-Elites (Multi-dimensional Archive of Phenotypic Elites, Mouret & Clune 2015) thuộc nhóm **Quality-Diversity**. Thay vì giữ 1 nghiệm tốt nhất toàn cục, nó:

1. mô tả mỗi cá thể bằng các **behavior descriptor (BD)**;
2. chia không gian BD thành lưới ô (bin/niche);
3. mỗi ô chỉ giữ **một elite có fitness cao nhất**;
4. sinh cá thể mới bằng random-init **và** mutation từ elite đang có.

Kết quả là **archive nhiều nghiệm tốt nhưng khác tính chất**, thay vì một level duy nhất.

### 2.2 BFS trên đồ thị không–thời gian — bộ *kiểm định & đo lường*

BFS duyệt đồ thị theo lớp khoảng cách bằng hàng đợi FIFO. Ở đây không gian trạng thái được **mở rộng theo thời gian**:

```text
State = (row, col, turn)
Chuyển: (r,c,t) → (r±1,c,t+1) hoặc (r,c±1,t+1)
Điều kiện: trong biên AND không nằm trong dangerMap[t+1][r][c]
```

Vì mọi bước đi cùng chi phí 1, BFS cho **đường ngắn nhất theo số lượt** và đồng thời là **bộ kiểm tra tồn tại đường an toàn**. Trạng thái đích là trạng thái "hấp thụ" (tới đích là thắng, không đi tiếp).

BFS thứ hai dùng trạng thái `(row, col, turn, hasItem)` với `hasItem` chỉ chuyển `0 → 1` và giữ nguyên — mô hình "vừa nhặt reward vừa thắng".

### 2.3 Vì sao ghép hai thứ này

| Thành phần | Cho cái gì | Không tự giải quyết |
|---|---|---|
| MAP-Elites | archive nhiều level khác vùng đặc trưng; không lệ thuộc 1 nghiệm tốt nhất; tận dụng mutation quanh elite tốt | Không biết level có chơi được / vui hay không |
| BFS | Kiểm tra **playability** khách quan (tới đích, full-clear), đo độ dài/độ rộng/ngõ cụt | Không sinh nội dung, không đánh giá "hay" |
| Ghép | Vòng lặp: sinh → lọc bằng solver → xếp vào bin theo descriptor | Chỉ đúng trong giới hạn của **mô hình mô phỏng** NPC |

Nói ngắn: **BFS là hàm validity + evaluator, MAP-Elites là chiến lược search + bộ nhớ đa dạng.**

---

## 3. Hoạt động chi tiết trong project

### 3.1 Sơ đồ luồng

```text
MAPElitesWindow.Generate()
   └─ new MAPElitesGenerator()          archive 20 × 20 × 10 = 4.000 ô
        └─ Run(iterations = 5000)
             │
             ├─(lặp i = 0..4999)
             │    ├─ CreateValidCandidateLevel(i)   ← tối đa 5 lần nếu overlap
             │    │    ├─ archive.GetRandomElite()  → parent (có thể null)
             │    │    ├─ Random.value < 0.4  → CreateRandomLevel(aspirational)   [explore]
             │    │    └─ ngược lại           → LevelMutator.Mutate(parent, aspirational) [exploit]
             │    │    └─ LevelGenUtil.HasOverlap() ? hủy & thử lại : nhận
             │    │
             │    ├─ BFSSolver.Evaluate(level, maxTurns = 50)
             │    │    ├─ DangerMapBuilder → danger[turn][8][6] từ EnemySimulator
             │    │    ├─ BFS (pos, turn)              → solvable, shortestPath, ...
             │    │    └─ BFS (pos, turn, hasItem)     → fullClearSolvable, fullClearShortestPath
             │    │
             │    ├─ !solvable            → DestroyImmediate, rejectedUnsolvable++
             │    ├─ !fullClearSolvable   → DestroyImmediate, rejectedNotFullClear++
             │    └─ archive.TryInsert(level, result)
             │         ├─ giữ nếu ô trống hoặc fitness > elite cũ (hủy elite cũ)
             │         └─ ngược lại → DestroyImmediate, rejectedNotBetterThanElite++
             │
             ├─ archive.RecalculateDifficulties()      ← chia lại Easy/Medium/Hard theo tam phân vị
             └─ Debug.Log thống kê lý do loại
```

### 3.2 Sinh ứng viên (`MAPElitesGenerator`)

**Chọn độ khó kỳ vọng (aspirational)** trước khi sinh, theo trọng số `Easy:Medium:Hard = 4:2:1`. Độ khó này *định hướng* số lượng và loại NPC ngay từ lúc tạo, không quyết định nhãn cuối cùng.

**Random level (`CreateRandomLevel`):**
1. đặt destination ngẫu nhiên;
2. đặt player cách destination ≥ `MinPlayerGoalDistance = 4` (Manhattan);
3. đặt item cách destination ≥ `MinItemGoalDistance = 3`;
4. sinh NPC theo `GetNpcCountForDifficulty`: Easy 1–3, Medium 3–5, Hard 5–8;
5. loại NPC theo trọng số (`GetWeightedRandomPrefabIndex`): Easy ưu tiên Idle (15/15/15/15/8/8/3/3/2), Hard ưu tiên Random Step/Way (3/3/3/3/8/8/20/20/32), Medium random đều 0–8;
6. mỗi NPC lấy `seed = Random.Range(int.MinValue, int.MaxValue)` — chính seed này quyết định quỹ đạo NPC lúc chơi.

**Mutation (`LevelMutator.Mutate`):** clone level, áp ngẫu nhiên **1–3** thao tác trong 7 loại, trọng số lệch theo độ khó mục tiêu:

| Thao tác | Easy | Medium | Hard |
|---|---:|---:|---:|
| MoveNPC | 30 | 35 | 30 |
| ChangeType (theo trọng số độ khó) | 20 | 15 | 20 |
| MoveGoal (cách player ≥4, cách item ≥3) | 10 | 12 | 10 |
| MovePlayer (cách goal ≥4) | 10 | 12 | 10 |
| MoveItem (cách goal ≥3) | 10 | 12 | 10 |
| AddNPC (trần 8) | 3 | 7 | 17 |
| RemoveNPC (sàn 1) | 17 | 7 | 3 |

Điểm quan trọng về mặt thiết kế: mutation **không** tạo tường/ô chặn. `blockedCells` được copy nhưng không bao giờ được thêm. Toàn bộ "chướng ngại" của level là **thực thể động (NPC)** cộng ràng buộc khoảng cách.

### 3.3 Mô phỏng NPC (`EnemySimulator` / `DangerMapBuilder`)

`DangerMapBuilder` chạy `EnemySimulator` cho từng lượt `t = 0..50` và ghi bảng `danger[t][row][col]`:

- Mỗi NPC có `System.Random` **riêng** seed từ `NPCDef.seed` (`SimNPC`), nên quỹ đạo là **tất định**.
- `StepAll` cập nhật tuần tự từng NPC, dùng `SimBoard` để chặn di chuyển (không đi vào NPC khác, không ra biên, NPC 2 ô phải trống cả 2 ô đích).
- Bị chặn → `Reverse()` + reset bộ đếm, **không di chuyển lượt đó** — đúng như `NPCMover.PatrolStep` lúc chơi.

Đây là **điểm kỹ thuật then chốt của project**: `NPCMover.Initialize(NPCDef)` cũng tạo `new System.Random(def.seed)` và `ConfigureFromPrefabIndex` map `prefabIndex` → `(type, initialDirection, length)` giống hệt `SimNPC`. Nhờ vậy quỹ đạo NPC lúc chơi **khớp** với quỹ đạo BFS đã kiểm định (trước đây dùng `UnityEngine.Random` toàn cục nên lệch hoàn toàn — xem comment trong `NPCMover.cs`).

### 3.4 Đo lường (`BFSSolver.Evaluate`)

| Chỉ số | Cách tính | Ý nghĩa |
|---|---|---|
| `shortestPath` | số lượt tối thiểu tới đích (bỏ qua item) | độ dài đường cơ bản |
| `shortestPathCount` | số trạng thái đích ở độ sâu ngắn nhất | ~luôn = 1 (một ô đích), nên gần như chỉ là hằng số phạt |
| `reachableStates` | số trạng thái `(pos,turn)` được duyệt | "độ rộng" không gian chơi |
| `branchingFactor` | `Σ validMoves / reachableStates` | trung bình số lựa chọn mỗi lượt |
| `deadEndRatio` | `deadEnds / reachableStates` | tỉ lệ trạng thái không còn nước đi |
| `npcScore` | Idle 1, Fixed 2, RandomStep 4, RandomWay 6, + 2×(số NPC − 5) nếu >5 | "độ nguy hiểm" cộng dồn |
| `fullClearShortestPath` | BFS có `hasItem` | độ dài đường **thực sự** phải đi nếu muốn ăn reward + thắng |

**Fitness** (`CalculateFitness`):

```text
fitness = 2 × shortestPath
        + clamp(branchingFactor, 0, 5)
        + 20 × deadEndRatio
        − 0.5 × shortestPathCount
```

Trực giác: thưởng đường dài, nhiều lựa chọn, nhiều ngõ cụt (buộc phải suy nghĩ), phạt khi đường quá "thoáng".

### 3.5 Archive 3 chiều và chống "hội tụ về 9 NPC"

```text
x = clamp(fullClearShortestPath, 0, 19)     ← 20 mức độ dài đường thực
y = clamp(reachableStates / 10, 0, 19)      ← 20 mức độ rộng không gian
z = clamp(npcCount, 0, 9)                   ← 10 mức số NPC
```

Tổng **4.000 ô**, mỗi ô 1 elite. Chọn `fullClearShortestPath` thay vì `shortestPath` vì generator đã lọc full-clear nên đây mới là độ khó người chơi thật sự gặp.

Comment trong `MAPElitesArchive.cs` ghi lại một **bài học thiết kế rất đáng chú ý**: khi archive chỉ có 2 chiều, level ít NPC (Easy) và nhiều NPC (Hard) có thể rơi vào **cùng một ô** rồi cạnh tranh trực tiếp qua fitness. Vì `deadEndRatio` tăng theo số NPC, level nhiều NPC gần như luôn thắng → cả archive bị "kéo" về cấu hình ~9 NPC bất kể độ khó dự định. Thêm `z = số NPC` tách vùng cạnh tranh, mỗi mức NPC có "chỗ đứng" riêng. Đây là ví dụ điển hình của nguyên tắc: **descriptor phải tách được những thứ bạn muốn đa dạng**.

### 3.6 Phân loại độ khó

1. `TryInsert` gán tạm nhãn bằng `LevelDifficultyClassifier.Classify(score = fullClearShortestPath + npcScore)` với ngưỡng `EasyMaxScore = 26`, `MediumMaxScore = 40`.
2. Sau khi chạy xong, `RecalculateDifficulties()` **phân loại lại toàn bộ archive theo tam phân vị** (1/3, 2/3) của score → luôn xấp xỉ 1/3 mỗi loại, bất kể cấu hình NPC. Tên level được strip tiền tố cũ rồi gắn tiền tố mới (tránh `Medium_Easy_Generated_3`).
3. `Reclassify Difficulties` trong window cho phép phân loại lại **không cần chạy lại BFS**.

### 3.7 Export

- **Click 1 ô** trong lưới archive (đang xem lát cắt `z = viewNpcCount`) → `SaveLevel` với `EditorUtility.SaveFilePanelInProject`.
- **Export Easy/Medium/Hard** → duyệt **cả 20×20×10**, lọc theo `cell.difficulty`, tạo thư mục con `{folder}/{Difficulty}`, ghi `levelName` = tên file thật.
- `GetUniqueAssetPath` tự thêm `_1`, `_2`… để **không ghi đè** asset cũ (một lỗi cũ đã được sửa).

---

## 4. Công dụng với FeedTheCat

### 4.1 Cái được

1. **Bảo đảm playability ở mức solver**: mọi level được lưu đã qua *hai* BFS — tới đích được **và** có đường item→đích trong ≤ 50 lượt. So với sinh ngẫu nhiên thuần (`MAPEliteLevelGenerator` cũ), đây là bước nhảy lớn: level rơi vào archive gần như chắc chắn thắng được.
2. **Sinh được hàng loạt level cho 3 mức khó** mà không phải thiết kế tay, có phân bố 1/3–1/3–1/3.
3. **Parity runtime**: nhờ seed hoá `System.Random` + map `prefabIndex` tất định, quỹ đạo NPC mô phỏng = quỹ đạo lúc chơi. Đây là điều kiện *bắt buộc* để "solvable theo BFS" có nghĩa.
4. **Đa dạng có kiểm soát**: archive giữ level ngắn/dài, rộng/hẹp, ít/nhiều NPC cùng lúc; mutation bám theo elite tốt nên không phí iteration.
5. **Đo được chất lượng**: fitness + bảng thống kê lý do loại (`Overlap / Unsolvable / Không full-clear / Đã có elite tốt hơn`) cho biết ngân sách iteration đang mất ở đâu.
6. **Có công cụ người dùng**: archive hiển thị màu theo độ khó, chọn lát cắt theo số NPC, click để lưu từng level.

### 4.2 Cái còn thiếu (đọc từ mã, không phải từ log)

| Vấn đề | Chi tiết trong mã |
|---|---|
| **BFS bỏ qua `blockedCells`** | Cả `BFSSolver`, `EnemySimulator`, `SimBoard`, `LevelGenUtil` đều không đọc `blockedCells`. Hiện chưa thành lỗi vì generator **không sinh tường**, nhưng là bom hẹn giờ nếu sau này có level thủ công |
| **Simulator bỏ qua item & destination** | Runtime: `IsWalkableForNPC()` = `!occupiedByNPC && !occupiedByItem && !isDestination` → NPC **không** đi vào ô item/đích. Simulator chỉ mô hình occupancy NPC → quỹ đạo có thể lệch khi NPC đứng cạnh item |
| **Kích thước cứng 8×6** | 5 nơi hard-code `8`/`6` (`BFSSolver`, `DangerMapBuilder`, `EnemySimulator`, `SimBoard`, `LevelGenUtil`) — đổi board size là lệch ngay |
| **`shortestPathCount` không phải số route** | `visited[turn]` dedup theo vị trí nên với 1 ô đích luôn = 1; không đo được "bao nhiêu cách thắng" |
| **Descriptor không bắt layout** | Không hash bố cục, không mô tả route → hai level bố trí khác nhau vẫn có thể nằm cạnh nhau; ngược lại hai level gần giống nhau vẫn được giữ |
| **`y` dễ bão hoà** | `reachableStates / 10` với trần 19 → đạt ngưỡng 190 khá sớm, nhiều level dồn vào vài hàng cuối |
| **Không seed UI / không lưu archive** | `MAPElitesWindow` không có ô seed; tắt Unity là mất archive (phải Generate + Export trong một phiên) |
| **Không có benchmark** | Không log ra CSV/JSON, không có số `accepted/generated` qua nhiều seed → chưa thể khẳng định pass rate |
| **Chạy đồng bộ trên main thread** | 5.000 iteration × BFS 50 lượt × 2 lần BFS — có thể treo Editor vài phút |

---

## 5. Công dụng với game dạng bàn cờ nói chung

Mẫu **"MAP-Elites + solver"** là một trong những kiến trúc PCG mạnh nhất cho **bàn cờ hữu hạn, chuyển trạng thái tất định**:

- **Puzzle theo lượt** (Sokoban, sliding puzzle, mê cung có quái): state space nhỏ, chuyển trạng thái rẻ → BFS/A* là verifier lý tưởng.
- **Chiến thuật/tactics grid** (Fire Emblem-like, Into the Breach-like): cần level "có lời giải" với địch di chuyển → danger-map theo turn như project này.
- **Roguelike room generation**: đảm bảo mọi phòng sinh ra đều có đường đi & có ít nhất một thử thách hợp lệ.
- **Game đối kháng bàn cờ / board game số hoá**: sinh bàn cờ cân bằng (không ai có lợi thế tuyệt đối).
- **Sinh puzzle để test AI**: mỗi bin archive = một "độ khó/đặc tính" khác nhau → có bộ test đa dạng tự động.

Ưu điểm chung của mẫu này:

1. **Verifier rẻ và chính xác** — trên bàn cờ nhỏ, BFS chạy trong micro-giây, không cần heuristic.
2. **Quality-Diversity thay vì "một level tốt nhất"** — phù hợp game cần *nhiều* màn.
3. **Descriptor = trục thiết kế** — muốn đa dạng về gì (độ dài? số địch? độ mở?) thì thêm trục đó.
4. **Có thể chạy offline** — sinh trước, bake vào asset, không ảnh hưởng build/runtime.

Hạn chế chung:

1. **Chất lượng bị chặn bởi mô hình** — solver chỉ đúng bằng simulator. Nếu simulator lệch runtime, "solvable" là ảo giác.
2. **Fitness thường thiên lệch** — các chỉ số như `deadEndRatio` tăng theo số địch gây hội tụ (đúng bài học ở §3.5).
3. **Không đo được "vui"** — mọi chỉ số đều là proxy hình học/thống kê; cảm nhận người chơi phải playtest.
4. **Khó đảm bảo uniqueness** — nếu descriptor không encode cấu trúc, archive vẫn có thể chứa nhiều level gần trùng.

---

## 6. Thuật toán cải tiến / thay thế

### 6.1 Bảng so sánh

| Phương pháp | Cách làm | Playability | Đa dạng | Chi phí / điểm yếu | Khi nào chọn |
|---|---|---|---|---|---|
| **MAP-Elites + BFS (hiện tại)** | Archive QD + verifier | Cao *trong mô hình* | Cao theo descriptor đã chọn | Bị chặn bởi descriptor & parity simulator | Mục tiêu: nhiều level đa dạng, có tool duyệt archive |
| **Solution-first (constructive) + BFS** | Sinh **tuyến trước** (start→item→goal hợp lệ), rồi đặt NPC/chướng ngại *quanh* tuyến, verify lại bằng BFS | **Rất cao** (gần như 100% pass) | Trung bình — dễ ra level cùng "khuôn" nếu không đổi tuyến | Cần logic dựng tuyến + đặt vật cản; dễ quá chặt hoặc quá dễ | Baseline nên có để so sánh; production cần pass rate cao |
| **CVT-MAP-Elites** | Thay lưới đều bằng **centroidal Voronoi tessellation** (k-means trên không gian BD) | Như ME | **Cao hơn** ở không gian nhiều chiều | Cần chọn k, tốn bộ nhớ | Khi descriptor > 3–4 chiều, lưới đều bị thưa |
| **Deep-Grid MAP-Elites** | Mỗi ô lưu **nhiều** elite (một lưới con), giữ cả elite cũ | Như ME | **Cao hơn** — chống "mất nghiệm tốt" | Bộ nhớ × N | Khi muốn giữ lịch sử tiến hoá |
| **CMA-ME / CMA-MAE** | Dùng CMA-ES làm biến dị, "hướng" theo cải thiện fitness **và** lấp bin | Như ME | Cao, hội tụ nhanh hơn | Cần biểu diễn liên tục, code phức tạp | Khi số iteration ít mà cần phủ archive nhanh |
| **GA / NSGA-II + novelty** | Quần thể + crossover/mutation, fitness đa mục tiêu (khó, mới lạ) | Trung bình (cần verifier) | Cao nếu có novelty term | Dễ hội tụ, khó tune | Khi cần tối ưu nhiều mục tiêu cùng lúc (độ khó + độc đáo) |
| **Novelty Search + Local Competition** | Thưởng cá thể **khác biệt** thay vì tốt | Trung bình | **Rất cao** | Cần metric khoảng cách tốt | Khi archive bị "một màu" |
| **Constraint Programming / SAT / ASP** | Mã hoá biến (vị trí player/goal/NPC) + ràng buộc; solver trả nghiệm | **Rất cao** với ràng buộc tĩnh | Trung bình (cần blocking clause để lấy nhiều nghiệm) | Modeling khó; **trạng thái theo thời gian làm bùng nổ biến** | Khi yêu cầu cứng: không chồng ô, luôn có đường |
| **MCTS-guided generation** | Dùng MCTS để chọn thao tác sửa level, reward = Δfitness + Δcoverage | Cao | Cao | Tốn compute hơn ME, khó debug | Khi muốn "hướng" search thông minh hơn mutation ngẫu nhiên |
| **PCGRL (RL)** | Agent sửa lưới từng bước, reward = passability + difficulty + diversity | Không tự đảm bảo — vẫn cần verifier | Cao, pattern phong phú | Cần training, khó giải thích | Khi có nhiều dữ liệu & muốn pattern "giống người thiết kế" |
| **WFC** | Sinh tile theo ràng buộc lân cận từ mẫu | Không (chỉ cục bộ) | Tốt về hình thái | Không mô hình hoá được hành vi theo lượt | Chỉ dùng để sinh **địa hình/tường**, không làm generator chính |

### 6.2 Khuyến nghị theo mức can thiệp

**A. Sửa ngay trong pipeline hiện tại (rẻ, lợi ích cao)**

1. **Descriptor mới**: thêm chiều `z2 = số ô nguy hiểm trung bình mỗi lượt` hoặc `layoutHash` (dedupe cứng) hoặc `route signature` (chuỗi hướng U/D/L/R của full-clear path). Đây là cách trực tiếp nhất để đảm bảo **không trùng layout/route**.
2. **Sửa `shortestPathCount`**: đếm số **đường** bằng cách BFS lưu `count[v] = Σ count[u]` (đếm đường đi trong DAG theo turn), hoặc liệt kê route có giới hạn độ sâu.
3. **Đưa `blockedCells` + item + destination vào `SimBoard`**: để solver khớp 100% với `IsWalkableForNPC()`.
4. **Tham số hoá kích thước board** (`Rows/Cols` truyền vào thay vì `const 8/6`).
5. **Seed control + log CSV**: thêm ô `Seed` trong window → `Random.InitState(seed)`; xuất `iterations, attempted, overlap-free, solvable, full-clear, accepted, median fitness`.
6. **Chạy nền**: dùng `EditorApplication.update` chia nhỏ iteration theo frame, hoặc `Task.Run` cho phần BFS (không đụng API Unity) để Editor không treo.
7. **Chống bão hoà `y`**: đổi sang `clamp(log2(reachableStates), 0, 19)` hoặc dùng CVT.

**B. Thay chiến lược search (trung bình)**

8. **Solution-first hybrid**: sinh tuyến trước → đặt NPC dọc tuyến → MAP-Elites chỉ để *đa dạng hoá* các biến thể. Pass rate gần 100%, đa dạng vẫn do archive giữ.
9. **CMA-ME**: nếu vẫn muốn MAP-Elites nhưng cần phủ archive nhanh hơn với ít iteration.
10. **Deep-Grid**: giữ nhiều elite/ô để không mất nghiệm tốt khi bị thay thế.

**C. Đổi hẳn cách tiếp cận (đắt)**

11. **CP/SAT**: chỉ thực sự hấp dẫn nếu bạn **thêm tường tĩnh** và cần đảm bảo cứng "luôn có đường". Với NPC động, phải mã hoá trạng thái theo thời gian → bài toán phình rất nhanh; thực tế nên dùng CP để sinh *khung* rồi BFS hậu kiểm.
12. **PCGRL**: hướng nghiên cứu, không nên là lựa chọn đầu tiên cho board 48 ô.

### 6.3 Kết luận chọn lựa

- **Giữ MAP-Elites + BFS** làm xương sống — kiến trúc này *đúng* cho bài toán quality-diversity có verifier rẻ.
- **Nâng cấp rẻ nhất, hiệu quả nhất**: descriptor (route/layout signature) + sửa parity simulator + `shortestPathCount` thật. Ba việc này giải quyết đúng ba điểm yếu lớn nhất (trùng lặp, sai mô hình, đo sai).
- **Nếu cần pass rate ~100%**: thêm lớp **solution-first** phía trước, dùng MAP-Elites để đa dạng hoá.
- **Không nên**: chuyển sang SAT/CP hay RL trước khi có benchmark. Chưa có số liệu thì không thể biết cải tiến nào thực sự giúp.

---

## 7. Tóm tắt một đoạn

FeedTheCat dùng **MAP-Elites** để giữ một archive 3 chiều (độ dài đường full-clear × độ rộng không gian × số NPC, 4.000 ô) các level lưới 8×6, và dùng **BFS trên đồ thị `(vị trí, lượt)`** — với danger map dựng từ một simulator NPC có seed tất định khớp runtime — để loại mọi level không tới được đích hoặc không thể "vừa nhặt reward vừa thắng" trong 50 lượt. Ứng viên được sinh bằng random-init (40%) hoặc mutation 1–3 thao tác từ một elite ngẫu nhiên (60%), hướng theo độ khó kỳ vọng 4:2:1; cuối cùng độ khó được chia lại theo tam phân vị. Cách ghép này đúng về kiến trúc cho puzzle bàn cờ theo lượt: solver rẻ lo **playability**, archive lo **đa dạng**, và toàn bộ chạy offline trong Editor. Ba điểm cần cải thiện trước khi coi là production: descriptor chưa bắt được cấu trúc/route (nên thêm signature hoặc CVT/Deep-Grid), simulator chưa mô hình `blockedCells`/item/destination (rủi ro lệch runtime), và chưa có benchmark nhiều seed để chứng minh pass rate & uniqueness. Nếu cần pass rate gần tuyệt đối, hướng bổ sung hợp lý nhất là **solution-first + BFS verify**, giữ MAP-Elites làm lớp đa dạng hoá.

---

## 8. Bản đồ mã nguồn

| File | Vai trò |
|---|---|
| `BFS_MapElite_Claude/MAPElitesWindow.cs` | Editor window: Generate, vẽ archive, Export, Reclassify |
| `BFS_MapElite_Claude/MAPElitesGenerator.cs` | Vòng lặp chính, random-init vs mutate, lọc, thống kê loại |
| `BFS_MapElite_Claude/LevelMutator.cs` | 7 phép đột biến + trọng số theo độ khó |
| `BFS_MapElite_Claude/LevelGenUtil.cs` | Kích thước lưới, ràng buộc khoảng cách, trọng số NPC, `HasOverlap`, `TryPlaceNPC` |
| `BFS_MapElite_Claude/MAPElitesArchive.cs` | Archive 20×20×10, `TryInsert`, `GetRandomElite`, `RecalculateDifficulties` |
| `BFS_MapElite_Claude/LevelDifficultyClassifier.cs` | `npcScore`, `Classify`, strip tiền tố độ khó |
| `BFS/BFSSolver.cs` | 2 BFS (thường + hasItem), fitness, các chỉ số |
| `BFS/DangerMapBuilder.cs` | Bảng `danger[turn][8][6]` |
| `BFS/EnemySimulator.cs`, `SimNPC.cs`, `SimBoard.cs` | Mô phỏng NPC tất định theo seed |
| `BFS/DifficultyResult.cs`, `EliteCell.cs` | Struct/class dữ liệu kết quả |
| `Assets/Editor/Map-Elites/MAPEliteLevelGenerator.cs` | **Prototype cũ**: random thuần + chia thư mục theo độ khó, không có solver |
| `Assets/Editor/Map-Elites/MAPEliteGeneratorWindow.cs` + `LevelCandidateGenerator.cs` + `LevelDifficultySolver.cs` | **Prototype cũ**: archive 5×5, BFS tĩnh (không có thời gian, không có item) |
| `Assets/Script/Grid/NPCMover.cs` | Runtime NPC — `Initialize(NPCDef)` seed RNG, parity với simulator |
| `Assets/Script/Grid/GridCell.cs` | `IsWalkableForNPC()`, win/lose triggers |
| `Assets/Script/Manager/LevelManager.cs` | `ApplyLevel` → `GenerateBoard` → spawn NPC/item |
