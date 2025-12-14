# Configuration Setup Guide

## ⚠️ Important Security Notice

This project uses a centralized configuration file to store sensitive information like API keys and database credentials. **Never commit `config.php` to version control.**

## Setup Instructions

### 1. Create Your Configuration File

Copy the example configuration file:

```bash
cp config.example.php config.php
```

### 2. Edit `config.php`

Open `config.php` and fill in your actual values:

- **Database Configuration**: Update `DB_HOST`, `DB_USER`, `DB_PASS`, and `DB_NAME`
- **API Keys**: Add your actual API keys:
  - `GEMINI_API_KEY`: Your Google Gemini API key
  - `KOBIS_API_KEY`: Your 영화진흥위원회 (KOBIS) API key
  - `KMDB_API_KEY`: Your KMDb API key
  - `KAKAO_MAP_API_KEY`: Your Kakao Map API key
- **Admin Password**: Set a secure admin password

### 3. Verify `.gitignore`

Make sure `.gitignore` includes `config.php` (it should already be there).

### 4. Test Your Setup

After configuring, test that your application works correctly with the new configuration.

## Files Updated

The following files have been updated to use the centralized configuration:

- `inc/db.php` - Database connections
- `inc/gemini_api.php` - Gemini API key
- `inc/kobis_api.php` - KOBIS API key
- `inc/kmdb_api.php` - KMDb API key
- `inc/kakaomap_api.php` - Kakao Map API key
- `admin_login_process.php` - Admin password

## Security Best Practices

1. ✅ **DO**: Keep `config.php` in `.gitignore`
2. ✅ **DO**: Share `config.example.php` as a template
3. ✅ **DO**: Use different credentials for development and production
4. ❌ **DON'T**: Commit `config.php` to Git
5. ❌ **DON'T**: Share your actual API keys publicly
6. ❌ **DON'T**: Use weak passwords for admin accounts

## Getting API Keys

- **Gemini API**: https://ai.google.dev/
- **KOBIS API**: http://www.kobis.or.kr/kobisopenapi/homepg/apiservice/searchService.do
- **KMDb API**: https://www.kmdb.or.kr/info/api/apiMain
- **Kakao Map API**: https://developers.kakao.com/

