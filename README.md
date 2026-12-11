
# إنشاء مشروع Node
npm init -y

# تثبيت Capacitor
npm install @capacitor/core
npm install -D @capacitor/cli

# تهيئة المشروع
npx cap init "RED NIGHT" "com.rednight.app" --web-dir=www

# إنشاء مجلد الويب
mkdir www

# ضع index.html داخل مجلد www

# تثبيت دعم أندرويد
npm install @capacitor/android

# إضافة أندرويد
npx cap add android

# مزامنة المشروع
npx cap sync android

# فتح Android Studio
npx cap open android
