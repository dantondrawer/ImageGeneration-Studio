# ImageGeneration Studio

Công cụ web để **tạo và chỉnh sửa ảnh bằng OpenAI Images API** với API key của chính bạn. Giao diện và các tùy chỉnh mô phỏng trang Images trong OpenAI Playground.

**Link dùng:** https://dantondrawer.github.io/ImageGeneration-Studio/

- Chỉ 1 file `index.html`, không có server, không cần cài đặt.
- Mọi thứ chạy trong trình duyệt và gọi thẳng tới API của OpenAI.
- API key và lịch sử ảnh chỉ lưu trong trình duyệt của người dùng.

---

## Mục lục

1. [Bắt đầu nhanh](#1-bắt-đầu-nhanh)
2. [Giao diện](#2-giao-diện)
3. [Các tùy chỉnh](#3-các-tùy-chỉnh)
4. [Chỉnh sửa ảnh (Edit) và Mask](#4-chỉnh-sửa-ảnh-edit-và-mask)
5. [Lịch sử, Templates, xem ảnh lớn](#5-lịch-sử-templates-xem-ảnh-lớn)
6. [Bảo mật và quyền riêng tư](#6-bảo-mật-và-quyền-riêng-tư)
7. [Xử lý lỗi thường gặp](#7-xử-lý-lỗi-thường-gặp)
8. [Cập nhật và triển khai](#8-cập-nhật-và-triển-khai)
9. [Ghi chú kỹ thuật](#9-ghi-chú-kỹ-thuật)

---

## 1. Bắt đầu nhanh

1. Mở link ở trên (hoặc mở file `index.html` bằng Chrome/Edge).
2. Mục **API key**: dán key dạng `sk-...` (tạo tại platform.openai.com → API keys).
3. Tool tự tải danh sách model mà key được dùng. Chọn model trong ô **Model**.
4. Gõ mô tả vào ô **Prompt**, bấm nút mũi tên ↑ hoặc **Ctrl + Enter**.
5. Ảnh hiện ở khung bên phải. Rê chuột lên ảnh để **tải về / chỉnh sửa / xóa khỏi màn hình**, bấm vào ảnh để xem lớn.

## 2. Giao diện

| Khu vực | Chức năng |
|---|---|
| Thanh trên | **Docs** (tài liệu OpenAI), **Clear** (dọn khung ảnh, không xóa lịch sử), **History** (lịch sử đã lưu) |
| Cột trái | API key, Prompt, Model, Image settings, Advanced. Bấm tiêu đề mục để thu gọn/mở |
| Khung phải | Lưới ảnh. Ảnh mới nhất ở đầu. Khi đang tạo có hiệu ứng chờ, bật Partial images thì thấy ảnh xem trước |
| Dòng dưới cùng cột trái | Tổng số token đã dùng trong phiên |

## 3. Các tùy chỉnh

Mọi tùy chỉnh được **tự ghi nhớ** cho lần mở sau.

### API key
| Ô | Ý nghĩa |
|---|---|
| API key | Key OpenAI. Bấm **Show/Hide** để xem |
| Remember on this browser | Bỏ tick nếu dùng máy chung: key sẽ không được lưu lại |
| Organization ID | Không bắt buộc. Dùng khi key thuộc nhiều organization |
| Base URL | Không bắt buộc. Mặc định `https://api.openai.com/v1`. Dùng khi đi qua proxy/gateway tương thích OpenAI |

### Model
- Danh sách lấy từ tài khoản (`GET /v1/models`), bấm **↻** để tải lại.
- **Show all models**: hiện cả model không phải model ảnh.
- **Custom…**: gõ tên model bất kỳ.
- Có sẵn danh sách dự phòng: `gpt-image-2.6-sunburst`, `gpt-image-2.6-flare`, `gpt-image-2.5-*`, `gpt-image-2`, `gpt-image-1.5`, `gpt-image-1`, `gpt-image-1-mini`, `chatgpt-image-latest`, `dall-e-3`, `dall-e-2`.

### Image settings
| Tùy chỉnh | Giá trị | Gửi lên API |
|---|---|---|
| Size & orientation | Auto, Square 1024x1024, Portrait 1024x1536, Landscape 1536x1024, 2K 2560x1440, 4K 3840x2160, Custom (tự nhập `RộngxCao`) | `size` |
| Quality | Auto, Low, Medium, High, Extra high, Max | `quality`: `auto/low/medium/high/xhigh/max` |
| Complexity | Default, Low, Medium, High | `complexity` (Default = không gửi) |
| Input fidelity | Default, Low, High. Chỉ có tác dụng khi chỉnh sửa ảnh | `input_fidelity` |
| Number of images | 1–10. Mỗi ảnh là 1 request chạy song song | (gọi n lần) |

Model `dall-e-3` có Size/Quality riêng (Standard/HD) và thêm **Style** (Vivid/Natural). `dall-e-2` chỉ có size 256/512/1024.

### Advanced
| Tùy chỉnh | Giá trị | Gửi lên API |
|---|---|---|
| Output format | PNG, JPEG, WebP, SVG, GIF | `output_format` |
| Compression | 0–100, chỉ hiện với JPEG/WebP | `output_compression` |
| Background | Auto, Transparent (nền trong suốt, dùng PNG/WebP), Opaque | `background` |
| Moderation | Auto, Low (lọc nội dung ít chặt hơn) | `moderation` |
| Partial images | None, 1, 2, 3: xem trước ảnh mờ trong lúc tạo (streaming) | `stream`, `partial_images` |
| Extra parameters (JSON) | Thêm/ghi đè tham số bất kỳ, ví dụ `{"quality":"extra_high"}` | gộp vào body |

> **Lưu ý:** giá trị `xhigh`, `max` của Quality và `complexity` được đặt theo tên hiển thị trên Playground. Nếu API báo lỗi giá trị không hợp lệ, thông báo lỗi thường liệt kê giá trị đúng. Khi đó dùng ô **Extra parameters (JSON)** để ghi đè, hoặc sửa mảng `OPTS` trong `index.html`.

## 4. Chỉnh sửa ảnh (Edit) và Mask

- Gắn ảnh bằng nút **ghim**, **kéo thả** vào ô prompt, hoặc **Ctrl + V** dán ảnh.
- Có ảnh gắn kèm thì tool tự chuyển sang chế độ chỉnh sửa (`POST /v1/images/edits`). Model gpt-image nhận được nhiều ảnh tham chiếu cùng lúc.
- Bấm nhãn **image** dưới ảnh gắn kèm để đổi thành **MASK**. Mask là ảnh PNG cùng kích thước, **vùng trong suốt là vùng sẽ được vẽ lại**.
- Trên ảnh đã tạo, nút **Edit** (hoặc "Edit this image" khi xem lớn) đưa ảnh đó vào làm ảnh tham chiếu để chỉnh tiếp.
- Bỏ hết ảnh gắn kèm (nút ×) để quay về chế độ tạo mới.

## 5. Lịch sử, Templates, xem ảnh lớn

- **History**: mọi lần tạo thành công được lưu trong IndexedDB của trình duyệt. Bấm một dòng để đưa ảnh trở lại khung, bấm thùng rác để xóa, **Delete all** để xóa hết.
- **Templates**: một số prompt mẫu, bấm để điền vào ô Prompt.
- **Xem ảnh lớn** (bấm vào ảnh): prompt, revised prompt (nếu có), toàn bộ thông số, thời gian chạy, số token. Các nút **Download**, **Edit this image**, **Reuse settings** (nạp lại prompt + cài đặt), **Copy prompt**.
- Phím **Esc** đóng cửa sổ đang mở.

## 6. Bảo mật và quyền riêng tư

- **Không có server trung gian.** Trang chỉ là file tĩnh trên GitHub Pages. Request đi thẳng từ trình duyệt tới OpenAI.
- **API key** lưu trong `localStorage`, **ảnh và lịch sử** lưu trong `IndexedDB` **của trình duyệt đang dùng**. Người khác mở cùng link không thấy được.
- Ai có link đều dùng được tool, nhưng phải tự nhập API key của họ.
- Người dùng chung máy và chung trình duyệt **có thể** thấy key và lịch sử. Trên máy chung: bỏ tick *Remember on this browser*, xóa lịch sử sau khi dùng, hoặc dùng cửa sổ ẩn danh.
- Phía OpenAI: prompt và ảnh được gửi tới OpenAI để xử lý như mọi request API. Trong dashboard OpenAI, thành viên cùng organization/project có quyền có thể thấy mức sử dụng và chi phí. Muốn tách biệt, dùng key thuộc Project riêng.
- **Không bao giờ** ghi API key vào code hay commit lên repo.

## 7. Xử lý lỗi thường gặp

| Lỗi | Cách xử lý |
|---|---|
| `Incorrect API key provided` | Kiểm tra lại key, key có thể đã bị thu hồi |
| `You must be verified to use the model ...` | Tổ chức cần xác minh (Organization verification) trên platform.openai.com để dùng model gpt-image |
| `Invalid value: 'xhigh'` (hoặc tương tự) | Model không hỗ trợ giá trị đó. Chọn giá trị khác hoặc ghi đè bằng Extra parameters |
| `Billing hard limit reached` / `insufficient_quota` | Hết hạn mức, nạp thêm hoặc tăng limit |
| Không tải được danh sách model | Key sai, hoặc Base URL sai. Vẫn chọn được model dự phòng hoặc Custom |
| `Failed to fetch` | Mất mạng, bị tường lửa/extension chặn, hoặc Base URL không cho phép gọi từ trình duyệt (CORS) |
| Ảnh 4K/Max chạy lâu | Bình thường, có thể mất 1–2 phút. Bật Partial images để thấy tiến trình |

## 8. Cập nhật và triển khai

### Bật GitHub Pages (làm 1 lần)
Repo → **Settings** → **Pages** → *Source*: **Deploy from a branch** → Branch **main**, thư mục **/ (root)** → **Save**. Sau khoảng 1 phút trang chạy tại `https://dantondrawer.github.io/ImageGeneration-Studio/`.

### Sửa và cập nhật
- Sửa trực tiếp `index.html` trên GitHub (biểu tượng bút chì) rồi Commit, hoặc
- Sửa trên máy rồi:
  ```bash
  git add .
  git commit -m "Mô tả thay đổi"
  git push
  ```
- GitHub Pages tự cập nhật sau khoảng 1 phút. Nếu chưa thấy thay đổi, bấm **Ctrl + F5**.

### Chạy trên máy (không cần mạng nội bộ)
Mở trực tiếp file `index.html`. Nếu trình duyệt chặn, chạy server tĩnh:
```bash
python -m http.server 8765
```
rồi mở `http://localhost:8765/`.

## 9. Ghi chú kỹ thuật

| API | Dùng cho |
|---|---|
| `GET /v1/models` | Tải danh sách model |
| `POST /v1/images/generations` (JSON) | Tạo ảnh mới |
| `POST /v1/images/edits` (multipart: `image[]`, `mask`) | Chỉnh sửa ảnh |
| `stream: true` + `partial_images` | Nhận sự kiện SSE `*.partial_image` và `*.completed` |

- Model dòng `dall-e-*` dùng `response_format: b64_json` và bộ tham số riêng. Các model khác được coi là dòng gpt-image.
- Dữ liệu trình duyệt: `localStorage` (khóa bắt đầu bằng `imgstudio:`), IndexedDB `image-studio` / store `runs`.
- Cấu trúc code trong `index.html`: phần `<style>` (giao diện), HTML (cột cài đặt, lưới ảnh, History, lightbox, Templates), `<script>` (lưu trữ, danh sách model, `OPTS` cho size/quality theo dòng model, `buildParams`, `requestOne`, `generate`).
- Muốn thêm lựa chọn mới: sửa `BUILTIN_MODELS`, `OPTS`, hoặc thêm `<option>` trong HTML tương ứng.
