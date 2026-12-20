# Báo cáo TwinMarket — dự án Overleaf

1. Trên Overleaf chọn **New Project → Upload Project**, chọn ZIP này.
2. Mở phần cài đặt dự án, chọn **Compiler: XeLaTeX** và **Main document: main.tex**.
3. Chọn **Recompile**.

## Chỉnh sửa

- `config.tex`: giảng viên, địa điểm/thời gian, tên đề tài, nhóm và lớp.
- `frontmatter/cover.tex`: bố cục bìa và danh sách thành viên.
- `chapters/`: nội dung sáu chương.
- `tables/`, `appendices/`, `references.bib`: bảng, phụ lục, tài liệu tham khảo.
- `assets/`: các hình PDF và logo. Các đường dẫn đều tương đối.

Giảng viên hiện là **PGS. TS. Phan Xuân Hiếu**; dòng cuối bìa là **HÀ NỘI, 11/2023** theo yêu cầu. Mốc 11/2023 sớm hơn bài báo NeurIPS 2025 và không khớp mã lớp 2627I; hãy chỉnh trong `config.tex` nếu cần thống nhất thời gian.

Biên dịch local: `latexmk -xelatex -interaction=nonstopmode -halt-on-error -file-line-error main.tex`. Logo PDF đã có sẵn; không cần shell-escape, Inkscape hoặc tải tài nguyên từ mạng.

Phạm vi báo cáo: giải thích, phân tích và phản biện kết quả tác giả công bố; nhóm không chạy lại TwinMarket. ZIP không gồm PDF bài gốc, slide hoặc báo cáo mẫu vì chúng không tham gia biên dịch. Bản gốc được giữ ngoài ZIP tại thư mục dự án.

Đã kiểm chứng biên dịch local từ bản giải nén sạch; chưa kiểm thử trực tiếp trên Overleaf.
