# 📚 TYDZIEŃ 11: KOMPLETNY PRZEWODNIK - AUTENTYKACJA I AUTORYZACJA

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 11.1 | Hashing haseł (bcrypt) | 50 min | Teoria + Praktyka |
| 3-4 | 11.2 | JWT Authentication | 55 min | Praktyka |
| 5-6 | 11.3 | Role-based Access Control | 50 min | Praktyka |
| 7 | 11.4 | Sesja praktyczna (Auth System) | 80 min | Projekt |
| **RAZEM** | | | **~4 godziny** | |

---

## 📖 LEKCJA 11.1: Hashing haseł i bcrypt

**Dokumenty:** [Week11-Day1-2-Lesson11.1.md](Week11-Day1-2-Lesson11.1.md)

### Co będziesz robić:
1. Zrozumieć bezpieczeństwo haseł
2. Instalować i używać bcrypt
3. Hashować hasła w pre-save hooks
4. Porównywać hasła
5. Implementować rejestrację

### Główne koncepty:
- Plain text vs hashed passwords
- Hashing vs encryption
- Salt i rounds w bcrypt
- Pre-save hooks
- Password comparison
- Best practices

### Projekty/Ćwiczenia:
- User model z bcrypt
- Rejestracja endpoint
- Login endpoint (bez JWT)
- Password validation
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 🔐 LEKCJA 11.2: JWT Authentication

**Dokumenty:** [Week11-Day3-4-Lesson11.2.md](Week11-Day3-4-Lesson11.2.md)

### Co będziesz robić:
1. Rozumieć JWT strukturę
2. Tworzyć access tokens
3. Tworzyć refresh tokens
4. Weryfikować tokeny
5. Implementować protected routes

### Główne koncepty:
- JWT struktura (header, payload, signature)
- Token types (access, refresh)
- Token expiry
- Token verification
- Bearer tokens
- Token refresh flow
- Protected routes middleware

### Projekty/Ćwiczenia:
- JWT utils do tworzenia tokenów
- Auth middleware
- Protected endpoints
- Refresh token endpoint
- Token expiry handling
- 3 ćwiczenia

### Czas: **55 minut** (10 teoria + 45 praktyka)

---

## 👥 LEKCJA 11.3: Role-based Access Control

**Dokumenty:** [Week11-Day5-6-Lesson11.3.md](Week11-Day5-6-Lesson11.3.md)

### Co będziesz robić:
1. Implementować role system
2. Tworzyć permission mapping
3. Tworzyć authorization middleware
4. Implementować hierarchie ról
5. Dodawać audit logging

### Główne koncepty:
- RBAC (Role-Based Access Control)
- Roles vs Permissions
- Role hierarchy
- Authorization middleware
- Permission validation
- Audit logging
- Dynamic permissions

### Projekty/Ćwiczenia:
- Permission constants
- Role model extension
- authorize() middleware
- requirePermission() middleware
- Admin routes
- Audit log model
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 🔑 LEKCJA 11.4: Sesja praktyczna

**Dokumenty:** [Week11-Day7-Lesson11.4.md](Week11-Day7-Lesson11.4.md)

### Co będziesz robić:
1. Budować kompletny auth system
2. Integrować JWT + RBAC
3. Implementować refresh tokens
4. Bezpiecznie deployować
5. Testować pełny flow

### Struktura projektu:
```
auth-api/
├── models/
│   ├── User.js (z bcrypt, refreshTokens)
│   ├── Post.js
│   └── AuditLog.js
├── controllers/
│   ├── authController.js
│   └── postController.js
├── middleware/
│   ├── auth.js (protect)
│   ├── authorize.js (RBAC)
│   └── auditLog.js
├── config/
│   └── permissions.js
├── routes/
│   ├── auth.js
│   └── posts.js
├── app.js
└── server.js
```

### Funkcjonalność:
- Register/Login/Logout
- JWT tokens (access + refresh)
- Token refresh flow
- Protected routes
- Role-based endpoints (user, moderator, admin)
- Audit logging
- Full error handling

### Czas: **80 minut** (65 kodowanie + 15 testing)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|------|
| 11.1 | [Week11-Day1-2-Lesson11.1.md](Week11-Day1-2-Lesson11.1.md) |
| 11.2 | [Week11-Day3-4-Lesson11.2.md](Week11-Day3-4-Lesson11.2.md) |
| 11.3 | [Week11-Day5-6-Lesson11.3.md](Week11-Day5-6-Lesson11.3.md) |
| 11.4 | [Week11-Day7-Lesson11.4.md](Week11-Day7-Lesson11.4.md) |

---

## ✅ CHECKLIST TYGODNIA 11

### Lekcja 11.1 (Bcrypt):
- [ ] Zrozumiałem hashing vs encryption
- [ ] Zainstalowałem bcrypt
- [ ] Stworzył pre-save hook
- [ ] Implementowałem rejestrację
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 11.2 (JWT):
- [ ] Zrozumiałem JWT strukturę
- [ ] Tworzę access tokens
- [ ] Tworzę refresh tokens
- [ ] Weryfikuję tokeny
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 11.3 (RBAC):
- [ ] Implementowałem role system
- [ ] Stworzył permission mapping
- [ ] Tworzę authorization middleware
- [ ] Testowałem RBAC
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 11.4 (Projekt):
- [ ] Stworzył pełny auth system
- [ ] Łączę JWT + RBAC
- [ ] Implementuję refresh flow
- [ ] Testowałem w Postmanie
- [ ] System działa!

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 11 powinieneś umieć:

✅ **Hashing:**
- Bezpieczne przechowywanie haseł
- bcrypt library
- Pre-save hooks
- Password comparison

✅ **JWT:**
- Tworzenie tokenów
- Token verification
- Token expiry
- Refresh token flow
- Protected routes

✅ **RBAC:**
- Role definition
- Permission mapping
- Authorization middleware
- Role hierarchy
- Audit logging

✅ **Security:**
- Best practices
- Production-ready auth
- Error handling
- Safe API deployment

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "Zapomnienie select('+password')"

```javascript
// ❌ BŁĄD
const user = await User.findOne({ email });

// ✅ DOBRZE
const user = await User.findOne({ email }).select('+password');
```

### "Brak refresh token w DB"

```javascript
// ❌ BŁĄD - token tylko w response
res.json({ refreshToken });

// ✅ DOBRZE - zapisz w DB
user.refreshToken = refreshToken;
await user.save();
```

### "Brakuje 'Bearer' w headera"

```javascript
// ❌ BŁĄD
const token = authHeader.split(' ')[0];

// ✅ DOBRZE
const token = authHeader.split(' ')[1];
```

### "Token secret w kodzie"

```javascript
// ❌ BŁĄD
jwt.sign({ userId }, 'secret-key');

// ✅ DOBRZE
jwt.sign({ userId }, process.env.JWT_SECRET);
```

### "Brakuje role w JWT"

```javascript
// ❌ BŁĄD - role tylko w DB
jwt.sign({ userId, email }, secret);

// ✅ DOBRZE - role w tokenie
jwt.sign({ userId, email, role: user.role }, secret);
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- npmjs.com/package/bcrypt - bcrypt
- npmjs.com/package/jsonwebtoken - JWT
- jwt.io - JWT debugger & info

### Tutoriale:
- [YouTube] JWT vs Session Auth
- [Docs] bcrypt Best Practices
- [Article] OWASP Auth Guidelines
- [Guide] Secure API Design

### Praktyka:
- Stwórz 2+ auth systems
- Implementuj różne role
- Eksperymentuj z tokenami
- Benchmark security

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 11:

**Tydzień 12 czeka!**
- Lekcja 12.1: Testing (Unit + Integration)
- Lekcja 12.2: Environment variables
- Lekcja 12.3: Error handling advanced
- Lekcja 12.4: Sesja praktyczna

### Przygotowanie:
1. Review JWT concepts
2. Zainstaluj testing libraries
3. Przygotuj test cases

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Zawsze hashuj hasła** - nigdy plain text
2. **Używaj strong secrets** - min 32 znaki
3. **Rotate secrets regularnie** - w production
4. **Implement HTTPS** - zawsze w production
5. **Use refresh tokens** - access tokens short-lived
6. **Validate all inputs** - CSRF, XSS protection
7. **Log security events** - audit trail
8. **Monitor for attacks** - brute force detection

---

## 🎉 PODSUMOWANIE

**Tydzień 11 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 12+ ćwiczeń
- ✅ Secure Auth System
- ✅ ~4 godziny nauki
- ✅ AUTENTYKACJA OPANOWANA!

Czego się nauczyłeś:
- ✅ Bcrypt hashing
- ✅ JWT tokens
- ✅ Role-based access
- ✅ Refresh tokens
- ✅ Production security

**Jesteś gotowy na Tydzień 12 (Testing)!**

---

**Data:** Tydzień 11 z 20 (55%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 12.1 - Unit Testing

🚀 **Powodzenia na Tygodniu 12!** 🚀

---

## 📊 SECURITY CHECKLIST

| Element | Wdrożony? |
|---------|-----------|
| Bcrypt hashing | ✅ |
| JWT tokens | ✅ |
| Refresh flow | ✅ |
| HTTPS ready | ✅ |
| CORS configured | ⚠️ |
| Rate limiting | ⚠️ |
| Input validation | ⚠️ |
| Error handling | ✅ |
| Audit logging | ✅ |
| RBAC | ✅ |

---

## 🛠️ NARZĘDZIA Z TYGODNIA 11

| Narzędzie | Zastosowanie |
|-----------|--------------|
| bcrypt | Password hashing |
| jsonwebtoken | JWT creation/verify |
| dotenv | Environment vars |
| Postman | API testing |
| jwt.io | Token debugging |

---

## 🔗 PROGRESJA NAUKI

```
Tydzień 1: Fundamenty ✅
Tydzień 2: Moduły ✅
Tydzień 3: Promises ✅
Tydzień 4: Async/Await ✅
Tydzień 5: NPM Basics ✅
Tydzień 6: NPM Advanced ✅
Tydzień 7: Express Basics ✅
Tydzień 8: Express Advanced ✅
Tydzień 9: MongoDB & Mongoose ✅
Tydzień 10: Advanced Mongoose ✅
Tydzień 11: Autentykacja ✅
    ↓
Tydzień 12: Testing ← NASTĘPNIE
Tydzień 13-20: Zaawansowane
```

---

**Gratulacje! Opanowałeś kompleksowy auth system!** 🎉