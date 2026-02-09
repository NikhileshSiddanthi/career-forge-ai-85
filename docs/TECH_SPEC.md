# SkillForge - Technical Specification

**Version:** 1.0  
**Last Updated:** February 2026  
**Author:** SkillForge Engineering Team

---

## 1. System Overview

### 1.1 Architecture Summary
SkillForge is a full-stack web application built on a modern JAMstack architecture with serverless backend capabilities.

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              React 18 + TypeScript + Vite               │    │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐   │    │
│  │  │ TailwindCSS│ │ shadcn/ui│ │Framer Motion│ │ React Router │   │    │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────────┘   │    │
│  │  ┌─────────────────┐ ┌─────────────────────────────┐   │    │
│  │  │  Monaco Editor  │ │    TanStack React Query     │   │    │
│  │  └─────────────────┘ └─────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND LAYER (Supabase)                    │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐     │
│  │  PostgreSQL  │ │   Auth       │ │   Edge Functions     │     │
│  │  + RLS       │ │   (GoTrue)   │ │   (Deno Runtime)     │     │
│  └──────────────┘ └──────────────┘ └──────────────────────┘     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐     │
│  │   Storage    │ │   Realtime   │ │   PostgREST API      │     │
│  └──────────────┘ └──────────────┘ └──────────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      EXTERNAL SERVICES                           │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐     │
│  │  Lovable AI  │ │  Job APIs    │ │   Future: Payment    │     │
│  │  (LLM)       │ │  (Adzuna)    │ │   (Stripe)           │     │
│  └──────────────┘ └──────────────┘ └──────────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Technology Stack

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Frontend Framework | React | 18.3.1 | UI rendering |
| Build Tool | Vite | Latest | Development & bundling |
| Language | TypeScript | 5.x | Type safety |
| Styling | Tailwind CSS | 3.x | Utility-first CSS |
| UI Components | shadcn/ui | Latest | Pre-built components |
| Animation | Framer Motion | 12.x | Animations & transitions |
| Routing | React Router | 6.x | Client-side routing |
| State Management | TanStack Query | 5.x | Server state management |
| Forms | React Hook Form + Zod | Latest | Form handling & validation |
| Code Editor | Monaco Editor | 4.6 | In-browser code editing |
| Backend | Supabase | Latest | BaaS (Database, Auth, Storage) |
| AI Integration | Lovable AI | - | LLM-powered features |

---

## 2. Frontend Architecture

### 2.1 Project Structure
```
src/
├── components/
│   ├── ui/                    # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   └── ... (50+ components)
│   ├── interview/             # Interview prep components
│   │   ├── CompanySelector.tsx
│   │   ├── InterviewSimulation.tsx
│   │   └── RoundsList.tsx
│   ├── learn/                 # LMS components
│   │   ├── CodeExercise.tsx
│   │   └── CertificateModal.tsx
│   └── NavLink.tsx
├── hooks/
│   ├── useAuth.tsx            # Authentication context
│   ├── use-mobile.tsx         # Responsive detection
│   └── use-toast.ts           # Toast notifications
├── integrations/
│   └── supabase/
│       ├── client.ts          # Supabase client (auto-generated)
│       └── types.ts           # Database types (auto-generated)
├── lib/
│   ├── api/
│   │   └── ai-sensei.ts       # AI streaming API
│   └── utils.ts               # Utility functions
├── pages/
│   ├── Index.tsx              # Landing page
│   ├── Auth.tsx               # Login/Signup
│   ├── Onboarding.tsx         # Career quiz
│   ├── Dashboard.tsx          # User dashboard
│   ├── Roles.tsx              # Role explorer
│   ├── RoleDetail.tsx         # Individual role page
│   ├── Learn.tsx              # LMS interface
│   ├── Simulation.tsx         # Role simulations
│   ├── InterviewPrep.tsx      # Interview preparation
│   ├── SkillAnalyzer.tsx      # Resume analysis
│   ├── Jobs.tsx               # Job portal
│   ├── Internships.tsx        # Internship hub
│   ├── InternshipDetail.tsx   # Individual internship
│   └── NotFound.tsx           # 404 page
├── App.tsx                    # Root component with routing
├── main.tsx                   # Entry point
└── index.css                  # Global styles & design tokens
```

### 2.2 Routing Configuration
```typescript
// App.tsx - Route definitions
<Routes>
  <Route path="/" element={<Index />} />
  <Route path="/auth" element={<Auth />} />
  <Route path="/onboarding" element={<Onboarding />} />
  <Route path="/roles" element={<Roles />} />
  <Route path="/role/:slug" element={<RoleDetail />} />
  <Route path="/simulation/:slug" element={<Simulation />} />
  <Route path="/dashboard" element={<Dashboard />} />
  <Route path="/learn/:slug" element={<Learn />} />
  <Route path="/interview-prep" element={<InterviewPrep />} />
  <Route path="/interview-prep/:slug" element={<InterviewPrep />} />
  <Route path="/skill-analyzer" element={<SkillAnalyzer />} />
  <Route path="/jobs" element={<Jobs />} />
  <Route path="/internships" element={<Internships />} />
  <Route path="/internship/:id" element={<InternshipDetail />} />
  <Route path="*" element={<NotFound />} />
</Routes>
```

### 2.3 State Management Pattern
```typescript
// Server state with TanStack Query
const { data, isLoading, error } = useQuery({
  queryKey: ['career-roles'],
  queryFn: async () => {
    const { data, error } = await supabase
      .from('career_roles')
      .select('*');
    if (error) throw error;
    return data;
  }
});

// Local state with React useState/useReducer
const [currentLesson, setCurrentLesson] = useState<Lesson | null>(null);
```

### 2.4 Design System

#### Color Tokens (HSL)
```css
/* index.css - Design tokens */
:root {
  --background: 240 10% 3.9%;
  --foreground: 0 0% 98%;
  --primary: 142.1 76.2% 36.3%;
  --primary-foreground: 355.7 100% 97.3%;
  --secondary: 240 3.7% 15.9%;
  --muted: 240 3.7% 15.9%;
  --accent: 240 3.7% 15.9%;
  --destructive: 0 62.8% 30.6%;
  --border: 240 3.7% 15.9%;
  --ring: 142.4 71.8% 29.2%;
}
```

#### Component Variants (CVA)
```typescript
// Using class-variance-authority for component variants
const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md text-sm font-medium",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground",
        outline: "border border-input bg-background hover:bg-accent",
        secondary: "bg-secondary text-secondary-foreground",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)
```

---

## 3. Database Schema

### 3.1 Entity Relationship Diagram
```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   auth.users    │     │    profiles     │     │   user_roles    │
│   (Supabase)    │────▶│   - user_id     │────▶│   - user_id     │
│                 │     │   - full_name   │     │   - role        │
└─────────────────┘     │   - avatar_url  │     │   (enum)        │
                        └─────────────────┘     └─────────────────┘
                                 │
                                 ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  career_roles   │◀────│ user_career_    │     │  quiz_responses │
│   - title       │     │    paths        │     │   - user_id     │
│   - slug        │     │   - user_id     │     │   - interests   │
│   - category    │     │   - role_id     │     │   - goals       │
│   - salary_*    │     │   - phase       │     └─────────────────┘
└─────────────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ learning_paths  │────▶│    courses      │────▶│    lessons      │
│   - role_id     │     │   - path_id     │     │   - course_id   │
│   - title       │     │   - title       │     │   - title       │
│   - difficulty  │     │   - order_index │     │   - content     │
└─────────────────┘     └─────────────────┘     │   - lesson_type │
         │                                       └─────────────────┘
         ▼                                                │
┌─────────────────┐                              ┌─────────────────┐
│  certificates   │                              │ user_completed_ │
│   - user_id     │                              │    lessons      │
│   - path_id     │                              │   - user_id     │
│   - cert_number │                              │   - lesson_id   │
└─────────────────┘                              └─────────────────┘

┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   companies     │────▶│interview_rounds │────▶│interview_       │
│   - name        │     │   - company_id  │     │  questions      │
│   - logo_url    │     │   - role_id     │     │   - round_id    │
│   - industry    │     │   - round_name  │     │   - question    │
└─────────────────┘     │   - tips        │     │   - difficulty  │
                        └─────────────────┘     └─────────────────┘

┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  internship_    │────▶│ internship_     │────▶│ internship_     │
│   programs      │     │  prep_paths     │     │  prep_modules   │
│   - name        │     │   - intern_id   │     │   - path_id     │
│   - company     │     │   - title       │     │   - title       │
│   - category    │     │   - est_weeks   │     │   - content     │
│   - eligibility │     └─────────────────┘     └─────────────────┘
└─────────────────┘

┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     skills      │────▶│   role_skills   │     │   user_skills   │
│   - name        │     │   - role_id     │     │   - user_id     │
│   - category    │     │   - skill_id    │     │   - skill_id    │
│   - icon        │     │   - importance  │     │   - proficiency │
└─────────────────┘     └─────────────────┘     └─────────────────┘

┌─────────────────┐     ┌─────────────────┐
│role_simulations │     │   saved_jobs    │
│   - role_id     │     │   - user_id     │
│   - title       │     │   - job_title   │
│   - scenario    │     │   - company     │
│   - steps (JSON)│     │   - job_url     │
└─────────────────┘     └─────────────────┘
```

### 3.2 Table Definitions

#### Enums
```sql
-- Career categories
CREATE TYPE career_category AS ENUM (
  'engineering', 'data', 'design', 'product'
);

-- Skill categories
CREATE TYPE skill_category AS ENUM (
  'language', 'framework', 'tool', 'concept', 'soft_skill'
);

-- Internship categories
CREATE TYPE internship_category AS ENUM (
  'global_tech', 'product_based', 'women_focused', 
  'service_based', 'startups_open', 'competitive_coding'
);

-- User roles
CREATE TYPE app_role AS ENUM (
  'admin', 'mentor', 'student'
);
```

#### Core Tables
```sql
-- User profiles (extends auth.users)
CREATE TABLE profiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL UNIQUE,
  full_name TEXT,
  avatar_url TEXT,
  bio TEXT,
  experience_level TEXT,
  onboarding_completed BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- Career roles
CREATE TABLE career_roles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  slug TEXT NOT NULL UNIQUE,
  description TEXT NOT NULL,
  category career_category NOT NULL,
  day_in_life TEXT,
  salary_min_inr INTEGER,
  salary_max_inr INTEGER,
  demand_level TEXT,
  growth_outlook TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Learning paths
CREATE TABLE learning_paths (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  role_id UUID NOT NULL REFERENCES career_roles(id),
  title TEXT NOT NULL,
  description TEXT,
  estimated_hours INTEGER DEFAULT 40,
  difficulty_level TEXT DEFAULT 'beginner',
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Courses (within learning paths)
CREATE TABLE courses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  learning_path_id UUID NOT NULL REFERENCES learning_paths(id),
  title TEXT NOT NULL,
  description TEXT,
  order_index INTEGER NOT NULL DEFAULT 0,
  estimated_hours INTEGER DEFAULT 5,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Lessons (within courses)
CREATE TABLE lessons (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  course_id UUID NOT NULL REFERENCES courses(id),
  title TEXT NOT NULL,
  content TEXT,
  lesson_type TEXT DEFAULT 'reading', -- reading, video, coding, quiz
  order_index INTEGER NOT NULL DEFAULT 0,
  estimated_minutes INTEGER DEFAULT 15,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

### 3.3 Row Level Security (RLS) Policies

```sql
-- Profiles: Users can only access their own profile
CREATE POLICY "Users can view own profile" ON profiles
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can update own profile" ON profiles
  FOR UPDATE USING (auth.uid() = user_id);

-- Public read access for content tables
CREATE POLICY "Anyone can view career roles" ON career_roles
  FOR SELECT USING (true);

CREATE POLICY "Anyone can view learning paths" ON learning_paths
  FOR SELECT USING (true);

-- User-specific progress tables
CREATE POLICY "Users can view own completed lessons" ON user_completed_lessons
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own completed lessons" ON user_completed_lessons
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- Role-based access for admin functions
CREATE POLICY "Admins can manage all roles" ON user_roles
  FOR ALL USING (has_role(auth.uid(), 'admin'));
```

---

## 4. Backend Services

### 4.1 Edge Functions

#### 4.1.1 AI Sensei (`supabase/functions/ai-sensei/`)
**Purpose:** Provides AI-powered tutoring and contextual assistance during learning.

```typescript
// Request
POST /ai-sensei
{
  "messages": [
    { "role": "user", "content": "Explain closures in JavaScript" }
  ],
  "context": {
    "topic": "JavaScript Fundamentals",
    "lessonTitle": "Understanding Closures"
  },
  "type": "learning",
  "stream": true
}

// Response (Server-Sent Events)
data: {"delta": "A closure is..."}
data: {"delta": "...a function that..."}
data: [DONE]
```

**Implementation Notes:**
- Uses Lovable AI for LLM inference
- Supports streaming responses for real-time display
- Context-aware prompting based on current lesson
- JWT verification disabled for public access

#### 4.1.2 Analyze Resume (`supabase/functions/analyze-resume/`)
**Purpose:** Extracts skills from uploaded resumes and suggests career roles.

```typescript
// Request
POST /analyze-resume
Authorization: Bearer <jwt_token>
{
  "resumeUrl": "https://storage.supabase.co/.../resume.pdf",
  "userId": "uuid"
}

// Response
{
  "extractedSkills": ["JavaScript", "React", "Node.js"],
  "suggestedRoles": [
    { "roleId": "uuid", "title": "Full Stack Developer", "matchScore": 85 }
  ]
}
```

**Implementation Notes:**
- Requires authentication (JWT verified)
- Uses AI to parse PDF/DOCX content
- Cross-references with skills database
- Stores results in `user_resume_analysis` table

#### 4.1.3 Fetch Jobs (`supabase/functions/fetch-jobs/`)
**Purpose:** Aggregates job listings from external APIs.

```typescript
// Request
GET /fetch-jobs?role=software-developer&location=india

// Response
{
  "jobs": [
    {
      "title": "Software Developer",
      "company": "Acme Inc",
      "location": "Bangalore",
      "url": "https://...",
      "source": "adzuna"
    }
  ]
}
```

### 4.2 Database Functions

```sql
-- Check if user has a specific role
CREATE FUNCTION has_role(_user_id UUID, _role app_role)
RETURNS BOOLEAN AS $$
  SELECT EXISTS (
    SELECT 1 FROM user_roles
    WHERE user_id = _user_id AND role = _role
  )
$$ LANGUAGE sql STABLE SECURITY DEFINER;

-- Auto-update timestamps
CREATE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Handle new user registration
CREATE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  -- Create profile
  INSERT INTO profiles (user_id, full_name)
  VALUES (NEW.id, NEW.raw_user_meta_data ->> 'full_name');
  
  -- Assign default role
  INSERT INTO user_roles (user_id, role)
  VALUES (NEW.id, 'student');
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

## 5. API Reference

### 5.1 Authentication APIs

```typescript
// Sign up
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: 'secure-password',
  options: {
    data: { full_name: 'John Doe' }
  }
});

// Sign in
const { data, error } = await supabase.auth.signInWithPassword({
  email: 'user@example.com',
  password: 'secure-password'
});

// Sign out
await supabase.auth.signOut();

// Get current user
const { data: { user } } = await supabase.auth.getUser();
```

### 5.2 Data APIs (PostgREST)

```typescript
// Fetch career roles
const { data } = await supabase
  .from('career_roles')
  .select('*')
  .order('title');

// Fetch learning path with courses and lessons
const { data } = await supabase
  .from('learning_paths')
  .select(`
    *,
    courses (
      *,
      lessons (*)
    )
  `)
  .eq('role_id', roleId)
  .single();

// Track lesson completion
await supabase
  .from('user_completed_lessons')
  .upsert({
    user_id: userId,
    lesson_id: lessonId
  }, { onConflict: 'user_id,lesson_id' });
```

### 5.3 Storage APIs

```typescript
// Upload resume
const { data, error } = await supabase.storage
  .from('resumes')
  .upload(`${userId}/${filename}`, file);

// Get public URL
const { data } = supabase.storage
  .from('resumes')
  .getPublicUrl(`${userId}/${filename}`);
```

---

## 6. Security Considerations

### 6.1 Authentication Flow
```
User Input → Supabase Auth (GoTrue) → JWT Token → 
RLS Policy Evaluation → Data Access
```

### 6.2 Security Measures
| Measure | Implementation |
|---------|----------------|
| Authentication | Supabase Auth with email verification |
| Authorization | Row Level Security (RLS) policies |
| API Security | JWT token validation |
| Data Isolation | User-scoped queries via RLS |
| Input Validation | Zod schema validation |
| XSS Prevention | React's built-in escaping |
| CORS | Configured via Supabase dashboard |

### 6.3 Known Security Considerations

**Current Limitation:** Code execution in `CodeExercise` component uses client-side `eval()`.

```typescript
// CURRENT (INSECURE - MVP only)
const result = eval(userCode);

// FUTURE (SECURE - Production)
// Migrate to containerized execution:
// - Judge0 API
// - Piston API
// - Custom Kubernetes sandboxes
```

**Mitigation Plan:**
1. Short-term: Limit to JavaScript only, sandbox with iframe
2. Medium-term: Integrate Judge0 API
3. Long-term: Self-hosted Kubernetes-based execution

---

## 7. Performance Optimization

### 7.1 Current Optimizations
| Optimization | Implementation |
|--------------|----------------|
| Code Splitting | Vite dynamic imports |
| Lazy Loading | React.lazy for routes |
| Query Caching | TanStack Query with stale-while-revalidate |
| Image Optimization | Lazy loading, WebP format |
| Bundle Size | Tree shaking, minification |

### 7.2 Database Optimizations
```sql
-- Indexes for common queries
CREATE INDEX idx_lessons_course_id ON lessons(course_id);
CREATE INDEX idx_user_completed_lessons_user ON user_completed_lessons(user_id);
CREATE INDEX idx_career_roles_category ON career_roles(category);
CREATE INDEX idx_internships_category ON internship_programs(category);
```

### 7.3 Caching Strategy
```typescript
// TanStack Query configuration
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes
      gcTime: 30 * 60 * 1000,   // 30 minutes
    },
  },
});
```

---

## 8. Testing Strategy

### 8.1 Load Testing (k6)

```javascript
// k6/load-test.js - 100 concurrent users
export const options = {
  stages: [
    { duration: '2m', target: 50 },   // Ramp up
    { duration: '5m', target: 100 },  // Sustained load
    { duration: '2m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed: ['rate<0.01'],
  },
};
```

### 8.2 Test Scenarios
| Scenario | Target | Threshold |
|----------|--------|-----------|
| Homepage Load | 100 users | p95 < 500ms |
| API Response | 100 users | p95 < 200ms |
| Edge Functions | 50 users | p95 < 2000ms |
| Stress Test | 300 users | Identify breaking point |

---

## 9. Deployment Architecture

### 9.1 Current (Lovable Cloud)
```
┌─────────────────────────────────────────┐
│              Lovable Cloud              │
│  ┌─────────────┐  ┌─────────────────┐  │
│  │   Frontend  │  │    Supabase     │  │
│  │   (Vite)    │  │   (Managed)     │  │
│  └─────────────┘  └─────────────────┘  │
│         │                 │            │
│         └────────┬────────┘            │
│                  ▼                     │
│         ┌─────────────┐                │
│         │    CDN      │                │
│         └─────────────┘                │
└─────────────────────────────────────────┘
```

### 9.2 Production Target
```
┌──────────────────────────────────────────────────────────────┐
│                         CloudFlare                            │
│                      (CDN + WAF + DDoS)                       │
└──────────────────────────────────────────────────────────────┘
                              │
┌──────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                         │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐│
│  │  Frontend  │ │  Auth API  │ │ Course API │ │  Labs API  ││
│  │  (Next.js) │ │            │ │            │ │            ││
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘│
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐│
│  │ Interview  │ │  Jobs API  │ │Code Runner │ │  AI Proxy  ││
│  │    API     │ │            │ │ (Sandboxed)│ │            ││
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘│
└──────────────────────────────────────────────────────────────┘
                              │
┌──────────────────────────────────────────────────────────────┐
│                      Data Layer                               │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐│
│  │ PostgreSQL │ │   Redis    │ │Elasticsearch│ │    S3     ││
│  │  (Aurora)  │ │  (Cache)   │ │  (Search)  │ │ (Storage) ││
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘│
└──────────────────────────────────────────────────────────────┘
```

---

## 10. Monitoring & Observability

### 10.1 Current Monitoring
- Supabase Dashboard (database metrics)
- Browser console logs
- Edge function logs

### 10.2 Production Monitoring Stack
| Tool | Purpose |
|------|---------|
| Datadog / New Relic | APM & distributed tracing |
| Sentry | Error tracking |
| Prometheus + Grafana | Infrastructure metrics |
| PagerDuty | Incident management |
| LogRocket | Session replay |

---

## 11. Development Workflow

### 11.1 Local Development
```bash
# Install dependencies
bun install

# Start development server
bun run dev

# Run k6 load tests
k6 run k6/load-test.js
```

### 11.2 Environment Variables
```env
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=eyJ...
VITE_SUPABASE_PROJECT_ID=xxx
```

### 11.3 CI/CD Pipeline (Future)
```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: bun install
      - run: bun run test
      - run: bun run build
      
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: # Deploy to production
```

---

## 12. Appendix

### 12.1 File Size Analysis
| Category | Files | Total Lines |
|----------|-------|-------------|
| Pages | 14 | ~3,500 |
| Components | 60+ | ~5,000 |
| Hooks | 4 | ~200 |
| Utils/Libs | 3 | ~150 |
| Edge Functions | 3 | ~300 |
| **Total** | **~85** | **~9,150** |

### 12.2 Dependency Graph (Key Packages)
```
react (18.3.1)
├── react-dom
├── react-router-dom (6.30.1)
└── @tanstack/react-query (5.83.0)

@radix-ui/* (UI primitives)
├── accordion, dialog, dropdown-menu...
└── 25+ packages

tailwindcss + tailwindcss-animate
├── class-variance-authority
└── tailwind-merge

supabase-js (2.89.0)
└── @supabase/postgrest-js

framer-motion (12.23.26)
monaco-editor/react (4.6.0)
```

---

*Document maintained by SkillForge Engineering Team*
