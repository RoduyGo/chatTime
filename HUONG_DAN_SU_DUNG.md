# 🎉 HƯỚNG DẪN SỬ DỤNG ỨNG DỤNG CHATTIME

## 📱 Đã hoàn thành setup!

Bây giờ bạn có thể sử dụng app với đầy đủ tính năng.

---

## 🚀 CÁCH SỬ DỤNG:

### **Bước 1: Đăng ký tài khoản**
1. Mở app → Màn hình Login
2. Nhập:
   - Email: `test1@gmail.com`
   - Password: `123456`
   - Display Name: `User 1`
3. Click **"Đăng ký"**

### **Bước 2: Tạo tài khoản thứ 2 (để test chat)**
1. Đăng xuất (nút logout)
2. Đăng ký tài khoản thứ 2:
   - Email: `test2@gmail.com`
   - Password: `123456`
   - Display Name: `User 2`

### **Bước 3: Bắt đầu chat**

#### **Từ User 2:**
1. Ở màn hình "Tin nhắn", click nút **✏️ (Create)** ở góc phải trên
2. Modal "Tin nhắn mới" hiện ra
3. Nhập email: `test1@gmail.com`
4. Chọn User 1 từ kết quả tìm kiếm
5. Màn hình chat sẽ mở ra

#### **Gửi tin nhắn:**
1. Nhập tin nhắn vào ô input
2. Click nút gửi ➤
3. Tin nhắn hiển thị real-time

### **Bước 4: Test trên 2 tài khoản**

#### **Thiết bị 1: User 1**
```bash
npx expo start
# Chọn 'a' để mở Android emulator
# Hoặc scan QR để mở trên điện thoại
```

#### **Thiết bị 2: User 2**
```bash
# Mở trên điện thoại thực hoặc emulator khác
# Scan cùng QR code
```

---

## ✨ TÍNH NĂNG:

### ✅ **Có sẵn:**
- 💬 Gửi/nhận tin nhắn văn bản real-time
- 📋 Danh sách hội thoại
- 🔍 Tìm kiếm người dùng theo email
- 🟢 Trạng thái online/offline
- 🔔 Số tin nhắn chưa đọc (badge)
- 🔐 Đăng nhập/Đăng ký/Đăng xuất
- ⏰ Timestamp tin nhắn
- 👤 Avatar người dùng

### ⚠️ **Chưa có (cần nâng cấp Firebase):**
- 📷 Gửi ảnh (cần Firebase Blaze Plan)

---

## 🎯 CÁC NÚT TRONG APP:

### **Màn hình Conversations (Tin nhắn):**
```
┌─────────────────────────────────┐
│  Tin nhắn          ✏️  🚪       │ ← ✏️ New Chat, 🚪 Logout
├─────────────────────────────────┤
│  👤 User 1                    🔴│
│  💬 Hello!            10:30 AM  │
├─────────────────────────────────┤
│  👤 User 2                    🟢│
│  💬 Hi there!          9:45 AM  │
└─────────────────────────────────┘
```

### **Màn hình Chat:**
```
┌─────────────────────────────────┐
│  ← User 1                    🟢 │ ← Back button
├─────────────────────────────────┤
│                                  │
│      ┌──────────────┐           │
│      │ Hello!       │ 10:30     │ ← Tin nhắn của người khác
│      └──────────────┘           │
│                                  │
│           ┌──────────────┐      │
│      9:45 │ Hi there!    │      │ ← Tin nhắn của bạn
│           └──────────────┘      │
│                                  │
├─────────────────────────────────┤
│  📷  [Type message...]      ➤   │ ← 📷 Send image, ➤ Send
└─────────────────────────────────┘
```

### **Modal "Tin nhắn mới":**
```
┌─────────────────────────────────┐
│  Tin nhắn mới              ✕    │
├─────────────────────────────────┤
│  🔍 [Tìm kiếm theo email...]    │
├─────────────────────────────────┤
│  👤 User 1                      │
│     test1@gmail.com             │ ← Click để bắt đầu chat
├─────────────────────────────────┤
│  👤 User 2                      │
│     test2@gmail.com             │
└─────────────────────────────────┘
```

---

## 🐛 XỬ LÝ LỖI:

### **Lỗi: "Không tìm thấy người dùng"**
→ Đảm bảo email nhập chính xác (có @gmail.com)

### **Lỗi: "Tính năng gửi ảnh yêu cầu nâng cấp..."**
→ Bình thường! Tính năng này tạm thời tắt (xem HUONG_DAN_FIREBASE.md)

### **Tin nhắn không hiển thị:**
→ Kiểm tra Firebase Console → Firestore Database → Collections có dữ liệu chưa

---

## 📊 KIỂM TRA DỮ LIỆU:

### **Firebase Console:**
1. Vào https://console.firebase.google.com/
2. Chọn project `chatime-9153f`
3. Vào **Firestore Database**

Bạn sẽ thấy:
```
📁 users
  └─ 📄 abc123...
      ├─ email: "test1@gmail.com"
      ├─ displayName: "User 1"
      └─ status: "online"

📁 conversations
  └─ 📄 xyz789...
      ├─ participants: ["abc123", "def456"]
      └─ lastMessage: "Hello!"

📁 messages
  └─ 📄 msg001...
      ├─ text: "Hello!"
      ├─ senderId: "abc123"
      └─ timestamp: ...
```

---

## 💡 TIPS:

1. **Test real-time:** Mở 2 thiết bị cùng lúc để thấy tin nhắn xuất hiện ngay lập tức
2. **Badge số:** Số tin nhắn chưa đọc hiển thị ở danh sách conversations
3. **Online status:** Chấm xanh = online, không có = offline
4. **Scroll:** Tin nhắn tự động scroll xuống tin mới nhất

---

## 🎊 CHÚC MỪNG!

Bạn đã hoàn thành ứng dụng chat real-time với Firebase! 🚀

**Next steps:**
- Thêm notifications
- Thêm typing indicator
- Thêm group chat
- Deploy lên App Store/Play Store
