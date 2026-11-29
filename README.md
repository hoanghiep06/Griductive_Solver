# GRIDUCTIVE SOLVER

<p align="center">
  <img src="assets/branding/A04_logo_wide.png" alt="GRIDUCTIVE SOLVER" width="680">
</p>

<p align="center">
  Trò chơi phá án bằng suy luận mệnh đề, mã hóa CNF và bộ giải SAT DPLL.<br>
  Mọi kết luận đều phải được chứng minh — không đoán mò.
</p>

<p align="center">
  <img alt="Python 3.10+" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="PySide6" src="https://img.shields.io/badge/GUI-PySide6-41CD52?logo=qt&logoColor=white">
  <img alt="596 tests collected" src="https://img.shields.io/badge/pytest-596%20collected-blue">
</p>

## Giới thiệu

**GRIDUCTIVE SOLVER** là đồ án môn Cơ sở Trí tuệ Nhân tạo (CSC14003, HCMUS). Người chơi điều tra các nghi phạm trên bàn cờ và sử dụng những manh mối đã được công khai để chứng minh từng người là **Tội phạm** hay **Vô tội**.

Trạng thái trò chơi được biểu diễn bằng logic mệnh đề, chuyển sang dạng chuẩn hội CNF và giải bằng thuật toán DPLL. Trước khi một phán quyết được chấp nhận, hệ thống kiểm tra tính kéo theo bằng các truy vấn SAT. Vì vậy, người chơi không thể tiến triển bằng cách chọn ngẫu nhiên.

## Tính năng nổi bật

- Giao diện desktop xây dựng bằng PySide6, hỗ trợ điều hướng bằng chuột và bàn phím.
- 15 hồ sơ phá án: 5 màn 3×3, 5 màn 4×4 và 5 màn 5×5.
- Chế độ hướng dẫn tương tác dành cho người chơi mới.
- 9 loại manh mối: `FACT`, `SAME`, `DIFFERENT`, `EXACTLY`, `AT_LEAST`, `AT_MOST`, `IMPLIES`, `PARITY` và `COUNT_COMPARE`.
- Bộ mã hóa CNF và bộ giải DPLL được cài đặt trong dự án.
- Logic Agent có thể tìm bước đi bắt buộc, giải thích chứng cứ và tự động giải.
- Kiểm tra nghiệm duy nhất và khả năng giải tuần tự không cần đoán.
- Công cụ sinh, xác thực, xem trước bộ dữ liệu và benchmark bộ giải.
- Bộ kiểm thử tự động cho core, agent, controller, dữ liệu và GUI.

## Yêu cầu

- Python 3.10 trở lên.
- Windows, Linux hoặc macOS có môi trường đồ họa tương thích Qt 6.

## Cài đặt

Clone repository và chuyển vào thư mục dự án:

```bash
git clone https://github.com/hoanghiep06/Griductive_Solver.git
cd Griductive_Solver
```

Tạo môi trường ảo:

```bash
python -m venv .venv
```

Kích hoạt môi trường trên Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Hoặc trên Linux/macOS:

```bash
source .venv/bin/activate
```

Cài các thư viện cần thiết:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Nếu cần chạy toàn bộ bộ test GUI, cài thêm các phụ thuộc phát triển:

```bash
python -m pip install -r requirements-dev.txt
```

## Chạy ứng dụng

Tại thư mục gốc của dự án, chạy:

```bash
python main.py
```

Có thể khởi chạy trực tiếp module GUI:

```bash
python -m src.gui.app
```

Chế độ xem trước giao diện, không kết nối gameplay controller:

```bash
python -m src.gui.app --demo
```

## Cách chơi

1. Chọn một hồ sơ trong danh sách vụ án.
2. Đọc các manh mối đang được công khai.
3. Chọn một nghi phạm và đưa ra phán quyết Tội phạm hoặc Vô tội.
4. Hệ thống chỉ chấp nhận phán quyết nếu kết luận đó được chứng minh từ tri thức hiện có.
5. Mỗi phán quyết đúng sẽ mở thêm thông tin cho đến khi toàn bộ vụ án được giải quyết.

Luồng suy luận chính:

```text
Manh mối công khai
        ↓
Mã hóa mệnh đề thành CNF
        ↓
Truy vấn SAT bằng DPLL
        ↓
Kiểm tra kết luận bị bắt buộc
        ↓
Mở thẻ và cập nhật tri thức công khai
```

## Kiểm thử

Chạy toàn bộ test:

```bash
python -m pytest -q
```

Trên máy không có màn hình, đặt Qt chạy ở chế độ offscreen:

```bash
# Linux/macOS
QT_QPA_PLATFORM=offscreen python -m pytest -q
```

```powershell
# Windows PowerShell
$env:QT_QPA_PLATFORM = "offscreen"
python -m pytest -q
```

Kiểm tra nhanh lỗi cú pháp/import:

```bash
python -m compileall -q src tests
```

## Xác thực dữ liệu và benchmark

Xác thực 15 puzzle chính thức theo schema, ngữ nghĩa, nghiệm duy nhất và chuỗi suy luận công khai:

```bash
python tools/validate_puzzles.py --directory puzzles
```

Xuất thêm báo cáo JSON có thể phát lại:

```bash
python tools/validate_puzzles.py --directory puzzles --report docs/validation_report.json
```

Chạy benchmark DPLL cho toàn bộ puzzle:

```bash
python benchmark.py
```

So sánh hai cách mã hóa ràng buộc lực lượng và tạo biểu đồ:

```bash
python benchmark.py --encoding sequential --plot
python benchmark.py --encoding binomial --plot
```

## Cấu trúc dự án

```text
.
├── assets/                  # Hình ảnh, biểu tượng, texture và chân dung
├── docs/                    # Tài liệu thiết kế, tích hợp và báo cáo
├── puzzles/                 # 15 puzzle chính thức và manifest
├── puzzles_baseline/        # Bộ dữ liệu baseline để đối chiếu
├── schemas/                 # JSON Schema của puzzle
├── src/
│   ├── agent/               # Suy luận, chứng cứ và tìm bước đi bắt buộc
│   ├── controller/          # Điều phối phiên chơi và giao diện
│   ├── core/                # Mô hình miền, GameEngine và PublicKB
│   ├── encoder/             # Chuyển manh mối sang CNF
│   ├── gui/                 # Giao diện PySide6, component và animation
│   ├── solvers/             # Công thức CNF và DPLL SAT Solver
│   └── tutorial/            # Dữ liệu và trạng thái hướng dẫn
├── tests/                   # Unit, integration, dataset và GUI tests
├── tools/                   # Sinh, xác thực và xem trước puzzle
├── benchmark.py             # Chạy benchmark bộ giải
└── main.py                  # Entry point của ứng dụng
```

## Định dạng puzzle

Mỗi puzzle là một tệp JSON tuân theo [`schemas/puzzle.schema.json`](schemas/puzzle.schema.json). Các trường chính gồm:

- `grid_size`: kích thước bàn cờ (`3`, `4` hoặc `5`).
- `characters`: danh sách nhân vật và vị trí của họ.
- `hidden_solution`: đáp án nội bộ dùng để kiểm tra tính toàn vẹn.
- `initial_revealed`: các thẻ được mở khi bắt đầu.
- `clues`: tập manh mối gắn với các nhân vật.

Ứng dụng chỉ suy luận từ tri thức đã công khai. `hidden_solution` không được dùng để quyết định bước đi; nó chỉ dùng để phát hiện lỗi giữa đáp án, encoder và solver.

## Tài liệu kỹ thuật

- [Hướng dẫn tương tác](docs/INTERACTIVE_TUTORIAL.md)
- [Hợp đồng API Stage 2](docs/STAGE2_API_CONTRACT.md)
- [Thiết kế giao diện Stage 2](docs/STAGE2_UI_DESIGN.md)
- [Tài liệu encoder](docs/ENCODER_README.md)
- [Tài liệu tài nguyên đồ họa](assets/README.md)

## Nhóm phát triển

- Mai Hoàng Hiệp — Điều phối và tích hợp hệ thống
- Nguyễn Hoài Phước — Kỹ sư giao diện người dùng
- Phan Nguyễn Gia Huy — Kiểm thử và đánh giá hiệu năng
- Phan Thế Phong — Tài liệu và báo cáo đồ án
- Nguyễn Đức Tài — Tác tử suy luận logic

## Đóng góp

Mọi đóng góp đều được hoan nghênh. Vui lòng tạo issue để mô tả lỗi hoặc đề xuất, sau đó gửi pull request kèm test phù hợp. Không đưa đáp án puzzle vào log, ảnh chụp hoặc mô tả issue nếu không thật sự cần thiết.

## Giấy phép

Repository hiện chưa kèm tệp `LICENSE`. Mã nguồn vì vậy chưa được cấp quyền sử dụng, sửa đổi hoặc phân phối lại ngoài các quyền mặc định của nền tảng. Nhóm phát triển nên bổ sung giấy phép phù hợp trước khi phát hành dự án như một dự án mã nguồn mở.
