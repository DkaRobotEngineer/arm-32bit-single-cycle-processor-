<!-- ======================================================================= -->
<!-- BÁO CÁO ĐỒ ÁN / BÀI TẬP LỚN CHUẨN QUY ĐỊNH TRÌNH BÀY ĐỒ ÁN TỐT NGHIỆP    -->
<!-- TRƯỜNG ĐẠI HỌC CÔNG NGHỆ - ĐẠI HỌC QUỐC GIA HÀ NỘI                       -->
<!-- ======================================================================= -->

<!-- PHỤ LỤC 01: TRANG BÌA (Không đánh số trang) -->

<div align="center">

**ĐẠI HỌC QUỐC GIA HÀ NỘI**  
**TRƯỜNG ĐẠI HỌC CÔNG NGHỆ**

<br>

*[CHÈN HÌNH: Logo Trường Đại học Công nghệ - ĐHQGHN]*

<br>

**Nguyễn Tiến Đạt**

<br>

# THIẾT KẾ VÀ HIỆN THỰC BỘ VI XỬ LÝ SINGLE-CYCLE ARM 32-BIT TÍCH HỢP BARREL SHIFTER TRÊN FPGA INTEL MAX 10

<br>

**ĐỒ ÁN TỐT NGHIỆP ĐẠI HỌC HỆ CHÍNH QUY**  
*(Ghi chú sử dụng: Tuân thủ mẫu Phụ lục 01 Quy định trình bày ĐATN của Trường ĐHCN; khi nộp cho học phần Thiết kế số và Vi xử lý - ELT3290, có thể đổi dòng tiêu đề loại văn bản thành "BÁO CÁO CUỐI KỲ HỌC PHẦN THIẾT KẾ SỐ VÀ VI XỬ LÝ (ELT3290)")*

**Ngành: Kỹ thuật Robot**

<br>

**HÀ NỘI - 2026**

</div>

---

<!-- PHỤ LỤC 02: TRANG PHỤ BÌA BẰNG TIẾNG VIỆT (Không đánh số trang) -->

<div align="center">

**ĐẠI HỌC QUỐC GIA HÀ NỘI**  
**TRƯỜNG ĐẠI HỌC CÔNG NGHỆ**

<br>

**Nguyễn Tiến Đạt**

<br>

# THIẾT KẾ VÀ HIỆN THỰC BỘ VI XỬ LÝ SINGLE-CYCLE ARM 32-BIT TÍCH HỢP BARREL SHIFTER TRÊN FPGA INTEL MAX 10

<br>

**ĐỒ ÁN TỐT NGHIỆP ĐẠI HỌC HỆ CHÍNH QUY**

**Ngành: Kỹ thuật Robot**

</div>

<br>

**Cán bộ hướng dẫn:** PGS.TS. Phạm Ngọc Quang *(ký tên)*

**Cán bộ đồng hướng dẫn:** KS. Đỗ Đình Minh *(ký tên)*

<br>

<div align="center">

**HÀ NỘI - 2026**

</div>

---

<!-- PHỤ LỤC 03: TRANG TÓM TẮT NỘI DUNG (Times New Roman 12pt, không đánh số trang) -->

<div align="center">

## TÓM TẮT

</div>

**Tóm tắt:** Trong lĩnh vực thiết kế số và kỹ thuật robot, làm chủ kiến trúc bộ xử lý ở mức chuyển giao thanh ghi là cơ sở quan trọng để xây dựng các hệ thống điều khiển nhúng. Đề tài này trình bày quá trình thiết kế, mô phỏng chức năng và tổng hợp phần cứng bộ vi xử lý ARM 32-bit kiến trúc đơn chu kỳ bằng ngôn ngữ SystemVerilog chuẩn IEEE 1800-2017 trên FPGA Intel MAX 10 mã 10M50DAF484C7G. Hệ thống áp dụng kiến trúc Harvard gồm nhân xử lý tách biệt khối điều khiển và đường truyền dữ liệu, kết nối với bộ nhớ lệnh và bộ nhớ dữ liệu đều có dung lượng 64 từ 32-bit theo cơ chế căn chỉnh địa chỉ 4 byte. Tập lệnh cốt lõi hỗ trợ các phép toán ADD, SUB, AND, ORR, truy xuất bộ nhớ LDR, STR và rẽ nhánh B, đồng thời bộ giải mã ALU bổ sung lệnh so sánh CMP. Đường truyền dữ liệu tích hợp khối mở rộng Barrel Shifter 32-bit hỗ trợ bốn chế độ dịch bit tổ hợp gồm dịch trái logic, dịch phải logic, dịch phải số học và xoay vòng phải. Khối logic điều kiện thực hiện kiểm tra đầy đủ mười bốn mã điều kiện ARM cùng chế độ mặc định dựa trên bốn cờ trạng thái âm, bằng không, nhớ và tràn nhằm khống chế an toàn việc ghi thanh ghi, bộ nhớ và bộ đếm chương trình. Kết quả mô phỏng ModelSim bằng chương trình kiểm thử tự động 21 lệnh xác nhận vi xử lý thực thi đúng chuỗi phép tính, dịch LSL, LSR, rẽ nhánh BEQ và truy xuất bộ nhớ, đạt kết quả thành công tại chu kỳ 16 lúc 175 ns. Tổng hợp trên Intel Quartus Prime đạt 0 lỗi, 0 chốt ngoài ý muốn, sử dụng 4.056 phần tử logic sau đặt và đi dây, tần số cực đại 44,38 MHz tại mô hình Slow 1200mV 85C. Báo cáo đồng thời chỉ rõ giới hạn chưa kiểm thử chế độ ASR, ROR, lệnh CMP và chưa gán chân thực nghiệm trên bo mạch DE10-Lite.

***Từ khóa:*** Vi xử lý ARM 32-bit, Kiến trúc đơn chu kỳ, Barrel Shifter, SystemVerilog.

---

<!-- TRANG LỜI CAM ĐOAN (5-10 dòng, sinh viên ký tên, không đánh số trang) -->

<div align="center">

## LỜI CAM ĐOAN

</div>

Tôi xin cam đoan toàn bộ nội dung, mã nguồn phần cứng SystemVerilog, kịch bản kiểm thử mô phỏng và các kết quả tổng hợp, phân tích định thời trình bày trong báo cáo này là công trình nghiên cứu và thực hiện nghiêm túc của bản thân tôi dưới sự hướng dẫn của PGS.TS. Phạm Ngọc Quang và KS. Đỗ Đình Minh. Các cơ sở lý thuyết, tập lệnh chuẩn, tài liệu thiết bị và chương trình kiểm thử tham khảo từ các nguồn tài liệu khác đều được trích dẫn đầy đủ, trung thực và ghi rõ trong danh mục Tài liệu tham khảo. Mọi kết quả mô phỏng trên ModelSim và thông số tổng hợp trên Intel Quartus Prime được báo cáo đúng với thực tế thực nghiệm của dự án; các phần chức năng mới thiết kế ở mức RTL nhưng chưa được kiểm thử hoặc chưa thực nghiệm trên phần cứng bo mạch đều được nêu rõ giới hạn. Tôi xin hoàn toàn chịu trách nhiệm trước Hội đồng và Nhà trường về tính trung thực của báo cáo này.

<br>

<div align="right">

*Hà Nội, ngày [CẦN BỔ SUNG: ...] tháng [CẦN BỔ SUNG: ...] năm 2026*  
**Sinh viên thực hiện**  
*(Ký và ghi rõ họ tên)*  

<br>

**Nguyễn Tiến Đạt** *(MSSV: 24022854)*

</div>

---

<!-- TRANG MỤC LỤC (Không đánh số trang) -->

<div align="center">

## MỤC LỤC

</div>

*(Lưu ý khi dàn trang trên Word/LaTeX: Cập nhật số trang tự động sau khi hoàn tất căn chỉnh khổ giấy A4, cỡ chữ 13pt, dãn dòng 1,3 lines; số trang bắt đầu đánh liên tục bằng số Ả Rập ở chính giữa lề dưới từ phần MỞ ĐẦU đến hết phần PHỤ LỤC)*

* **TÓM TẮT** ..................................................................................... [Trang đầu]
* **LỜI CAM ĐOAN** ............................................................................ [Trang đầu]
* **DANH MỤC CÁC KÝ HIỆU VÀ CHỮ VIẾT TẮT** ............................... [Trang đầu]
* **MỞ ĐẦU** ...................................................................................... [CẦN BỔ SUNG: số trang]
* **Chương 1. Tổng quan đề tài và cơ sở lý thuyết kiến trúc ARM** ........... [CẦN BỔ SUNG: số trang]
  * 1.1. Giới thiệu chung về vi xử lý RISC và kiến trúc ARMv4 ................. [CẦN BỔ SUNG: số trang]
    * 1.1.1. Đặc trưng tập lệnh RISC và kiến trúc Load/Store .................... [CẦN BỔ SUNG: số trang]
    * 1.1.2. Tổ chức bộ nhớ kiến trúc Harvard và quy tắc căn chỉnh 4 byte ... [CẦN BỔ SUNG: số trang]
    * 1.1.3. Cơ chế thực thi có điều kiện và vai trò thanh ghi R15 ............ [CẦN BỔ SUNG: số trang]
  * 1.2. Kiến trúc vi xử lý đơn chu kỳ và định dạng tập lệnh hỗ trợ .......... [CẦN BỔ SUNG: số trang]
    * 1.2.1. Chu trình thực thi lệnh đơn chu kỳ ($CPI = 1$) ..................... [CẦN BỔ SUNG: số trang]
    * 1.2.2. Định dạng mã lệnh 32-bit của các nhóm lệnh hỗ trợ ................ [CẦN BỔ SUNG: số trang]
  * 1.3. Ngôn ngữ thiết kế phần cứng, công cụ và phần cứng mục tiêu ......... [CẦN BỔ SUNG: số trang]
    * 1.3.1. Ngôn ngữ mô tả phần cứng SystemVerilog (IEEE 1800-2017) ......... [CẦN BỔ SUNG: số trang]
    * 1.3.2. Công cụ tổng hợp, mô phỏng và chip FPGA Intel MAX 10 ........... [CẦN BỔ SUNG: số trang]
  * 1.4. Bài toán thiết kế và phạm vi hiện thực của dự án ..................... [CẦN BỔ SUNG: số trang]
* **Chương 2. Thiết kế vi kiến trúc và các khối phần cứng RTL** ................ [CẦN BỔ SUNG: số trang]
  * 2.1. Kiến trúc phân cấp hệ thống (`top.sv` và `arm.sv`) ................... [CẦN BỔ SUNG: số trang]
    * 2.1.1. Giao tiếp cấp cao nhất giữa lõi vi xử lý và hai bộ nhớ ......... [CẦN BỔ SUNG: số trang]
    * 2.1.2. Phân tách Khối điều khiển và Đường truyền dữ liệu ............... [CẦN BỔ SUNG: số trang]
  * 2.2. Thiết kế Khối điều khiển (`controller.sv`) ........................... [CẦN BỔ SUNG: số trang]
    * 2.2.1. Khối giải mã lệnh (`decode`, `maindec`, `aludec`, `pclogic`) ... [CẦN BỔ SUNG: số trang]
    * 2.2.2. Thanh ghi cờ và khối kiểm tra 14 điều kiện (`condlogic`, `condcheck`) ... [CẦN BỔ SUNG: số trang]
    * 2.2.3. Cơ chế khóa an toàn tín hiệu điều khiển (Signal Gating) ........ [CẦN BỔ SUNG: số trang]
  * 2.3. Thiết kế Đường truyền dữ liệu (`datapath.sv`) ....................... [CẦN BỔ SUNG: số trang]
    * 2.3.1. Bộ đếm chương trình và logic cập nhật PC (`flopr`, `adder`, `mux2`) ... [CẦN BỔ SUNG: số trang]
    * 2.3.2. Tệp thanh ghi đa dụng `regfile.sv` và xử lý thanh ghi R15 ...... [CẦN BỔ SUNG: số trang]
    * 2.3.3. Khối mở rộng hằng số tức thời `extend.sv` ........................ [CẦN BỔ SUNG: số trang]
    * 2.3.4. Khối mở rộng Barrel Shifter 32-bit `shifter.sv` ................. [CẦN BỔ SUNG: số trang]
    * 2.3.5. Đơn vị số học và logic `alu.sv` và logic tạo cờ NZCV ........... [CẦN BỔ SUNG: số trang]
  * 2.4. Thiết kế hệ thống bộ nhớ và các phần tử nhớ (`imem`, `dmem`, `flopenr`) ... [CẦN BỔ SUNG: số trang]
  * 2.5. Phân tích luồng thực thi từng nhóm lệnh và mô hình đường trễ tới hạn ... [CẦN BỔ SUNG: số trang]
* **Chương 3. Xây dựng kịch bản kiểm thử và mô phỏng trên ModelSim** .......... [CẦN BỔ SUNG: số trang]
  * 3.1. Chương trình kiểm thử hợp ngữ 21 lệnh (`memfile.dat`, `generate_memfile.py`) ... [CẦN BỔ SUNG: số trang]
  * 3.2. Thiết kế Self-checking Testbench (`testbench.sv`) và kịch bản `run_sim.do` ... [CẦN BỔ SUNG: số trang]
  * 3.3. Phân tích dạng sóng và kết quả mô phỏng từng giai đoạn .............. [CẦN BỔ SUNG: số trang]
    * 3.3.1. Giai đoạn đặt lại hệ thống và xử lý số học/logic (Chu kỳ 1–7) .. [CẦN BỔ SUNG: số trang]
    * 3.3.2. Giai đoạn kiểm thử khối Barrel Shifter (Chu kỳ 8–9) ............ [CẦN BỔ SUNG: số trang]
    * 3.3.3. Giai đoạn cập nhật cờ trạng thái và rẽ nhánh `BEQ` (Chu kỳ 10–13) ... [CẦN BỔ SUNG: số trang]
    * 3.3.4. Giai đoạn truy xuất `dmem` và xác thực PASS (Chu kỳ 14–16) ..... [CẦN BỔ SUNG: số trang]
  * 3.4. Đánh giá mức độ bao phủ kiểm thử thực tế của Testbench ............. [CẦN BỔ SUNG: số trang]
* **Chương 4. Tổng hợp phần cứng, phân tích Netlist và đánh giá định thời trên FPGA** ... [CẦN BỔ SUNG: số trang]
  * 4.1. Cấu hình dự án tổng hợp trên Intel Quartus Prime (`arm_single_cycle.qsf`) ... [CẦN BỔ SUNG: số trang]
  * 4.2. Phân tích sơ đồ Netlist RTL Viewer ................................. [CẦN BỔ SUNG: số trang]
  * 4.3. Thống kê và phân tích tài nguyên phần cứng (Analysis & Synthesis và Fitter) ... [CẦN BỔ SUNG: số trang]
  * 4.4. Phân tích thời gian tĩnh (Timing Analyzer) và tần số cực đại $F_{max}$ ... [CẦN BỔ SUNG: số trang]
  * 4.5. Đánh giá kiến trúc đơn chu kỳ và đối chiếu tài liệu tham khảo ....... [CẦN BỔ SUNG: số trang]
* **Chương 5. Quản lý mã nguồn, hướng dẫn tái lập và hướng phát triển** ....... [CẦN BỔ SUNG: số trang]
  * 5.1. Tổ chức kho lưu trữ dự án và lịch sử phát triển trên GitHub ....... [CẦN BỔ SUNG: số trang]
  * 5.2. Quy trình chạy mô phỏng ModelSim và tổng hợp trên Quartus Prime .... [CẦN BỔ SUNG: số trang]
  * 5.3. Hướng dẫn lấy bổ sung hình ảnh chưa có trong kho lưu trữ ........... [CẦN BỔ SUNG: số trang]
  * 5.4. Đề xuất hoàn thiện kiểm thử và phát triển phần cứng tiếp theo ...... [CẦN BỔ SUNG: số trang]
* **KẾT LUẬN** .................................................................................. [CẦN BỔ SUNG: số trang]
* **PHỤ LỤC** ................................................................................... [CẦN BỔ SUNG: số trang]
  * Phụ lục A. Bảng mã máy chi tiết trong `sim/memfile.dat` ................. [CẦN BỔ SUNG: số trang]
  * Phụ lục B. Toàn văn mã nguồn SystemVerilog và tệp cấu hình hệ thống ..... [CẦN BỔ SUNG: số trang]
* **TÀI LIỆU THAM KHẢO** ........................................................................ [CẦN BỔ SUNG: số trang]

---

<!-- BẢNG CÁC KÝ HIỆU, CHỮ VIẾT TẮT (Xếp theo thứ tự bảng chữ cái tiếng Việt) -->

<div align="center">

## BẢNG CÁC KÝ HIỆU, CHỮ VIẾT TẮT

</div>

Bảng các ký hiệu và chữ viết tắt sử dụng trong báo cáo

| Ký hiệu / Chữ viết tắt | Thuật ngữ đầy đủ (Tiếng Anh / Tiếng Việt) | Ý nghĩa trong báo cáo |
| :--- | :--- | :--- |
| **ALU** | Arithmetic Logic Unit | Đơn vị tính toán số học và logic 32-bit |
| **ARM** | Advanced RISC Machine | Kiến trúc vi xử lý tập lệnh rút gọn ARM (ARMv4) |
| **ASR** | Arithmetic Shift Right | Phép dịch phải số học bảo toàn bit dấu MSB |
| **B** | Branch | Lệnh rẽ nhánh tương đối theo bộ đếm chương trình |
| **BEQ** | Branch if Equal | Lệnh rẽ nhánh có điều kiện khi cờ Zero bằng 1 |
| **BTA** | Branch Target Address | Địa chỉ đích của lệnh rẽ nhánh |
| **CMP** | Compare | Lệnh so sánh hai toán hạng (trừ và cập nhật cờ, không ghi `Rd`) |
| **CPI** | Cycles Per Instruction | Số chu kỳ xung nhịp trung bình để hoàn thành một lệnh |
| **CPU** | Central Processing Unit | Nhân xử lý trung tâm (`arm_core`) |
| **DMEM** | Data Memory | Bộ nhớ dữ liệu RAM đọc tổ hợp, ghi đồng bộ (`dmem`) |
| **ĐHQGHN** | Đại học Quốc gia Hà Nội | Đại học Quốc gia Hà Nội |
| **FF** | Flip-Flop | Phần tử nhớ chốt lật đồng bộ theo xung nhịp |
| **FPGA** | Field-Programmable Gate Array | Mảng cổng lập trình được (thiết bị mục tiêu Intel MAX 10) |
| **HDL** | Hardware Description Language | Ngôn ngữ mô tả phần cứng |
| **IMEM** | Instruction Memory | Bộ nhớ lệnh chỉ đọc ROM (`imem`) |
| **ISA** | Instruction Set Architecture | Kiến trúc tập lệnh của bộ vi xử lý |
| **LDR** | Load Register | Lệnh nạp dữ liệu 32-bit từ bộ nhớ RAM vào thanh ghi |
| **LE** | Logic Element | Phần tử logic cơ bản trên chip FPGA Intel MAX 10 |
| **LSL** | Logical Shift Left | Phép dịch trái logic, điền bit 0 vào bên phải |
| **LSR** | Logical Shift Right | Phép dịch phải logic, điền bit 0 vào bên trái |
| **LUT** | Look-Up Table | Bảng tra cứu hàm logic tổ hợp trong phần tử LE |
| **MUX** | Multiplexer | Bộ dồn kênh lựa chọn tín hiệu dữ liệu |
| **NOP** | No Operation | Trạng thái lệnh rỗng không làm thay đổi thanh ghi hay bộ nhớ |
| **NZCV** | Negative, Zero, Carry, oVerflow | Bốn cờ trạng thái (Âm, Bằng không, Nhớ, Tràn số có dấu) |
| **PC** | Program Counter | Bộ đếm chương trình trỏ tới địa chỉ lệnh đang thực thi |
| **RAM** | Random Access Memory | Bộ nhớ truy cập ngẫu nhiên đọc/ghi dữ liệu |
| **RISC** | Reduced Instruction Set Computer | Kiến trúc máy tính có tập lệnh rút gọn |
| **ROM** | Read-Only Memory | Bộ nhớ chỉ đọc chứa mã máy chương trình |
| **ROR** | Rotate Right | Phép xoay vòng bit sang phải trên từ 32-bit |
| **RTL** | Register-Transfer Level | Mức thiết kế chuyển giao thanh ghi |
| **STR** | Store Register | Lệnh lưu dữ liệu 32-bit từ thanh ghi ra bộ nhớ RAM |

---

<!-- BẮT ĐẦU ĐÁNH SỐ TRANG TỪ ĐÂY (Phần Mở đầu đến hết Phần Phụ lục) -->

<div align="center">

## MỞ ĐẦU

</div>

**1. Tính cần thiết của đề tài**

Trong sự phát triển mạnh mẽ của các hệ thống nhúng, tự động hóa công nghiệp và kỹ thuật robot, các bộ điều khiển số đòi hỏi nền tảng phần cứng xử lý gọn nhẹ, tin cậy và dễ dàng tùy biến theo bài toán chuyên dụng. Bên cạnh việc lập trình trên các vi điều khiển thương mại có sẵn, việc tự thiết kế, mô phỏng và tổng hợp một bộ vi xử lý hoàn chỉnh ở mức chuyển giao thanh ghi (RTL) giúp người kỹ sư hiểu sâu sắc cơ chế vận hành của phần cứng phía sau mỗi câu lệnh hợp ngữ — từ đường truyền dữ liệu (Datapath), khối điều khiển (Control Unit) cho đến giao tiếp bộ nhớ và phân tích đường trễ tới hạn trên chip FPGA. Kiến trúc ARM với triết lý tập lệnh rút gọn (RISC), cấu trúc nạp/lưu (Load/Store), định danh thanh ghi đồng nhất và khả năng thực thi có điều kiện là một trong những mẫu hình tiêu biểu nhất để nghiên cứu và hiện thực hóa trong giảng dạy cũng như ứng dụng thực tiễn [1], [2], [3].

**2. Ý nghĩa khoa học và thực tiễn**

Về mặt khoa học, đề tài hệ thống hóa phương pháp hiện thực vi kiến trúc ARM 32-bit đơn chu kỳ (Single-Cycle) theo chuẩn giáo trình quốc tế [3] kết hợp các khối chức năng mở rộng như bộ dịch bit tổ hợp Barrel Shifter 32-bit và khối kiểm tra đầy đủ 14 mã điều kiện ARM trên ngôn ngữ SystemVerilog chuẩn IEEE 1800-2017 [4]. Về mặt thực tiễn, đề tài xây dựng trọn bộ mã nguồn RTL sạch gồm 20 module phân cấp, kịch bản kiểm thử tự động (Self-checking Testbench) trên ModelSim và thực hiện biên dịch tổng hợp hoàn chỉnh hướng tới dòng FPGA Intel MAX 10 (`10M50DAF484C7G`) sử dụng trên bo mạch Terasic DE10-Lite [5]. Sản phẩm mã nguồn đóng vai trò làm lõi xử lý nền tảng rõ ràng, dễ bảo trì và có khả năng tái sử dụng để mở rộng thành vi kiến trúc đa chu kỳ (Multi-cycle), đường ống (Pipeline) hoặc tích hợp các ngoại vi điều khiển trong các bài toán robot thực tế.

**3. Đối tượng và phương pháp nghiên cứu**

Đối tượng nghiên cứu của đề tài là vi kiến trúc bộ vi xử lý ARMv4 32-bit đơn chu kỳ ($CPI = 1$) hoạt động theo mô hình kiến trúc Harvard cùng bộ nhớ lệnh 64 từ và bộ nhớ dữ liệu 64 từ [1], [2], [3]. Đề tài áp dụng phương pháp nghiên cứu kết hợp giữa thiết kế kỹ thuật số phân cấp từ trên xuống (Top-Down RTL Design) và kiểm chứng thực nghiệm bằng công cụ chuyên dụng:
- Thiết kế vi kiến trúc và mã hóa toàn bộ 20 module phần cứng bằng ngôn ngữ SystemVerilog (IEEE 1800-2017) với quy tắc tách biệt mạch tổ hợp (`always_comb`) và mạch tuần tự (`always_ff`) nhằm loại trừ chốt ngoài ý muốn (Latch).
- Kiểm chứng chức năng bằng kịch bản mô phỏng tự động trên **ModelSim - Intel FPGA Starter Edition 2020.1** thông qua chương trình hợp ngữ kiểm thử 21 lệnh (`sim/memfile.dat`) và phân tích dạng sóng theo từng chu kỳ xung nhịp.
- Tổng hợp, đặt và đi dây (Analysis & Synthesis, Fitter) và phân tích thời gian tĩnh (Timing Analyzer) trên **Intel Quartus Prime 20.1.0 Lite Edition** nhắm tới chip FPGA **Intel MAX 10 (`10M50DAF484C7G`)**.

**4. Nội dung và bố cục báo cáo**

Ngoài phần Mở đầu, Kết luận, Phụ lục và Tài liệu tham khảo, nội dung chính của báo cáo được tổ chức thành 5 chương:
- **Chương 1. Tổng quan đề tài và cơ sở lý thuyết kiến trúc ARM:** Trình bày nền tảng lý thuyết kiến trúc RISC/ARMv4, mô hình bộ nhớ Harvard và căn chỉnh địa chỉ 4 byte, cấu trúc lệnh hỗ trợ, công cụ thiết kế và phạm vi hiện thực thực tế của dự án.
- **Chương 2. Thiết kế vi kiến trúc và các khối phần cứng RTL:** Phân tích chi tiết kiến trúc phân cấp từ module `top.sv`, `arm.sv` xuống từng khối trong Control Unit (`decode`, `maindec`, `aludec`, `pclogic`, `condlogic`, `condcheck`), Datapath (`regfile`, `shifter`, `extend`, `alu`, các bộ cộng và bộ dồn kênh), hai khối bộ nhớ (`imem`, `dmem`), cũng như đường đi tín hiệu cho từng nhóm lệnh và mô hình đường trễ tới hạn.
- **Chương 3. Xây dựng kịch bản kiểm thử và mô phỏng trên ModelSim:** Mô tả chương trình hợp ngữ kiểm thử 21 lệnh, cơ chế tự kiểm tra của `testbench.sv`, tập lệnh tự động `run_sim.do`, phân tích chi tiết dạng sóng qua từng chu kỳ (từ lúc reset đến khi PASS ở chu kỳ 16 tại mốc `175 ns`) và đánh giá trung thực phạm vi bao phủ kiểm thử.
- **Chương 4. Tổng hợp phần cứng, phân tích Netlist và đánh giá định thời trên FPGA:** Phân tích sơ đồ RTL Viewer, thống kê tài nguyên sử dụng thực tế sau bước Analysis & Synthesis (`5.395 LEs`) và bước Fitter (`4.056 LEs`), lý giải nguyên nhân không suy diễn Block RAM M9K và tối ưu thanh ghi cờ, trình bày kết quả đo tần số cực đại $F_{max}$ từ Timing Analyzer ($44,38\text{ MHz}$ tại Slow 1200mV 85C) và đối chiếu khách quan với ước lượng lý thuyết ban đầu.
- **Chương 5. Quản lý mã nguồn, hướng dẫn tái lập và hướng phát triển:** Trình bày cấu trúc kho lưu trữ trên GitHub, hướng dẫn chạy mô phỏng và tổng hợp lại dự án, hướng dẫn chụp bổ sung các hình ảnh chi tiết còn thiếu và đề xuất các hướng hoàn thiện thực nghiệm tiếp theo.
---

# Chương 1. Tổng quan đề tài và cơ sở lý thuyết kiến trúc ARM

## 1.1. Giới thiệu chung về vi xử lý RISC và kiến trúc ARMv4

### 1.1.1. Đặc trưng tập lệnh RISC và kiến trúc Load/Store

Trong lịch sử phát triển kiến trúc máy tính, triết lý thiết kế **RISC** (*Reduced Instruction Set Computer*) ra đời nhằm tối ưu hóa tốc độ thực thi lệnh thông qua việc chuẩn hóa tập lệnh đơn giản, độ dài từ lệnh cố định và giảm độ phức tạp của mạch giải mã phần cứng [3]. Kiến trúc **ARMv4** (*Advanced RISC Machine phiên bản 4*) đại diện tiêu biểu cho dòng vi xử lý RISC 32-bit, được thiết kế với các đặc trưng cốt lõi sau [1], [2], [3]:

- **Chiều dài lệnh cố định 32-bit:** Ở chế độ tập lệnh ARM chuẩn, mọi câu lệnh máy đều có độ rộng đúng 32-bit (4 byte). Nhờ tính đều đặn này, bộ giải mã không cần các bước tách độ dài biến thiên phức tạp như kiến trúc CISC, giúp khối giải mã lệnh được hiện thực hoàn toàn bằng mạch logic tổ hợp.
- **Kiến trúc nạp/lưu (Load/Store Architecture):** Các lệnh xử lý dữ liệu số học và logic (`ADD`, `SUB`, `AND`, `ORR`, `CMP`) chỉ thao tác trực tiếp trên các thanh ghi nội bộ hoặc hằng số tức thời nằm trong mã lệnh. Việc trao đổi dữ liệu với bộ nhớ ngoài được tách riêng cho các lệnh truy xuất bộ nhớ chuyên biệt (`LDR` và `STR`).
- **Tập thanh ghi đồng nhất 32-bit:** Kiến trúc người dùng của ARMv4 cung cấp 16 thanh ghi 32-bit ký hiệu từ $R0$ đến $R15$, được chọn thông qua các trường địa chỉ 4-bit trong mã lệnh ($2^4 = 16$).
- **Mở rộng dịch bit nội tuyến:** Trong nhóm lệnh xử lý dữ liệu với toán hạng thanh ghi, toán hạng thứ hai ($Rm$) đi qua khối dịch bit phần cứng trước khi bước vào đơn vị tính toán số học và logic (ALU), cho phép thực hiện phép dịch hoặc xoay vòng kết hợp với phép tính toán trong cùng một lệnh [2], [3].

### 1.1.2. Tổ chức bộ nhớ kiến trúc Harvard và quy tắc căn chỉnh 4 byte

Về tổ chức hệ thống nhớ, mô hình **kiến trúc Harvard** tách biệt vật lý giữa **Bộ nhớ lệnh** (`imem` — *Instruction Memory*) và **Bộ nhớ dữ liệu** (`dmem` — *Data Memory*) với hai bus địa chỉ và dữ liệu độc lập [1], [3]. Trong thiết kế bộ xử lý đơn chu kỳ (Single-Cycle), việc tách riêng hai bộ nhớ là điều kiện tiên quyết: khi thực thi các lệnh truy xuất bộ nhớ như `LDR` hoặc `STR`, vi xử lý phải đồng thời đọc mã lệnh từ bộ nhớ lệnh và đọc/ghi dữ liệu tại bộ nhớ dữ liệu trong cùng một chu kỳ xung nhịp mà không phát sinh xung đột tài nguyên cấu trúc (*structural hazard*).

Trong kiến trúc ARM 32-bit, không gian địa chỉ được đánh địa chỉ theo từng byte (*byte-addressable*), trong khi mỗi từ lệnh (instruction word) và mỗi từ dữ liệu (data word) chuẩn có độ rộng 32-bit tương đương 4 byte. Vì vậy, các địa chỉ truy xuất theo từ hợp lệ luôn là bội số của 4 ($0, 4, 8, 12, \dots$), dẫn đến hai bit thấp nhất của bus địa chỉ 32-bit là `a[1:0]` luôn mang giá trị `2'b00` trong truy xuất căn chỉnh từ (*word-aligned*). Khi kết nối với mảng bộ nhớ dung lượng $64 \text{ từ} \times 32\text{-bit}$ (tương đương $256\text{ byte}$), địa chỉ từ 6-bit được ánh xạ trực tiếp từ lát cắt bit `a[7:2]` (`log_2(64) = 6`), qua đó thực chất chia địa chỉ byte cho 4 bằng cách bỏ qua 2 bit thấp `a[1:0]` và lấy đúng 6 bit chỉ số từ trong không gian nhớ 64 từ [1], [3].

### 1.1.3. Cơ chế thực thi có điều kiện và vai trò thanh ghi R15

Một đặc trưng nổi bật của tập lệnh ARMv4 so với nhiều kiến trúc RISC khác là **thực thi có điều kiện (*Conditional Execution*)** [2], [3]. Bốn bit cao nhất của mọi câu lệnh ARM 32-bit (`Instr[31:28]`) tạo thành trường điều kiện `Cond`. Dựa vào bốn cờ trạng thái được lưu giữ từ các lệnh trước đó có bật bit `S` (`N`: âm, `Z`: bằng không, `C`: nhớ/không mượn, `V`: tràn số có dấu), khối kiểm tra điều kiện quyết định lệnh hiện tại có được phép tác động đến trạng thái kiến trúc của CPU hay không. Nếu điều kiện không thỏa mãn, toàn bộ tín hiệu ghi thanh ghi, ghi bộ nhớ và rẽ nhánh bị chặn lại, biến lệnh đó thành một lệnh rỗng (*NOP*) an toàn mà không làm thay đổi dữ liệu hay gây lỗi luồng thực thi.

Bên cạnh đó, kiến trúc ARM hợp nhất **bộ đếm chương trình (`PC`)** vào tập thanh ghi dưới định danh thanh ghi **`R15`** (`4'b1111`). Di sản từ vi kiến trúc đường ống 3 tầng (*Fetch – Decode – Execute*) của ARM nguyên bản quy định rằng tại thời điểm một lệnh tại địa chỉ `PC` đang ở tầng thực thi, bộ nạp lệnh đã tiến trước hai từ lệnh ($2 \times 4 = 8\text{ byte}$) [2], [3]. Vì thế, để bảo đảm tương thích hoàn toàn với chuẩn mã máy ARM và cơ chế tính độ lệch nhảy tương đối (`Branch Target Address`), phần cứng vi xử lý đơn chu kỳ phải cung cấp giá trị **`PC + 8`** khi bất kỳ lệnh nào đọc thanh ghi `R15` (cũng như lấy `PC + 8` làm mốc cộng offset cho lệnh rẽ nhánh `B`).

## 1.2. Kiến trúc vi xử lý đơn chu kỳ và định dạng tập lệnh hỗ trợ

### 1.2.1. Chu trình thực thi lệnh đơn chu kỳ ($CPI = 1$)

Trong bộ xử lý **đơn chu kỳ (*Single-Cycle Processor*)**, mọi lệnh từ lúc bắt đầu nạp mã máy đến lúc hoàn tất cập nhật kết quả và chuyển sang địa chỉ lệnh kế tiếp đều được thực thi trọn vẹn trong **đúng 1 chu kỳ xung nhịp** ($CPI = 1.0$) [1], [3]. Luồng xử lý logic trong một chu kỳ bao gồm năm bước liên tiếp nhau theo lan truyền tín hiệu:
1. **Lấy lệnh (*Instruction Fetch*):** Bộ đếm chương trình `PC` xuất địa chỉ sang bộ nhớ lệnh `imem` để đọc tổ hợp mã lệnh 32-bit `instr`.
2. **Giải mã lệnh và đọc thanh ghi (*Decode & Register Read*):** Khối điều khiển phân tích trường `instr[31:12]` để tạo ra các tín hiệu điều phối; đồng thời tệp thanh ghi `regfile` đọc tổ hợp giá trị hai thanh ghi nguồn qua hai cổng đọc `ra1` và `ra2`.
3. **Dịch bit và thực thi (*Shift & Execute*):** Toán hạng đọc từ cổng thứ hai (`rd2`) đi qua bộ dịch phần cứng `shifter` (nếu dùng toán hạng thanh ghi), sau đó đi qua bộ chọn toán hạng ALU cùng với dữ liệu `rd1` để khối `alu` thực hiện phép cộng, trừ, AND, OR hoặc tính địa chỉ bộ nhớ/địa chỉ đích nhảy và tạo bốn cờ `{N, Z, C, V}`.
4. **Truy xuất bộ nhớ (*Memory Access*):** Đối với lệnh `LDR` hoặc `STR`, bộ nhớ dữ liệu `dmem` nhận địa chỉ từ ngõ ra `aluresult` của ALU; lệnh `LDR` đọc tổ hợp ngay trong chu kỳ, còn lệnh `STR` chuẩn bị dữ liệu ghi `writedata` và bật `memwrite = 1` để chốt vào `dmem` ở sườn dương xung nhịp kết thúc chu kỳ.
5. **Ghi ngược kết quả (*Writeback*):** Bộ dồn kênh kết quả chọn giữa `aluresult` và `readdata` để đưa về cổng ghi `wd3` của `regfile` (khi `regwrite = 1`), đồng thời bộ dồn kênh `PC` chọn giữa `PC + 4` hoặc kết quả địa chỉ nhánh để chốt vào `pcreg` tại sườn dương xung nhịp kế tiếp.

### 1.2.2. Định dạng mã lệnh 32-bit của các nhóm lệnh hỗ trợ

Theo chuẩn ARMv4 được cài đặt trong mã nguồn của dự án [2], [3], định dạng lệnh 32-bit được phân bố theo ba nhóm lệnh chính như minh họa ở Hình 1.1 và tổng hợp chi tiết trong Bảng 1.1.

[CHÈN HÌNH 1.1: Sơ đồ phân bố trường bit khuôn dạng mã lệnh ARMv4 32-bit cho 3 nhóm lệnh hỗ trợ: Data-processing (Register & Immediate), Memory (LDR/STR) và Branch (B)]

Hình 1.1. Khuôn dạng mã lệnh 32-bit kiến trúc ARMv4 cho các nhóm lệnh được hỗ trợ [2], [3]

Bảng 1.1. Tập lệnh cốt lõi và lệnh mở rộng được thiết kế trong mã nguồn của dự án

| Nhóm lệnh | Lệnh | `Cond` `[31:28]` | `Op` `[27:26]` | Trường `Funct` `[25:20]` / Mã thao tác | Định dạng toán hạng & chức năng RTL | Trạng thái kiểm thử trong `memfile.dat` |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| Xử lý dữ liệu | `ADD` / `ADDS` | 4 bit | `00` | `I=0/1`, `cmd=0100`, `S=0/1` | `Rd = Rn + Src2`; cập nhật `NZCV` nếu `S=1` | Đã kiểm thử `ADD` (Reg/Imm) |
| Xử lý dữ liệu | `SUB` / `SUBS` | 4 bit | `00` | `I=0/1`, `cmd=0010`, `S=0/1` | `Rd = Rn - Src2`; cập nhật `NZCV` nếu `S=1` | Đã kiểm thử `SUB`, `SUBS` |
| Xử lý dữ liệu | `AND` / `ANDS` | 4 bit | `00` | `I=0/1`, `cmd=0000`, `S=0/1` | `Rd = Rn & Src2`; cập nhật `NZ` nếu `S=1` | Đã kiểm thử `AND` |
| Xử lý dữ liệu | `ORR` / `ORRS` | 4 bit | `00` | `I=0/1`, `cmd=1100`, `S=0/1` | `Rd = Rn \| Src2`; cập nhật `NZ` nếu `S=1` | Đã kiểm thử `ORR` |
| Xử lý dữ liệu (Mở rộng RTL) | `CMP` | 4 bit | `00` | `I=0/1`, `cmd=1010`, `S=1` | Tính `Rn - Src2`, bật `nowrite=1`, cập nhật `NZCV` | **Chưa kiểm thử** trong testbench |
| Truy xuất bộ nhớ | `LDR` | 4 bit | `01` | `Funct[0] = L = 1` | `Rd = DMEM[Rn + zero_ext(Instr[11:0])]` | Đã kiểm thử `LDR` |
| Truy xuất bộ nhớ | `STR` | 4 bit | `01` | `Funct[0] = L = 0` | `DMEM[Rn + zero_ext(Instr[11:0])] = Rd` | Đã kiểm thử `STR` |
| Rẽ nhánh | `B` (cùng `Cond`) | 4 bit | `10` | `Branch = 1` | Nếu `CondEx=1`: `PC = (PC + 8) + (sign_ext(Instr[23:0]) << 2)` | Đã kiểm thử `BEQ`, `B` |

Đối với các lệnh xử lý dữ liệu dùng toán hạng thanh ghi (`I = Funct[5] = 0`), trường 12-bit thấp `Instr[11:0]` mang các tham số điều khiển dịch bit `shamt = Instr[11:7]` (5 bit: $0 \div 31$), `shtype = Instr[6:5]` (2 bit chế độ dịch), `Instr[4] = 0` và `Rm = Instr[3:0]`. Đối với toán hạng tức thời (`I = 1`), khối `extend.sv` thực hiện mở rộng không dấu 8-bit `Instr[7:0]` (không thực hiện xoay 4-bit `rot` trong `Instr[11:8]`).

## 1.3. Ngôn ngữ thiết kế phần cứng, công cụ và phần cứng mục tiêu

### 1.3.1. Ngôn ngữ mô tả phần cứng SystemVerilog (IEEE 1800-2017)

Toàn bộ dự án được phát triển bằng **SystemVerilog** theo chuẩn IEEE 1800-2017 [4]. So với Verilog-2001 truyền thống, SystemVerilog cung cấp các cấu trúc mô tả phần cứng chặt chẽ giúp giảm thiểu lỗi tổng hợp ngoài ý muốn:
- Kiểu dữ liệu `logic` thống nhất cho cả tín hiệu dây dẫn tổ hợp và thanh ghi chốt lật, khắc phục sự nhầm lẫn giữa `wire` và `reg`.
- Khối thủ tục chuyên biệt `always_comb` cho mạch tổ hợp (tự động nhạy với toàn bộ tín hiệu đọc bên trong và cảnh báo sớm khi thiếu nhánh gán gây sinh chốt Latch) và `always_ff` cho mạch tuần tự kích hoạt theo sườn xung nhịp.
- Hỗ trợ tham số hóa linh hoạt (`parameter WIDTH = 32`) cho các khối cơ sở như `adder`, `mux2`, `flopr`, `flopenr` và cấu trúc tự kiểm tra (`bit`, `integer`, `$display`, `$stop`) trong môi trường kiểm thử `testbench.sv`.

### 1.3.2. Công cụ tổng hợp, mô phỏng và chip FPGA Intel MAX 10

Thông số về chuỗi công cụ thiết kế, kiểm chứng và chip mục tiêu được tổng hợp chính xác từ tệp cấu hình `quartus/arm_single_cycle.qsf`, báo cáo biên dịch trên máy cục bộ và tài liệu kho lưu trữ, được liệt kê trong Bảng 1.2 [5].

Bảng 1.2. Phần mềm và thiết bị mục tiêu sử dụng trong dự án

| Hạng mục | Tên công cụ / Thiết bị | Phiên bản / Thông số cụ thể (xác minh từ repo) | Vai trò trong đồ án |
| :--- | :--- | :--- | :--- |
| Ngôn ngữ mô tả | SystemVerilog | Chuẩn IEEE 1800-2017 | Viết 20 module RTL (`src/`) và testbench (`sim/`) |
| Công cụ tổng hợp & biên dịch | Intel Quartus Prime | Version 20.1.0 Build 711 (06/05/2020) SJ Lite Edition | Phân tích, tổng hợp RTL, đặt và đi dây (Fitter), phân tích định thời |
| Công cụ mô phỏng chức năng | ModelSim - Intel FPGA | Starter Edition 2020.1 | Biên dịch, chạy script `run_sim.do`, kiểm chứng dạng sóng & log PASS/FAIL |
| Công cụ hỗ trợ mã máy | Python & Script hợp ngữ | Python (`sim/generate_memfile.py`) | Chuyển đổi 21 lệnh ARMv4 mẫu sang tệp mã hex `memfile.dat` |
| Chip FPGA mục tiêu | Intel MAX 10 | `10M50DAF484C7G` (49.760 LEs, 1.677.312 bit nhớ, 360 chân I/O) | Đích tổng hợp và phân tích tài nguyên, nhiệt độ $0^\circ\text{C} \div 85^\circ\text{C}$, nguồn $1{,}2\text{ V}$ |
| Nền tảng bo mạch tham chiếu | Terasic DE10-Lite | Tham chiếu theo README/tài liệu dự án | Nền tảng đích (hiện chưa gán chân I/O trên board trong `.qsf`) |

## 1.4. Bài toán thiết kế và phạm vi hiện thực của dự án

Dựa trên nội dung thực tế trong mã nguồn và cấu hình dự án, phạm vi thực hiện của đề tài được xác định rõ ràng và minh bạch như sau:
1. **Thiết kế RTL đầy đủ cho bộ vi xử lý đơn chu kỳ:** Xây dựng trọn vẹn 20 tệp SystemVerilog phân cấp trong thư mục `src/`, bao trùm từ module đỉnh `top.sv`, lõi `arm.sv`, bộ điều khiển `controller.sv`, đường dữ liệu `datapath.sv`, đến hai bộ nhớ tích hợp `imem.sv` và `dmem.sv`.
2. **Tích hợp hai phần cứng mở rộng:**
   - Mở rộng đường dữ liệu bằng khối **Barrel Shifter 32-bit (`shifter.sv`)** gắn tại ngõ ra `rd2` của tệp thanh ghi để hỗ trợ 4 chế độ dịch bit tổ hợp (`LSL`, `LSR`, `ASR`, `ROR`) trên 0 đến 31 bit.
   - Mở rộng khối điều khiển với **bộ giải mã 14 mã điều kiện ARM (`condcheck.sv`)** (`EQ` đến `LE`, cộng nhánh luôn thực thi `AL`) và hỗ trợ giải mã lệnh so sánh **`CMP`** (`aludec.sv`, `decode.sv`).
3. **Kiểm chứng mô phỏng tự động trên ModelSim:** Thực thi chương trình 21 lệnh trong `memfile.dat` thông qua `testbench.sv`, xác minh tính đúng đắn của các phép tính `ADD`, `SUB`, `AND`, `ORR`, tiền dịch `LSL` và `LSR`, cập nhật cờ với `SUBS`, rẽ nhánh `BEQ`/`B`, cùng cơ chế đọc/ghi bộ nhớ `LDR`/`STR`.
4. **Tổng hợp và phân tích tài nguyên/định thời trên Quartus Prime:** Hoàn tất toàn bộ quy trình biên dịch (*Analysis & Synthesis*, *Fitter*, *Assembler*, *Timing Analyzer*, *EDA Netlist Writer*) cho chip `10M50DAF484C7G`. Đồng thời, báo cáo ghi nhận trung thực hai giới hạn hiện tại của phiên bản mã nguồn: (i) kịch bản `memfile.dat` chưa có ca kiểm thử trực tiếp cho `ASR`, `ROR`, `CMP` và 12 mã điều kiện khác ngoài `EQ`/`AL`; (ii) tệp cấu hình `arm_single_cycle.qsf` chưa khai báo tệp ràng buộc thời gian `.sdc` và chưa thực hiện gán chân vật lý (`set_location_assignment`) để nạp chạy thực nghiệm trên bo mạch DE10-Lite.

---

# Chương 2. Thiết kế vi kiến trúc và các khối phần cứng RTL

## 2.1. Kiến trúc phân cấp hệ thống (`top.sv` và `arm.sv`)

### 2.1.1. Giao tiếp cấp cao nhất giữa lõi vi xử lý và hai bộ nhớ

Toàn bộ thiết kế được đóng gói theo mô hình cây phân cấp rõ ràng gồm 20 module SystemVerilog trong thư mục `src/`, trong đó module mức cao nhất là `top.sv` [1], [3]. Danh mục đầy đủ toàn bộ các module trong hệ thống được thống kê trong Bảng 2.1.

Bảng 2.1. Danh mục các module SystemVerilog trong hệ thống và cấu trúc phân cấp

| STT | Tên tệp / Module | Phân hệ trực thuộc | Chức năng chính | Tham số / Độ rộng đặc trưng |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `top.sv` (`top`) | Mức đỉnh hệ thống | Kết nối lõi `arm_core`, bộ nhớ lệnh `imem_inst` và bộ nhớ dữ liệu `dmem_inst` | Giao tiếp ngoài: `clk`, `reset`, `writedata[31:0]`, `dataadr[31:0]`, `memwrite` |
| 2 | `arm.sv` (`arm`) | Nhân xử lý trung tâm | Liên kết Khối điều khiển `c` và Đường truyền dữ liệu `dp` | Bus lệnh 32-bit, địa chỉ 32-bit |
| 3 | `controller.sv` (`controller`) | Khối điều khiển | Ghép nối `decode` và `condlogic` | Nhận `instr[31:12]` và `aluflags[3:0]` |
| 4 | `decode.sv` (`decode`) | Khối điều khiển | Gộp `maindec`, `aludec`, `pclogic` và triệt tiêu `regw` khi `CMP` | `regw = regw_main & ~nowrite` |
| 5 | `maindec.sv` (`maindec`) | Khối điều khiển | Giải mã `op`, `funct5`, `funct0` thành 10 bit điều khiển nền | Bảng chân trị tổ hợp |
| 6 | `aludec.sv` (`aludec`) | Khối điều khiển | Giải mã `alucontrol`, mặt nạ `flagw[1:0]` và `nowrite` | Hỗ trợ `ADD`, `SUB`, `AND`, `ORR`, `CMP` |
| 7 | `pclogic.sv` (`pclogic`) | Khối điều khiển | Phát hiện nhảy `branch` hoặc ghi `Rd == 15` để bật `pcs` | `pcs = ((rd == 4'b1111) & regw) \| branch` |
| 8 | `condlogic.sv` (`condlogic`) | Khối điều khiển | Lưu 2 cặp cờ `NZ`/`CV` qua `flopenr` và cổng AND khóa tín hiệu | Khống chế `pcsrc`, `regwrite`, `memwrite` |
| 9 | `condcheck.sv` (`condcheck`) | Khối điều khiển | Kiểm tra 14 điều kiện ARM + `AL` theo 4 bit `cond` | Mã hóa `4'b0000` đến `4'b1110` |
| 10 | `datapath.sv` (`datapath`) | Đường truyền dữ liệu | Liên kết PC, RegFile, Barrel Shifter, Extend, ALU và các MUX | Đường dữ liệu 32-bit |
| 11 | `regfile.sv` (`regfile`) | Đường truyền dữ liệu | Tệp 15 thanh ghi `R0–R14` 32-bit, cổng đọc `R15` trả về `PC+8` | 2 cổng đọc tổ hợp, 1 cổng ghi đồng bộ |
| 12 | `shifter.sv` (`shifter`) | Đường truyền dữ liệu | Khối Barrel Shifter 32-bit mở rộng gắn sau ngõ ra `rd2` | 4 chế độ `LSL`, `LSR`, `ASR`, `ROR` (`0..31` bit) |
| 13 | `alu.sv` (`alu`) | Đường truyền dữ liệu | Khối số học & logic 32-bit và tạo 4 cờ trạng thái `{N, Z, C, V}` | Bộ cộng 33-bit cho `ADD`/`SUB` |
| 14 | `extend.sv` (`extend`) | Đường truyền dữ liệu | Mở rộng hằng số tức thời 8-bit, 12-bit, 24-bit lên 32-bit | 3 chế độ theo `immsrc[1:0]` |
| 15 | `adder.sv` (`adder`) | Khối cơ sở | Bộ cộng song song tham số hóa dùng cho `pcadd4` và `pcadd8` | `WIDTH = 32` |
| 16 | `mux2.sv` (`mux2`) | Khối cơ sở | Bộ dồn kênh 2 sang 1 tham số hóa (`pcmux`, `srcbmux`, `resmux`, `ra1mux`, `ra2mux`) | `WIDTH = 32` hoặc `WIDTH = 4` |
| 17 | `flopr.sv` (`flopr`) | Khối cơ sở | Thanh ghi D-Flip-Flop có reset bất đồng bộ mức cao (dùng cho `pcreg`) | `WIDTH = 32` |
| 18 | `flopenr.sv` (`flopenr`) | Khối cơ sở | Thanh ghi D-Flip-Flop có `en` và reset bất đồng bộ (dùng cho cờ) | `WIDTH = 2` trong `condlogic` |
| 19 | `imem.sv` (`imem`) | Bộ nhớ hệ thống | Bộ nhớ lệnh ROM 64 từ 32-bit đọc tổ hợp theo `a[7:2]` | Khởi tạo sẵn 21 lệnh + `$readmemh` |
| 20 | `dmem.sv` (`dmem`) | Bộ nhớ hệ thống | Bộ nhớ dữ liệu RAM 64 từ 32-bit đọc tổ hợp, ghi đồng bộ theo `clk` | Địa chỉ `a[7:2]`, xóa 0 ban đầu |

Sơ đồ kiến trúc tổng thể ở mức đỉnh `top` nối ba khối chức năng chính theo kiến trúc Harvard được thể hiện trong Hình 2.1.

[CHÈN HÌNH 2.1: Sơ đồ khối kiến trúc tổng thể hệ thống vi xử lý ARM 32-bit theo mô hình Harvard kết nối arm, imem và dmem (Tệp ảnh sẵn có: docs/images/arch_harvard_top.png)]

Hình 2.1. Sơ đồ kiến trúc tổng thể hệ thống vi xử lý ARM 32-bit theo mô hình Harvard

Tại ranh giới giao tiếp ngoài của module `top`, thiết kế nhận hai tín hiệu đầu vào là `clk` và `reset`, đồng thời đưa ra ba tín hiệu quan sát phục vụ quá trình kiểm chứng từ testbench là `writedata[31:0]` (dữ liệu ghi ra RAM), `dataadr[31:0]` (địa chỉ tính từ `aluresult` của ALU) và `memwrite` (cờ cho phép ghi RAM). Trong nội bộ `top.sv`, tín hiệu `pc` từ lõi `arm_core` đi vào cổng `a` của `imem_inst` để nhận về mã lệnh `instr`; đồng thời `aluresult` (`dataadr`), `writedata` và `memwrite` cấp cho cổng `a`, `wd`, `we` của `dmem_inst` và đọc ngược lại `readdata` từ cổng `rd` của RAM. Tổng số chân giao tiếp vật lý ở mức đỉnh là 67 chân (2 ngõ vào và 65 ngõ ra).

### 2.1.2. Phân tách Khối điều khiển và Đường truyền dữ liệu

Module `arm.sv` đóng vai trò kết nối trực tiếp hai phân hệ trung tâm của nhân xử lý: Khối điều khiển (`controller c`) và Đường truyền dữ liệu (`datapath dp`). Cách chia tách này thực hiện theo mô hình kinh điển của kỹ thuật thiết kế bộ xử lý [3]:
- `controller` chỉ nhận 20 bit cao của lệnh (`instr[31:12]`) và 4 bit cờ trạng thái `aluflags[3:0]` từ `datapath`, để xuất ra 8 đường điều khiển gồm `regsrc[1:0]`, `regwrite`, `immsrc[1:0]`, `alusrc`, `alucontrol[1:0]`, `memwrite`, `memtoreg`, và `pcsrc`.
- `datapath` nhận toàn bộ câu lệnh `instr[31:0]` (bao gồm cả các trường thanh ghi nguồn/đích và trường dịch bit `instr[11:5]`), dữ liệu đọc `readdata[31:0]` từ RAM cùng các tín hiệu điều khiển từ `controller` để vận hành toàn bộ quá trình tính toán và lưu trữ.

## 2.2. Thiết kế Khối điều khiển (`controller.sv`)

### 2.2.1. Khối giải mã lệnh (`decode`, `maindec`, `aludec`, `pclogic`)

Khối `decode.sv` được xây dựng hoàn toàn bằng mạch logic tổ hợp gồm ba tiểu khối nối với nhau. Cấu trúc trực quan của toàn bộ khối điều khiển `controller:c` gồm `decode` và `condlogic` được minh họa tại Hình 2.2.

[CHÈN HÌNH 2.2: Sơ đồ RTL Viewer chi tiết khối controller:c thể hiện cấu trúc bên trong của decode (maindec, aludec, pclogic) và condlogic (flagreg1, flagreg0, condcheck và các cổng AND gating)]

Hình 2.2. Sơ đồ chi tiết Khối điều khiển `controller:c` trên RTL Viewer

**1. Bộ giải mã chính (`maindec.sv`):**
Tiếp nhận 2 bit `op = instr[27:26]`, bit `funct5 = instr[25]` (bit `I` phân biệt toán hạng tức thời và thanh ghi) và bit `funct0 = instr[20]` (bit `S` đối với Data-processing hoặc bit `L` phân biệt `LDR`/`STR`). Khối sử dụng cấu trúc `case (op)` kết hợp `always_comb` để gán tường minh 10 bit tín hiệu `{branch, memtoreg, memw, alusrc, immsrc[1:0], regw, regsrc[1:0], aluop}`, bảo đảm không tồn tại giá trị bất định `X` trong tổng hợp mạch. Bảng chân trị giải mã chính được trình bày trong Bảng 2.2.

Bảng 2.2. Bảng chân trị giải mã chính trong module `maindec.sv`

| Loại lệnh | `op` | `funct5` | `funct0` | `branch` | `memtoreg` | `memw` | `alusrc` | `immsrc` | `regw` | `regsrc` | `aluop` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Data-processing (Thanh ghi) | `00` | `0` | `X` | `0` | `0` | `0` | `0` | `00` | `1` | `00` | `1` |
| Data-processing (Tức thời) | `00` | `1` | `X` | `0` | `0` | `0` | `1` | `00` | `1` | `00` | `1` |
| Truy xuất bộ nhớ `LDR` | `01` | `X` | `1` | `0` | `1` | `0` | `1` | `01` | `1` | `00` | `0` |
| Truy xuất bộ nhớ `STR` | `01` | `X` | `0` | `0` | `0` | `1` | `1` | `01` | `0` | `10` | `0` |
| Rẽ nhánh `B` | `10` | `X` | `X` | `1` | `0` | `0` | `1` | `10` | `0` | `01` | `0` |
| Nhánh mặc định (`default`) | `11` | `X` | `X` | `0` | `0` | `0` | `0` | `00` | `0` | `00` | `0` |

Điểm đáng lưu ý trong `maindec.sv` là thiết lập tường minh các bit `regsrc`: với lệnh `STR`, `regsrc = 2'b10` để đổi nguồn đọc cổng 2 (`ra2`) sang thanh ghi đích `Rd` (`instr[15:12]`) nhằm xuất dữ liệu cần lưu ra `writedata`; với lệnh `B`, `regsrc = 2'b01` để đổi nguồn đọc cổng 1 (`ra1`) sang `4'b1111` ($R15 = PC + 8$) nhằm phục vụ phép cộng địa chỉ rẽ nhánh.

**2. Bộ giải mã ALU (`aludec.sv`):**
Hoạt động dựa trên tín hiệu `aluop`, mã thao tác 4-bit `funct4_1 = instr[24:21]` và bit cờ `funct0 = instr[20]` (`S`). Khi `aluop = 0` (nhóm `LDR`, `STR`, `B`), bộ giải mã luôn ép `alucontrol = 2'b00` (phép cộng tính địa chỉ), không cập nhật cờ (`flagw = 2'b00`) và `nowrite = 1'b0`. Khi `aluop = 1`, bảng giải mã thực hiện như Bảng 2.3.

Bảng 2.3. Bảng chân trị giải mã phép toán ALU và cập nhật cờ trong module `aludec.sv`

| Trường hợp | `aluop` | `funct4_1` (`cmd`) | `funct0` (`S`) | `alucontrol` | `flagw[1:0]` | `nowrite` | Ý nghĩa thực hiện |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Lệnh ngoài DP (`LDR`, `STR`, `B`) | `0` | `XXXX` | `X` | `00` | `00` | `0` | Cộng địa chỉ cơ sở + độ lệch |
| `ADD` / `ADDS` | `1` | `0100` | `S` | `00` | `{S, S}` | `0` | Cộng $A + B$; nếu $S=1$ cập nhật đủ $NZCV$ |
| `SUB` / `SUBS` | `1` | `0010` | `S` | `01` | `{S, S}` | `0` | Trừ $A - B$; nếu $S=1$ cập nhật đủ $NZCV$ |
| `AND` / `ANDS` | `1` | `0000` | `S` | `10` | `{S, 0}` | `0` | Phép AND; nếu $S=1$ chỉ cập nhật $NZ$ |
| `ORR` / `ORRS` | `1` | `1100` | `S` | `11` | `{S, 0}` | `0` | Phép ORR; nếu $S=1$ chỉ cập nhật $NZ$ |
| `CMP` (mở rộng RTL) | `1` | `1010` | `X` | `01` | `11` | `1` | Trừ $A - B$, luôn cập nhật $NZCV$, cấm ghi `Rd` |
| Mặc định (`default`) | `1` | Khác | `X` | `00` | `00` | `0` | An toàn mặc định, không cập nhật cờ |

Tại mức module `decode.sv`, tín hiệu `nowrite` từ `aludec` được đưa qua cổng đảo để khống chế tín hiệu ghi thanh ghi thô từ `maindec`:
$$\text{regw} = \text{regw\_main} \ \& \ (\sim \text{nowrite})$$
Cơ chế này đảm bảo lệnh so sánh `CMP` chỉ cập nhật thanh ghi cờ trạng thái mà không ghi đè vào tập thanh ghi đích (cũng như không làm kích hoạt sai `pcs` nếu `Rd == 15`).

**3. Logic bộ đếm chương trình (`pclogic.sv`):**
Tiếp nhận tín hiệu `rd = instr[15:12]`, `branch` và `regw` (đã qua chặn `nowrite`) để xác định liệu lệnh có làm thay đổi con trỏ `PC` khác với bước tăng tuần tự hay không:
$$\text{pcs} = ((rd == \text{4'b1111}) \ \& \ \text{regw}) \ | \ \text{branch}$$
Nhờ biểu thức này, vi xử lý nhận biết đồng thời cả lệnh rẽ nhánh `B` lẫn bất kỳ lệnh xử lý dữ liệu hoặc `LDR` nào có thanh ghi đích là `R15` (`PC`).

### 2.2.2. Thanh ghi cờ và khối kiểm tra 14 điều kiện (`condlogic`, `condcheck`)

Khối `condlogic.sv` lưu trữ giá trị cờ trạng thái từ các lệnh trước bằng hai thanh ghi D-Flip-Flop có chân cho phép `en` và xóa bất đồng bộ `reset` (`flopenr #(2)`):
- Thanh ghi `flagreg1` lưu hai bit cao `flags[3:2]` tương ứng với cờ `N` (Negative) và `Z` (Zero), được cho phép ghi qua tín hiệu `flagwrite[1]`.
- Thanh ghi `flagreg0` lưu hai bit thấp `flags[1:0]` tương ứng với cờ `C` (Carry) và `V` (oVerflow), được cho phép ghi qua tín hiệu `flagwrite[0]`.

Tách riêng hai thanh ghi 2-bit giúp các lệnh logic (`ANDS`, `ORRS`) chỉ cập nhật cặp cờ `N, Z` (`flagw = {S, 1'b0}`) mà vẫn bảo toàn giá trị `C, V` từ các phép toán số học trước đó [3].

Song song với thanh ghi cờ, bộ kiểm tra điều kiện tổ hợp `condcheck.sv` đối chiếu trường 4-bit `cond = instr[31:28]` với bốn bit cờ hiện tại `{neg, zero, carry, overflow}` để sinh tín hiệu `condex` theo đầy đủ 14 mã điều kiện ARMv4 cùng mã thực thi mặc định `AL` (`4'b1110`), được tổng hợp trong Bảng 2.4 [2], [3]. Mã `4'b1111` (dự phòng/không xác định) được gán mặc định `condex = 1'b0` để không tạo lệnh thực thi ngoài ý muốn.

Bảng 2.4. Bảng mã 14 điều kiện thực thi chuẩn ARM và nhánh mặc định trong module `condcheck.sv`

| Mã `cond` `[31:28]` | Ký hiệu | Ý nghĩa kiểm tra theo chuẩn ARMv4 | Biểu thức Boolean trong `condcheck.sv` |
| :---: | :---: | :--- | :--- |
| `0000` | `EQ` | Bằng nhau (*Equal*) | `condex = zero` |
| `0001` | `NE` | Không bằng nhau (*Not Equal*) | `condex = ~zero` |
| `0010` | `CS` / `HS` | Có cờ nhớ / Lớn hơn hoặc bằng không dấu | `condex = carry` |
| `0011` | `CC` / `LO` | Không có cờ nhớ / Nhỏ hơn không dấu | `condex = ~carry` |
| `0100` | `MI` | Số âm (*Minus / Negative*) | `condex = neg` |
| `0101` | `PL` | Số không âm (*Plus / Positive or Zero*) | `condex = ~neg` |
| `0110` | `VS` | Có tràn số có dấu (*Overflow Set*) | `condex = overflow` |
| `0111` | `VC` | Không tràn số có dấu (*Overflow Clear*) | `condex = ~overflow` |
| `1000` | `HI` | Lớn hơn không dấu (*Unsigned Higher*) | `condex = carry & ~zero` |
| `1001` | `LS` | Nhỏ hơn hoặc bằng không dấu (*Unsigned Lower or Same*) | `condex = ~carry \| zero` |
| `1010` | `GE` | Lớn hơn hoặc bằng có dấu (*Signed Greater or Equal*) | `condex = (neg == overflow)` |
| `1011` | `LT` | Nhỏ hơn có dấu (*Signed Less Than*) | `condex = ~(neg == overflow)` |
| `1100` | `GT` | Lớn hơn có dấu (*Signed Greater Than*) | `condex = ~zero & (neg == overflow)` |
| `1101` | `LE` | Nhỏ hơn hoặc bằng có dấu (*Signed Less or Equal*) | `condex = zero \| ~(neg == overflow)` |
| `1110` | `AL` | Luôn luôn thực thi (*Always*) | `condex = 1'b1` |
| `1111` | `default` | Dự phòng / Không thực thi | `condex = 1'b0` |

### 2.2.3. Cơ chế khóa an toàn tín hiệu điều khiển (Signal Gating)

Tại ngõ ra của `condlogic.sv`, tín hiệu `condex` được nối vào bốn phép toán cổng AND nhằm khóa toàn bộ các tác động ghi trạng thái kiến trúc khi điều kiện thực thi không thỏa mãn (`condex = 0`):
- $\text{flagwrite} = \text{flagw} \ \& \ \{2\{\text{condex}\}\}$: Ngăn việc ghi đè thanh ghi cờ khi lệnh không được thực thi.
- $\text{pcsrc} = \text{pcs} \ \& \ \text{condex}$: Ngăn bộ đếm chương trình nhảy sang địa chỉ rẽ nhánh (ví dụ lệnh `BEQ` khi cờ $Z = 0$ sẽ cho `pcsrc = 0`, tiếp tục thực thi tuần tự ở `PC + 4`).
- $\text{regwrite} = \text{regw} \ \& \ \text{condex}$: Ngăn việc ghi sai kết quả vào tệp thanh ghi `regfile`.
- $\text{memwrite} = \text{memw} \ \& \ \text{condex}$: Ngăn việc ghi sai dữ liệu vào bộ nhớ `dmem`.

Nhờ cơ chế này, bất kỳ lệnh nào có mã điều kiện sai sẽ tự động bị triệt tiêu thành lệnh rỗng `NOP` một cách an toàn tuyệt đối.

## 2.3. Thiết kế Đường truyền dữ liệu (`datapath.sv`)

### 2.3.1. Bộ đếm chương trình và logic cập nhật PC (`flopr`, `adder`, `mux2`)

Thanh ghi bộ đếm chương trình `pcreg` là một thể hiện của module `flopr #(32)`, chốt giá trị địa chỉ lệnh 32-bit ở mỗi sườn dương xung nhịp `clk` và xóa về `32'd0` ngay khi `reset = 1` (tích cực mức cao, bất đồng bộ). Để cập nhật `pcnext`, hai bộ cộng `adder #(32)` được mắc nối tiếp:
- Bộ cộng `pcadd4` thực hiện `pcplus4 = pc + 32'd4`, cung cấp địa chỉ của lệnh tuần tự kế tiếp.
- Bộ cộng `pcadd8` thực hiện `pcplus8 = pcplus4 + 32'd4 = pc + 32'd8`, đưa trực tiếp vào ngõ vào `r15` của tệp thanh ghi `regfile` nhằm đáp ứng quy ước `PC + 8` của kiến trúc ARM [2], [3].

Bộ dồn kênh `pcmux` (`mux2 #(32)`) lựa chọn giữa `pcplus4` (khi `pcsrc = 0`) và đường kết quả `result` xuất ra từ `resmux` (khi `pcsrc = 1`, áp dụng cho lệnh rẽ nhánh `B` hoặc lệnh ghi vào thanh ghi `R15`).

### 2.3.2. Tệp thanh ghi đa dụng `regfile.sv` và xử lý thanh ghi R15

Module `regfile.sv` hiện thực tệp thanh ghi với cấu trúc 2 cổng đọc tổ hợp và 1 cổng ghi đồng bộ:
- **Lưu trữ vật lý:** Khai báo mảng `logic [31:0] rf [14:0];` gồm 15 thanh ghi 32-bit đại diện cho $R0 \div R14$ (tương ứng 480 bit nhớ). Khi `reset = 1`, vòng lặp `for (int i = 0; i < 15; i++)` xóa đồng loạt 15 thanh ghi về `32'd0`.
- **Cổng ghi đồng bộ:** Tại sườn dương của `clk` (khi không reset), nếu `we3 = 1` (`regwrite = 1`) và địa chỉ ghi `wa3 != 4'b1111`, dữ liệu 32-bit `wd3` được chốt vào `rf[wa3]`. Việc ghi trực tiếp vào thanh ghi 15 được chặn tại `regfile` vì đường cập nhật `PC` do `pcreg` và `pclogic` đảm nhiệm.
- **Hai cổng đọc tổ hợp:** Tín hiệu `ra1` đi qua `ra1mux` để chọn giữa `instr[19:16]` ($Rn$) và `4'b1111` ($R15$ khi `regsrc[0] = 1`); tín hiệu `ra2` đi qua `ra2mux` để chọn giữa `instr[3:0]` ($Rm$) và `instr[15:12]` ($Rd$ khi `regsrc[1] = 1` đối với lệnh `STR`). Khi đọc ở cổng nào có địa chỉ bằng `4'b1111`, biểu thức điều kiện `(ra1 == 4'b1111) ? r15 : rf[ra1]` (tương tự cho `ra2`) trả về tức thời giá trị `pcplus8` thay vì truy cập mảng `rf`.
- Ngõ ra `rd2` được nối trực tiếp ra cả đường `writedata` (phục vụ lệnh `STR` ghi nguyên giá trị thanh ghi ra RAM trước khi qua bộ dịch) lẫn đầu vào của khối Barrel Shifter.

### 2.3.3. Khối mở rộng hằng số tức thời `extend.sv`

Module `extend.sv` tiếp nhận 24 bit thấp của lệnh (`instr[23:0]`) và tín hiệu chọn 2-bit `immsrc[1:0]` từ `maindec`, thực hiện mở rộng theo ba quy tắc trong Bảng 2.5 [3].

Bảng 2.5. Chế độ mở rộng hằng số tức thời trong khối `extend.sv`

| `immsrc` | Nhóm lệnh áp dụng | Trường bit sử dụng | Biểu thức SystemVerilog mở rộng | Giải thích kỹ thuật |
| :---: | :--- | :--- | :--- | :--- |
| `2'b00` | Data-processing Immediate | `instr[7:0]` (8 bit) | `{24'b0, instr[7:0]}` | Mở rộng không dấu thành hằng số 32-bit |
| `2'b01` | Memory `LDR` / `STR` | `instr[11:0]` (12 bit) | `{20'b0, instr[11:0]}` | Mở rộng không dấu cho offset dương 12-bit (ví dụ `#84`, `#88`) |
| `2'b10` | Branch `B` | `instr[23:0]` (24 bit) | `{{6{instr[23]}}, instr[23:0], 2'b00}` | Mở rộng có dấu bit `instr[23]` và dịch trái 2 bit ($\times 4$) do lệnh căn chỉnh 4 byte |
| `2'b11` | Mặc định (`default`) | Không sử dụng | `32'bx` | Nhánh dự phòng |

### 2.3.4. Khối mở rộng Barrel Shifter 32-bit `shifter.sv`

Đây là khối mở rộng phần cứng trọng tâm của dự án, được chèn trực tiếp giữa cổng đọc `rd2` của `regfile` và cổng đầu vào `d0` của bộ dồn kênh toán hạng B `srcbmux`. Nhờ triển khai bằng mạch logic tổ hợp hoàn toàn (`always_comb`), mọi phép dịch từ 0 đến 31 bit đều hoàn thành tức thời trong cùng một chu kỳ lệnh mà không tiêu tốn chu kỳ phụ. Khối nhận dữ liệu 32-bit `a` (`rd2`), số bit cần dịch 5-bit `shamt = instr[11:7]` và mã kiểu dịch 2-bit `shtype = instr[6:5]`, thực hiện bốn chế độ dịch bit theo chuẩn ARMv4 như trình bày ở Bảng 2.6 và Hình 2.3.

Bảng 2.6. Phân bố bốn chế độ dịch bit trong khối Barrel Shifter (`shifter.sv`)

| Mã `shtype` `[6:5]` | Ký hiệu | Tên phép dịch bit | Biểu thức SystemVerilog trong `shifter.sv` | Xử lý biên & tính chất |
| :---: | :---: | :--- | :--- | :--- |
| `2'b00` | `LSL` | Dịch trái logic (*Logical Shift Left*) | `a << shamt` | Chèn bit `0` vào các vị trí thấp bên phải |
| `2'b01` | `LSR` | Dịch phải logic (*Logical Shift Right*) | `a >> shamt` | Chèn bit `0` vào các vị trí cao bên trái |
| `2'b10` | `ASR` | Dịch phải số học (*Arithmetic Shift Right*) | `$signed(a) >>> shamt` | Ép kiểu có dấu để nhân bản bit dấu `a[31]` vào bên trái |
| `2'b11` | `ROR` | Xoay vòng phải (*Rotate Right*) | `(shamt == 5'd0) ? a : ((a >> shamt) \| (a << (32 - shamt)))` | Xử lý trường hợp biên `shamt == 0` giữ nguyên `a`; ghép bit xoay qua phép OR 32-bit |
| Khác | `default` | Nhánh an toàn | `a` | Tránh sinh chốt Latch khi tổng hợp |

[CHÈN HÌNH 2.3: Sơ đồ RTL Viewer chi tiết bên trong module shifter:sh minh họa bộ cộng tính 32 - shamt, mạng dịch bit, cột 32 cổng OR ghép vòng cho chế độ ROR và cột 32 bộ MUX đầu ra điều khiển bởi shtype]

Hình 2.3. Sơ đồ RTL Viewer chi tiết cấu trúc phần cứng của khối Barrel Shifter (`shifter:sh`)

Một điểm thiết kế chuẩn xác trong `src/shifter.sv` so với viết công thức rút gọn là có điều kiện bảo vệ `(shamt == 5'd0) ? a : ...` ở nhánh `ROR`. Trong SystemVerilog, khi `shamt = 5'd0`, biểu thức dịch `a << 32` trên toán hạng 32-bit có thể dẫn tới triệt tiêu sai hoặc cảnh báo độ rộng phép dịch; việc tách trường hợp `shamt == 5'd0` đảm bảo xoay 0 bit luôn trả về chính xác toán hạng gốc `a`.

### 2.3.5. Đơn vị số học và logic `alu.sv` và logic tạo cờ NZCV

Toán hạng A của `alu_inst` nhận từ `rd1`, còn toán hạng B (`srcb`) được chọn qua bộ `srcbmux` giữa `shifted_rd2` (`alusrc = 0`) và `extimm` (`alusrc = 1`). Bên trong `alu.sv` (Hình 2.4), phép cộng và phép trừ được hợp nhất trên cùng một **bộ cộng 33-bit** nhằm tối ưu tài nguyên và bắt chính xác bit nhớ ra `Carry-out`:
- Tín hiệu điều khiển `condinvb` đảo toàn bộ 32 bit của `b` khi thực hiện phép trừ (`alucontrol[0] == 1`).
- Bộ cộng thực hiện:
  $$\text{sum} = \{1\text{'b0}, a\} + \{1\text{'b0}, \text{condinvb}\} + \{32\text{'b0}, \text{alucontrol}[0]\}$$
  Trong đó bit thứ 32 (`sum[32]`) là bit nhớ tràn ra từ bit dấu cao nhất.
- Bộ chọn ngõ ra gán `result = sum[31:0]` cho `ADD` (`2'b00`) và `SUB` (`2'b01`), `a & b` cho `AND` (`2'b10`) và `a | b` cho `ORR` (`2'b11`).

Bốn bit cờ `flags = {neg, zero, carry, overflow}` được tính song song:
- **`neg` (`flags[3]`):** `result[31]` — bit dấu của kết quả ở dạng bù 2.
- **`zero` (`flags[2]`):** `(result == 32'b0)` — tương đương bộ so sánh bằng 0 (cổng NOR 32 ngõ vào).
- **`carry` (`flags[1]`):** `~alucontrol[1] & sum[32]` — chỉ xác định cho hai phép toán số học (`alucontrol[1] == 0`); khi trừ ($A - B = A + \overline{B} + 1$), `sum[32] = 1` biểu thị $A \ge B$ không dấu (không có mượn — *Not-Borrow*) [2], [3].
- **`overflow` (`flags[0]`):** `~alucontrol[1] & ~(a[31] ^ b[31] ^ alucontrol[0]) & (a[31] ^ sum[31])` — phát hiện tràn số có dấu khi cộng hai số cùng dấu cho kết quả trái dấu, hoặc trừ hai số trái dấu cho kết quả sai dấu so với số bị trừ $a$.

[CHÈN HÌNH 2.4: Sơ đồ RTL Viewer chi tiết bên trong khối alu:alu_inst thể hiện bộ MUX đảo b (condinvb), bộ cộng Add0/Add1, bộ chọn kết quả và mạch cổng logic sinh 4 cờ N, Z, C, V]

Hình 2.4. Sơ đồ RTL Viewer chi tiết khối Số học và Logic (`alu:alu_inst`)

## 2.4. Thiết kế hệ thống bộ nhớ và các phần tử nhớ (`imem`, `dmem`, `flopenr`)

Hai khối bộ nhớ `imem.sv` và `dmem.sv` được mô tả ở mức hành vi SystemVerilog (*Behavioral HDL*) thay vì gọi IP Core chuyên dụng để giữ tính độc lập nền tảng và thuận tiện mô phỏng trực tiếp trên ModelSim. Chi tiết giao tiếp cổng được tổng hợp ở Bảng 2.7.

Bảng 2.7. Thông số thiết kế và giao tiếp cổng của hai khối bộ nhớ `imem.sv` và `dmem.sv`

| Đặc tính kỹ thuật | Bộ nhớ lệnh `imem.sv` (ROM) | Bộ nhớ dữ liệu `dmem.sv` (RAM) |
| :--- | :--- | :--- |
| Kiểu tổ chức mảng | `logic [31:0] RAM [63:0];` | `logic [31:0] RAM [63:0];` |
| Dung lượng lưu trữ | 64 từ $\times$ 32-bit = 256 byte | 64 từ $\times$ 32-bit = 256 byte |
| Khởi tạo ban đầu (`initial`) | Xóa 0 toàn mảng, gán sẵn 21 lệnh từ `RAM[0]` đến `RAM[20]`, sau đó gọi `$readmemh("memfile.dat", RAM);` | Dùng vòng lặp `for` xóa toàn bộ 64 ô nhớ về `32'd0` để tránh lan truyền giá trị `X` |
| Phương thức đọc | Đọc tổ hợp: `assign rd = RAM[a[7:2]];` | Đọc tổ hợp: `assign rd = RAM[a[7:2]];` |
| Phương thức ghi | Không có cổng ghi | Ghi đồng bộ theo sườn dương: `always @(posedge clk) if (we) RAM[a[7:2]] <= wd;` |
| Ánh xạ địa chỉ | Dùng 6 bit `a[7:2]` (bỏ 2 bit `a[1:0]` căn chỉnh 4 byte) | Dùng 6 bit `a[7:2]` (bỏ 2 bit `a[1:0]` căn chỉnh 4 byte) |

Việc nạp sẵn 21 mã lệnh bằng tay trong khối `initial` trước dòng `$readmemh("memfile.dat", RAM)` trong `imem.sv` đóng vai trò cơ chế dự phòng hữu ích: ngay cả khi công cụ tổng hợp hoặc mô phỏng chạy ở thư mục không tìm thấy tệp `memfile.dat`, bộ nhớ lệnh vẫn chứa chương trình kiểm thử đúng. Bên cạnh đó, `dmem.sv` sử dụng khối `always @(posedge clk)` thay vì `always_ff` nhằm tương thích với quy tắc ngôn ngữ SystemVerilog cho phép kết hợp khối `initial` khởi tạo mảng nhớ trên cùng biến `RAM` trong mô phỏng.

Các phần tử nhớ cơ sở khác gồm `flopr.sv` (Flip-Flop D có reset bất đồng bộ mức cao xóa về `'0`) dùng cho `pcreg`, và `flopenr.sv` (bổ sung tín hiệu cho phép `en`) dùng cho hai thanh ghi cờ `flagreg1` và `flagreg0`.

## 2.5. Phân tích luồng thực thi từng nhóm lệnh và mô hình đường trễ tới hạn

Dựa trên cấu trúc kết nối của `datapath.sv` và `controller.sv`, luồng dữ liệu cho bốn kịch bản lệnh trong một chu kỳ xung nhịp diễn ra như sau:
1. **Nhóm lệnh xử lý dữ liệu (`ADD`, `SUB`, `AND`, `ORR`, `CMP`):** `ra1` đọc `Rn` qua `rd1` vào ngõ A của ALU. Nếu `I=0` (`alusrc=0`), `ra2` đọc `Rm` qua `rd2`, đi qua `shifter` dịch theo `instr[11:5]` rồi vào ngõ B của ALU; nếu `I=1` (`alusrc=1`), `extend` mở rộng 8-bit `instr[7:0]` vào ngõ B. Ngõ ra `aluresult` đi qua `resmux` (`memtoreg=0`) quay về `wd3` của `regfile` để ghi vào `Rd` khi `regwrite=1` (trừ lệnh `CMP` có `nowrite=1` làm `regwrite=0`).
2. **Lệnh lưu bộ nhớ (`STR`):** `ra1` đọc thanh ghi cơ sở `Rn` vào ngõ A của ALU; `extend` mở rộng 12-bit offset dương (`immsrc=01`) vào ngõ B (`alusrc=1`); ALU cộng để xuất địa chỉ đích ra `dataadr`. Đồng thời, `regsrc[1]=1` điều khiển `ra2mux` chuyển nguồn đọc cổng 2 sang `instr[15:12]` (`Rd`), đưa dữ liệu cần lưu ra `rd2` $\rightarrow$ `writedata`. Tại sườn dương clock khi `memwrite=1`, `dmem` chốt `writedata` vào `RAM[dataadr[7:2]]`.
3. **Lệnh nạp bộ nhớ (`LDR`):** Quá trình tính địa chỉ tại ALU giống hệt `STR`. Giá trị `dataadr` trỏ vào `dmem` để đọc tổ hợp dữ liệu ra `readdata`. Tín hiệu `memtoreg=1` chọn `readdata` qua `resmux` đưa về `wd3` để chốt vào `Rd` khi `regwrite=1`.
4. **Lệnh rẽ nhánh (`B` kèm điều kiện `Cond`):** `regsrc[0]=1` chọn `4'b1111` tại `ra1mux` giúp `rd1` nhận `pcplus8` (`PC + 8`); `extend` mở rộng có dấu `instr[23:0]` dịch trái 2 bit (`immsrc=10`) vào ngõ B (`alusrc=1`). ALU tính `result = (PC + 8) + (SignExtImm24 << 2)`. Nếu điều kiện `condcheck` đúng (`condex=1`), tín hiệu `pcsrc = branch & condex = 1` điều khiển `pcmux` nạp địa chỉ mới vào `pcreg`.

Từ năm giai đoạn lan truyền nối tiếp nhau trên mạch, có thể xác lập mô hình lý thuyết cho **đường trễ tới hạn (*Critical Path*)** của bộ xử lý đơn chu kỳ nằm ở lệnh nạp bộ nhớ **`LDR`** (tính cả trường hợp tổng quát xét từ đầu chu kỳ qua `imem`, đọc `regfile`, tính địa chỉ qua `alu`, đọc `dmem`, đi qua `resmux` và đáp ứng `t_setup` trước cạnh lên xung nhịp tại `regfile`):
$$T_{c,\text{LDR}} = t_{\text{clk-to-q, PC}} + t_{\text{imem}} + t_{\text{mux, ra1}} + t_{\text{RF read}} + t_{\text{ALU}} + t_{\text{dmem read}} + t_{\text{mux, res}} + t_{\text{setup, RF}}$$
Cần phân biệt rằng trong lệnh `LDR` theo thiết kế `maindec.sv`, ngõ B của ALU dùng `extimm` từ khối `extend` (`alusrc = 1`) chứ không đi nối tiếp qua khối `shifter` (khối `shifter` chỉ nằm trên đường dữ liệu của lệnh xử lý dữ liệu dùng thanh ghi với `alusrc = 0`, khi đó không đi qua `dmem`). Trong Chương 4, báo cáo sẽ trình bày số liệu phân tích thời gian thực tế đo được bởi công cụ Timing Analyzer của Intel Quartus Prime để kiểm chứng và đối chiếu với ước lượng lý thuyết này.
---

# Chương 3. Xây dựng kịch bản kiểm thử và mô phỏng trên ModelSim

## 3.1. Chương trình kiểm thử hợp ngữ 21 lệnh (`memfile.dat`, `generate_memfile.py`)

Để kiểm chứng khả năng vận hành liên hoàn của bộ xử lý trên toàn bộ các nhóm lệnh đã thiết kế, dự án sử dụng chương trình hợp ngữ gồm **21 lệnh ARM 32-bit** được mã hóa thành mã máy hệ thập lục phân trong tệp `sim/memfile.dat` (và được nhúng dự phòng trực tiếp trong `src/imem.sv`) thông qua kịch bản biên dịch `sim/generate_memfile.py`. Chương trình này được xây dựng phát triển từ bài kiểm thử mẫu của giáo trình Harris & Harris [3] có bổ sung thêm các lệnh dịch bit qua khối Barrel Shifter (`LSL` và `LSR`). Danh sách chi tiết toàn bộ 21 lệnh thật trong mã nguồn được thống kê ở Bảng 3.1.

Bảng 3.1. Chương trình hợp ngữ kiểm thử 21 lệnh trong `src/imem.sv` và `sim/memfile.dat`

| Địa chỉ PC | Mã máy (Hex) | Lệnh hợp ngữ ARM | Giá trị / Trạng thái kỳ vọng sau thực thi | Mục đích kiểm thử |
| :---: | :---: | :--- | :--- | :--- |
| `0x00` | `e0400000` | `SUB R0, R0, R0` | `R0 = 0` | Khởi tạo thanh ghi gốc `R0 = 0` |
| `0x04` | `e2802005` | `ADD R2, R0, #5` | `R2 = 5` | Cộng hằng số tức thời 8-bit (`ALUSrc = 1`) |
| `0x08` | `e280300c` | `ADD R3, R0, #12` | `R3 = 12` (`0x0c`) | Cộng hằng số tức thời (`R3 = 12`) |
| `0x0C` | `e2437009` | `SUB R7, R3, #9` | `R7 = 12 - 9 = 3` | Trừ hằng số tức thời (`SUB` Immediate) |
| `0x10` | `e1874002` | `ORR R4, R7, R2` | `R4 = 3 \| 5 = 7` | Phép toán logic `ORR` giữa hai thanh ghi |
| `0x14` | `e0035004` | `AND R5, R3, R4` | `R5 = 12 & 7 = 4` | Phép toán logic `AND` giữa hai thanh ghi |
| `0x18` | `e0855004` | `ADD R5, R5, R4` | `R5 = 4 + 7 = 11` (`0x0b`) | Cộng hai thanh ghi (`ADD` Register) |
| `0x1C` | `e0806102` | `ADD R6, R0, R2, LSL #2` | `R6 = 0 + (5 << 2) = 20` (`0x14`) | Kiểm tra Barrel Shifter chế độ `LSL` (`shamt=2, shtype=00`) |
| `0x20` | `e08060a3` | `ADD R6, R0, R3, LSR #1` | `R6 = 0 + (12 >> 1) = 6` (`0x06`) | Kiểm tra Barrel Shifter chế độ `LSR` (`shamt=1, shtype=01`) |
| `0x24` | `e0558002` | `SUBS R8, R5, R2` | `R8 = 11 - 5 = 6`; cờ `{N,Z,C,V} = 4'b0010` | Cập nhật cờ với `S=1`; kết quả khác 0 nên `Z = 0` |
| `0x28` | `0a000006` | `BEQ end_fail` (`0x48`) | `condex = 0`, `pcsrc = 0` (không nhảy) | Kiểm tra `BEQ` **không** được nhảy khi `Z = 0` |
| `0x2C` | `e2588006` | `SUBS R8, R8, #6` | `R8 = 6 - 6 = 0`; cờ `{N,Z,C,V} = 4'b0110` | Cập nhật cờ `Z = 1` khi kết quả phép trừ bằng 0 |
| `0x30` | `0a000000` | `BEQ pass_lbl` (`0x38`) | `condex = 1`, `pcsrc = 1`, nhảy tới `0x38` | Kiểm tra `BEQ` nhảy đúng khi `Z = 1` |
| `0x34` | `ea000003` | `B end_fail` (`0x48`) | Bị bỏ qua nhờ lệnh `BEQ` ở `0x30` | Nhánh bẫy phát hiện lỗi nếu `BEQ` không nhảy |
| `0x38` | `e5804054` | `STR R4, [R0, #84]` | `DMEM[84] = R4 = 7` (`memwrite = 1`) | Lưu dữ liệu từ thanh ghi ra RAM địa chỉ `84` (`0x54`) |
| `0x3C` | `e5909054` | `LDR R9, [R0, #84]` | `R9 = DMEM[84] = 7` | Đọc ngược dữ liệu từ RAM địa chỉ `84` vào `R9` |
| `0x40` | `e5809058` | `STR R9, [R0, #88]` | `DMEM[88] = R9 = 7` (`memwrite = 1`) | Lưu kết quả đọc được sang RAM địa chỉ `88` (`0x58`) |
| `0x44` | `eafffffe` | `B 0x44` | Vòng lặp tự nhảy tại `0x44` | Điểm dừng chương trình khi chạy đúng |
| `0x48` | `e2801063` | `ADD R1, R0, #99` | `R1 = 99` (chỉ chạy nếu rẽ nhánh sai) | Nhánh báo lỗi (`end_fail`) |
| `0x4C` | `e5801054` | `STR R1, [R0, #84]` | `DMEM[84] = 99` | Ghi mã lỗi `99` báo FAIL cho testbench |
| `0x50` | `eafffffe` | `B 0x50` | Vòng lặp tự nhảy tại `0x50` | Điểm dừng nhánh lỗi |

## 3.2. Thiết kế Self-checking Testbench (`testbench.sv`) và kịch bản `run_sim.do`

Module kiểm thử `sim/testbench.sv` áp dụng phương pháp **Self-checking Testbench** với thang đo thời gian `` `timescale 1ns / 1ps ``, bao bọc thực thể `top dut` và thực hiện giám sát tự động theo từng chu kỳ:
- **Tạo xung nhịp (`clk`) và đặt lại (`reset`):** Khối `always` tạo xung nhịp chu kỳ $10\text{ ns}$ (mức cao $5\text{ ns}$, mức thấp $5\text{ ns}$, tương đương $100\text{ MHz}$ trong mô phỏng chức năng lý tưởng không xét trễ vật lý). Khối `initial` giữ `reset = 1'b1` trong khoảng thời gian `#22` ($0 \div 22\text{ ns}$, phủ qua hai sườn dương đầu tiên tại $0\text{ ns}$ và $20\text{ ns}$), sau đó hạ `reset = 1'b0`.
- **Chiến lược lấy mẫu an toàn tại cạnh xuống (`always @(negedge clk)`):** Ngay sau khi `reset` xuống mức 0, bộ đếm `cycle_count` tăng thêm 1 tại mỗi sườn xuống của `clk`. Việc lấy mẫu kiểm tra tại cạnh xuống đảm bảo toàn bộ tín hiệu tổ hợp và dữ liệu thanh ghi vừa được cập nhật tại sườn dương trước đó đã hoàn toàn ổn định.
- **Cơ chế tự động phán đoán PASS / FAIL / TIMEOUT:**
  - Khi `memwrite` tích cực mức 1, testbench in nhật ký `[Cycle <N>] Ghi vao Bo Nho DMEM: Dia chi = ..., Du lieu = ...`.
  - Nếu `dataadr === 32'd88 && writedata === 32'd7`: Chương trình đã tính đúng giá trị `7`, ghi được vào `DMEM[84]`, đọc lại chính xác qua `LDR` và ghi tiếp sang `DMEM[88]`. Testbench gán `test_passed = 1`, in thông báo `ALL TESTS PASSED!` và gọi `$stop` để kết thúc mô phỏng.
  - Nếu `dataadr === 32'd84 && writedata === 32'd99`: Khẳng định vi xử lý đã lọt vào nhánh lỗi `end_fail`, in `SIMULATION FAILED!` và dừng mô phỏng.
  - Nếu `cycle_count > 100 && !test_passed`: Tự động ngắt và cảnh báo `TIMEOUT` để tránh treo mô phỏng.

Để tự động hóa toàn bộ quy trình biên dịch và hiển thị dạng sóng trên ModelSim, tệp `sim/run_sim.do` thực hiện tuần tự các lệnh: thoát phiên mô phỏng cũ nếu đang mở (`catch {quit -sim}`), chuyển thư mục làm việc về `D:/arm_single_cycle/sim`, khởi tạo thư viện `work`, biên dịch toàn bộ 20 tệp RTL trong `../src/` cùng `testbench.sv` bằng `vlog -sv`, nạp đối tượng mô phỏng với tùy chọn giữ nguyên khả năng quan sát toàn bộ tín hiệu nội bộ (`vsim -voptargs="+acc" work.testbench`), phân nhóm và gán hệ cơ số hiển thị rõ ràng (*System Signals*, *Instruction Fetch & PC*, *Control Signals*, *Datapath & Shifter*, *Memory Interface*) rồi chạy `run -all`.

## 3.3. Phân tích dạng sóng và kết quả mô phỏng từng giai đoạn

Hình 3.1 trình bày dạng sóng toàn cảnh của hệ thống từ $0\text{ ns}$ đến $175\text{ ns}$ thu được khi chạy `run_sim.do` trên ModelSim - Intel FPGA Starter Edition 2020.1.

[CHÈN HÌNH 3.1: Ảnh chụp màn hình dạng sóng toàn cảnh trên ModelSim từ 0 đến 175 ns hiển thị đầy đủ xung clk, reset, PC, Instr, tín hiệu điều khiển, đường dữ liệu Shifter và giao tiếp bộ nhớ (Tệp ảnh sẵn có: docs/images/modelsim_wave_full.png)]

Hình 3.1. Dạng sóng mô phỏng toàn cảnh quá trình thực thi 16 chu kỳ trên ModelSim ($0 \div 175\text{ ns}$)

### 3.3.1. Giai đoạn đặt lại hệ thống và xử lý số học/logic (Chu kỳ 1–7)

Trong khoảng thời gian $0 \div 22\text{ ns}$, tín hiệu `reset = 1` giữ thanh ghi `pc = 32'h00000000`, đồng thời xóa toàn bộ 15 thanh ghi `R0–R14` và các thanh ghi cờ về `0`. Khi `reset` chuyển xuống mức `0` tại mốc $22\text{ ns}$, các sườn xuống kiểm tra lần lượt tương ứng từ chu kỳ 1 ($25\text{ ns}$) đến chu kỳ 7 ($85\text{ ns}$):
- Chu kỳ 1 ($25\text{ ns}$, `pc = 0x00`, `instr = e0400000`): `SUB R0, R0, R0` đặt `alucontrol = 2'b01`, `aluresult = 0`.
- Chu kỳ 2–4 ($35 \div 55\text{ ns}$): Lần lượt nạp hằng số `R2 = 5`, `R3 = 12` (qua lệnh `ADD`) và tính `R7 = 12 - 9 = 3` (qua lệnh `SUB`). Trên sóng thấy `dataadr` (`aluresult`) mang lần lượt các giá trị thập phân `5`, `12` và `3`.
- Chu kỳ 5–7 ($65 \div 85\text{ ns}$): Thực hiện các phép logic `ORR R4, R7, R2` (`alucontrol = 2'b11` cho `aluresult = 7`), `AND R5, R3, R4` (`alucontrol = 2'b10` cho `aluresult = 4`) và cộng thanh ghi `ADD R5, R5, R4` (`alucontrol = 2'b00` cho `aluresult = 11` hay `0x0b`).

### 3.3.2. Giai đoạn kiểm thử khối Barrel Shifter (Chu kỳ 8–9)

Dạng sóng phóng to tập trung vào giai đoạn kiểm thử khối Barrel Shifter được hiển thị trong Hình 3.2.

[CHÈN HÌNH 3.2: Ảnh chụp màn hình dạng sóng phóng to trên ModelSim từ 68.905 ns đến 114.845 ns kiểm tra hoạt động dịch trái LSL tại PC=0x1C và dịch phải LSR tại PC=0x20 (Tệp ảnh sẵn có: docs/images/modelsim_wave_shifter.png)]

Hình 3.2. Dạng sóng kiểm tra hoạt động dịch bit của khối Barrel Shifter tại lệnh `LSL` và `LSR`

Quan sát Hình 3.2 tại hai chu kỳ liên tiếp (mốc $90 \div 110\text{ ns}$, kiểm tra ở chu kỳ 8 lúc $95\text{ ns}$ và chu kỳ 9 lúc $105\text{ ns}$):
- **Tại `pc = 0x0000001c`, `instr = e0806102` (`ADD R6, R0, R2, LSL #2`):** Ngõ đọc thứ nhất `rd1 = 0x00000000` ($R0$), ngõ đọc thứ hai `rd2 = 0x00000005` ($R2 = 5$). Khối `shifter` giải mã `shamt = 2`, `shtype = 2'b00` (`LSL`), biến đổi tức thời ngõ ra `shifted_rd2 = 0x00000014` ($20$). Tín hiệu `srcb` chọn `0x00000014` qua `srcbmux` và `ALU` tính `aluresult = 0x00000014` (giá trị `20` trên `dataadr`).
- **Tại `pc = 0x00000020`, `instr = e08060a3` (`ADD R6, R0, R3, LSR #1`):** `rd2 = 0x0000000c` ($R3 = 12$). Khối `shifter` giải mã `shamt = 1`, `shtype = 2'b01` (`LSR`), cho ngõ ra `shifted_rd2 = 0x00000006` ($6$), dẫn tới `aluresult = 0x00000006` (`6` trên `dataadr`). Toàn bộ quá trình tiền dịch và cộng hoàn thành trong đúng 1 chu kỳ xung nhịp.

### 3.3.3. Giai đoạn cập nhật cờ trạng thái và rẽ nhánh `BEQ` (Chu kỳ 10–13)

Từ mốc $110\text{ ns}$ đến $150\text{ ns}$ (trên Hình 3.1):
- **Chu kỳ 10 ($115\text{ ns}$, `pc = 0x24`, `instr = e0558002`):** Lệnh `SUBS R8, R5, R2` tính `11 - 5 = 6`. Trên sóng, `alucontrol = 2'b01`, `aluflags = 4'b0010` (`N=0, Z=0, C=1, V=0` vì phép trừ không mượn $11 \ge 5$). Do `S=1`, cờ $Z=0$ được chốt vào `flagreg1` tại sườn dương $120\text{ ns}$.
- **Chu kỳ 11 ($125\text{ ns}$, `pc = 0x28`, `instr = 0a000006`):** Lệnh `BEQ end_fail` có trường `cond = 4'b0000` (`EQ`). Mặc dù `ALU` tính địa chỉ đích `BranchTarget = 0x28 + 8 + (6 << 2) = 0x48` ($72$ hiển thị trên `dataadr`), nhưng do cờ lưu trữ $Z = 0$ nên `condcheck` xuất `condex = 0`, giữ **`pcsrc = 0`**. Nhờ cơ chế khóa cổng AND, lệnh rẽ nhánh bị hủy bỏ an toàn và `PC` chuyển tuần tự sang `0x2c`.
- **Chu kỳ 12 ($135\text{ ns}$, `pc = 0x2c`, `instr = e2588006`):** Lệnh `SUBS R8, R8, #6` tính `6 - 6 = 0`. Tín hiệu `aluflags` lên giá trị **`4'b0110`** ($N=0, Z=1, C=1, V=0$) và chốt cờ $Z = 1$ vào `flagreg1` tại sườn dương $140\text{ ns}$.
- **Chu kỳ 13 ($145\text{ ns}$, `pc = 0x30`, `instr = 0a000000`):** Lệnh `BEQ pass_lbl` kiểm tra cờ $Z = 1 \implies \text{condex} = 1$, làm đường tín hiệu **`pcsrc` nhảy lên mức `1`**. ALU tính địa chỉ nhảy `0x30 + 8 + 0 = 0x38` ($56$), nạp thành công vào `pc` ở sườn dương $150\text{ ns}$, bỏ qua hoàn toàn lệnh bẫy `0x34` (`B end_fail`).

### 3.3.4. Giai đoạn truy xuất `dmem` và xác thực PASS (Chu kỳ 14–16)

Dạng sóng phóng to giai đoạn đọc/ghi RAM (`154 ÷ 176 ns`) và cửa sổ Transcript xác thực kết quả được trình bày trong Hình 3.3 và Hình 3.4.

[CHÈN HÌNH 3.3: Ảnh chụp màn hình dạng sóng phóng to trên ModelSim từ 153.177 ns đến 176.149 ns xác nhận chu trình ghi STR vào địa chỉ 84, đọc LDR từ địa chỉ 84 và ghi STR giá trị 7 vào địa chỉ 88 tại 175 ns (Tệp ảnh sẵn có: docs/images/modelsim_wave_memory.png)]

Hình 3.3. Dạng sóng kiểm tra truy xuất bộ nhớ `DMEM` từ chu kỳ 14 đến chu kỳ 16

[CHÈN HÌNH 3.4: Ảnh chụp màn hình cửa sổ Transcript và mã nguồn testbench.sv của ModelSim hiển thị thông báo ALL TESTS PASSED tại chu kỳ 16, dừng ở dòng 63 lúc 175 ns (Tệp ảnh sẵn có: docs/images/modelsim_transcript_pass.png)]

Hình 3.4. Kết quả xác thực tự động trên cửa sổ Transcript của ModelSim tại $175\text{ ns}$

Diễn biến ba chu kỳ cuối cùng:
- **Chu kỳ 14 ($155\text{ ns}$, `pc = 0x38`, `instr = e5804054`):** Lệnh `STR R4, [R0, #84]` bật **`memwrite = 1`**, `dataadr = 84` (`0x54`) và `writedata = 7`. Nhật ký in ra `[Cycle 14] Ghi vao Bo Nho DMEM: Dia chi = 84 (0x54), Du lieu = 7 (0x7)`, chốt giá trị `7` vào `dmem` tại $160\text{ ns}$.
- **Chu kỳ 15 ($165\text{ ns}$, `pc = 0x3c`, `instr = e5909054`):** Lệnh `LDR R9, [R0, #84]` tắt `memwrite = 0`, bật `regwrite = 1`, đọc tổ hợp dữ liệu `7` từ địa chỉ `84` của `dmem` về nạp cho thanh ghi `R9` tại $170\text{ ns}$.
- **Chu kỳ 16 ($175\text{ ns}$, `pc = 0x40`, `instr = e5809058`):** Lệnh `STR R9, [R0, #88]` bật **`memwrite = 1`**, `dataadr = 88` (`0x58`) và `writedata = 7`. Tại sườn xuống $175\text{ ns}$, `testbench.sv` bắt đúng điều kiện `dataadr === 32'd88 && writedata === 32'd7`, gán `test_passed = 1`, in thông báo **ALL TESTS PASSED!** với `cycle_count = 16` và dừng mô phỏng tại dòng 63 của `testbench.sv` lúc `Time: 175 ns`.

Bảng 3.2 tổng hợp lại toàn bộ chuỗi truy vết 16 chu kỳ thực thi ghi nhận trực tiếp từ dạng sóng và log mô phỏng.

Bảng 3.2. Truy vết kết quả mô phỏng từng chu kỳ trên ModelSim (chu kỳ 1 đến chu kỳ 16)

| Chu kỳ | Mốc kiểm tra (`negedge`) | `PC` | Mã lệnh (`Instr`) | Lệnh thực thi | `dataadr` (`aluresult`) | Tín hiệu điều khiển đáng chú ý | Kết quả kiểm chứng |
| :---: | :---: | :---: | :---: | :--- | :---: | :--- | :--- |
| 1 | `25 ns` | `0x00` | `e0400000` | `SUB R0, R0, R0` | `0` | `alucontrol=01`, `regwrite=1` | `R0 = 0` |
| 2 | `35 ns` | `0x04` | `e2802005` | `ADD R2, R0, #5` | `5` | `alucontrol=00`, `alusrc=1` | `R2 = 5` |
| 3 | `45 ns` | `0x08` | `e280300c` | `ADD R3, R0, #12` | `12` | `alucontrol=00`, `alusrc=1` | `R3 = 12` |
| 4 | `55 ns` | `0x0C` | `e2437009` | `SUB R7, R3, #9` | `3` | `alucontrol=01`, `alusrc=1` | `R7 = 3` |
| 5 | `65 ns` | `0x10` | `e1874002` | `ORR R4, R7, R2` | `7` | `alucontrol=11` | `R4 = 7` |
| 6 | `75 ns` | `0x14` | `e0035004` | `AND R5, R3, R4` | `4` | `alucontrol=10` | `R5 = 4` |
| 7 | `85 ns` | `0x18` | `e0855004` | `ADD R5, R5, R4` | `11` | `alucontrol=00` | `R5 = 11` |
| 8 | `95 ns` | `0x1C` | `e0806102` | `ADD R6, R0, R2, LSL #2` | `20` | `shifted_rd2=0x14` | `R6 = 20` (LSL đúng) |
| 9 | `105 ns` | `0x20` | `e08060a3` | `ADD R6, R0, R3, LSR #1` | `6` | `shifted_rd2=0x06` | `R6 = 6` (LSR đúng) |
| 10 | `115 ns` | `0x24` | `e0558002` | `SUBS R8, R5, R2` | `6` | `alucontrol=01`, `aluflags=0010` | `R8 = 6`, `Z = 0` |
| 11 | `125 ns` | `0x28` | `0a000006` | `BEQ end_fail` | `72` | `pcsrc=0` (`Z=0`) | Không nhảy sang `0x48` |
| 12 | `135 ns` | `0x2C` | `e2588006` | `SUBS R8, R8, #6` | `0` | `alucontrol=01`, `aluflags=0110` | `R8 = 0`, `Z = 1` |
| 13 | `145 ns` | `0x30` | `0a000000` | `BEQ pass_lbl` | `56` | `pcsrc=1` (`Z=1`) | Nhảy qua `0x34` tới `0x38` |
| 14 | `155 ns` | `0x38` | `e5804054` | `STR R4, [R0, #84]` | `84` | `memwrite=1`, `writedata=7` | Ghi `7` vào `DMEM[84]` |
| 15 | `165 ns` | `0x3C` | `e5909054` | `LDR R9, [R0, #84]` | `84` | `memwrite=0`, `regwrite=1` | Đọc `7` từ `DMEM[84]` vào `R9` |
| 16 | `175 ns` | `0x40` | `e5809058` | `STR R9, [R0, #88]` | `88` | `memwrite=1`, `writedata=7` | **ALL TESTS PASSED!** Dừng tại `175 ns` |

## 3.4. Đánh giá mức độ bao phủ kiểm thử thực tế của Testbench

Nhằm đảm bảo đánh giá khoa học và trung thực tuyệt đối theo hiện trạng mã nguồn, Bảng 3.3 phân tách rõ những chức năng đã được xác minh trực tiếp bằng mô phỏng ModelSim so với những chức năng mới hoàn thiện ở mức thiết kế RTL nhưng chưa có kịch bản kiểm thử tự động đi kèm.

Bảng 3.3. Tổng hợp mức độ bao phủ kiểm thử hiện tại so với chức năng RTL đã thiết kế

| Thành phần / Chức năng RTL | Tập con đã được kiểm thử thực tế trong `memfile.dat` | Tập con đã có trong RTL nhưng **chưa có ca kiểm thử** |
| :--- | :--- | :--- |
| Phép toán ALU (`alu.sv`, `aludec.sv`) | `ADD`, `SUB`, `SUBS`, `AND`, `ORR` | `ADDS`, `ANDS`, `ORRS`, `CMP` (`nowrite=1`) |
| Barrel Shifter (`shifter.sv`) | `LSL #2`, `LSR #1` | `ASR` (`2'b10`), `ROR` (`2'b11`), trường hợp biên `shamt = 0` / `shamt = 31` |
| Mã điều kiện (`condcheck.sv`) | `AL` (`1110`), `EQ` (`0000` ở cả hai nhánh đúng và sai) | 12 mã còn lại: `NE`, `CS/HS`, `CC/LO`, `MI`, `PL`, `VS`, `VC`, `HI`, `LS`, `GE`, `LT`, `GT`, `LE` |
| Truy xuất bộ nhớ (`imem.sv`, `dmem.sv`) | `STR`, `LDR` (tại offset `#84`, `#88`) | Địa chỉ không liên kết từ hoặc ngoài phạm vi 64 từ |
| Cập nhật PC (`pclogic.sv`) | Tăng tuần tự `PC+4` và rẽ nhánh `B` / `BEQ` (`PC+8`) | Lệnh xử lý dữ liệu hoặc `LDR` ghi trực tiếp vào thanh ghi đích `R15` (`Rd = 4'b1111`) |

Như vậy, đối với tất cả các ca có trong kịch bản kiểm thử 21 lệnh, hệ thống đã hoạt động chính xác tuyệt đối 100% và đạt điều kiện tự kiểm thử ở chu kỳ thứ 16 (`175 ns`). Phần chưa kiểm thử (`ASR`, `ROR`, `CMP` và các điều kiện mở rộng khác) là dư địa rõ ràng để bổ sung test vector trong giai đoạn phát triển tiếp theo.

---

# Chương 4. Tổng hợp phần cứng, phân tích Netlist và đánh giá định thời trên FPGA Intel MAX 10

## 4.1. Cấu hình dự án tổng hợp trên Intel Quartus Prime (`arm_single_cycle.qsf`)

Dự án tổng hợp phần cứng được quản lý tại `quartus/arm_single_cycle.qpf` và `quartus/arm_single_cycle.qsf` trên phiên bản **Intel Quartus Prime 20.1.0 Build 711 (06/05/2020) SJ Lite Edition**. Các thiết lập cốt lõi trong `.qsf` gồm:
- Họ FPGA: `MAX 10`; Mã chip mục tiêu: `10M50DAF484C7G`; Dải nhiệt độ lõi: $0^\circ\text{C} \div 85^\circ\text{C}$.
- Thực thể đỉnh (`TOP_LEVEL_ENTITY`): `top`, nạp đầy đủ tất cả 20 tệp SystemVerilog trong thư mục `../src/` cùng tệp khởi tạo `memfile.dat`.
- Cấu hình công cụ mô phỏng EDA: `ModelSim-Altera (SystemVerilog)`, độ phân giải thời gian `1 ps`, liên kết thực thể `testbench`.
- Tình trạng gán chân và ràng buộc định thời: Trong `.qsf` **chưa có lệnh `set_location_assignment`** gán 67 chân vào vị trí I/O vật lý của bo mạch DE10-Lite và **chưa có tệp ràng buộc thời gian `.sdc`** (`arm_single_cycle.sdc`). Do đó, kết quả biên dịch phản ánh cấu trúc tổng hợp logic, đặt và đi dây (Place & Route) tự động của công cụ trên chip `10M50DAF484C7G` chứ chưa kèm thí nghiệm chạy thực tế trên phần cứng bo mạch ngoài.

## 4.2. Phân tích sơ đồ Netlist RTL Viewer

Sau bước *Analysis & Synthesis*, công cụ RTL Viewer của Quartus Prime tạo ra sơ đồ Netlist ở mức thanh ghi – chuyển giao (RTL Netlist), phản ánh trung thực cấu trúc kết nối của mã nguồn SystemVerilog. Hình 4.1 và Hình 4.2 trình bày sơ đồ Netlist ở cấp độ `top` và bên trong phân hệ `datapath:dp`.

[CHÈN HÌNH 4.1: Ảnh chụp sơ đồ RTL Viewer cấp đỉnh top trên Quartus Prime thể hiện arm:arm_core kết nối với imem:imem_inst và dmem:dmem_inst cùng 67 chân vào ra (Tệp ảnh sẵn có: docs/images/rtl_viewer_top.png)]

Hình 4.1. Sơ đồ RTL Viewer cấp đỉnh `top` sau tổng hợp trên Intel Quartus Prime

Trên Hình 4.1, ba khối thực thể `imem:imem_inst`, `dmem:dmem_inst` và `arm:arm_core` liên kết đúng theo thiết kế Harvard: ngõ `pc[31..0]` cấp địa chỉ cho `imem_inst` lấy mã lệnh `instr[31..0]`, còn các đường `aluresult[31..0]` (`dataadr`), `writedata[31..0]` và `memwrite` điều khiển `dmem_inst` đọc/ghi dữ liệu trả về qua `readdata[31..0]`. Không có bất kỳ đường vòng lặp tổ hợp (*combinational loop*) nào tồn tại ở giao tiếp giữa các khối.

[CHÈN HÌNH 4.2: Ảnh chụp sơ đồ RTL Viewer bên trong datapath:dp thể hiện rõ vị trí khối shifter:sh nhận đầu vào rd2 từ regfile:rf và đưa vào chân d0 của mux2:srcbmux (Tệp ảnh sẵn có: docs/images/rtl_datapath_shifter.png)]

Hình 4.2. Sơ đồ RTL Viewer chi tiết `datapath:dp` thể hiện vị trí tích hợp khối `shifter:sh`

Đi sâu vào `arm:arm_core` $\rightarrow$ `datapath:dp` (Hình 4.2), ta quan sát thấy đầy đủ các thành phần phần cứng: hai bộ cộng `pcadd4` và `pcadd8` cùng bộ dồn kênh `pcmux` nuôi thanh ghi `flopr:pcreg`; hai bộ dồn kênh địa chỉ `ra1mux` (`instr[19:16]` hoặc `4'hf`) và `ra2mux` (`instr[3:0]` hoặc `instr[15:12]`) cấp cho tệp thanh ghi `regfile:rf`; khối `shifter:sh` nối trực tiếp giữa ngõ ra `rd2[31..0]` của `rf` và ngõ `d0` của `mux2:srcbmux`, trong khi ngõ `d1` của `srcbmux` nhận `extimm[31..0]` từ `extend:ext`. Cách nối dây trên RTL Viewer khẳng định ngõ `writedata[31..0]` được rẽ trực tiếp từ `rd2[31..0]` trước khi đi vào `shifter:sh`, đảm bảo dữ liệu ghi bởi lệnh `STR` luôn giữ nguyên giá trị thanh ghi nguồn.

## 4.3. Thống kê và phân tích tài nguyên phần cứng (Analysis & Synthesis và Fitter)

Quá trình biên dịch đầy đủ dự án trên **Intel Quartus Prime 20.1.0 Build 711** (lưu trong `docs/quartus_reports/`) đã hoàn tất trọn vẹn cả 5 công đoạn (*Analysis & Synthesis*, *Fitter*, *Assembler*, *Timing Analyzer*, *EDA Netlist Writer*) trong tổng thời gian `00:05:05` với **0 lỗi (0 Errors)** và **0 chốt ngoài ý muốn (0 Inferred Latches)**. Cần lưu ý sự khác biệt giữa hai giai đoạn báo cáo tài nguyên:
- **Giai đoạn *Analysis & Synthesis* (`arm_single_cycle.map.summary` / `docs/images/quartus_flow_summary.png`):** Ước lượng tài nguyên trước tối ưu hóa đặt-đi dây là **5.395 Logic Elements** (`11%` trên tổng 49.760 LEs của MAX 10), gồm **2.899 hàm tổ hợp** và **2.561 thanh ghi chuyên dụng**, `67/360` chân I/O (`19%`) và `0` bit nhớ M9K.
- **Giai đoạn *Fitter (Place & Route)* (`arm_single_cycle.fit.summary` và `.fit.rpt`):** Sau khi tối ưu đóng gói thanh ghi (*Register Packing*) và ánh xạ thực tế lên các khối logic LAB của chip `10M50DAF484C7G`, tổng số LE thực chiếm giảm xuống còn **4.056 / 49.760 LEs (`8%`)**, gồm `2.900` hàm tổ hợp (`6%`), `2.561` thanh ghi (`5%`) trên tổng số `290 / 3.110` khối LAB (`9%`), sử dụng `2 / 20` tín hiệu Global Clock (`CLKCTRL_G3` cho `clk` và `CLKCTRL_G4` cho `reset`).

[CHÈN HÌNH 4.3: Ảnh chụp báo cáo Flow Summary mức Analysis & Synthesis ngày 07/11/2026 trên Intel Quartus Prime cho thấy 5.395 LEs, 2.561 registers và 67 pins (Tệp ảnh sẵn có: docs/images/quartus_flow_summary.png)]

Hình 4.3. Báo cáo *Flow Summary* sau bước *Analysis & Synthesis* trên Intel Quartus Prime

[CHÈN HÌNH 4.4: Ảnh chụp màn hình báo cáo Flow Summary bản biên dịch ngày 25/11/2026 hiển thị 4.056/49.760 LEs (8%) sau Fitter cùng bảng Fmax Summary (44,38 MHz / 47,77 MHz) trong Timing Analyzer]

Hình 4.4. Báo cáo *Flow Summary* sau bước *Fitter* và kết quả *Fmax Summary* trên Intel Quartus Prime

Số liệu chi tiết ở hai bước tổng hợp và đặt-đi dây được thống kê đầy đủ trong Bảng 4.1 và Bảng 4.2.

Bảng 4.1. Thống kê tổng hợp tài nguyên và thông báo biên dịch trên Intel MAX 10 (`10M50DAF484C7G`)

| Thông số biên dịch | Bước *Analysis & Synthesis* (`map.summary`) | Bước *Fitter Place & Route* (`fit.summary`) | Tổng tài nguyên chip / Tỷ lệ chiếm dụng |
| :--- | :---: | :---: | :--- |
| Tổng số phần tử logic (*Total Logic Elements*) | `5.395` | `4.056` | `49.760` LEs (`11%` ước lượng / `8%` thực tế) |
| Tổng số hàm tổ hợp (*Combinational functions*) | `2.899` | `2.900` | `49.760` (`6%` sau Fitter) |
| Thanh ghi chuyên dụng (*Dedicated logic registers*) | `2.561` | `2.561` | `49.760` (`5%`) |
| Phân loại LUT theo số ngõ vào (4 / 3 / $\le$2 inputs) | `2.518` / `282` / `99` | `2.518` / `282` / `100` | Chế độ arithmetic: `90` LEs; normal: `2.810` LEs |
| Tổng số chân giao tiếp (*Total Pins*) | `67` | `67` | `360` chân (`19%`, 2 input + 65 output chuẩn `2.5 V`) |
| Khối nhớ nhúng M9K / *Total Memory Bits* | `0` / `0` | `0` / `0` | `182` M9Ks / `1.677.312` bit (`0%`) |
| Nhân nhân cứng / PLLs / UFM / ADC | `0` / `0` / `0` / `0` | `0` / `0` / `0` / `0` | Không sử dụng khối DSP hay PLL |
| Chốt ngoài ý muốn (*Inferred Latches*) | `0` | `0` | Netlist sạch hoàn toàn |
| Số lỗi (*Errors*) / Cảnh báo (*Warnings*) | `0` lỗi / `5` cảnh báo | `0` lỗi / `5` cảnh báo (2 critical warnings) | Đạt biên dịch toàn phần |

Bảng 4.2. Phân bổ tài nguyên chi tiết sau bước *Fitter* theo từng thực thể trong hệ thống (`arm_single_cycle.fit.rpt`)

| Thực thể phân cấp (`Hierarchy Node`) | Tổng *Logic Cells* (tự thân) | *Dedicated Registers* | *LUT-Only LCs* | *Register-Only LCs* | *LUT/Register LCs* | Ghi chú tổng hợp |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`\|top`** (Toàn hệ thống) | `4.056` (`1`) | `2.561` (`0`) | `1.495` (`1`) | `1.156` (`0`) | `1.405` (`0`) | Chứa lõi ARM, ROM và RAM |
| — `\|arm:arm_core` | `1.556` (`0`) | `513` (`0`) | `1.007` (`0`) | `140` (`0`) | `409` (`0`) | Tổng tài nguyên nhân CPU |
| —— `\|controller:c` | `36` (`0`) | `1` (`0`) | `30` (`0`) | `0` (`0`) | `6` (`0`) | Tối ưu 3/4 bit cờ do ROM cố định |
| ——— `\|condlogic:cl` (gồm `condcheck`, `flagreg1`) | `21` (`4`) | `1` (`0`) | `17` (`4`) | `0` (`0`) | `4` (`0`) | `condcheck`: 1 LC; `flagreg1`: 16 LCs, 1 Reg |
| ——— `\|decode:dec` (gồm `aludec`, `maindec`) | `15` (`2`) | `0` (`0`) | `13` (`2`) | `0` (`0`) | `2` (`0`) | `aludec`: 4 LCs; `maindec`: 9 LCs |
| —— `\|datapath:dp` | `1.525` (`0`) | `512` (`0`) | `977` (`0`) | `140` (`0`) | `408` (`0`) | Đường truyền dữ liệu 32-bit |
| ——— `\|adder:pcadd4` | `30` | `0` | `30` | `0` | `0` | Bỏ 2 bit thấp hằng số 4 |
| ——— `\|adder:pcadd8` | `30` | `0` | `30` | `0` | `0` | Tính sẵn `PC + 8` cho `R15` |
| ——— `\|alu:alu_inst` | `134` | `0` | `122` | `0` | `12` | Bộ cộng 33-bit + logic + cờ NZCV |
| ——— `\|flopr:pcreg` | `68` | `32` | `11` | `30` | `27` | Thanh ghi `PC` 32-bit |
| ——— `\|mux2:ra1mux` / `ra2mux` / `resmux` | `3` / `5` / `2` | `0` / `0` / `0` | `3` / `5` / `1` | `0` / `0` / `0` | `0` / `0` / `1` | Các bộ chọn nhỏ gọn |
| ——— `\|mux2:srcbmux` | `208` | `0` | `205` | `0` | `3` | Hợp nhất thêm logic mở rộng `extend` |
| ——— `\|regfile:rf` | `817` | `480` | `320` | `110` | `387` | 15 thanh ghi $\times$ 32 bit = 480 Flip-Flop |
| ——— `\|shifter:sh` | `257` | `0` | `250` | `0` | `7` | Toàn bộ 4 chế độ dịch tổ hợp |
| — **`\|dmem:dmem_inst`** | `2.473` (`2.473`) | `2.048` (`2.048`) | `425` | `1.016` | `1.032` | 64 từ $\times$ 32 bit = 2.048 Flip-Flop rời |
| — **`\|imem:imem_inst`** | `65` (`65`) | `0` (`0`) | `62` | `0` | `3` | Tổng hợp thành LUT ROM từ 21 lệnh |

Từ các báo cáo `arm_single_cycle.map.rpt` và `arm_single_cycle.fit.rpt`, có ba kết luận kỹ thuật sâu sắc cần được lý giải rõ ràng:
1. **Nguyên nhân `Total Memory Bits = 0` và `dmem` chiếm tới 2.473 Logic Cells / 2.048 Registers:** Thông báo tổng hợp `Info (276007)` chỉ ra `dmem:dmem_inst|RAM` không được Quartus ánh xạ thành Block RAM cứng M9K do sử dụng logic đọc bất đồng bộ (`assign rd = RAM[a[7:2]]`) đặc trưng của kiến trúc Single-Cycle, trong khi Block RAM M9K trên MAX 10 đòi hỏi cổng đọc đồng bộ theo xung nhịp. Tương tự, `Info (276013)` giải thích `imem` không ánh xạ sang MIF RAM. Hệ quả là Quartus tổng hợp 64 từ $\times$ 32-bit của `dmem` thành $64 \times 32 = 2.048$ Flip-Flop rời (cộng thêm $480$ Flip-Flop của 15 thanh ghi `regfile`, $32$ Flip-Flop của `pcreg` và $1$ Flip-Flop cờ tạo nên đúng $2.048 + 480 + 32 + 1 = 2.561$ thanh ghi toàn chip!).
2. **Tối ưu logic do ROM `imem` cố định:** Thông báo `Info (17049)` ghi nhận 3 thanh ghi bị loại bỏ do mất tải đầu ra (*Lost fanout*) là `flagreg0|q[1]`, `flagreg0|q[0]` và `flagreg1|q[1]` (các cờ $C, V, N$), chỉ giữ lại đúng 1 thanh ghi cho cờ $Z$ (`flagreg1|q[0]`). Lý do là nội dung ROM `imem` đang gắn cố định 21 lệnh chỉ dùng hai điều kiện `AL` và `EQ` (chỉ phụ thuộc vào cờ $Z$), nên bộ tối ưu tổng hợp toàn hệ thống tự động tỉa bỏ các thanh ghi cờ $N, C, V$ và logic `extend` thừa chưa từng được đọc bởi chương trình cố định đó. Nếu nạp ROM ngoài hoặc nối bộ nạp lệnh động, toàn bộ 4 bit thanh ghi cờ sẽ được giữ lại đầy đủ.
3. **Các cảnh báo biên dịch (`Warnings`):** 5 cảnh báo ở bước `map` chỉ là các cảnh báo thông thường (chưa khai báo `NUM_PARALLEL_PROCESSORS`, `Warning (10850)` về kích thước `memfile.dat` có 21 từ nhỏ hơn dải `[0:63]`, và `Warning (10030)` các chân ghi giả lập của ROM `RAM.data_a/waddr_a/we_a` mặc định `'0`). Ở bước `fit` có 2 Critical Warnings (`169085` chưa gán chân I/O board và `332012` chưa có tệp `.sdc`).

## 4.4. Phân tích thời gian tĩnh (Timing Analyzer) và tần số cực đại $F_{max}$

Công cụ Timing Analyzer trong Quartus Prime thực hiện phân tích thời gian tĩnh sau đặt-đi dây trên ba điều kiện điện áp – nhiệt độ (*PVT corners*). Do dự án chưa cung cấp tệp ràng buộc `.sdc`, công cụ tự động áp dụng xung nhịp cơ sở mặc định chu kỳ `1.000 ns` ($1000{,}0\text{ MHz}$ — `create_clock -period 1.000 -name clk clk`). Kết quả đo đạc thực tế trích từ `docs/quartus_reports/arm_single_cycle.sta.rpt` được tổng hợp trong Bảng 4.3.

Bảng 4.3. Kết quả phân tích thời gian tĩnh (*Timing Analyzer*) trên chip `10M50DAF484C7G`

| Điều kiện phân tích (*PVT Corner*) | $F_{max}$ đo được | $F_{max}$ giới hạn (*Restricted*) | Chu kỳ $T_{min}$ suy ra | *Setup Slack* (so với đích 1,0 ns) | *Hold Slack* (tệ nhất) | *Hold End Point TNS* |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Slow 1200mV 85C Model** (Trường hợp xấu nhất) | **`44,38 MHz`** | **`44,38 MHz`** | $\approx 22{,}534\text{ ns}$ | `-21,534 ns` | `+1,130 ns` | `0,000 ns` (Đạt) |
| **Slow 1200mV 0C Model** | `47,77 MHz` | `47,77 MHz` | $\approx 20{,}934\text{ ns}$ | `-19,934 ns` | `+1,022 ns` | `0,000 ns` (Đạt) |
| **Fast 1200mV 0C Model** | — (chỉ báo Slack) | — | $\approx 9{,}823\text{ ns}$ | `-8,823 ns` | `+0,459 ns` | `0,000 ns` (Đạt) |

Từ Bảng 4.3 rút ra hai nhận xét quan trọng:
- **Tần số hoạt động tối đa tin cậy:** Tại mô hình trường hợp xấu nhất (*Worst-case* `Slow 1200mV 85C`), tần số cực đại của thiết kế đạt **$44,38\text{ MHz}$** (tương ứng chu kỳ tối thiểu $T_{min} = 1{,}000 - (-21{,}534) = 22{,}534\text{ ns}$). Các giá trị *Setup Slack* âm (`-21,534 ns`) xuất hiện hoàn toàn do mốc so sánh mặc định `1.000 ns` (1 GHz) khi thiếu tệp `.sdc`; nếu khai báo ràng buộc chuẩn như xung `25 MHz` ($40\text{ ns}$) hoặc `40 MHz` ($25\text{ ns}$), các đường thanh ghi-tới-thanh ghi đều đạt giá trị *Setup Slack* dương. (Lưu ý rằng `Timing Analyzer` chỉ tính $F_{max}$ giữa các thanh ghi nội bộ có cùng miền xung nhịp `clk`, các cổng vào/ra `reset`, `dataadr`, `writedata`, `memwrite` hiện nằm trong nhóm chưa khai báo trễ *Unconstrained Input/Output Ports*).
- **Độ an toàn *Hold Time*:** Trên cả ba góc phân tích, *Worst-case Hold Slack* đều dương (nhỏ nhất là `+0,459 ns` tại `Fast 1200mV 0C` với tổng vi phạm `End Point TNS = 0,000`), khẳng định thiết kế không mắc lỗi vi phạm thời gian giữ.

Để bảo đảm tính minh bạch khoa học tuyệt đối, Bảng 4.4 đối chiếu rõ ràng giữa con số ước lượng lý thuyết từng được nêu trong tài liệu dự án (`README.md` và bản nháp cuối kỳ) với số liệu đo thực tế từ `arm_single_cycle.sta.rpt`.

Bảng 4.4. Đối chiếu ước lượng lý thuyết trong tài liệu kho lưu trữ và kết quả Timing Analyzer thực tế

| Nguồn số liệu | Phương pháp xác định | Chu kỳ tới hạn | $F_{max}$ | Điều kiện áp dụng & Lưu ý |
| :--- | :--- | :---: | :---: | :--- |
| Tài liệu trong repo (`README.md` / báo cáo nháp) | Cộng ước lượng trễ lý thuyết từng khối ($t_{pc\_q} + t_{imem} + t_{reg} + t_{shifter} + t_{alu} + t_{dmem} + t_{mux} + t_{setup}$) | $\approx 31{,}8\text{ ns}$ | $\approx 31{,}45\text{ MHz}$ | Không trích xuất từ báo cáo STA của Quartus; mang tính minh họa giả định công nghệ và ghép thừa $t_{shifter}$ vào đường `LDR` |
| Báo cáo STA cục bộ (`arm_single_cycle.sta.rpt`) | Công cụ **Timing Analyzer** sau *Place & Route* trên chip `10M50DAF484C7G` | $22{,}534\text{ ns}$ (Slow 85C) | **$44,38\text{ MHz}$** | Áp dụng cho đường thanh ghi-tới-thanh ghi khi `imem` cố định 21 lệnh và chưa có ràng buộc I/O hoặc tệp `.sdc` |

## 4.5. Đánh giá kiến trúc đơn chu kỳ và đối chiếu tài liệu tham khảo

Về mặt kiến trúc, bộ xử lý đơn chu kỳ hiện thực trong đề tài đạt đúng hệ số chu kỳ trên mỗi lệnh lý tưởng là **$CPI = 1,0$** theo thiết kế RTL, với ưu điểm nổi bật là khối điều khiển tổ hợp đơn giản, không cần logic phát hiện hay xử lý xung đột dữ liệu/điều khiển (*hazards*). Tuy nhiên, nhược điểm cố hữu của mô hình đơn chu kỳ là tần số xung nhịp tối đa bị khống chế bởi đường trễ dài nhất trong hệ thống (lệnh `LDR` và `dmem` tổng hợp thành mảng thanh ghi rời), đồng thời các khối chức năng phần cứng như `alu` và hai bộ cộng không được tái sử dụng giữa các pha trong cùng một lệnh.

Theo phân tích so sánh trong giáo trình chuẩn *Digital Design and Computer Architecture: ARM® Edition* của Sarah L. Harris và David Money Harris [3], việc chuyển đổi sang kiến trúc **Đa chu kỳ (Multicycle)** giúp chia nhỏ chu kỳ xung nhịp và dùng chung bộ nhớ/ALU (nhưng tăng số chu kỳ trung bình lên khoảng $CPI \approx 4{,}12$), trong khi kiến trúc **Đường ống 5 tầng (Pipelined)** cho phép gối đầu các pha thực thi để đạt thông lượng cao với $CPI$ tham khảo khoảng $1{,}23$ trên công nghệ chuẩn của tài liệu [3]. Các số liệu $CPI$ của Multicycle và Pipeline nêu trên được trích dẫn thuần túy từ tài liệu tham khảo [3] để định hướng đối chiếu lý thuyết; đồ án hiện tại chỉ mới thiết kế và tổng hợp kiến trúc **Single-Cycle ($CPI = 1$)** chứ chưa triển khai thực nghiệm mô hình Multicycle hay Pipeline trên cùng tập công cụ Quartus.

---

# Chương 5. Quản lý mã nguồn, hướng dẫn tái lập và hướng phát triển

## 5.1. Tổ chức kho lưu trữ dự án và lịch sử phát triển trên GitHub

Toàn bộ dự án được quản lý phiên bản bằng Git và lưu trữ tại địa chỉ:  
`https://github.com/DkaRobotEngineer/arm-32bit-single-cycle-processor-`.

Cấu trúc tổ chức các thư mục và tệp tin chính của kho lưu trữ (bao gồm các báo cáo Quartus bổ sung từ máy cục bộ vào `docs/quartus_reports/`) được tóm tắt trong Bảng 5.1.

Bảng 5.1. Cấu trúc thư mục và tệp tin chính của dự án

| Đường dẫn | Thành phần chính | Vai trò & Trạng thái quản lý |
| :--- | :--- | :--- |
| `src/` | 20 tệp RTL SystemVerilog (`top.sv`, `arm.sv`, `controller.sv`, `datapath.sv`, `shifter.sv`, `alu.sv`, ...) | Toàn bộ mã nguồn phần cứng tổng hợp được |
| `sim/` | `testbench.sv`, `run_sim.do`, `memfile.dat`, `generate_memfile.py` | Môi trường kiểm thử ModelSim và sinh mã máy |
| `quartus/` | `arm_single_cycle.qpf`, `arm_single_cycle.qsf`, `memfile.dat` | Cấu hình dự án Quartus Prime (các file build tạm trong `db/`, `output_files/` được bỏ qua qua `.gitignore`) |
| `docs/images/` | 8 tệp ảnh PNG (`arch_harvard_top.png`, `rtl_*.png`, `quartus_flow_summary.png`, `modelsim_*.png`) | Hình ảnh kiến trúc, Netlist RTL, báo cáo tổng hợp và dạng sóng |
| `docs/quartus_reports/` | 7 tệp báo cáo văn bản (`.flow.rpt`, `.map.rpt`/`.summary`, `.fit.rpt`/`.summary`, `.sta.rpt`/`.summary`) | Kết quả biên dịch đầy đủ từ Intel Quartus Prime trên máy cục bộ |
| Thư mục gốc | `README.md`, `REPORT_TEMPLATE.md`, `BAO_CAO_CHUAN_UET.md`, `24022854_NguyenTienDat_BaoCao_ChuanUET.docx`, `24022854_NguyenTienDat_BaoCaoCuoiKi_SingleCycleProcesser.pdf`, `memfile.dat`, `.gitignore` | Tài liệu dự án, báo cáo kỹ thuật và tệp mã máy gốc |

Về quá trình phát triển được ghi nhận trong lịch sử commit trên GitHub (từ ngày 21/11/2026 đến ngày 23/11/2026 theo dấu thời gian hệ thống trong repo): commit đầu tiên (`47c1d9f`) khởi tạo toàn bộ 20 module SystemVerilog, dự án Quartus và môi trường mô phỏng; các commit tiếp theo hoàn thiện đường dẫn tự động trong `sim/run_sim.do` (`4ae7a68`, `5fe367f`), cập nhật báo cáo PDF cuối kỳ (`f1a47be`), dọn dẹp các bản nháp `.doc` trung gian (`87abff2`) và nhúng 8 hình ảnh kết quả vào `README.md` (`7c62e35`). Đồng thời cần lưu ý trong tệp `sim/generate_memfile.py` hiện vẫn còn lưu đường dẫn ghi tệp cũ (`C:\Users\nguye\.gemini\antigravity\scratch\arm_single_cycle\...`), do đó nếu chạy lại script sinh mã lệnh trên máy khác hoặc tại `D:\arm_single_cycle\`, cần cập nhật lại hai dòng `output_path` cho khớp với thư mục hiện hành.

## 5.2. Quy trình chạy mô phỏng ModelSim và tổng hợp trên Quartus Prime

**1. Tái lập mô phỏng trên ModelSim:**
- Bước 1: Mở phần mềm **ModelSim - Intel FPGA Starter Edition 2020.1**.
- Bước 2: Tại cửa sổ *Transcript*, kiểm tra hoặc chỉnh đường dẫn `cd D:/arm_single_cycle/sim` trong `sim/run_sim.do` phù hợp với vị trí lưu dự án, sau đó thực thi lệnh:
  ```tcl
  do D:/arm_single_cycle/sim/run_sim.do
  ```
- Bước 3: Hệ thống tự động tạo thư viện `work`, biên dịch 20 tệp `../src/*.sv` và `testbench.sv`, nạp cửa sổ *Wave* với đầy đủ nhóm tín hiệu và chạy đến khi dòng 63 của `testbench.sv` dừng ở mốc `175 ns` với thông báo `ALL TESTS PASSED!`. Nhấn phím `F` tại cửa sổ *Wave* để thu phóng toàn khung hình.

**2. Tái lập tổng hợp và phân tích định thời trên Quartus Prime:**
- Bước 1: Mở tệp dự án `quartus/arm_single_cycle.qpf` bằng **Intel Quartus Prime 20.1.0 Lite Edition**.
- Bước 2: Nhấn **Start Compilation** (`Ctrl + L`) để chạy tuần tự các bước *Analysis & Synthesis*, *Fitter*, *Assembler* và *Timing Analyzer*.
- Bước 3: Sau khi biên dịch xong, xem sơ đồ Netlist tại **Tools $\rightarrow$ Netlist Viewers $\rightarrow$ RTL Viewer**, xem bảng tài nguyên tại tab **Flow Summary** và thông số tần số cực đại tại mục **Timing Analyzer $\rightarrow$ Slow 1200mV 85C Model $\rightarrow$ Fmax Summary**.

## 5.3. Hướng dẫn lấy bổ sung hình ảnh chưa có trong kho lưu trữ

Đối với năm hình minh họa còn đánh dấu `[CHÈN HÌNH x.y: ...]` chưa có tệp ảnh sẵn trong `docs/images/`, người thực hiện có thể bổ sung đầy đủ chỉ trong vài phút bằng các thao tác liệt kê ở Bảng 5.2.

Bảng 5.2. Danh sách các hình ảnh cần chụp/vẽ bổ sung và thao tác thực hiện chi tiết

| Ký hiệu hình | Mô tả nội dung hình cần bổ sung | Thao tác lấy ảnh chi tiết trên công cụ |
| :---: | :--- | :--- |
| **Hình 1.1** | Sơ đồ phân bố trường 32-bit khuôn dạng mã lệnh ARMv4 (Data-processing, LDR/STR, Branch) | Dùng Microsoft Word (*Insert $\rightarrow$ Shapes*) hoặc công cụ draw.io/diagrams.net vẽ 3 thanh ngang chia đúng độ rộng bit: `[31:28] Cond`, `[27:26] Op`, `[25:20] Funct`, `[19:16] Rn`, `[15:12] Rd`, `[11:0]` (`Imm8` / `shamt5 + shtype + Rm` / `Imm12`), và thanh Branch `[23:0] imm24`. Lưu ảnh PNG hoặc vẽ trực tiếp trên Word. |
| **Hình 2.2** | Sơ đồ RTL Viewer chi tiết khối điều khiển `controller:c` | Trong Quartus Prime, mở **Tools $\rightarrow$ Netlist Viewers $\rightarrow$ RTL Viewer**. Nhấp vào dấu `+` của khối `arm:arm_core`, sau đó **nhấp đúp chuột trái** vào khối xanh `controller:c` ở góc phải. Phóng to vừa màn hình (bấm biểu tượng kính lúp/Fit Window) sao cho nhìn rõ `decode:dec` (`maindec`, `aludec`, `pclogic`) và `condlogic:cl` (`flagreg1`, `flagreg0`, `condcheck`, 3 cổng AND), rồi dùng *Windows Snipping Tool* (`Win + Shift + S`) chụp lại. |
| **Hình 2.3** | Sơ đồ RTL Viewer chi tiết khối Barrel Shifter `shifter:sh` | Tiếp tục từ giao diện RTL Viewer của `arm:arm_core` $\rightarrow$ mở rộng `datapath:dp` $\rightarrow$ **nhấp đúp chuột trái** vào khối `shifter:sh` ở phía trên cùng. Phóng to vừa màn hình để thấy rõ `Add0`, khối dịch, cột 32 cổng OR và cột 32 MUX bên phải rồi chụp bằng `Win + Shift + S`. |
| **Hình 2.4** | Sơ đồ RTL Viewer chi tiết khối `alu:alu_inst` | Từ giao diện RTL Viewer của `datapath:dp`, **nhấp đúp chuột trái** vào khối `alu:alu_inst`. Điều chỉnh thu phóng để nhìn rõ bộ MUX `condinvb`, hai bộ cộng `Add0`/`Add1`, mạch chọn phép toán và mạch sinh 4 cờ `N, Z, C, V` (`Equal0`, `carry`, `overflow~0/1/2`), sau đó chụp màn hình. |
| **Hình 4.4** | Ảnh chụp *Flow Summary* (sau *Fitter* 4.056 LEs) và *Slow 1200mV 85C Fmax Summary* ($44,38\text{ MHz}$) | Mở dự án `quartus/arm_single_cycle.qpf`, sau khi đã chạy **Start Compilation** thành công (bản 25/11/2026), mở tab **Compilation Report $\rightarrow$ Flow Summary** chụp nửa trên, sau đó mở cây thư mục bên trái tới **Timing Analyzer $\rightarrow$ Slow 1200mV 85C Model $\rightarrow$ Fmax Summary** để chụp bảng hiển thị `44.38 MHz` và ghép hai khung hoặc đặt cạnh nhau. |

*(Khuyến nghị thêm: Nếu muốn chèn ảnh minh họa trang bìa theo Phụ lục 01, có thể tải logo chính thức của Trường Đại học Công nghệ - ĐHQGHN từ cổng thông tin của Nhà trường và chèn vào vị trí Logo trên Trang bìa và Trang phụ bìa).*

## 5.4. Đề xuất hoàn thiện kiểm thử và phát triển phần cứng tiếp theo

Từ hiện trạng thiết kế và những giới hạn đã chỉ ra trong Chương 3 và Chương 4, bốn hướng nâng cấp cụ thể và thiết thực tiếp theo bao gồm:
1. **Mở rộng bộ kiểm thử ModelSim phủ kín toàn bộ RTL:** Bổ sung thêm các chuỗi lệnh kiểm thử vào `sim/generate_memfile.py` và `sim/testbench.sv` để kiểm chứng trực tiếp chế độ dịch `ASR` trên số âm (`bit 31 = 1`), chế độ xoay vòng `ROR` (kể cả biên `shamt = 0` và `shamt = 31`), lệnh `CMP` (xác minh `nowrite = 1` không làm biến đổi `Rd`), lệnh ghi thẳng vào `R15` qua `pclogic`, và trọn bộ 12 mã điều kiện còn lại (`NE`, `CS`, `CC`, `MI`, `PL`, `VS`, `VC`, `HI`, `LS`, `GE`, `LT`, `GT`, `LE`).
2. **Bổ sung tệp ràng buộc định thời `.sdc` và cấu hình chân trên DE10-Lite:** Tạo tệp `arm_single_cycle.sdc` khai báo chính xác xung nhịp hệ thống thực tế (ví dụ `25 MHz` chia từ bộ dao động `50 MHz` của DE10-Lite), bổ sung gán chân `set_location_assignment` cho `clk`, `reset` (nút nhấn) và xuất các bit trạng thái/địa chỉ kiểm tra ra 10 LED đỏ hoặc LED 7 đoạn để thực nghiệm trực tiếp trên bo mạch DE10-Lite.
3. **Tối ưu hóa bộ nhớ bằng khối nhớ nhúng M9K Block RAM:** Cải tiến cấu trúc giao tiếp bộ nhớ để `imem` và `dmem` suy diễn được vào các khối M9K chuyên dụng trên chip MAX 10 (thông qua đọc đồng bộ theo xung nhịp ở mô hình đa chu kỳ hoặc sử dụng cổng bộ nhớ IP ROM/RAM phù hợp), giúp giảm mạnh tiêu hao từ `2.473 Logic Cells` / `2.048 Flip-Flop` xuống mức tiêu thụ phần tử logic cực thấp.
4. **Nâng cấp vi kiến trúc lên Đường ống 5 tầng (5-Stage Pipeline) và ngoại vi robot:** Phân tách 5 pha (`IF`, `ID`, `EX`, `MEM`, `WB`) kèm các thanh ghi liên tầng và khối xử lý xung đột (*Hazard Unit* với *Forwarding* và *Stall*) để vượt ngưỡng $F_{max} = 44,38\text{ MHz}$ hiện tại; đồng thời bổ sung lệnh nhân cứng (`MUL`), giải mã xoay hằng số tức thời (`rot`), hỗ trợ offset âm trong `LDR`/`STR` và tích hợp bộ điều khiển ngoại vi PWM/UART/Encoder định hướng ứng dụng trong các hệ thống điều khiển nhúng ngành Kỹ thuật Robot.

---

<div align="center">

## KẾT LUẬN

</div>

Đồ án đã hoàn thành việc thiết kế, mô phỏng kiểm chứng chức năng và tổng hợp phần cứng bộ vi xử lý **ARM 32-bit kiến trúc đơn chu kỳ** ở mức chuyển giao thanh ghi (RTL) bằng ngôn ngữ SystemVerilog chuẩn IEEE 1800-2017, nhắm tới thiết bị FPGA Intel MAX 10 (`10M50DAF484C7G`). Các kết quả chính đạt được gồm:
1. **Về kiến trúc và mã nguồn phần cứng:** Xây dựng hoàn chỉnh hệ thống gồm 20 module phân cấp trong thư mục `src/`, vận hành theo mô hình Harvard với bộ nhớ lệnh `imem` ($64 \times 32\text{-bit}$) và bộ nhớ dữ liệu `dmem` ($64 \times 32\text{-bit}$) ánh xạ căn chỉnh 4 byte qua `a[7:2]`. Vi xử lý hỗ trợ 7 lệnh cơ bản (`ADD`, `SUB`, `AND`, `ORR`, `LDR`, `STR`, `B`) kèm giải mã lệnh so sánh `CMP`, tích hợp thành công khối mở rộng phần cứng **Barrel Shifter 32-bit** (4 chế độ `LSL`, `LSR`, `ASR`, `ROR` với bảo vệ `shamt == 0`) và khối kiểm tra **14 mã điều kiện thực thi chuẩn ARM** cùng cơ chế khóa an toàn bốn tín hiệu điều khiển qua cổng AND.
2. **Về mô phỏng chức năng trên ModelSim:** Xây dựng kịch bản kiểm thử hợp ngữ 21 lệnh (`memfile.dat`) và `testbench.sv` tự động giám sát theo sườn xuống xung nhịp. Kết quả mô phỏng xác thực vi xử lý thực thi chính xác các phép toán số học/logic, tiền dịch `LSL`/`LSR`, cập nhật cờ `SUBS`, điều phối rẽ nhánh `BEQ` (chặn nhảy khi $Z=0$ và thực hiện nhảy khi $Z=1$), đọc/ghi bộ nhớ `STR`/`LDR`, hoàn thành và tự động báo **ALL TESTS PASSED** tại **chu kỳ thứ 16 (mốc `175 ns`)**.
3. **Về tổng hợp và định thời trên Intel Quartus Prime:** Thiết kế biên dịch thành công trên Intel Quartus Prime 20.1.0 với **0 lỗi** và **0 chốt ngoài ý muốn (0 Latches)**, tiêu thụ **4.056 / 49.760 phần tử logic (`8%`)**, `2.561` thanh ghi và `67` chân I/O sau bước *Fitter*, đạt tần số cực đại đo bởi *Timing Analyzer* là **$44,38\text{ MHz}$** ở điều kiện `Slow 1200mV 85C` và đạt chuẩn *Hold Time* trên tất cả các điều kiện PVT.
4. **Đánh giá trung thực các giới hạn:** Thiết kế hiện tại vẫn còn một số chức năng chưa được kiểm thử trực tiếp trên testbench (`ASR`, `ROR`, `CMP`, ghi `R15` và 12 mã điều kiện mở rộng), bộ nhớ `dmem` chưa tối ưu sang M9K Block RAM do đọc bất đồng bộ trong đơn chu kỳ, và dự án chưa thiết lập tệp `.sdc` cũng như chưa gán chân để nạp thử nghiệm trên bo mạch thực tế DE10-Lite. Những hạn chế này đã được phân tích rõ ràng để làm cơ sở trực tiếp cho các bước mở rộng tiếp theo.
---

<div align="center">

## PHỤ LỤC

</div>

### Phụ lục A. Nội dung tệp mã máy kiểm thử (`sim/memfile.dat`)

```text
e0400000
e2802005
e280300c
e2437009
e1874002
e0035004
e0855004
e0806102
e08060a3
e0558002
0a000006
e2588006
0a000000
ea000003
e5804054
e5909054
e5809058
eafffffe
e2801063
e5801054
eafffffe
```

### Phụ lục B. Toàn văn mã nguồn SystemVerilog và tệp cấu hình hệ thống

*(Toàn bộ mã nguồn dưới đây được trích xuất nguyên văn từ nhánh `main` của kho lưu trữ `DkaRobotEngineer/arm-32bit-single-cycle-processor-`)*

#### Phụ lục B.1. Module mức đỉnh kết nối lõi xử lý ARM với bộ nhớ lệnh và bộ nhớ dữ liệu (`src/top.sv`)

```systemverilog
// ============================================================================
// Module: top.sv
// Description: Mạch mức đỉnh (Top-level System) kết nối lõi vi xử lý ARM
//              với Bộ nhớ lệnh (imem) và Bộ nhớ dữ liệu (dmem)
// ============================================================================
module top (
    input  logic        clk, reset,
    output logic [31:0] writedata, dataadr,
    output logic        memwrite
);

    logic [31:0] pc, instr, readdata;

    // Lõi vi xử lý ARM
    arm arm_core (
        .clk       (clk),
        .reset     (reset),
        .pc        (pc),
        .instr     (instr),
        .memwrite  (memwrite),
        .aluresult (dataadr),
        .writedata (writedata),
        .readdata  (readdata)
    );

    // Bộ nhớ lệnh ROM
    imem imem_inst (
        .a  (pc),
        .rd (instr)
    );

    // Bộ nhớ dữ liệu RAM
    dmem dmem_inst (
        .clk (clk),
        .we  (memwrite),
        .a   (dataadr),
        .wd  (writedata),
        .rd  (readdata)
    );

endmodule
```

#### Phụ lục B.2. Module lõi vi xử lý ARM kết hợp Khối điều khiển và Đường truyền dữ liệu (`src/arm.sv`)

```systemverilog
// ============================================================================
// Module: arm.sv
// Description: Lõi vi xử lý ARM 32-bit đơn chu kỳ (ARM Single-Cycle Core)
//              Kết hợp Control Unit (controller) và Datapath (datapath)
// ============================================================================
module arm (
    input  logic        clk, reset,
    output logic [31:0] pc,
    input  logic [31:0] instr,
    output logic        memwrite,
    output logic [31:0] aluresult, writedata,
    input  logic [31:0] readdata
);

    logic [1:0] regsrc, immsrc, alucontrol;
    logic       regwrite, alusrc, memtoreg, pcsrc;
    logic [3:0] aluflags;

    // Khối điều khiển trung tâm
    controller c (
        .clk        (clk),
        .reset      (reset),
        .instr      (instr[31:12]),
        .aluflags   (aluflags),
        .regsrc     (regsrc),
        .regwrite   (regwrite),
        .immsrc     (immsrc),
        .alusrc     (alusrc),
        .alucontrol (alucontrol),
        .memwrite   (memwrite),
        .memtoreg   (memtoreg),
        .pcsrc      (pcsrc)
    );

    // Khối đường truyền dữ liệu
    datapath dp (
        .clk        (clk),
        .reset      (reset),
        .regsrc     (regsrc),
        .regwrite   (regwrite),
        .immsrc     (immsrc),
        .alusrc     (alusrc),
        .alucontrol (alucontrol),
        .memtoreg   (memtoreg),
        .pcsrc      (pcsrc),
        .instr      (instr),
        .readdata   (readdata),
        .pc         (pc),
        .aluresult  (aluresult),
        .writedata  (writedata),
        .aluflags   (aluflags)
    );

endmodule
```

#### Phụ lục B.3. Module Khối điều khiển trung tâm (Control Unit) (`src/controller.sv`)

```systemverilog
// ============================================================================
// Module: controller.sv
// Description: Bộ điều khiển trung tâm (Control Unit) cho Single-Cycle ARM
//              Bao gồm Decode (giải mã lệnh) và CondLogic (xử lý cờ và điều kiện)
// ============================================================================
module controller (
    input  logic        clk, reset,
    input  logic [31:12] instr,
    input  logic [3:0]  aluflags,
    output logic [1:0]  regsrc,
    output logic        regwrite,
    output logic [1:0]  immsrc,
    output logic        alusrc,
    output logic [1:0]  alucontrol,
    output logic        memwrite,
    output logic        memtoreg,
    output logic        pcsrc
);

    logic [1:0] flagw;
    logic       pcs, regw, memw;

    // Khối giải mã lệnh
    decode dec (
        .op         (instr[27:26]),
        .funct      (instr[25:20]),
        .rd         (instr[15:12]),
        .flagw      (flagw),
        .pcs        (pcs),
        .regw       (regw),
        .memw       (memw),
        .memtoreg   (memtoreg),
        .alusrc     (alusrc),
        .immsrc     (immsrc),
        .regsrc     (regsrc),
        .alucontrol (alucontrol)
    );

    // Khối logic điều kiện và cờ trạng thái
    condlogic cl (
        .clk        (clk),
        .reset      (reset),
        .cond       (instr[31:28]),
        .aluflags   (aluflags),
        .flagw      (flagw),
        .pcs        (pcs),
        .regw       (regw),
        .memw       (memw),
        .pcsrc      (pcsrc),
        .regwrite   (regwrite),
        .memwrite   (memwrite)
    );

endmodule
```

#### Phụ lục B.4. Module khối giải mã lệnh tổ hợp (`src/decode.sv`)

```systemverilog
// ============================================================================
// Module: decode.sv
// Description: Khối giải mã tổ hợp bao gồm Main Decoder, ALU Decoder và PC Logic
// ============================================================================
module decode (
    input  logic [1:0] op,
    input  logic [5:0] funct,
    input  logic [3:0] rd,
    output logic [1:0] flagw,
    output logic       pcs,
    output logic       regw,
    output logic       memw,
    output logic       memtoreg,
    output logic       alusrc,
    output logic [1:0] immsrc,
    output logic [1:0] regsrc,
    output logic [1:0] alucontrol
);

    logic branch, aluop, regw_main, nowrite;

    // Khối giải mã chính
    maindec md (
        .op       (op),
        .funct5   (funct[5]),
        .funct0   (funct[0]),
        .branch   (branch),
        .memtoreg (memtoreg),
        .memw     (memw),
        .alusrc   (alusrc),
        .immsrc   (immsrc),
        .regw     (regw_main),
        .regsrc   (regsrc),
        .aluop    (aluop)
    );

    // Khối giải mã ALU
    aludec ad (
        .aluop      (aluop),
        .funct4_1   (funct[4:1]),
        .funct0     (funct[0]),
        .alucontrol (alucontrol),
        .flagw      (flagw),
        .nowrite    (nowrite)
    );

    // Nếu lệnh là CMP (nowrite = 1) thì cấm ghi vào thanh ghi
    assign regw = regw_main & ~nowrite;

    // Khối xác định cập nhật Program Counter (PC)
    pclogic pcl (
        .rd     (rd),
        .branch (branch),
        .regw   (regw),
        .pcs    (pcs)
    );

endmodule
```

#### Phụ lục B.5. Module bộ giải mã chính (Main Decoder) (`src/maindec.sv`)

```systemverilog
// ============================================================================
// Module: maindec.sv
// Description: Khối giải mã chính (Main Decoder)
//              Giải mã các trường Op, Funct[5], Funct[0] thành các tín hiệu điều khiển datapath
// ============================================================================
module maindec (
    input  logic [1:0] op,
    input  logic       funct5, // Bit I
    input  logic       funct0, // Bit S (cho DP) hoặc L (cho LDR/STR)
    output logic       branch,
    output logic       memtoreg,
    output logic       memw,
    output logic       alusrc,
    output logic [1:0] immsrc,
    output logic       regw,
    output logic [1:0] regsrc,
    output logic       aluop
);

    logic [9:0] controls;

    assign {branch, memtoreg, memw, alusrc, immsrc, regw, regsrc, aluop} = controls;

    always_comb begin
        case (op)
            // 00: Data-processing
            2'b00: begin
                if (funct5)
                    // DP Immediate (ADD, SUB, AND, ORR với toán hạng tức thời)
                    controls = 10'b0_0_0_1_00_1_00_1;
                else
                    // DP Register (ADD, SUB, AND, ORR với toán hạng thanh ghi)
                    controls = 10'b0_0_0_0_00_1_00_1;
            end

            // 01: Memory (LDR, STR)
            2'b01: begin
                if (funct0)
                    // LDR: Nạp từ bộ nhớ vào thanh ghi
                    controls = 10'b0_1_0_1_01_1_00_0;
                else
                    // STR: Lưu từ thanh ghi ra bộ nhớ
                    controls = 10'b0_0_1_1_01_0_10_0;
            end

            // 10: Branch (B)
            2'b10: begin
                controls = 10'b1_0_0_1_10_0_01_0;
            end

            // Mặc định cho các opcode chưa hỗ trợ
            default: begin
                controls = 10'b0_0_0_0_00_0_00_0;
            end
        endcase
    end

endmodule
```

#### Phụ lục B.6. Module bộ giải mã phép toán ALU và tín hiệu cờ (ALU Decoder) (`src/aludec.sv`)

```systemverilog
// ============================================================================
// Module: aludec.sv
// Description: Khối giải mã ALU (ALU Decoder)
//              Xác định mã điều khiển ALUControl và các tín hiệu FlagW, NoWrite
// ============================================================================
module aludec (
    input  logic       aluop,
    input  logic [4:1] funct4_1, // Trường mã lệnh thao tác (cmd)
    input  logic       funct0,   // Bit S (Set condition flags)
    output logic [1:0] alucontrol,
    output logic [1:0] flagw,
    output logic       nowrite   // 1 cho lệnh so sánh (CMP) - không ghi thanh ghi
);

    always_comb begin
        if (~aluop) begin
            // Các lệnh không phải Data-processing (LDR, STR, B) dùng ALU để cộng địa chỉ
            alucontrol = 2'b00; // ADD
            flagw      = 2'b00;
            nowrite    = 1'b0;
        end else begin
            case (funct4_1)
                4'b0100: begin // ADD / ADDS
                    alucontrol = 2'b00;
                    flagw      = {funct0, funct0}; // Cập nhật NZCV nếu S=1
                    nowrite    = 1'b0;
                end
                4'b0010: begin // SUB / SUBS
                    alucontrol = 2'b01;
                    flagw      = {funct0, funct0}; // Cập nhật NZCV nếu S=1
                    nowrite    = 1'b0;
                end
                4'b0000: begin // AND / ANDS
                    alucontrol = 2'b10;
                    flagw      = {funct0, 1'b0};   // Chỉ cập nhật NZ nếu S=1
                    nowrite    = 1'b0;
                end
                4'b1100: begin // ORR / ORRS
                    alucontrol = 2'b11;
                    flagw      = {funct0, 1'b0};   // Chỉ cập nhật NZ nếu S=1
                    nowrite    = 1'b0;
                end
                4'b1010: begin // CMP (So sánh không ghi kết quả)
                    alucontrol = 2'b01;            // Thực hiện phép trừ A - B
                    flagw      = 2'b11;            // Luôn cập nhật đầy đủ NZCV
                    nowrite    = 1'b1;            // Không ghi thanh ghi đích
                end
                default: begin
                    alucontrol = 2'b00;
                    flagw      = 2'b00;
                    nowrite    = 1'b0;
                end
            endcase
        end
    end

endmodule
```

#### Phụ lục B.7. Module logic cập nhật bộ đếm chương trình (PC Logic) (`src/pclogic.sv`)

```systemverilog
// ============================================================================
// Module: pclogic.sv
// Description: Khối logic xác định xem PC có bị thay đổi (PCS) hay không
//              PCS = 1 nếu là lệnh Branch hoặc nếu đích ghi (Rd) là R15 và có ghi thanh ghi.
// ============================================================================
module pclogic (
    input  logic [3:0] rd,
    input  logic       branch,
    input  logic       regw,
    output logic       pcs
);

    assign pcs = ((rd == 4'b1111) & regw) | branch;

endmodule
```

#### Phụ lục B.8. Module quản lý thanh ghi cờ và khóa tín hiệu điều khiển (`src/condlogic.sv`)

```systemverilog
// ============================================================================
// Module: condlogic.sv
// Description: Khối logic điều kiện (Conditional Logic)
//              Lưu trữ cờ trạng thái NZCV trong thanh ghi cờ và chặn (gate)
//              các tín hiệu ghi nếu lệnh không thỏa mãn điều kiện thực thi.
// ============================================================================
module condlogic (
    input  logic       clk, reset,
    input  logic [3:0] cond,
    input  logic [3:0] aluflags,
    input  logic [1:0] flagw,
    input  logic       pcs, regw, memw,
    output logic       pcsrc, regwrite, memwrite
);

    logic [1:0] flagwrite;
    logic [3:0] flags;
    logic       condex;

    // Kiểm tra điều kiện thực thi
    condcheck cc (
        .cond   (cond),
        .flags  (flags),
        .condex (condex)
    );

    // Cờ trạng thái chỉ được cập nhật khi lệnh thỏa điều kiện thực thi
    assign flagwrite = flagw & {2{condex}};

    // Thanh ghi lưu cờ N, Z (flags[3:2]) - cập nhật bởi cả ADD, SUB, AND, ORR
    flopenr #(2) flagreg1 (
        .clk   (clk),
        .reset (reset),
        .en    (flagwrite[1]),
        .d     (aluflags[3:2]),
        .q     (flags[3:2])
    );

    // Thanh ghi lưu cờ C, V (flags[1:0]) - chỉ cập nhật bởi ADD, SUB
    flopenr #(2) flagreg0 (
        .clk   (clk),
        .reset (reset),
        .en    (flagwrite[0]),
        .d     (aluflags[1:0]),
        .q     (flags[1:0])
    );

    // Chặn các tác động ghi trạng thái hệ thống nếu không thỏa điều kiện
    assign pcsrc    = pcs & condex;
    assign regwrite = regw & condex;
    assign memwrite = memw & condex;

endmodule
```

#### Phụ lục B.9. Module kiểm tra 14 mã điều kiện thực thi chuẩn ARM (`src/condcheck.sv`)

```systemverilog
// ============================================================================
// Module: condcheck.sv
// Description: Giải mã toàn bộ 14 mã điều kiện thực thi (Condition Execution) của ARM
// Inputs:
//   - cond: Trường mã điều kiện 4-bit (Instr[31:28])
//   - flags: 4 cờ trạng thái hiện thời {N, Z, C, V}
// Output:
//   - condex: 1 nếu thỏa mãn điều kiện thực thi, 0 nếu bỏ qua lệnh
// ============================================================================
module condcheck (
    input  logic [3:0] cond,
    input  logic [3:0] flags, // {N, Z, C, V}
    output logic       condex
);

    logic neg, zero, carry, overflow, ge;

    assign {neg, zero, carry, overflow} = flags;
    assign ge = (neg == overflow);

    always_comb begin
        case (cond)
            4'b0000: condex = zero;                     // EQ: Bằng nhau (Zero set)
            4'b0001: condex = ~zero;                    // NE: Khác nhau (Zero clear)
            4'b0010: condex = carry;                    // CS / HS: Cờ nhớ bật (Unsigned Higher or Same)
            4'b0011: condex = ~carry;                   // CC / LO: Cờ nhớ tắt (Unsigned Lower)
            4'b0100: condex = neg;                      // MI: Âm (Negative set)
            4'b0101: condex = ~neg;                     // PL: Dương hoặc 0 (Negative clear)
            4'b0110: condex = overflow;                 // VS: Tràn (Overflow set)
            4'b0111: condex = ~overflow;                // VC: Không tràn (Overflow clear)
            4'b1000: condex = carry & ~zero;            // HI: Lớn hơn không dấu (Unsigned Higher)
            4'b1001: condex = ~carry | zero;            // LS: Nhỏ hơn hoặc bằng không dấu
            4'b1010: condex = ge;                       // GE: Lớn hơn hoặc bằng có dấu
            4'b1011: condex = ~ge;                      // LT: Nhỏ hơn có dấu
            4'b1100: condex = ~zero & ge;               // GT: Lớn hơn có dấu
            4'b1101: condex = zero | ~ge;               // LE: Nhỏ hơn hoặc bằng có dấu
            4'b1110: condex = 1'b1;                     // AL: Luôn luôn thực thi (Always)
            default: condex = 1'b0;                     // 4'b1111: Dự phòng / không xác định
        endcase
    end

endmodule
```

#### Phụ lục B.10. Module đường truyền dữ liệu 32-bit tích hợp Barrel Shifter (`src/datapath.sv`)

```systemverilog
// ============================================================================
// Module: datapath.sv
// Description: Đường truyền dữ liệu (Datapath) 32-bit cho Single-Cycle ARM
//              Đã tích hợp khối Barrel Shifter mở rộng ở ngõ ra RD2
// ============================================================================
module datapath (
    input  logic        clk, reset,
    input  logic [1:0]  regsrc,
    input  logic        regwrite,
    input  logic [1:0]  immsrc,
    input  logic        alusrc,
    input  logic [1:0]  alucontrol,
    input  logic        memtoreg,
    input  logic        pcsrc,
    input  logic [31:0] instr,
    input  logic [31:0] readdata,
    output logic [31:0] pc,
    output logic [31:0] aluresult,
    output logic [31:0] writedata,
    output logic [3:0]  aluflags
);

    logic [31:0] pcnext, pcplus4, pcplus8;
    logic [31:0] extimm, rd1, rd2, shifted_rd2, srcb, result;
    logic [3:0]  ra1, ra2;

    // --- 1. Khối cập nhật con trỏ lệnh PC ---
    // Chọn PC tiếp theo: PC+4 (tuần tự) hoặc Result (nhảy B hoặc ghi trực tiếp R15)
    mux2 #(32) pcmux (
        .d0 (pcplus4),
        .d1 (result),
        .s  (pcsrc),
        .y  (pcnext)
    );

    flopr #(32) pcreg (
        .clk   (clk),
        .reset (reset),
        .d     (pcnext),
        .q     (pc)
    );

    adder #(32) pcadd4 (
        .a (pc),
        .b (32'd4),
        .y (pcplus4)
    );

    adder #(32) pcadd8 (
        .a (pcplus4),
        .b (32'd4),
        .y (pcplus8)
    );

    // --- 2. Khối tệp thanh ghi (Register File) ---
    // Mux chọn địa chỉ đọc cổng 1: Rn (Instr[19:16]) hoặc R15 (4'b1111 cho lệnh B)
    mux2 #(4) ra1mux (
        .d0 (instr[19:16]),
        .d1 (4'b1111),
        .s  (regsrc[0]),
        .y  (ra1)
    );

    // Mux chọn địa chỉ đọc cổng 2: Rm (Instr[3:0]) hoặc Rd (Instr[15:12] cho lệnh STR)
    mux2 #(4) ra2mux (
        .d0 (instr[3:0]),
        .d1 (instr[15:12]),
        .s  (regsrc[1]),
        .y  (ra2)
    );

    regfile rf (
        .clk   (clk),
        .reset (reset),
        .we3   (regwrite),
        .ra1   (ra1),
        .ra2   (ra2),
        .wa3   (instr[15:12]),
        .wd3   (result),
        .r15   (pcplus8),
        .rd1   (rd1),
        .rd2   (rd2)
    );

    // Dữ liệu ghi ra bộ nhớ Data Memory là RD2 nguyên bản (trước khi dịch)
    assign writedata = rd2;

    // --- 3. Khối mở rộng Barrel Shifter ---
    // Dịch toán hạng RD2 theo số bit Instr[11:7] và kiểu dịch Instr[6:5]
    shifter sh (
        .a      (rd2),
        .shamt  (instr[11:7]),
        .shtype (instr[6:5]),
        .y      (shifted_rd2)
    );

    // --- 4. Khối mở rộng hằng số tức thời (Extend Unit) ---
    extend ext (
        .instr  (instr[23:0]),
        .immsrc (immsrc),
        .extimm (extimm)
    );

    // Mux chọn toán hạng B cho ALU: giá trị dịch (shifted_rd2) hoặc hằng số tức thời (extimm)
    mux2 #(32) srcbmux (
        .d0 (shifted_rd2),
        .d1 (extimm),
        .s  (alusrc),
        .y  (srcb)
    );

    // --- 5. Khối số học & logic (ALU) ---
    alu alu_inst (
        .a          (rd1),
        .b          (srcb),
        .alucontrol (alucontrol),
        .result     (aluresult),
        .flags      (aluflags)
    );

    // --- 6. Mux chọn kết quả ghi ngược về thanh ghi (Writeback) ---
    // Chọn giữa kết quả tính toán ALU và dữ liệu nạp từ bộ nhớ RAM
    mux2 #(32) resmux (
        .d0 (aluresult),
        .d1 (readdata),
        .s  (memtoreg),
        .y  (result)
    );

endmodule
```

#### Phụ lục B.11. Module tệp thanh ghi 15 thanh ghi R0–R14 và cổng đọc R15 (`src/regfile.sv`)

```systemverilog
// ============================================================================
// Module: regfile.sv
// Description: Tep thanh ghi ARM (ARM Register File) gom 15 thanh ghi R0-R14
//              Thanh ghi R15 (PC) la thanh ghi dac biet, khi doc tra ve PC+8
// ============================================================================
module regfile (
    input  logic        clk,
    input  logic        reset,
    input  logic        we3,
    input  logic [3:0]  ra1, ra2, wa3,
    input  logic [31:0] wd3, r15,
    output logic [31:0] rd1, rd2
);

    logic [31:0] rf [14:0];

    // Ghi dong bo theo suon duong xung nhip CLK hoac Reset ve 0
    always_ff @(posedge clk, posedge reset) begin
        if (reset) begin
            for (int i = 0; i < 15; i++) begin
                rf[i] <= 32'd0;
            end
        end else if (we3) begin
            // Chi ghi vao R0-R14; viec ghi R15 do PC logic xu ly
            if (wa3 != 4'b1111) begin
                rf[wa3] <= wd3;
            end
        end
    end

    // Doc to hop (Asynchronous read): Neu doc R15 tra ve PC+8
    assign rd1 = (ra1 == 4'b1111) ? r15 : rf[ra1];
    assign rd2 = (ra2 == 4'b1111) ? r15 : rf[ra2];

endmodule
```

#### Phụ lục B.12. Module khối dịch bit phần cứng Barrel Shifter 32-bit (`src/shifter.sv`)

```systemverilog
// ============================================================================
// Module: shifter.sv
// Description: Khối Barrel Shifter 32-bit mở rộng cho vi xử lý ARM
//              Hỗ trợ 4 chế độ dịch: LSL, LSR, ASR, ROR
// Inputs:
//   - a: Toán hạng cần dịch (32-bit từ RD2)
//   - shamt: Số bit cần dịch (5-bit từ Instr[11:7], giá trị 0-31)
//   - shtype: Loại phép dịch (2-bit từ Instr[6:5])
//       00: LSL (Logical Shift Left)
//       01: LSR (Logical Shift Right)
//       10: ASR (Arithmetic Shift Right - giữ dấu)
//       11: ROR (Rotate Right - xoay phải)
// Outputs:
//   - y: Kết quả sau khi dịch (32-bit)
// ============================================================================
module shifter (
    input  logic [31:0] a,
    input  logic [4:0]  shamt,
    input  logic [1:0]  shtype,
    output logic [31:0] y
);

    always_comb begin
        case (shtype)
            2'b00: y = a << shamt;                           // LSL: Dịch trái logic
            2'b01: y = a >> shamt;                           // LSR: Dịch phải logic (chèn 0)
            2'b10: y = $signed(a) >>> shamt;                 // ASR: Dịch phải số học (bảo toàn bit dấu)
            2'b11: y = (shamt == 5'd0) ? a :                 // ROR: Xoay vòng phải
                       ((a >> shamt) | (a << (32 - shamt)));
            default: y = a;
        endcase
    end

endmodule
```

#### Phụ lục B.13. Module đơn vị số học và logic ALU 32-bit kèm 4 cờ NZCV (`src/alu.sv`)

```systemverilog
// ============================================================================
// Module: alu.sv
// Description: Khối số học & logic (ALU) 32-bit theo chuẩn ARM Architecture
// Chức năng:
//   - alucontrol = 00: ADD (Cộng: a + b)
//   - alucontrol = 01: SUB (Trừ: a - b = a + ~b + 1)
//   - alucontrol = 10: AND (Và logic: a & b)
//   - alucontrol = 11: ORR (Hoặc logic: a | b)
// Cờ trạng thái (flags):
//   - flags[3] = N (Negative: bit dấu của kết quả)
//   - flags[2] = Z (Zero: kết quả bằng 0)
//   - flags[1] = C (Carry: cờ nhớ khi cộng / mượn khi trừ - Cout của bộ cộng)
//   - flags[0] = V (oVerflow: tràn số có dấu)
// ============================================================================
module alu (
    input  logic [31:0] a,
    input  logic [31:0] b,
    input  logic [1:0]  alucontrol,
    output logic [31:0] result,
    output logic [3:0]  flags // {N, Z, C, V}
);

    logic [31:0] condinvb;
    logic [32:0] sum;
    logic        neg, zero, carry, overflow;

    // Đảo b nếu là phép trừ (alucontrol[0] == 1)
    assign condinvb = alucontrol[0] ? ~b : b;
    // Bộ cộng 33-bit để bắt chính xác Carry-out (bit thứ 32)
    assign sum      = {1'b0, a} + {1'b0, condinvb} + {32'b0, alucontrol[0]};

    // Chọn kết quả phép toán
    always_comb begin
        case (alucontrol)
            2'b00: result = sum[31:0]; // ADD
            2'b01: result = sum[31:0]; // SUB
            2'b10: result = a & b;     // AND
            2'b11: result = a | b;     // ORR
            default: result = 32'bx;
        endcase
    end

    // Tính toán 4 cờ trạng thái theo chuẩn ARM
    assign neg      = result[31];
    assign zero     = (result == 32'b0);
    // Cờ Carry: chỉ tính cho phép ADD/SUB (~alucontrol[1])
    assign carry    = ~alucontrol[1] & sum[32];
    // Cờ Overflow: tràn khi cộng 2 số cùng dấu ra trái dấu, hoặc trừ 2 số trái dấu ra kết quả sai dấu
    assign overflow = ~alucontrol[1] & ~(a[31] ^ b[31] ^ alucontrol[0]) & (a[31] ^ sum[31]);

    assign flags = {neg, zero, carry, overflow};

endmodule
```

#### Phụ lục B.14. Module mở rộng hằng số tức thời 8/12/24-bit lên 32-bit (`src/extend.sv`)

```systemverilog
// ============================================================================
// Module: extend.sv
// Description: Khối mở rộng hằng số tức thời (Extend Unit) 24-bit -> 32-bit
// Các chế độ:
//   - immsrc = 00: Lệnh Data-processing Immediate (mở rộng zero 8-bit Instr[7:0])
//   - immsrc = 01: Lệnh Memory LDR/STR (mở rộng zero 12-bit Instr[11:0])
//   - immsrc = 10: Lệnh Branch B (mở rộng có dấu 24-bit Instr[23:0] và dịch trái 2 bit)
// ============================================================================
module extend (
    input  logic [23:0] instr,
    input  logic [1:0]  immsrc,
    output logic [31:0] extimm
);

    always_comb begin
        case (immsrc)
            2'b00:   extimm = {24'b0, instr[7:0]};
            2'b01:   extimm = {20'b0, instr[11:0]};
            2'b10:   extimm = {{6{instr[23]}}, instr[23:0], 2'b00};
            default: extimm = 32'bx;
        endcase
    end

endmodule
```

#### Phụ lục B.15. Module bộ cộng tham số hóa (`src/adder.sv`)

```systemverilog
// ============================================================================
// Module: adder.sv
// Description: Bộ cộng tham số hóa (Parameterized Adder)
// ============================================================================
module adder #(parameter WIDTH = 32) (
    input  logic [WIDTH-1:0] a, b,
    output logic [WIDTH-1:0] y
);
    assign y = a + b;
endmodule
```

#### Phụ lục B.16. Module bộ dồn kênh 2 sang 1 tham số hóa (`src/mux2.sv`)

```systemverilog
// ============================================================================
// Module: mux2.sv
// Description: Bộ dồn kênh 2 sang 1 tham số hóa (Parameterized 2-to-1 Multiplexer)
// ============================================================================
module mux2 #(parameter WIDTH = 32) (
    input  logic [WIDTH-1:0] d0, d1,
    input  logic             s,
    output logic [WIDTH-1:0] y
);
    assign y = s ? d1 : d0;
endmodule
```

#### Phụ lục B.17. Module D-Flip-Flop có reset bất đồng bộ mức cao (`src/flopr.sv`)

```systemverilog
// ============================================================================
// Module: flopr.sv
// Description: D-Flip-Flop tham số hóa có Reset bất đồng bộ mức cao
// ============================================================================
module flopr #(parameter WIDTH = 32) (
    input  logic             clk, reset,
    input  logic [WIDTH-1:0] d,
    output logic [WIDTH-1:0] q
);
    always_ff @(posedge clk, posedge reset) begin
        if (reset) q <= '0;
        else       q <= d;
    end
endmodule
```

#### Phụ lục B.18. Module D-Flip-Flop có tín hiệu cho phép và reset bất đồng bộ (`src/flopenr.sv`)

```systemverilog
// ============================================================================
// Module: flopenr.sv
// Description: D-Flip-Flop tham số hóa có tín hiệu Enable và Reset bất đồng bộ
// ============================================================================
module flopenr #(parameter WIDTH = 32) (
    input  logic             clk, reset,
    input  logic             en,
    input  logic [WIDTH-1:0] d,
    output logic [WIDTH-1:0] q
);
    always_ff @(posedge clk, posedge reset) begin
        if (reset)   q <= '0;
        else if (en) q <= d;
    end
endmodule
```

#### Phụ lục B.19. Module bộ nhớ lệnh ROM 64 từ x 32-bit (`src/imem.sv`)

```systemverilog
// ============================================================================
// Module: imem.sv
// Description: Bo nho lenh (Instruction Memory ROM) 64 tu x 32-bit
//              Cung cap san chuong trinh test ARM va ho tro nap them tu memfile.dat
// ============================================================================
module imem (
    input  logic [31:0] a,
    output logic [31:0] rd
);

    logic [31:0] RAM [63:0];

    initial begin
        // Khoi tao mac dinh toan bo bo nho bang 0
        for (int i = 0; i < 64; i++) begin
            RAM[i] = 32'd0;
        end

        // Nap san chuong trinh hop ngu kiem thu phong truong hop khong tim thay file ngoai
        RAM[0]  = 32'he0400000; // 0x00: SUB R0, R0, R0
        RAM[1]  = 32'he2802005; // 0x04: ADD R2, R0, #5
        RAM[2]  = 32'he280300c; // 0x08: ADD R3, R0, #12
        RAM[3]  = 32'he2437009; // 0x0C: SUB R7, R3, #9
        RAM[4]  = 32'he1874002; // 0x10: ORR R4, R7, R2
        RAM[5]  = 32'he0035004; // 0x14: AND R5, R3, R4
        RAM[6]  = 32'he0855004; // 0x18: ADD R5, R5, R4
        RAM[7]  = 32'he0806102; // 0x1C: ADD R6, R0, R2, LSL #2
        RAM[8]  = 32'he08060a3; // 0x20: ADD R6, R0, R3, LSR #1
        RAM[9]  = 32'he0558002; // 0x24: SUBS R8, R5, R2
        RAM[10] = 32'h0a000006; // 0x28: BEQ end_fail (0x48)
        RAM[11] = 32'he2588006; // 0x2C: SUBS R8, R8, #6
        RAM[12] = 32'h0a000000; // 0x30: BEQ pass_lbl (0x38)
        RAM[13] = 32'hea000003; // 0x34: B end_fail (0x48)
        RAM[14] = 32'he5804054; // 0x38: STR R4, [R0, #84]
        RAM[15] = 32'he5909054; // 0x3C: LDR R9, [R0, #84]
        RAM[16] = 32'he5809058; // 0x40: STR R9, [R0, #88]
        RAM[17] = 32'heafffffe; // 0x44: B 0x44 (loop)
        RAM[18] = 32'he2801063; // 0x48: ADD R1, R0, #99
        RAM[19] = 32'he5801054; // 0x4C: STR R1, [R0, #84]
        RAM[20] = 32'heafffffe; // 0x50: B 0x50 (loop)

        // Nap ghi de neu co file memfile.dat tai thu muc chay mo phong
        $readmemh("memfile.dat", RAM);
    end

    // Doc to hop (Word-aligned address a[7:2])
    assign rd = RAM[a[7:2]];

endmodule
```

#### Phụ lục B.20. Module bộ nhớ dữ liệu RAM 64 từ x 32-bit (`src/dmem.sv`)

```systemverilog
// ============================================================================
// Module: dmem.sv
// Description: Bo nho du lieu (Data Memory RAM) 64 tu x 32-bit
//              Ghi dong bo theo canh xung nhip CLK, doc to hop (Single-Cycle)
// ============================================================================
module dmem (
    input  logic        clk, we,
    input  logic [31:0] a, wd,
    output logic [31:0] rd
);

    logic [31:0] RAM [63:0];

    initial begin
        for (int i = 0; i < 64; i++) begin
            RAM[i] = 32'd0;
        end
    end

    // Doc to hop (Word-aligned address a[7:2])
    assign rd = RAM[a[7:2]];

    // Ghi dong bo (Dung always de tuong thich voi khoi initial theo chuan SystemVerilog)
    always @(posedge clk) begin
        if (we) begin
            RAM[a[7:2]] <= wd;
        end
    end

endmodule
```

#### Phụ lục B.21. Module kiểm thử tự động Self-checking Testbench (`sim/testbench.sv`)

```systemverilog
// ============================================================================
// Module: testbench.sv
// Description: Self-checking Testbench cho bo xu ly ARM Single-Cycle 32-bit
//              Tu dong kiem tra cac phep tinh so hoc, logic, dich bit Shifter,
//              re nhanh co dieu kien, doc/ghi bo nho va in ket qua PASS/FAIL.
// ============================================================================
`timescale 1ns / 1ps

module testbench ();

    logic        clk;
    logic        reset;
    logic [31:0] writedata, dataadr;
    logic        memwrite;
    integer      cycle_count;
    bit          test_passed;

    // Khoi tao mach muc dinh
    top dut (
        .clk       (clk),
        .reset     (reset),
        .writedata (writedata),
        .dataadr   (dataadr),
        .memwrite  (memwrite)
    );

    // Tao xung nhan Clock chu ky 10ns (f = 100 MHz)
    always begin
        clk = 1'b1; #5;
        clk = 1'b0; #5;
    end

    // Khoi dong qua trinh mo phong
    initial begin
        $display("----------------------------------------------------------------");
        $display("--- BAT DAU MO PHONG BO XU LY ARM 32-BIT SINGLE-CYCLE       ---");
        $display("----------------------------------------------------------------");
        cycle_count = 0;
        test_passed = 0;
        reset = 1'b1;
        #22;
        reset = 1'b0;
    end

    // Dem chu ky va giam sat ket qua moi canh xuong CLK
    always @(negedge clk) begin
        if (~reset) begin
            cycle_count = cycle_count + 1;

            if (memwrite) begin
                $display("[Cycle %0d] Ghi vao Bo Nho DMEM: Dia chi = %0d (0x%0h), Du lieu = %0d (0x%0h)",
                         cycle_count, dataadr, dataadr, writedata, writedata);

                // Kiem tra ghi thanh cong gia tri 7 vao dia chi 88 (sau khi LDR va STR)
                if (dataadr === 32'd88 && writedata === 32'd7) begin
                    test_passed = 1;
                    $display("----------------------------------------------------------------");
                    $display(">>> KET QUA: MO PHONG THANH CONG! (ALL TESTS PASSED!)       <<<");
                    $display(">>> Chu ky hoan thanh: %0d chu ky.                          <<<", cycle_count);
                    $display(">>> Gia tri 7 da duoc tinh toan, ghi ra DMEM[84], doc lai   <<<");
                    $display(">>> qua LDR va ghi tiep ra DMEM[88] hoan toan chinh xac!   <<<");
                    $display("----------------------------------------------------------------");
                    $stop;
                end
                // Kiem tra neu re nhanh sai dan den nhanh fail (ghi 99 vao dia chi 84)
                else if (dataadr === 32'd84 && writedata === 32'd99) begin
                    $display("----------------------------------------------------------------");
                    $display(">>> KET QUA: MO PHONG THAT BAI! (SIMULATION FAILED!)        <<<");
                    $display(">>> Re nhanh co dieu kien (BEQ) hoac phep tinh bi loi!      <<<");
                    $display("----------------------------------------------------------------");
                    $stop;
                end
            end

            // Timeout an toan: Chi bao Timeout neu chuong trinh CHUA tung PASS
            if (cycle_count > 100 && !test_passed) begin
                $display("----------------------------------------------------------------");
                $display(">>> KET QUA: TIMEOUT! Qua 100 chu ky chua hoan thanh.       <<<");
                $display("----------------------------------------------------------------");
                $stop;
            end
        end
    end

endmodule
```

#### Phụ lục B.22. Tệp kịch bản tự động chạy mô phỏng trên ModelSim (`sim/run_sim.do`)

```tcl
# ==============================================================================
# ModelSim DO script for ARM 32-bit Single-Cycle Processor Simulation
# ==============================================================================
catch {quit -sim}
cd D:/arm_single_cycle/sim
vlib work
vmap work work

# Compile all RTL modules in src
vlog -sv ../src/adder.sv
vlog -sv ../src/mux2.sv
vlog -sv ../src/flopr.sv
vlog -sv ../src/flopenr.sv
vlog -sv ../src/shifter.sv
vlog -sv ../src/alu.sv
vlog -sv ../src/regfile.sv
vlog -sv ../src/extend.sv
vlog -sv ../src/condcheck.sv
vlog -sv ../src/condlogic.sv
vlog -sv ../src/pclogic.sv
vlog -sv ../src/aludec.sv
vlog -sv ../src/maindec.sv
vlog -sv ../src/decode.sv
vlog -sv ../src/controller.sv
vlog -sv ../src/datapath.sv
vlog -sv ../src/arm.sv
vlog -sv ../src/imem.sv
vlog -sv ../src/dmem.sv
vlog -sv ../src/top.sv
vlog -sv testbench.sv

# Launch simulation with full visibility
vsim -voptargs="+acc" work.testbench

# Configure wave window
add wave -noupdate -divider {System Signals}
add wave -noupdate -format Logic /testbench/clk
add wave -noupdate -format Logic /testbench/reset
add wave -noupdate -divider {Instruction Fetch & PC}
add wave -noupdate -radix hexadecimal /testbench/dut/arm_core/pc
add wave -noupdate -radix hexadecimal /testbench/dut/arm_core/instr
add wave -noupdate -divider {Control Signals}
add wave -noupdate -format Logic /testbench/dut/arm_core/c/regwrite
add wave -noupdate -format Logic /testbench/dut/arm_core/c/memwrite
add wave -noupdate -format Logic /testbench/dut/arm_core/c/pcsrc
add wave -noupdate -radix binary /testbench/dut/arm_core/c/alucontrol
add wave -noupdate -radix binary /testbench/dut/arm_core/c/aluflags
add wave -noupdate -divider {Datapath & Shifter}
add wave -noupdate -radix hexadecimal /testbench/dut/arm_core/dp/rd1
add wave -noupdate -radix hexadecimal /testbench/dut/arm_core/dp/rd2
add wave -noupdate -radix hexadecimal /testbench/dut/arm_core/dp/shifted_rd2
add wave -noupdate -radix hexadecimal /testbench/dut/arm_core/dp/srcb
add wave -noupdate -radix hexadecimal /testbench/dut/arm_core/dp/aluresult
add wave -noupdate -divider {Memory Interface}
add wave -noupdate -radix decimal /testbench/dataadr
add wave -noupdate -radix decimal /testbench/writedata

# Run test
run -all
```

#### Phụ lục B.23. Tệp Python hỗ trợ chuyển đổi mã hợp ngữ sang mã máy (`sim/generate_memfile.py`)

```python
# Assembler script to generate memfile.dat for ARM Single-Cycle Processor
# Instructions:
# 0x00: SUB R0, R0, R0             -> R0 = 0
# 0x04: ADD R2, R0, #5             -> R2 = 5
# 0x08: ADD R3, R0, #12            -> R3 = 12
# 0x0C: SUB R7, R3, #9             -> R7 = 12 - 9 = 3
# 0x10: ORR R4, R7, R2             -> R4 = 3 | 5 = 7
# 0x14: AND R5, R3, R4             -> R5 = 12 & 7 = 4
# 0x18: ADD R5, R5, R4             -> R5 = 4 + 7 = 11
# 0x1C: ADD R6, R0, R2, LSL #2     -> R6 = 0 + (5 << 2) = 20 (Test Shifter LSL)
# 0x20: ADD R6, R0, R3, LSR #1     -> R6 = 0 + (12 >> 1) = 6 (Test Shifter LSR)
# 0x24: SUBS R8, R5, R2            -> R8 = 11 - 5 = 6 (Z=0)
# 0x28: BEQ end_fail (target 0x48) -> not taken since Z=0
# 0x2C: SUBS R8, R8, #6            -> R8 = 6 - 6 = 0 (Z=1)
# 0x30: BEQ pass_lbl (target 0x38) -> taken since Z=1
# 0x34: B end_fail (target 0x48)   -> should be skipped
# 0x38 (pass_lbl):
#       STR R4, [R0, #84]          -> Store 7 into Mem[84]
# 0x3C: LDR R9, [R0, #84]          -> Load Mem[84] into R9 (R9 = 7)
# 0x40: STR R9, [R0, #88]          -> Store 7 into Mem[88]
# 0x44: B end_success (0x44)       -> Infinite loop
# 0x48 (end_fail):
#       ADD R1, R0, #99            -> R1 = 99
# 0x4C: STR R1, [R0, #84]          -> Store 99 into Mem[84] (Indicates failure)
# 0x50: B end_fail (0x50)          -> Infinite loop

def encode_dp_imm(cond, cmd, s, rn, rd, imm8):
    # Cond: 4, 00: 2, I=1: 1, cmd: 4, S: 1, Rn: 4, Rd: 4, rot=0: 4, imm8: 8
    val = (cond << 28) | (0 << 26) | (1 << 25) | (cmd << 21) | (s << 20) | (rn << 16) | (rd << 12) | imm8
    return val

def encode_dp_reg(cond, cmd, s, rn, rd, shamt5, shtype, rm):
    # Cond: 4, 00: 2, I=0: 1, cmd: 4, S: 1, Rn: 4, Rd: 4, shamt5: 5, shtype: 2, 0: 1, rm: 4
    val = (cond << 28) | (0 << 26) | (0 << 25) | (cmd << 21) | (s << 20) | (rn << 16) | (rd << 12) | (shamt5 << 7) | (shtype << 5) | rm
    return val

def encode_mem(cond, l, rn, rd, imm12):
    # Cond: 4, 01: 2, I=0: 1, P=1, U=1, B=0, W=0: 4, L: 1, Rn: 4, Rd: 4, imm12: 12
    # P=1, U=1, B=0, W=0 -> 1100 in bits 24..21 -> 0b1100 = 12
    val = (cond << 28) | (1 << 26) | (0 << 25) | (1 << 24) | (1 << 23) | (0 << 22) | (0 << 21) | (l << 20) | (rn << 16) | (rd << 12) | imm12
    return val

def encode_branch(cond, cur_pc, target_pc):
    # BTA = target_pc
    # offset = (target_pc - (cur_pc + 8)) >> 2
    offset = (target_pc - (cur_pc + 8)) >> 2
    offset24 = offset & 0x00FFFFFF
    val = (cond << 28) | (2 << 26) | (5 << 24) | offset24 # 5 << 24 is 1010 in bits 27..24 -> Op=10, 1L=10
    return val

COND_AL = 0xE # 1110
COND_EQ = 0x0 # 0000

CMD_AND = 0x0
CMD_SUB = 0x2
CMD_ADD = 0x4
CMD_ORR = 0xC

instructions = []

# 0x00: SUB R0, R0, R0
instructions.append((0x00, encode_dp_reg(COND_AL, CMD_SUB, 0, 0, 0, 0, 0, 0), "SUB R0, R0, R0"))
# 0x04: ADD R2, R0, #5
instructions.append((0x04, encode_dp_imm(COND_AL, CMD_ADD, 0, 0, 2, 5), "ADD R2, R0, #5"))
# 0x08: ADD R3, R0, #12
instructions.append((0x08, encode_dp_imm(COND_AL, CMD_ADD, 0, 0, 3, 12), "ADD R3, R0, #12"))
# 0x0C: SUB R7, R3, #9
instructions.append((0x0C, encode_dp_imm(COND_AL, CMD_SUB, 0, 3, 7, 9), "SUB R7, R3, #9"))
# 0x10: ORR R4, R7, R2
instructions.append((0x10, encode_dp_reg(COND_AL, CMD_ORR, 0, 7, 4, 0, 0, 2), "ORR R4, R7, R2"))
# 0x14: AND R5, R3, R4
instructions.append((0x14, encode_dp_reg(COND_AL, CMD_AND, 0, 3, 5, 0, 0, 4), "AND R5, R3, R4"))
# 0x18: ADD R5, R5, R4
instructions.append((0x18, encode_dp_reg(COND_AL, CMD_ADD, 0, 5, 5, 0, 0, 4), "ADD R5, R5, R4"))
# 0x1C: ADD R6, R0, R2, LSL #2
instructions.append((0x1C, encode_dp_reg(COND_AL, CMD_ADD, 0, 0, 6, 2, 0, 2), "ADD R6, R0, R2, LSL #2"))
# 0x20: ADD R6, R0, R3, LSR #1
instructions.append((0x20, encode_dp_reg(COND_AL, CMD_ADD, 0, 0, 6, 1, 1, 3), "ADD R6, R0, R3, LSR #1"))
# 0x24: SUBS R8, R5, R2
instructions.append((0x24, encode_dp_reg(COND_AL, CMD_SUB, 1, 5, 8, 0, 0, 2), "SUBS R8, R5, R2"))
# 0x28: BEQ end_fail (target 0x48)
instructions.append((0x28, encode_branch(COND_EQ, 0x28, 0x48), "BEQ end_fail"))
# 0x2C: SUBS R8, R8, #6
instructions.append((0x2C, encode_dp_imm(COND_AL, CMD_SUB, 1, 8, 8, 6), "SUBS R8, R8, #6"))
# 0x30: BEQ pass_lbl (target 0x38)
instructions.append((0x30, encode_branch(COND_EQ, 0x30, 0x38), "BEQ pass_lbl"))
# 0x34: B end_fail (target 0x48)
instructions.append((0x34, encode_branch(COND_AL, 0x34, 0x48), "B end_fail"))
# 0x38: STR R4, [R0, #84]
instructions.append((0x38, encode_mem(COND_AL, 0, 0, 4, 84), "STR R4, [R0, #84]"))
# 0x3C: LDR R9, [R0, #84]
instructions.append((0x3C, encode_mem(COND_AL, 1, 0, 9, 84), "LDR R9, [R0, #84]"))
# 0x40: STR R9, [R0, #88]
instructions.append((0x40, encode_mem(COND_AL, 0, 0, 9, 88), "STR R9, [R0, #88]"))
# 0x44: B 0x44 (infinite loop)
instructions.append((0x44, encode_branch(COND_AL, 0x44, 0x44), "B 0x44 (loop)"))
# 0x48: ADD R1, R0, #99
instructions.append((0x48, encode_dp_imm(COND_AL, CMD_ADD, 0, 0, 1, 99), "ADD R1, R0, #99"))
# 0x4C: STR R1, [R0, #84]
instructions.append((0x4C, encode_mem(COND_AL, 0, 0, 1, 84), "STR R1, [R0, #84]"))
# 0x50: B 0x50
instructions.append((0x50, encode_branch(COND_AL, 0x50, 0x50), "B 0x50 (loop)"))

lines = []
for pc, code, asm in instructions:
    hex_str = f"{code:08x}"
    lines.append(f"{hex_str} // 0x{pc:02x}: {asm}")

output_path = r"C:\Users\nguye\.gemini\antigravity\scratch\arm_single_cycle\sim\memfile.dat"
with open(output_path, "w") as f:
    for line in lines:
        f.write(line + "\n")

# Also copy to root and quartus dirs for ModelSim / Quartus easy loading
with open(r"C:\Users\nguye\.gemini\antigravity\scratch\arm_single_cycle\memfile.dat", "w") as f:
    for line in lines:
        f.write(line + "\n")

print(f"Generated {len(lines)} instructions into {output_path}")
```

#### Phụ lục B.24. Tệp cấu hình dự án Intel Quartus Prime (`quartus/arm_single_cycle.qsf`)

```tcl
set_global_assignment -name FAMILY "MAX 10"
set_global_assignment -name DEVICE 10M50DAF484C7G
set_global_assignment -name TOP_LEVEL_ENTITY top
set_global_assignment -name ORIGINAL_QUARTUS_VERSION 20.1.0
set_global_assignment -name PROJECT_CREATION_TIME_DATE "19:00:00 NOVEMBER 07, 2026"
set_global_assignment -name LAST_QUARTUS_VERSION "20.1.0 Lite Edition"
set_global_assignment -name PROJECT_OUTPUT_DIRECTORY output_files
set_global_assignment -name MIN_CORE_JUNCTION_TEMP 0
set_global_assignment -name MAX_CORE_JUNCTION_TEMP 85
set_global_assignment -name ERROR_CHECK_FREQUENCY_DIVISOR 256

set_global_assignment -name SYSTEMVERILOG_FILE ../src/adder.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/mux2.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/flopr.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/flopenr.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/shifter.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/alu.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/regfile.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/extend.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/condcheck.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/condlogic.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/pclogic.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/aludec.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/maindec.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/decode.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/controller.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/datapath.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/arm.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/imem.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/dmem.sv
set_global_assignment -name SYSTEMVERILOG_FILE ../src/top.sv

set_global_assignment -name EDA_SIMULATION_TOOL "ModelSim-Altera (SystemVerilog)"
set_global_assignment -name EDA_TIME_SCALE "1 ps" -section_id eda_simulation
set_global_assignment -name EDA_OUTPUT_DATA_FORMAT "SYSTEMVERILOG HDL" -section_id eda_simulation
set_global_assignment -name EDA_TEST_BENCH_ENABLE_STATUS TEST_BENCH_MODE -section_id eda_simulation
set_global_assignment -name EDA_NATIVELINK_SIMULATION_TEST_BENCH testbench -section_id eda_simulation
set_global_assignment -name EDA_TEST_BENCH_NAME testbench -section_id testbench
set_global_assignment -name EDA_DESIGN_INSTANCE_NAME NA -section_id testbench
set_global_assignment -name EDA_TEST_BENCH_MODULE_NAME testbench -section_id testbench
set_global_assignment -name EDA_TEST_BENCH_FILE ../sim/testbench.sv -section_id testbench
set_global_assignment -name EDA_TEST_BENCH_FILE memfile.dat -section_id testbench

set_global_assignment -name PARTITION_NETLIST_TYPE SOURCE -section_id Top
set_global_assignment -name PARTITION_FITTER_PRESERVATION_LEVEL PLACEMENT_AND_ROUTING -section_id Top
set_global_assignment -name PARTITION_COLOR 16764057 -section_id Top

set_instance_assignment -name PARTITION_HIERARCHY root_partition -to | -section_id Top
```

---

<div align="center">

## TÀI LIỆU THAM KHẢO

</div>

*(Trình bày và sắp xếp theo Phụ lục 04 Quy định trình bày Đồ án tốt nghiệp của Trường Đại học Công nghệ — ĐHQGHN: phân tách riêng theo ngôn ngữ và xếp thứ tự chữ cái ABC)*

**Tiếng Việt**

[1] Phạm Ngọc Quang, Đỗ Đình Minh, *Bài giảng môn học Thiết kế số và Vi xử lý (ELT3290)*, Trường Đại học Công nghệ - Đại học Quốc gia Hà Nội, 2024, [CẦN BỔ SUNG: số trang tham khảo, tr. ...]. *(Ghi chú: trong bản báo cáo học phần ban đầu ghi kèm học hàm/học vị là PGS.TS. Phạm Ngọc Quang, KS. Đỗ Đình Minh).*

**Tiếng Anh**

[2] ARM Limited, *ARM Architecture Reference Manual (ARMv4, ARMv5, ARMv6 architectures)*, Cambridge, UK, 2005, [CẦN BỔ SUNG: số trang tham khảo, pp. ...].

[3] Sarah L. Harris and David Money Harris, *Digital Design and Computer Architecture: ARM® Edition*, Morgan Kaufmann / Elsevier, [CẦN BỔ SUNG: nơi xuất bản], 2015, [CẦN BỔ SUNG: số trang tham khảo, pp. ...].

[4] IEEE Standard Association, *IEEE Standard for SystemVerilog—Unified Hardware Design, Specification, and Verification Language*, IEEE Std 1800-2017, 2017.

[5] Intel Corporation, *MAX 10 FPGA Device Overview & Handbook*, Intel FPGA Documentation, [CẦN BỔ SUNG: nơi xuất bản], 2020, [CẦN BỔ SUNG: số trang tham khảo, pp. ...].
