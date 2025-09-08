# tradingview-telebot
# 📊 TradingView TeleBot (Android APK)

Bot lấy dữ liệu từ **TradingView (tvDatafeed guest mode)** → phân tích tín hiệu đơn giản (EMA + RSI) → gửi thông báo về **Telegram**.  
Được đóng gói thành **ứng dụng Android (APK)** bằng Kivy + Buildozer.  

---

## 🚀 Cách sử dụng

### 1. Chuẩn bị GitHub Repo
1. Vào [GitHub](https://github.com/) → đăng nhập.  
2. Tạo repo mới (public), ví dụ: `tradingview-telebot`.  
3. Upload các file sau vào repo:
main.py
bot_logic.py
buildozer.spec
.github/workflows/android.yml
README.md

---

### 2. Cấu hình bot
Trong file `bot_logic.py` sửa **Token** và **Chat ID Telegram** của bạn:

```python
TELEGRAM_TOKEN = "8439462370:AAGdDjVme9jKnQBGE85VeCXIRVzH_DmbNUA"
TELEGRAM_CHAT_ID = "6366884588"
