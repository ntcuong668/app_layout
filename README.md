# Yong Mei Layout Planner v3

Web app HTML chạy trực tiếp trên trình duyệt hoặc deploy lên GitHub Pages.

## Tính năng
- Tính số tem trên 1 khổ in
- Tự xoay tem 90° để chọn phương án tối ưu
- Tính đúng số khổ cần in
- Tính đúng chiều dài cuộn in theo công thức:
  - chiều dài cuộn = số khổ cần in × khổ giấy dọc
- Xuất PDF
- Xuất ảnh layout PNG
- In trực tiếp
- Preset Yong Mei 320x450 mm

## Cách dùng trên GitHub Pages
1. Upload toàn bộ file trong thư mục này lên repo GitHub
2. Vào Settings → Pages
3. Chọn branch chứa file `index.html`
4. Save

## Ghi chú
App dùng CDN cho `html2canvas` và `jsPDF`, nên khi xuất PDF/PNG cần có internet.
