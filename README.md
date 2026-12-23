<div align="center">

# 🏙️ Vịnh Lam – Destroy My City

**Thành phố 3D chạy ngay trong trình duyệt: ngắm 38 danh thắng, rồi thử 12 cách phá hủy nó.**

![Three.js](https://img.shields.io/badge/Three.js-r169-black?logo=three.js)
![WebGL 2](https://img.shields.io/badge/WebGL-2-990000?logo=webgl)
![Một file HTML](https://img.shields.io/badge/M%E1%BB%99t%20file-HTML-e34f26?logo=html5&logoColor=white)
![Không cần cài đặt](https://img.shields.io/badge/C%C3%A0i%20%C4%91%E1%BA%B7t-kh%C3%B4ng%20c%E1%BA%A7n-2ea44f)

![Giao diện chính](docs/images/giao-dien.jpg)

</div>

## Chơi ngay

Tải dự án về rồi mở `index.html` bằng Chrome, Edge, Firefox hoặc Safari bản mới. Không cần cài đặt hay build.
Khi không có mạng, game tự dùng bản Three.js nhúng sẵn trong file.

## Điểm nổi bật

- **Thành phố lớn:** 484 khu phố, 2.700 công trình, 9.600 cây, cùng xe cộ và người đi lại.
- **38 danh thắng** dựng bằng mô hình 3D, đều có thể bị phá. Phía chân trời là núi Phú Sĩ và vịnh Hạ Long.
- **Nhà sập thật:** tường vỡ thành từng mảng, rơi theo trọng lực và nằm lại thành đống đổ nát.
- **Dấu vết còn mãi:** hố bom khoét lõm vào mặt đất, có gờ đất, vệt cháy và lòng hố nung đỏ.
- **Âm thanh nhiều lớp:** tiếng nổ có vang, đến trễ và nghẹt dần theo khoảng cách.
- **Ngày, đêm và thời tiết:** nắng, mưa, sương mù, bão sét; danh thắng lên đèn khi trời tối.

| Nấm hạt nhân lúc hoàng hôn | Hố bom để lại |
|:---:|:---:|
| ![Hạt nhân](docs/images/hat-nhan.jpg) | ![Hố bom](docs/images/ho-bom.jpg) |
| **Thiên thạch lao xuống** | **Thành phố về đêm** |
| ![Thiên thạch](docs/images/thien-thach.jpg) | ![Ban đêm](docs/images/ban-dem.jpg) |

## 🇻🇳 Góc Việt Nam

| Cầu Rồng phun lửa | Ngọ Môn và Nhà thờ Đức Bà |
|:---:|:---:|
| ![Cầu Rồng](docs/images/cau-rong.jpg) | ![Ngọ Môn](docs/images/ngo-mon.jpg) |

**TP. Hồ Chí Minh:** Landmark 81, Bitexco, Chợ Bến Thành, Nhà thờ Đức Bà ·
**Hà Nội:** Keangnam Landmark 72, sân Mỹ Đình, Tháp Rùa, Chùa Một Cột, Khuê Văn Các ·
**Đà Nẵng:** Cầu Rồng, Cầu Vàng ·
**Huế:** Ngọ Môn, Chùa Thiên Mụ ·
**Ninh Thuận:** Tháp Chăm

<details>
<summary><b>24 danh thắng thế giới</b></summary>

Tháp Eiffel, Khải Hoàn Môn, Tượng Nữ thần Tự do, Empire State, Space Needle, Big Ben, Stonehenge, Đấu trường La Mã, Tháp nghiêng Pisa, Đền Parthenon, Nhà thờ Thánh Basil, Đền Taj Mahal, Angkor Wat, Vạn Lý Trường Thành, chùa năm tầng và cổng Torii, Tháp Tokyo, Petronas, Marina Bay Sands, Burj Khalifa, Burj Al Arab, Kim tự tháp Giza, Tượng Chúa Cứu Thế, Tượng Moai, Nhà hát Opera Sydney.

</details>

Bấm **Đi tới** trên bản đồ nhỏ để bay đến từng nơi:

![Danh sách danh thắng](docs/images/danh-thang.jpg)

## Kho vũ khí

| Phím | Công cụ | Phím | Công cụ |
|:---:|---|:---:|---|
| `1` | Bom thường | `7` | Thiên thạch |
| `2` | Tên lửa | `8` | Laser vệ tinh (bám theo chuột) |
| `3` | Bom chùm | `9` | Lốc xoáy |
| `4` | Bom cháy | `Z` | Động đất |
| `5` | Không kích (bấm hai lần để vẽ đường bay) | `X` | Hố đen |
| `6` | Hạt nhân | `C` | UFO |

Thanh **Sức công phá** chỉnh độ mạnh từ 1 đến 10. Phím `0` trở về chế độ quan sát.

## Điều khiển

| Thao tác | Chuột / bàn phím | Cảm ứng |
|---|---|---|
| Di chuyển | Kéo trái, `W` `A` `S` `D` | Kéo một ngón |
| Xoay, nghiêng | Kéo phải, `Q` `E` | Hai ngón |
| Thu phóng | Con lăn, `+` `−` | Chụm hai ngón |
| Bay tự do | `F`, lên `R`, xuống `V` | Nút máy bay |
| Tạm dừng | Phím cách | Nút tạm dừng |
| Khôi phục thành phố | `K` | Nút khôi phục |
| Tổng kết / âm thanh / ẩn giao diện | `T` / `M` / `H` | Nút góc trên |

Mỗi thành phố có một **mã số**. Nhập lại đúng mã để dựng lại đúng thành phố đó.

## Hiệu năng

Đo ở 1366×768, đồ họa mức Vừa, trên AMD Radeon 780M (card tích hợp): khoảng 56–60 FPS.
Máy yếu hơn thì chọn mức **Thấp** trong bảng Môi trường.

## Cấu trúc

```
index.html     Toàn bộ game: giao diện, mô hình, hiệu ứng, âm thanh
docs/images/   Ảnh chụp trong game
```

Mô hình, hiệu ứng và âm thanh đều được tạo bằng code, không dùng tài nguyên ngoài.
Three.js được phát hành theo giấy phép MIT.

---

<div align="center"><sub>Trò chơi mô phỏng mang tính giải trí. Tỷ lệ và số liệu không phản ánh thực tế.</sub></div>
