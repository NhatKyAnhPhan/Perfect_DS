# PerfectDS

<p align="center">
  <a href="https://github.com/NhatKyAnhPhan/Perfect_DS/releases/download/v1.0.0/perfectds.exe">
    <img src="https://img.shields.io/badge/T%E1%BA%A2I%20PERFECTDS-WINDOWS%2010%2F11%20%C2%B7%2064--BIT-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Tải PerfectDS cho Windows 10/11 64-bit">
  </a>
</p>

**Trình quản lý phân vùng và dung lượng lưu trữ dành cho Windows.**

PerfectDS giúp bạn xem bố cục ổ đĩa, quản lý phân vùng và tìm các tệp đang chiếm dung lượng — trong một ứng dụng desktop tiếng Việt gọn gàng, dễ sử dụng.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows11&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Language-Rust-orange?logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Interface-Vietnamese-008577" alt="Giao diện tiếng Việt">
</p>

> **Lưu ý:** Thao tác phân vùng có thể gây mất dữ liệu. Hãy sao lưu dữ liệu quan trọng trước khi sử dụng.

## Ảnh giao diện

### Quản lý ổ đĩa

<table>
  <thead>
    <tr>
      <th>Giao diện sáng</th>
      <th>Giao diện tối</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="docs/images/disk-management.png" alt="PerfectDS — quản lý ổ đĩa, giao diện sáng"></td>
      <td><img src="docs/images/disk-management-dark.png" alt="PerfectDS — quản lý ổ đĩa, giao diện tối"></td>
    </tr>
  </tbody>
</table>

### Quản lý lưu trữ

<table>
  <thead>
    <tr>
      <th>Giao diện sáng</th>
      <th>Giao diện tối</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="docs/images/storage-management.png" alt="PerfectDS — quản lý lưu trữ, giao diện sáng"></td>
      <td><img src="docs/images/storage-management-dark.png" alt="PerfectDS — quản lý lưu trữ, giao diện tối"></td>
    </tr>
  </tbody>
</table>

## Tính năng

### Quản lý phân vùng

- Xem thông tin ổ đĩa, bảng phân vùng GPT/MBR/RAW, dung lượng, vùng trống và trạng thái.
- Theo dõi bố cục đĩa trực quan; chọn phân vùng trực tiếp trên sơ đồ.
- Tạo, chia, mở rộng, sắp xếp, định dạng và xóa phân vùng; đổi ký tự ổ đĩa.
- Chuyển dung lượng từ phân vùng dữ liệu sang ổ hệ thống, ví dụ từ D: sang C:.
- Khởi tạo đĩa RAW theo GPT hoặc xóa sạch toàn bộ đĩa.

### Quản lý lưu trữ

- Tìm ứng dụng đã cài và xem các tệp liên quan, được nhóm theo ổ đĩa.
- Quét tệp tạm Windows, nội dung Downloads, cache trình duyệt và Thùng rác.
- Lọc theo tên, nhà phát hành, đường dẫn và ổ đĩa.
- Chọn xóa từng tệp; mặc định chuyển vào Thùng rác, có tùy chọn xóa vĩnh viễn.

### An toàn và tiện ích

- Yêu cầu quyền Administrator để thực hiện thao tác ghi lên đĩa.
- Bảo vệ các phân vùng Boot/System/Reserved khỏi thao tác xóa và định dạng.
- Phát hiện BitLocker và chặn các thao tác không được hỗ trợ khi BitLocker đang bật.
- Có xác nhận riêng cho thao tác nguy hiểm và ghi nhật ký hoạt động.
- Giao diện tiếng Việt, hỗ trợ font hệ thống và có CLI cho chẩn đoán nâng cao.

## Yêu cầu

- Windows 10/11 64-bit.
- Quyền Administrator để tạo, chia, di chuyển, định dạng hoặc xóa phân vùng.
- Không cần cài .NET hay Visual C++ Redistributable.

Khi chạy không có quyền Administrator, ứng dụng vẫn có thể hiển thị thông tin đĩa nhưng các thao tác ghi sẽ bị khóa. Chọn **Chạy với quyền Admin** trong ứng dụng hoặc mở EXE bằng **Run as administrator**.

## Bắt đầu sử dụng

1. Mở `PerfectDS.exe` và cấp quyền Administrator khi cần.
2. Chọn ổ đĩa ở thanh bên. Ổ chứa Windows được đánh dấu **SYS**.
3. Chọn phân vùng trong danh sách hoặc trên sơ đồ bố cục đĩa.
4. Chọn thao tác trên thanh công cụ và kiểm tra kỹ thông tin trước khi xác nhận.
5. Với thao tác nguy hiểm, nhập từ khóa xác nhận được hiển thị trong ứng dụng.

### Quản lý lưu trữ

1. Mở tab **Quản lý lưu trữ** để quét ứng dụng và các nhóm tệp rác.
2. Lọc danh sách bằng ô tìm kiếm hoặc chọn ổ đĩa ở thanh bên.
3. Chọn ứng dụng để xem các tệp liên quan, hoặc mở một nhóm tệp rác.
4. Chọn tệp cần dọn và xác nhận chuyển vào Thùng rác hoặc xóa vĩnh viễn.

Mỗi nhóm tệp rác hiển thị tối đa 400 mục; danh sách tệp của ứng dụng tối đa 3.000 mục. Tổng số lượng và dung lượng vẫn được tính đầy đủ. Đóng trình duyệt trước khi dọn cache để tránh lỗi tệp đang được sử dụng.

Nhật ký thao tác được lưu tại `%LOCALAPPDATA%\PerfectDS\operations.log`.

## Lưu ý khi thao tác với phân vùng

- Sao lưu dữ liệu trước khi chia, di chuyển, định dạng hoặc xóa phân vùng. Không tắt máy hay rút nguồn giữa lúc thao tác.
- Windows có thể giới hạn dung lượng thu nhỏ do dữ liệu hoặc các tệp hệ thống không thể di chuyển.
- Mở rộng phân vùng chỉ khả dụng khi vùng trống nằm liền ngay sau phân vùng đó.
- Thu nhỏ chỉ hỗ trợ NTFS/ReFS. PerfectDS không cho chia, mở rộng, chuyển dung lượng hoặc định dạng phân vùng khi BitLocker đang bật.
- Các thao tác di chuyển dữ liệu có thể mất nhiều thời gian; thời lượng phụ thuộc vào toàn bộ dung lượng phân vùng, không chỉ dung lượng đang sử dụng.
- Khi chuyển dung lượng sang C:, nên chạy PerfectDS từ một ổ khác ổ nguồn. Ứng dụng có thể yêu cầu đóng tiến trình đang sử dụng ổ nguồn.
- Các thao tác di chuyển hiện hỗ trợ đĩa GPT. Hãy đọc kỹ nội dung xác nhận trong ứng dụng trước khi tiếp tục.

> PerfectDS từ chối xóa một số đường dẫn hệ thống quan trọng. Dù vậy, hãy kiểm tra kỹ các tệp đã chọn — đặc biệt là tệp của ứng dụng đang sử dụng — trước khi xóa.

## Build từ mã nguồn

Cần Rust stable với MSVC toolchain và Windows SDK. Nếu có `rc.exe` trong Windows SDK, icon và thông tin phiên bản sẽ được nhúng vào EXE.

```powershell
cd disk_partition_mgr
cargo test
cargo build --release
```

Sau khi build, các tệp thực thi nằm tại:

```text
disk_partition_mgr\target\release\perfectds.exe
disk_partition_mgr\target\release\dpm-cli.exe
```

## CLI

`dpm-cli.exe` cung cấp lệnh kiểm tra đĩa và lập kế hoạch di chuyển phân vùng:

```powershell
dpm-cli.exe inspect
dpm-cli.exe inspect --disk \\.\PhysicalDrive1
dpm-cli.exe inspect --disk \\?\C:\test\disk.vhd

dpm-cli.exe plan-move --disk \\.\PhysicalDrive1 --partition 2 --direction right --offset-sectors 16 --dry-run
dpm-cli.exe plan-move --disk \\.\PhysicalDrive1 --partition 2 --direction right --offset-sectors 16 --apply
```

- `plan-move` mặc định chạy ở chế độ `dry-run`; chỉ ghi đĩa khi có `--apply`.
- Đọc/ghi đĩa vật lý cần quyền Administrator. Chỉ dùng `--apply` khi đã hiểu rõ rủi ro.

## Mã nguồn

Ứng dụng được viết bằng Rust, dùng `egui/eframe` cho giao diện và Windows Storage API cho thao tác lưu trữ.

```text
disk_partition_mgr/
├── assets/       # Tài nguyên giao diện
└── src/
    ├── bin/      # Entry point GUI và CLI
    ├── gui/      # Giao diện ứng dụng
    ├── storage.rs
    ├── ops.rs
    ├── relocate.rs
    ├── disk_info.rs
    └── planner.rs
```

## Giấy phép

Dự án cá nhân, sử dụng nội bộ. Nếu phát hành rộng rãi, hãy kiểm tra giấy phép của các thư viện phụ thuộc.
