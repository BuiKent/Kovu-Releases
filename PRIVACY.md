# Quyền riêng tư / Privacy

Cập nhật 02/01/2027 · Updated 2 Jan 2027

[Tiếng Việt](#tiếng-việt) · [English](#english)

## Tiếng Việt

Favi không có máy chủ riêng, không cần tài khoản, không có quảng cáo. App không thu thập dữ liệu sử dụng và không tự gửi báo lỗi.

### Dữ liệu của bạn

- Video, ảnh bìa, danh mục, lịch sử xem, chỗ đang xem dở và cài đặt chỉ lưu trên máy này.
- Video xem online: Favi lưu tên, ảnh bìa, link và chỗ đang xem trên máy này. Xóa khỏi danh sách là mất.
- Để mở lại không phải tải lại: phần video online vừa xem (mặc định 300 MB, chỉnh được tới 2 GB trong Cài đặt) và link phát (tối đa 12 giờ) được giữ tạm trong bộ nhớ đệm của app. Xóa bộ nhớ đệm ở Cài đặt của app hoặc cài đặt của máy là mất.
- Video đã tải không hiện trong thư viện ảnh của máy, trừ khi bạn bật trong Cài đặt. Khi bật, app khác có quyền xem ảnh và video sẽ thấy được.
- Gỡ app là mất hết dữ liệu trên. Video đã lưu vào Thư viện ảnh vẫn còn.
- Đăng nhập ở tab Facebook: phiên đăng nhập nằm trong trình duyệt của app, chỉ dùng để tải video bạn xem được. Favi không thấy và không lưu mật khẩu.
- Link vừa sao chép: app chỉ đọc trên máy để gợi ý tải link Facebook, YouTube. Tắt được trong Cài đặt.
- Sao lưu danh sách (bản Android): tệp gồm link, tên, mô tả, danh mục, yêu thích và chỗ đang xem, lưu ở chỗ bạn chọn. Favi không gửi tệp đi đâu; ai có tệp thì đọc được danh sách.
- Chia sẻ bằng mã QR: mã QR chỉ chứa link video hoặc tên danh mục, được tạo và đọc ngay trên máy, không gửi qua máy chủ nào.

### Favi kết nối tới đâu

- Facebook: khi bạn tải hoặc xem online video Facebook, xem bình luận hoặc dùng tab Facebook.
- YouTube (Google): chỉ khi bạn tải hoặc xem online link YouTube (cả phụ đề, ảnh bìa và tên video hiện lúc chờ), hoặc khôi phục danh sách có video YouTube (lấy ảnh bìa) (bản Android).
- GitHub: kiểm bản mới của Favi (`BuiKent/Kovu-Releases`) qua `api.github.com`, tối đa mỗi ngày một lần (tắt được trong Cài đặt); tải bản cài Favi mới từ `github.com` và `release-assets.githubusercontent.com` khi bạn bấm Cập nhật (bản Android). Bộ tải yt-dlp nằm sẵn trong app, chỉ đổi theo bản Favi mới.
- Favi không gửi thông tin cá nhân, danh sách video hay lịch sử xem cho ai.

### Quyền ứng dụng (Android)

| Quyền | Mã Android | Dùng để |
| --- | --- | --- |
| Internet | `INTERNET` | Tải video, mở Facebook, kiểm bản mới |
| Trạng thái mạng | `ACCESS_NETWORK_STATE` | Biết đang dùng Wi-Fi hay 4G/5G, cho chế độ chỉ tải bằng Wi-Fi |
| Thông báo | `POST_NOTIFICATIONS` | Hiện tiến độ tải và nút phát. Android hỏi lần đầu mở app |
| Hiển thị trên ứng dụng khác | `SYSTEM_ALERT_WINDOW` | Bong bóng tải và khung phát nổi. Chỉ khi bạn cho phép |
| Chạy nền | `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC` | Tải tiếp khi bạn rời app |
| Phát nền | `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Phát khi bạn ra khỏi app và trong khung phát nổi |
| Bong bóng tải | `FOREGROUND_SERVICE_SPECIAL_USE` | Giữ bong bóng tải trên màn hình |
| Giữ máy thức | `WAKE_LOCK` | Màn hình sáng khi đang phát, máy không ngủ giữa lượt tải |
| Cài bản cập nhật | `REQUEST_INSTALL_PACKAGES` | Mở màn cài bản Favi mới đã tải. Android vẫn hỏi bạn trước khi cài |
| Máy ảnh | `CAMERA` | Quét mã QR video hoặc danh sách từ máy khác. Chỉ hỏi khi bạn bấm quét |
| Quyền nội bộ | `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Android tự thêm, để app khác không gửi lệnh vào Favi |

Favi không xin quyền danh bạ, vị trí, micro hay toàn bộ bộ nhớ.

### Video bạn tải

Chỉ tải video bạn có quyền lưu. Favi không liên kết với Meta, Facebook, Google hay YouTube.

### Liên hệ

Góp ý, hỏi đáp: `superkent.bui@gmail.com`

## English

Favi has no server of its own, no accounts and no ads. It collects no usage data and sends no crash reports.

### Your data

- Videos, thumbnails, categories, watch history, resume points and settings stay on this phone.
- Videos watched online: Favi keeps the title, thumbnail, link and resume point on this phone. Remove one from the list to delete them.
- So reopening is instant, recently streamed video (300 MB default, configurable up to 2 GB in Settings) and its playback link (up to 12 hours) are kept in the app cache. Clearing cache in app or phone settings removes them.
- Downloaded videos do not appear in the phone gallery unless you turn it on in Settings. When on, other apps with photo and video access can see them.
- Uninstalling removes all of it. Videos saved to the gallery stay.
- Logging in on the Facebook tab: the session stays in the app's browser and is only used to download videos you can view. Favi never sees or stores your password.
- Copied links: read on the phone only, to suggest Facebook and YouTube links. You can turn this off in Settings.
- List backup (Android): the file holds links, titles, descriptions, categories, favorites and resume points, and is saved where you choose. Favi never sends it anywhere; anyone with the file can read the list.
- QR code sharing: QR codes only hold video links or category names and are generated and read locally on the phone, with no server involved.

### Where Favi connects

- Facebook: when you download or stream a Facebook video, open comments or use the Facebook tab.
- YouTube (Google): only when you download or stream a YouTube link (including subtitles, and the thumbnail and title shown while loading), or restore a list with YouTube videos (to fetch thumbnails) (Android).
- GitHub: checks for Favi (`BuiKent/Kovu-Releases`) updates through `api.github.com` at most once a day (can be turned off in Settings), and downloads the new Favi installer from `github.com` and `release-assets.githubusercontent.com` when you tap Update (Android). The yt-dlp downloader is part of the app and only changes with a new Favi version.
- Favi sends no personal information, video list or watch history to anyone.

### App permissions (Android)

| Permission | Android name | Used for |
| --- | --- | --- |
| Internet | `INTERNET` | Download videos, open Facebook, check for updates |
| Network state | `ACCESS_NETWORK_STATE` | Tell Wi-Fi from mobile data, for Wi-Fi-only downloads |
| Notifications | `POST_NOTIFICATIONS` | Download progress and playback controls. Android asks the first time you open the app |
| Display over other apps | `SYSTEM_ALERT_WINDOW` | Download bubble and floating player. Only if you allow it |
| Background work | `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC` | Keep downloading after you leave the app |
| Background playback | `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Play after you leave the app and in the floating player |
| Download bubble | `FOREGROUND_SERVICE_SPECIAL_USE` | Keep the download bubble on screen |
| Keep awake | `WAKE_LOCK` | Screen stays on while playing; the phone stays awake during a download |
| Install updates | `REQUEST_INSTALL_PACKAGES` | Open the installer for a downloaded Favi update. Android still asks you first |
| Camera | `CAMERA` | Scan QR codes for videos or lists from another phone. Only asked when you tap scan |
| Internal permission | `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Added by Android so other apps cannot send commands to Favi |

Favi does not ask for contacts, location, microphone or full storage access.

### Videos you save

Only save videos you have the right to keep. Favi is not affiliated with Meta, Facebook, Google or YouTube.

### Contact

Questions and feedback: `superkent.bui@gmail.com`
