# 📱 Hướng dẫn Firebase cho ChatTime

## ✅ Đã hoàn thành:
- ✅ Firebase Config đã được cấu hình
- ✅ Authentication (Email/Password) - CẦN BẬT trong Firebase Console
- ✅ Firestore Database - CẦN BẬT trong Firebase Console
- ⚠️ Storage (Gửi ảnh) - TẠM THỜI TẮT (cần nâng cấp plan)

## 🔧 Cài đặt còn thiếu trong Firebase Console:

### 1️⃣ Bật Authentication:
```
1. Vào Firebase Console → Authentication
2. Click "Get started"
3. Chọn "Email/Password"
4. Bật công tắc → Save
```

### 2️⃣ Bật Firestore Database:
```
1. Vào Firestore Database
2. Click "Create database"
3. Chọn "Start in test mode" ✅
4. Chọn location: asia-southeast1
5. Click "Enable"
```

### 3️⃣ (Tùy chọn) Bật Storage để gửi ảnh:

**Yêu cầu:** Nâng cấp lên Firebase Blaze Plan

**Lưu ý:** 
- Blaze Plan VẪN MIỄN PHÍ với quota hào phóng
- Storage: 5GB miễn phí/tháng
- Chỉ cần thêm thông tin thanh toán (không tính phí trong giới hạn)

**Các bước:**
```
1. Click "Upgrade" trong Firebase Console
2. Chọn "Blaze - Pay as you go"
3. Thêm thông tin thanh toán
4. Đặt budget alert $1 để an toàn
5. Vào Storage → "Get started" → "Test mode"
```

**Sau khi nâng cấp:**
- Bỏ comment trong `config/firebase.ts`:
  ```typescript
  import { getStorage } from 'firebase/storage';
  export const storage = getStorage(app);
  ```
- Bỏ comment trong `services/chatService.ts` (có hướng dẫn trong file)

## 🚀 Chạy ứng dụng:

```bash
cd chatTime
npx expo start
```

## 🔒 Security Rules (Nên cập nhật sau):

### Firestore Rules:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

### Storage Rules (khi bật):
```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

## 📝 Tính năng hiện tại:
- ✅ Đăng nhập/Đăng ký
- ✅ Gửi tin nhắn văn bản real-time
- ✅ Danh sách hội thoại
- ✅ Trạng thái online/offline
- ⚠️ Gửi ảnh (cần nâng cấp Firebase plan)

## ❓ Câu hỏi thường gặp:

**Q: Blaze Plan có tính phí không?**
A: KHÔNG, vẫn miễn phí trong giới hạn hào phóng (5GB storage, 1GB Firestore). Chỉ tính phí khi vượt quá.

**Q: Có thể dùng không cần gửi ảnh không?**
A: CÓ! App vẫn chạy tốt với tin nhắn văn bản. Chỉ nút gửi ảnh sẽ báo lỗi.

**Q: Test mode có an toàn không?**
A: Đủ an toàn cho development. Nhớ cập nhật rules trước khi deploy production.

## 🐛 Fix lỗi thường gặp:

### Lỗi: "No document to update"
**Nguyên nhân:** User document chưa được tạo trong Firestore
**Giải pháp:** ✅ Đã fix! Code tự động tạo user document khi đăng nhập/đăng ký

### Lỗi: "The query requires an index"
**Nguyên nhân:** Firestore cần index cho query phức tạp
**Giải pháp:** ✅ Đã fix! Đã chuyển sang sort ở client side

Nếu vẫn gặp lỗi index, click vào link trong error để tạo index tự động.

### Lỗi: "AsyncStorage not found"
**Giải pháp:** 
```bash
npx expo install @react-native-async-storage/async-storage
```
