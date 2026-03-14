# OWASP Top 10 - Hinglish mein Complete Guide 🔒

## OWASP Kya Hai?
OWASP (Open Web Application Security Project) ek community hai jo web applications ki security ke liye kaam karti hai. Ye Top 10 list sabse critical security risks ko represent karti hai.

---

## 🎯 OWASP Top 10 - Complete Overview

```mermaid
mindmap
  root((OWASP Top 10<br/>2021))
    A01:2021-Broken Access Control
      IDOR Vulnerabilities
      Missing Function Level Access Control
      Privilege Escalation
    A02:2021-Cryptographic Failures
      Weak Encryption
      Sensitive Data Exposure
      Hardcoded Secrets
    A03:2021-Injection
      SQL Injection
      NoSQL Injection
      Command Injection
    A04:2021-Insecure Design
      Missing Security Controls
      Business Logic Flaws
    A05:2021-Security Misconfiguration
      Default Credentials
      Verbose Error Messages
      Unpatched Systems
    A06:2021-Vulnerable Components
      Outdated Libraries
      Unpatched Frameworks
    A07:2021-Identification & Auth Failures
      Weak Passwords
      Session Fixation
      Credential Stuffing
    A08:2021-Software & Data Integrity
      Insecure Deserialization
      Supply Chain Attacks
    A09:2021-Security Logging & Monitoring
      Insufficient Logging
      Missing Alerts
    A10:2021-SSRF
      Server Side Request Forgery
      Internal Network Scanning
```

---

## 🚨 A01:2021 - Broken Access Control (टूटा हुआ एक्सेस कंट्रोल)

### Kya hai?
Jab koi user apni permission se zyada kaam kar sakta hai, jaise bina login kiye admin page access karna.

### Django mein Examples:

```python
# ❌ BAD PRACTICE - IDOR (Insecure Direct Object Reference)
def view_profile(request, user_id):
    # Ye kisi bhi user ka profile dikha dega
    user = User.objects.get(id=user_id)
    return render(request, 'profile.html', {'user': user})

# ✅ GOOD PRACTICE - Proper Access Control
from django.contrib.auth.decorators import login_required
from django.core.exceptions import PermissionDenied

@login_required
def view_profile(request, user_id):
    # Sirf apna profile ya admin dekh sakta hai
    if request.user.id != user_id and not request.user.is_staff:
        raise PermissionDenied("Tum ye profile nahi dekh sakte!")
    
    user = User.objects.get(id=user_id)
    return render(request, 'profile.html', {'user': user})
```

```python
# ❌ BAD PRACTICE - Missing Function Level Access Control
def delete_user(request, user_id):
    # Koi bhi user delete kar sakta hai!
    User.objects.filter(id=user_id).delete()
    return JsonResponse({"message": "User deleted"})

# ✅ GOOD PRACTICE - Role Based Access Control
from django.contrib.auth.decorators import user_passes_test

def is_admin(user):
    return user.is_authenticated and user.is_staff

@user_passes_test(is_admin)
def delete_user(request, user_id):
    User.objects.filter(id=user_id).delete()
    return JsonResponse({"message": "Admin ne user delete kar diya"})
```

```python
# DRF mein Access Control
from rest_framework.permissions import BasePermission, IsAuthenticated
from rest_framework.views import APIView

class IsOwnerOrAdmin(BasePermission):
    def has_object_permission(self, request, view, obj):
        return obj.user == request.user or request.user.is_staff

class UserDetailView(APIView):
    permission_classes = [IsAuthenticated, IsOwnerOrAdmin]
    
    def get(self, request, pk):
        user = User.objects.get(pk=pk)
        self.check_object_permissions(request, user)  # Permission check
        serializer = UserSerializer(user)
        return Response(serializer.data)
```

### Attack Flow Diagram:

```mermaid
sequenceDiagram
    participant Attacker
    participant WebApp
    participant Database
    
    Attacker->>WebApp: GET /profile/123
    Note over Attacker: Normal user trying<br/>to see profile 123
    WebApp->>Database: SELECT * FROM users WHERE id=123
    Database-->>WebApp: User data returned
    WebApp-->>Attacker: Profile data dikh gaya!
    Note over WebApp: ❌ No ownership check
    Note over Attacker: IDOR Vulnerability!
    
    Attacker->>WebApp: GET /admin/users
    Note over Attacker: Trying admin panel
    WebApp-->>Attacker: 200 OK - Admin panel!
    Note over WebApp: ❌ No admin check
    Note over Attacker: Privilege Escalation!
```

---

## 🔐 A02:2021 - Cryptographic Failures (क्रिप्टोग्राफिक फेलियर्स)

### Kya hai?
Sensitive data ko properly encrypt na karna, weak algorithms use karna, ya secrets ko hardcode karna.

### Django mein Examples:

```python
# ❌ BAD PRACTICE - Weak Hashing
import hashlib

def hash_password_weak(password):
    # MD5 is weak and broken!
    return hashlib.md5(password.encode()).hexdigest()

# ✅ GOOD PRACTICE - Django's Built-in Hashing
from django.contrib.auth.hashers import make_password, check_password

def hash_password_strong(password):
    # Django uses PBKDF2 with SHA256 by default
    return make_password(password)

def verify_password(password, hashed):
    return check_password(password, hashed)
```

```python
# ❌ BAD PRACTICE - Hardcoded Secrets
class PayPalConfig:
    API_KEY = "sk_live_123456789"  # Hardcoded in code!
    SECRET = "super_secret_123"

# ✅ GOOD PRACTICE - Environment Variables
import os
from dotenv import load_dotenv

load_dotenv()

class SecureConfig:
    API_KEY = os.environ.get('PAYPAL_API_KEY')
    SECRET = os.environ.get('PAYPAL_SECRET')
    
    if not API_KEY or not SECRET:
        raise ValueError("API keys environment mein set karo!")
```

```python
# Django Settings mein Sensitive Data
# settings.py - ❌ BAD
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'mydb',
        'USER': 'admin',
        'PASSWORD': 'admin123',  # Hardcoded password!
        'HOST': 'localhost',
    }
}

# settings.py - ✅ GOOD
import os

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME'),
        'USER': os.environ.get('DB_USER'),
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': os.environ.get('DB_HOST'),
        'PORT': os.environ.get('DB_PORT', '5432'),
    }
}
```

```python
# FastAPI mein HTTPS enforcement
from fastapi import FastAPI, Request
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

app = FastAPI()

# Force HTTPS in production
if os.environ.get('ENVIRONMENT') == 'production':
    app.add_middleware(HTTPSRedirectMiddleware)

@app.get("/api/user/{user_id}")
async def get_user(user_id: int):
    # Sensitive data - should be encrypted in transit
    return {"id": user_id, "email": "user@example.com"}
```

### Encryption Flow:

```mermaid
graph TD
    subgraph "Client Side"
        A[User Data] --> B[TLS/SSL Encryption]
    end
    
    subgraph "Server Side"
        C[TLS Decryption] --> D{Database Storage}
        D --> E[Sensitive Data?]
        E -->|Yes| F[Encrypt at Rest<br/>AES-256]
        E -->|No| G[Plain Text]
        F --> H[(Encrypted DB)]
        G --> I[(Normal DB)]
    end
    
    subgraph "Best Practices"
        J[Use HTTPS Only]
        K[Strong Algorithms<br/>AES-256, SHA-256]
        L[Environment Vars<br/>for Secrets]
        M[Regular Key Rotation]
    end
```

---

## 💉 A03:2021 - Injection (इंजेक्शन अटैक्स)

### Kya hai?
Attacker malicious input daal kar database ya system ko manipulate karta hai. SQL injection sabse common hai.

### Django mein Examples:

```python
# ❌ BAD PRACTICE - Raw SQL with String Concatenation
def get_user_bad(request):
    user_id = request.GET.get('id')
    # SQL Injection vulnerable!
    query = f"SELECT * FROM auth_user WHERE id = {user_id}"
    cursor.execute(query)
    return cursor.fetchall()

# ✅ GOOD PRACTICE - Django ORM
def get_user_good(request):
    user_id = request.GET.get('id')
    # Django ORM automatically escapes input
    user = User.objects.filter(id=user_id).first()
    return user
```

```python
# ❌ BAD PRACTICE - Manual Query Building
def search_users_bad(request):
    name = request.GET.get('name', '')
    # Attacker can inject: ' OR '1'='1
    query = f"SELECT * FROM users WHERE username LIKE '%{name}%'"
    cursor.execute(query)
    return cursor.fetchall()

# ✅ GOOD PRACTICE - Parameterized Queries
def search_users_good(request):
    name = request.GET.get('name', '')
    # Django ORM se safe
    users = User.objects.filter(username__icontains=name)
    return users
```

```python
# MongoDB (NoSQL) Injection - FastAPI Example
from motor.motor_asyncio import AsyncIOMotorClient

# ❌ BAD PRACTICE
@app.get("/api/users/bad/{username}")
async def get_user_bad(username: str):
    db = client.test_db
    # NoSQL Injection vulnerable!
    user = await db.users.find_one({"username": username})
    return user
    # Attacker can send: {"$ne": null} as username!

# ✅ GOOD PRACTICE - Input Validation
from pydantic import BaseModel, validator

class UsernameQuery(BaseModel):
    username: str
    
    @validator('username')
    def validate_username(cls, v):
        if not v.isalnum():
            raise ValueError('Sirf alphanumeric characters allowed!')
        return v

@app.get("/api/users/good/{username}")
async def get_user_good(username: str):
    # Validate input pehle
    validated = UsernameQuery(username=username)
    
    db = client.test_db
    # Sanitized query
    user = await db.users.find_one({"username": validated.username})
    return user
```

```python
# Command Injection - Never do this!
import subprocess

# ❌ BAD PRACTICE - DANGEROUS!
def ping_host_bad(request):
    host = request.GET.get('host')
    # Attacker can send: 8.8.8.8; rm -rf /
    result = subprocess.run(f"ping -c 1 {host}", shell=True, capture_output=True)
    return result.stdout

# ✅ GOOD PRACTICE - Safe approach
def ping_host_good(request):
    import shlex
    
    host = request.GET.get('host')
    # Validate hostname first
    if not is_valid_hostname(host):
        return "Invalid hostname"
    
    # Use shlex to escape
    safe_host = shlex.quote(host)
    result = subprocess.run(["ping", "-c", "1", safe_host], 
                           capture_output=True, text=True)
    return result.stdout
```

### SQL Injection Attack Flow:

```mermaid
sequenceDiagram
    participant Attacker
    participant WebApp
    participant Database
    
    Attacker->>WebApp: GET /user?id=1 OR 1=1
    Note over Attacker: Injection payload: ' OR '1'='1
    WebApp->>Database: SELECT * FROM users WHERE id = 1 OR 1=1
    Note over WebApp: ❌ No parameterization
    Database-->>WebApp: Returns ALL users!
    WebApp-->>Attacker: Saare users ka data!
    
    Attacker->>WebApp: GET /user?id=1; DROP TABLE users;
    Note over Attacker: Trying to drop table
    WebApp->>Database: SELECT * FROM users WHERE id = 1; DROP TABLE users;
    Database-->>WebApp: Table dropped!
    Note over Database: ❌ Database destroyed!
    
    Attacker->>WebApp: GET /search?name=admin'--
    Note over Attacker: Comment out rest of query
    WebApp->>Database: SELECT * FROM users WHERE name = 'admin'--' AND active=1
    Database-->>WebApp: Admin user data
    Note over WebApp: ✅ ORM se bachao!
```

---

## 🏗️ A04:2021 - Insecure Design (असुरक्षित डिज़ाइन)

### Kya hai?
Application design mein hi security flaws hona. Jaise rate limiting na hona, ya business logic vulnerabilities.

### Django/DRF mein Examples:

```python
# ❌ BAD PRACTICE - No Rate Limiting
from django.views.decorators.csrf import csrf_exempt

@csrf_exempt
def password_reset(request):
    email = request.POST.get('email')
    # Attacker 1000 emails bhej sakta hai!
    send_password_reset_email(email)
    return JsonResponse({"message": "Email sent"})

# ✅ GOOD PRACTICE - With Rate Limiting
from django.core.cache import cache
from django.utils import timezone
from datetime import timedelta

def password_reset_secure(request):
    email = request.POST.get('email')
    ip = request.META.get('REMOTE_ADDR')
    
    # Rate limiting: 3 requests per hour
    cache_key = f"reset_{ip}_{timezone.now().hour}"
    attempts = cache.get(cache_key, 0)
    
    if attempts >= 3:
        return JsonResponse({
            "error": "Too many attempts. Ek ghante mein phir try karo."
        }, status=429)
    
    cache.set(cache_key, attempts + 1, timeout=3600)
    send_password_reset_email(email)
    return JsonResponse({"message": "Email sent"})
```

```python
# ❌ BAD PRACTICE - Predictable Resource IDs
class OrderViewSet(viewsets.ModelViewSet):
    queryset = Order.objects.all()
    serializer_class = OrderSerializer
    # Auto-incrementing IDs - predictable!
    # /api/orders/1, /api/orders/2, etc.

# ✅ GOOD PRACTICE - UUIDs
import uuid

class Order(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    created_at = models.DateTimeField(auto_now_add=True)
    
class OrderViewSet(viewsets.ModelViewSet):
    queryset = Order.objects.all()
    serializer_class = OrderSerializer
    lookup_field = 'id'  # UUID use karo
```

```python
# ❌ BAD PRACTICE - Business Logic Flaw
def apply_coupon(request):
    coupon_code = request.POST.get('code')
    order_id = request.session.get('current_order')
    
    order = Order.objects.get(id=order_id)
    coupon = Coupon.objects.get(code=coupon_code)
    
    # ❌ Problem: User multiple baar apply kar sakta hai!
    order.discount = coupon.discount_percentage
    order.save()
    return JsonResponse({"discount": coupon.discount_percentage})

# ✅ GOOD PRACTICE - Check usage limits
def apply_coupon_secure(request):
    coupon_code = request.POST.get('code')
    order_id = request.session.get('current_order')
    user = request.user
    
    order = Order.objects.get(id=order_id, user=user)
    
    # Coupon already applied?
    if order.coupon_applied:
        return JsonResponse({"error": "Coupon already applied!"}, status=400)
    
    try:
        coupon = Coupon.objects.get(
            code=coupon_code,
            valid_from__lte=timezone.now(),
            valid_to__gte=timezone.now(),
            max_uses__gt=F('used_count')  # Remaining uses check
        )
    except Coupon.DoesNotExist:
        return JsonResponse({"error": "Invalid or expired coupon"}, status=400)
    
    # Update coupon usage
    coupon.used_count += 1
    coupon.save()
    
    # Apply to order
    order.discount = coupon.discount_percentage
    order.coupon_applied = True
    order.save()
    
    return JsonResponse({"discount": coupon.discount_percentage})
```

### Secure Design Flow:

```mermaid
graph TD
    subgraph "Design Phase"
        A[Threat Modeling] --> B[Security Requirements]
        B --> C[Secure Architecture]
    end
    
    subgraph "Implementation"
        D[Input Validation] --> E[Output Encoding]
        E --> F[Authentication]
        F --> G[Authorization]
    end
    
    subgraph "Security Controls"
        H[Rate Limiting]
        I[Audit Logs]
        J[Session Management]
        K[CSRF Protection]
    end
    
    subgraph "Business Logic Protection"
        L[Check Limits] --> M[Validate State]
        M --> N[Atomic Operations]
        N --> O[Consistency Checks]
    end
    
    C --> D
    C --> H
    C --> L
```

---

## ⚙️ A05:2021 - Security Misconfiguration (सिक्योरिटी मिसकॉन्फिगरेशन)

### Kya hai?
Default credentials, verbose error messages, unnecessary features enable hona, aur patched na hona.

### Django mein Examples:

```python
# ❌ BAD PRACTICE - Debug Mode in Production
# settings.py
DEBUG = True  # Production mein mat karo!
ALLOWED_HOSTS = ['*']  # Very dangerous!

# ✅ GOOD PRACTICE - Production Settings
import os

DEBUG = False  # Production mein always False
ALLOWED_HOSTS = ['yourdomain.com', 'www.yourdomain.com']

# Security Headers
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000  # 1 year
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = 'DENY'
```

```python
# ❌ BAD PRACTICE - Verbose Error Messages
def api_view(request):
    try:
        # Some operation
        result = complex_operation()
        return JsonResponse({"data": result})
    except Exception as e:
        # Production mein stack trace mat dikhao!
        return JsonResponse({
            "error": str(e),
            "traceback": traceback.format_exc()  # Sensitive info leak!
        }, status=500)

# ✅ GOOD PRACTICE - User-friendly errors
import logging

logger = logging.getLogger(__name__)

def api_view_secure(request):
    try:
        result = complex_operation()
        return JsonResponse({"data": result})
    except Exception as e:
        # Log internally
        logger.error(f"Error in api_view: {str(e)}", exc_info=True)
        # User ko generic message
        return JsonResponse({
            "error": "Kuch problem hui hai. Baad mein try karo."
        }, status=500)
```

```python
# ❌ BAD PRACTICE - Default Credentials
# docker-compose.yml
services:
  postgres:
    environment:
      POSTGRES_USER: postgres  # Default
      POSTGRES_PASSWORD: postgres  # Default password!

# ✅ GOOD PRACTICE - Secure Defaults
services:
  postgres:
    environment:
      POSTGRES_USER: ${DB_USER:-secure_user}
      POSTGRES_PASSWORD: ${DB_PASSWORD}  # Must be set in .env
      POSTGRES_DB: ${DB_NAME:-secure_app}
```

```python
# Django - Secure Session Configuration
# settings.py

# Session security
SESSION_COOKIE_SECURE = True  # Only send over HTTPS
SESSION_COOKIE_HTTPONLY = True  # No JavaScript access
SESSION_COOKIE_SAMESITE = 'Lax'  # CSRF protection
SESSION_EXPIRE_AT_BROWSER_CLOSE = True
SESSION_COOKIE_AGE = 86400  # 24 hours in seconds

# CSRF protection
CSRF_COOKIE_SECURE = True
CSRF_COOKIE_HTTPONLY = True
CSRF_USE_SESSIONS = True
CSRF_COOKIE_SAMESITE = 'Lax'
```

```python
# FastAPI - CORS Configuration
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# ❌ BAD - Allow all origins
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Very dangerous!
    allow_methods=["*"],
    allow_headers=["*"],
)

# ✅ GOOD - Specific origins
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://yourfrontend.com",
        "https://admin.yourfrontend.com"
    ],
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    allow_credentials=True,
)
```

### Misconfiguration Attack Flow:

```mermaid
graph TD
    subgraph "Common Misconfigurations"
        A[Debug Mode On] --> B[Error Details Leak]
        C[Default Credentials] --> D[Easy Brute Force]
        E[Wildcard CORS] --> F[Cross-Origin Attacks]
        G[Weak Headers] --> H[Clickjacking/XSS]
    end
    
    subgraph "Attacker Actions"
        I[Fuzz Endpoints] --> J[Find Debug Info]
        K[Try Default Passwords] --> L[Admin Access]
        M[Craft Malicious Site] --> N[API Calls from Anywhere]
        O[Iframe Embedding] --> P[UI Redress Attacks]
    end
    
    subgraph "Impact"
        Q[Data Leakage]
        R[Unauthorized Access]
        S[Account Takeover]
        T[CSRF Success]
    end
    
    B --> Q
    D --> R
    D --> S
    F --> R
    H --> T
```

---

## 📦 A06:2021 - Vulnerable Components (असुरक्षित कंपोनेंट्स)

### Kya hai?
Outdated libraries, frameworks, aur dependencies jinme known vulnerabilities hain.

### Django mein Examples:

```python
# ❌ BAD PRACTICE - Old Django Version
# requirements.txt
Django==1.11.29  # 2017 se purana! Many CVEs
djangorestframework==3.9.0  # Vulnerable version

# ✅ GOOD PRACTICE - Keep Updated
# requirements.txt
Django==4.2.7  # Latest stable with security patches
djangorestframework==3.14.0
```

```python
# ❌ BAD PRACTICE - No Security Scanning
import xml.etree.ElementTree as ET

def parse_xml(request):
    xml_data = request.POST.get('data')
    # Vulnerable to XXE (XML External Entity) attacks!
    root = ET.fromstring(xml_data)
    return JsonResponse({"parsed": "done"})

# ✅ GOOD PRACTICE - Use Safe Parsers
def parse_xml_secure(request):
    from defusedxml.ElementTree import fromstring
    
    xml_data = request.POST.get('data')
    # defusedxml prevents XXE attacks
    root = fromstring(xml_data)
    return JsonResponse({"parsed": "done"})
```

### Dependency Check Script:

```python
# security_check.py
import subprocess
import json

def check_vulnerabilities():
    """Check for vulnerable dependencies"""
    
    # Safety check - Python packages
    result = sub.run(['safety', 'check', '--json'], capture_output=True)
    vulns = json.loads(result.stdout)
    
    if vulns.get('vulnerabilities'):
        print("⚠️ Vulnerable packages found:")
        for v in vulns['vulnerabilities']:
            print(f"  - {v['name']} {v['installed']}: {v['advisory']}")
    
    # Bandit - Python code security
    sub.run(['bandit', '-r', './src', '-f', 'json', '-o', 'bandit-report.json'])
    
    # OWASP Dependency Check
    sub.run(['dependency-check', '--scan', './requirements.txt', 
             '--format', 'HTML', '--out', './reports'])

if __name__ == "__main__":
    check_vulnerabilities()
```

### Automated Security Updates:

```python
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      time: "09:00"
      timezone: "Asia/Kolkata"
    open-pull-requests-limit: 10
    security-updates-only: false
    reviewers:
      - "security-team"
    labels:
      - "dependencies"
      - "security"
    
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
```

### Vulnerable Components Impact:

```mermaid
graph LR
    subgraph "Dependencies"
        A[Django 1.11] --> B[Known CVEs: CVE-2022-1234]
        C[Requests 2.20] --> D[Known CVEs: CVE-2021-1234]
        E[Jinja2 2.10] --> F[Known CVEs: CVE-2020-1234]
    end
    
    subgraph "Attack Vector"
        G[Attacker] --> H[Scan for CVEs]
        H --> I[Exploit Public PoC]
        I --> J[Gain Access]
    end
    
    subgraph "Impact"
        K[RCE - Remote Code Execution]
        L[Data Breach]
        M[DoS Attack]
        N[Privilege Escalation]
    end
    
    B --> I
    D --> I
    F --> I
    J --> K
    J --> L
    J --> M
    J --> N
```

---

## 🔑 A07:2021 - Identification & Authentication Failures

### Kya hai?
Weak password policies, session management flaws, credential stuffing vulnerabilities.

### Django mein Examples:

```python
# ❌ BAD PRACTICE - Weak Password Validation
class UserRegistrationForm(forms.Form):
    username = forms.CharField()
    password = forms.CharField(widget=forms.PasswordInput)
    # No password strength check!

# ✅ GOOD PRACTICE - Strong Password Validation
from django.contrib.auth.password_validation import validate_password
from django.core.exceptions import ValidationError

class SecureRegistrationForm(forms.Form):
    username = forms.CharField(min_length=3, max_length=150)
    password = forms.CharField(widget=forms.PasswordInput)
    confirm_password = forms.CharField(widget=forms.PasswordInput)
    
    def clean_password(self):
        password = self.cleaned_data.get('password')
        try:
            validate_password(password)  # Django's built-in validator
        except ValidationError as e:
            raise forms.ValidationError(list(e.messages))
        return password
    
    def clean(self):
        cleaned_data = super().clean()
        password = cleaned_data.get('password')
        confirm = cleaned_data.get('confirm_password')
        
        if password and confirm and password != confirm:
            raise forms.ValidationError("Passwords match nahi kar rahe!")
```

```python
# settings.py - Password Validation Settings
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
        'OPTIONS': {
            'max_similarity': 0.7,  # username se similar na ho
        }
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
        'OPTIONS': {
            'min_length': 8,
        }
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
    # Custom validator for special characters
    {
        'NAME': 'path.to.SpecialCharacterValidator',
    }
]
```

```python
# ❌ BAD PRACTICE - Session Fixation Vulnerable
def login(request):
    username = request.POST.get('username')
    password = request.POST.get('password')
    
    user = authenticate(username=username, password=password)
    if user:
        # ❌ Session ID regenerate nahi kiya!
        request.session['user_id'] = user.id
        return redirect('dashboard')

# ✅ GOOD PRACTICE - Proper Session Management
from django.contrib.auth import login as auth_login

def login_secure(request):
    username = request.POST.get('username')
    password = request.POST.get('password')
    
    user = authenticate(username=username, password=password)
    if user:
        # ✅ Django automatically regenerates session
        auth_login(request, user)
        
        # Add security headers
        response = redirect('dashboard')
        response['X-Content-Type-Options'] = 'nosniff'
        return response
```

```python
# ❌ BAD PRACTICE - No Rate Limiting on Login
def login_view(request):
    if request.method == 'POST':
        form = LoginForm(request.POST)
        if form.is_valid():
            # Attacker 1000 attempts/sec kar sakta hai!
            user = authenticate(**form.cleaned_data)
            if user:
                login(request, user)
                return redirect('dashboard')
            return render(request, 'login.html', {'error': 'Invalid credentials'})

# ✅ GOOD PRACTICE - Rate Limiting with Django Axes
# Install: pip install django-axes

# settings.py
INSTALLED_APPS = [
    ...
    'axes',
]

MIDDLEWARE = [
    'axes.middleware.AxesMiddleware',
    ...
]

AUTHENTICATION_BACKENDS = [
    'axes.backends.AxesBackend',  # Pehle Axes check karega
    'django.contrib.auth.backends.ModelBackend',
]

# Axes configuration
AXES_FAILURE_LIMIT = 5  # 5 failed attempts
AXES_COOLOFF_TIME = 1  # 1 hour block
AXES_LOCK_OUT_AT_FAILURE = True
AXES_RESET_ON_SUCCESS = True  # Success pe counter reset
```

```python
# FastAPI - JWT Authentication with Best Practices
from fastapi import FastAPI, Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer
from jose import JWTError, jwt
from datetime import datetime, timedelta
import secrets

app = FastAPI()

# Secure configuration
SECRET_KEY = secrets.token_urlsafe(32)  # Random secure key
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 7

def create_access_token(data: dict):
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire, "type": "access"})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def create_refresh_token(data: dict):
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS)
    to_encode.update({"exp": expire, "type": "refresh"})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

@app.post("/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    # Rate limiting check here
    user = authenticate_user(form_data.username, form_data.password)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid credentials")
    
    return {
        "access_token": create_access_token({"sub": user.username}),
        "refresh_token": create_refresh_token({"sub": user.username}),
        "token_type": "bearer"
    }

@app.post("/refresh")
async def refresh_token(refresh_token: str):
    try:
        payload = jwt.decode(refresh_token, SECRET_KEY, algorithms=[ALGORITHM])
        if payload.get("type") != "refresh":
            raise HTTPException(status_code=401, detail="Invalid token type")
        
        username = payload.get("sub")
        if not username:
            raise HTTPException(status_code=401, detail="Invalid token")
        
        # Generate new access token
        access_token = create_access_token({"sub": username})
        return {"access_token": access_token, "token_type": "bearer"}
    
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid refresh token")
```

### Authentication Attack Flow:

```mermaid
sequenceDiagram
    participant Attacker
    participant LoginPage
    participant RateLimiter
    participant Database
    
    Note over Attacker: Brute Force Attack
    
    loop 1000 times
        Attacker->>LoginPage: POST /login (user=admin, pass=test1)
        LoginPage->>Database: Check credentials
        Database-->>LoginPage: Invalid
        LoginPage-->>Attacker: 200 OK (Try again)
        Note over LoginPage: ❌ No rate limiting
    end
    
    Note over Attacker: Credential Stuffing
    
    Attacker->>LoginPage: POST /login (user=user@example.com, pass=leaked123)
    LoginPage->>Database: Check credentials
    Database-->>LoginPage: Valid!
    LoginPage-->>Attacker: 302 Redirect to dashboard
    Note over Attacker: ✅ Account compromised!
    
    Note over LoginPage: Session Fixation
    
    Attacker->>User: Send link with sessionid=abc123
    User->>LoginPage: GET /login?sessionid=abc123
    LoginPage->>User: Please login
    User->>LoginPage: POST credentials
    Note over LoginPage: ❌ Session not regenerated
    LoginPage-->>Attacker: Session abc123 now valid!
```

---

## 📝 A08:2021 - Software & Data Integrity Failures

### Kya hai?
Insecure deserialization, supply chain attacks, auto-update without verification.

### Django mein Examples:

```python
# ❌ BAD PRACTICE - Insecure Deserialization (Pickle)
import pickle

def load_user_data(request):
    data_b64 = request.POST.get('data')
    # Attacker malicious pickle bhej sakta hai!
    data = pickle.loads(base64.b64decode(data_b64))
    return JsonResponse(data)

# ✅ GOOD PRACTICE - Use JSON/Safe Formats
import json

def load_user_data_secure(request):
    try:
        data = json.loads(request.POST.get('data', '{}'))
        # Validate data structure
        if not isinstance(data, dict):
            return JsonResponse({"error": "Invalid format"}, status=400)
        return JsonResponse(data)
    except json.JSONDecodeError:
        return JsonResponse({"error": "Invalid JSON"}, status=400)
```

```python
# ❌ BAD PRACTICE - Unsafe YAML Loading
import yaml

def load_config(request):
    config_yaml = request.FILES.get('config')
    # ❌ Arbitrary code execution possible!
    config = yaml.load(config_yaml, Loader=yaml.Loader)
    apply_config(config)
    return JsonResponse({"status": "loaded"})

# ✅ GOOD PRACTICE - Safe YAML Loading
def load_config_secure(request):
    config_yaml = request.FILES.get('config')
    # Safe loader - no arbitrary code execution
    config = yaml.safe_load(config_yaml)
    
    # Validate config structure
    required_keys = ['app_name', 'version', 'settings']
    if not all(key in config for key in required_keys):
        return JsonResponse({"error": "Invalid config format"}, status=400)
    
    apply_config(config)
    return JsonResponse({"status": "loaded"})
```

```python
# ✅ GOOD PRACTICE - Integrity Checks for Updates
import hashlib
import requests
from django.core.files.storage import default_storage

def download_update(version, checksum):
    """Download update with integrity verification"""
    
    # Download from trusted source
    response = requests.get(f"https://updates.example.com/v{version}.zip")
    
    if response.status_code == 200:
        content = response.content
        
        # Verify checksum
        calculated_checksum = hashlib.sha256(content).hexdigest()
        if calculated_checksum != checksum:
            raise ValueError("Update file tampered with!")
        
        # Save securely
        filename = default_storage.save(f"updates/v{version}.zip", content)
        return filename
    
    raise Exception("Update download failed")
```

```python
# ✅ GOOD PRACTICE - Signed JWT Verification
from jose import jwt
from cryptography.x509 import load_pem_x509_certificate

def verify_signed_jwt(token):
    """Verify JWT with public key"""
    
    # Load public key from trusted source
    with open('public_key.pem', 'rb') as f:
        public_key = load_pem_x509_certificate(f.read()).public_key()
    
    try:
        # Verify signature and decode
        payload = jwt.decode(
            token, 
            public_key, 
            algorithms=['RS256'],
            audience='your-app.com',
            issuer='trusted-issuer.com'
        )
        return payload
    except jwt.JWTError as e:
        raise ValueError(f"Invalid token: {e}")
```

### Supply Chain Attack Prevention:

```python
# requirements.txt with hashes (pip hash checking)
Django==4.2.7 --hash=sha256:abc123...
requests==2.31.0 --hash=sha256:def456...
```

```python
# Dockerfile - Multi-stage build with verification
FROM python:3.11-slim AS builder

# Verify package signatures
RUN apt-get update && \
    apt-get install -y --no-install-recommends gnupg && \
    curl -sSL https://example.com/key.gpg | apt-key add -

# Copy requirements with hashes
COPY requirements.txt .
RUN pip install --require-hashes -r requirements.txt

FROM python:3.11-slim
COPY --from=builder /usr/local/lib/python3.11/site-packages/ /usr/local/lib/python3.11/site-packages/
COPY app/ /app
WORKDIR /app
CMD ["python", "app.py"]
```

### Integrity Failure Attack Flow:

```mermaid
graph TD
    subgraph "Insecure Deserialization"
        A[Attacker] --> B[Create Malicious Pickle/YAML]
        B --> C[Send to Vulnerable App]
        C --> D[App Deserializes Unsafely]
        D --> E[Arbitrary Code Execution]
    end
    
    subgraph "Supply Chain Attack"
        F[Compromised Package] --> G[NPM/PyPI Registry]
        G --> H[Developer Downloads]
        H --> I[Malicious Code in Production]
    end
    
    subgraph "Update Tampering"
        J[Man-in-the-Middle] --> K[Intercept Update Download]
        K --> L[Replace with Malicious Version]
        L --> M[App Installs Backdoor]
    end
    
    subgraph "Prevention"
        N[Use Safe Formats JSON/Protobuf]
        O[Verify Checksums]
        P[Code Signing]
        Q[Signed Commits]
        R[Dependency Scanning]
    end
```

---

## 📊 A09:2021 - Security Logging & Monitoring Failures

### Kya hai?
Proper logging na hona, security events monitor na karna, alerts na aana.

### Django mein Examples:

```python
# ❌ BAD PRACTICE - No Logging
def transfer_money(request):
    amount = request.POST.get('amount')
    to_account = request.POST.get('to_account')
    
    # Transfer logic
    process_transfer(request.user, amount, to_account)
    return JsonResponse({"status": "success"})
    # ❌ Koi log nahi - audit trail missing!

# ✅ GOOD PRACTICE - Comprehensive Logging
import logging
import json
from django.utils import timezone

# Configure logger
logger = logging.getLogger('security')

class SecurityLogger:
    @staticmethod
    def log_event(user, action, status, details=None, request=None):
        log_entry = {
            'timestamp': timezone.now().isoformat(),
            'user': user.username if user else 'anonymous',
            'user_id': user.id if user else None,
            'action': action,
            'status': status,
            'ip_address': request.META.get('REMOTE_ADDR') if request else None,
            'user_agent': request.META.get('HTTP_USER_AGENT') if request else None,
            'details': details
        }
        
        if status == 'FAILED':
            logger.error(f"SECURITY: {json.dumps(log_entry)}")
        else:
            logger.info(f"AUDIT: {json.dumps(log_entry)}")

def transfer_money_secure(request):
    try:
        amount = float(request.POST.get('amount', 0))
        to_account = request.POST.get('to_account')
        
        # Validate
        if amount <= 0:
            raise ValueError("Invalid amount")
        
        # Process transfer
        result = process_transfer(request.user, amount, to_account)
        
        # Log success
        SecurityLogger.log_event(
            user=request.user,
            action='MONEY_TRANSFER',
            status='SUCCESS',
            details={'amount': amount, 'to_account': to_account},
            request=request
        )
        
        return JsonResponse({"status": "success", "reference": result.reference})
    
    except Exception as e:
        # Log failure
        SecurityLogger.log_event(
            user=request.user,
            action='MONEY_TRANSFER',
            status='FAILED',
            details={'amount': amount, 'to_account': to_account, 'error': str(e)},
            request=request
        )
        
        return JsonResponse({"error": "Transfer failed"}, status=400)
```

```python
# settings.py - Logging Configuration
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {process:d} {thread:d} {message}',
            'style': '{',
        },
        'security': {
            'format': 'SECURITY: {asctime} - {message}',
            'style': '{',
        },
    },
    'handlers': {
        'security_file': {
            'level': 'INFO',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': '/var/log/app/security.log',
            'maxBytes': 10485760,  # 10MB
            'backupCount': 10,
            'formatter': 'security',
        },
        'audit_file': {
            'level': 'INFO',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': '/var/log/app/audit.log',
            'maxBytes': 10485760,
            'backupCount': 20,
            'formatter': 'verbose',
        },
        'console': {
            'level': 'DEBUG',
            'class': 'logging.StreamHandler',
            'formatter': 'verbose',
        },
    },
    'loggers': {
        'security': {
            'handlers': ['security_file', 'console'],
            'level': 'INFO',
            'propagate': False,
        },
        'audit': {
            'handlers': ['audit_file'],
            'level': 'INFO',
            'propagate': False,
        },
        'django.security': {
            'handlers': ['security_file'],
            'level': 'INFO',
            'propagate': False,
        },
    },
}
```

```python
# ✅ GOOD PRACTICE - Alert System
from django.core.mail import send_mail
from django.template.loader import render_to_string
import redis
from datetime import datetime, timedelta

class SecurityAlertSystem:
    def __init__(self):
        self.redis_client = redis.Redis(host='localhost', port=6379, db=0)
    
    def check_and_alert(self, event_type, user, ip_address):
        """Check thresholds and send alerts"""
        
        # Failed login attempts from same IP
        if event_type == 'failed_login':
            key = f"failed_login:{ip_address}:{datetime.now().hour}"
            attempts = self.redis_client.incr(key)
            self.redis_client.expire(key, 3600)  # 1 hour expiry
            
            if attempts > 5:
                self.send_alert(
                    "Multiple Failed Logins",
                    f"IP {ip_address} ne {attempts} baar login fail kiya"
                )
        
        # Suspicious transactions
        elif event_type == 'large_transaction':
            key = f"large_tx:{user.id}:{datetime.now().date()}"
            total = self.redis_client.incrbyfloat(key, event_data['amount'])
            
            if total > 100000:  # 1 lakh rupees
                self.send_alert(
                    "Large Transaction Alert",
                    f"User {user.username} ne ₹{total} ka transaction kiya"
                )
    
    def send_alert(self, subject, message):
        """Send alert to security team"""
        send_mail(
            subject=f"SECURITY ALERT: {subject}",
            message=message,
            from_email='alerts@yourapp.com',
            recipient_list=['security@yourapp.com'],
            fail_silently=False,
        )
```

### Security Monitoring Dashboard:

```python
# monitoring/dashboard.py
from django.http import JsonResponse
from django.contrib.admin.views.decorators import staff_member_required
from django.db.models import Count
from django.utils import timezone

@staff_member_required
def security_dashboard(request):
    """Security metrics dashboard"""
    
    last_24h = timezone.now() - timedelta(hours=24)
    
    metrics = {
        'failed_logins': LoginAttempt.objects.filter(
            success=False, 
            timestamp__gte=last_24h
        ).count(),
        
        'suspicious_ips': LoginAttempt.objects.filter(
            success=False,
            timestamp__gte=last_24h
        ).values('ip_address').annotate(
            count=Count('id')
        ).filter(count__gt=10).count(),
        
        'large_transactions': Transaction.objects.filter(
            amount__gt=50000,
            timestamp__gte=last_24h
        ).count(),
        
        'api_rate_limit_hits': RateLimitLog.objects.filter(
            timestamp__gte=last_24h
        ).count(),
        
        'active_sessions': Session.objects.filter(
            expire_date__gte=timezone.now()
        ).count(),
    }
    
    return JsonResponse(metrics)
```

### Logging & Monitoring Flow:

```mermaid
graph TD
    subgraph "Application Events"
        A[User Login] --> L[Logging System]
        B[Transaction] --> L
        C[API Call] --> L
        D[Admin Action] --> L
        E[Error Occurred] --> L
    end
    
    subgraph "Log Processing"
        L --> F[Parse & Structure]
        F --> G[Store in Elasticsearch]
        F --> H[Send to SIEM]
        F --> I[Trigger Alerts]
    end
    
    subgraph "Alert Rules"
        J[5+ Failed Logins] --> I
        K[Large Transaction] --> I
        M[SQL Injection Attempt] --> I
        N[Brute Force Pattern] --> I
    end
    
    subgraph "Response"
        I --> O[Email to Security]
        I --> P[SMS to Admin]
        I --> Q[Block IP]
        I --> R[Create Ticket]
    end
    
    subgraph "Monitoring"
        S[Grafana Dashboard]
        T[Real-time Metrics]
        U[Compliance Reports]
        V[Forensic Analysis]
    end
    
    G --> S
    G --> T
    H --> U
    H --> V
```

---

## 🌐 A10:2021 - SSRF (Server-Side Request Forgery)

### Kya hai?
Attacker server ko internal resources ya external URLs pe request bhejne ke liye force karta hai.

### Django mein Examples:

```python
# ❌ BAD PRACTICE - Unvalidated URL Fetching
import requests

def fetch_url(request):
    url = request.GET.get('url')
    # Attacker can access internal services!
    # url = http://localhost:5432 (Database)
    # url = http://169.254.169.254/latest/meta-data/ (AWS metadata)
    
    response = requests.get(url)
    return JsonResponse({"content": response.text})

# ✅ GOOD PRACTICE - URL Validation
from urllib.parse import urlparse
import ipaddress
import socket

class SSRFProtection:
    ALLOWED_SCHEMES = ['https']
    ALLOWED_DOMAINS = ['api.example.com', 'images.example.com']
    BLOCKED_IPS = ['127.0.0.0/8', '10.0.0.0/8', '172.16.0.0/12', 
                   '192.168.0.0/16', '169.254.0.0/16']
    
    @classmethod
    def validate_url(cls, url):
        parsed = urlparse(url)
        
        # Check scheme
        if parsed.scheme not in cls.ALLOWED_SCHEMES:
            raise ValueError(f"Scheme {parsed.scheme} not allowed")
        
        # Check domain
        if parsed.netloc not in cls.ALLOWED_DOMAINS:
            # Resolve IP and check if private
            try:
                ip = socket.gethostbyname(parsed.netloc)
                ip_obj = ipaddress.ip_address(ip)
                
                for block in cls.BLOCKED_IPS:
                    if ip_obj in ipaddress.ip_network(block):
                        raise ValueError(f"IP {ip} is private/restricted")
                
            except socket.gaierror:
                raise ValueError("Could not resolve hostname")
        
        return parsed.geturl()

def fetch_url_secure(request):
    try:
        url = request.GET.get('url')
        safe_url = SSRFProtection.validate_url(url)
        
        # Use timeout and limited size
        response = requests.get(safe_url, timeout=5, stream=True)
        response.raw.read(1024*1024)  # Max 1MB
        
        return JsonResponse({"content": response.text[:1000]})
    
    except Exception as e:
        return JsonResponse({"error": str(e)}, status=400)
```

```python
# FastAPI - SSRF Prevention with Allowlist
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, HttpUrl
import httpx
import ipaddress

app = FastAPI()

class FetchRequest(BaseModel):
    url: HttpUrl
    
    class Config:
        json_schema_extra = {
            "example": {
                "url": "https://api.example.com/data"
            }
        }

# Allowlist approach
ALLOWED_DOMAINS = {
    'api.example.com',
    'api.trusted-source.com',
    'cdn.example.com'
}

def is_safe_url(url: str) -> bool:
    """Check if URL is safe from SSRF"""
    
    parsed = urlparse(url)
    
    # Domain allowlist check
    if parsed.netloc not in ALLOWED_DOMAINS:
        # Resolve and check IP
        try:
            ip = socket.gethostbyname(parsed.netloc)
            ip_obj = ipaddress.ip_address(ip)
            
            # Block private IPs
            if ip_obj.is_private or ip_obj.is_loopback or ip_obj.is_multicast:
                return False
            
            # Block cloud metadata IPs
            if str(ip_obj) in ['169.254.169.254']:
                return False
                
        except socket.gaierror:
            return False
    
    # Block ports other than 80/443
    if parsed.port and parsed.port not in [80, 443]:
        return False
    
    return True

@app.post("/fetch")
async def fetch_external(request: FetchRequest):
    """Fetch external content with SSRF protection"""
    
    if not is_safe_url(str(request.url)):
        raise HTTPException(status_code=400, detail="URL not allowed")
    
    async with httpx.AsyncClient() as client:
        try:
            # Add timeout and size limits
            response = await client.get(
                str(request.url),
                timeout=5.0,
                max_redirects=3,
                follow_redirects=True
            )
            
            # Limit response size
            content = response.text[:1024*1024]  # 1MB max
            
            return {
                "status": response.status_code,
                "content": content[:1000]  # Return first 1000 chars
            }
            
        except httpx.TimeoutException:
            raise HTTPException(status_code=504, detail="Request timeout")
        except Exception as e:
            raise HTTPException(status_code=500, detail=str(e))
```

```python
# ✅ GOOD PRACTICE - URL Validation Middleware
from django.utils.deprecation import MiddlewareMixin
from django.http import JsonResponse
import re

class SSRFProtectionMiddleware(MiddlewareMixin):
    """Middleware to block SSRF attempts"""
    
    SSRF_PATTERNS = [
        r'(127\.0\.0\.1|localhost)',
        r'(169\.254\.169\.254)',  # AWS metadata
        r'(metadata\.google\.internal)',  # GCP metadata
        r'(169\.254\.169\.254)',  # AWS metadata
        r'(10\.\d+\.\d+\.\d+)',  # Private IP range
        r'(172\.(1[6-9]|2[0-9]|3[0-1])\.\d+\.\d+)',  # Private IP range
        r'(192\.168\.\d+\.\d+)',  # Private IP range
    ]
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.compiled_patterns = [re.compile(p, re.I) for p in self.SSRF_PATTERNS]
    
    def __call__(self, request):
        # Check for SSRF attempts in parameters
        for key, value in request.GET.items():
            if self.is_ssrf_attempt(value):
                return JsonResponse(
                    {"error": "SSRF attempt detected"},
                    status=400
                )
        
        return self.get_response(request)
    
    def is_ssrf_attempt(self, value):
        """Check if value contains SSRF patterns"""
        if not isinstance(value, str):
            return False
        
        value = value.lower()
        for pattern in self.compiled_patterns:
            if pattern.search(value):
                return True
        return False
```

### SSRF Attack Flow:

```mermaid
graph TD
    subgraph "Attacker's Goal"
        A[SSRF Payload] --> B[Send to Vulnerable App]
        B --> C{App Makes Request}
    end
    
    subgraph "Internal Network Access"
        C --> D[Access Internal Services]
        D --> E[Database on localhost:5432]
        D --> F[Redis on 127.0.0.1:6379]
        D --> G[Internal Admin Panel]
        D --> H[Cloud Metadata Service]
    end
    
    subgraph "Cloud Metadata Attack"
        H --> I[AWS: 169.254.169.254/latest/meta-data/]
        H --> J[GCP: metadata.google.internal]
        H --> K[Azure: 169.254.169.254/metadata/instance]
        I --> L[Get IAM Credentials]
        J --> L
        K --> L
    end
    
    subgraph "Impact"
        L --> M[Cloud Account Compromise]
        E --> N[Data Breach]
        F --> O[Cache Poisoning]
        G --> P[Admin Access]
    end
    
    subgraph "Prevention"
        Q[URL Allowlist]
        R[Block Private IPs]
        S[Validate Schemes]
        T[Timeout & Size Limits]
        U[DNS Rebinding Protection]
    end
```

---

## 🛡️ Complete Security Checklist

```python
# security_checklist.py
"""
Production Deployment Security Checklist
"""

class SecurityChecklist:
    """
    ✅ = Implemented
    ⚠️ = Needs Review
    ❌ = Not Implemented
    """
    
    # A01: Broken Access Control
    ACCESS_CONTROL = {
        'authentication_required': '✅',
        'role_based_permissions': '✅',
        'object_level_authorization': '⚠️',
        'rate_limiting': '✅',
        'session_timeout': '✅'
    }
    
    # A02: Cryptographic Failures
    CRYPTOGRAPHY = {
        'https_enforced': '✅',
        'strong_hashing': '✅',
        'encrypted_sensitive_data': '⚠️',
        'secure_key_storage': '✅',
        'tls_1.2+': '✅'
    }
    
    # A03: Injection
    INJECTION = {
        'orm_used': '✅',
        'parameterized_queries': '✅',
        'input_validation': '✅',
        'output_encoding': '⚠️',
        'nosql_sanitization': '⚠️'
    }
    
    # A04: Insecure Design
    DESIGN = {
        'threat_modeling': '⚠️',
        'security_requirements': '✅',
        'secure_design_patterns': '✅',
        'business_logic_validation': '✅'
    }
    
    # A05: Security Misconfiguration
    CONFIGURATION = {
        'debug_off': '✅',
        'allowed_hosts_set': '✅',
        'secure_headers': '✅',
        'cors_configured': '✅',
        'error_handling': '✅'
    }
    
    # A06: Vulnerable Components
    DEPENDENCIES = {
        'dependencies_updated': '⚠️',
        'security_scanning': '✅',
        'cve_monitoring': '⚠️',
        'minimal_dependencies': '✅'
    }
    
    # A07: Authentication Failures
    AUTHENTICATION = {
        'strong_passwords': '✅',
        'mfa_enabled': '⚠️',
        'rate_limited_login': '✅',
        'session_regeneration': '✅',
        'secure_password_reset': '✅'
    }
    
    # A08: Integrity Failures
    INTEGRITY = {
        'secure_deserialization': '✅',
        'update_verification': '⚠️',
        'code_signing': '❌',
        'dependency_verification': '✅'
    }
    
    # A09: Logging & Monitoring
    LOGGING = {
        'audit_logs': '✅',
        'security_events': '✅',
        'real_time_alerts': '⚠️',
        'log_analysis': '✅',
        'incident_response': '⚠️'
    }
    
    # A10: SSRF
    SSRF = {
        'url_validation': '✅',
        'allowlist_approach': '✅',
        'private_ip_blocking': '✅',
        'timeout_configuration': '✅'
    }
    
    @classmethod
    def print_report(cls):
        """Print security checklist report"""
        print("=" * 50)
        print("🔒 OWASP TOP 10 SECURITY CHECKLIST")
        print("=" * 50)
        
        for category, items in cls.__dict__.items():
            if not category.startswith('__') and isinstance(items, dict):
                print(f"\n📌 {category.replace('_', ' ').title()}")
                print("-" * 40)
                
                for check, status in items.items():
                    emoji = {
                        '✅': '✅',
                        '⚠️': '⚠️',
                        '❌': '❌'
                    }.get(status, '❓')
                    
                    print(f"  {emoji} {check.replace('_', ' ').title()}")
        
        print("\n" + "=" * 50)
        
        # Calculate score
        total = 0
        implemented = 0
        for items in [cls.ACCESS_CONTROL, cls.CRYPTOGRAPHY, cls.INJECTION,
                     cls.DESIGN, cls.CONFIGURATION, cls.DEPENDENCIES,
                     cls.AUTHENTICATION, cls.INTEGRITY, cls.LOGGING, cls.SSRF]:
            total += len(items)
            implemented += sum(1 for v in items.values() if v == '✅')
        
        score = (implemented / total) * 100
        print(f"\n📊 Security Score: {score:.1f}%")
        print(f"   Total Checks: {total}")
        print(f"   Implemented: {implemented}")
        print(f"   Needs Review: {sum(1 for items in [cls.ACCESS_CONTROL, cls.CRYPTOGRAPHY, cls.INJECTION, cls.DESIGN, cls.CONFIGURATION, cls.DEPENDENCIES, cls.AUTHENTICATION, cls.INTEGRITY, cls.LOGGING, cls.SSRF] for v in items.values() if v == '⚠️')}")
        print(f"   Missing: {sum(1 for items in [cls.ACCESS_CONTROL, cls.CRYPTOGRAPHY, cls.INJECTION, cls.DESIGN, cls.CONFIGURATION, cls.DEPENDENCIES, cls.AUTHENTICATION, cls.INTEGRITY, cls.LOGGING, cls.SSRF] for v in items.values() if v == '❌')}")
        print("=" * 50)

# Run checklist
SecurityChecklist.print_report()
```

---

## 🎯 Final Security Tips

```python
# production_settings.py - Django Production Security Settings

# 1. Security Middleware (Order matters!)
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',  # Security headers
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',  # CSRF protection
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',  # Clickjacking
    'csp.middleware.CSPMiddleware',  # Content Security Policy
]

# 2. HTTPS Settings
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')

# 3. Cookie Security
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = 'Lax'
CSRF_COOKIE_SECURE = True
CSRF_COOKIE_HTTPONLY = True

# 4. Content Security Policy
CSP_DEFAULT_SRC = ("'self'",)
CSP_STYLE_SRC = ("'self'", "'unsafe-inline'", 'https://fonts.googleapis.com')
CSP_SCRIPT_SRC = ("'self'", 'https://code.jquery.com')
CSP_IMG_SRC = ("'self'", 'data:', 'https:')
CSP_FONT_SRC = ("'self'", 'https://fonts.gstatic.com')

# 5. Database Security
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME'),
        'USER': os.environ.get('DB_USER'),
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': os.environ.get('DB_HOST'),
        'PORT': os.environ.get('DB_PORT'),
        'OPTIONS': {
            'sslmode': 'require',  # Encrypted connection
        }
    }
}

# 6. Rate Limiting
RATELIMIT_ENABLE = True
RATELIMIT_USE_CACHE = 'default'
RATELIMIT_VIEW = 'core.views.rate_limited'

# 7. File Upload Security
FILE_UPLOAD_MAX_MEMORY_SIZE = 2621440  # 2.5 MB
DATA_UPLOAD_MAX_MEMORY_SIZE = 2621440
FILE_UPLOAD_PERMISSIONS = 0o644
FILE_UPLOAD_DIRECTORY_PERMISSIONS = 0o755

# 8. Email Security
EMAIL_USE_TLS = True
EMAIL_USE_SSL = False
EMAIL_TIMEOUT = 30

# 9. Cache Security
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.redis.RedisCache',
        'LOCATION': os.environ.get('REDIS_URL'),
        'OPTIONS': {
            'password': os.environ.get('REDIS_PASSWORD'),
            'ssl': True,
        }
    }
}

# 10. Logging Security
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'security': {
            'level': 'INFO',
            'class': 'logging.handlers.SysLogHandler',
            'address': ('logs.example.com', 514),
            'facility': SysLogHandler.LOG_LOCAL2,
        }
    },
    'loggers': {
        'django.security': {
            'handlers': ['security'],
            'level': 'INFO',
        }
    }
}
```

---

## 📚 Summary Table

| Risk | Problem | Solution | Django/FastAPI Tools |
|------|---------|----------|---------------------|
| **A01: Broken Access Control** | Bina permission ke access | @login_required, permissions classes, object-level checks | Django Guardian, DRF permissions |
| **A02: Cryptographic Failures** | Weak encryption | HTTPS, strong hashing, env vars | django-cryptography, python-jose |
| **A03: Injection** | Malicious input | ORM, parameterized queries, validation | Django ORM, Pydantic validators |
| **A04: Insecure Design** | Design flaws | Threat modeling, rate limiting | django-ratelimit, custom middleware |
| **A05: Security Misconfiguration** | Weak settings | Secure headers, debug=False, CORS | django-cors-headers, security middleware |
| **A06: Vulnerable Components** | Old libraries | Regular updates, scanning | safety, bandit, dependabot |
| **A07: Auth Failures** | Weak authentication | MFA, strong passwords, rate limiting | django-axes, django-allauth |
| **A08: Integrity Failures** | Tampered data | Secure serialization, checksums | defusedxml, signed cookies |
| **A09: Logging Failures** | No monitoring | Comprehensive logging, alerts | structlog, sentry, ELK stack |
| **A10: SSRF** | Internal requests | URL validation, allowlist | custom validators, middleware |

---

## 🏆 Conclusion

OWASP Top 10 security risks ko samajhna aur implement karna web application security ki foundation hai. Yaad rakho:

1. **Security ek process hai, product nahi** - Continuously improve karo
2. **Defense in depth** - Multiple layers of security
3. **Least privilege** - Kam se kam permissions do
4. **Never trust user input** - Har input ko validate karo
5. **Keep learning** - Naye vulnerabilities aate rehte hain

**"Security is not a product, but a process"** - Bruce Schneier

---

## 🔗 Useful Resources

- [OWASP Official Website](https://owasp.org)
- [Django Security Documentation](https://docs.djangoproject.com/en/4.2/topics/security/)
- [FastAPI Security](https://fastapi.tiangolo.com/tutorial/security/)
- [Have I Been Pwned](https://haveibeenpwned.com) - Check compromised passwords
- [CVE Database](https://cve.mitre.org) - Known vulnerabilities

---

**याद रखें:** Secure code likhna ek habit hai, feature nahi! 🛡️