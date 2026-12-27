# پیام ● payam messenger

پیام یک پیام‌رسان وب با React و Vite، Express، Socket.IO و PostgreSQL است. داده‌ها روی خود دستگاه/سرور باقی می‌مانند (دیتابیس darkgap و پوشه‌ی uploads).

## اجرا در Termux
    pkg update && pkg install -y nodejs-lts postgresql unzip
    initdb $PREFIX/var/lib/postgresql          # فقط بار اول
    pg_ctl -D $PREFIX/var/lib/postgresql start
    createdb darkgap                           # فقط بار اول
    cd ~/DarkGapLocal && npm install && npm start
مرورگر: http://localhost:3000 . جدول‌ها خودکار ساخته می‌شوند.
اتصال HTTP رمزنگاری ندارد؛ فقط روی Wi-Fi مطمئن استفاده کنید.

## فایل‌ها
هر فایل تا ۲ گیگابایت، هر کاربر تا ۵ گیگابایت. تست: `npm test` (تست فایل‌های بزرگ: `BIG=1 npm test`، حدود ۲ گیگابایت فضای خالی).
آپلود نیمه‌تمام تا ۲۴ ساعت نگه داشته می‌شود؛ برای ادامه همان فایل را دوباره انتخاب کنید.

## Nginx (اختیاری)
    location / {
      proxy_pass http://127.0.0.1:3000;
      client_max_body_size 5m;
      proxy_request_buffering off;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
و برنامه را با `TRUST_PROXY=loopback` اجرا کنید.
