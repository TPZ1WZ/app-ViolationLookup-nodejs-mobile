# ViolationLookup

Ứng dụng tra cứu vi phạm giao thông được xây dựng bằng React Native và Expo.

## 📋 Mô tả

ViolationLookup là ứng dụng di động giúp người dùng tra cứu thông tin về các vi phạm giao thông một cách nhanh chóng và tiện lợi.

## 🚀 Công nghệ sử dụng

- **React Native** - Framework phát triển ứng dụng di động đa nền tảng
- **Expo** - Nền tảng để xây dựng ứng dụng React Native
- **Kotlin** - Ngôn ngữ lập trình cho Android native code
- **Android SDK** - Công cụ phát triển ứng dụng Android

## 📱 Yêu cầu hệ thống

### Phát triển
- Node.js 18+ 
- npm hoặc yarn
- Android Studio (cho phát triển Android)
- JDK 17+
- Expo CLI

### Chạy ứng dụng
- Android 5.0 (API level 21) trở lên
- iOS 13.0 trở lên (nếu hỗ trợ)

## 🔧 Cài đặt

### 1. Clone repository

```bash
git clone <repository-url>
cd ViolationLookup
```

### 2. Cài đặt dependencies

```bash
npm install
# hoặc
yarn install
```

### 3. Cài đặt Expo CLI (nếu chưa có)

```bash
npm install -g expo-cli
```

## 🏃 Chạy ứng dụng

### Chế độ Development

```bash
# Chạy trên Android
npm run android
# hoặc
expo run:android

# Chạy trên iOS (chỉ trên macOS)
npm run ios
# hoặc
expo run:ios

# Chạy với Expo Go
expo start
```

### Build ứng dụng

```bash
# Build Android APK
npm run build:android

# Build Android AAB (cho Google Play)
eas build --platform android

# Build iOS (trên macOS)
eas build --platform ios
```

## 📁 Cấu trúc thư mục

```
ViolationLookup/
├── android/                    # Mã nguồn Android native
│   └── app/
│       └── src/
│           ├── main/
│           │   ├── java/com/violationlookup/
│           │   │   ├── MainActivity.kt
│           │   │   └── MainApplication.kt
│           │   ├── res/        # Resources (icons, strings, etc.)
│           │   └── AndroidManifest.xml
│           └── debug/
│               └── AndroidManifest.xml
├── ios/                        # Mã nguồn iOS native (nếu có)
├── src/                        # Mã nguồn React Native
├── assets/                     # Hình ảnh, fonts, etc.
├── node_modules/              # Dependencies
├── package.json               # Cấu hình npm
└── app.json                   # Cấu hình Expo
```

## 🎨 Tính năng chính

- ✅ Tra cứu thông tin vi phạm giao thông
- 🔍 Tìm kiếm nhanh theo biển số xe
- 📱 Giao diện thân thiện, dễ sử dụng
- 🌐 Hỗ trợ đa nền tảng (Android/iOS)
- 📊 Hiển thị chi tiết thông tin vi phạm

## 🔐 Cấu hình

Cấu hình ứng dụng có thể được điều chỉnh trong các file:
- `app.json` - Cấu hình Expo
- `android/app/src/main/AndroidManifest.xml` - Cấu hình Android
- `.env` - Biến môi trường (nếu có)

## 🐛 Gỡ lỗi

### Xóa cache

```bash
# Xóa cache Metro bundler
npx react-native start --reset-cache

# Xóa cache Expo
expo start -c
```

### Xóa và cài đặt lại

```bash
# Xóa node_modules
rm -rf node_modules

# Xóa cache
npm cache clean --force

# Cài đặt lại
npm install
```

### Build lỗi trên Android

```bash
cd android
./gradlew clean
cd ..
npm run android
```

## 📝 Scripts

```bash
npm start          # Khởi động Metro bundler
npm run android    # Chạy trên Android
npm run ios        # Chạy trên iOS
npm test          # Chạy tests
npm run lint      # Kiểm tra code style
```

## 🤝 Đóng góp

Mọi đóng góp đều được chào đón! Vui lòng:

1. Fork repository
2. Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. Commit thay đổi (`git commit -m 'Add some AmazingFeature'`)
4. Push lên branch (`git push origin feature/AmazingFeature`)
5. Tạo Pull Request

## 📄 License

[Thêm thông tin license của bạn tại đây]

## 👥 Tác giả

[Thêm thông tin tác giả tại đây]

## 📞 Liên hệ

[Thêm thông tin liên hệ tại đây]

## 🙏 Ghi nhận

- React Native Team
- Expo Team
- Cộng đồng React Native Việt Nam

---

⭐ Nếu dự án hữu ích, hãy cho một star nhé!
