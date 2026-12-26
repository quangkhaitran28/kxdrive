<p><a href="https://kxdrive.kayxstudio.com"><img src="https://kxdrive.kayxstudio.com/assets/og.jpg" alt="kXdrive: Big folders. Full speed. Nothing lost." width="100%"></a></p>

# kXdrive

A Mac app that moves files between your computer, disks, memory cards and Google Drive. It sends many files at once to use your whole connection, then checks each one.

**[Download for Mac](https://github.com/quangkhaitran28/kxdrive/releases/latest/download/kXdrive.dmg)** · Apple chip, macOS 13.3 or later · [Website](https://kxdrive.kayxstudio.com) · [Privacy policy](https://kxdrive.kayxstudio.com/privacy)

## What it does

- **Uploads and downloads** many files side by side, picks up where it stopped if the network drops, and checks every file against Google's checksum.
- **Client link**: one button gives you a link to the folder, even while it is still uploading. It always asks before making anything public.
- **Paste a link**: copy a Google Drive link, choose “Download from a Drive Link…” in the menu bar, and it downloads to your Mac.
- **Queue**: jobs run one after another. Drag to reorder them, or run one now.
- **Memory cards**: pick the sessions and file types to copy, keep a second copy on a backup disk, zip only the RAW files for Drive. It can also eject the card when it is done.
- **Updates itself** when you quit, and tells you when work is finished.

## Install

1. Open `kXdrive.dmg` and drag kXdrive into **Applications**.
2. Open kXdrive. macOS will stop it the first time, because the app is not signed with a paid Apple Developer account. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
3. In kXdrive, open **Settings → Sign in to Google**. If Google says the app is not verified, click **Advanced** and carry on. Until Google reviews the app, it allows 100 people at most.

Coming from version 0.1.0? Download this version once and drag it over the old one. After that, kXdrive updates itself.

To check your download, compare its SHA-256 with the one on the [release page](https://github.com/quangkhaitran28/kxdrive/releases/latest):

```
shasum -a 256 ~/Downloads/kXdrive.dmg
```

## Tiếng Việt

kXdrive là app cho Mac, chuyển tệp giữa máy tính, ổ cứng, thẻ nhớ và Google Drive. App gửi nhiều tệp cùng lúc để dùng hết đường mạng, rồi kiểm lại từng tệp.

- **Tải lên, tải về** nhiều tệp cùng lúc, mất mạng thì nối tiếp, tệp nào cũng được so với bản gốc.
- **Link gửi khách**: bấm một nút là có link, kể cả khi thư mục còn đang tải lên. App luôn hỏi lại trước khi mở quyền xem.
- **Dán link để tải về**: copy link Google Drive, chọn “Dán link Drive để tải về…” trên thanh menu là tải về máy.
- **Hàng chờ**: các việc chạy lần lượt, kéo để đổi thứ tự hoặc chạy ngay.
- **Thẻ nhớ**: chọn buổi chụp và loại tệp, chép thêm sang ổ dự phòng, chỉ nén RAW khi lên Drive. App cũng có thể tự tháo thẻ khi xong.
- **Tự cập nhật** khi bạn thoát app, và báo khi xong việc.

**Cài đặt**

1. Mở `kXdrive.dmg`, kéo kXdrive vào **Applications**.
2. Mở kXdrive. Lần đầu macOS sẽ chặn, vì app chưa ký bằng tài khoản Apple Developer trả phí. Vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, kéo xuống dưới và bấm **Vẫn mở**.
3. Trong kXdrive, mở **Cài đặt → Đăng nhập Google**. Nếu Google báo chưa xác minh, bấm **Nâng cao** rồi đi tiếp. Khi Google chưa duyệt, app chỉ dùng được cho tối đa 100 người.

Đang dùng bản 0.1.0? Tải bản này một lần và kéo đè lên bản cũ. Từ đó về sau app tự cập nhật.

---

This repository holds the installer, not the source code. © 2026 Quang Khai TRAN. Open-source parts and their licences: [THIRD_PARTY.txt](THIRD_PARTY.txt).
