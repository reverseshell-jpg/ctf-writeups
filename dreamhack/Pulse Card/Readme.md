# Pulse Card

Category: Web exploit

Difficult: Gold-III

Exploit chains: XSS + Jail Escape + Cookie Theft

------
## Analysis
### app.py
`TOKENS`: biến toàn cục, dạng dict lưu trữ dạng key - value
`current_sid`:
  + Lấy ra giá trị sid trong cookie
  + nếu không có trả về sid giá trị ngẫu nhiên
`attach_sid`:
  + Trả về header set-cookie với value là sid trong response
`widget_for_sid`:
  + kiểm tra xem tên file, sid được truyền vào có phải là property của WIDGETS không
`/export`:
  + gọi hàm `current_sid` gán vào sid
  + lấy giá trị trong header `X-Card-Token` đặt vào biến token 
  + Tìm giá trị của key token trong `TOKENS` và so sánh với sid, nếu khác sẽ báo bad token
  + Kiểm tra xem giá trị của request header `Content-Type` có phải là `application/javascript` không
  + Lấy hết toàn bộ data trong phần body(dạng raw) lưu vào 1 file .js tên random
  + Lưu vào WIDGETS(key-value) với key là tên file js còn value là sid 
  + Response trả về tên file js đồng thời gọi hàm `attach_sid`
`/preview`:
  + gọi hàm `current_sid` gán vào sid 
  + tạo random token
  + lưu key là token và value là sid trong `TOKENS`
  + response là render preview.html trong đó có trả về chuỗi token(trong preview.html có thẻ <script> tạo property CARD_TOKEN thuộc object window với giá trị là token)
  + Gán thêm header [Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)
  + Từ  /preview, XMLHttpRequest(AJAX), WebSocket, fetch(), <a ping>hoặc EventSource chỉ cho fetch tới same-origin
`/review`:
  + gọi hàm `current_id` gán vào sid
  + lấy giá trị từ param `widget` gán vào widget_name
  + kiểm tra xem tên file có hợp lệ
  + widget_for_sid để kiểm tra xem file mà user input có sở hữu hợp lệ không
  + tạo response bằng cách render review.html (trong review.html dùng thẻ <script> với thuộc tính src để mở file js)
  + gán thêm header [Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)
  + Từ /review, XMLHttpRequest, WebSocket, fetch(), <a ping> được gửi request tới bất kỳ url nào trừ data: blob: filesystem: schemes
`/report`:
  + nhận giá trị truyền vào kiểm tra xem có bắt đầu bằng `http://` hoặc `https://` không
  + sẽ để bot(bot.py) nhận giá trị url
### bot.py
  + lưu giá trị của flag vào FLAG
  + khởi tạo bot webdriver.Chrome
  + cho bot get tới http://localhost:5000/review => load origin là `http://localhost:5000`
  + thêm cookie vào bot, gán giá trị FLAG vào cookie, cookie chỉ có giá trị ở path /review có nghĩa là chỉ khi bot truy cập vào http://localhost:5000/review mới có cookie
  + sau đó bot truy cập url do người dùng truyền vào /report trong app.py
### preview.html
  + tạo property CARD_TOKEN thuộc object window với giá trị là token
  + lắng nghe [postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) từ trang có origin là null
  + đưa vào hàm run() để kiểm tra xem data nhận được có chứa từ trong black list không, nếu không thì dùng Function + with(jail) để thực thi code
## Vulnerability hunting
  + dễ thấy: để lấy được flag -> đọc cookie của bot -> bot truy cập vào /review. Tuy nhiên để đọc được cookie khi bot truy cập vào review cần thực thi được mã js và gửi tới server của attacker
  + vậy cần tìm điểm có thể chạy được js trong hệ thống -> /review (vì <script> với thuộc tính src mở file js sẽ thực thi câu lệnh js bên trong) -> cần phải upload file js - /export -> Tuy nhiên để upload được file js phải sở hữu 1 property trong TOKENS
  + để có được property trong TOKENS cần truy cập /preview vì nó sẽ trả về token trong response và sid sẽ có trong header set-cookie(browser sẽ ghi nhớ cookie, giá trị và tự động thêm trong cách request tiếp theo)
  + Nói thêm:
    + nếu mọi người truy cập vào /preview để lấy giá trị token trong response rồi upload file js thì dù bạn có thành công bot cũng không thể truy cập qua /review và thực thi file js vì không có sid của bạn
    + nếu mọi người truy cập vào /preview để lấy giá trị token trong response rồi setup 1 file html trên server để lừa bot thực hiện upload với token lấy thì cũng không được vì trong các broswer hiện đại cookie là 1 trong những [header bị cấm thay đổi trong quá trình yêu cầu](https://developer.mozilla.org/en-US/docs/Glossary/Forbidden_request_header) 
  + sau khi truy cập /preview làm thế nào để thực thi và truy cập các, xem lại preview.html có thể thấy /preview có lắng nghe [window.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) và thực thi data
  + Để postMessage cần dùng window.open() để load trang mới -> cần thực thi được js
  + để khởi attack cần có điểm khởi đầu thực js -> tự host 1 file html set content-type: text/html để driver.get(url) truy cập và thực thi mã js
  + Tiếp theo để giải quyết các hạn chế trong /preview.html cần nghiên cứu các [giá trị thuộc tính sandbox của iframe](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe)
  + 

