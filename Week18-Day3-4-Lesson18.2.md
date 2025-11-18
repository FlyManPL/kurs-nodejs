# TYDZIEŃ 18 - DZIEŃ 3-4: Backend API - Modele & Endpointy

## 1. CEL LEKCJI

Po ukończeniu będziesz umieć:
- Tworzyć Mongoose modele z walidacją
- Implementować JWT authentication
- Tworzyć secure API endpoints
- Obsługiwać błędy globalnie
- Pisać testy API

## 2. CZAS POTRZEBNY

**120 minut** (30 min modele, 50 min endpointy, 40 min testing)

## 3. WYMAGANE NARZĘDZIA

- Backend project z setup ✅
- Postman/cURL ✅
- MongoDB running ✅
- TypeScript ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 JWT Flow

```
1. User POST /auth/register { email, password, name }
2. Server: hash password, create user, generate JWT
3. Server: return { accessToken, refreshToken, user }
4. Client: store tokens
5. Client: send requests with Authorization: Bearer <token>
6. Server: verify JWT, extract userId
7. Server: respond with data filtered by userId
```

### 4.2 Multi-Tenant Query Pattern

```
// ❌ Unsafe - returns all records
User.find({ name: 'John' });

// ✅ Safe - filters by team
User.find({ name: 'John', teamId: req.user.teamId });

// ✅ Middleware enforces teamId
// Every query includes: ...filter, teamId: req.user.teamId
```

## 5. KROK PO KROKU

### Krok 1: Mongoose Models

**Plik: `src/models/User.ts`**

```typescript
import mongoose, { Schema, Document } from 'mongoose';
import bcrypt from 'bcrypt';

export interface IUser extends Document {
  email: string;
  password: string;
  name: string;
  avatar?: string;
  subscription: {
    plan: 'free' | 'pro' | 'enterprise';
    status: 'active' | 'trial' | 'canceled';
    currentPeriodEnd: Date;
  };
  createdAt: Date;
  updatedAt: Date;
  comparePassword(password: string): Promise<boolean>;
}

const userSchema = new Schema<IUser>({
  email: {
    type: String,
    required: [true, 'Email required'],
    unique: true,
    lowercase: true,
    match: [/^\w+([.-]?\w+)*@\w+([.-]?\w+)*(\.\w{2,3})+$/, 'Invalid email']
  },
  password: {
    type: String,
    required: [true, 'Password required'],
    minlength: [8, 'Password at least 8 chars'],
    select: false
  },
  name: {
    type: String,
    required: [true, 'Name required']
  },
  avatar: String,
  subscription: {
    plan: {
      type: String,
      enum: ['free', 'pro', 'enterprise'],
      default: 'free'
    },
    status: {
      type: String,
      enum: ['active', 'trial', 'canceled'],
      default: 'trial'
    },
    currentPeriodEnd: {
      type: Date,
      default: () => new Date(Date.now() + 14 * 24 * 60 * 60 * 1000) // 14 days
    }
  },
  createdAt: { type: Date, default: Date.now },
  updatedAt: { type: Date, default: Date.now }
});

// Hash password before save
userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  
  const salt = await bcrypt.genSalt(10);
  this.password = await bcrypt.hash(this.password, salt);
  next();
});

// Method to compare passwords
userSchema.methods.comparePassword = async function(password: string) {
  return await bcrypt.compare(password, this.password);
};

export default mongoose.model<IUser>('User', userSchema);
```

**Plik: `src/models/Team.ts`**

```typescript
import mongoose, { Schema, Document } from 'mongoose';

export interface ITeam extends Document {
  name: string;
  owner: mongoose.Types.ObjectId;
  members: mongoose.Types.ObjectId[];
  slug: string;
  settings: {
    isPublic: boolean;
    inviteOnly: boolean;
  };
  createdAt: Date;
}

const teamSchema = new Schema<ITeam>({
  name: { type: String, required: true },
  owner: { type: Schema.Types.ObjectId, ref: 'User', required: true },
  members: [{ type: Schema.Types.ObjectId, ref: 'User' }],
  slug: { type: String, unique: true, lowercase: true },
  settings: {
    isPublic: { type: Boolean, default: false },
    inviteOnly: { type: Boolean, default: true }
  },
  createdAt: { type: Date, default: Date.now }
});

// Auto-generate slug
teamSchema.pre('save', async function(next) {
  if (!this.isModified('name')) return next();
  this.slug = this.name.toLowerCase().replace(/\s+/g, '-');
  next();
});

export default mongoose.model<ITeam>('Team', teamSchema);
```

**Plik: `src/models/Event.ts`**

```typescript
import mongoose, { Schema, Document } from 'mongoose';

export interface IEvent extends Document {
  teamId: mongoose.Types.ObjectId;
  userId: mongoose.Types.ObjectId;
  event: string;
  properties: Record<string, any>;
  timestamp: Date;
  metrics: {
    duration?: number;
    status?: string;
  };
}

const eventSchema = new Schema<IEvent>({
  teamId: { type: Schema.Types.ObjectId, ref: 'Team', index: true },
  userId: { type: Schema.Types.ObjectId, ref: 'User' },
  event: { type: String, required: true, index: true },
  properties: { type: Schema.Types.Mixed },
  timestamp: { type: Date, default: Date.now, index: true },
  metrics: {
    duration: Number,
    status: String
  }
}, { collection: 'events' });

// TTL index - auto delete after 90 days
eventSchema.index({ timestamp: 1 }, { expireAfterSeconds: 7776000 });

export default mongoose.model<IEvent>('Event', eventSchema);
```

### Krok 2: Auth Service

**Plik: `src/services/auth.service.ts`**

```typescript
import User, { IUser } from '../models/User';
import jwt from 'jsonwebtoken';

export class AuthService {
  async register(email: string, password: string, name: string): Promise<any> {
    // Check existing
    const existing = await User.findOne({ email });
    if (existing) throw new Error('Email exists');
    
    // Create user
    const user = await User.create({ email, password, name });
    
    return this.generateTokens(user);
  }
  
  async login(email: string, password: string): Promise<any> {
    const user = await User.findOne({ email }).select('+password');
    if (!user) throw new Error('User not found');
    
    const valid = await user.comparePassword(password);
    if (!valid) throw new Error('Invalid password');
    
    return this.generateTokens(user);
  }
  
  private generateTokens(user: IUser) {
    const accessToken = jwt.sign(
      { userId: user._id, email: user.email },
      process.env.JWT_SECRET!,
      { expiresIn: '15m' }
    );
    
    const refreshToken = jwt.sign(
      { userId: user._id },
      process.env.JWT_REFRESH_SECRET!,
      { expiresIn: '7d' }
    );
    
    const { password, ...userWithoutPassword } = user.toObject();
    
    return {
      accessToken,
      refreshToken,
      user: userWithoutPassword
    };
  }
  
  async refreshToken(refreshToken: string): Promise<any> {
    try {
      const decoded: any = jwt.verify(refreshToken, process.env.JWT_REFRESH_SECRET!);
      const user = await User.findById(decoded.userId);
      if (!user) throw new Error('User not found');
      
      return this.generateTokens(user);
    } catch (err) {
      throw new Error('Invalid refresh token');
    }
  }
}

export default new AuthService();
```

### Krok 3: Auth Routes

**Plik: `src/api/auth/auth.routes.ts`**

```typescript
import express, { Router } from 'express';
import authService from '../../services/auth.service';
import { authMiddleware } from '../../middleware/auth';

const router = Router();

router.post('/register', async (req, res, next) => {
  try {
    const { email, password, name } = req.body;
    
    if (!email || !password || !name) {
      return res.status(400).json({ error: 'Missing fields' });
    }
    
    const result = await authService.register(email, password, name);
    res.status(201).json(result);
  } catch (err) {
    next(err);
  }
});

router.post('/login', async (req, res, next) => {
  try {
    const { email, password } = req.body;
    
    if (!email || !password) {
      return res.status(400).json({ error: 'Missing credentials' });
    }
    
    const result = await authService.login(email, password);
    res.json(result);
  } catch (err) {
    next(err);
  }
});

router.post('/refresh', async (req, res, next) => {
  try {
    const { refreshToken } = req.body;
    const result = await authService.refreshToken(refreshToken);
    res.json(result);
  } catch (err) {
    next(err);
  }
});

router.get('/me', authMiddleware, async (req, res) => {
  res.json(req.user);
});

export default router;
```

### Krok 4: Auth Middleware

**Plik: `src/middleware/auth.ts`**

```typescript
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import User from '../models/User';

export interface AuthRequest extends Request {
  user?: any;
}

export async function authMiddleware(
  req: AuthRequest,
  res: Response,
  next: NextFunction
) {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({ error: 'No token provided' });
    }
    
    const decoded: any = jwt.verify(token, process.env.JWT_SECRET!);
    const user = await User.findById(decoded.userId);
    
    if (!user) {
      return res.status(401).json({ error: 'User not found' });
    }
    
    req.user = user;
    next();
  } catch (err) {
    res.status(401).json({ error: 'Invalid token' });
  }
}
```

### Krok 5: Error Handler

**Plik: `src/middleware/errorHandler.ts`**

```typescript
import { Request, Response, NextFunction } from 'express';

export function errorHandler(
  err: any,
  req: Request,
  res: Response,
  next: NextFunction
) {
  console.error(err);
  
  // Default error
  let status = 500;
  let message = 'Internal server error';
  
  // Known errors
  if (err.message === 'Email exists') {
    status = 409;
    message = err.message;
  } else if (err.message === 'User not found') {
    status = 404;
    message = err.message;
  } else if (err.message === 'Invalid password') {
    status = 401;
    message = err.message;
  }
  
  res.status(status).json({ error: message });
}
```

### Krok 6: App Setup

**Plik: `src/app.ts`**

```typescript
import express from 'express';
import authRoutes from './api/auth/auth.routes';
import { errorHandler } from './middleware/errorHandler';

const app = express();

app.use(express.json());

// Routes
app.use('/api/auth', authRoutes);

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

// Error handler (last!)
app.use(errorHandler);

export default app;
```

## 6. KOD DO SKOPIOWANIA

- Wszystko z kroków 1-6 powyżej

## 7. ĆWICZENIA PRAKTYCZNE

1. Uruchom `docker-compose up`
2. Przetestuj `/api/auth/register` w Postmanie
3. Przetestuj `/api/auth/login`
4. Skopiuj token i przetestuj `/api/auth/me`
5. Przetestuj refresh token endpoint

## 8. CZĘSTE BŁĘDY

- ❌ Brak haszowania haseł
- ❌ JWT bez expiry
- ❌ Brak error handling
- ❌ Przechowywanie password w response
- ❌ Brak walidacji danych

## 9. PODSUMOWANIE

✅ Mongoose modele z walidacją  
✅ JWT authentication  
✅ Secure API endpoints  
✅ Error handling  
✅ Testowanie w Postmanie  

## 10. NASTĘPNA LEKCJA

**Dzień 5-6: Frontend + Real-time**
- React components
- API integration
- Socket.IO client

---

**Godzina**: 120 minut  
**Typ**: Backend Development