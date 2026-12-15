# CLAUDE.md: Hướng dẫn dự án cho người mới

Tài liệu này dành cho người vừa clone code về và chưa biết gì về ArduPilot. Nó cũng là ngữ cảnh cho trợ lý AI (Claude Code). Quy định đóng góp code gốc của ArduPilot nằm trong [AGENTS.md](AGENTS.md), được nạp kèm ở đây:

@AGENTS.md

---

## Mục lục

1. [Đọc trước tiên](#1-đọc-trước-tiên)
2. [ArduPilot là gì, thuật ngữ](#2-ardupilot-là-gì-thuật-ngữ)
3. [Dự án này cụ thể là gì](#3-dự-án-này-cụ-thể-là-gì)
4. [Cấu trúc thư mục](#4-cấu-trúc-thư-mục)
5. [Firmware chạy như thế nào](#5-firmware-chạy-như-thế-nào)
6. [Cài môi trường và lấy code](#6-cài-môi-trường-và-lấy-code)
7. [Build](#7-build)
8. [Nạp code vào mạch](#8-nạp-code-vào-mạch)
9. [Clean](#9-clean)
10. [Mô phỏng SITL và test](#10-mô-phỏng-sitl-và-test)
11. [Sửa code](#11-sửa-code)
12. [Tham số và cấu hình drone](#12-tham-số-và-cấu-hình-drone)
13. [Làm việc với Git](#13-làm-việc-với-git)
14. [Lỗi thường gặp](#14-lỗi-thường-gặp)
15. [Lộ trình học](#15-lộ-trình-học)
16. [Mô phỏng trên Gazebo](#16-mô-phỏng-trên-gazebo)

---

## 1. Đọc trước tiên

**Ba điều cần biết ngay:**

1. **Code hiện tại là ArduPilot gốc bản 4.7.3.** Commit `5fc9577e74` có tên "Cấu hình firmware cho drone Tarot 650" nhưng **không chứa cấu hình nào**. Nó chỉ thêm nhầm con trỏ submodule `modules/picolibc`.
2. **Commit đó làm hỏng việc clone mới.** `git submodule update --init --recursive` sẽ báo `No url found for submodule path 'modules/picolibc'`. Cách sửa ở [mục 14](#14-lỗi-thường-gặp).
3. **Tham số (parameter) của drone Tarot 650 chưa có trong repo.** Nếu drone đã từng bay, hãy xuất tham số từ mạch ra file và commit vào đây ([mục 12](#12-tham-số-và-cấu-hình-drone)).

**An toàn:** đây là phần mềm điều khiển vật bay thật.

- **Tháo cánh quạt** khi cắm pin để nạp, hiệu chỉnh hoặc thử motor trên bàn.
- Thử mọi thay đổi trên mô phỏng (SITL) trước khi bay.
- Lần bay đầu sau khi sửa code: bãi trống, sẵn sàng gạt sang STABILIZE để tự điều khiển.

**Lệnh dùng hằng ngày** (chạy ở thư mục gốc repo):

```sh
./waf configure --board Pixhawk6C   # chỉ cần khi đổi board hoặc sau distclean
./waf copter                        # build
./waf copter --upload               # build rồi nạp qua USB
./waf clean                         # xoá file đã build của board hiện tại
./waf distclean                     # xoá sạch, phải configure lại
```

---

## 2. ArduPilot là gì, thuật ngữ

**ArduPilot** là phần mềm lái tự động mã nguồn mở. Nó chạy trên **mạch điều khiển bay** (flight controller), đọc cảm biến, ước lượng vị trí và tư thế, rồi điều khiển motor. Cùng một bộ mã dùng cho máy bay nhiều cánh, máy bay cánh bằng, xe, thuyền, tàu lặn.

| Thuật ngữ | Nghĩa |
|---|---|
| **Firmware** | Chương trình nạp vào mạch bay |
| **Vehicle** | Loại phương tiện: Copter, Plane, Rover, Sub... |
| **Board** | Loại mạch bay, ở đây là `Pixhawk6C` |
| **FMU / IOMCU** | Hai chip trên Pixhawk: FMU (STM32H743) chạy ArduPilot; IOMCU (STM32F103) lo ngõ ra MAIN và RC |
| **HAL** | Lớp trừu tượng phần cứng, giúp cùng một code chạy trên nhiều mạch |
| **ChibiOS** | Hệ điều hành thời gian thực chạy bên dưới ArduPilot |
| **waf** | Công cụ build (thay cho make hay Keil) |
| **Bootloader** | Chương trình nhỏ nằm đầu flash, nhận firmware qua USB |
| **GCS** | Phần mềm trạm mặt đất: Mission Planner, QGroundControl, MAVProxy |
| **MAVLink** | Giao thức liên lạc giữa mạch bay và GCS |
| **SITL** | Software In The Loop: chạy firmware trên PC với drone giả lập |
| **IMU** | Cảm biến gia tốc và con quay |
| **EKF** | Bộ lọc Kalman mở rộng, trộn dữ liệu cảm biến ra vị trí và tư thế |
| **PID** | Bộ điều khiển phản hồi giữ tư thế, vị trí |
| **ESC** | Mạch điều tốc motor |
| **Arm / Disarm** | Cho phép / khoá motor |
| **Flight mode** | Chế độ bay: STABILIZE, ALT_HOLD, LOITER, RTL, AUTO... |

---

## 3. Dự án này cụ thể là gì

| Mục | Giá trị |
|---|---|
| Repo của bạn (`origin`) | `https://github.com/MinhHung123/ardupilot.git` |
| Repo gốc (`upstream`) | `https://github.com/ArduPilot/ardupilot.git` |
| Nhánh đang làm | `my-drone-stable` (dựa trên tag `Copter-4.7.3`) |
| Phương tiện | ArduCopter V4.7.3 |
| Drone | Khung Tarot 650 |
| Mạch bay | Pixhawk 6C (suy ra từ cấu hình build đang có trong `build/`; hãy đối chiếu với mạch thật) |
| Môi trường | Windows + WSL2 Ubuntu |

Các nhánh khác:

- `my-drone`: đúng bằng bản 4.7.3 gốc, không có commit riêng.
- `master`: bản đang phát triển, **không ổn định**, không nên dùng để bay.

Lưu ý: nhánh mặc định trên GitHub là `master`, nên khi clone phải chỉ rõ `my-drone-stable`.

---

## 4. Cấu trúc thư mục

```text
ardupilot/
├── ArduCopter/          ← Code riêng cho Copter. BẠN SẼ LÀM VIỆC CHỦ YẾU Ở ĐÂY
├── ArduPlane/ Rover/ ArduSub/ Blimp/ AntennaTracker/   ← phương tiện khác
├── libraries/           ← Thư viện dùng chung, phần lớn mã nguồn
├── modules/             ← Submodule bên ngoài (ChibiOS, mavlink, waf...). KHÔNG SỬA
├── Tools/               ← Script build, nạp, mô phỏng, test
├── build/               ← Kết quả build (tự sinh, không commit)
├── waf, wscript         ← Công cụ build
├── BUILD.md             ← Tài liệu build gốc (tiếng Anh)
└── AGENTS.md            ← Quy định đóng góp code
```

### Trong `ArduCopter/`

| File | Nội dung |
|---|---|
| `Copter.h`, `Copter.cpp` | Lớp chính `Copter` và **bảng lịch chạy tác vụ** (`scheduler_tasks`) |
| `system.cpp` | Khởi tạo lúc cấp nguồn |
| `mode.h`, `mode.cpp` | Lớp cơ sở `Mode`, chuyển chế độ bay |
| `mode_*.cpp` | Mỗi file là một chế độ bay |
| `motors.cpp` | Arm/disarm, xuất lệnh motor |
| `radio.cpp`, `RC_Channel_Copter.cpp` | Tay điều khiển và công tắc phụ |
| `Parameters.cpp/.h` | Khai báo tham số |
| `GCS_MAVLink_Copter.cpp` | Xử lý bản tin MAVLink |
| `AP_Arming_Copter.cpp` | Kiểm tra an toàn trước khi arm |
| `events.cpp`, `failsafe.cpp`, `ekf_check.cpp`, `crash_check.cpp` | Failsafe và phát hiện sự cố |
| `Log.cpp` | Ghi log |
| `config.h`, `APM_Config.h` | Bật/tắt tính năng lúc biên dịch |
| `UserCode.cpp`, `UserParameters.cpp` | **Chỗ dành sẵn cho code của bạn** |

### Thư viện hay gặp trong `libraries/`

| Thư viện | Việc làm |
|---|---|
| `AP_HAL`, `AP_HAL_ChibiOS`, `AP_HAL_SITL` | Lớp phần cứng: giao diện, STM32, mô phỏng |
| `AP_HAL_ChibiOS/hwdef/` | Định nghĩa chân cho từng mạch |
| `AP_InertialSensor`, `AP_Baro`, `AP_Compass`, `AP_GPS` | Driver cảm biến |
| `AP_AHRS`, `AP_NavEKF3` | Ước lượng tư thế và vị trí |
| `AC_AttitudeControl`, `AC_PID`, `AC_WPNav` | Điều khiển tư thế, vị trí, bay theo điểm |
| `AP_Motors` | Trộn lệnh ra từng motor |
| `AP_BattMonitor` | Đo pin |
| `AP_Arming`, `AC_Fence`, `AC_Avoidance` | An toàn |
| `AP_Mission`, `AP_Terrain` | Nhiệm vụ bay tự động |
| `AP_Param` | Lưu và đọc tham số |
| `AP_Logger` | Ghi log ra thẻ SD |
| `GCS_MAVLink` | Giao tiếp trạm mặt đất |
| `AP_Scripting` | Chạy script Lua trên mạch, mở rộng mà không cần build lại |

Quy ước trong mỗi thư viện: `AP_Xxx.h/.cpp` là lớp chính, `AP_Xxx_Backend` là giao diện driver, các file còn lại là driver cụ thể, `*_config.h` là cờ biên dịch.

---

## 5. Firmware chạy như thế nào

### Luồng dữ liệu

```text
Cảm biến (IMU, GPS, la bàn, baro) ──► EKF3 (đang ở đâu, nghiêng bao nhiêu)
                                          │
Tay điều khiển / GCS / Mission ──► Flight mode (muốn đi đâu)
                                          │
                                          ▼
                         Bộ điều khiển vị trí → tư thế → tốc độ góc (PID)
                                          │
                                          ▼
                              AP_Motors (trộn) ──► ESC ──► Motor
```

### Vòng lặp chính

Không có `while(1)` trong code Copter. Bộ lập lịch `AP_Scheduler` chạy theo bảng `scheduler_tasks[]` trong [ArduCopter/Copter.cpp](ArduCopter/Copter.cpp). Vòng chính mặc định **400 Hz** (2,5 ms một lần).

- `FAST_TASK`: chạy mọi vòng, theo thứ tự: đọc IMU → PID tốc độ góc → xuất motor → chạy EKF → `update_flight_mode`.
- `SCHED_TASK(hàm, tần_số_Hz, thời_gian_tối_đa_µs, ưu_tiên)`: chạy định kỳ, ví dụ `rc_loop` 250 Hz, GPS 50 Hz, `one_hz_loop` 1 Hz.

**Quy tắc quan trọng:** code trong vòng lặp **không được chặn** (không `delay`, không chờ thiết bị). Một tác vụ chậm sẽ ảnh hưởng đến khả năng giữ thăng bằng.

### Flight mode

Mỗi mode là một lớp kế thừa `Mode`:

- `init()`: chạy khi vừa chuyển vào mode, trả `false` nếu không cho vào.
- `run()`: chạy mỗi vòng lặp khi đang ở mode đó.

Nên đọc [ArduCopter/mode_stabilize.cpp](ArduCopter/mode_stabilize.cpp) đầu tiên: ngắn, và thể hiện đủ chuỗi "đọc cần điều khiển → tính góc mong muốn → gọi bộ điều khiển tư thế → đặt ga".

### Tham số

Gần như mọi thứ chỉnh được đều là tham số (ví dụ `FRAME_CLASS`, `BATT_MONITOR`), lưu trên mạch và sửa từ GCS **không cần build lại**. Luôn thử chỉnh tham số trước khi sửa code.

---

## 6. Cài môi trường và lấy code

Máy hiện tại đã cài xong (ARM GCC 10-2020-q4 ở `/opt`, ccache, venv `~/venv-ardupilot`, MAVProxy). Phần này dành cho **máy mới**.

### Bước 1: WSL2 (nếu dùng Windows)

Trong PowerShell quyền Admin: `wsl --install -d Ubuntu`. Nên để code trong ổ Linux (`~/ardupilot`), không để ở `/mnt/c/...` vì build rất chậm.

### Bước 2: Clone

```sh
git clone -b my-drone-stable https://github.com/MinhHung123/ardupilot.git
cd ardupilot
git remote add upstream https://github.com/ArduPilot/ardupilot.git

# Bỏ dòng này sau khi đã sửa lỗi picolibc trên repo (mục 14)
git rm --cached modules/picolibc

git submodule update --init --recursive
```

### Bước 3: Cài công cụ

```sh
Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile          # hoặc đóng terminal rồi mở lại
```

### Kiểm tra

```sh
arm-none-eabi-gcc --version   # trình biên dịch cho mạch
which python                  # nên trỏ vào ~/venv-ardupilot
```

Nếu `./waf` báo thiếu module Python: `source ~/venv-ardupilot/bin/activate`.

---

## 7. Build

Luôn chạy từ thư mục gốc repo. **Không bao giờ dùng `sudo`.**

```sh
./waf configure --board Pixhawk6C
./waf copter
```

- `configure` chỉ chạy một lần, waf nhớ lại board. Chạy lại khi đổi board, đổi tuỳ chọn, hoặc sau `distclean`.
- Build lần đầu mất vài phút. Các lần sau chỉ biên dịch phần đã đổi.

### Kết quả: `build/Pixhawk6C/bin/`

| File | Dùng khi |
|---|---|
| `arducopter.apj` | **Nạp bình thường** (waf, Mission Planner, QGroundControl) |
| `arducopter_with_bl.hex` | Kèm bootloader, chỉ dùng khi nạp bằng DFU/ST-Link để cứu mạch |
| `arducopter.bin`, `.abin` | Ảnh nhị phân thô, ít dùng |
| `arducopter` | File ELF để debug |

Cuối quá trình build có bảng dung lượng. Để ý cột **Free Flash**: bản hiện tại còn khoảng 375 KB.

### Lệnh hữu ích khác

```sh
./waf list_boards                     # các mạch được hỗ trợ
./waf heli                            # bản trực thăng
./waf configure --board Pixhawk6C --debug            # bản debug
./waf configure --board Pixhawk6C --enable-SCRIPTING # ép bật Lua
./waf -j4                             # giới hạn số nhân nếu máy bị treo
./waf --help
```

Định nghĩa phần cứng của mạch: [libraries/AP_HAL_ChibiOS/hwdef/Pixhawk6C/hwdef.dat](libraries/AP_HAL_ChibiOS/hwdef/Pixhawk6C/hwdef.dat). Muốn thêm định nghĩa mà không sửa file gốc, dùng `--extra-hwdef=duong/dan/file.dat`.

---

## 8. Nạp code vào mạch

**Trước khi nạp:** tháo cánh, xuất tham số ra file để dự phòng, dùng cáp USB truyền được dữ liệu, cắm thẳng vào máy (không qua hub).

### Cách A: Mission Planner trên Windows (khuyên dùng cho người mới)

1. `./waf copter` trong WSL.
2. Trong File Explorer mở `\\wsl.localhost\Ubuntu\home\hungminh\ardupilot\build\Pixhawk6C\bin` và chép `arducopter.apj` ra ổ Windows.
3. Cắm Pixhawk, mở Mission Planner, **đừng bấm Connect**.
4. Vào **Setup → Install Firmware → Load custom firmware**, chọn file `.apj`.
5. Làm theo hướng dẫn (có thể phải rút và cắm lại USB).

### Cách B: Nạp thẳng bằng waf

```sh
./waf copter --upload
```

Trên WSL2, waf gọi **Python của Windows** (`python.exe`) để truy cập cổng COM, nên Windows phải có gói `pyserial`. Máy này hiện **chưa có**. Cài một lần:

```sh
python.exe -m pip install pyserial empy==3.3.4
```

- Đóng Mission Planner / QGroundControl trước, vì chúng giữ cổng COM.
- Nếu không tự tìm được cổng: `./waf copter --upload --upload-port COM5` (xem số COM trong Device Manager).
- Nếu treo ở bước chờ bootloader: rút USB, chạy lệnh, rồi cắm lại.
- Trên Linux thuần thì không cần Python của Windows. Thêm user vào nhóm `dialout` là đủ.

### Cách C: Cứu mạch (chỉ khi bootloader hỏng)

Nạp `arducopter_with_bl.hex` bằng STM32CubeProgrammer qua DFU hoặc ST-Link. Với Pixhawk 6C cần thao tác phần cứng, hãy tra tài liệu Holybro trước. Bình thường **không cần** cách này.

### Sau khi nạp

Kết nối GCS, kiểm tra dòng phiên bản `ArduCopter V4.7.3` kèm mã commit. Đổi mã commit nghĩa là firmware mới đã vào mạch.

---

## 9. Clean

| Lệnh | Xoá gì | Sau đó cần |
|---|---|---|
| `./waf clean` | File đã biên dịch của board hiện tại | `./waf copter` |
| `./waf distclean` | Toàn bộ `build/` và cấu hình đã lưu, mọi board | `configure` rồi build |
| `ccache -C` | Bộ nhớ đệm biên dịch | Không cần gì, lần build sau chậm hơn |
| `./waf submodulesync` | Đồng bộ lại submodule | Build lại |
| `./waf submodule_force_clean` | **Xoá cả thư mục trong `modules/`** rồi tải lại (mất mọi sửa đổi trong đó) | Build lại, cần mạng |

Bình thường **không cần clean**. Chỉ clean khi build lỗi khó hiểu, khi vừa đổi nhánh hoặc cập nhật phiên bản:

```sh
git submodule update --init --recursive
./waf distclean
./waf configure --board Pixhawk6C
./waf copter
```

### "Clean code": định dạng và kiểm tra mã

```sh
# C++ (cần: sudo apt install astyle)
astyle --options=Tools/CodeStyle/astylerc ArduCopter/file_cua_ban.cpp
git diff      # xem lại: chỉ giữ thay đổi định dạng ở phần bạn sửa

# Python
flake8 duong/dan/file.py
```

Quy tắc chính: thụt 4 dấu cách, `{` cùng dòng (trừ định nghĩa hàm), luôn có ngoặc cho khối một dòng, tên hàm `snake_case`, tên lớp `AP_Xxx` / `AC_Xxx`, xuống dòng kiểu LF. Chi tiết trong [AGENTS.md](AGENTS.md).

---

## 10. Mô phỏng SITL và test

SITL chạy **chính firmware của bạn** trên PC, không cần mạch. Đây là cách thử code an toàn nhất.

### Chạy drone giả lập

```sh
Tools/autotest/sim_vehicle.py -v ArduCopter -f quad --console --map
```

Script tự configure, build và mở MAVProxy. Đợi đến khi GPS và EKF sẵn sàng (khoảng 30 giây), rồi gõ:

```text
mode guided
arm throttle
takeoff 10          # cất cánh lên 10 m
mode rtl            # quay về và hạ cánh
param show FRAME*   # xem tham số
```

Thoát bằng `Ctrl+C`. Thêm `-w` để xoá tham số giả lập về mặc định.

> **Chú ý:** chạy SITL sẽ đổi board đang configure sang `sitl`. Trước khi build cho mạch thật, chạy lại `./waf configure --board Pixhawk6C`.

Build SITL không chạy:

```sh
./waf configure --board sitl
./waf copter                 # ra build/sitl/bin/arducopter
```

### Test tự động

```sh
# Một kịch bản bay
Tools/autotest/autotest.py build.Copter test.Copter.RTLYaw

# Toàn bộ test Copter (rất lâu)
Tools/autotest/autotest.py build.Copter test.Copter

# Unit test C++
./waf configure --board sitl
./waf --targets tests/test_math && ./build/sitl/tests/test_math
```

Các kịch bản nằm trong [Tools/autotest/arducopter.py](Tools/autotest/arducopter.py).

---

## 11. Sửa code

### Quy trình

```text
Thử chỉnh tham số trước → không được thì viết Lua → không được nữa mới sửa C++
      ↓
Tạo nhánh mới → sửa → chạy SITL → build Pixhawk6C → thử trên bàn (không cánh) → bay thử
```

### Cách 1: Script Lua (dễ nhất, không cần build lại)

Đặt `SCR_ENABLE = 1`, khởi động lại, chép file `.lua` vào thư mục `APM/scripts/` trên thẻ SD. Ví dụ mẫu: `libraries/AP_Scripting/examples/`.

### Cách 2: User hook (thêm code C++ chạy định kỳ)

1. Trong [ArduCopter/APM_Config.h](ArduCopter/APM_Config.h), bỏ comment:

   ```cpp
   #define USERHOOK_50HZLOOP userhook_50Hz();
   ```

2. Viết trong [ArduCopter/UserCode.cpp](ArduCopter/UserCode.cpp):

   ```cpp
   void Copter::userhook_50Hz()
   {
       static uint32_t last_ms;
       const uint32_t now_ms = AP_HAL::millis();
       if (now_ms - last_ms >= 5000) {
           last_ms = now_ms;
           GCS_SEND_TEXT(MAV_SEVERITY_INFO, "Xin chao tu code cua toi");
       }
   }
   ```

3. Chạy SITL, dòng chữ sẽ hiện trong MAVProxy mỗi 5 giây.

Các hook khác: `USERHOOK_INIT` (một lần lúc khởi động), `FASTLOOP` 100 Hz, `MEDIUMLOOP` 10 Hz, `SLOWLOOP` 3,3 Hz, `SUPERSLOWLOOP` 1 Hz. Biến riêng để trong `UserVariables.h`, nhớ bật `USERHOOK_VARIABLES`.

### Cách 3: Thêm tham số riêng

Bật `#define USER_PARAMS_ENABLED 1` trong `APM_Config.h`, rồi khai báo trong [ArduCopter/UserParameters.cpp](ArduCopter/UserParameters.cpp) và `UserParameters.h`. Tên tham số sẽ có tiền tố `USR`. **Không bao giờ đổi số index** của `AP_GROUPINFO` đã dùng.

### Cách 4: Thêm chế độ bay mới

1. `mode.h`: thêm số chưa dùng vào `enum class Number` (tránh 30 và 127), khai báo lớp kế thừa `Mode`.
2. Tạo `mode_tenmoi.cpp`, viết `init()` và `run()`.
3. `Copter.h`: khai báo biến thành viên (giống `ModeStabilize mode_stabilize;`).
4. `mode.cpp`: thêm `case` trong `mode_from_mode_num()`.
5. Thử trong SITL bằng lệnh `mode <số>`.

Cách nhanh: chép một mode đơn giản rồi sửa dần.

### Tìm code ở đâu

```sh
git grep -n "FRAME_CLASS"            # tìm theo tên tham số
git grep -n "ModeLoiter::run"        # tìm theo tên hàm
git grep -n "PreArm: "               # tìm nguồn của thông báo lỗi
git log --oneline -20 -- ArduCopter/mode_rtl.cpp   # lịch sử một file
```

### Debug

- In ra GCS: `GCS_SEND_TEXT(MAV_SEVERITY_INFO, "x=%f", x);`
- Debug SITL bằng gdb: thêm `-D -G` vào lệnh `sim_vehicle.py`.
- Log bay: file `.BIN` trong `APM/LOGS/` trên thẻ SD, mở bằng Mission Planner hoặc <https://plot.ardupilot.org>.

---

## 12. Tham số và cấu hình drone

### Lưu lại cấu hình hiện có

Trong Mission Planner: **Config → Full Parameter List → Save to file**. Lưu vào repo (ví dụ `my-drone/tarot650.param`) rồi commit. Đây là "bộ nhớ" của chiếc drone, quan trọng không kém code.

### Ngõ ra và cổng trên Pixhawk 6C

| Trên mạch | Trong ArduPilot |
|---|---|
| MAIN OUT 1–8 (qua IOMCU) | `SERVO1`–`SERVO8`, thường cắm motor |
| AUX / FMU OUT 1–8 | `SERVO9`–`SERVO16` |
| USB | `SERIAL0` |
| TELEM1, TELEM2 | `SERIAL1`, `SERIAL2` |
| GPS1, GPS2 | `SERIAL3`, `SERIAL4` |
| TELEM3 | `SERIAL5` |

### Thiết lập lần đầu (tháo cánh)

1. Khung: với quad chữ X đặt `FRAME_CLASS = 1`, `FRAME_TYPE = 1`. Nếu khung của bạn không phải 4 motor thì chọn giá trị khác.
2. Hiệu chỉnh gia tốc kế, la bàn, tay điều khiển.
3. Cấu hình pin (`BATT_*`) và **failsafe** (mất sóng, pin yếu).
4. Chọn `FLTMODE1`–`FLTMODE6`: nên có STABILIZE, ALT_HOLD, LOITER, RTL.
5. **Motor Test**: kiểm tra đúng vị trí và chiều quay. Với Quad X: motor 1 trước-phải (ngược chiều kim đồng hồ), 2 sau-trái (ngược), 3 trước-trái (thuận), 4 sau-phải (thuận).
6. Lắp cánh, bay thử ở STABILIZE, sau đó mới tinh chỉnh (Notch filter, AutoTune).

Hướng dẫn chính thức: <https://ardupilot.org/copter/docs/initial-setup.html>.

### Nhúng tham số mặc định vào firmware (tuỳ chọn)

```sh
./waf configure --board Pixhawk6C --default-parameters=my-drone/tarot650.param
```

- File này **thay thế** phần mặc định nhúng sẵn của board, nên chép cả các dòng trong `hwdef/Pixhawk6C/defaults.parm` vào.
- Giá trị đã lưu trên mạch vẫn được ưu tiên hơn giá trị mặc định.
- Không đưa số liệu hiệu chỉnh cảm biến (offset) vào file mặc định.

---

## 13. Làm việc với Git

```sh
git status                          # đang sửa gì
git switch -c tinh-nang-moi         # tạo nhánh trước khi sửa
git add ArduCopter/UserCode.cpp     # thêm TỪNG FILE, tránh `git add .`
git commit -m "Copter: mo ta ngan gon"
git push -u origin tinh-nang-moi
```

**Vì sao tránh `git add .`:** nó đã làm `modules/picolibc` (còn sót lại từ nhánh `master`) lọt vào commit.

Cập nhật khi ArduPilot ra bản mới (ví dụ `Copter-4.7.4`):

```sh
git fetch upstream --tags
git switch my-drone-stable
git switch -c backup-truoc-khi-cap-nhat   # giữ bản dự phòng
git switch my-drone-stable
git rebase Copter-4.7.4
git submodule update --init --recursive
```

Đọc `ArduCopter/ReleaseNotes.txt` trước khi cập nhật. Sau rebase, đẩy lên cần `git push --force-with-lease`.

---

## 14. Lỗi thường gặp

### `No url found for submodule path 'modules/picolibc'`

Do commit `5fc9577e74` thêm con trỏ submodule mà `.gitmodules` của bản 4.7.3 không khai báo. Sửa một lần cho repo:

```sh
git rm --cached modules/picolibc
git commit -m "modules: remove accidentally added picolibc gitlink"
git push
```

Thư mục `modules/picolibc/` có thể vẫn còn trên đĩa và hiện là file chưa theo dõi. Nó không ảnh hưởng đến build 4.7.3.

### Các lỗi khác

| Hiện tượng | Cách xử lý |
|---|---|
| `arm-none-eabi-gcc: not found` | Chạy script cài môi trường, rồi `. ~/.profile` |
| `No module named 'em'` / `'serial'` khi build | `source ~/venv-ardupilot/bin/activate` |
| `No module named 'serial'` khi upload trên WSL | `python.exe -m pip install pyserial` |
| Lỗi lạ sau khi đổi nhánh | Cập nhật submodule, `./waf distclean`, configure lại |
| Build ra nhầm mô phỏng | Chạy lại `./waf configure --board Pixhawk6C` |
| Upload đứng mãi | Đóng GCS, rút cắm lại USB, chỉ định `--upload-port` |
| Hết flash | Tắt tính năng không dùng bằng `--disable-...` hoặc `--extra-hwdef` |
| Không arm được | Đọc thông báo `PreArm: ...` trên GCS, **sửa nguyên nhân**, đừng tắt kiểm tra |

---

## 15. Lộ trình học

1. **Chạy SITL** ([mục 10](#10-mô-phỏng-sitl-và-test)): arm, cất cánh, thử các mode, xem tham số.
2. **Build và nạp** bản hiện tại lên Pixhawk, chưa sửa gì.
3. **Đọc code theo thứ tự:** `Copter.cpp` (bảng tác vụ) → `mode_stabilize.cpp` → `mode_althold.cpp` → `mode.cpp` → `mode_rtl.cpp`.
4. **Sửa nhỏ đầu tiên:** ví dụ user hook ở [mục 11](#11-sửa-code).
5. **Đi sâu:** `AC_AttitudeControl` (điều khiển), `AP_Motors` (trộn motor), `AP_NavEKF3` (ước lượng, khó nhất).

Tài liệu:

- Wiki Copter: <https://ardupilot.org/copter/>
- Wiki cho lập trình viên: <https://ardupilot.org/dev/>
- Diễn đàn: <https://discuss.ardupilot.org/>

---

## 16. Mô phỏng trên Gazebo

Gazebo lo phần vật lý (khung, động cơ, cánh quạt, gió, tải rơi). Firmware trong repo này chạy như SITL bình thường và điều khiển drone trong Gazebo qua plugin `ardupilot_gazebo` (giao tiếp JSON, cổng UDP 9002). Không cần sửa code để chạy Gazebo.

Nhóm đã có sẵn bộ mô phỏng 3 tầng (SITL, Gazebo, ROS 2) trong repo riêng: <https://github.com/tienanbui1708/Drone_1kg_Simulation>. Các bước dưới dùng lại repo đó, gồm world Gazebo của Tarot 650, mô hình tải 1 kg và bộ tham số.

**Mức đã kiểm chứng:** build SITL từ repo này và chạy `sim_vehicle.py` (cất cánh, RTL, hạ cánh) đã chạy được. Phần cài và chạy Gazebo bên dưới lấy từ script của repo mô phỏng, **chưa được chạy lại trên bản 4.7.3 này**.

### Yêu cầu

- Windows + WSL2 Ubuntu 24.04 (cần WSLg để hiện cửa sổ Gazebo), hoặc Ubuntu 24.04 thuần.
- Đã làm xong [mục 6](#6-cài-môi-trường-và-lấy-code): clone repo này (có bước `git rm --cached modules/picolibc`) và cài công cụ.
- Mission Planner trên Windows (tuỳ chọn, để quan sát và ra lệnh).

### Bước 1: Build firmware mô phỏng từ repo này

```sh
cd ~/ardupilot
./waf configure --board sitl
./waf copter                  # ra build/sitl/bin/arducopter, lần đầu khoảng 6 phút
```

Script của repo mô phỏng tìm file ở đúng đường dẫn `~/ardupilot/build/sitl/bin/arducopter`. Nếu repo đặt ở chỗ khác: `export ARDUPILOT_HOME=/duong/dan/ardupilot`.

### Bước 2: Lấy repo mô phỏng và cài Gazebo (một lần)

```sh
cd ~
git clone https://github.com/tienanbui1708/Drone_1kg_Simulation.git
cd Drone_1kg_Simulation
bash tools/setup/install_gazebo.sh    # cài Gazebo Harmonic, build ardupilot_gazebo, cần sudo và mạng
source ~/.profile
```

Script này cài gói bằng `apt` (cần `sudo`, đây là script cài đặt hệ thống, không phải lệnh `waf`), clone `ardupilot_gazebo` vào `~/ardupilot_gazebo` và ghi biến môi trường vào `~/.profile`.

### Bước 3: Chạy Gazebo cùng firmware

```sh
cd ~/Drone_1kg_Simulation
bash tools/start_gz.sh                # drone mang tải 1 kg (3,9 kg)
bash tools/start_gz.sh --khong-tai    # drone không tải (2,9 kg)
```

Script mở cửa sổ Gazebo và chạy firmware ở `--model JSON`. Log nằm ở `~/gz_live/gz.out` và `~/gz_live/sitl.out`.

### Bước 4: Bay thử bằng Mission Planner

1. Mở Mission Planner, chọn **TCP**, bấm Connect, nhập host `127.0.0.1`, cổng `5760`.
2. Tab Messages phải hiện `ArduCopter V4.7.3 (...)`.
3. Tab Data → Actions: chọn **Guided**, **Arm/Disarm**, **Takeoff** (10 m), rồi **RTL**.
4. Thả tải bằng tay trong Gazebo: `bash tools/gz_detach.sh`.

### Dừng

```sh
bash tools/stop_gz.sh
```

Không đóng cửa sổ Gazebo hoặc terminal đang chạy khi chưa dừng, vì sẽ để lại tiến trình chạy ngầm.

### Sau khi sửa code

Build lại `./waf copter` (board `sitl`), chạy `stop_gz.sh`, rồi `start_gz.sh`. Xong việc, nhớ `./waf configure --board Pixhawk6C` trước khi build cho mạch thật.

### Lưu ý quan trọng

- **Lệch phiên bản tham số.** Repo mô phỏng ghim bản 4.6.3 và dùng tên cũ: `WPNAV_SPEED` (cm/s) và `RTL_ALT` (cm). Từ 4.7.x hai tham số này đã đổi thành `WP_SPD` (m/s) và `RTL_ALT_M` (m). Tên cũ bị **bỏ qua không báo lỗi**, nên trên firmware này drone sẽ RTL ở 15 m và bay 10 m/s thay vì 25 m và 4 m/s. Sau khi kết nối hãy đặt: `param set RTL_ALT_M 25` và `param set WP_SPD 4`. Các tham số khác (`FENCE_*`, `BATT_*`, `FS_*`) vẫn dùng được.
- Gazebo **không mô phỏng pin** (pin luôn 100%). Thử pin yếu thì dùng SITL thường với `SIM_BATT_VOLTAGE`.
- Cửa sổ 3D làm mô phỏng chậm. Cần số liệu chính xác thì chạy không cửa sổ.
- Các script `.sh` chạy trong WSL. README của repo mô phỏng dùng thêm các file `.ps1` để gọi từ PowerShell trên Windows, hai cách tương đương.

### Cách chung của ArduPilot (không cần repo của nhóm)

Với mô hình mẫu `iris` của plugin, dùng hai cửa sổ:

```sh
gz sim -v4 -r iris_runway.sdf
Tools/autotest/sim_vehicle.py -v ArduCopter -f gazebo-iris --model JSON --console --map
```

Cách này chỉ để thử nhanh. Drone Tarot 650 cần world và tham số của repo mô phỏng ở trên.

---

## Ghi chú cho trợ lý AI

- Người dùng viết tiếng Việt, mới làm quen dự án: trả lời bằng tiếng Việt, giải thích thuật ngữ. Commit message theo quy ước ArduPilot (`Subsystem: mô tả`).
- Đích thực tế là `Pixhawk6C` + Copter 4.7.3 trên nhánh `my-drone-stable`; không tự rebase lên `master`.
- Không tự nạp firmware, sửa tham số failsafe/arming hay điều khiển bay khi chưa được xác nhận.
- Khi cấu hình dự án thay đổi (sửa lỗi picolibc, thêm file tham số, đổi phiên bản), cập nhật lại tài liệu này.
