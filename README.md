# Phone Number Information Lookup API

**Developer:** Syed Rehan

---

## 📌 Overview

This API fetches comprehensive information about a phone number using multiple sources:

1. **Eyecon API** - Extracts name information and profile photos
2. **Facebook Graph API** - Retrieves profile pictures (when available)
3. **Flipcartstore API** - Additional phone number data

> 🔐 **Secure API** — Requires valid API key for access

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📞 **Name Lookup** | Fetch name(s) associated with phone number |
| 🖼️ **Profile Photo** | Get profile picture from Eyecon/Facebook |
| 🔗 **Facebook Profile** | Extract Facebook ID and photo |
| 📊 **Multi-Source** | Combines data from 3 different APIs |
| ⚡ **Fast Response** | Parallel API calls for efficiency |
| 🛡️ **Error Handling** | Graceful degradation if sources fail |

---

## 🔍 How It Works

```

1. User sends phone number with API key
   ↓
2. API validates the API key
   ↓
3. Calls Eyecon APIs (share, contacts, fresh pics)
   ↓
4. Extracts name information from XML response
   ↓
5. Fetches profile photo URL
   ↓
6. If Facebook photo found → extracts Facebook ID
   ↓
7. Calls Flipcartstore API for additional data
   ↓
8. Returns combined JSON response

```

---

## 📥 API Endpoints

### Primary Endpoint

```http
GET /lookup?number=9876543210&key=rehu
```

Query Parameters:

Parameter Type Required Description
number string ✅ Yes 10-digit mobile number
key string ✅ Yes API key for authentication

Image Endpoints

Endpoint Description
/facebookpic/<facebook_id>.jpg Fetch Facebook profile picture
/static/<number>.jpg Fetch Eyecon profile picture

---

🔑 Authentication

API Key: chxprm456

💡 Contact developer for custom API keys

---

📤 Response Examples

✅ Success (Complete Data)

```json
{
  "number": "9876543210",
  "name_info_raw": "<?xml version='1.0'...><name>John Doe</name>...",
  "name_info": ["John Doe", "John"],
  "photo_url": "/static/9876543210.jpg",
  "facebook": "https://facebook.com/123456789",
  "flipcartstore": {
    "name": "John Doe",
    "location": "Mumbai, India",
    "status": "active"
  },
  "developer": "@istgrehu"
}
```

✅ Success (Facebook Photo Found)

```json
{
  "number": "9876543210",
  "name_info": ["Jane Smith"],
  "photo_url": "/facebookpic/123456789.jpg",
  "facebook": "https://facebook.com/123456789",
  "flipcartstore": {
    "name": "Jane Smith",
    "location": "Delhi, India"
  },
  "developer": "@istgrehu"
}
```

✅ Success (Partial Data)

```json
{
  "number": "9876543210",
  "name_info": null,
  "photo_url": "Not available",
  "facebook": null,
  "flipcartstore": {
    "error": "Flipcartstore API failed"
  },
  "developer": "@istgrehu"
}
```

❌ Invalid API Key

```json
{
  "error": "Invalid key",
  "developer": "@istgrehu"
}
```

❌ Missing Number Parameter

```json
{
  "error": "Missing 'number' parameter",
  "developer": "@istgrehu"
}
```

❌ Facebook Image Not Found

```json
{
  "error": "Facebook image not found",
  "developer": "@istgrehu"
}
```

---

🛠️ Technical Stack

Component Technology
Framework Flask (Python)
HTTP Client Requests
XML Parsing ElementTree (ET)
Regex re
API Source 1 Eyecon (api.eyecon-app.com)
API Source 2 Facebook Graph API
API Source 3 Flipcartstore

---

📁 File Structure

```
project-root/
├── app.py              # Main Flask application
├── auth.json           # Authentication tokens (REQUIRED)
│   {
│     "e-auth": "your_e_auth_token",
│     "e-auth-c": "your_e_auth_c_token"
│   }
└── requirements.txt    # Dependencies
```

---

🔐 Auth.json Format

```json
{
  "e-auth": "your_e_auth_token_here",
  "e-auth-c": "your_e_auth_c_token_here"
}
```

⚠️ Important: auth.json is required. Without it, the API will not start.

---

📥 Installation

Prerequisites

· Python 3.7+
· pip
· Valid auth.json file

Setup Steps

```bash
# 1. Clone or create project
mkdir phone-lookup-api
cd phone-lookup-api

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# 3. Install dependencies
pip install flask requests

# 4. Create auth.json with valid tokens
nano auth.json

# 5. Save the script as app.py

# 6. Run the server
python app.py
```

---

🎮 Usage Examples

Using cURL

```bash
curl "http://localhost:5000/lookup?number=9876543210&key=chxprm456"
```

Using Python (Requests)

```python
import requests

response = requests.get(
    "http://localhost:5000/lookup",
    params={
        "number": "9876543210",
        "key": "chxprm456"
    }
)

data = response.json()
print(data)
```

Using JavaScript (Fetch)

```javascript
fetch('http://localhost:5000/lookup?number=9876543210&key=chxprm456')
  .then(res => res.json())
  .then(data => console.log(data));
```

Fetching Profile Picture

```bash
# Eyecon photo
curl "http://localhost:5000/static/9876543210.jpg" --output photo.jpg

# Facebook photo (if Facebook ID available)
curl "http://localhost:5000/facebookpic/123456789.jpg" --output facebook_photo.jpg
```

---

📊 Eyecon API Flow

```
1. GET /app/share
         ↓
2. GET /app/getupdatedcontactsinfo.jsp
         ↓
3. GET /app/getfreshpicsjson.jsp
         ↓
4. GET /app/getnames.jsp?cli={number}
         ↓ (returns XML with names)
5. GET /app/pic?cli={number}
         ↓ (returns photo or 302 redirect)
```

---

🔑 Facebook Graph API

Parameter Value
Endpoint graph.facebook.com/{id}/picture
Access Token 1716660955257637\|afa3f38c55f24c73b177afc962969b15
Image Size 600x600 pixels

---

🚀 Deployment

Deploy on Render

```yaml
# render.yaml
services:
  - type: web
    name: phone-lookup-api
    runtime: python
    buildCommand: pip install flask requests
    startCommand: gunicorn app:app
```

Deploy on Railway

```bash
# Add to railway.toml
[build]
  command = "pip install flask requests gunicorn"

[deploy]
  startCommand = "gunicorn app:app"
```

Deploy on PythonAnywhere

```bash
# Upload app.py and auth.json
# Set up Web app with Flask
# Ensure auth.json is in the same directory
```

---

🐛 Error Handling

Error Cause Solution
403: Invalid key Wrong API key Use key=rehu
400: Missing number No phone number Add ?number=VALUE
RuntimeError: Missing e-auth auth.json missing/corrupt Create valid auth.json
404: Facebook image not found Invalid Facebook ID Check ID format
Image not available No profile photo Number may have no photo

---

⚠️ Limitations

Limitation Explanation
Auth Required Valid auth.json tokens needed
Rate Limits Eyecon API may have limits
No Guarantee Not all numbers have data
Facebook Token Hardcoded token may expire
India Focus Best results for Indian numbers

---

🔧 Customization Options

Modification How To
Add more API keys Modify VALID_KEY or create key list
Change Facebook token Update access_token in /facebookpic route
Add more data sources Create new functions and add to response
Cache results Integrate Redis
Add rate limiting Use Flask-Limiter

---

👨‍💻 Developer

Syed Rehan

---

📄 License

For educational and legitimate business use only.

---

⚠️ Disclaimer

This tool is for educational and authorized verification purposes only.

· Only lookup numbers you have permission to check
· Do not use for stalking, harassment, or spam
· Respect privacy laws in your jurisdiction (GDPR, DPDP, etc.)
· The developer is not responsible for misuse
· Eyecon and Facebook data are subject to their terms of service

---

🔒 Privacy Notice

Data Type Source Retention
Phone Number User input Not stored
Names Eyecon API Real-time only
Photos Eyecon/Facebook Real-time only
Facebook ID Extracted from redirect Not stored
