# Login Page

Category: Web exploit

Vuln: SQLI(Time-base/Error-base)

# Analytics
+ Ban list: 'update', 'extract', 'lpad', 'rpad', 'insert', 'values', '~', ':', '+',
    'union', 'end', 'schema', 'table', 'drop', 'delete', 'sleep', 'substring',
    'database', 'declare', 'count', 'exists', 'collate', 'like', '!', '"',
    '$', '%', '&', '+', '.', ':', '<', '>', 'delay', 'wait', 'order', 'alter'
+ Nhìn chung trong challenge code logic khá đơn giản và dễ hiểu, tôi chỉ điểm qua 1 số điểm chính:
    + Để truy cập được vào `/login` thì bắt buộc phải có session
    + Để có session phải truy cập vào `/` với method post
    + Với mỗi session chỉ có 5 lần nhập sai mật khẩu, nếu lần thứ 6 nhập sai mật khẩu, mật khẩu sẽ bị thay đổi
    + Khi gửi post tới `/login` bắt buộc 2 trường `username` và `password` phải được điền
    + Truy vấn sau khi login được truyền thẳng vào biểu thức select không qua escape hoặc filter khác ngoài black list ban đầu
    + Sau khi thực hiện xong phép slect, lấy output của truy vấn select so sánh với username/password được truyền vào
# Exploit
##Time - base

 
