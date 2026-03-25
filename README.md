# 🔐 Google Drive API Setup Guide - নতুন Gmail দিয়ে

এই গাইড অনুসরণ করে আপনি নতুন Gmail দিয়ে Google Drive API সেটআপ করতে পারবেন।

---

## 📋 Step 1: Google Cloud Console এ যান

1. এই লিংকে যান: **https://console.cloud.google.com/**
2. আপনার **নতুন Gmail** দিয়ে লগইন করুন
3. উপরে **"Select a project"** ক্লিক করুন → **"NEW PROJECT"** ক্লিক করুন

---

## 📋 Step 2: নতুন Project তৈরি করুন

```
Project Name: Dokan POS Backup
Organization: (Leave default)
```

1. **"CREATE"** ক্লিক করুন
2. Project তৈরি হলে **"SELECT PROJECT"** ক্লিক করুন

---

## 📋 Step 3: Google Drive API Enable করুন

1. বাম মেনু থেকে **"APIs & Services"** → **"Library"** ক্লিক করুন
2. সার্চ বক্সে **"Google Drive API"** লিখুন
3. **"Google Drive API"** এ ক্লিক করুন
4. **"ENABLE"** বাটনে ক্লিক করুন

---

## 📋 Step 4: OAuth Consent Screen সেটআপ

1. বাম মেনু থেকে **"APIs & Services"** → **"OAuth consent screen"**
2. **"External"** সিলেক্ট করুন (যদি Google Workspace না থাকে)
3. **"CREATE"** ক্লিক করুন

### App Information:
```
App name: Dokan POS Backup
User support email: (আপনার Gmail)
App logo: (Optional - পরে দিতে পারেন)
```

### App Domain (Optional - এড়িয়ে যেতে পারেন):
```
Application home page: (Leave empty)
Application privacy policy link: (Leave empty)
Application terms of service link: (Leave empty)
```

### Developer Contact:
```
Email addresses: আপনার Gmail
```

4. **"SAVE AND CONTINUE"** ক্লিক করুন

---

## 📋 Step 5: Scopes যোগ করুন

1. **"ADD OR REMOVE SCOPES"** ক্লিক করুন
2. নিচের Scopes গুলো সার্চ করে যোগ করুন:

```
✅ https://www.googleapis.com/auth/drive.file
   (Create, edit, and delete files in your Google Drive)

✅ https://www.googleapis.com/auth/drive.appdata
   (View and manage app data in your Google Drive)
```

3. **"UPDATE"** ক্লিক করুন
4. **"SAVE AND CONTINUE"** ক্লিক করুন

---

## 📋 Step 6: Test Users যোগ করুন (Important!)

⚠️ **External mode এ Test Users যোগ করা জরুরি!**

1. **"+ ADD USERS"** ক্লিক করুন
2. আপনার Gmail এড্রেস লিখুন
3. **"ADD"** ক্লিক করুন
4. **"SAVE AND CONTINUE"** ক্লিক করুন

---

## 📋 Step 7: OAuth 2.0 Credentials তৈরি করুন

1. বাম মেনু থেকে **"APIs & Services"** → **"Credentials"**
2. **"+ CREATE CREDENTIALS"** → **"OAuth client ID"**

### Application Type:
```
Web application
```

### Name:
```
Dokan POS Web Client
```

### Authorized JavaScript origins:
```
আপনার ডোমেইন (যেখানে app হোস্ট করবেন)
```

### Authorized redirect URIs:
⚠️ **এটি খুবই গুরুত্বপূর্ণ!**

```
https://YOUR-DOMAIN/api/auth/google/callback
```

**উদাহরণ:**
- Local: `http://localhost:3000/api/auth/google/callback`
- Production: `https://your-domain.com/api/auth/google/callback`

4. **"CREATE"** ক্লিক করুন

---

## 📋 Step 8: Credentials কপি করুন

তৈরি হওয়ার পর আপনি পাবেন:

```
Your Client ID: 123456789-abcdefg.apps.googleusercontent.com
Your Client Secret: GOCSPX-xxxxxxxxxxxxx
```

⚠️ **এগুলো সংরক্ষিত রাখুন! Client Secret আর দেখানো হবে না!**

---

## 📋 Step 9: ডকান POS এ Config করুন

### Option A: Database Settings এ সেট করুন

Settings → System → Google Drive Settings এ যান:

```
Google Client ID: (আপনার Client ID)
Google Client Secret: (আপনার Client Secret)
Google Redirect URI: https://YOUR-DOMAIN/api/auth/google/callback
```

### Option B: Direct Database Update

```sql
UPDATE app_settings 
SET 
  google_client_id = 'YOUR_CLIENT_ID',
  google_client_secret = 'YOUR_CLIENT_SECRET',
  google_redirect_uri = 'YOUR_REDIRECT_URI'
WHERE id = 'default-settings';
```

---

## 📋 Step 10: প্রথমবার Connection

1. Settings → Backup এ যান
2. **"Connect Google Drive"** বাটনে ক্লিক করুন
3. Google Account সিলেক্ট করুন
4. Permission Allow করুন
5. হয়ে গেলে! ✅

---

## 🚨 Common Problems & Solutions

### Problem 1: "Access blocked: App isn't verified"
**Solution:** 
- OAuth Consent Screen এ Test Users হিসেবে আপনার Gmail যোগ করুন
- Advanced → "Go to Dokan POS (unsafe)" ক্লিক করুন

### Problem 2: "redirect_uri_mismatch"
**Solution:**
- Credentials এ Redirect URI ঠিক আছে কিনা চেক করুন
- অবশ্যই `/api/auth/google/callback` শেষে থাকতে হবে

### Problem 3: "Invalid client"
**Solution:**
- Client ID এবং Secret ঠিকমতো কপি করেছেন কিনা দেখুন

---

## 📱 Quick Checklist

- [ ] Google Cloud Project তৈরি হয়েছে
- [ ] Google Drive API Enable হয়েছে
- [ ] OAuth Consent Screen সেটআপ হয়েছে
- [ ] Scopes যোগ হয়েছে
- [ ] Test User যোগ হয়েছে
- [ ] OAuth Client ID তৈরি হয়েছে
- [ ] Redirect URI সঠিকভাবে সেট হয়েছে
- [ ] Credentials সংরক্ষিত আছে

---

## 🎯 সংক্ষিপ্তভাবে:

1. https://console.cloud.google.com যান
2. New Project তৈরি করুন
3. Google Drive API Enable করুন
4. OAuth Consent Screen সেটআপ করুন (External)
5. Test User হিসেবে আপনার Gmail যোগ করুন
6. OAuth Client ID তৈরি করুন (Web Application)
7. Redirect URI সেট করুন
8. Client ID ও Secret কপি করুন
9. Dokan POS Settings এ বসান

---

✅ **সব ঠিক থাকলে Google Drive ব্যাকআপ কাজ করবে!**
