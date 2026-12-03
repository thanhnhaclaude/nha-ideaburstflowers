# Sổ luồng Cửa hàng & giao diện

## Trạng thái hiện tại
- Ảnh phục vụ từ domain của shop qua next/image (737c9fb).
- Tối ưu LCP mobile: ảnh hero nhỏ hơn (75d8672).

## Quyết định đã chốt
- CI chỉ kiểm tra; deploy FTP để dự phòng (576fa89).
- Gói định kỳ: ngày giao đầu tối đa 6 ngày sau ngày đăng ký. Stripe trừ tiền ngay lúc đăng ký rồi lặp theo chu kỳ; cho chọn xa hơn thì khách bị trừ lần hai trước khi nhận bó đầu. Số 6 nằm ở `SUB_MAX_DAYS` (`src/lib/delivery.ts`), `src/server/checkout.ts`, `hosting/static/api/checkout.php`.

- Cập nhật thư viện: Dependabot quét mỗi tuần và chờ bản mới ra đủ 7 ngày mới lấy; bản vá lỗ hổng vẫn vào ngay.

## Việc cần làm tiếp
Từ đợt rà soát 02/12, xếp theo mức quan trọng. Mục ghi "chờ chủ shop" chưa được làm khi chưa hỏi. Số mục giữ nguyên theo báo cáo rà soát; mục xong thì xoá, không đánh số lại.
2. Chờ chủ shop: giá TP002 ($25 cho 18 cành), 6 sản phẩm `"sample": true`, phí vùng, add-on. Danh sách "Cần bạn rà soát" trong README chưa mục nào xử lý, trong khi site đang bán.
3. Gói định kỳ nhận cả vùng phí $20 nhưng giao miễn phí; giao diện ghi "Kalispell & Flathead Valley". Chặn vùng `sameDay: false` ở `src/components/SubscriptionBuilder.tsx`, `src/server/checkout.ts`, `hosting/static/api/checkout.php`.
4. Địa chỉ khách nhập ở Stripe không được so với ZIP đã chọn ở giỏ. Chờ chủ shop chọn: kiểm tay theo `delivery_zip` trong Metadata, hay thêm webhook cảnh báo.
5. `.github/workflows/dependabot-auto-merge.yml`: chỉ job `merge` có quyền ghi.
6. `src/server/http.ts:48`: giới hạn tần suất tin giá trị đầu của `X-Forwarded-For`, khách tự đặt được. Kiểm tra proxy Hostinger gửi header nào rồi dùng giá trị proxy ghi.
7. Chờ chủ shop (đụng quyết định đã chốt): cách B không được CI build. Thêm `npm run build:static` vào `ci.yml`, hoặc xoá cách B (613 dòng) và bỏ luật sửa API hai nơi.
8. Chưa có test cho tính giá và khung ngày giao trong `src/server/checkout.ts`.
9. Chờ chủ shop: 3 PR Dependabot bản lớn đang mở (typescript 7, @types/node 26, fetch-metadata 3).
10. Chờ chủ shop: kiểm tra cài đặt email trong Stripe (biên nhận cho khách, thông báo thanh toán cho shop). Trang cảm ơn đang hứa có biên nhận; site không tự gửi mail đơn hàng.
11. CI dùng Node 20 (hết hỗ trợ 04/2026): đổi sang 22 ở 2 workflow.
12. `src/server/inquiry.ts:87`: gửi mail lỗi thì ghi thêm nội dung form vào log.
13. [từ seo] `src/app/sitemap.ts:8`: bỏ `lastModified: now` ở trang tĩnh, danh mục, sản phẩm.

## Nhật ký
- 2026-12-03 — Vá nodemailer 10.6.1 lên 10.6.3 (GHSA-w5r8-mmxv-957g, Hostinger báo) — (commit này)
- 2026-12-03 — Dependabot: quét hằng tuần, chỉ lấy bản đã ra đủ 7 ngày (bản vá bảo mật không chờ) — (commit này)
- 2026-12-02 — Gói định kỳ: giới hạn ngày giao đầu 6 ngày ở giao diện, API Node và PHP (mục 1 đợt rà soát). Đã thử bản Node trên máy; bản PHP chưa chạy thử vì máy không có PHP — (commit này)
- 2026-12-02 — Rà soát toàn bộ dự án, ghi 13 việc vào sổ; xoá mã thừa (đánh giá site cũ, 2 icon, `isSameDayOpen`, `stats.rating`, 5 class CSS); xoá nhánh `fix/patch-vulnerabilities-…` trên GitHub; thêm `.github/`, `package.json` vào phạm vi luồng — (commit này)
- 2026-10-30 — Tạo sổ luồng từ CLAUDE.md và lịch sử commit — (commit này)
