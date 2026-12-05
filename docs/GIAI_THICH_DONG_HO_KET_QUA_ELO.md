# Phần trình bày của Nguyễn Tuấn Phong

## Phạm vi phụ trách

Theo bảng phân công, nội dung của Nguyễn Tuấn Phong gồm:

1. **Dễ:** đầu hàng, bảng xếp hạng và thành tích.
2. **Trung bình:** kết thúc ván, ghi kết quả và Elo.
3. **Khó:** đồng hồ cờ chớp và xử lý hết giờ.

Tài liệu đi theo thứ tự trên và chỉ tập trung vào các tính năng này, không trình bày luật/đồng bộ bàn cờ, gợi ý nước đi/xin hòa, ghép trận/mời đấu, đăng ký/đăng nhập hay giao diện bàn cờ/trò chuyện.

## Cách đọc giao thức

Gói tin là dòng văn bản, các trường được phân cách bằng `|`. Trường đầu là tên lệnh; các trường sau là dữ liệu.

```text
GAME_OVER|WIN|SURRENDER|+16|1216
```

Gói trên báo người nhận thắng vì đối thủ đầu hàng, được cộng 16 Elo và có Elo mới là 1216. Kết quả `WIN` hoặc `LOSE` được gửi theo góc nhìn của từng người chơi.

## 1. Dễ — Đầu hàng, bảng xếp hạng và thành tích

### Đầu hàng

1. Người chơi chọn đầu hàng và xác nhận.
2. Yêu cầu gửi đến Server bằng lệnh `SURRENDER`.
3. Server coi người gửi là bên thua và kết thúc ván với lý do `SURRENDER`.
4. Hai người nhận `GAME_OVER` theo kết quả của mình:

   ```text
   GAME_OVER|LOSE|SURRENDER
   GAME_OVER|WIN|SURRENDER
   ```

Đầu hàng kết thúc ván ngay, nhưng chỉ đổi Elo nếu ván đủ điều kiện xếp hạng (xem phần Trung bình).

**Mã nguồn liên quan**

- `src/client/Theme/GameView.java` — nút đầu hàng gọi callback `onSurrender()`.
- `src/client/GamePanel.java` — `onSurrender()` xác nhận thao tác và gửi `Protocol.SURRENDER`.
- `src/client/MainFrame.java` — `send(...)` chuyển lệnh cho Client kết nối.
- `src/client/Client.java` — `send(...)` ghi lệnh thành một dòng qua socket.
- `src/server/ClientHandler.java` — nhận lệnh `SURRENDER`.
- `src/server/GameRoom.java` — `endGame(...)` kết thúc ván và xác định bên thua.

### Bảng xếp hạng

Client yêu cầu bảng bằng `LEADERBOARD`; Server trả tối đa 10 tài khoản:

```text
LEADERBOARD|tên:elo:thắng:thua:hòa|...
```

Ưu tiên Elo cao hơn; nếu bằng điểm, ưu tiên nhiều trận thắng hơn, sau đó xếp theo tên. Người ngoài top 10 có thể thấy hạng `-`, vì Server chỉ gửi top 10.

**Mã nguồn liên quan**

- `src/client/Theme/LobbyView.java` — khi mở mục Bảng xếp hạng, gọi callback `onLeaderboardRequested()`.
- `src/client/LobbyPanel.java` — `onLeaderboardRequested()` gửi `Protocol.LEADERBOARD`.
- `src/client/MainFrame.java` — sau khi có kết quả ván cũng gửi `LEADERBOARD` để làm mới dữ liệu.
- `src/client/Client.java` — `send(...)` chuyển lệnh qua socket.
- `src/server/ClientHandler.java` — `sendLeaderboard()` tạo dữ liệu phản hồi.
- `src/server/UserDao.java` — `topByElo(...)` truy vấn và sắp xếp top người chơi.
- `src/client/MainFrame.java` — nhận gói `LEADERBOARD`.
- `src/client/Theme/LobbyView.java` — `showLeaderboard(...)` hiển thị danh sách.

### Thành tích cá nhân

Client gửi `PROFILE`; Server trả:

```text
PROFILE|tên|elo|thắng|thua|hòa
```

Tổng số ván bằng thắng + thua + hòa. Khách không có hồ sơ thành tích; các thống kê chỉ tăng từ những ván đủ điều kiện xếp hạng.

**Mã nguồn liên quan**

- `src/client/Theme/LobbyView.java` — khi mở mục Thành tích, gọi callback `onProfileRequested()`.
- `src/client/LobbyPanel.java` — `onProfileRequested()` gửi `Protocol.PROFILE`.
- `src/client/MainFrame.java` — sau khi có kết quả ván cũng gửi `PROFILE` để tải lại thành tích.
- `src/client/Client.java` — `send(...)` chuyển lệnh qua socket.
- `src/server/ClientHandler.java` — `sendProfile()` đọc và gửi hồ sơ tài khoản.
- `src/server/UserDao.java` — đọc dữ liệu người dùng.
- `src/client/MainFrame.java` — nhận gói `PROFILE`.
- `src/client/Theme/LobbyView.java` — `showProfile(...)` hiển thị Elo và thống kê.

## 2. Trung bình — Kết thúc ván, ghi kết quả và Elo

Khi ván kết thúc, Server gửi:

```text
GAME_OVER|WIN/LOSE/DRAW|lý_do[|điểm_thay_đổi|Elo_mới]
```

Một số lý do kết thúc:

| Lý do | Kết quả |
|---|---|
| `SURRENDER` | Người đầu hàng thua |
| `TIMEOUT` | Người hết giờ thua |
| `DISCONNECT` | Người mất kết nối thua |
| `CHECKMATE` | Người bị chiếu hết thua |
| `STALEMATE` | Hòa |

Hai trường cuối của `GAME_OVER` chỉ được gửi khi ván được ghi nhận xếp hạng thành công. Nếu không đủ điều kiện, ván vẫn kết thúc nhưng không có thay đổi Elo.

### Điều kiện tính xếp hạng

- Cả hai người là tài khoản, không phải khách.
- Ván có ít nhất **2 nửa nước** (tổng cộng hai nước đi hợp lệ).
- Hòa thỏa thuận cần ít nhất **20 nửa nước** mới được tính điểm.

Tài khoản mới bắt đầu ở **1200 Elo**. Điểm thay đổi dựa trên Elo của hai người và kết quả. Ví dụ hai người cùng 1200 Elo: người thắng `+16`, người thua `-16`. Cờ thường và cờ chớp dùng chung một thang Elo.

**Mã nguồn liên quan**

- `src/client/MainFrame.java` — nhận `GAME_OVER`; nếu có thay đổi Elo thì cập nhật số Elo, sau đó yêu cầu tải lại `PROFILE` và `LEADERBOARD`.
- `src/server/GameRoom.java` — `finishGame(...)` chốt ván; `recordIfRanked(...)` kiểm tra điều kiện xếp hạng và cập nhật điểm.
- `src/server/RankingService.java` — `record(...)` tính kết quả xếp hạng, cập nhật thắng/thua/hòa và ghi ván.
- `src/server/EloCalculator.java` — `expected(...)`, `deltaForWhite(...)` tính Elo.
- `src/server/GameDao.java` — `insert(...)` ghi thông tin ván.
- `src/server/UserDao.java` — `applyResult(...)` cập nhật Elo và số trận.
- `src/client/GamePanel.java` — hiển thị kết quả và Elo thay đổi.

## 3. Khó — Đồng hồ cờ chớp và xử lý hết giờ

### Cách hoạt động

- Mặc định mỗi bên có **5 phút, không cộng giờ**.
- Server giữ thời gian chính thức; Client chỉ hiển thị.
- Sau nước đi hợp lệ, Server tính thời gian đã dùng, chuyển lượt và gửi trạng thái đồng hồ mới.
- Hết giờ thì người đang tới lượt thua với lý do `TIMEOUT`; đối thủ thắng.

Gói đồng hồ:

```text
CLOCK|ms_Trắng|ms_Đen|W/B|1
```

`W`/`B` cho biết bên đang tới lượt; `1` nghĩa là đồng hồ chạy. Khi hết giờ, hai người nhận kết quả theo góc nhìn của mình, ví dụ:

```text
GAME_OVER|LOSE|TIMEOUT
GAME_OVER|WIN|TIMEOUT
```

Nếu ván đủ điều kiện xếp hạng, `GAME_OVER` còn có thể kèm điểm thay đổi và Elo mới. Server là nơi quyết định hết giờ; con số hiển thị ở Client có thể lệch nhẹ do độ trễ mạng.

**Lưu ý khi thuyết trình:** Theo mã hiện tại, đồng hồ bắt đầu chạy ngay khi ván cờ chớp bắt đầu. Ghi chú cũ nói nước đầu được miễn giờ, nhưng quy tắc đó chưa khớp với phần triển khai.

**Mã nguồn liên quan**

- `src/server/GameRoom.java` — cấu hình đồng hồ; `start()` khởi động, `handleMove(...)` tính thời gian khi đi, `armFlag()`/`onFlag(...)` xử lý hết giờ, `sendClock()` gửi cập nhật.
- `src/protocol/Protocol.java` — định nghĩa lệnh `CLOCK`.
- `src/client/Client.java` — nhận dòng `CLOCK` từ socket; đây là gói Server gửi xuống, không phải lệnh Client gửi lên.
- `src/client/MainFrame.java` — nhận và phân tích gói `CLOCK`.
- `src/client/GamePanel.java` — chuyển thời gian sang màn hình ván đấu.
- `src/client/Theme/GameView.java` — hiển thị hai đồng hồ và đếm ngược trên giao diện.

## Các gói tin cần nhớ

| Gói tin | Ý nghĩa |
|---|---|
| `SURRENDER` | Yêu cầu đầu hàng |
| `GAME_OVER|kết_quả|lý_do` | Thông báo ván kết thúc |
| `GAME_OVER|kết_quả|lý_do|±điểm|Elo_mới` | Kết quả có cập nhật xếp hạng |
| `CLOCK|...` | Thời gian còn lại và bên đang tới lượt |
| `PROFILE` | Yêu cầu thành tích cá nhân |
| `LEADERBOARD` | Yêu cầu bảng xếp hạng |

## Bài nói gợi ý

> “Em trình bày theo ba mức trong phần được giao. Phần dễ gồm đầu hàng, bảng xếp hạng và thành tích: đầu hàng gửi `SURRENDER`, còn `PROFILE` và `LEADERBOARD` dùng để lấy thông tin cá nhân và top 10. Phần trung bình là kết thúc ván: Server gửi `GAME_OVER`; nếu hai người là tài khoản và ván đủ điều kiện thì kết quả kèm thay đổi Elo. Phần khó là đồng hồ cờ chớp: Server giữ thời gian chính thức, gửi `CLOCK` cho hai bên và xử lý `TIMEOUT` khi hết giờ.”
