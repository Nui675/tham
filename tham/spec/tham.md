# SPECIFICATION: 3D LOW-POLY BEACH UMBRELLA & TOWEL SET (BỘ DÙ & THẢM BIỂN)

## 1. Thông tin tổng quan (Overview)
- **Tên tài sản (Asset Name):** `SM_BeachUmbrellaSet_LowPoly_01`
- **Loại đối tượng:** Environment Prop / Interactive Set (Bộ đạo cụ bãi biển gồm dù che nắng, thảm sọc nằm và sỏi chặn góc)
- **Phong cách mỹ thuật (Art Style):** Stylized Low-Poly, **Flat-Shaded** (mảng đa giác phẳng rõ cạnh, màu sắc tươi sáng rực rỡ theo bảng màu đã chốt; không texture nhiễu, không làm mịn smooth).
- **Trình dựng mục tiêu:** Google Antigravity (dựng procedural bằng Three.js / WebGL hoặc mesh tĩnh xuất `.glb` / `.gltf`).
- **Bộ ảnh tham chiếu đi kèm (đặt cùng thư mục `refs/`):**
  - Hình dáng đa hướng gốc (Geometry Reference): `front_4.png`, `back_4.png`, `left_4.png`, `right_4.png`, `top_3.png`, `bottom_3.png`, `34_4.png`.
  - Bảng đa hướng nền trắng đã lên màu tươi (Vibrant Multi-View): ảnh turnaround nền trắng có đủ 7 góc nhìn và chú thích song ngữ (đã chốt mẫu tán dù xen kẽ 2 màu vàng–xanh dương).
  - Bảng mã màu chuẩn góc 3/4 nền trắng (Color Analysis Sheet): ảnh góc `3/4` có 6 mã màu Hex chính thức (`#FFD335`, `#3CAEE3`, `#B55D21`, `#1E74D8`, `#C5561E`, `#8A9196`).

> **Lưu ý quan trọng về bảng màu:** Bộ ảnh gốc `front_4.png`–`top_3.png` chỉ dùng để **đối chiếu hình khối và vị trí chi tiết** (tán 3 màu nhạt cũ đã được bỏ). Khi dựng 3D, bắt buộc áp **bộ màu tươi 2 sắc xen kẽ Vàng `#FFD335` – Xanh dương `#3CAEE3`** theo đúng bảng đa hướng nền trắng và bảng mã màu góc `3/4`.

---

## 2. Mô tả đối tượng (Subject Description)
> *(Trong cảnh 3D này, bộ dù và thảm biển đóng vai trò như cụm đối tượng chính / prop trung tâm).*

Bộ tài sản gồm **2 cụm chính** liên kết bố cục sát nhau:

### 2.1. Dù bãi biển (`Beach_Umbrella`)
1. **Tán dù 8 múi (`Canopy`):** Hình bát giác đều (`8 segments`) xoè rộng dáng vòm nón thoải, các múi **tô màu xen kẽ 4 Vàng / 4 Xanh dương** (4 mặt chính diện `FRONT`, `BACK`, `LEFT`, `RIGHT` màu xanh dương `#3CAEE3`; 4 mặt góc chéo màu vàng `#FFD335`).
   - Mép ngoài của từng múi uốn cong **lượn vòm nhẹ xuống dưới** (*scalloped edge*).
   - Tán dù chia 2 tầng vòng cạnh từ đỉnh xuống mép để giữ nét cong đa giác low-poly rõ rệt (đối chiếu `34_4.png` và `top_3.png`).
2. **Chóp đỉnh dù (`Finial_Cap`):** Nút gỗ màu nâu đỏ đất nung gồm phần đế tròn/bát giác thấp và chóp nhọn nhỏ phía trên cùng tâm dù.
3. **Hệ khung nan dưới tán (`Ribs & Stretchers`, đối chiếu `bottom_3.png`):**
   - **8 nan gỗ chính (`Ribs`):** Chạy dọc từ tâm đỉnh ra 8 góc bát giác của tán dù, mỗi đầu nan lòi nhẹ thành một mấu nhọn nhỏ (`~2 – 3 cm`) ở 8 đỉnh mép ngoài (nhìn rõ trên `front_4.png` và `top_3.png`).
   - **8 thanh chống xiên (`Stretchers`):** Nối từ khớp trượt trên thân cán tỏa lên điểm giữa của 8 nan chính.
4. **Cán dù & khớp kim loại (`Pole, Runner & Ground Spike`):**
   - **Thân cán gỗ:** Hình trụ 8 cạnh thẳng đứng màu nâu gỗ tự nhiên.
   - **Khớp trượt trên (`Runner_Collar`):** Vòng ống màu xám kim loại nằm sát dưới gầm tán dù nơi hội tụ 8 thanh chống.
   - **Ống bọc chân & mũi cắm nhọn (`Ferrule & Ground_Spike`):** Ống bọc trụ xám phía dưới cán gỗ, thu nhọn thành cọc hình nón cắm xuống mặt đất/cát.
5. **Dây buộc cán dù (`Tie_Strap`):** Một vòng dây vải dẹt màu kem/be nhạt treo rủ từ khớp trượt trên (`Runner_Collar`), buông thành hình vòng bầu dục thon xuống khoảng 40% chiều cao thân gỗ lộ thiên, hơi xiên nhẹ về phía trước (`+Z`).

### 2.2. Thảm bãi biển & đá chặn góc (`Beach_Towel_Set`)
1. **Thảm sọc vải (`Towel_Sheet`):** Hình chữ nhật trải sát mặt đất cạnh chân dù, gồm **3 sọc dọc xanh dương đậm (`#1E74D8`)** xen giữa **4 dải nền trắng (`#ECEEF0`)** (2 dải trắng ngoài cùng + 2 dải trắng ở giữa).
   - Bề mặt thảm hơi **lượn sóng nhẹ và vểnh nhẹ mép** phía gần cán dù để trông mềm mại tự nhiên (nhìn rõ ở `front_4.png` và `back_4.png`), không phẳng cứng như miếng bìa.
   - **Tua rua (`Fringes / Tassels`):** Khoảng **11 – 12 dải tua rua nhỏ phẳng** ở mỗi đầu ngắn của thảm (`+Z` và `-Z`).
2. **Đá sỏi chặn góc (`Anchor_Pebble`):** **1 viên sỏi đa diện nhỏ low-poly** màu xám đá đặt đè ngay góc ngoài phía sau–bên trái của thảm để giữ thảm khỏi bay.
3. *(Chi tiết phụ trong ảnh gốc):* Ảnh `34_4.png`, `top_3.png`, `bottom_3.png` có một dải đệm mỏng màu be nhạt nằm thò ra ở cạnh dài ngoài của thảm. Khi dựng mới, **khuyến nghị bỏ hẳn lớp đế thừa này** (giữ thảm nằm sạch trực tiếp trên nền cát) để tránh rối lưới và lỗi Z-fighting.

- **Những chi tiết KHÔNG thêm vào:** Không thêm ghế nằm, dép, kem chống nắng, bóng biển hay vỏ sò; không thêm hoa văn phức tạp trên tán dù; không gắn texture sợi vải high-poly.

---

## 3. Hệ trục, Đơn vị, Tỷ lệ & Tọa độ đặt (Coordinate System & Placement)

### 3.1. Hệ trục & Đối chiếu 7 góc nhìn gốc
- **Hệ tọa độ chính (Three.js / WebGL / Unity):** `Y-Up`, bàn tay phải (`Right-Handed`).
  - `+Y`: Hướng lên trên (`TOP`).
  - `+Z`: Mặt trước (`FRONT` — khớp `front_4.png`: nhìn thẳng vào mặt dù màu xanh ở giữa, **thảm sọc nằm bên trái (`-X`)**, thấy đầu ngắn có sọc và viên sỏi ở mép ngoài cùng bên trái).
  - `-Z`: Mặt sau (`BACK` — khớp `back_4.png`: **thảm sọc nằm bên phải (`-X`)**, viên sỏi ở mép ngoài cùng bên phải).
  - `-X`: Mặt trái (`LEFT` — khớp `left_4.png`: thấy **chiều dài** của thảm, **viên sỏi nằm lệch về bên trái cán dù**, thân thảm kéo dài sang bên phải, **dây buộc nghiêng sang phải**).
  - `+X`: Mặt phải (`RIGHT` — khớp `right_4.png`: **viên sỏi nằm lệch về bên phải cán dù**, thân thảm kéo dài sang bên trái, **dây buộc nghiêng sang trái**).
  - **`34_4.png` (3/4 View):** Camera đặt trên cao góc **trước–trái (`-X, +Y, +Z`)** nhìn chếch xuống tán dù và tấm thảm tiền cảnh.
  - **`bottom_3.png` (Bottom View):** Nhìn thẳng từ dưới lên — thấy 8 nan gỗ tối màu, vòng dây buộc hướng nhẹ về phía thảm và mặt dưới 3 sọc thảm.
- **Lưu ý khi đối chiếu `top_3.png`:** Ảnh gốc `top_3.png` xoay **180° quanh trục đứng `Y`** so với hướng nhìn `front_4.png` (khiến thảm hiện ở góc trên–phải thay vì dưới–trái). Khi code tọa độ, ưu tiên chuẩn **`+Z = FRONT` theo đúng 4 mặt `front_4.png`, `back_4.png`, `left_4.png`, `right_4.png` và `34_4.png`**.
- **Quy đổi nếu dựng trong Blender (`Z-Up`):** `(X, Y, Z)_Blender = (X, -Z, Y)_ThreeJS`; khi xuất `.glb` bật `+Y Up`.
- **Đơn vị chuẩn:** Mét (`1 unit = 1 meter`).

### 3.2. Điểm gốc (Pivot / Origin) & Kích thước bao (Bounding Box)
- **Vị trí Origin `(0, 0, 0)`:** Nằm chính tại **mũi nhọn dưới cùng của chân cán dù (`Ground Spike Tip`)** trên mặt phẳng `Y = 0.00 m`.
- **Kích thước khung bao tổng thể (`W × D × H`):**
  - Chiều rộng (`X`, từ mép ngoài thảm đến rìa phải tán dù): **`~2.75 m`** (`X = -1.50` đến `+1.25`).
  - Chiều sâu (`Z`, từ rìa sau tán dù đến đầu tua rua trước thảm): **`~2.75 m`** (`Z = -1.25` đến `+1.55`).
  - Chiều cao (`Y`): **`2.40 m`** (từ mũi cắm `Y = 0.00` đến đỉnh chóp `Y = +2.40`).
  - *Tỷ lệ thực tế hài hòa cùng các asset trước trong bộ cảnh:* Seastack cao `10.0 m`, Twin Rock cao `2.0 m`, thềm đá `5.50 × 3.70 × 1.00 m`, và dù biển cao `2.40 m` khớp chuẩn chiều cao nhân vật `1.70–1.80 m`.

### 3.3. Quy tắc đặt mô hình trong cảnh 3D (Scene Placement)
- **Đặt trên sàn phẳng / Showcase Turntable (như `front_4.png`–`right_4.png`):**
  - `position = (0, 0, 0)`, `rotation = (0, 0, 0)`, `scale = (1, 1, 1)`.
  - Mũi cọc dù chạm khít `Y = 0.00 m`, mặt đáy thảm nằm sát `Y = 0.005 m`.
- **Đặt cắm xuống bãi cát thực tế (gợi ý trong game):**
  - Giữ **thảm ở đúng mặt cát (`Y_sand`)**, chỉ hạ riêng **`Umbrella_Group` xuống `Y = -0.15 m` đến `-0.18 m`** để phần mũi sắt nhọn cắm ngập tự nhiên trong cát, chừa lộ một phần ống bọc kim loại xám `#8A9196` trên mặt cát.
  - Có thể xoay nhẹ riêng `Umbrella_Group` nghiêng `5° – 10°` về phía mặt trời để tạo dáng bãi biển sinh động (lưu ý tách riêng 2 nhóm node trong cây phân cấp ở Mục 7).

---

## 4. Tọa độ tương đối & thông số chi tiết từng bộ phận (Component Layout)

### 4.1. Cụm dù bãi biển (`Umbrella_Group`, tâm trục tại `X = 0.00, Z = 0.00`)
| Bộ phận | Cao độ `Y` (m) | Kích thước / Bán kính (m) | Số đoạn (`Segments`) | Ghi chú hình dáng |
| :--- | :---: | :---: | :---: | :--- |
| **`Ground_Spike`** | `0.00 → 0.18` | Đáy `R = 0.036` → mũi `R = 0.003` | `8` | Hình nón kim loại cắm đất |
| **`Pole_Ferrule`** | `0.18 → 0.36` | `R = 0.038` | `8` | Ống bọc kim loại chân cán |
| **`Wood_Pole`** | `0.36 → 1.85` | `R = 0.028` | `8` | Thân gỗ tròn đều, trục thẳng đứng |
| **`Runner_Collar`** | `1.68