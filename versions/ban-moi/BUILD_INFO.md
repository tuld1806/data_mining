# Thông tin biên dịch

Ngày kiểm tra bản biên tập: 20/12/2026 (Asia/Saigon). Tệp chính là `main.tex`. PDF đi kèm được biên dịch bằng Tectonic 0.17.0 (XeTeX/XeLaTeX), BibTeX và xdvipdfmx, với font TeX Gyre Termes.

Tectonic đọc các tệp font trực tiếp trong bản sao tạm dùng để biên dịch. Để biên dịch từ thư mục nguồn, dùng XeLaTeX với TeX Gyre Termes trên máy hoặc trên Overleaf.

Lệnh: `latexmk -xelatex -interaction=nonstopmode -halt-on-error -file-line-error main.tex`.

Nhật ký biên dịch có cảnh báo về mẫu ngắt từ tiếng Việt và phiên bản PDF của hình nguồn. Kiểm tra nhật ký đối với tràn lề, ký tự thiếu và tham chiếu chưa xác định đều đạt. Chưa kiểm thử trực tiếp trên Overleaf.
