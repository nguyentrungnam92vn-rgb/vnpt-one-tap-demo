# vnpt-one-tap-demo
1 chạm dành cho người không rành công nghệ số
import html
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import parse_qs

REQUESTS = []

BASE_HTML = """<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Hỗ trợ số 1 Chạm</title>
  <style>
    body { font-family: system-ui, sans-serif; margin: 0; background: #f3f6fb; color: #111827; padding: 16px; }
    .wrap { max-width: 520px; margin: auto; }
    h1 { font-size: 24px; margin: 4px 0 8px; color: #0b57d0; }
    p.sub { font-size: 16px; margin: 0 0 18px; color: #374151; }
    .btn {
      display: block; width: 100%; box-sizing: border-box;
      padding: 18px 16px; margin-bottom: 14px;
      border-radius: 14px; border: 0;
      font-size: 20px; font-weight: 700; text-align: center;
      text-decoration: none; cursor: pointer;
    }
    .blue { background: #0b57d0; color: #fff; }
    .green { background: #15803d; color: #fff; }
    .orange { background: #c2410c; color: #fff; }
    .gray { background: #e5e7eb; color: #111827; }
    .card { background: #fff; padding: 18px; border-radius: 14px; box-shadow: 0 2px 8px rgba(0,0,0,.06); margin-bottom: 14px; }
    label { display: block; font-size: 18px; font-weight: 600; margin-bottom: 6px; }
    input, select {
      width: 100%; box-sizing: border-box; font-size: 18px;
      padding: 12px; margin-bottom: 14px; border-radius: 10px; border: 1px solid #cbd5e1;
    }
    .ok { background: #dcfce7; color: #166534; padding: 16px; border-radius: 12px; font-size: 18px; font-weight: 600; margin-bottom: 14px; }
    .item { border-bottom: 1px solid #e5e7eb; padding: 10px 0; font-size: 17px; }
    .item:last-child { border-bottom: 0; }
  </style>
</head>
<body>
  <div class="wrap">
    __BODY__
  </div>
</body>
</html>"""


class SimpleHandler(BaseHTTPRequestHandler):
    def send_page(self, body):
        content = BASE_HTML.replace("__BODY__", body).encode("utf-8")
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.end_headers()
        self.wfile.write(content)

    def do_GET(self):
        if self.path == "/gui":
            body = """
            <h1>Gửi yêu cầu nhanh</h1>
            <p class="sub">Điền tên và chọn việc cần làm. Không cần đăng nhập.</p>
            <form class="card" method="POST" action="/gui">
              <label>Họ tên của bác / anh / chị</label>
              <input name="name" required placeholder="Ví dụ: Nguyễn Văn Bình" />
              <label>Cần hỗ trợ việc gì?</label>
              <select name="topic">
                <option>Xác nhận cư trú / giấy tờ</option>
                <option>Đăng ký khai sinh</option>
                <option>Chứng thực bản sao</option>
                <option>Hỏi cách đóng học phí / xem điểm</option>
              </select>
              <button class="btn blue" type="submit">BẤM ĐỂ GỬI NGAY</button>
            </form>
            <a class="btn gray" href="/">← Quay lại màn hình chính</a>
            """
            self.send_page(body)
            return

        if self.path == "/huong-dan":
            body = """
            <h1>Hướng dẫn từng bước</h1>
            <div class="card">
              <div class="item"><b>Bước 1:</b> Chuẩn bị Căn cước công dân (CCCD).</div>
              <div class="item"><b>Bước 2:</b> Quay lại và bấm nút xanh <b>“Cần làm giấy tờ”</b>.</div>
              <div class="item"><b>Bước 3:</b> Nhập tên rồi bấm <b>“Gửi ngay”</b>. Cán bộ sẽ xem và gọi lại hỗ trợ.</div>
            </div>
            <a class="btn gray" href="/">← Quay lại màn hình chính</a>
            """
            self.send_page(body)
            return

        if self.path == "/danh-sach":
            items = "".join(
                f"<div class='item'><b>{html.escape(r['name'])}</b><br/>{html.escape(r['topic'])} — <i>Đang chờ hỗ trợ</i></div>"
                for r in reversed(REQUESTS)
            ) or "<div class='item'>Chưa có yêu cầu nào.</div>"
            body = f"""
            <h1>Danh sách chờ hỗ trợ</h1>
            <p class="sub">Màn hình dành cho cán bộ xã / giáo viên xem nhanh.</p>
            <div class="card">{items}</div>
            <a class="btn gray" href="/">← Quay lại màn hình chính</a>
            """
            self.send_page(body)
            return

        body = """
        <h1>Hỗ trợ số 1 Chạm</h1>
        <p class="sub">Bấm vào 1 nút lớn bên dưới để bắt đầu:</p>
        <a class="btn blue" href="/gui">1. Cần làm giấy tờ / Gửi yêu cầu</a>
        <a class="btn green" href="/huong-dan">2. Xem hướng dẫn từng bước</a>
        <a class="btn orange" href="tel:0862518356">3. Gọi người hỗ trợ trực tiếp</a>
        <a class="btn gray" href="/danh-sach">Cán bộ xem danh sách</a>
        """
        self.send_page(body)

    def do_POST(self):
        if self.path == "/gui":
            length = int(self.headers.get("Content-Length", 0))
            data = parse_qs(self.rfile.read(length).decode("utf-8"))
            name = data.get("name", [""])[0].strip()
            topic = data.get("topic", [""])[0].strip()
            if name:
                REQUESTS.append({"name": name, "topic": topic})
            body = f"""
            <div class="ok">Đã gửi thành công! Cán bộ đã nhận yêu cầu của {html.escape(name)}.</div>
            <div class="card">
              <div class="item"><b>Việc đã chọn:</b> {html.escape(topic)}</div>
              <div class="item">Nếu cần gấp, bấm nút màu cam để gọi trực tiếp.</div>
            </div>
            <a class="btn orange" href="tel:0862518356">Gọi người hỗ trợ</a>
            <a class="btn gray" href="/">← Về màn hình chính</a>
            """
            self.send_page(body)

    def log_message(self, format, *args):
        return


if __name__ == "__main__":
    server = HTTPServer(("127.0.0.1", 8081), SimpleHandler)
    print("Dang chay tai http://127.0.0.1:8081")
    server.serve_forever()
