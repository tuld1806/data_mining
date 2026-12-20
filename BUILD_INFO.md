# Thông tin biên dịch

Ngày kiểm tra: 10/12/2026 (Asia/Saigon). Tệp chính: `main.tex`. Compiler: XeLaTeX.

Công cụ kiểm tra local: XeTeX 0.999993, TeX Live 2022/dev/Debian; latexmk 4.76; BibTeX; xdvipdfmx 20210609; Poppler và Ghostscript 9.55.0. Font thân bài: TeX Gyre Termes.

Lệnh: `latexmk -xelatex -interaction=nonstopmode -halt-on-error -file-line-error main.tex`.

Bản ZIP được giải nén vào thư mục mới và biên dịch lại; PDF bàn giao lấy từ lần biên dịch sạch đó. Chưa kiểm thử trực tiếp trên Overleaf.

Môi trường local có cảnh báo babel thiếu mẫu ngắt từ tiếng Việt; đã kiểm tra không có tràn lề, ký tự thiếu, tham chiếu/trích dẫn chưa xác định. Các tài nguyên hình giữ nội dung PDF gốc, gồm cả raster vốn có; một số font không nhúng là resource kế thừa từ PDF nguồn, không thấy lỗi khi render.
