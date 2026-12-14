# Cashbook Android App (সম্পূর্ণ অফলাইন Android প্রজেক্ট)

এই ফোল্ডারে Cashbook-এর সম্পূর্ণ ওয়েব অ্যাপ (`app/src/main/assets/`) এবং নেটিভ Android Kotlin কোড (`MainActivity.kt`) একসাথে সংযুক্ত আছে।

## উপায় ১: Android Studio দিয়ে APK তৈরি (PC / Laptop)
1. Google-এর অফিসিয়াল **Android Studio** ওপেন করুন।
2. **Open** চাপুন এবং এই `CashbookAndroid` ফোল্ডারটি সিলেক্ট করুন।
3. Gradle Sync সম্পন্ন হলে উপরের মেনু থেকে **Build → Build Bundle(s) / APK(s) → Build APK(s)** চাপুন।
4. তৈরি হওয়া `app-debug.apk` ফাইলটি আপনার Android ফোনে পাঠিয়ে ইনস্টল করুন।

## উপায় ২: মোবাইল থেকেই ফ্রি GitHub-এর মাধ্যমে APK তৈরি (PC ছাড়াই)
1. আপনার ফোনে GitHub অ্যাকাউন্টে একটি নতুন প্রাইভেট/পাবলিক রিপোজিটরি খুলুন।
2. এই ZIP-এর ভেতরের সব ফাইল (`.github` ফোল্ডারসহ) সেই রিপোজিটরিতে আপলোড করুন।
3. GitHub-এর **Actions** ট্যাবে গিয়ে **Build Cashbook Android APK → Run workflow** চাপুন (অথবা পুশ করলেই স্বয়ংক্রিয়ভাবে রান হবে)।
4. প্রায় ২ মিনিট পর **Artifacts** অংশ থেকে `Cashbook-Android-APK` (`app-debug.apk`) সরাসরি ফোনে ডাউনলোড করুন।
