# TYDZIEŃ 18 - DZIEŃ 5-6: Frontend React + API Integration

## 1. CEL LEKCJI

Po ukończeniu będziesz umieć:
- Tworzyć React komponenty z TypeScript
- Integrować API backend
- Zarządzać stanem (Zustand)
- Obsługiwać authentication
- Tworzyć responsive UI z Tailwind

## 2. CZAS POTRZEBNY

**120 minut** (40 min setup, 50 min komponenty, 30 min integracja)

## 3. WYMAGANE NARZĘDZIA

- Frontend project ✅
- Backend running ✅
- Tailwind CSS ✅
- React Query ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 React + TypeScript Architecture

```
App.tsx (Main router)
├── pages/
│   ├── AuthPage (login/register)
│   ├── DashboardPage
│   ├── TeamsPage
│   └── AnalyticsPage
├── components/
│   ├── Auth/ (LoginForm, RegisterForm)
│   ├── Dashboard/ (Charts, Stats)
│   └── Layout/ (Header, Sidebar)
└── services/
    ├── api.ts (axios instance)
    ├── auth.ts (auth service)
    └── analytics.ts (analytics service)
```

### 4.2 State Management

```
Zustand Store:
- authStore: { user, token, login(), logout() }
- teamsStore: { teams, currentTeam, setTeam() }
- analyticsStore: { events, addEvent() }
```

## 5. KROK PO KROKU

### Krok 1: Axios Setup

**Plik: `src/services/api.ts`**

```typescript
import axios from 'axios';
import { useAuthStore } from '../stores/authStore';

const api = axios.create({
  baseURL: 'http://localhost:3000/api',
  timeout: 10000
});

// Add token to requests
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle 401 responses
api.interceptors.response.use(
  response => response,
  error => {
    if (error.response?.status === 401) {
      useAuthStore.getState().logout();
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default api;
```

### Krok 2: Zustand Store

**Plik: `src/stores/authStore.ts`**

```typescript
import { create } from 'zustand';
import api from '../services/api';

interface AuthStore {
  user: any | null;
  token: string | null;
  loading: boolean;
  error: string | null;
  
  register: (email: string, password: string, name: string) => Promise<void>;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  checkAuth: () => void;
}

export const useAuthStore = create<AuthStore>((set) => ({
  user: localStorage.getItem('user') ? JSON.parse(localStorage.getItem('user')!) : null,
  token: localStorage.getItem('token'),
  loading: false,
  error: null,
  
  register: async (email, password, name) => {
    set({ loading: true, error: null });
    try {
      const { data } = await api.post('/auth/register', { email, password, name });
      localStorage.setItem('token', data.accessToken);
      localStorage.setItem('user', JSON.stringify(data.user));
      set({ user: data.user, token: data.accessToken });
    } catch (err: any) {
      set({ error: err.response?.data?.error || 'Registration failed' });
      throw err;
    } finally {
      set({ loading: false });
    }
  },
  
  login: async (email, password) => {
    set({ loading: true, error: null });
    try {
      const { data } = await api.post('/auth/login', { email, password });
      localStorage.setItem('token', data.accessToken);
      localStorage.setItem('user', JSON.stringify(data.user));
      set({ user: data.user, token: data.accessToken });
    } catch (err: any) {
      set({ error: err.response?.data?.error || 'Login failed' });
      throw err;
    } finally {
      set({ loading: false });
    }
  },
  
  logout: () => {
    localStorage.removeItem('token');
    localStorage.removeItem('user');
    set({ user: null, token: null });
  },
  
  checkAuth: async () => {
    const token = localStorage.getItem('token');
    if (!token) return;
    
    try {
      const { data } = await api.get('/auth/me');
      set({ user: data });
    } catch {
      localStorage.removeItem('token');
      set({ token: null, user: null });
    }
  }
}));
```

### Krok 3: Login Component

**Plik: `src/components/Auth/LoginForm.tsx`**

```typescript
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { useAuthStore } from '../../stores/authStore';

export function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const { login, loading, error } = useAuthStore();
  const navigate = useNavigate();
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    try {
      await login(email, password);
      navigate('/dashboard');
    } catch (err) {
      console.error(err);
    }
  };
  
  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <input
        type="email"
        placeholder="Email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        className="w-full px-4 py-2 border rounded-lg"
        required
      />
      <input
        type="password"
        placeholder="Password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        className="w-full px-4 py-2 border rounded-lg"
        required
      />
      {error && <div className="text-red-500">{error}</div>}
      <button
        type="submit"
        disabled={loading}
        className="w-full bg-blue-500 text-white py-2 rounded-lg disabled:opacity-50"
      >
        {loading ? 'Loading...' : 'Login'}
      </button>
    </form>
  );
}
```

### Krok 4: Protected Route

**Plik: `src/components/ProtectedRoute.tsx`**

```typescript
import { Navigate } from 'react-router-dom';
import { useAuthStore } from '../stores/authStore';

export function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { token } = useAuthStore();
  
  if (!token) {
    return <Navigate to="/login" replace />;
  }
  
  return <>{children}</>;
}
```

### Krok 5: App Router

**Plik: `src/App.tsx`**

```typescript
import { useEffect } from 'react';
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { useAuthStore } from './stores/authStore';
import { LoginForm } from './components/Auth/LoginForm';
import { RegisterForm } from './components/Auth/RegisterForm';
import { Dashboard } from './pages/DashboardPage';
import { ProtectedRoute } from './components/ProtectedRoute';

function App() {
  const { checkAuth } = useAuthStore();
  
  useEffect(() => {
    checkAuth();
  }, []);
  
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<LoginForm />} />
        <Route path="/register" element={<RegisterForm />} />
        
        <Route
          path="/dashboard"
          element={
            <ProtectedRoute>
              <Dashboard />
            </ProtectedRoute>
          }
        />
        
        <Route path="/" element={<Navigate to="/dashboard" replace />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

### Krok 6: Dashboard Page

**Plik: `src/pages/DashboardPage.tsx`**

```typescript
import { useAuthStore } from '../stores/authStore';

export function Dashboard() {
  const { user } = useAuthStore();
  
  return (
    <div className="min-h-screen bg-gray-50">
      <div className="max-w-7xl mx-auto py-12 px-4">
        <h1 className="text-4xl font-bold mb-4">Welcome, {user?.name}!</h1>
        
        <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div className="bg-white p-6 rounded-lg shadow">
            <h3 className="text-gray-600 text-sm font-medium">Total Events</h3>
            <p className="text-3xl font-bold mt-2">0</p>
          </div>
          
          <div className="bg-white p-6 rounded-lg shadow">
            <h3 className="text-gray-600 text-sm font-medium">Today</h3>
            <p className="text-3xl font-bold mt-2">0</p>
          </div>
          
          <div className="bg-white p-6 rounded-lg shadow">
            <h3 className="text-gray-600 text-sm font-medium">Teams</h3>
            <p className="text-3xl font-bold mt-2">0</p>
          </div>
        </div>
      </div>
    </div>
  );
}
```

## 6. KOD DO SKOPIOWANIA

- Wszystko z kroków 1-6 powyżej

## 7. ĆWICZENIA PRAKTYCZNE

1. Stwórz login page i test login
2. Stwórz register page
3. Integruj API - sprawdź network tab
4. Dodaj error handling
5. Udekoruj Tailwind CSS

## 8. CZĘSTE BŁĘDY

- ❌ Brak interceptorów dla tokenu
- ❌ Token przechowywany w state, nie localStorage
- ❌ Brak error boundaries
- ❌ API calls bez loading states
- ❌ Brak ProtectedRoute sprawdzenia

## 9. PODSUMOWANIE

✅ React + TypeScript setup  
✅ Zustand state management  
✅ API integration  
✅ Authentication flow  
✅ Protected routes  
✅ Tailwind styling  

## 10. NASTĘPNA LEKCJA

**Dzień 7: Real-time + Testing**
- Socket.IO client
- Unit & E2E tests
- Docker deployment

---

**Godzina**: 120 minut  
**Typ**: Frontend Development