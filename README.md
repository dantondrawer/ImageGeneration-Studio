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
5. [Màn hình xem & sửa ảnh (vẽ, ghi chú, mask)](#5-màn-hình-xem--sửa-ảnh-vẽ-ghi-chú-mask)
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
5. Ảnh hiện ở khung bên phải. Rê chuột lên ảnh để **tải về / chỉnh sửa / xóa khỏi màn hình**.
6. **Bấm vào ảnh** để mở màn hình xem & sửa: vẽ/ghi chú lên ảnh, gõ mô tả ở ô **Describe edits** rồi Enter để sửa tiếp.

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

## 5. Màn hình xem & sửa ảnh (vẽ, ghi chú, mask)

Bấm vào một ảnh bất kỳ để mở. Bố cục giống trang xem ảnh của OpenAI Playground:

**Bên trái:** ảnh lớn, thanh công cụ, ô **Describe edits**.

| Công cụ | Phím tắt | Tác dụng |
|---|---|---|
| Select (mũi tên) | `V` | Chọn nét vẽ/ghi chú để kéo di chuyển, `Delete` để xóa, đổi màu khi đang chọn |
| Pen (bút) | `P` | Vẽ tự do lên ảnh (khoanh vùng, vẽ mũi tên, phác hình dáng…) |
| Text (T≡) | `T` | Bấm vào ảnh để đặt ghi chú chữ, Enter để chốt, Esc để hủy |
| Mask (chấm + x) | `M` | Tô vùng màu tím: **chỉ vùng này được vẽ lại**, phần còn lại giữ nguyên |
| Cỡ nét (chấm tròn) | | Bấm để đổi 3 cỡ: nhỏ / vừa / lớn |
| Màu (chấm đỏ) | | Chọn màu cho bút và chữ |
| Clear (chổi) | | Xóa toàn bộ nét vẽ, ghi chú, mask |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Shift+Z` hoặc `Ctrl+Y` | Hoàn tác / làm lại |
| ‹ › | `←` / `→` | Ảnh trước / ảnh sau trong khung |

**Ô Describe edits:** gõ mô tả chỉnh sửa rồi **Enter** (Shift+Enter để xuống dòng).
- Ảnh đang xem là **ảnh #1**. Bấm nút ghim, kéo thả hoặc Ctrl+V để thêm **ảnh tham khảo #2, #3…**, ví dụ: *"đổi tư thế nhân vật giống hình tham khảo số 2"*.
- Nét vẽ và ghi chú được **gộp vào ảnh #1** gửi đi. Tool tự thêm vào cuối prompt một câu dặn model làm theo ghi chú và xóa các nét vẽ khỏi ảnh kết quả.
- Vùng Mask được gửi dưới dạng file `mask.png` (vùng tô = trong suốt = vùng được sửa).
- Dùng model, chất lượng, kích thước… đang chọn ở cột trái. Mỗi lần gửi tạo 1 ảnh.
- Trong lúc chờ có hiệu ứng "Editing…", bật Partial images thì thấy ảnh xem trước. Xong, màn hình tự chuyển sang ảnh mới, ảnh mới cũng có trong khung ảnh và History.

**Bên phải:**
- Ảnh đầu vào (thumbnail) của lần tạo/sửa đó, prompt, revised prompt (nếu có).
- Thông số: model, quality, size, complexity, format, chế độ (generate / edit / edit + mask), **text input / image input / output tokens**, thời gian chạy.
- **Code**: code mẫu để gọi lại đúng request này bằng **curl / Python / JavaScript** (nút Copy). Không chứa API key, dùng biến môi trường `OPENAI_API_KEY`.
- **Download**: tải ảnh. **Copy**: copy ảnh vào clipboard để dán vào chat, Word, Photoshop…
- Link nhỏ: *Use as reference in sidebar* (đưa ảnh vào ô Prompt bên trái), *Reuse prompt & settings*, *Copy prompt*.
- `Esc` để đóng.

### Lịch sử, Templates
- **History**: mọi lần tạo/sửa thành công được lưu trong IndexedDB của trình duyệt. Bấm một dòng để đưa ảnh trở lại khung, bấm thùng rác để xóa, **Delete all** để xóa hết.
- **Templates**: một số prompt mẫu, bấm để điền vào ô Prompt.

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
- Cấu trúc code trong `index.html`: phần `<style>` (giao diện), HTML (cột cài đặt, lưới ảnh, History, màn hình xem/sửa `#viewer`, popup Code, Templates), `<script>` (lưu trữ, danh sách model, `OPTS` cho size/quality theo dòng model, `buildParams`, `requestOne`, `runJob`, `generate`, phần Viewer: vẽ/ghi chú/mask, `sendEdit`, `codeSnippets`).
- Nét vẽ lưu ở dạng đối tượng (`V.objs`) theo tọa độ pixel của ảnh gốc, nên ảnh gửi đi và mask luôn đúng kích thước ảnh. Câu dặn thêm vào prompt khi có ghi chú nằm ở hằng `ANNOT_NOTE`.
- Muốn thêm lựa chọn mới: sửa `BUILTIN_MODELS`, `OPTS`, hoặc thêm `<option>` trong HTML tương ứng.
