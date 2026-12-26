# Cập nhật sitemap khi thêm nội dung

**Tóm tắt:** cva4.com, Gym và Rubik tự tạo sitemap mỗi lần build, bạn chỉ cần push. Lotto và Sleep phải sửa `sitemap.xml` bằng tay. Không cần gửi lại sitemap trong Search Console mỗi lần thêm trang.

## 1. Theo từng site

| Site | Sitemap | Cách tạo | Khi thêm trang |
|---|---|---|---|
| cva4.com | `/sitemap.xml` → `/en/sitemap.xml`, `/vi/sitemap.xml` | Hugo tự tạo | Push. Nên thêm `lastmod` (mục 2) |
| /gym/ | `/gym/sitemap-index.xml` → `sitemap-0.xml` | Astro tự tạo | Push. Trang noindex mới phải thêm vào `filter` |
| /rubik/ | `/rubik/sitemap-index.xml` → `sitemap-0.xml` | Astro tự tạo | Push. Trang noindex mới phải thêm vào `filter` |
| /lotto/ | `/lotto/sitemap.xml` | **Sửa tay** | Thêm `<url>` cho trang mới (mục 3) |
| /sleep/ | `/sleep/sitemap.xml` | **Sửa tay** | Đổi `lastmod`; thêm `<url>` nếu có trang mới |

Số URL trên web ngày 26/12/2026: cva4.com 93 (Anh) + 91 (Việt), Gym 453, Rubik 1.872, Lotto 27, Sleep 1.

## 2. cva4.com (repo này)

1. Tạo `ten.md` và `ten.vi.md`. Hugo tự đưa cả hai vào sitemap và nối hreflang.
2. Thêm ngày vào front matter:

   ```yaml
   date: 2026-12-26      # blog: ngày đăng
   lastmod: 2026-12-26   # lần sửa nội dung đáng kể gần nhất
   ```

   Không có `date` hoặc `lastmod` thì trang vẫn vào sitemap nhưng thiếu `<lastmod>`. Các bài hướng dẫn TTS và coding hiện đều như vậy. Có `lastmod` thì cuối bài hướng dẫn và blog cũng hiện ngày cập nhật.
3. Push lên `main`.

| Trường hợp | Kết quả trong sitemap (đã build thử) |
|---|---|
| Bài thường, không có ngày | Có, thiếu `<lastmod>` |
| Có `lastmod` hoặc `date` | Có, kèm `<lastmod>` |
| `draft: true`, hoặc `date` ở tương lai | Không, trang cũng không được build |
| Chỉ có `noindex: true` | **Vẫn có**, sai |
| `sitemap: {disable: true}` | Không |

Muốn ẩn một trang khỏi Google, dùng cả hai:

```yaml
noindex: true
sitemap:
  disable: true
```

Trang thẻ (`/tags/...`) cũng tự vào sitemap: 52 trong 93 URL tiếng Anh. Tránh đặt thẻ mới chỉ dùng cho một bài.

Xóa hoặc đổi tên trang: sitemap tự bỏ URL cũ, nhưng trang cũ vẫn mở được trên web (xem [ARCHITECTURE.md](ARCHITECTURE.md) mục 3).

## 3. Lotto và Sleep

Thêm vào trước `</urlset>`, ngày là hôm nay:

```xml
  <url>
    <loc>https://cva4.com/lotto/ten-trang.html</loc>
    <lastmod>2026-12-26</lastmod>
  </url>
```

- `<loc>` phải trùng từng ký tự với `<link rel="canonical">` của trang.
- Sửa nội dung trang có sẵn thì đổi `<lastmod>` của trang đó. Không đổi ngày hàng loạt khi nội dung không đổi.
- Xóa trang thì xóa luôn khối `<url>`.

## 4. Gym và Rubik

- Bộ lọc nằm ở `filter` trong `gym/astro.config.mjs` và `Rubik/astro.config.ts`.
- Gym: mục có `ready: false` trong `src/lib/nav.ts` tự bị loại; các trang `offline`, `programs/shared` loại sẵn.
- Rubik: loại trang gốc chuyển hướng ngôn ngữ và `/dev/`.

## 5. Thêm một site hoặc thư mục mới (ví dụ `/all/`)

1. Tạo sitemap trong repo của site đó.
2. Thêm đường dẫn vào `params.robotsSitemaps` trong `hugo.yaml` của repo này. `robots.txt` tự in ra.
3. Push site mới **trước**, rồi mới push repo này.
4. Gửi sitemap mới trong Search Console một lần.

## 6. Kiểm tra sau khi push

- [ ] GitHub → Actions xanh (Lotto, Sleep: "pages build and deployment").
- [ ] Mở sitemap trên web, tìm thấy URL mới. Chưa thấy thì đợi vài phút rồi Ctrl+F5.
- [ ] Mở URL mới: không 404, xem nguồn trang không có `noindex`, `canonical` đúng.
- [ ] Thêm site mới: https://cva4.com/robots.txt có dòng sitemap mới.

## 7. Google Search Console

- Mỗi sitemap chỉ gửi **một lần**; Google tự đọc lại định kỳ. Có đúng 5 địa chỉ:

  ```
  https://cva4.com/sitemap.xml
  https://cva4.com/gym/sitemap-index.xml
  https://cva4.com/rubik/sitemap-index.xml
  https://cva4.com/lotto/sitemap.xml
  https://cva4.com/sleep/sitemap.xml
  ```

- Lần đầu: thêm thuộc tính loại **Miền** `cva4.com`, xác minh bằng bản ghi TXT ở DNS (giữ lại bản ghi sau khi xác minh), rồi vào **Sơ đồ trang web** gửi 5 địa chỉ. Chưa rõ người dùng đã làm bước này chưa, xem SEO-5 trong plan 001.
- Bài quan trọng cần lên nhanh: dán URL vào **Kiểm tra URL** → **Yêu cầu lập chỉ mục**.
- Google bỏ qua `priority` và `changefreq`, và chỉ dùng `lastmod` khi ngày đó chính xác. Địa chỉ "ping" sitemap đã ngừng hoạt động.
- Có trong sitemap không bảo đảm trang được lập chỉ mục.

Nguồn: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap · https://developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping
