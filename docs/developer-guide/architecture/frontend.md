# Frontend Architecture

Next.js 14 application structure.

---

## Directory Structure

```
frontend/src/
├── app/                     # Next.js App Router
│   ├── (auth)/              # Auth pages (login, register)
│   ├── (dashboard)/         # Protected dashboard pages
│   │   └── dashboard/
│   │       ├── page.tsx           # Dashboard home
│   │       ├── strategies/        # Strategy pages
│   │       ├── portfolio/         # Portfolio pages
│   │       ├── backtest/          # Backtest pages
│   │       └── broker/            # Broker pages
│   └── admin/               # Admin pages
├── components/              # Reusable components
├── hooks/                   # Custom React hooks
├── lib/
│   ├── api.ts               # Axios API client
│   └── utils.ts             # Utility functions
├── stores/                  # Zustand state stores
└── types/                   # TypeScript types
```

---

## Key Technologies

| Technology | Purpose |
|------------|---------|
| Next.js 14 | React framework with App Router |
| TypeScript | Type safety |
| Tailwind CSS | Styling |
| Zustand | State management |
| React Query | Server state |
| Recharts | Charts |

---

## API Client (`lib/api.ts`)

```typescript
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
});

// Auto-inject JWT token
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Auto-refresh on 401
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Refresh token logic
    }
    return Promise.reject(error);
  }
);

export const strategyApi = {
  list: () => api.get('/strategies'),
  get: (id: string) => api.get(`/strategies/${id}`),
  subscribe: (data: SubscribeRequest) => api.post('/strategies/subscribe', data),
};
```

---

## State Management (Zustand)

```typescript
import { create } from 'zustand';

interface PortfolioStore {
  positions: Position[];
  setPositions: (positions: Position[]) => void;
}

export const usePortfolioStore = create<PortfolioStore>((set) => ({
  positions: [],
  setPositions: (positions) => set({ positions }),
}));
```

---

## WebSocket Hook

```typescript
export function usePortfolioWebSocket() {
  const [connected, setConnected] = useState(false);

  useEffect(() => {
    const token = localStorage.getItem('access_token');
    const ws = new WebSocket(`${WS_URL}/ws/portfolio?token=${token}`);

    ws.onopen = () => setConnected(true);
    ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      // Update store
    };

    return () => ws.close();
  }, []);

  return { connected };
}
```

---

## Page Structure

```typescript
// app/(dashboard)/dashboard/strategies/page.tsx
export default async function StrategiesPage() {
  return (
    <div>
      <h1>Strategies</h1>
      <StrategyList />
    </div>
  );
}
```

---

## Protected Routes

Layout handles authentication:

```typescript
// app/(dashboard)/layout.tsx
export default function DashboardLayout({ children }) {
  // Check authentication
  // Redirect if not logged in
  return (
    <div className="flex">
      <Sidebar />
      <main>{children}</main>
    </div>
  );
}
```
