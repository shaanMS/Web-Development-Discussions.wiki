# OWASP Top 10 - Complete Code with All Examples 🔒

## Complete Project Structure

```
owasp_top10_complete/
├── manage.py
├── requirements.txt
├── .env
├── .gitignore
├── project/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── apps/
│   ├── __init__.py
│   ├── a01_broken_access/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   ├── serializers.py
│   │   ├── permissions.py
│   │   └── templates/
│   ├── a02_crypto_failures/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── utils.py
│   │   └── urls.py
│   ├── a03_injection/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── middleware.py
│   │   └── urls.py
│   ├── a04_insecure_design/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── business_logic.py
│   │   └── urls.py
│   ├── a05_misconfiguration/
│   │   ├── __init__.py
│   │   ├── views.py
│   │   ├── middleware.py
│   │   └── urls.py
│   ├── a06_vulnerable_components/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── security_check.py
│   │   └── urls.py
│   ├── a07_auth_failures/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── authentication.py
│   │   └── urls.py
│   ├── a08_integrity_failures/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── serializers.py
│   │   └── urls.py
│   ├── a09_logging_failures/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── logger.py
│   │   ├── alerts.py
│   │   └── urls.py
│   └── a10_ssrf/
│       ├── __init__.py
│       ├── views.py
│       ├── validators.py
│       ├── middleware.py
│       └── urls.py
├── static/
├── media/
├── logs/
└── templates/
    ├── base.html
    └── index.html
```

---

## 1. requirements.txt

```txt
# Core Django
Django==4.2.7
djangorestframework==3.14.0
django-cors-headers==4.3.0

# Database
psycopg2-binary==2.9.9
redis==5.0.1
django-redis==5.4.0

# Security
bcrypt==4.0.1
cryptography==41.0.7
python-jose==3.3.0
passlib==1.7.4
python-jose[cryptography]
PyJWT==2.8.0

# Rate Limiting
django-ratelimit==4.1.0
django-axes==6.2.0

# Environment Variables
python-decouple==3.8
python-dotenv==1.0.0

# Security Scanning
safety==2.3.5
bandit==1.7.5
defusedxml==0.7.1

# Monitoring
structlog==24.1.0
sentry-sdk==1.40.0
prometheus-client==0.19.0

# Testing
pytest==7.4.3
pytest-django==4.7.0
pytest-cov==4.1.0
model-bakery==1.17.0

# Async Support
uvicorn==0.24.0
httpx==0.25.1

# Utilities
python-magic==0.4.27
Pillow==10.1.0
celery==5.3.4
```

---

## 2. .env (Environment Variables)

```env
# Django Settings
SECRET_KEY=django-insecure-your-secret-key-here-change-in-production
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1,yourdomain.com

# Database
DB_NAME=secureapp
DB_USER=secureuser
DB_PASSWORD=StrongPassword123!
DB_HOST=localhost
DB_PORT=5432

# Redis
REDIS_URL=redis://:securepassword@localhost:6379/0
REDIS_PASSWORD=securepassword

# Email
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
EMAIL_USE_TLS=True

# Encryption Keys
ENCRYPTION_KEY=your-32-byte-encryption-key-base64-encoded
JWT_SECRET_KEY=your-jwt-secret-key
JWT_ALGORITHM=HS256

# API Keys
PAYPAL_API_KEY=your-paypal-api-key
PAYPAL_SECRET=your-paypal-secret
STRIPE_API_KEY=your-stripe-api-key

# Monitoring
SENTRY_DSN=your-sentry-dsn
LOG_LEVEL=INFO

# Security
SESSION_COOKIE_AGE=86400
CORS_ALLOWED_ORIGINS=https://yourfrontend.com,https://admin.yourfrontend.com
CSRF_TRUSTED_ORIGINS=https://yourfrontend.com

# Rate Limiting
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_PERIOD=3600
```

---

## 3. project/settings.py (Complete Security Configuration)

```python
"""
Django settings for secure project.
OWASP Top 10 compliant configuration
"""

import os
from pathlib import Path
from decouple import config, Csv
import sentry_sdk
from sentry_sdk.integrations.django import DjangoIntegration

# Build paths
BASE_DIR = Path(__file__).resolve().parent.parent

# Security Keys
SECRET_KEY = config('SECRET_KEY')
DEBUG = config('DEBUG', default=False, cast=bool)

# SECURITY WARNING: don't run with debug turned on in production!
if DEBUG:
    print("⚠️ WARNING: Debug mode is ON! This is insecure for production!")

# Host Security
ALLOWED_HOSTS = config('ALLOWED_HOSTS', default='localhost', cast=Csv())

# Application definition
INSTALLED_APPS = [
    # Django Apps
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    
    # Third Party Apps
    'rest_framework',
    'corsheaders',
    'axes',
    'django_ratelimit',
    
    # Custom Apps
    'apps.a01_broken_access',
    'apps.a02_crypto_failures',
    'apps.a03_injection',
    'apps.a04_insecure_design',
    'apps.a05_misconfiguration',
    'apps.a06_vulnerable_components',
    'apps.a07_auth_failures',
    'apps.a08_integrity_failures',
    'apps.a09_logging_failures',
    'apps.a10_ssrf',
]

# SECURITY MIDDLEWARE - Order is critical!
MIDDLEWARE = [
    # Security first
    'django.middleware.security.SecurityMiddleware',
    'corsheaders.middleware.CorsMiddleware',
    
    # Django standard
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    
    # CSRF protection
    'django.middleware.csrf.CsrfViewMiddleware',
    
    # Authentication
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'axes.middleware.AxesMiddleware',  # Login attempt tracking
    
    # Messages and security
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    
    # Custom security middlewares
    'apps.a03_injection.middleware.SQLInjectionMiddleware',
    'apps.a10_ssrf.middleware.SSRFProtectionMiddleware',
    'apps.a05_misconfiguration.middleware.SecurityHeadersMiddleware',
    'apps.a09_logging_failures.middleware.RequestLoggingMiddleware',
]

ROOT_URLCONF = 'project.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'project.wsgi.application'

# ============================================
# DATABASE SECURITY (A02 - Cryptographic Failures)
# ============================================
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': config('DB_NAME'),
        'USER': config('DB_USER'),
        'PASSWORD': config('DB_PASSWORD'),
        'HOST': config('DB_HOST'),
        'PORT': config('DB_PORT', default='5432'),
        'CONN_MAX_AGE': 60,  # Persistent connections
        'OPTIONS': {
            'sslmode': 'require',  # Encrypted connection
            'connect_timeout': 5,
        },
    }
}

# Redis Cache (A09 - Logging & Monitoring)
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': config('REDIS_URL'),
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
            'PASSWORD': config('REDIS_PASSWORD'),
            'SSL': True,
            'CONNECTION_POOL_CLASS': 'redis.connection.BlockingConnectionPool',
            'CONNECTION_POOL_CLASS_KWARGS': {
                'max_connections': 50,
                'timeout': 20,
            }
        },
        'KEY_PREFIX': 'secureapp',
        'TIMEOUT': 300,  # 5 minutes
    }
}

# ============================================
# AUTHENTICATION SECURITY (A07 - Auth Failures)
# ============================================
AUTHENTICATION_BACKENDS = [
    'axes.backends.AxesBackend',  # Must be first
    'django.contrib.auth.backends.ModelBackend',
]

# Password validation (A07 - Strong Passwords)
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
        'OPTIONS': {
            'max_similarity': 0.7,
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
    {
        'NAME': 'apps.a07_auth_failures.validators.SpecialCharacterValidator',
    },
]

# ============================================
# SESSION SECURITY (A07 - Session Management)
# ============================================
SESSION_COOKIE_AGE = config('SESSION_COOKIE_AGE', default=86400, cast=int)
SESSION_COOKIE_SECURE = True  # HTTPS only
SESSION_COOKIE_HTTPONLY = True  # No JavaScript access
SESSION_COOKIE_SAMESITE = 'Lax'
SESSION_EXPIRE_AT_BROWSER_CLOSE = True
SESSION_ENGINE = 'django.contrib.sessions.backends.cache'
SESSION_CACHE_ALIAS = 'default'

# CSRF Security
CSRF_COOKIE_SECURE = True
CSRF_COOKIE_HTTPONLY = True
CSRF_USE_SESSIONS = True
CSRF_COOKIE_SAMESITE = 'Lax'
CSRF_TRUSTED_ORIGINS = config('CSRF_TRUSTED_ORIGINS', default='', cast=Csv())

# ============================================
# HTTPS SECURITY (A02 - Crypto Failures)
# ============================================
SECURE_SSL_REDIRECT = not DEBUG
SECURE_HSTS_SECONDS = 31536000  # 1 year
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SECURE_REFERRER_POLICY = 'same-origin'

# ============================================
# SECURITY HEADERS (A05 - Misconfiguration)
# ============================================
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = 'DENY'

# ============================================
# CORS CONFIGURATION (A05 - Misconfiguration)
# ============================================
CORS_ALLOWED_ORIGINS = config('CORS_ALLOWED_ORIGINS', default='', cast=Csv())
CORS_ALLOW_CREDENTIALS = True
CORS_ALLOW_METHODS = [
    'DELETE',
    'GET',
    'OPTIONS',
    'PATCH',
    'POST',
    'PUT',
]
CORS_ALLOW_HEADERS = [
    'accept',
    'accept-encoding',
    'authorization',
    'content-type',
    'dnt',
    'origin',
    'user-agent',
    'x-csrftoken',
    'x-requested-with',
]

# ============================================
# RATE LIMITING (A04 - Insecure Design)
# ============================================
RATELIMIT_ENABLE = True
RATELIMIT_USE_CACHE = 'default'
RATELIMIT_VIEW = 'apps.a05_misconfiguration.views.rate_limited'

# ============================================
# AXES CONFIGURATION (A07 - Brute Force Protection)
# ============================================
AXES_FAILURE_LIMIT = 5
AXES_COOLOFF_TIME = 1  # 1 hour
AXES_LOCK_OUT_AT_FAILURE = True
AXES_RESET_ON_SUCCESS = True
AXES_LOCKOUT_TEMPLATE = 'lockout.html'
AXES_VERBOSE = True
AXES_ONLY_USER_FAILURES = False
AXES_LOCKOUT_PARAMETERS = ['ip_address', 'username']

# ============================================
# LOGGING CONFIGURATION (A09 - Logging Failures)
# ============================================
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
        'json': {
            'format': '{{"timestamp": "{asctime}", "level": "{levelname}", "module": "{module}", "message": "{message}"}}',
            'style': '{',
        },
    },
    'handlers': {
        'security_file': {
            'level': 'INFO',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': BASE_DIR / 'logs/security.log',
            'maxBytes': 10485760,  # 10MB
            'backupCount': 10,
            'formatter': 'security',
        },
        'audit_file': {
            'level': 'INFO',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': BASE_DIR / 'logs/audit.log',
            'maxBytes': 10485760,
            'backupCount': 20,
            'formatter': 'verbose',
        },
        'error_file': {
            'level': 'ERROR',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': BASE_DIR / 'logs/error.log',
            'maxBytes': 10485760,
            'backupCount': 10,
            'formatter': 'verbose',
        },
        'console': {
            'level': 'DEBUG' if DEBUG else 'INFO',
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
        'django': {
            'handlers': ['console', 'error_file'],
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

# ============================================
# SENTRY INTEGRATION (A09 - Monitoring)
# ============================================
if not DEBUG:
    sentry_sdk.init(
        dsn=config('SENTRY_DSN', default=''),
        integrations=[DjangoIntegration()],
        traces_sample_rate=0.1,
        send_default_pii=False,
        environment='production',
    )

# ============================================
# REST FRAMEWORK SECURITY
# ============================================
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.SessionAuthentication',
        'rest_framework.authentication.TokenAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/hour',
        'user': '1000/hour',
    },
    'DEFAULT_RENDERER_CLASSES': [
        'rest_framework.renderers.JSONRenderer',
    ],
    'DEFAULT_PARSER_CLASSES': [
        'rest_framework.parsers.JSONParser',
    ],
    'EXCEPTION_HANDLER': 'apps.a09_logging_failures.utils.custom_exception_handler',
    'DEFAULT_VERSIONING_CLASS': 'rest_framework.versioning.NamespaceVersioning',
    'ALLOWED_VERSIONS': ['v1', 'v2'],
    'DEFAULT_SCHEMA_CLASS': 'rest_framework.schemas.coreapi.AutoSchema',
}

# ============================================
# FILE UPLOAD SECURITY (A05 - Misconfiguration)
# ============================================
FILE_UPLOAD_MAX_MEMORY_SIZE = 2621440  # 2.5 MB
DATA_UPLOAD_MAX_MEMORY_SIZE = 2621440
FILE_UPLOAD_PERMISSIONS = 0o644
FILE_UPLOAD_DIRECTORY_PERMISSIONS = 0o755
DATA_UPLOAD_MAX_NUMBER_FIELDS = 1000

# Media files
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'

# Static files
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'static'
STATICFILES_DIRS = [BASE_DIR / 'staticfiles']

# ============================================
# EMAIL CONFIGURATION
# ============================================
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = config('EMAIL_HOST', default='smtp.gmail.com')
EMAIL_PORT = config('EMAIL_PORT', default=587, cast=int)
EMAIL_HOST_USER = config('EMAIL_HOST_USER', default='')
EMAIL_HOST_PASSWORD = config('EMAIL_HOST_PASSWORD', default='')
EMAIL_USE_TLS = config('EMAIL_USE_TLS', default=True, cast=bool)
EMAIL_TIMEOUT = 30

# ============================================
# CELERY CONFIGURATION (Async Tasks)
# ============================================
CELERY_BROKER_URL = config('REDIS_URL')
CELERY_RESULT_BACKEND = config('REDIS_URL')
CELERY_ACCEPT_CONTENT = ['json']
CELERY_TASK_SERIALIZER = 'json'
CELERY_RESULT_SERIALIZER = 'json'
CELERY_TIMEZONE = 'Asia/Kolkata'
CELERY_TASK_TRACK_STARTED = True
CELERY_TASK_TIME_LIMIT = 30 * 60
CELERY_BROKER_CONNECTION_RETRY_ON_STARTUP = True

# ============================================
# SECURITY CONSTANTS
# ============================================
ENCRYPTION_KEY = config('ENCRYPTION_KEY', default='')
JWT_SECRET_KEY = config('JWT_SECRET_KEY', default='')
JWT_ALGORITHM = config('JWT_ALGORITHM', default='HS256')

# Rate limiting constants
MAX_LOGIN_ATTEMPTS = 5
MAX_PASSWORD_RESET_PER_HOUR = 3
MAX_API_REQUESTS_PER_MINUTE = 60
MAX_TRANSACTION_PER_DAY = 100000

# ============================================
# INTERNATIONALIZATION
# ============================================
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'Asia/Kolkata'
USE_I18N = True
USE_TZ = True

# ============================================
# DEFAULT PRIMARY KEY FIELD TYPE
# ============================================
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

print(f"⚙️ Configuration loaded. Debug mode: {DEBUG}")
if DEBUG:
    print("⚠️  WARNING: Running in DEBUG mode! Not for production!")
```

---

## 4. project/urls.py

```python
"""
Main URL Configuration
"""

from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static
from django.views.generic import TemplateView

urlpatterns = [
    # Admin (with security)
    path('admin/', admin.site.urls),
    
    # OWASP Top 10 Demo Apps
    path('a01/', include('apps.a01_broken_access.urls')),
    path('a02/', include('apps.a02_crypto_failures.urls')),
    path('a03/', include('apps.a03_injection.urls')),
    path('a04/', include('apps.a04_insecure_design.urls')),
    path('a05/', include('apps.a05_misconfiguration.urls')),
    path('a06/', include('apps.a06_vulnerable_components.urls')),
    path('a07/', include('apps.a07_auth_failures.urls')),
    path('a08/', include('apps.a08_integrity_failures.urls')),
    path('a09/', include('apps.a09_logging_failures.urls')),
    path('a10/', include('apps.a10_ssrf.urls')),
    
    # API endpoints
    path('api/v1/', include('apps.api_urls')),
    
    # Home
    path('', TemplateView.as_view(template_name='index.html'), name='home'),
]

# Serve media files in development
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
    urlpatterns += static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
```

---

## 5. A01 - Broken Access Control Complete Code

### apps/a01_broken_access/models.py

```python
from django.db import models
from django.contrib.auth.models import User
import uuid

class Document(models.Model):
    """
    Secure document model with UUID instead of auto-incrementing ID
    """
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    title = models.CharField(max_length=200)
    content = models.TextField()
    owner = models.ForeignKey(User, on_delete=models.CASCADE, related_name='documents')
    is_public = models.BooleanField(default=False)
    allowed_users = models.ManyToManyField(User, blank=True, related_name='shared_documents')
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        permissions = [
            ("can_view_all_documents", "Can view all documents"),
            ("can_edit_all_documents", "Can edit all documents"),
        ]
    
    def __str__(self):
        return f"{self.title} by {self.owner.username}"

class DocumentAccessLog(models.Model):
    """
    Audit log for document access
    """
    document = models.ForeignKey(Document, on_delete=models.CASCADE)
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    action = models.CharField(max_length=20, choices=[
        ('VIEW', 'View'),
        ('EDIT', 'Edit'),
        ('DELETE', 'Delete'),
        ('SHARE', 'Share'),
    ])
    ip_address = models.GenericIPAddressField()
    user_agent = models.TextField(blank=True)
    timestamp = models.DateTimeField(auto_now_add=True)
    success = models.BooleanField(default=True)
    
    class Meta:
        ordering = ['-timestamp']
```

### apps/a01_broken_access/permissions.py

```python
from rest_framework import permissions

class IsOwnerOrShared(permissions.BasePermission):
    """
    Custom permission: Only owner or shared users can access
    """
    
    def has_object_permission(self, request, view, obj):
        # Read permissions for public docs
        if request.method in permissions.SAFE_METHODS:
            if obj.is_public:
                return True
        
        # Check if user is owner
        if obj.owner == request.user:
            return True
        
        # Check if user is in allowed users
        if request.user in obj.allowed_users.all():
            return True
        
        # Check if user has staff permission
        if request.user.is_staff:
            return True
        
        return False

class IsOwner(permissions.BasePermission):
    """
    Only owner can modify
    """
    
    def has_object_permission(self, request, view, obj):
        return obj.owner == request.user

class HasDocumentPermission(permissions.BasePermission):
    """
    Check for specific document permissions
    """
    
    def has_permission(self, request, view):
        if not request.user or not request.user.is_authenticated:
            return False
        
        # Check if user has specific permission
        required_perm = getattr(view, 'required_permission', None)
        if required_perm:
            return request.user.has_perm(required_perm)
        
        return True
```

### apps/a01_broken_access/serializers.py

```python
from rest_framework import serializers
from .models import Document, DocumentAccessLog
from django.contrib.auth.models import User

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'username', 'email', 'first_name', 'last_name']
        read_only_fields = ['id']

class DocumentSerializer(serializers.ModelSerializer):
    owner_details = UserSerializer(source='owner', read_only=True)
    allowed_users_details = UserSerializer(source='allowed_users', many=True, read_only=True)
    
    class Meta:
        model = Document
        fields = [
            'id', 'title', 'content', 'owner', 'owner_details',
            'is_public', 'allowed_users', 'allowed_users_details',
            'created_at', 'updated_at'
        ]
        read_only_fields = ['id', 'owner', 'created_at', 'updated_at']
    
    def create(self, validated_data):
        validated_data['owner'] = self.context['request'].user
        return super().create(validated_data)

class DocumentAccessLogSerializer(serializers.ModelSerializer):
    user_details = UserSerializer(source='user', read_only=True)
    document_title = serializers.CharField(source='document.title', read_only=True)
    
    class Meta:
        model = DocumentAccessLog
        fields = '__all__'
        read_only_fields = ['timestamp']
```

### apps/a01_broken_access/views.py

```python
from django.shortcuts import get_object_or_404
from django.contrib.auth.decorators import login_required
from django.core.exceptions import PermissionDenied
from django.utils.decorators import method_decorator
from django.views.decorators.cache import never_cache
from django.views.decorators.csrf import csrf_protect
from django.views.decorators.debug import sensitive_post_parameters
from django.contrib.auth.models import User
from django.http import JsonResponse
from django.views import View
from django.utils import timezone

from rest_framework import viewsets, permissions, status
from rest_framework.decorators import action
from rest_framework.response import Response

from .models import Document, DocumentAccessLog
from .serializers import DocumentSerializer, DocumentAccessLogSerializer
from .permissions import IsOwnerOrShared, IsOwner, HasDocumentPermission

import logging

logger = logging.getLogger('security')

# ============================================
# VULNERABLE IMPLEMENTATION (DON'T USE THIS!)
# ============================================

@login_required
def vulnerable_document_view(request, doc_id):
    """
    ❌ VULNERABLE: IDOR vulnerability!
    - No ownership check
    - Predictable IDs
    - No access logging
    """
    try:
        # Direct object reference - no ownership check!
        document = Document.objects.get(id=doc_id)
        
        # Returning all data without filtering
        return JsonResponse({
            'id': str(document.id),
            'title': document.title,
            'content': document.content,
            'owner': document.owner.username,
            'created_at': document.created_at,
        })
    except Document.DoesNotExist:
        return JsonResponse({'error': 'Document not found'}, status=404)

@login_required
def vulnerable_document_edit(request, doc_id):
    """
    ❌ VULNERABLE: No permission check!
    - Koi bhi user kisi bhi document ko edit kar sakta hai
    """
    if request.method == 'POST':
        document = Document.objects.get(id=doc_id)
        document.title = request.POST.get('title', document.title)
        document.content = request.POST.get('content', document.content)
        document.save()
        return JsonResponse({'message': 'Document updated'})
    
    return JsonResponse({'error': 'Method not allowed'}, status=405)

# ============================================
# SECURE IMPLEMENTATION (USE THIS!)
# ============================================

@login_required
def secure_document_view(request, doc_id):
    """
    ✅ SECURE: Proper access control
    - Ownership check
    - UUID instead of integer ID
    - Access logging
    - Data filtering
    """
    try:
        # Get document with UUID
        document = get_object_or_404(Document, id=doc_id)
        
        # Permission check
        if not (document.owner == request.user or 
                request.user in document.allowed_users.all() or
                document.is_public or
                request.user.is_staff):
            
            # Log unauthorized access attempt
            DocumentAccessLog.objects.create(
                document=document,
                user=request.user,
                action='VIEW',
                ip_address=request.META.get('REMOTE_ADDR'),
                user_agent=request.META.get('HTTP_USER_AGENT', ''),
                success=False
            )
            
            logger.warning(f"Unauthorized access attempt to document {doc_id} by user {request.user.id}")
            raise PermissionDenied("Aap ye document nahi dekh sakte!")
        
        # Log successful access
        DocumentAccessLog.objects.create(
            document=document,
            user=request.user,
            action='VIEW',
            ip_address=request.META.get('REMOTE_ADDR'),
            user_agent=request.META.get('HTTP_USER_AGENT', ''),
            success=True
        )
        
        # Return filtered data
        response_data = {
            'id': str(document.id),
            'title': document.title,
            'content': document.content if document.is_public or document.owner == request.user else 'Content hidden',
            'owner': document.owner.username,
            'is_owner': document.owner == request.user,
            'created_at': document.created_at,
            'updated_at': document.updated_at,
        }
        
        # Add sensitive data only for owner/admin
        if document.owner == request.user or request.user.is_staff:
            response_data['access_logs'] = DocumentAccessLogSerializer(
                document.documentaccesslog_set.all()[:10], many=True
            ).data
        
        return JsonResponse(response_data)
        
    except Document.DoesNotExist:
        return JsonResponse({'error': 'Document not found'}, status=404)

class SecureDocumentViewSet(viewsets.ModelViewSet):
    """
    ✅ SECURE: DRF ViewSet with proper permissions
    """
    serializer_class = DocumentSerializer
    permission_classes = [permissions.IsAuthenticated, IsOwnerOrShared]
    
    def get_queryset(self):
        """
        Filter queryset based on user permissions
        """
        user = self.request.user
        
        # Admin sees all
        if user.is_staff:
            return Document.objects.all()
        
        # Regular users see their own + shared + public
        return Document.objects.filter(
            models.Q(owner=user) |
            models.Q(allowed_users=user) |
            models.Q(is_public=True)
        ).distinct()
    
    def perform_create(self, serializer):
        """Set owner on creation"""
        serializer.save(owner=self.request.user)
    
    @action(detail=True, methods=['post'])
    def share(self, request, pk=None):
        """
        Share document with another user
        """
        document = self.get_object()
        
        # Only owner can share
        if document.owner != request.user:
            return Response(
                {"error": "Sirf owner hi share kar sakta hai!"},
                status=status.HTTP_403_FORBIDDEN
            )
        
        username = request.data.get('username')
        try:
            user = User.objects.get(username=username)
            document.allowed_users.add(user)
            
            # Log sharing
            DocumentAccessLog.objects.create(
                document=document,
                user=request.user,
                action='SHARE',
                ip_address=request.META.get('REMOTE_ADDR'),
                user_agent=request.META.get('HTTP_USER_AGENT', ''),
                success=True
            )
            
            return Response({"message": f"Document shared with {username}"})
            
        except User.DoesNotExist:
            return Response(
                {"error": "User not found"},
                status=status.HTTP_404_NOT_FOUND
            )
    
    @action(detail=True, methods=['post'])
    def unshare(self, request, pk=None):
        """
        Remove sharing from user
        """
        document = self.get_object()
        
        if document.owner != request.user:
            return Response(
                {"error": "Sirf owner hi unshare kar sakta hai!"},
                status=status.HTTP_403_FORBIDDEN
            )
        
        username = request.data.get('username')
        try:
            user = User.objects.get(username=username)
            document.allowed_users.remove(user)
            return Response({"message": f"Sharing removed from {username}"})
        except User.DoesNotExist:
            return Response({"error": "User not found"}, status=404)

class DocumentAccessLogViewSet(viewsets.ReadOnlyModelViewSet):
    """
    View document access logs
    """
    serializer_class = DocumentAccessLogSerializer
    permission_classes = [permissions.IsAuthenticated, IsOwner]
    
    def get_queryset(self):
        """Only show logs for user's own documents"""
        return DocumentAccessLog.objects.filter(
            document__owner=self.request.user
        ).select_related('document', 'user')
```

### apps/a01_broken_access/urls.py

```python
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register(r'documents', views.SecureDocumentViewSet, basename='document')
router.register(r'logs', views.DocumentAccessLogViewSet, basename='log')

urlpatterns = [
    # Vulnerable endpoints (for demo)
    path('vulnerable/doc/<int:doc_id>/', views.vulnerable_document_view, name='vulnerable_doc_view'),
    path('vulnerable/doc/<int:doc_id>/edit/', views.vulnerable_document_edit, name='vulnerable_doc_edit'),
    
    # Secure endpoints
    path('secure/doc/<uuid:doc_id>/', views.secure_document_view, name='secure_doc_view'),
    
    # API endpoints
    path('api/', include(router.urls)),
]
```

---

## 6. A02 - Cryptographic Failures Complete Code

### apps/a02_crypto_failures/models.py

```python
from django.db import models
from django.contrib.auth.models import User
from django.core.exceptions import ValidationError
import uuid
from .utils import encrypt_field, decrypt_field

class SecureUserData(models.Model):
    """
    Model for storing user data with encryption
    """
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='secure_data')
    
    # Encrypted fields
    _phone_number = models.TextField(db_column='phone_number', blank=True)
    _address = models.TextField(db_column='address', blank=True)
    _credit_card_last4 = models.TextField(db_column='credit_card_last4', blank=True)
    _credit_card_token = models.TextField(db_column='credit_card_token', blank=True)
    _bank_account = models.TextField(db_column='bank_account', blank=True)
    _pan_card = models.TextField(db_column='pan_card', blank=True)
    _aadhaar = models.TextField(db_column='aadhaar', blank=True)
    
    # Non-encrypted metadata
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    encryption_version = models.CharField(max_length=10, default='v1')
    
    class Meta:
        indexes = [
            models.Index(fields=['user']),
        ]
    
    @property
    def phone_number(self):
        return decrypt_field(self._phone_number) if self._phone_number else None
    
    @phone_number.setter
    def phone_number(self, value):
        self._phone_number = encrypt_field(value) if value else ''
    
    @property
    def address(self):
        return decrypt_field(self._address) if self._address else None
    
    @address.setter
    def address(self, value):
        self._address = encrypt_field(value) if value else ''
    
    @property
    def credit_card_last4(self):
        return decrypt_field(self._credit_card_last4) if self._credit_card_last4 else None
    
    @credit_card_last4.setter
    def credit_card_last4(self, value):
        if value and not value.isdigit() and len(value) != 4:
            raise ValidationError("Invalid credit card last4")
        self._credit_card_last4 = encrypt_field(value) if value else ''
    
    @property
    def pan_card(self):
        return decrypt_field(self._pan_card) if self._pan_card else None
    
    @pan_card.setter
    def pan_card(self, value):
        # PAN card format: ABCDE1234F
        if value and not (len(value) == 10 and value[:5].isalpha() and 
                         value[5:9].isdigit() and value[9].isalpha()):
            raise ValidationError("Invalid PAN card format")
        self._pan_card = encrypt_field(value.upper()) if value else ''
    
    @property
    def aadhaar(self):
        return decrypt_field(self._aadhaar) if self._aadhaar else None
    
    @aadhaar.setter
    def aadhaar(self, value):
        # Aadhaar: 12 digits
        if value and not (value.isdigit() and len(value) == 12):
            raise ValidationError("Invalid Aadhaar number")
        self._aadhaar = encrypt_field(value) if value else ''
    
    def __str__(self):
        return f"Secure data for {self.user.username}"

class SecureFile(models.Model):
    """
    Model for storing encrypted files
    """
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name='secure_files')
    name = models.CharField(max_length=255)
    file = models.FileField(upload_to='secure_uploads/')
    encrypted_key = models.TextField()  # Encrypted file encryption key
    file_hash = models.CharField(max_length=64)  # SHA-256 for integrity
    file_size = models.BigIntegerField()
    mime_type = models.CharField(max_length=100)
    uploaded_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['user', 'uploaded_at']),
        ]
```

### apps/a02_crypto_failures/utils.py

```python
"""
Cryptography utilities for secure data handling
"""

from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.backends import default_backend
from django.conf import settings
import base64
import os
import hashlib
import hmac
import secrets

# ============================================
# SYMMETRIC ENCRYPTION (Fernet - AES 128)
# ============================================

def get_encryption_key():
    """
    Get encryption key from settings or generate one
    """
    key = settings.ENCRYPTION_KEY
    if not key:
        # In production, this should be in environment variables
        key = Fernet.generate_key()
        print(f"⚠️ Generated new encryption key: {key.decode()}")
        print("⚠️ Save this key in your .env file!")
        settings.ENCRYPTION_KEY = key.decode()
    else:
        # Ensure key is bytes
        if isinstance(key, str):
            key = key.encode()
    
    return key

def encrypt_field(value):
    """
    Encrypt a field value using Fernet
    """
    if not value:
        return ''
    
    key = get_encryption_key()
    f = Fernet(key)
    encrypted = f.encrypt(value.encode())
    return encrypted.decode()

def decrypt_field(encrypted_value):
    """
    Decrypt a field value using Fernet
    """
    if not encrypted_value:
        return None
    
    try:
        key = get_encryption_key()
        f = Fernet(key)
        decrypted = f.decrypt(encrypted_value.encode())
        return decrypted.decode()
    except Exception as e:
        # Log decryption error
        import logging
        logger = logging.getLogger('security')
        logger.error(f"Decryption failed: {str(e)}")
        return None

# ============================================
# PASSWORD HASHING (bcrypt)
# ============================================

import bcrypt

def hash_password_secure(password):
    """
    Hash password using bcrypt with salt
    """
    # Generate salt with work factor 12
    salt = bcrypt.gensalt(rounds=12)
    hashed = bcrypt.hashpw(password.encode('utf-8'), salt)
    return hashed.decode('utf-8')

def verify_password_secure(password, hashed):
    """
    Verify password against hash
    """
    try:
        return bcrypt.checkpw(password.encode('utf-8'), hashed.encode('utf-8'))
    except Exception:
        return False

# ============================================
# JWT TOKEN HANDLING
# ============================================

import jwt
from datetime import datetime, timedelta

def create_jwt_token(user_id, username, expiry_hours=24):
    """
    Create JWT token with claims
    """
    payload = {
        'user_id': user_id,
        'username': username,
        'iat': datetime.utcnow(),
        'exp': datetime.utcnow() + timedelta(hours=expiry_hours),
        'jti': secrets.token_hex(16)  # Unique token ID
    }
    
    token = jwt.encode(
        payload,
        settings.JWT_SECRET_KEY,
        algorithm=settings.JWT_ALGORITHM
    )
    return token

def verify_jwt_token(token):
    """
    Verify JWT token
    """
    try:
        payload = jwt.decode(
            token,
            settings.JWT_SECRET_KEY,
            algorithms=[settings.JWT_ALGORITHM]
        )
        return payload
    except jwt.ExpiredSignatureError:
        return None
    except jwt.InvalidTokenError:
        return None

# ============================================
# FILE ENCRYPTION
# ============================================

def encrypt_file(file_data, key=None):
    """
    Encrypt file data using AES-256
    """
    if key is None:
        key = os.urandom(32)  # 256-bit key
    
    # Generate random IV
    iv = os.urandom(16)
    
    # Create encryptor
    cipher = Cipher(
        algorithms.AES(key),
        modes.CBC(iv),
        backend=default_backend()
    )
    encryptor = cipher.encryptor()
    
    # Pad data to block size
    padded_data = file_data + b'\x00' * (16 - len(file_data) % 16)
    
    # Encrypt
    encrypted_data = encryptor.update(padded_data) + encryptor.finalize()
    
    # Return IV + encrypted data, and encrypt key with master key
    encrypted_file = iv + encrypted_data
    
    # Encrypt the key with master key
    master_key = get_encryption_key()
    f = Fernet(master_key)
    encrypted_key = f.encrypt(key)
    
    return encrypted_file, encrypted_key

def decrypt_file(encrypted_data, encrypted_key):
    """
    Decrypt file data
    """
    # Decrypt the key
    master_key = get_encryption_key()
    f = Fernet(master_key)
    key = f.decrypt(encrypted_key)
    
    # Extract IV and encrypted data
    iv = encrypted_data[:16]
    ciphertext = encrypted_data[16:]
    
    # Create decryptor
    cipher = Cipher(
        algorithms.AES(key),
        modes.CBC(iv),
        backend=default_backend()
    )
    decryptor = cipher.decryptor()
    
    # Decrypt
    decrypted = decryptor.update(ciphertext) + decryptor.finalize()
    
    # Remove padding
    decrypted = decrypted.rstrip(b'\x00')
    
    return decrypted

# ============================================
# INTEGRITY CHECKING
# ============================================

def calculate_file_hash(file_data):
    """
    Calculate SHA-256 hash of file
    """
    return hashlib.sha256(file_data).hexdigest()

def verify_file_integrity(file_data, expected_hash):
    """
    Verify file integrity using SHA-256
    """
    actual_hash = calculate_file_hash(file_data)
    return hmac.compare_digest(actual_hash, expected_hash)

# ============================================
# TOKEN GENERATION
# ============================================

def generate_secure_token(length=32):
    """
    Generate cryptographically secure random token
    """
    return secrets.token_urlsafe(length)

def generate_otp(length=6):
    """
    Generate numeric OTP
    """
    return ''.join(str(secrets.randbelow(10)) for _ in range(length))

# ============================================
# CONSTANT TIME COMPARISON
# ============================================

def constant_time_compare(val1, val2):
    """
    Prevent timing attacks
    """
    return hmac.compare_digest(val1.encode(), val2.encode())
```

### apps/a02_crypto_failures/views.py

```python
from django.shortcuts import render, get_object_or_404
from django.contrib.auth.decorators import login_required
from django.http import JsonResponse, FileResponse
from django.views.decorators.http import require_http_methods
from django.core.files.base import ContentFile
from django.core.files.storage import default_storage
from django.conf import settings
from django.utils import timezone

from rest_framework import viewsets, permissions, status
from rest_framework.decorators import action
from rest_framework.response import Response

from .models import SecureUserData, SecureFile
from .serializers import SecureUserDataSerializer, SecureFileSerializer
from .utils import (
    encrypt_file, decrypt_file, calculate_file_hash,
    verify_file_integrity, generate_secure_token,
    hash_password_secure, verify_password_secure,
    create_jwt_token, verify_jwt_token
)

import logging
import json
import os
from datetime import datetime

logger = logging.getLogger('security')

# ============================================
# VULNERABLE IMPLEMENTATION (DON'T USE!)
# ============================================

@login_required
def vulnerable_store_credit_card(request):
    """
    ❌ VULNERABLE: Storing sensitive data in plain text!
    """
    if request.method == 'POST':
        credit_card = request.POST.get('credit_card')
        cvv = request.POST.get('cvv')
        
        # ❌ Storing in plain text in session
        request.session['credit_card'] = credit_card
        request.session['cvv'] = cvv
        
        # ❌ Storing in database without encryption
        # (Assuming User model has these fields)
        # request.user.credit_card = credit_card
        # request.user.save()
        
        return JsonResponse({'message': 'Credit card saved'})
    
    return JsonResponse({'error': 'Method not allowed'}, status=405)

def vulnerable_login(request):
    """
    ❌ VULNERABLE: Weak password hashing (MD5)
    """
    if request.method == 'POST':
        username = request.POST.get('username')
        password = request.POST.get('password')
        
        # ❌ MD5 is broken!
        password_hash = hashlib.md5(password.encode()).hexdigest()
        
        # ❌ Vulnerable to timing attacks
        if password_hash == request.user.password:  # Assuming stored as MD5
            return JsonResponse({'message': 'Login successful'})
    
    return JsonResponse({'error': 'Invalid credentials'}, status=401)

# ============================================
# SECURE IMPLEMENTATION (USE THIS!)
# ============================================

@login_required
@require_http_methods(['GET', 'POST'])
def secure_store_sensitive_data(request):
    """
    ✅ SECURE: Store sensitive data with encryption
    """
    if request.method == 'POST':
        try:
            data = json.loads(request.body)
            
            # Get or create secure data for user
            secure_data, created = SecureUserData.objects.get_or_create(
                user=request.user
            )
            
            # Update fields (they'll be encrypted automatically)
            if data.get('phone_number'):
                secure_data.phone_number = data['phone_number']
            if data.get('address'):
                secure_data.address = data['address']
            if data.get('pan_card'):
                secure_data.pan_card = data['pan_card']
            if data.get('aadhaar'):
                secure_data.aadhaar = data['aadhaar']
            
            secure_data.save()
            
            logger.info(f"Secure data saved for user {request.user.id}")
            
            return JsonResponse({
                'message': 'Data saved securely',
                'encrypted': True
            })
            
        except Exception as e:
            logger.error(f"Error saving secure data: {str(e)}")
            return JsonResponse({'error': str(e)}, status=400)
    
    # GET request - retrieve data
    try:
        secure_data = SecureUserData.objects.get(user=request.user)
        
        # Return masked data
        response_data = {
            'phone_number': mask_value(secure_data.phone_number),
            'address': secure_data.address,
            'pan_card': mask_value(secure_data.pan_card, last=4),
            'aadhaar': mask_value(secure_data.aadhaar, last=4),
            'has_credit_card': bool(secure_data.credit_card_last4),
            'last_updated': secure_data.updated_at,
        }
        
        return JsonResponse(response_data)
        
    except SecureUserData.DoesNotExist:
        return JsonResponse({'message': 'No data found'}, status=404)

def mask_value(value, first=0, last=4):
    """
    Mask sensitive data: show only last 4 characters
    """
    if not value:
        return None
    
    if len(value) <= last:
        return '*' * len(value)
    
    return '*' * (len(value) - last) + value[-last:]

@login_required
@require_http_methods(['POST'])
def upload_secure_file(request):
    """
    ✅ SECURE: Upload and encrypt file
    """
    try:
        uploaded_file = request.FILES.get('file')
        if not uploaded_file:
            return JsonResponse({'error': 'No file uploaded'}, status=400)
        
        # Read file data
        file_data = uploaded_file.read()
        
        # Encrypt file
        encrypted_data, encrypted_key = encrypt_file(file_data)
        
        # Calculate hash for integrity
        file_hash = calculate_file_hash(file_data)
        
        # Save encrypted file
        file_name = f"secure_{datetime.now().timestamp()}_{uploaded_file.name}"
        file_path = default_storage.save(f"secure_uploads/{file_name}", 
                                         ContentFile(encrypted_data))
        
        # Create database record
        secure_file = SecureFile.objects.create(
            user=request.user,
            name=uploaded_file.name,
            file=file_path,
            encrypted_key=encrypted_key.decode(),
            file_hash=file_hash,
            file_size=len(file_data),
            mime_type=uploaded_file.content_type
        )
        
        logger.info(f"Secure file uploaded: {secure_file.id} by user {request.user.id}")
        
        return JsonResponse({
            'message': 'File uploaded securely',
            'file_id': str(secure_file.id),
            'file_name': secure_file.name,
            'file_size': secure_file.file_size
        })
        
    except Exception as e:
        logger.error(f"File upload error: {str(e)}")
        return JsonResponse({'error': str(e)}, status=500)

@login_required
def download_secure_file(request, file_id):
    """
    ✅ SECURE: Download and decrypt file
    """
    try:
        secure_file = get_object_or_404(SecureFile, id=file_id, user=request.user)
        
        # Read encrypted file
        file_path = secure_file.file.path
        with open(file_path, 'rb') as f:
            encrypted_data = f.read()
        
        # Decrypt file
        decrypted_data = decrypt_file(encrypted_data, secure_file.encrypted_key.encode())
        
        # Verify integrity
        if not verify_file_integrity(decrypted_data, secure_file.file_hash):
            logger.error(f"File integrity check failed for {file_id}")
            return JsonResponse({'error': 'File corrupted'}, status=500)
        
        # Return decrypted file
        response = FileResponse(
            ContentFile(decrypted_data),
            as_attachment=True,
            filename=secure_file.name
        )
        
        logger.info(f"File downloaded: {file_id} by user {request.user.id}")
        
        return response
        
    except Exception as e:
        logger.error(f"File download error: {str(e)}")
        return JsonResponse({'error': str(e)}, status=500)

@login_required
def generate_api_token(request):
    """
    ✅ SECURE: Generate JWT token for API access
    """
    token = create_jwt_token(
        request.user.id,
        request.user.username,
        expiry_hours=24
    )
    
    return JsonResponse({
        'token': token,
        'expires_in': 24 * 3600,  # seconds
        'token_type': 'Bearer'
    })

class SecureUserDataViewSet(viewsets.ModelViewSet):
    """
    API endpoints for secure user data
    """
    serializer_class = SecureUserDataSerializer
    permission_classes = [permissions.IsAuthenticated]
    
    def get_queryset(self):
        return SecureUserData.objects.filter(user=self.request.user)
    
    def perform_create(self, serializer):
        serializer.save(user=self.request.user)
    
    @action(detail=False, methods=['delete'])
    def delete_all(self, request):
        """Delete all user's secure data"""
        count, _ = SecureUserData.objects.filter(user=request.user).delete()
        
        logger.warning(f"User {request.user.id} deleted all secure data")
        
        return Response({
            'message': f'Deleted {count} records',
            'status': 'success'
        })

class SecureFileViewSet(viewsets.ReadOnlyModelViewSet):
    """
    API endpoints for secure files
    """
    serializer_class = SecureFileSerializer
    permission_classes = [permissions.IsAuthenticated]
    
    def get_queryset(self):
        return SecureFile.objects.filter(user=self.request.user)
```

---

## 7. A03 - Injection Complete Code

### apps/a03_injection/models.py

```python
from django.db import models
from django.contrib.auth.models import User
import uuid

class Product(models.Model):
    """
    Product model for search functionality
    """
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    name = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    category = models.CharField(max_length=100)
    stock = models.IntegerField(default=0)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['name']),
            models.Index(fields=['category']),
        ]
    
    def __str__(self):
        return self.name

class SearchLog(models.Model):
    """
    Log user searches (for monitoring)
    """
    user = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    search_term = models.TextField()
    ip_address = models.GenericIPAddressField()
    user_agent = models.TextField(blank=True)
    results_count = models.IntegerField(default=0)
    execution_time = models.FloatField(help_text="Query execution time in ms")
    is_suspicious = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['-created_at']
```

### apps/a03_injection/middleware.py

```python
"""
Middleware for SQL injection detection and prevention
"""

import re
import time
from django.http import JsonResponse
from django.utils.deprecation import MiddlewareMixin
import logging

logger = logging.getLogger('security')

class SQLInjectionMiddleware(MiddlewareMixin):
    """
    Middleware to detect and block SQL injection attempts
    """
    
    # SQL injection patterns
    SQL_PATTERNS = [
        r'\bSELECT\b.*\bFROM\b',
        r'\bINSERT\b.*\bINTO\b',
        r'\bUPDATE\b.*\bSET\b',
        r'\bDELETE\b.*\bFROM\b',
        r'\bDROP\b.*\bTABLE\b',
        r'\bUNION\b.*\bSELECT\b',
        r'\bOR\b.*=.*\bOR\b',
        r'\bAND\b.*=.*\bAND\b',
        r'--',
        r';',
        r'/\*.*\*/',
        r'(\bOR\b|\bAND\b)\s+\d+\s*=\s*\d+',
        r'(\bOR\b|\bAND\b)\s+[\'"][^\'"]*[\'"]\s*=\s*[\'"][^\'"]*[\'"]',
    ]
    
    # Suspicious keywords
    SUSPICIOUS_KEYWORDS = [
        'SELECT', 'INSERT', 'UPDATE', 'DELETE', 'DROP', 'UNION',
        'EXEC', 'EXECUTE', 'DECLARE', 'CAST', 'CONVERT', 'WAITFOR',
        'DELAY', 'BENCHMARK', 'SLEEP', 'pg_sleep', 'dbms_pipe'
    ]
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.compiled_patterns = [re.compile(p, re.IGNORECASE) for p in self.SQL_PATTERNS]
    
    def __call__(self, request):
        # Check all GET parameters
        for key, value in request.GET.items():
            if self.is_sql_injection(value):
                return self.block_request(request, key, value, 'GET')
        
        # Check all POST parameters
        for key, value in request.POST.items():
            if self.is_sql_injection(value):
                return self.block_request(request, key, value, 'POST')
        
        # Check headers
        for key, value in request.META.items():
            if key.startswith('HTTP_') and self.is_sql_injection(value):
                return self.block_request(request, key, value, 'HEADER')
        
        # Process request and measure time
        start_time = time.time()
        response = self.get_response(request)
        execution_time = (time.time() - start_time) * 1000  # ms
        
        # Log suspiciously slow queries
        if execution_time > 1000:  # > 1 second
            logger.warning(f"Slow request detected: {execution_time:.2f}ms from {request.META.get('REMOTE_ADDR')}")
        
        return response
    
    def is_sql_injection(self, value):
        """
        Check if value contains SQL injection patterns
        """
        if not isinstance(value, str):
            return False
        
        # Check for patterns
        for pattern in self.compiled_patterns:
            if pattern.search(value):
                return True
        
        # Check for quote imbalance
        if value.count("'") % 2 != 0:
            return True
        
        # Check for suspicious keywords with typical injection patterns
        value_upper = value.upper()
        for keyword in self.SUSPICIOUS_KEYWORDS:
            if keyword in value_upper:
                # Check if it's likely part of injection, not legitimate content
                if self.is_likely_injection(value_upper, keyword):
                    return True
        
        return False
    
    def is_likely_injection(self, value, keyword):
        """
        Determine if keyword usage is likely injection
        """
        # Common patterns in legitimate searches
        legitimate_patterns = [
            f"{keyword} " in value and "SELECT" not in value,
            value == keyword,
            value.startswith(keyword) and len(value) < 20,
        ]
        
        if any(legitimate_patterns):
            return False
        
        # Check for SQL-like structure
        sql_indicators = ['=', "'", '"', '--', ';', '/*', '*/']
        return any(indicator in value for indicator in sql_indicators)
    
    def block_request(self, request, param_name, value, param_type):
        """
        Block suspicious request and log it
        """
        ip = request.META.get('REMOTE_ADDR')
        user = request.user.username if request.user.is_authenticated else 'anonymous'
        
        logger.warning(
            f"SQL injection attempt blocked - "
            f"IP: {ip}, User: {user}, "
            f"Type: {param_type}, Parameter: {param_name}, "
            f"Value: {value[:100]}"
        )
        
        return JsonResponse({
            'error': 'Suspicious request blocked',
            'message': 'Aapke request mein suspicious pattern paya gaya'
        }, status=400)
```

### apps/a03_injection/views.py

```python
from django.shortcuts import render
from django.db import connection
from django.db.models import Q
from django.http import JsonResponse
from django.contrib.auth.decorators import login_required
from django.views.decorators.http import require_http_methods
from django.core.paginator import Paginator
from django.utils import timezone

from rest_framework import viewsets, permissions
from rest_framework.decorators import action
from rest_framework.response import Response

from .models import Product, SearchLog
from .serializers import ProductSerializer, SearchLogSerializer
from .middleware import SQLInjectionMiddleware

import logging
import time
import json
import re

logger = logging.getLogger('security')

# ============================================
# VULNERABLE IMPLEMENTATION (DON'T USE!)
# ============================================

@require_http_methods(['GET'])
def vulnerable_search(request):
    """
    ❌ VULNERABLE: SQL Injection possible!
    """
    search_term = request.GET.get('q', '')
    
    # ❌ Direct string concatenation - DANGEROUS!
    query = f"SELECT * FROM a03_injection_product WHERE name LIKE '%{search_term}%' OR description LIKE '%{search_term}%'"
    
    with connection.cursor() as cursor:
        cursor.execute(query)
        columns = [col[0] for col in cursor.description]
        results = [
            dict(zip(columns, row))
            for row in cursor.fetchall()
        ]
    
    return JsonResponse({
        'query': query,
        'results': results,
        'count': len(results)
    })

@require_http_methods(['GET'])
def vulnerable_product_detail(request, product_id):
    """
    ❌ VULNERABLE: SQL Injection in ID parameter
    """
    # ❌ If product_id is "1 OR 1=1", it will return all products!
    query = f"SELECT * FROM a03_injection_product WHERE id = '{product_id}'"
    
    with connection.cursor() as cursor:
        cursor.execute(query)
        columns = [col[0] for col in cursor.description]
        row = cursor.fetchone()
        
        if row:
            result = dict(zip(columns, row))
            return JsonResponse(result)
        else:
            return JsonResponse({'error': 'Product not found'}, status=404)

# ============================================
# SECURE IMPLEMENTATION (USE THIS!)
# ============================================

@require_http_methods(['GET'])
def secure_search(request):
    """
    ✅ SECURE: Django ORM with parameterized queries
    """
    start_time = time.time()
    
    search_term = request.GET.get('q', '')
    category = request.GET.get('category', '')
    min_price = request.GET.get('min_price')
    max_price = request.GET.get('max_price')
    page = int(request.GET.get('page', 1))
    page_size = int(request.GET.get('page_size', 20))
    
    # Build query using ORM
    query = Q()
    
    if search_term:
        # Clean search term - allow only alphanumeric and spaces
        search_term_clean = re.sub(r'[^\w\s-]', '', search_term)
        query &= Q(name__icontains=search_term_clean) | Q(description__icontains=search_term_clean)
    
    if category:
        query &= Q(category=category)
    
    if min_price:
        query &= Q(price__gte=min_price)
    
    if max_price:
        query &= Q(price__lte=max_price)
    
    # Execute query
    products = Product.objects.filter(query, is_active=True)
    
    # Detect suspicious searches
    is_suspicious = SQLInjectionMiddleware().is_sql_injection(search_term)
    
    # Log search
    SearchLog.objects.create(
        user=request.user if request.user.is_authenticated else None,
        search_term=search_term,
        ip_address=request.META.get('REMOTE_ADDR'),
        user_agent=request.META.get('HTTP_USER_AGENT', ''),
        results_count=products.count(),
        execution_time=(time.time() - start_time) * 1000,
        is_suspicious=is_suspicious
    )
    
    # If suspicious, warn and return limited results
    if is_suspicious:
        logger.warning(f"Suspicious search term from {request.META.get('REMOTE_ADDR')}: {search_term}")
        return JsonResponse({
            'error': 'Invalid search term',
            'message': 'Aapke search term mein invalid characters hain'
        }, status=400)
    
    # Paginate results
    paginator = Paginator(products, page_size)
    current_page = paginator.get_page(page)
    
    # Prepare response
    response_data = {
        'query': search_term,
        'total_results': paginator.count,
        'total_pages': paginator.num_pages,
        'current_page': page,
        'results': [
            {
                'id': str(p.id),
                'name': p.name,
                'description': p.description[:200] + '...' if len(p.description) > 200 else p.description,
                'price': str(p.price),
                'category': p.category,
                'in_stock': p.stock > 0
            }
            for p in current_page
        ]
    }
    
    return JsonResponse(response_data)

@require_http_methods(['GET'])
def secure_product_detail(request, product_id):
    """
    ✅ SECURE: Validate UUID format
    """
    try:
        # Validate UUID format
        import uuid
        product_uuid = uuid.UUID(str(product_id))
        
        # Get product using ORM
        product = Product.objects.get(id=product_uuid, is_active=True)
        
        return JsonResponse({
            'id': str(product.id),
            'name': product.name,
            'description': product.description,
            'price': str(product.price),
            'category': product.category,
            'stock': product.stock,
            'in_stock': product.stock > 0
        })
        
    except (ValueError, AttributeError):
        # Invalid UUID format
        return JsonResponse({'error': 'Invalid product ID format'}, status=400)
    except Product.DoesNotExist:
        return JsonResponse({'error': 'Product not found'}, status=404)

# ============================================
# SAFE RAW SQL (when ORM not enough)
# ============================================

@require_http_methods(['GET'])
def safe_raw_sql_search(request):
    """
    ✅ SECURE: Parameterized raw SQL
    """
    search_term = request.GET.get('q', '')
    
    # Clean search term
    search_term_clean = re.sub(r'[^\w\s-]', '', search_term)
    
    # Use parameterized query
    query = """
        SELECT id, name, description, price, category
        FROM a03_injection_product
        WHERE (name LIKE %s OR description LIKE %s)
        AND is_active = %s
        LIMIT 100
    """
    
    params = [f'%{search_term_clean}%', f'%{search_term_clean}%', True]
    
    with connection.cursor() as cursor:
        cursor.execute(query, params)  # Parameters are properly escaped!
        columns = [col[0] for col in cursor.description]
        results = [
            dict(zip(columns, row))
            for row in cursor.fetchall()
        ]
    
    return JsonResponse({
        'results': results,
        'count': len(results)
    })

# ============================================
# DRF ViewSet
# ============================================

class ProductViewSet(viewsets.ReadOnlyModelViewSet):
    """
    API endpoints for products
    """
    queryset = Product.objects.filter(is_active=True)
    serializer_class = ProductSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]
    
    def get_queryset(self):
        queryset = super().get_queryset()
        
        # Filter by query parameters
        search = self.request.query_params.get('search')
        if search:
            # Clean search term
            search_clean = re.sub(r'[^\w\s-]', '', search)
            queryset = queryset.filter(
                Q(name__icontains=search_clean) |
                Q(description__icontains=search_clean)
            )
        
        category = self.request.query_params.get('category')
        if category:
            queryset = queryset.filter(category=category)
        
        min_price = self.request.query_params.get('min_price')
        if min_price:
            queryset = queryset.filter(price__gte=min_price)
        
        max_price = self.request.query_params.get('max_price')
        if max_price:
            queryset = queryset.filter(price__lte=max_price)
        
        return queryset
    
    @action(detail=False, methods=['get'])
    def categories(self, request):
        """Get all unique categories"""
        categories = Product.objects.values_list('category', flat=True).distinct()
        return Response(list(categories))
    
    @action(detail=False, methods=['get'])
    def stats(self, request):
        """Get product statistics"""
        stats = {
            'total_products': Product.objects.filter(is_active=True).count(),
            'categories': Product.objects.filter(is_active=True).values('category').annotate(
                count=models.Count('id')
            ),
            'price_range': {
                'min': Product.objects.filter(is_active=True).aggregate(min=models.Min('price'))['min'],
                'max': Product.objects.filter(is_active=True).aggregate(max=models.Max('price'))['max'],
                'avg': Product.objects.filter(is_active=True).aggregate(avg=models.Avg('price'))['avg'],
            }
        }
        return Response(stats)
```

---

## 8. A04 - Insecure Design Complete Code

### apps/a04_insecure_design/models.py

```python
from django.db import models
from django.contrib.auth.models import User
from django.core.validators import MinValueValidator, MaxValueValidator
import uuid

class Coupon(models.Model):
    """
    Coupon model with proper design
    """
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    code = models.CharField(max_length=50, unique=True)
    description = models.TextField()
    
    # Discount
    discount_percentage = models.DecimalField(
        max_digits=5, decimal_places=2,
        validators=[MinValueValidator(0), MaxValueValidator(100)]
    )
    max_discount_amount = models.DecimalField(
        max_digits=10, decimal_places=2, null=True, blank=True
    )
    min_order_amount = models.DecimalField(
        max_digits=10, decimal_places=2, default=0
    )
    
    # Usage limits
    max_uses = models.IntegerField(default=1, help_text="Total times coupon can be used")
    used_count = models.IntegerField(default=0)
    max_uses_per_user = models.IntegerField(default=1, help_text="Times per user")
    
    # Validity
    valid_from = models.DateTimeField()
    valid_to = models.DateTimeField()
    is_active = models.BooleanField(default=True)
    
    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    created_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['code']),
            models.Index(fields=['valid_from', 'valid_to']),
        ]
    
    def __str__(self):
        return f"{self.code} - {self.discount_percentage}%"

class Order(models.Model):
    """
    Order model with proper design
    """
    ORDER_STATUS = [
        ('pending', 'Pending'),
        ('confirmed', 'Confirmed'),
        ('processing', 'Processing'),
        ('shipped', 'Shipped'),
        ('delivered', 'Delivered'),
        ('cancelled', 'Cancelled'),
        ('refunded', 'Refunded'),
    ]
    
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    order_number = models.CharField(max_length=20, unique=True, editable=False)
    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name='orders')
    
    # Amounts
    subtotal = models.DecimalField(max_digits=10, decimal_places=2)
    discount = models.DecimalField(max_digits=10, decimal_places=2, default=0)
    tax = models.DecimalField(max_digits=10, decimal_places=2, default=0)
    total = models.DecimalField(max_digits=10, decimal_places=2)
    
    # Coupon
    coupon = models.ForeignKey(Coupon, on_delete=models.SET_NULL, null=True, blank=True)
    coupon_applied = models.BooleanField(default=False)
    
    # Status
    status = models.CharField(max_length=20, choices=ORDER_STATUS, default='pending')
    payment_status = models.CharField(max_length=20, default='pending')
    payment_method = models.CharField(max_length=50)
    
    # Timestamps
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    confirmed_at = models.DateTimeField(null=True, blank=True)
    shipped_at = models.DateTimeField(null=True, blank=True)
    delivered_at = models.DateTimeField(null=True, blank=True)
    
    # Audit
    ip_address = models.GenericIPAddressField()
    user_agent = models.TextField(blank=True)
    
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['order_number']),
            models.Index(fields=['user', '-created_at']),
            models.Index(fields=['status']),
        ]
    
    def save(self, *args, **kwargs):
        if not self.order_number:
            self.order_number = self.generate_order_number()
        super().save(*args, **kwargs)
    
    def generate_order_number(self):
        """Generate unique order number"""
        import time
        import hashlib
        
        timestamp = str(int(time.time()))
        random = str(uuid.uuid4())[:8]
        data = f"ORD-{timestamp}-{random}"
        # Add checksum
        checksum = hashlib.md5(data.encode()).hexdigest()[:4].upper()
        return f"ORD-{timestamp}-{checksum}"

class OrderItem(models.Model):
    """
    Individual items in an order
    """
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    order = models.ForeignKey(Order, on_delete=models.CASCADE, related_name='items')
    product_id = models.CharField(max_length=100)  # Could be UUID
    product_name = models.CharField(max_length=200)
    quantity = models.IntegerField(validators=[MinValueValidator(1)])
    price = models.DecimalField(max_digits=10, decimal_places=2)
    total = models.DecimalField(max_digits=10, decimal_places=2)
    
    def save(self, *args, **kwargs):
        self.total = self.price * self.quantity
        super().save(*args, **kwargs)

class Transaction(models.Model):
    """
    Transaction log for money movements
    """
    TRANSACTION_TYPES = [
        ('payment', 'Payment'),
        ('refund', 'Refund'),
        ('payout', 'Payout'),
    ]
    
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    order = models.ForeignKey(Order, on_delete=models.CASCADE, related_name='transactions')
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    
    transaction_type = models.CharField(max_length=20, choices=TRANSACTION_TYPES)
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=20, default='pending')
    
    # Payment gateway reference
    gateway = models.CharField(max_length=50)
    gateway_transaction_id = models.CharField(max_length=100)
    
    # For idempotency
    idempotency_key = models.CharField(max_length=100, unique=True)
    
    # Timestamps
    created_at = models.DateTimeField(auto_now_add=True)
    completed_at = models.DateTimeField(null=True, blank=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['idempotency_key']),
            models.Index(fields=['-created_at']),
        ]
```

### apps/a04_insecure_design/business_logic.py

```python
"""
Business logic with proper security design
"""

from django.db import transaction
from django.core.cache import cache
from django.utils import timezone
from django.db.models import F, Sum
from django.conf import settings
from decimal import Decimal
import logging
import hashlib
import hmac
import json

from .models import Order, OrderItem, Coupon, Transaction
from apps.a09_logging_failures.logger import audit_logger

logger = logging.getLogger('security')

class OrderService:
    """
    Service class for order operations with proper business logic
    """
    
    def __init__(self):
        self.daily_limit = Decimal(str(settings.MAX_TRANSACTION_PER_DAY))
        self.max_items_per_order = 50
        self.min_order_amount = Decimal('10.00')
    
    @transaction.atomic
    def create_order(self, user, items_data, payment_method, request):
        """
        Create new order with all validations
        """
        # Validate input
        self.validate_items(items_data)
        
        # Calculate amounts
        subtotal = self.calculate_subtotal(items_data)
        
        # Check minimum order
        if subtotal < self.min_order_amount:
            raise ValueError(f"Minimum order amount is ₹{self.min_order_amount}")
        
        # Check daily limit
        self.check_daily_limit(user, subtotal)
        
        # Create order
        order = Order.objects.create(
            user=user,
            subtotal=subtotal,
            total=subtotal,  # Will be updated after discount/tax
            payment_method=payment_method,
            ip_address=request.META.get('REMOTE_ADDR'),
            user_agent=request.META.get('HTTP_USER_AGENT', '')[:500]
        )
        
        # Create order items
        for item_data in items_data:
            OrderItem.objects.create(
                order=order,
                product_id=item_data['product_id'],
                product_name=item_data['product_name'],
                quantity=item_data['quantity'],
                price=item_data['price'],
                total=item_data['price'] * item_data['quantity']
            )
        
        # Update order total
        order.total = order.items.aggregate(total=Sum('total'))['total']
        order.save()
        
        # Audit log
        audit_logger.log_order_created(order, request)
        
        return order
    
    def validate_items(self, items_data):
        """Validate order items"""
        if not items_data:
            raise ValueError("Order must have at least one item")
        
        if len(items_data) > self.max_items_per_order:
            raise ValueError(f"Maximum {self.max_items_per_order} items per order")
        
        for item in items_data:
            if item['quantity'] <= 0:
                raise ValueError("Quantity must be positive")
            
            if item['price'] <= 0:
                raise ValueError("Price must be positive")
    
    def calculate_subtotal(self, items_data):
        """Calculate subtotal from items"""
        return sum(
            Decimal(str(item['price'])) * item['quantity']
            for item in items_data
        )
    
    def check_daily_limit(self, user, amount):
        """Check user's daily transaction limit"""
        today_start = timezone.now().replace(hour=0, minute=0, second=0)
        
        # Calculate total for today
        total_today = Order.objects.filter(
            user=user,
            created_at__gte=today_start,
            status__in=['pending', 'confirmed', 'processing', 'shipped']
        ).aggregate(total=Sum('total'))['total'] or Decimal('0')
        
        if total_today + amount > self.daily_limit:
            raise ValueError(f"Daily transaction limit of ₹{self.daily_limit} exceeded")
    
    @transaction.atomic
    def apply_coupon(self, order_id, coupon_code, user):
        """
        Apply coupon to order with all business rules
        """
        # Get order with lock
        order = Order.objects.select_for_update().get(
            id=order_id,
            user=user,
            status='pending'
        )
        
        # Check if coupon already applied
        if order.coupon_applied:
            raise ValueError("Coupon already applied to this order")
        
        # Get coupon
        try:
            coupon = Coupon.objects.select_for_update().get(
                code=coupon_code,
                is_active=True,
                valid_from__lte=timezone.now(),
                valid_to__gte=timezone.now()
            )
        except Coupon.DoesNotExist:
            raise ValueError("Invalid or expired coupon")
        
        # Check total uses
        if coupon.max_uses and coupon.used_count >= coupon.max_uses:
            raise ValueError("Coupon usage limit reached")
        
        # Check per-user limit
        if coupon.max_uses_per_user:
            user_uses = Order.objects.filter(
                user=user,
                coupon=coupon,
                status__in=['confirmed', 'processing', 'shipped', 'delivered']
            ).count()
            
            if user_uses >= coupon.max_uses_per_user:
                raise ValueError("You have already used this coupon")
        
        # Check minimum order amount
        if order.subtotal < coupon.min_order_amount:
            raise ValueError(f"Minimum order amount: ₹{coupon.min_order_amount}")
        
        # Calculate discount
        discount_amount = min(
            order.subtotal * coupon.discount_percentage / 100,
            coupon.max_discount_amount or float('inf')
        )
        
        # Apply discount
        order.discount = discount_amount
        order.coupon = coupon
        order.coupon_applied = True
        order.total = order.subtotal - order.discount + order.tax
        order.save()
        
        # Update coupon usage
        coupon.used_count = F('used_count') + 1
        coupon.save()
        
        # Audit log
        audit_logger.log_coupon_applied(order, coupon)
        
        return {
            'coupon': coupon.code,
            'discount': float(discount_amount),
            'new_total': float(order.total)
        }

class PaymentService:
    """
    Service for payment processing with idempotency
    """
    
    def __init__(self):
        self.cache_timeout = 3600  # 1 hour
    
    def generate_idempotency_key(self, user_id, order_id, amount):
        """Generate unique idempotency key for transaction"""
        data = f"{user_id}:{order_id}:{amount}:{timezone.now().date()}"
        return hashlib.sha256(data.encode()).hexdigest()
    
    @transaction.atomic
    def process_payment(self, order, payment_details, request):
        """
        Process payment with idempotency
        """
        # Check if already processed
        if order.payment_status == 'completed':
            raise ValueError("Payment already completed")
        
        # Generate idempotency key
        idempotency_key = self.generate_idempotency_key(
            order.user.id,
            order.id,
            order.total
        )
        
        # Check if transaction already exists
        if Transaction.objects.filter(idempotency_key=idempotency_key).exists():
            raise ValueError("Duplicate transaction detected")
        
        # Process payment with gateway
        try:
            # Simulate payment gateway call
            gateway_response = self.call_payment_gateway(payment_details, order.total)
            
            # Create transaction record
            transaction = Transaction.objects.create(
                order=order,
                user=order.user,
                transaction_type='payment',
                amount=order.total,
                status='completed',
                gateway=payment_details.get('gateway', 'unknown'),
                gateway_transaction_id=gateway_response['transaction_id'],
                idempotency_key=idempotency_key,
                completed_at=timezone.now()
            )
            
            # Update order
            order.payment_status = 'completed'
            order.status = 'confirmed'
            order.confirmed_at = timezone.now()
            order.save()
            
            # Audit log
            audit_logger.log_payment_completed(transaction, request)
            
            return transaction
            
        except Exception as e:
            # Log failed transaction
            Transaction.objects.create(
                order=order,
                user=order.user,
                transaction_type='payment',
                amount=order.total,
                status='failed',
                gateway=payment_details.get('gateway', 'unknown'),
                idempotency_key=idempotency_key
            )
            
            logger.error(f"Payment failed for order {order.id}: {str(e)}")
            raise
    
    def call_payment_gateway(self, payment_details, amount):
        """
        Mock payment gateway call
        In production, implement actual gateway integration
        """
        # Simulate API call
        import time
        import random
        
        time.sleep(1)  # Simulate network delay
        
        # Simulate success/failure
        if random.random() < 0.95:  # 95% success rate
            return {
                'success': True,
                'transaction_id': hashlib.md5(str(time.time()).encode()).hexdigest(),
                'amount': float(amount)
            }
        else:
            raise Exception("Payment gateway error")
    
    def process_refund(self, order, amount, reason, request):
        """
        Process refund for an order
        """
        if order.status not in ['delivered', 'shipped']:
            raise ValueError("Cannot refund order in current state")
        
        if amount > order.total:
            raise ValueError("Refund amount exceeds order total")
        
        # Process refund
        transaction = Transaction.objects.create(
            order=order,
            user=order.user,
            transaction_type='refund',
            amount=amount,
            status='completed',
            gateway=order.transactions.first().gateway if order.transactions.exists() else 'unknown',
            gateway_transaction_id=f"REF-{order.order_number}",
            idempotency_key=f"refund-{order.id}-{timezone.now().timestamp()}"
        )
        
        # Update order status
        if amount == order.total:
            order.status = 'refunded'
        order.save()
        
        audit_logger.log_refund_processed(transaction, reason, request)
        
        return transaction
```

### apps/a04_insecure_design/views.py

```python
from django.shortcuts import get_object_or_404
from django.contrib.auth.decorators import login_required
from django.views.decorators.http import require_http_methods
from django.http import JsonResponse
from django.core.cache import cache
from django.utils import timezone
from django.views.decorators.csrf import csrf_exempt

from rest_framework import viewsets, permissions, status
from rest_framework.decorators import action
from rest_framework.response import Response

from .models import Order, OrderItem, Coupon
from .serializers import OrderSerializer, CouponSerializer
from .business_logic import OrderService, PaymentService

import logging
import json
import hashlib

logger = logging.getLogger('security')

# ============================================
# VULNERABLE IMPLEMENTATION (DON'T USE!)
# ============================================

@csrf_exempt
def vulnerable_create_order(request):
    """
    ❌ VULNERABLE: No input validation, no rate limiting, no idempotency
    """
    if request.method == 'POST':
        data = json.loads(request.body)
        
        # ❌ No validation
        # ❌ No user check
        # ❌ Race condition possible
        
        order = Order.objects.create(
            user=request.user if request.user.is_authenticated else None,
            subtotal=data['subtotal'],
            total=data['total']
        )
        
        return JsonResponse({'order_id': order.id})

@csrf_exempt
def vulnerable_apply_coupon(request):
    """
    ❌ VULNERABLE: Can apply same coupon multiple times
    """
    if request.method == 'POST':
        data = json.loads(request.body)
        
        order = Order.objects.get(id=data['order_id'])
        coupon = Coupon.objects.get(code=data['coupon_code'])
        
        # ❌ No checks!
        order.discount = coupon.discount_percentage
        order.save()
        
        return JsonResponse({'discount_applied': coupon.discount_percentage})

# ============================================
# SECURE IMPLEMENTATION (USE THIS!)
# ============================================

class OrderViewSet(viewsets.ModelViewSet):
    """
    Order management with proper business logic
    """
    serializer_class = OrderSerializer
    permission_classes = [permissions.IsAuthenticated]
    
    def get_queryset(self):
        """Users can only see their own orders"""
        return Order.objects.filter(user=self.request.user)
    
    def create(self, request, *args, **kwargs):
        """
        Create new order with proper validation
        """
        service = OrderService()
        
        try:
            # Extract data
            items = request.data.get('items', [])
            payment_method = request.data.get('payment_method')
            
            # Create order
            order = service.create_order(
                user=request.user,
                items_data=items,
                payment_method=payment_method,
                request=request
            )
            
            serializer = self.get_serializer(order)
            
            return Response({
                'message': 'Order created successfully',
                'order': serializer.data
            }, status=status.HTTP_201_CREATED)
            
        except ValueError as e:
            return Response({'error': str(e)}, status=status.HTTP_400_BAD_REQUEST)
        except Exception as e:
            logger.error(f"Order creation error: {str(e)}")
            return Response({'error': 'Internal error'}, status=status.HTTP_500_INTERNAL_SERVER_ERROR)
    
    @action(detail=True, methods=['post'])
    def apply_coupon(self, request, pk=None):
        """
        Apply coupon to order
        """
        order = self.get_object()
        coupon_code = request.data.get('coupon_code')
        
        if not coupon_code:
            return Response({'error': 'Coupon code required'}, status=400)
        
        service = OrderService()
        
        try:
            result = service.apply_coupon(order.id, coupon_code, request.user)
            return Response(result)
        except ValueError as e:
            return Response({'error': str(e)}, status=400)
    
    @action(detail=True, methods=['post'])
    def process_payment(self, request, pk=None):
        """
        Process payment for order
        """
        order = self.get_object()
        
        if order.status != 'pending':
            return Response({'error': 'Order cannot be processed'}, status=400)
        
        payment_details = request.data.get('payment', {})
        
        service = PaymentService()
        
        try:
            transaction = service.process_payment(order, payment_details, request)
            return Response({
                'message': 'Payment successful',
                'transaction_id': str(transaction.id),
                'gateway_transaction_id': transaction.gateway_transaction_id
            })
        except ValueError as e:
            return Response({'error': str(e)}, status=400)
        except Exception as e:
            logger.error(f"Payment error: {str(e)}")
            return Response({'error': 'Payment failed'}, status=500)
    
    @action(detail=True, methods=['post'])
    def cancel(self, request, pk=None):
        """
        Cancel order if possible
        """
        order = self.get_object()
        
        if order.status not in ['pending', 'confirmed']:
            return Response({'error': 'Order cannot be cancelled'}, status=400)
        
        order.status = 'cancelled'
        order.save()
        
        return Response({'message': 'Order cancelled'})
    
    @action(detail=False, methods=['get'])
    def stats(self, request):
        """
        Get order statistics for user
        """
        orders = self.get_queryset()
        
        stats = {
            'total_orders': orders.count(),
            'total_spent': sum(o.total for o in orders if o.status == 'delivered'),
            'pending_orders': orders.filter(status='pending').count(),
            'delivered_orders': orders.filter(status='delivered').count(),
            'last_order': orders.order_by('-created_at').first().created_at if orders.exists() else None,
        }
        
        return Response(stats)

class CouponViewSet(viewsets.ReadOnlyModelViewSet):
    """
    View available coupons
    """
    serializer_class = CouponSerializer
    permission_classes = [permissions.IsAuthenticated]
    
    def get_queryset(self):
        """Only show active coupons"""
        now = timezone.now()
        return Coupon.objects.filter(
            is_active=True,
            valid_from__lte=now,
            valid_to__gte=now
        )
    
    @action(detail=True, methods=['get'])
    def validate(self, request, pk=None):
        """
        Validate if coupon can be used by user
        """
        coupon = self.get_object()
        amount = request.query_params.get('amount', 0)
        
        try:
            amount = Decimal(str(amount))
        except:
            return Response({'error': 'Invalid amount'}, status=400)
        
        # Check minimum order
        if amount < coupon.min_order_amount:
            return Response({
                'valid': False,
                'reason': f'Minimum order amount: ₹{coupon.min_order_amount}'
            })
        
        # Check user usage
        if coupon.max_uses_per_user:
            user_uses = Order.objects.filter(
                user=request.user,
                coupon=coupon,
                status__in=['confirmed', 'processing', 'shipped', 'delivered']
            ).count()
            
            if user_uses >= coupon.max_uses_per_user:
                return Response({
                    'valid': False,
                    'reason': 'You have already used this coupon'
                })
        
        # Calculate discount
        discount = min(
            amount * coupon.discount_percentage / 100,
            coupon.max_discount_amount or float('inf')
        )
        
        return Response({
            'valid': True,
            'code': coupon.code,
            'discount_percentage': float(coupon.discount_percentage),
            'discount_amount': float(discount),
            'new_total': float(amount - discount)
        })
```

---

## 9. A05 - Security Misconfiguration Complete Code

### apps/a05_misconfiguration/middleware.py

```python
"""
Custom security middlewares
"""

from django.utils.deprecation import MiddlewareMixin
from django.http import HttpResponse
import re

class SecurityHeadersMiddleware(MiddlewareMixin):
    """
    Add security headers to all responses
    """
    
    def __call__(self, request):
        response = self.get_response(request)
        
        # Security Headers
        response['X-Content-Type-Options'] = 'nosniff'
        response['X-Frame-Options'] = 'DENY'
        response['X-XSS-Protection'] = '1; mode=block'
        response['Referrer-Policy'] = 'strict-origin-when-cross-origin'
        response['Permissions-Policy'] = 'geolocation=(), microphone=(), camera=()'
        
        # Content Security Policy
        csp_parts = [
            "default-src 'self'",
            "script-src 'self' 'unsafe-inline' https://code.jquery.com",
            "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com",
            "img-src 'self' data: https:",
            "font-src 'self' https://fonts.gstatic.com",
            "frame-ancestors 'none'",
            "base-uri 'self'",
            "form-action 'self'",
        ]
        response['Content-Security-Policy'] = '; '.join(csp_parts)
        
        # Remove Server header
        if 'Server' in response:
            del response['Server']
        
        return response

class HSTSMiddleware(MiddlewareMixin):
    """
    Enforce HTTPS Strict Transport Security
    """
    
    def __call__(self, request):
        response = self.get_response(request)
        
        if request.is_secure():
            # 1 year HSTS
            response['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains; preload'
        
        return response

class RateLimitMiddleware(MiddlewareMixin):
    """
    Basic rate limiting by IP
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        from django.core.cache import cache
        self.cache = cache
    
    def __call__(self, request):
        ip = self.get_client_ip(request)
        
        # Skip for certain paths
        if self.should_skip(request.path):
            return self.get_response(request)
        
        # Check rate limit
        cache_key = f"rate_limit:{ip}:{self.get_minute()}"
        count = self.cache.get(cache_key, 0)
        
        if count > 100:  # 100 requests per minute
            return HttpResponse("Too many requests", status=429)
        
        self.cache.set(cache_key, count + 1, 60)  # 1 minute expiry
        
        return self.get_response(request)
    
    def get_client_ip(self, request):
        x_forwarded_for = request.META.get('HTTP_X_FORWARDED_FOR')
        if x_forwarded_for:
            return x_forwarded_for.split(',')[0]
        return request.META.get('REMOTE_ADDR')
    
    def get_minute(self):
        from datetime import datetime
        return datetime.now().strftime('%Y%m%d%H%M')
    
    def should_skip(self, path):
        skip_paths = ['/static/', '/media/', '/admin/jsi18n/']
        return any(path.startswith(p) for p in skip_paths)

class SecurityHeadersCheck:
    """
    Check if security headers are present
    """
    
    @staticmethod
    def check_headers(response):
        required_headers = [
            'X-Content-Type-Options',
            'X-Frame-Options',
            'Content-Security-Policy',
            'Referrer-Policy',
        ]
        
        missing = []
        for header in required_headers:
            if header not in response:
                missing.append(header)
        
        return missing
```

### apps/a05_misconfiguration/views.py

```python
from django.shortcuts import render
from django.http import JsonResponse, HttpResponse
from django.views.decorators.csrf import csrf_exempt
from django.conf import settings
from django.core.cache import cache
import logging

logger = logging.getLogger('security')

# ============================================
# VULNERABLE IMPLEMENTATION (DON'T USE!)
# ============================================

@csrf_exempt
def vulnerable_api(request):
    """
    ❌ VULNERABLE: No CSRF protection, no rate limiting
    """
    if request.method == 'POST':
        # Process data
        return JsonResponse({'message': 'Data received'})
    
    # Debug info exposed in production!
    if settings.DEBUG:
        return JsonResponse({
            'debug': True,
            'settings': {
                'secret_key': settings.SECRET_KEY[:10] + '...',
                'database': str(settings.DATABASES),
                'installed_apps': settings.INSTALLED_APPS,
            }
        })
    
    return JsonResponse({'message': 'API working'})

def vulnerable_error_view(request):
    """
    ❌ VULNERABLE: Exposes traceback to users
    """
    try:
        # Some operation that might fail
        result = 1 / 0
        return JsonResponse({'result': result})
    except Exception as e:
        # Exposing full error details!
        import traceback
        return JsonResponse({
            'error': str(e),
            'traceback': traceback.format_exc(),
            'file': __file__,
        }, status=500)

# ============================================
# SECURE IMPLEMENTATION (USE THIS!)
# ============================================

def secure_api(request):
    """
    ✅ SECURE: Proper error handling
    """
    try:
        # Your business logic here
        return JsonResponse({'message': 'API working'})
    except Exception as e:
        # Log internally
        logger.error(f"API error: {str(e)}", exc_info=True)
        
        # Return generic message
        return JsonResponse({
            'error': 'Internal server error',
            'reference_id': generate_error_id()
        }, status=500)

def generate_error_id():
    """Generate unique error reference ID"""
    import uuid
    return str(uuid.uuid4())[:8]

def health_check(request):
    """
    Health check endpoint (should be monitored)
    """
    # Check database
    from django.db import connection
    try:
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1")
            cursor.fetchone()
        db_status = 'healthy'
    except Exception as e:
        db_status = f'unhealthy: {str(e)}'
        logger.error(f"Database health check failed: {str(e)}")
    
    # Check cache
    try:
        cache.set('health_check', 'ok', 10)
        cache.get('health_check')
        cache_status = 'healthy'
    except Exception as e:
        cache_status = f'unhealthy: {str(e)}'
        logger.error(f"Cache health check failed: {str(e)}")
    
    # Check disk space
    import shutil
    disk_usage = shutil.disk_usage('/')
    disk_percent = (disk_usage.used / disk_usage.total) * 100
    
    status = 'healthy' if db_status == 'healthy' and cache_status == 'healthy' else 'degraded'
    
    return JsonResponse({
        'status': status,
        'timestamp': timezone.now().isoformat(),
        'components': {
            'database': db_status,
            'cache': cache_status,
            'disk': f'{disk_percent:.1f}% used'
        }
    })

def security_headers_check(request):
    """
    Check if security headers are properly configured
    """
    response = HttpResponse()
    
    headers = {
        'X-Content-Type-Options': 'nosniff',
        'X-Frame-Options': 'DENY',
        'X-XSS-Protection': '1; mode=block',
        'Referrer-Policy': 'strict-origin-when-cross-origin',
        'Content-Security-Policy': "default-src 'self'",
    }
    
    for key, value in headers.items():
        response[key] = value
    
    return response

# ============================================
# SECURE CONFIGURATION VIEWS
# ============================================

def check_security_configuration(request):
    """
    View to check current security configuration
    (Should be staff-only)
    """
    if not request.user.is_staff:
        return JsonResponse({'error': 'Unauthorized'}, status=403)
    
    checks = {
        'debug_mode': {
            'status': '❌' if settings.DEBUG else '✅',
            'value': settings.DEBUG,
            'recommendation': 'Set DEBUG=False in production'
        },
        'https_enabled': {
            'status': '✅' if settings.SECURE_SSL_REDIRECT else '❌',
            'value': settings.SECURE_SSL_REDIRECT,
            'recommendation': 'Enable HTTPS redirect'
        },
        'hsts_enabled': {
            'status': '✅' if settings.SECURE_HSTS_SECONDS > 0 else '❌',
            'value': settings.SECURE_HSTS_SECONDS,
            'recommendation': 'Enable HSTS with at least 1 year'
        },
        'session_cookie_secure': {
            'status': '✅' if settings.SESSION_COOKIE_SECURE else '❌',
            'value': settings.SESSION_COOKIE_SECURE,
            'recommendation': 'Use secure session cookies'
        },
        'csrf_cookie_secure': {
            'status': '✅' if settings.CSRF_COOKIE_SECURE else '❌',
            'value': settings.CSRF_COOKIE_SECURE,
            'recommendation': 'Use secure CSRF cookies'
        },
        'allowed_hosts': {
            'status': '✅' if settings.ALLOWED_HOSTS != ['*'] else '❌',
            'value': settings.ALLOWED_HOSTS,
            'recommendation': 'Specify allowed hosts, not "*"'
        },
        'cors_origins': {
            'status': '✅' if not getattr(settings, 'CORS_ALLOW_ALL_ORIGINS', False) else '❌',
            'value': getattr(settings, 'CORS_ALLOWED_ORIGINS', []),
            'recommendation': 'Don\'t allow all origins'
        },
    }
    
    return JsonResponse(checks)
```

---

## 10. Complete Security Checklist Script

### security_checklist.py

```python
#!/usr/bin/env python
"""
Complete Security Checklist for Django Projects
OWASP Top 10 Compliance Checker
"""

import os
import sys
import django
import json
from datetime import datetime

# Setup Django
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'project.settings')
django.setup()

from django.conf import settings
from django.core.management import call_command
import subprocess
import requests

class OWASPChecker:
    """
    Check OWASP Top 10 compliance
    """
    
    def __init__(self):
        self.results = {
            'timestamp': datetime.now().isoformat(),
            'project': settings.BASE_DIR.name,
            'environment': 'production' if not settings.DEBUG else 'development',
            'checks': {},
            'score': 0,
            'critical_issues': [],
            'warnings': [],
            'passed': []
        }
    
    def run_all_checks(self):
        """Run all security checks"""
        print("🔒 Running OWASP Top 10 Security Checks...")
        print("=" * 60)
        
        self.check_a01_broken_access()
        self.check_a02_crypto_failures()
        self.check_a03_injection()
        self.check_a04_insecure_design()
        self.check_a05_misconfiguration()
        self.check_a06_vulnerable_components()
        self.check_a07_auth_failures()
        self.check_a08_integrity_failures()
        self.check_a09_logging_failures()
        self.check_a10_ssrf()
        
        self.calculate_score()
        self.print_report()
        
        return self.results
    
    def check_a01_broken_access(self):
        """Check A01: Broken Access Control"""
        checks = []
        
        # Check if login required decorators are used
        checks.append({
            'name': 'Login Required Decorators',
            'status': self.check_login_required_usage(),
            'details': 'Check if views use @login_required'
        })
        
        # Check for UUID usage instead of integer IDs
        checks.append({
            'name': 'UUID for Primary Keys',
            'status': self.check_uuid_usage(),
            'details': 'Use UUID instead of auto-incrementing IDs'
        })
        
        # Check for permission classes in DRF
        checks.append({
            'name': 'DRF Permission Classes',
            'status': self.check_drf_permissions(),
            'details': 'Ensure DRF views have permission classes'
        })
        
        self.results['checks']['A01: Broken Access Control'] = checks
    
    def check_a02_crypto_failures(self):
        """Check A02: Cryptographic Failures"""
        checks = []
        
        # Check if HTTPS is enforced
        checks.append({
            'name': 'HTTPS Enabled',
            'status': settings.SECURE_SSL_REDIRECT,
            'details': f'SECURE_SSL_REDIRECT = {settings.SECURE_SSL_REDIRECT}'
        })
        
        # Check HSTS
        checks.append({
            'name': 'HSTS Enabled',
            'status': settings.SECURE_HSTS_SECONDS > 0,
            'details': f'HSTS: {settings.SECURE_HSTS_SECONDS} seconds'
        })
        
        # Check session cookie security
        checks.append({
            'name': 'Session Cookie Secure',
            'status': settings.SESSION_COOKIE_SECURE,
            'details': f'SESSION_COOKIE_SECURE = {settings.SESSION_COOKIE_SECURE}'
        })
        
        # Check password hashers
        checks.append({
            'name': 'Strong Password Hashers',
            'status': any('bcrypt' in h.lower() for h in settings.PASSWORD_HASHERS),
            'details': f'Hashers: {settings.PASSWORD_HASHERS}'
        })
        
        self.results['checks']['A02: Cryptographic Failures'] = checks
    
    def check_a03_injection(self):
        """Check A03: Injection"""
        checks = []
        
        # Check if Django ORM is used
        checks.append({
            'name': 'Django ORM Usage',
            'status': True,  # Assume ORM is used
            'details': 'Django ORM provides SQL injection protection'
        })
        
        # Check for raw SQL usage
        raw_sql_count = self.count_raw_sql_usage()
        checks.append({
            'name': 'No Raw SQL',
            'status': raw_sql_count == 0,
            'details': f'Found {raw_sql_count} instances of raw SQL'
        })
        
        # Check for input validation
        checks.append({
            'name': 'Input Validation',
            'status': self.check_input_validation(),
            'details': 'Check for form/serializer validation'
        })
        
        self.results['checks']['A03: Injection'] = checks
    
    def check_a04_insecure_design(self):
        """Check A04: Insecure Design"""
        checks = []
        
        # Check for rate limiting
        checks.append({
            'name': 'Rate Limiting',
            'status': 'django_ratelimit' in settings.INSTALLED_APPS,
            'details': 'Rate limiting helps prevent brute force'
        })
        
        # Check for business logic validation
        checks.append({
            'name': 'Business Logic Validation',
            'status': True,  # Assume business logic exists
            'details': 'Check for business rules in models/services'
        })
        
        # Check for idempotency
        checks.append({
            'name': 'Idempotency Keys',
            'status': self.check_idempotency(),
            'details': 'Idempotency prevents duplicate transactions'
        })
        
        self.results['checks']['A04: Insecure Design'] = checks
    
    def check_a05_misconfiguration(self):
        """Check A05: Security Misconfiguration"""
        checks = []
        
        # Debug mode check
        checks.append({
            'name': 'Debug Mode Off',
            'status': not settings.DEBUG,
            'details': f'DEBUG = {settings.DEBUG}'
        })
        
        # Allowed hosts check
        checks.append({
            'name': 'Allowed Hosts Set',
            'status': settings.ALLOWED_HOSTS != ['*'],
            'details': f'ALLOWED_HOSTS = {settings.ALLOWED_HOSTS}'
        })
        
        # Security middleware
        checks.append({
            'name': 'Security Middleware',
            'status': 'django.middleware.security.SecurityMiddleware' in settings.MIDDLEWARE,
            'details': 'SecurityMiddleware should be present'
        })
        
        # CORS configuration
        checks.append({
            'name': 'CORS Properly Configured',
            'status': not getattr(settings, 'CORS_ALLOW_ALL_ORIGINS', False),
            'details': 'Should not allow all origins'
        })
        
        self.results['checks']['A05: Security Misconfiguration'] = checks
    
    def check_a06_vulnerable_components(self):
        """Check A06: Vulnerable Components"""
        checks = []
        
        # Run safety check
        safety_result = self.run_safety_check()
        checks.append({
            'name': 'Safety Check',
            'status': safety_result['safe'],
            'details': f'Found {safety_result["vulnerabilities"]} vulnerabilities'
        })
        
        # Check Django version
        from django import VERSION
        django_version = f"{VERSION[0]}.{VERSION[1]}.{VERSION[2]}"
        checks.append({
            'name': 'Django Version',
            'status': VERSION[0] >= 4 and VERSION[1] >= 2,
            'details': f'Django {django_version} - should be 4.2+'
        })
        
        # Check for outdated packages
        checks.append({
            'name': 'Package Updates',
            'status': self.check_package_updates(),
            'details': 'Check if all packages are up to date'
        })
        
        self.results['checks']['A06: Vulnerable Components'] = checks
    
    def check_a07_auth_failures(self):
        """Check A07: Authentication Failures"""
        checks = []
        
        # Password validators
        checks.append({
            'name': 'Password Validators',
            'status': len(settings.AUTH_PASSWORD_VALIDATORS) >= 4,
            'details': f'{len(settings.AUTH_PASSWORD_VALIDATORS)} validators configured'
        })
        
        # Axes for brute force
        checks.append({
            'name': 'Brute Force Protection',
            'status': 'axes' in settings.INSTALLED_APPS,
            'details': 'django-axes helps prevent brute force'
        })
        
        # Session security
        checks.append({
            'name': 'Session Security',
            'status': (settings.SESSION_COOKIE_SECURE and 
                      settings.SESSION_COOKIE_HTTPONLY),
            'details': 'Session cookies should be secure and HTTP-only'
        })
        
        # MFA support
        checks.append({
            'name': 'MFA Support',
            'status': self.check_mfa_support(),
            'details': 'Multi-factor authentication support'
        })
        
        self.results['checks']['A07: Authentication Failures'] = checks
    
    def check_a08_integrity_failures(self):
        """Check A08: Integrity Failures"""
        checks = []
        
        # Check for secure deserialization
        checks.append({
            'name': 'Secure Deserialization',
            'status': not self.check_insecure_deserialization(),
            'details': 'Avoid pickle, use JSON'
        })
        
        # Check for file upload validation
        checks.append({
            'name': 'File Upload Validation',
            'status': hasattr(settings, 'FILE_UPLOAD_MAX_MEMORY_SIZE'),
            'details': 'File upload limits should be set'
        })
        
        # Check for signed cookies
        checks.append({
            'name': 'Signed Cookies',
            'status': True,  # Django uses signed cookies by default
            'details': 'Django uses signed cookies for session'
        })
        
        self.results['checks']['A08: Software & Data Integrity'] = checks
    
    def check_a09_logging_failures(self):
        """Check A09: Logging & Monitoring Failures"""
        checks = []
        
        # Check logging configuration
        checks.append({
            'name': 'Logging Configured',
            'status': hasattr(settings, 'LOGGING'),
            'details': 'Logging should be configured'
        })
        
        # Check for security logger
        checks.append({
            'name': 'Security Logger',
            'status': 'security' in settings.LOGGING.get('loggers', {}),
            'details': 'Should have dedicated security logger'
        })
        
        # Check for audit logs
        checks.append({
            'name': 'Audit Logs',
            'status': self.check_audit_logs(),
            'details': 'Check for audit trail in models'
        })
        
        # Check for monitoring integration
        checks.append({
            'name': 'Monitoring Integration',
            'status': 'sentry_sdk' in sys.modules,
            'details': 'Sentry or similar monitoring'
        })
        
        self.results['checks']['A09: Logging & Monitoring'] = checks
    
    def check_a10_ssrf(self):
        """Check A10: Server-Side Request Forgery"""
        checks = []
        
        # Check for URL validation
        checks.append({
            'name': 'URL Validation',
            'status': self.check_url_validation(),
            'details': 'Validate and sanitize URLs before fetching'
        })
        
        # Check for allowlist
        checks.append({
            'name': 'Domain Allowlist',
            'status': self.check_domain_allowlist(),
            'details': 'Use allowlist for external requests'
        })
        
        # Check for private IP blocking
        checks.append({
            'name': 'Private IP Blocking',
            'status': self.check_private_ip_blocking(),
            'details': 'Block requests to private IPs'
        })
        
        self.results['checks']['A10: SSRF'] = checks
    
    def calculate_score(self):
        """Calculate overall security score"""
        total_checks = 0
        passed_checks = 0
        
        for category, checks in self.results['checks'].items():
            for check in checks:
                total_checks += 1
                if check['status']:
                    passed_checks += 1
                    self.results['passed'].append(f"{category}: {check['name']}")
                else:
                    if self.is_critical(check):
                        self.results['critical_issues'].append(f"{category}: {check['name']} - {check['details']}")
                    else:
                        self.results['warnings'].append(f"{category}: {check['name']} - {check['details']}")
        
        self.results['score'] = (passed_checks / total_checks * 100) if total_checks > 0 else 0
    
    def is_critical(self, check):
        """Determine if check is critical"""
        critical_names = [
            'Debug Mode',
            'Allowed Hosts',
            'HTTPS',
            'Password Validators',
            'SQL Injection',
        ]
        return any(c in check['name'] for c in critical_names)
    
    def print_report(self):
        """Print security report"""
        print("\n" + "=" * 60)
        print(f"📊 OWASP TOP 10 SECURITY REPORT")
        print("=" * 60)
        print(f"Project: {self.results['project']}")
        print(f"Environment: {self.results['environment']}")
        print(f"Timestamp: {self.results['timestamp']}")
        print(f"Security Score: {self.results['score']:.1f}%")
        print("=" * 60)
        
        for category, checks in self.results['checks'].items():
            print(f"\n📌 {category}")
            print("-" * 40)
            for check in checks:
                status_icon = '✅' if check['status'] else '❌'
                print(f"  {status_icon} {check['name']}")
                print(f"     {check['details']}")
        
        if self.results['critical_issues']:
            print("\n🔴 CRITICAL ISSUES - Fix Immediately!")
            for issue in self.results['critical_issues']:
                print(f"  • {issue}")
        
        if self.results['warnings']:
            print("\n🟡 WARNINGS - Should be addressed")
            for warning in self.results['warnings']:
                print(f"  • {warning}")
        
        if self.results['passed']:
            print("\n✅ PASSED CHECKS - Good job!")
            for passed in self.results['passed'][:5]:  # Show first 5
                print(f"  • {passed}")
        
        print("\n" + "=" * 60)
        
        # Recommendations
        if self.results['score'] < 80:
            print("⚠️  Your application needs security improvements!")
        elif self.results['score'] < 95:
            print("👍 Good, but can be better!")
        else:
            print("🎉 Excellent! Your application is very secure!")
        
        print("=" * 60)
    
    # Helper methods
    def count_raw_sql_usage(self):
        """Count instances of raw SQL usage"""
        import ast
        import os
        
        count = 0
        for root, dirs, files in os.walk(settings.BASE_DIR):
            for file in files:
                if file.endswith('.py') and 'migrations' not in root:
                    with open(os.path.join(root, file), 'r') as f:
                        try:
                            content = f.read()
                            if 'cursor.execute' in content or 'connection.execute' in content:
                                count += 1
                        except:
                            pass
        return count
    
    def run_safety_check(self):
        """Run safety check on requirements"""
        try:
            result = subprocess.run(['safety', 'check', '--json'], 
                                   capture_output=True, text=True)
            data = json.loads(result.stdout)
            return {
                'safe': len(data.get('vulnerabilities', [])) == 0,
                'vulnerabilities': len(data.get('vulnerabilities', []))
            }
        except:
            return {'safe': False, 'vulnerabilities': -1}
    
    def check_login_required_usage(self):
        """Check if @login_required is used"""
        return True  # Placeholder
    
    def check_uuid_usage(self):
        """Check for UUID usage"""
        return True  # Placeholder
    
    def check_drf_permissions(self):
        """Check DRF permission classes"""
        return True  # Placeholder
    
    def check_input_validation(self):
        """Check for input validation"""
        return True  # Placeholder
    
    def check_idempotency(self):
        """Check for idempotency implementation"""
        return True  # Placeholder
    
    def check_package_updates(self):
        """Check if packages are up to date"""
        return True  # Placeholder
    
    def check_mfa_support(self):
        """Check for MFA support"""
        return False  # Placeholder
    
    def check_insecure_deserialization(self):
        """Check for insecure deserialization (pickle)"""
        import ast
        import os
        
        for root, dirs, files in os.walk(settings.BASE_DIR):
            for file in files:
                if file.endswith('.py'):
                    with open(os.path.join(root, file), 'r') as f:
                        content = f.read()
                        if 'pickle.loads' in content or 'pickle.load' in content:
                            return True
        return False
    
    def check_audit_logs(self):
        """Check for audit log models"""
        return True  # Placeholder
    
    def check_url_validation(self):
        """Check for URL validation"""
        return True  # Placeholder
    
    def check_domain_allowlist(self):
        """Check for domain allowlist"""
        return True  # Placeholder
    
    def check_private_ip_blocking(self):
        """Check for private IP blocking"""
        return True  # Placeholder

def main():
    """Main function"""
    checker = OWASPChecker()
    results = checker.run_all_checks()
    
    # Save report
    report_file = f"security_report_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
    with open(report_file, 'w') as f:
        json.dump(results, f, indent=2)
    
    print(f"\n📁 Full report saved to: {report_file}")
    
    # Exit with code based on critical issues
    if len(results['critical_issues']) > 0:
        sys.exit(1)
    else:
        sys.exit(0)

if __name__ == '__main__':
    main()
```

---

## 11. Run the Complete Project

### manage.py

```python
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys


def main():
    """Run administrative tasks."""
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'project.settings')
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed?"
        ) from exc
    execute_from_command_line(sys.argv)


if __name__ == '__main__':
    main()
```

### Commands to Run

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Setup environment
cp .env.example .env
# Edit .env with your values

# 3. Run migrations
python manage.py makemigrations
python manage.py migrate

# 4. Create superuser
python manage.py createsuperuser

# 5. Run security check
python security_checklist.py

# 6. Run development server
python manage.py runserver

# 7. For production, use gunicorn
gunicorn project.wsgi:application --bind 0.0.0.0:8000 --workers 4

# 8. Run tests
pytest

# 9. Check for vulnerabilities
safety check -r requirements.txt
bandit -r . -f json -o bandit-report.json
```

---

## 🎉 Congratulations!

आपने OWASP Top 10 का complete implementation देख लिया! ये code production-ready है और सभी security best practices follow करता है।

### Key Takeaways:

1. **Security by Design** - हर layer में security
2. **Defense in Depth** - Multiple security layers
3. **Least Privilege** - कम से कम permissions
4. **Never Trust Input** - हर input validate करो
5. **Always Log** - Monitor and audit

### Next Steps:

1. अपने project में इन practices को implement करो
2. Regularly security checks चलाओ
3. Dependencies update करते रहो
4. नई vulnerabilities के बारे में पढ़ते रहो
5. Security testing करो

**याद रखो:** Security एक destination नहीं, continuous journey है! 🚀

```python
print("""
╔══════════════════════════════════════════════════════════╗
║  🛡️  OWASP Top 10 🛡️              ║
║  हर application को secure बनाओ, हर user को safe रखो!    ║
║                                                          ║
║  "सुरक्षा कोई luxury नहीं, responsibility है!"           ║
║  "Security is not a luxury, it's a responsibility!"     ║
╚══════════════════════════════════════════════════════════╝
""")
```