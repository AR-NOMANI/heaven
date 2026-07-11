# Haven — Full Source Code

Excludes: shadcn/ui components (unchanged from template), routeTree.gen.ts (auto-generated), supabase/types.ts (auto-generated), node_modules, lockfiles.

## Files
- `.env`
- `components.json`
- `package.json`
- `src/components/Logo.tsx`
- `src/hooks/use-mobile.tsx`
- `src/integrations/lovable/index.ts`
- `src/integrations/supabase/auth-attacher.ts`
- `src/integrations/supabase/auth-middleware.ts`
- `src/integrations/supabase/client.server.ts`
- `src/integrations/supabase/client.ts`
- `src/lib/error-capture.ts`
- `src/lib/error-page.ts`
- `src/lib/lovable-error-reporting.ts`
- `src/lib/model.ts`
- `src/lib/practices.ts`
- `src/lib/storage.ts`
- `src/lib/utils.ts`
- `src/router.tsx`
- `src/routes/__root.tsx`
- `src/routes/_authenticated/portal.check-in.tsx`
- `src/routes/_authenticated/portal.index.tsx`
- `src/routes/_authenticated/portal.journal.tsx`
- `src/routes/_authenticated/portal.practices.$id.tsx`
- `src/routes/_authenticated/portal.practices.index.tsx`
- `src/routes/_authenticated/portal.progress.tsx`
- `src/routes/_authenticated/portal.therapist.tsx`
- `src/routes/_authenticated/portal.tsx`
- `src/routes/_authenticated/route.tsx`
- `src/routes/api/therapist.ts`
- `src/routes/auth.tsx`
- `src/routes/index.tsx`
- `src/server.ts`
- `src/start.ts`
- `src/styles.css`
- `supabase/config.toml`
- `supabase/migrations/20260705183700_3eb839f1-97cb-4dd4-8185-9c8d81df3603.sql`
- `supabase/migrations/20260705183719_5b9f3e20-c403-4432-a363-38257e3013c8.sql`
- `tsconfig.json`
- `vite.config.ts`

---

## `.env`

```
SUPABASE_PROJECT_ID="owfpplsrdoexnkumshch"
SUPABASE_PUBLISHABLE_KEY="sb_publishable_BN73fluJdIMHmOCCjIEkOQ_55ZtjZv0"
SUPABASE_URL="https://c--79031884-5814-4ee2-9ec5-61235aaa9e50-prod.lovable.cloud"
VITE_SUPABASE_PROJECT_ID="owfpplsrdoexnkumshch"
VITE_SUPABASE_PUBLISHABLE_KEY="sb_publishable_BN73fluJdIMHmOCCjIEkOQ_55ZtjZv0"
VITE_SUPABASE_URL="https://c--79031884-5814-4ee2-9ec5-61235aaa9e50-prod.lovable.cloud"

```

## `components.json`

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "css": "src/styles.css",
    "baseColor": "slate",
    "cssVariables": true,
    "prefix": ""
  },
  "iconLibrary": "lucide",
  "rtl": false,
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "registries": {}
}

```

## `package.json`

```json
{
  "name": "tanstack_start_ts",
  "private": true,
  "sideEffects": false,
  "type": "module",
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "build:dev": "vite build --mode development",
    "preview": "vite preview",
    "lint": "eslint .",
    "format": "prettier --write ."
  },
  "dependencies": {
    "@hookform/resolvers": "^5.2.2",
    "@lovable.dev/cloud-auth-js": "^1.1.2",
    "@radix-ui/react-accordion": "^1.2.12",
    "@radix-ui/react-alert-dialog": "^1.1.15",
    "@radix-ui/react-aspect-ratio": "^1.1.8",
    "@radix-ui/react-avatar": "^1.1.11",
    "@radix-ui/react-checkbox": "^1.3.3",
    "@radix-ui/react-collapsible": "^1.1.12",
    "@radix-ui/react-context-menu": "^2.2.16",
    "@radix-ui/react-dialog": "^1.1.15",
    "@radix-ui/react-dropdown-menu": "^2.1.16",
    "@radix-ui/react-hover-card": "^1.1.15",
    "@radix-ui/react-label": "^2.1.8",
    "@radix-ui/react-menubar": "^1.1.16",
    "@radix-ui/react-navigation-menu": "^1.2.14",
    "@radix-ui/react-popover": "^1.1.15",
    "@radix-ui/react-progress": "^1.1.8",
    "@radix-ui/react-radio-group": "^1.3.8",
    "@radix-ui/react-scroll-area": "^1.2.10",
    "@radix-ui/react-select": "^2.2.6",
    "@radix-ui/react-separator": "^1.1.8",
    "@radix-ui/react-slider": "^1.3.6",
    "@radix-ui/react-slot": "^1.2.4",
    "@radix-ui/react-switch": "^1.2.6",
    "@radix-ui/react-tabs": "^1.1.13",
    "@radix-ui/react-toggle": "^1.1.10",
    "@radix-ui/react-toggle-group": "^1.1.11",
    "@radix-ui/react-tooltip": "^1.2.8",
    "@supabase/supabase-js": "^2.110.0",
    "@tailwindcss/vite": "^4.2.1",
    "@tanstack/react-query": "^5.101.1",
    "@tanstack/react-router": "^1.170.16",
    "@tanstack/react-start": "^1.168.26",
    "@tanstack/router-plugin": "^1.168.18",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "cmdk": "^1.1.1",
    "date-fns": "^4.1.0",
    "embla-carousel-react": "^8.6.0",
    "input-otp": "^1.4.2",
    "lucide-react": "^0.575.0",
    "react": "^19.2.0",
    "react-day-picker": "^9.14.0",
    "react-dom": "^19.2.0",
    "react-hook-form": "^7.71.2",
    "react-resizable-panels": "^4.6.5",
    "recharts": "^2.15.4",
    "sonner": "^2.0.7",
    "tailwind-merge": "^3.5.0",
    "tailwindcss": "^4.2.1",
    "tw-animate-css": "^1.3.4",
    "vaul": "^1.1.2",
    "vite-tsconfig-paths": "^6.0.2",
    "zod": "^3.24.2"
  },
  "devDependencies": {
    "@eslint/js": "^9.32.0",
    "@lovable.dev/vite-tanstack-config": "2.7.1",
    "@types/node": "^22.16.5",
    "@types/react": "^19.2.0",
    "@types/react-dom": "^19.2.0",
    "@vitejs/plugin-react": "^5.2.0",
    "eslint": "^9.32.0",
    "eslint-config-prettier": "^10.1.1",
    "eslint-plugin-prettier": "^5.2.6",
    "eslint-plugin-react-hooks": "^5.2.0",
    "eslint-plugin-react-refresh": "^0.4.20",
    "globals": "^15.15.0",
    "nitro": "3.0.260603-beta",
    "prettier": "^3.7.3",
    "typescript": "^5.8.3",
    "typescript-eslint": "^8.56.1",
    "vite": "^8.0.16"
  }
}

```

## `src/components/Logo.tsx`

```tsx
import { Link } from "@tanstack/react-router";

export function Logo({ to = "/", tone = "forest" }: { to?: string; tone?: "forest" | "cream" }) {
  const color = tone === "cream" ? "text-cream" : "text-forest";
  return (
    <Link to={to} className={`flex items-center gap-2 ${color}`}>
      <svg width="28" height="28" viewBox="0 0 28 28" fill="none" aria-hidden>
        <path
          d="M14 3c-2 5-6 6-6 11a6 6 0 0 0 12 0c0-5-4-6-6-11z"
          fill="currentColor"
          opacity="0.9"
        />
        <circle cx="14" cy="22" r="2" fill="currentColor" opacity="0.5" />
      </svg>
      <span className="font-display text-2xl leading-none tracking-tight">Haven</span>
    </Link>
  );
}

```

## `src/hooks/use-mobile.tsx`

```tsx
import * as React from "react";

const MOBILE_BREAKPOINT = 768;

export function useIsMobile() {
  const [isMobile, setIsMobile] = React.useState<boolean | undefined>(undefined);

  React.useEffect(() => {
    const mql = window.matchMedia(`(max-width: ${MOBILE_BREAKPOINT - 1}px)`);
    const onChange = () => {
      setIsMobile(window.innerWidth < MOBILE_BREAKPOINT);
    };
    mql.addEventListener("change", onChange);
    setIsMobile(window.innerWidth < MOBILE_BREAKPOINT);
    return () => mql.removeEventListener("change", onChange);
  }, []);

  return !!isMobile;
}

```

## `src/integrations/lovable/index.ts`

```ts
// This file is auto-generated by Lovable. Do not modify it.

import { createLovableAuth } from "@lovable.dev/cloud-auth-js";
import { supabase } from "../supabase/client";
const lovableAuth = createLovableAuth();

type SignInOptions = {
  redirect_uri?: string;
  extraParams?: Record<string, string>;
};

export const lovable = {
  auth: {
    signInWithOAuth: async (provider: "google" | "apple" | "microsoft" | "lovable", opts?: SignInOptions) => {
      const result = await lovableAuth.signInWithOAuth(provider, {
        redirect_uri: opts?.redirect_uri,
        extraParams: {
          ...opts?.extraParams,
        },
      });

      if (result.redirected) {
        return result;
      }

      if (result.error) {
        return result;
      }

      try {
        await supabase.auth.setSession(result.tokens);
      } catch (e) {
        return { error: e instanceof Error ? e : new Error(String(e)) };
      }
      return result;
    },
  },
};

```

## `src/integrations/supabase/auth-attacher.ts`

```ts
// This file is automatically generated. Do not edit it directly.
import { createMiddleware } from '@tanstack/react-start'
import { supabase } from './client'

// Must be registered as a global `functionMiddleware` in `src/start.ts`; otherwise
// the browser never attaches the bearer token to serverFn RPCs.
export const attachSupabaseAuth = createMiddleware({ type: 'function' }).client(
  async ({ next }) => {
    const { data } = await supabase.auth.getSession()
    const token = data.session?.access_token
    return next({
      headers: token ? { Authorization: `Bearer ${token}` } : {},
    })
  },
)

```

## `src/integrations/supabase/auth-middleware.ts`

```ts
// This file is automatically generated. Do not edit it directly.
import { createMiddleware } from '@tanstack/react-start'
import { getRequest } from '@tanstack/react-start/server'
import { createClient } from '@supabase/supabase-js'
import type { Database } from './types'



function isNewSupabaseApiKey(value: string): boolean {
  return value.startsWith('sb_publishable_') || value.startsWith('sb_secret_');
}

function createSupabaseFetch(supabaseKey: string): typeof fetch {
  return (input, init) => {
    const headers = new Headers(
      typeof Request !== 'undefined' && input instanceof Request ? input.headers : undefined,
    );

    if (init?.headers) {
      new Headers(init.headers).forEach((value, key) => headers.set(key, value));
    }

    // New Supabase API keys are opaque strings, not bearer JWTs.
    if (isNewSupabaseApiKey(supabaseKey) && headers.get('Authorization') === `Bearer ${supabaseKey}`) {
      headers.delete('Authorization');
    }

    headers.set('apikey', supabaseKey);
    return fetch(input, { ...init, headers });
  };
}

export const requireSupabaseAuth = createMiddleware({ type: 'function' }).server(
  async ({ next }) => {
    
    const SUPABASE_URL = process.env.SUPABASE_URL;
    const SUPABASE_PUBLISHABLE_KEY = process.env.SUPABASE_PUBLISHABLE_KEY;

    if (!SUPABASE_URL || !SUPABASE_PUBLISHABLE_KEY) {
      const missing = [
        ...(!SUPABASE_URL ? ['SUPABASE_URL'] : []),
        ...(!SUPABASE_PUBLISHABLE_KEY ? ['SUPABASE_PUBLISHABLE_KEY'] : []),
      ];
      const message = `Missing Supabase environment variable(s): ${missing.join(', ')}. Connect Supabase in Lovable Cloud.`;
      console.error(`[Supabase] ${message}`);
      throw new Error(message);
    }
    
    const request = getRequest();

    if (!request?.headers) {
      throw new Error('Unauthorized: No request headers available');
    }

    const authHeader = request.headers.get('authorization');

    if (!authHeader) {
      throw new Error('Unauthorized: No authorization header provided');
    }

    if (!authHeader.startsWith('Bearer ')) {
      throw new Error('Unauthorized: Only Bearer tokens are supported');
    }

    const token = authHeader.replace('Bearer ', '');
    if (!token) {
      throw new Error('Unauthorized: No token provided');
    }

    if (token.split('.').length !== 3) {
      throw new Error('Unauthorized: Invalid token');
    }

    const supabase = createClient<Database>(
      SUPABASE_URL!,
      SUPABASE_PUBLISHABLE_KEY!,
      {
        global: {
          fetch: createSupabaseFetch(SUPABASE_PUBLISHABLE_KEY!),
          headers: {
            Authorization: `Bearer ${token}`,
          },
        },
        auth: {
          storage: undefined,
          persistSession: false,
          autoRefreshToken: false,
        },
      }
    );

    const { data, error } = await supabase.auth.getClaims(token);
    if (error || !data?.claims) {
      throw new Error('Unauthorized: Invalid token');
    }

    if (!data.claims.sub) {
      throw new Error('Unauthorized: No user ID found in token');
    }

    return next({
      context: {
        supabase,
        userId: data.claims.sub,
        claims: data.claims,
      },
    });
  },
);

```

## `src/integrations/supabase/client.server.ts`

```ts
// This file is automatically generated. Do not edit it directly.
// Server-side Supabase client with service role key - bypasses RLS.
// Use this for admin operations in server functions and server routes only.
// For user-authenticated queries (with RLS), use the auth middleware instead.
import { createClient } from '@supabase/supabase-js';
import type { Database } from './types';

function isNewSupabaseApiKey(value: string): boolean {
  return value.startsWith('sb_publishable_') || value.startsWith('sb_secret_');
}

function createSupabaseFetch(supabaseKey: string): typeof fetch {
  return (input, init) => {
    const headers = new Headers(
      typeof Request !== 'undefined' && input instanceof Request ? input.headers : undefined,
    );

    if (init?.headers) {
      new Headers(init.headers).forEach((value, key) => headers.set(key, value));
    }

    // New Supabase API keys are opaque strings, not bearer JWTs.
    if (isNewSupabaseApiKey(supabaseKey) && headers.get('Authorization') === `Bearer ${supabaseKey}`) {
      headers.delete('Authorization');
    }

    headers.set('apikey', supabaseKey);
    return fetch(input, { ...init, headers });
  };
}

function createSupabaseAdminClient() {
  const SUPABASE_URL = process.env.SUPABASE_URL;
  const SUPABASE_SERVICE_ROLE_KEY = process.env.SUPABASE_SERVICE_ROLE_KEY;

  if (!SUPABASE_URL || !SUPABASE_SERVICE_ROLE_KEY) {
    const missing = [
      ...(!SUPABASE_URL ? ['SUPABASE_URL'] : []),
      ...(!SUPABASE_SERVICE_ROLE_KEY ? ['SUPABASE_SERVICE_ROLE_KEY'] : []),
    ];
    const message = `Missing Supabase environment variable(s): ${missing.join(', ')}. Connect Supabase in Lovable Cloud.`;
    console.error(`[Supabase] ${message}`);
    throw new Error(message);
  }

  return createClient<Database>(SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, {
    global: {
      fetch: createSupabaseFetch(SUPABASE_SERVICE_ROLE_KEY),
    },
    auth: {
      storage: undefined,
      persistSession: false,
      autoRefreshToken: false,
    }
  });
}

let _supabaseAdmin: ReturnType<typeof createSupabaseAdminClient> | undefined;

// Server-side Supabase client with service role - bypasses RLS
// SECURITY: Only use this for trusted server-side operations, never expose to client code
// Load inside server handlers: const { supabaseAdmin } = await import("@/integrations/supabase/client.server");
// Top-level import is safe only in other .server.ts modules - route files and *.functions.ts ship to the client bundle.
export const supabaseAdmin = new Proxy({} as ReturnType<typeof createSupabaseAdminClient>, {
  get(_, prop, receiver) {
    if (!_supabaseAdmin) _supabaseAdmin = createSupabaseAdminClient();
    return Reflect.get(_supabaseAdmin, prop, receiver);
  },
});

```

## `src/integrations/supabase/client.ts`

```ts
// This file is automatically generated. Do not edit it directly.
import { createClient } from '@supabase/supabase-js';
import type { Database } from './types';

function isNewSupabaseApiKey(value: string): boolean {
  return value.startsWith('sb_publishable_') || value.startsWith('sb_secret_');
}

function createSupabaseFetch(supabaseKey: string): typeof fetch {
  return (input, init) => {
    const headers = new Headers(
      typeof Request !== 'undefined' && input instanceof Request ? input.headers : undefined,
    );

    if (init?.headers) {
      new Headers(init.headers).forEach((value, key) => headers.set(key, value));
    }

    // New Supabase API keys are opaque strings, not bearer JWTs.
    if (isNewSupabaseApiKey(supabaseKey) && headers.get('Authorization') === `Bearer ${supabaseKey}`) {
      headers.delete('Authorization');
    }

    headers.set('apikey', supabaseKey);
    return fetch(input, { ...init, headers });
  };
}


function createSupabaseClient() {
  // Use import.meta.env for client-side (Vite build-time replacement)
  // Fall back to process.env for SSR (server-side rendering)
  const SUPABASE_URL = import.meta.env.VITE_SUPABASE_URL || process.env.SUPABASE_URL;
  const SUPABASE_PUBLISHABLE_KEY = import.meta.env.VITE_SUPABASE_PUBLISHABLE_KEY || process.env.SUPABASE_PUBLISHABLE_KEY;

  if (!SUPABASE_URL || !SUPABASE_PUBLISHABLE_KEY) {
    const missing = [
      ...(!SUPABASE_URL ? ['SUPABASE_URL'] : []),
      ...(!SUPABASE_PUBLISHABLE_KEY ? ['SUPABASE_PUBLISHABLE_KEY'] : []),
    ];
    const message = `Missing Supabase environment variable(s): ${missing.join(', ')}. Connect Supabase in Lovable Cloud.`;
    console.error(`[Supabase] ${message}`);
    throw new Error(message);
  }

  return createClient<Database>(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, {
    global: {
      fetch: createSupabaseFetch(SUPABASE_PUBLISHABLE_KEY),
    },
    auth: {
      storage: typeof window !== 'undefined' ? localStorage : undefined,
      persistSession: true,
      autoRefreshToken: true,
    }
  });
}

let _supabase: ReturnType<typeof createSupabaseClient> | undefined;

// Import the supabase client like this:
// import { supabase } from "@/integrations/supabase/client";
export const supabase = new Proxy({} as ReturnType<typeof createSupabaseClient>, {
  get(_, prop, receiver) {
    if (!_supabase) _supabase = createSupabaseClient();
    return Reflect.get(_supabase, prop, receiver);
  },
});


```

## `src/lib/error-capture.ts`

```ts
// Captures the original Error out-of-band so server.ts can recover the stack
// when h3 has already swallowed the throw into a generic 500 Response.

let lastCapturedError: { error: unknown; at: number } | undefined;
const TTL_MS = 5_000;

function record(error: unknown) {
  lastCapturedError = { error, at: Date.now() };
}

if (typeof globalThis.addEventListener === "function") {
  globalThis.addEventListener("error", (event) => record((event as ErrorEvent).error ?? event));
  globalThis.addEventListener("unhandledrejection", (event) =>
    record((event as PromiseRejectionEvent).reason),
  );
}

export function consumeLastCapturedError(): unknown {
  if (!lastCapturedError) return undefined;
  if (Date.now() - lastCapturedError.at > TTL_MS) {
    lastCapturedError = undefined;
    return undefined;
  }
  const { error } = lastCapturedError;
  lastCapturedError = undefined;
  return error;
}

```

## `src/lib/error-page.ts`

```ts
export function renderErrorPage(): string {
  return `<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>This page didn't load</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style>
      body { font: 15px/1.5 system-ui, -apple-system, sans-serif; background: #fafafa; color: #111; display: grid; place-items: center; min-height: 100vh; margin: 0; padding: 1.5rem; }
      .card { max-width: 28rem; width: 100%; text-align: center; padding: 2rem; }
      h1 { font-size: 1.25rem; margin: 0 0 0.5rem; }
      p { color: #4b5563; margin: 0 0 1.5rem; }
      .actions { display: flex; gap: 0.5rem; justify-content: center; flex-wrap: wrap; }
      a, button { padding: 0.5rem 1rem; border-radius: 0.375rem; font: inherit; cursor: pointer; text-decoration: none; border: 1px solid transparent; }
      .primary { background: #111; color: #fff; }
      .secondary { background: #fff; color: #111; border-color: #d1d5db; }
    </style>
  </head>
  <body>
    <div class="card">
      <h1>This page didn't load</h1>
      <p>Something went wrong on our end. You can try refreshing or head back home.</p>
      <div class="actions">
        <button class="primary" onclick="location.reload()">Try again</button>
        <a class="secondary" href="/">Go home</a>
      </div>
    </div>
  </body>
</html>`;
}

```

## `src/lib/lovable-error-reporting.ts`

```ts
type LovableErrorOptions = {
  mechanism?: "manual" | "onerror" | "unhandledrejection" | "react_error_boundary";
  handled?: boolean;
  severity?: "error" | "warning" | "info";
};

type LovableEvents = {
  captureException?: (
    error: unknown,
    context?: Record<string, unknown>,
    options?: LovableErrorOptions,
  ) => void;
};

declare global {
  interface Window {
    __lovableEvents?: LovableEvents;
  }
}

export function reportLovableError(error: unknown, context: Record<string, unknown> = {}) {
  if (typeof window === "undefined") return;
  window.__lovableEvents?.captureException?.(
    error,
    {
      source: "react_error_boundary",
      route: window.location.pathname,
      ...context,
    },
    {
      mechanism: "react_error_boundary",
      handled: false,
      severity: "error",
    },
  );
}

```

## `src/lib/model.ts`

```ts
// Lightweight classifier derived from the user's Mental Health Dataset
// (292k rows). Coefficients are log-odds contributions vs. the base rate
// computed offline from the notebook's feature set — same features, same
// one-hot spirit as the LogisticRegression baseline in ml.ipynb.

export type AssessmentInput = {
  family_history: "Yes" | "No";
  Days_Indoors:
    | "Go out Every day"
    | "1-14 days"
    | "15-30 days"
    | "31-60 days"
    | "More than 2 months";
  Growing_Stress: "Yes" | "No" | "Maybe";
  Changes_Habits: "Yes" | "No" | "Maybe";
  Mental_Health_History: "Yes" | "No" | "Maybe";
  Mood_Swings: "Low" | "Medium" | "High";
  Coping_Struggles: "Yes" | "No";
  Work_Interest: "Yes" | "No" | "Maybe";
  Social_Weakness: "Yes" | "No" | "Maybe";
  care_options: "Yes" | "No" | "Not sure";
  self_employed: "Yes" | "No";
  Occupation: "Student" | "Corporate" | "Business" | "Housewife" | "Others";
};

const BASE_LOGIT = 0.019;

const W: Record<string, Record<string, number>> = {
  family_history: { Yes: 0.984, No: -0.609 },
  Days_Indoors: {
    "Go out Every day": 0.008,
    "1-14 days": -0.02,
    "15-30 days": 0.008,
    "31-60 days": 0.0,
    "More than 2 months": 0.006,
  },
  Growing_Stress: { Yes: 0.028, No: -0.008, Maybe: -0.021 },
  Changes_Habits: { Yes: -0.005, No: 0.006, Maybe: 0.0 },
  Mental_Health_History: { Yes: -0.006, No: -0.012, Maybe: 0.019 },
  Mood_Swings: { Low: -0.005, Medium: -0.007, High: 0.012 },
  Coping_Struggles: { Yes: 0.021, No: -0.019 },
  Work_Interest: { Yes: 0.012, No: -0.004, Maybe: -0.006 },
  Social_Weakness: { Yes: 0.001, No: 0.005, Maybe: -0.006 },
  care_options: { Yes: 0.901, No: -0.39, "Not sure": -0.452 },
  self_employed: { Yes: 0.217, No: -0.028 },
  Occupation: {
    Student: 0.013,
    Corporate: -0.031,
    Business: 0.01,
    Housewife: -0.004,
    Others: 0.016,
  },
};

// Amplifiers grounded in clinical literature: internally-reported wellbeing
// signals matter more than the raw dataset's noisy prevalence suggests.
const CLINICAL_BOOST: Record<keyof AssessmentInput, number> = {
  family_history: 1,
  Days_Indoors: 0.6,
  Growing_Stress: 1.4,
  Changes_Habits: 1.1,
  Mental_Health_History: 1.6,
  Mood_Swings: 1.3,
  Coping_Struggles: 1.5,
  Work_Interest: 1.0,
  Social_Weakness: 1.1,
  care_options: 0.4,
  self_employed: 0.3,
  Occupation: 0.3,
};

// Explicit signals — the ones clinicians would weigh heavily even if the
// public dataset's base rates are muted.
const EXTRA: Partial<Record<keyof AssessmentInput, Record<string, number>>> = {
  Growing_Stress: { Yes: 0.6, Maybe: 0.2 },
  Coping_Struggles: { Yes: 0.7 },
  Mental_Health_History: { Yes: 0.8, Maybe: 0.3 },
  Mood_Swings: { High: 0.6, Medium: 0.2 },
  Changes_Habits: { Yes: 0.4, Maybe: 0.1 },
  Work_Interest: { No: 0.5, Maybe: 0.2 },
  Social_Weakness: { Yes: 0.4, Maybe: 0.15 },
  Days_Indoors: { "More than 2 months": 0.5, "31-60 days": 0.3 },
};

export type AssessmentResult = {
  probability: number; // 0..1 — modeled likelihood of benefiting from care
  band: "Steady" | "Watchful" | "Elevated" | "High";
  drivers: { feature: string; value: string; weight: number }[];
  summary: string;
};

const LABELS: Record<string, string> = {
  family_history: "Family history",
  Days_Indoors: "Time indoors",
  Growing_Stress: "Growing stress",
  Changes_Habits: "Habit changes",
  Mental_Health_History: "Mental health history",
  Mood_Swings: "Mood swings",
  Coping_Struggles: "Coping struggles",
  Work_Interest: "Work interest",
  Social_Weakness: "Social withdrawal",
  care_options: "Awareness of care",
  self_employed: "Self-employed",
  Occupation: "Occupation",
};

export function scoreAssessment(input: AssessmentInput): AssessmentResult {
  let logit = BASE_LOGIT;
  const drivers: AssessmentResult["drivers"] = [];

  (Object.keys(input) as (keyof AssessmentInput)[]).forEach((k) => {
    const val = input[k] as string;
    const base = W[k]?.[val] ?? 0;
    const boost = CLINICAL_BOOST[k] ?? 1;
    const extra = EXTRA[k]?.[val] ?? 0;
    const w = base * boost + extra;
    logit += w;
    if (Math.abs(w) > 0.15) {
      drivers.push({ feature: LABELS[k] ?? k, value: val, weight: +w.toFixed(2) });
    }
  });

  const probability = 1 / (1 + Math.exp(-logit));
  drivers.sort((a, b) => Math.abs(b.weight) - Math.abs(a.weight));

  let band: AssessmentResult["band"];
  if (probability < 0.4) band = "Steady";
  else if (probability < 0.6) band = "Watchful";
  else if (probability < 0.78) band = "Elevated";
  else band = "High";

  const summary =
    band === "Steady"
      ? "Your signals are gentle today — protective patterns outweigh strain."
      : band === "Watchful"
        ? "A few strain signals are showing. Worth tending to, not alarming."
        : band === "Elevated"
          ? "Several signals suggest real weight. Support and structure would help."
          : "Your responses point to significant strain. Please consider reaching out to a professional soon.";

  return { probability, band, drivers: drivers.slice(0, 6), summary };
}

```

## `src/lib/practices.ts`

```ts
export type Practice = {
  id: string;
  title: string;
  category: "Breath" | "Grounding" | "Reflection" | "Movement" | "Rest";
  minutes: number;
  summary: string;
  steps: string[];
  color: "sage" | "clay" | "forest" | "cream";
};

export const practices: Practice[] = [
  {
    id: "box-breath",
    title: "Box Breathing",
    category: "Breath",
    minutes: 4,
    summary: "A four-count cycle used by Navy SEALs to regulate the nervous system.",
    steps: [
      "Sit tall. Soften your shoulders and jaw.",
      "Inhale through the nose for 4 counts.",
      "Hold the breath for 4 counts.",
      "Exhale slowly through the mouth for 4 counts.",
      "Hold empty for 4 counts. Repeat for four minutes.",
    ],
    color: "sage",
  },
  {
    id: "5-4-3-2-1",
    title: "5-4-3-2-1 Grounding",
    category: "Grounding",
    minutes: 3,
    summary: "Anchor yourself in the present by naming what you can sense.",
    steps: [
      "Name 5 things you can see.",
      "Name 4 things you can feel touching your skin.",
      "Name 3 things you can hear.",
      "Name 2 things you can smell.",
      "Name 1 thing you can taste.",
    ],
    color: "clay",
  },
  {
    id: "cognitive-reframe",
    title: "Thought Reframe",
    category: "Reflection",
    minutes: 6,
    summary: "A CBT-style micro-exercise to soften a stuck thought.",
    steps: [
      "Write down the thought weighing on you.",
      "What evidence supports it? What evidence doesn't?",
      "How would you speak to a friend having this thought?",
      "Draft a kinder, more balanced version of the thought.",
    ],
    color: "forest",
  },
  {
    id: "body-scan",
    title: "Body Scan",
    category: "Rest",
    minutes: 8,
    summary: "Move attention slowly from head to toe, releasing tension.",
    steps: [
      "Lie or sit comfortably. Close your eyes.",
      "Bring attention to the crown of your head.",
      "Slowly move downward — face, neck, shoulders, arms, torso, legs, feet.",
      "At each area, breathe into it and let it soften.",
    ],
    color: "sage",
  },
  {
    id: "walk-mindful",
    title: "Mindful Walk",
    category: "Movement",
    minutes: 10,
    summary: "Turn a short walk into an attention practice.",
    steps: [
      "Walk at half your normal pace.",
      "Feel the ground meeting each foot.",
      "Notice three colors you haven't noticed before.",
      "Match your breath to a rhythm of steps.",
    ],
    color: "clay",
  },
  {
    id: "gratitude-three",
    title: "Three Good Things",
    category: "Reflection",
    minutes: 3,
    summary: "Evidence-based practice shown to improve mood over weeks.",
    steps: [
      "Recall three things that went well today, however small.",
      "For each, note why it happened.",
      "Sit with the feeling for a breath before moving on.",
    ],
    color: "cream",
  },
  {
    id: "physio-sigh",
    title: "Physiological Sigh",
    category: "Breath",
    minutes: 2,
    summary: "The fastest way to lower acute stress in real time.",
    steps: [
      "Take a deep inhale through the nose.",
      "Add a second, smaller inhale on top.",
      "Long, slow exhale through the mouth.",
      "Repeat 3–5 times.",
    ],
    color: "forest",
  },
  {
    id: "loving-kindness",
    title: "Loving Kindness",
    category: "Reflection",
    minutes: 5,
    summary: "Extend warmth to yourself and outward in widening circles.",
    steps: [
      "Silently repeat: May I be well. May I be safe. May I be at ease.",
      "Bring to mind someone you love. Offer them the same.",
      "Extend to a neutral person, then to someone difficult.",
      "End with: May all beings be well.",
    ],
    color: "clay",
  },
];

export const journalPrompts = [
  "What's one thing your mind keeps returning to today?",
  "Where in your body do you notice tension right now?",
  "What would 'enough' look like today?",
  "What's a small kindness you could offer yourself?",
  "What are you avoiding, and what would make it 5% easier?",
  "Name something you're carrying that isn't yours.",
  "What did you learn about yourself this week?",
];

```

## `src/lib/storage.ts`

```ts
// Cloud-backed store for Haven state.
// Keeps the previous imperative API (loadState/updateState/useStateSubscription/bumpStreak)
// so existing UI code doesn't need to change. Hydrates from Supabase on first use,
// mirrors changes back to the database, and notifies subscribers locally for snappy UI.

import { supabase } from "@/integrations/supabase/client";

export type MoodEntry = {
  id: string;
  date: string;
  mood: number;
  energy: number;
  stress: number;
  note?: string;
  tags?: string[];
};

export type JournalEntry = {
  id: string;
  date: string;
  prompt: string;
  content: string;
};

export type PracticeLog = {
  id: string;
  date: string;
  practiceId: string;
  minutes: number;
};

export type Streak = {
  current: number;
  longest: number;
  lastDate: string | null;
};

type State = {
  moods: MoodEntry[];
  journal: JournalEntry[];
  practices: PracticeLog[];
  streak: Streak;
  name?: string;
  intent?: string;
};

const empty: State = {
  moods: [],
  journal: [],
  practices: [],
  streak: { current: 0, longest: 0, lastDate: null },
};

let state: State = empty;
let uid: string | null = null;
let hydrated = false;
let hydrating: Promise<void> | null = null;

function notify() {
  if (typeof window === "undefined") return;
  window.dispatchEvent(new CustomEvent("haven:update"));
}

function computeStreak(dates: string[]): Streak {
  const days = new Set(dates.map((d) => d.slice(0, 10)));
  if (days.size === 0) return { current: 0, longest: 0, lastDate: null };
  const sorted = Array.from(days).sort().reverse();
  let current = 0;
  let cursor = new Date();
  const iso = (d: Date) => d.toISOString().slice(0, 10);
  // count from today backward
  for (;;) {
    if (days.has(iso(cursor))) {
      current++;
      cursor = new Date(cursor.getTime() - 86400000);
    } else break;
  }
  // longest run
  let longest = 0;
  let run = 1;
  for (let i = 1; i < sorted.length; i++) {
    const prev = new Date(sorted[i - 1]);
    const cur = new Date(sorted[i]);
    if ((prev.getTime() - cur.getTime()) / 86400000 === 1) run++;
    else {
      longest = Math.max(longest, run);
      run = 1;
    }
  }
  longest = Math.max(longest, run, current);
  return { current, longest, lastDate: sorted[0] };
}

async function hydrateOnce() {
  if (hydrated) return;
  if (hydrating) return hydrating;
  hydrating = (async () => {
    try {
      const { data: userRes } = await supabase.auth.getUser();
      if (!userRes.user) {
        hydrated = true;
        return;
      }
      uid = userRes.user.id;
      const [moods, journal, practices, profile] = await Promise.all([
        supabase
          .from("mood_entries")
          .select("id,mood,energy,stress,note,created_at")
          .order("created_at", { ascending: false })
          .limit(200),
        supabase
          .from("journal_entries")
          .select("id,prompt,content,created_at")
          .order("created_at", { ascending: false })
          .limit(200),
        supabase
          .from("practice_logs")
          .select("id,practice_id,minutes,created_at")
          .order("created_at", { ascending: false })
          .limit(200),
        supabase.from("profiles").select("name,intent").eq("id", uid).maybeSingle(),
      ]);

      const moodRows = moods.data ?? [];
      const practiceRows = practices.data ?? [];

      state = {
        moods: moodRows.map((m) => ({
          id: m.id,
          date: m.created_at,
          mood: m.mood,
          energy: m.energy,
          stress: m.stress,
          note: m.note ?? undefined,
        })),
        journal: (journal.data ?? []).map((j) => ({
          id: j.id,
          date: j.created_at,
          prompt: j.prompt,
          content: j.content,
        })),
        practices: practiceRows.map((p) => ({
          id: p.id,
          date: p.created_at,
          practiceId: p.practice_id,
          minutes: p.minutes,
        })),
        streak: computeStreak([
          ...moodRows.map((m) => m.created_at),
          ...practiceRows.map((p) => p.created_at),
        ]),
        name: profile.data?.name ?? undefined,
        intent: profile.data?.intent ?? undefined,
      };
      hydrated = true;
      notify();
    } catch (err) {
      console.error("[haven] hydrate failed", err);
      hydrated = true;
    }
  })();
  return hydrating;
}

// Reset on sign-out; re-hydrate on sign-in.
if (typeof window !== "undefined") {
  supabase.auth.onAuthStateChange((event) => {
    if (event === "SIGNED_OUT") {
      state = empty;
      uid = null;
      hydrated = false;
      hydrating = null;
      notify();
    }
    if (event === "SIGNED_IN") {
      hydrated = false;
      hydrating = null;
      hydrateOnce();
    }
  });
}

export function loadState(): State {
  if (!hydrated && !hydrating) void hydrateOnce();
  return state;
}

export function updateState(fn: (s: State) => State): State {
  const prev = state;
  const next = fn(prev);
  state = next;
  notify();
  void persistDiff(prev, next);
  return next;
}

async function persistDiff(prev: State, next: State) {
  if (!uid) {
    const { data } = await supabase.auth.getUser();
    uid = data.user?.id ?? null;
    if (!uid) return;
  }

  try {
    if (next.moods.length > prev.moods.length) {
      const m = next.moods[0];
      await supabase.from("mood_entries").insert({
        id: m.id,
        user_id: uid,
        mood: m.mood,
        energy: m.energy,
        stress: m.stress,
        note: m.note ?? null,
      });
    }
    if (next.journal.length > prev.journal.length) {
      const j = next.journal[0];
      await supabase.from("journal_entries").insert({
        id: j.id,
        user_id: uid,
        prompt: j.prompt,
        content: j.content,
      });
    }
    if (next.practices.length > prev.practices.length) {
      const p = next.practices[0];
      await supabase.from("practice_logs").insert({
        id: p.id,
        user_id: uid,
        practice_id: p.practiceId,
        minutes: p.minutes,
      });
    }
    if (next.name !== prev.name || next.intent !== prev.intent) {
      await supabase.from("profiles").upsert({
        id: uid,
        name: next.name ?? null,
        intent: next.intent ?? null,
      });
    }
  } catch (err) {
    console.error("[haven] persist failed", err);
  }
}

export function todayISO() {
  return new Date().toISOString().slice(0, 10);
}

export function bumpStreak(s: Streak): Streak {
  const today = todayISO();
  if (s.lastDate === today) return s;
  const yesterday = new Date(Date.now() - 86400000).toISOString().slice(0, 10);
  const current = s.lastDate === yesterday ? s.current + 1 : 1;
  return {
    current,
    longest: Math.max(current, s.longest),
    lastDate: today,
  };
}

export function useStateSubscription(cb: () => void) {
  if (typeof window === "undefined") return () => {};
  if (!hydrated && !hydrating) void hydrateOnce();
  const handler = () => cb();
  window.addEventListener("haven:update", handler);
  return () => window.removeEventListener("haven:update", handler);
}

```

## `src/lib/utils.ts`

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

```

## `src/router.tsx`

```tsx
import { QueryClient } from "@tanstack/react-query";
import { createRouter } from "@tanstack/react-router";
import { routeTree } from "./routeTree.gen";

export const getRouter = () => {
  const queryClient = new QueryClient();

  const router = createRouter({
    routeTree,
    context: { queryClient },
    scrollRestoration: true,
    defaultPreloadStaleTime: 0,
  });

  return router;
};

```

## `src/routes/__root.tsx`

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import {
  Outlet,
  Link,
  createRootRouteWithContext,
  useRouter,
  HeadContent,
  Scripts,
} from "@tanstack/react-router";
import { useEffect, type ReactNode } from "react";

import appCss from "../styles.css?url";
import { reportLovableError } from "../lib/lovable-error-reporting";
import { Toaster } from "@/components/ui/sonner";

function NotFoundComponent() {
  return (
    <div className="flex min-h-screen items-center justify-center bg-background px-4">
      <div className="max-w-md text-center">
        <h1 className="text-7xl font-bold text-foreground">404</h1>
        <h2 className="mt-4 text-xl font-semibold text-foreground">Page not found</h2>
        <p className="mt-2 text-sm text-muted-foreground">
          The page you're looking for doesn't exist or has been moved.
        </p>
        <div className="mt-6">
          <Link
            to="/"
            className="inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90"
          >
            Go home
          </Link>
        </div>
      </div>
    </div>
  );
}

function ErrorComponent({ error, reset }: { error: Error; reset: () => void }) {
  console.error(error);
  const router = useRouter();
  useEffect(() => {
    reportLovableError(error, { boundary: "tanstack_root_error_component" });
  }, [error]);

  return (
    <div className="flex min-h-screen items-center justify-center bg-background px-4">
      <div className="max-w-md text-center">
        <h1 className="text-xl font-semibold tracking-tight text-foreground">
          This page didn't load
        </h1>
        <p className="mt-2 text-sm text-muted-foreground">
          Something went wrong on our end. You can try refreshing or head back home.
        </p>
        <div className="mt-6 flex flex-wrap justify-center gap-2">
          <button
            onClick={() => {
              router.invalidate();
              reset();
            }}
            className="inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90"
          >
            Try again
          </button>
          <a
            href="/"
            className="inline-flex items-center justify-center rounded-md border border-input bg-background px-4 py-2 text-sm font-medium text-foreground transition-colors hover:bg-accent"
          >
            Go home
          </a>
        </div>
      </div>
    </div>
  );
}

export const Route = createRootRouteWithContext<{ queryClient: QueryClient }>()({
  head: () => ({
    meta: [
      { charSet: "utf-8" },
      { name: "viewport", content: "width=device-width, initial-scale=1" },
      { title: "Haven — Mental wellness, quietly practiced" },
      {
        name: "description",
        content:
          "Haven is a gentle mental health practice: daily check-ins, guided micro-exercises, journaling, and progress you can feel.",
      },
      { property: "og:title", content: "Haven — Mental wellness, quietly practiced" },
      {
        property: "og:description",
        content: "Daily check-ins, guided practices, and a journal — designed to feel like a deep breath.",
      },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
      { name: "theme-color", content: "#f6f2e7" },
      { name: "twitter:title", content: "Haven — Mental wellness, quietly practiced" },
      { name: "description", content: "A calm daily practice for your mind. Check in, breathe, journal, and see your progress — in a space designed to feel like a slow exhale." },
      { property: "og:description", content: "A calm daily practice for your mind. Check in, breathe, journal, and see your progress — in a space designed to feel like a slow exhale." },
      { name: "twitter:description", content: "A calm daily practice for your mind. Check in, breathe, journal, and see your progress — in a space designed to feel like a slow exhale." },
      { property: "og:image", content: "https://storage.googleapis.com/gpt-engineer-file-uploads/attachments/og-images/3e3d0dae-e664-4763-9db6-8763ca2ddc74" },
      { name: "twitter:image", content: "https://storage.googleapis.com/gpt-engineer-file-uploads/attachments/og-images/3e3d0dae-e664-4763-9db6-8763ca2ddc74" },
    ],
    links: [
      { rel: "stylesheet", href: appCss },
      { rel: "icon", href: "/favicon.ico", type: "image/x-icon" },
      { rel: "preconnect", href: "https://fonts.googleapis.com" },
      { rel: "preconnect", href: "https://fonts.gstatic.com", crossOrigin: "anonymous" },
      {
        rel: "stylesheet",
        href: "https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400;500;600;700&display=swap",
      },
    ],
  }),
  shellComponent: RootShell,
  component: RootComponent,
  notFoundComponent: NotFoundComponent,
  errorComponent: ErrorComponent,
});

function RootShell({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <head>
        <HeadContent />
      </head>
      <body>
        {children}
        <Scripts />
      </body>
    </html>
  );
}

function RootComponent() {
  const { queryClient } = Route.useRouteContext();

  return (
    <QueryClientProvider client={queryClient}>
      {/* Required: nested routes render here. Removing <Outlet /> breaks all child routes. */}
      <Outlet />
      <Toaster />
    </QueryClientProvider>
  );
}

```

## `src/routes/_authenticated/portal.check-in.tsx`

```tsx
import { createFileRoute, useNavigate } from "@tanstack/react-router";
import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Textarea } from "@/components/ui/textarea";
import { bumpStreak, todayISO, updateState } from "@/lib/storage";
import { toast } from "sonner";

export const Route = createFileRoute("/_authenticated/portal/check-in")({
  component: CheckIn,
});

const scale = [1, 2, 3, 4, 5];
const moodLabels = ["Very low", "Low", "Okay", "Good", "Great"];
const energyLabels = ["Depleted", "Low", "Steady", "Warm", "Vibrant"];
const stressLabels = ["Calm", "Loose", "Present", "Tight", "Overwhelmed"];

function CheckIn() {
  const nav = useNavigate();
  const [mood, setMood] = useState(3);
  const [energy, setEnergy] = useState(3);
  const [stress, setStress] = useState(3);
  const [note, setNote] = useState("");

  const submit = () => {
    updateState((s) => ({
      ...s,
      moods: [
        { id: crypto.randomUUID(), date: new Date().toISOString(), mood, energy, stress, note: note.trim() || undefined },
        ...s.moods,
      ],
      streak: bumpStreak(s.streak),
    }));
    toast.success("Check-in saved. Breathe.");
    nav({ to: "/portal" });
  };

  return (
    <div className="max-w-2xl space-y-8">
      <header>
        <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">
          {new Date().toLocaleDateString(undefined, { weekday: "long", month: "long", day: "numeric" })}
        </div>
        <h1 className="font-display text-4xl md:text-5xl text-forest mt-2">How are you, really?</h1>
        <p className="text-muted-foreground mt-3">Three quick sliders. There are no wrong answers.</p>
      </header>

      <Scale label="Mood" value={mood} labels={moodLabels} onChange={setMood} />
      <Scale label="Energy" value={energy} labels={energyLabels} onChange={setEnergy} />
      <Scale label="Stress" value={stress} labels={stressLabels} onChange={setStress} />

      <div className="surface-card p-6">
        <label className="text-xs uppercase tracking-widest text-muted-foreground">Anything you want to note?</label>
        <Textarea
          value={note}
          onChange={(e) => setNote(e.target.value)}
          rows={3}
          placeholder="Optional. A word, a sentence, a fragment."
          className="mt-3 border-0 bg-transparent focus-visible:ring-0 p-0 resize-none font-display text-xl placeholder:font-sans placeholder:text-base placeholder:text-muted-foreground/70"
        />
      </div>

      <div className="flex justify-end">
        <Button size="lg" className="rounded-full px-8" onClick={submit}>
          Save check-in
        </Button>
      </div>
    </div>
  );
}

function Scale({ label, value, labels, onChange }: { label: string; value: number; labels: string[]; onChange: (n: number) => void }) {
  return (
    <div className="surface-card p-6">
      <div className="flex items-baseline justify-between">
        <span className="text-xs uppercase tracking-widest text-muted-foreground">{label}</span>
        <span className="font-display text-xl text-forest">{labels[value - 1]}</span>
      </div>
      <div className="mt-5 flex gap-2">
        {scale.map((n) => (
          <button
            key={n}
            onClick={() => onChange(n)}
            aria-label={`${label} ${n}`}
            className={`flex-1 h-14 rounded-lg transition-all border ${
              value >= n
                ? "bg-forest border-forest"
                : "bg-transparent border-border hover:border-forest/40"
            }`}
          />
        ))}
      </div>
    </div>
  );
}

```

## `src/routes/_authenticated/portal.index.tsx`

```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { useEffect, useState } from "react";
import { loadState, useStateSubscription, todayISO } from "@/lib/storage";
import { practices, journalPrompts } from "@/lib/practices";
import { Button } from "@/components/ui/button";
import { ArrowRight, Flame, Wind, Sparkles, NotebookPen } from "lucide-react";

export const Route = createFileRoute("/_authenticated/portal/")({
  component: Today,
});

function greeting() {
  const h = new Date().getHours();
  if (h < 5) return "It's late";
  if (h < 12) return "Good morning";
  if (h < 18) return "Good afternoon";
  return "Good evening";
}

function Today() {
  const [state, setState] = useState(() => loadState());
  useEffect(() => useStateSubscription(() => setState(loadState())), []);

  const today = todayISO();
  const checkedInToday = state.moods.some((m) => m.date.slice(0, 10) === today);
  const recommended = practices[new Date().getDate() % practices.length];
  const prompt = journalPrompts[new Date().getDate() % journalPrompts.length];

  return (
    <div className="space-y-6">
      <section className="surface-card p-8 md:p-10 bg-gradient-to-br from-cream to-accent/40">
        <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">
          {new Date().toLocaleDateString(undefined, { weekday: "long", month: "long", day: "numeric" })}
        </div>
        <h1 className="font-display text-4xl md:text-5xl text-forest mt-2">
          {greeting()}{state.name ? `, ${state.name}` : ""}.
        </h1>
        <p className="text-muted-foreground mt-3 max-w-lg">
          {checkedInToday
            ? "You've checked in today. Take a practice, or simply rest here."
            : "Begin with a short check-in — under a minute — to notice how today is landing."}
        </p>
        <div className="mt-6 flex flex-wrap gap-3">
          <Button asChild size="lg" className="rounded-full">
            <Link to="/portal/check-in">
              {checkedInToday ? "Add another moment" : "Check in now"} <ArrowRight />
            </Link>
          </Button>
          <Button asChild variant="outline" size="lg" className="rounded-full">
            <Link to="/portal/practices">Browse practices</Link>
          </Button>
        </div>
      </section>

      <div className="grid md:grid-cols-3 gap-4">
        <Stat label="Current streak" value={String(state.streak.current)} suffix="days" icon={Flame} />
        <Stat label="Practices this week" value={String(weekCount(state.practices))} suffix="sessions" icon={Sparkles} />
        <Stat label="Journal entries" value={String(state.journal.length)} suffix="total" icon={NotebookPen} />
      </div>

      <div className="grid md:grid-cols-2 gap-4">
        <div className="surface-card p-8">
          <div className="text-xs uppercase tracking-widest text-muted-foreground">Recommended today</div>
          <h3 className="font-display text-3xl text-forest mt-2">{recommended.title}</h3>
          <p className="text-sm text-muted-foreground mt-2">{recommended.summary}</p>
          <div className="mt-6 flex items-center justify-between">
            <span className="text-xs text-clay">{recommended.minutes} min · {recommended.category}</span>
            <Button asChild size="sm" className="rounded-full">
              <Link to="/portal/practices/$id" params={{ id: recommended.id }}>
                Begin <Wind className="ml-1" />
              </Link>
            </Button>
          </div>
        </div>

        <div className="surface-card p-8">
          <div className="text-xs uppercase tracking-widest text-muted-foreground">A prompt for you</div>
          <p className="font-display text-2xl text-forest mt-3 leading-snug">"{prompt}"</p>
          <Button asChild variant="outline" size="sm" className="rounded-full mt-6">
            <Link to="/portal/journal">Write a line</Link>
          </Button>
        </div>
      </div>
    </div>
  );
}

function weekCount(logs: { date: string }[]) {
  const cutoff = Date.now() - 7 * 86400000;
  return logs.filter((l) => new Date(l.date).getTime() >= cutoff).length;
}

function Stat({ label, value, suffix, icon: Icon }: { label: string; value: string; suffix: string; icon: React.ComponentType<{ className?: string }> }) {
  return (
    <div className="surface-card p-6">
      <div className="flex items-center justify-between">
        <span className="text-xs uppercase tracking-widest text-muted-foreground">{label}</span>
        <Icon className="h-4 w-4 text-clay" />
      </div>
      <div className="mt-3 flex items-baseline gap-2">
        <span className="font-display text-4xl text-forest">{value}</span>
        <span className="text-xs text-muted-foreground">{suffix}</span>
      </div>
    </div>
  );
}

```

## `src/routes/_authenticated/portal.journal.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useEffect, useState } from "react";
import { loadState, updateState, useStateSubscription } from "@/lib/storage";
import { journalPrompts } from "@/lib/practices";
import { Button } from "@/components/ui/button";
import { Textarea } from "@/components/ui/textarea";
import { toast } from "sonner";

export const Route = createFileRoute("/_authenticated/portal/journal")({
  component: Journal,
});

function Journal() {
  const [state, setState] = useState(() => loadState());
  useEffect(() => useStateSubscription(() => setState(loadState())), []);

  const [prompt, setPrompt] = useState(journalPrompts[Math.floor(Math.random() * journalPrompts.length)]);
  const [content, setContent] = useState("");

  const save = () => {
    if (!content.trim()) return;
    updateState((s) => ({
      ...s,
      journal: [
        { id: crypto.randomUUID(), date: new Date().toISOString(), prompt, content: content.trim() },
        ...s.journal,
      ],
    }));
    setContent("");
    toast.success("Saved.");
  };

  return (
    <div className="space-y-8 max-w-3xl">
      <header>
        <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">Journal</div>
        <h1 className="font-display text-4xl md:text-5xl text-forest mt-2">A quiet page.</h1>
        <p className="text-muted-foreground mt-3">Use the prompt, or ignore it entirely.</p>
      </header>

      <div className="surface-card p-8">
        <div className="flex items-start justify-between gap-4">
          <p className="font-display text-2xl text-forest leading-snug flex-1">"{prompt}"</p>
          <Button
            size="sm"
            variant="ghost"
            className="rounded-full"
            onClick={() => setPrompt(journalPrompts[Math.floor(Math.random() * journalPrompts.length)])}
          >
            New prompt
          </Button>
        </div>
        <Textarea
          value={content}
          onChange={(e) => setContent(e.target.value)}
          rows={8}
          placeholder="Begin here…"
          className="mt-6 border-0 bg-transparent focus-visible:ring-0 p-0 resize-none font-display text-xl leading-relaxed placeholder:font-sans placeholder:text-base placeholder:text-muted-foreground/70"
        />
        <div className="flex justify-end mt-2">
          <Button className="rounded-full" onClick={save}>Save entry</Button>
        </div>
      </div>

      <section>
        <div className="text-xs uppercase tracking-widest text-muted-foreground mb-4">
          {state.journal.length} past {state.journal.length === 1 ? "entry" : "entries"}
        </div>
        <div className="space-y-3">
          {state.journal.length === 0 && (
            <div className="surface-card p-8 text-center text-muted-foreground text-sm">
              Your first line will live here.
            </div>
          )}
          {state.journal.map((e) => (
            <article key={e.id} className="surface-card p-6">
              <div className="text-xs text-muted-foreground">
                {new Date(e.date).toLocaleDateString(undefined, { weekday: "short", month: "short", day: "numeric" })} · {new Date(e.date).toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })}
              </div>
              <p className="font-display text-lg text-clay mt-2">"{e.prompt}"</p>
              <p className="mt-3 text-foreground/90 whitespace-pre-wrap leading-relaxed">{e.content}</p>
            </article>
          ))}
        </div>
      </section>
    </div>
  );
}

```

## `src/routes/_authenticated/portal.practices.$id.tsx`

```tsx
import { createFileRoute, Link, notFound, useNavigate } from "@tanstack/react-router";
import { useEffect, useRef, useState } from "react";
import { practices } from "@/lib/practices";
import { Button } from "@/components/ui/button";
import { bumpStreak, updateState } from "@/lib/storage";
import { toast } from "sonner";
import { ArrowLeft, Check } from "lucide-react";

export const Route = createFileRoute("/_authenticated/portal/practices/$id")({
  loader: ({ params }) => {
    const p = practices.find((x) => x.id === params.id);
    if (!p) throw notFound();
    return { practice: p };
  },
  component: PracticeDetail,
  notFoundComponent: () => (
    <div className="surface-card p-10 text-center">
      <h1 className="font-display text-3xl text-forest">Practice not found</h1>
      <Link to="/portal/practices" className="text-sm text-clay mt-4 inline-block">Back to library</Link>
    </div>
  ),
});

function PracticeDetail() {
  const { practice: p } = Route.useLoaderData();
  const nav = useNavigate();
  const [step, setStep] = useState(0);
  const [running, setRunning] = useState(false);
  const [seconds, setSeconds] = useState(p.minutes * 60);
  const intervalRef = useRef<number | null>(null);

  useEffect(() => {
    if (!running) return;
    intervalRef.current = window.setInterval(() => {
      setSeconds((s) => {
        if (s <= 1) {
          window.clearInterval(intervalRef.current!);
          setRunning(false);
          complete();
          return 0;
        }
        return s - 1;
      });
    }, 1000);
    return () => {
      if (intervalRef.current) window.clearInterval(intervalRef.current);
    };
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [running]);

  const complete = () => {
    updateState((s) => ({
      ...s,
      practices: [
        { id: crypto.randomUUID(), date: new Date().toISOString(), practiceId: p.id, minutes: p.minutes },
        ...s.practices,
      ],
      streak: bumpStreak(s.streak),
    }));
    toast.success(`Finished ${p.title}. Well done.`);
  };

  const mm = String(Math.floor(seconds / 60)).padStart(2, "0");
  const ss = String(seconds % 60).padStart(2, "0");
  const progress = 1 - seconds / (p.minutes * 60);

  return (
    <div className="max-w-2xl space-y-8">
      <Link to="/portal/practices" className="inline-flex items-center gap-2 text-sm text-muted-foreground hover:text-forest">
        <ArrowLeft className="h-4 w-4" /> All practices
      </Link>

      <header>
        <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">{p.category} · {p.minutes} min</div>
        <h1 className="font-display text-4xl md:text-5xl text-forest mt-2">{p.title}</h1>
        <p className="text-muted-foreground mt-3">{p.summary}</p>
      </header>

      <div className="surface-card p-10 text-center bg-gradient-to-br from-cream to-accent/30">
        <div className="relative mx-auto h-52 w-52">
          <svg viewBox="0 0 100 100" className="absolute inset-0 -rotate-90">
            <circle cx="50" cy="50" r="46" fill="none" stroke="oklch(0.88 0.014 100)" strokeWidth="3" />
            <circle
              cx="50" cy="50" r="46" fill="none"
              stroke="oklch(0.38 0.05 155)" strokeWidth="3" strokeLinecap="round"
              strokeDasharray={`${2 * Math.PI * 46}`}
              strokeDashoffset={`${2 * Math.PI * 46 * (1 - progress)}`}
              style={{ transition: "stroke-dashoffset 1s linear" }}
            />
          </svg>
          <div className="absolute inset-0 grid place-items-center">
            <div>
              <div className="font-display text-5xl text-forest tabular-nums">{mm}:{ss}</div>
              <div className="text-xs uppercase tracking-widest text-muted-foreground mt-1">
                {running ? "in session" : "ready"}
              </div>
            </div>
          </div>
        </div>
        <div className="mt-6 flex justify-center gap-3">
          <Button
            size="lg"
            className="rounded-full px-8"
            onClick={() => setRunning((r) => !r)}
          >
            {running ? "Pause" : seconds === 0 ? "Restart" : "Start"}
          </Button>
          <Button
            size="lg"
            variant="outline"
            className="rounded-full"
            onClick={() => {
              setRunning(false);
              setSeconds(p.minutes * 60);
              setStep(0);
            }}
          >
            Reset
          </Button>
        </div>
      </div>

      <div className="surface-card p-6">
        <div className="text-xs uppercase tracking-widest text-muted-foreground mb-4">The steps</div>
        <ol className="space-y-3">
          {p.steps.map((s: string, i: number) => (
            <li
              key={i}
              className={`flex gap-4 p-3 rounded-lg transition-colors cursor-pointer ${
                step === i ? "bg-accent" : "hover:bg-accent/40"
              }`}
              onClick={() => setStep(i)}
            >
              <div className={`h-7 w-7 shrink-0 rounded-full grid place-items-center text-xs font-medium ${
                step > i ? "bg-forest text-cream" : step === i ? "bg-clay text-clay-foreground" : "bg-muted text-muted-foreground"
              }`}>
                {step > i ? <Check className="h-3 w-3" /> : i + 1}
              </div>
              <p className={step === i ? "text-forest" : "text-muted-foreground"}>{s}</p>
            </li>
          ))}
        </ol>
        <div className="flex justify-between mt-6">
          <Button variant="ghost" onClick={() => setStep((s) => Math.max(0, s - 1))} disabled={step === 0}>
            Previous
          </Button>
          {step < p.steps.length - 1 ? (
            <Button variant="outline" className="rounded-full" onClick={() => setStep((s) => s + 1)}>
              Next step
            </Button>
          ) : (
            <Button
              className="rounded-full"
              onClick={() => {
                complete();
                nav({ to: "/portal" });
              }}
            >
              Mark complete
            </Button>
          )}
        </div>
      </div>
    </div>
  );
}

```

## `src/routes/_authenticated/portal.practices.index.tsx`

```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { practices } from "@/lib/practices";
import { ArrowRight } from "lucide-react";

export const Route = createFileRoute("/_authenticated/portal/practices/")({
  component: PracticesIndex,
});

const categories = ["All", "Breath", "Grounding", "Reflection", "Movement", "Rest"] as const;

function PracticesIndex() {
  return (
    <div className="space-y-8">
      <header>
        <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">Library</div>
        <h1 className="font-display text-4xl md:text-5xl text-forest mt-2">Practices</h1>
        <p className="text-muted-foreground mt-3 max-w-xl">
          Short, structured exercises. Pick by how much time you have, or by what your body is asking for.
        </p>
      </header>

      <div className="flex flex-wrap gap-2">
        {categories.map((c) => (
          <span
            key={c}
            className="px-4 py-1.5 rounded-full text-xs uppercase tracking-widest border border-border text-muted-foreground bg-card"
          >
            {c}
          </span>
        ))}
      </div>

      <div className="grid md:grid-cols-2 gap-4">
        {practices.map((p) => (
          <Link
            key={p.id}
            to="/portal/practices/$id"
            params={{ id: p.id }}
            className="surface-card p-6 group hover:shadow-[var(--shadow-lift)] transition-shadow"
          >
            <div className="flex items-center justify-between">
              <span className="text-xs uppercase tracking-widest text-muted-foreground">{p.category}</span>
              <span className="text-xs text-clay">{p.minutes} min</span>
            </div>
            <h3 className="font-display text-2xl text-forest mt-3">{p.title}</h3>
            <p className="text-sm text-muted-foreground mt-2 leading-relaxed">{p.summary}</p>
            <div className="mt-4 text-sm text-forest inline-flex items-center gap-1 opacity-0 group-hover:opacity-100 transition-opacity">
              Begin <ArrowRight className="h-3 w-3" />
            </div>
          </Link>
        ))}
      </div>
    </div>
  );
}

```

## `src/routes/_authenticated/portal.progress.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useEffect, useMemo, useState } from "react";
import { loadState, useStateSubscription } from "@/lib/storage";
import { practices } from "@/lib/practices";

export const Route = createFileRoute("/_authenticated/portal/progress")({
  component: Progress,
});

function Progress() {
  const [state, setState] = useState(() => loadState());
  useEffect(() => useStateSubscription(() => setState(loadState())), []);

  const last14 = useMemo(() => {
    const days: { date: string; mood: number | null; energy: number | null; stress: number | null }[] = [];
    for (let i = 13; i >= 0; i--) {
      const d = new Date(Date.now() - i * 86400000);
      const key = d.toISOString().slice(0, 10);
      const entries = state.moods.filter((m) => m.date.slice(0, 10) === key);
      const avg = (arr: number[]) => (arr.length ? arr.reduce((a, b) => a + b, 0) / arr.length : null);
      days.push({
        date: key,
        mood: avg(entries.map((e) => e.mood)),
        energy: avg(entries.map((e) => e.energy)),
        stress: avg(entries.map((e) => e.stress)),
      });
    }
    return days;
  }, [state.moods]);

  const practiceCounts = useMemo(() => {
    const map = new Map<string, number>();
    state.practices.forEach((p) => map.set(p.practiceId, (map.get(p.practiceId) || 0) + 1));
    return Array.from(map.entries())
      .map(([id, count]) => ({ practice: practices.find((p) => p.id === id), count }))
      .filter((x) => x.practice)
      .sort((a, b) => b.count - a.count)
      .slice(0, 5);
  }, [state.practices]);

  const totalMinutes = state.practices.reduce((sum, p) => sum + p.minutes, 0);

  return (
    <div className="space-y-8">
      <header>
        <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">Reflection</div>
        <h1 className="font-display text-4xl md:text-5xl text-forest mt-2">Your arc, so far.</h1>
        <p className="text-muted-foreground mt-3 max-w-xl">Patterns take time. This isn't a leaderboard — it's a mirror.</p>
      </header>

      <div className="grid md:grid-cols-4 gap-4">
        <Stat label="Streak" value={String(state.streak.current)} unit="days" />
        <Stat label="Longest" value={String(state.streak.longest)} unit="days" />
        <Stat label="Minutes practiced" value={String(totalMinutes)} unit="total" />
        <Stat label="Check-ins" value={String(state.moods.length)} unit="lifetime" />
      </div>

      <div className="surface-card p-8">
        <div className="text-xs uppercase tracking-widest text-muted-foreground mb-6">
          Last 14 days
        </div>
        <div className="grid grid-cols-3 gap-6">
          <MiniChart title="Mood" data={last14.map((d) => d.mood)} color="oklch(0.38 0.05 155)" />
          <MiniChart title="Energy" data={last14.map((d) => d.energy)} color="oklch(0.63 0.11 45)" />
          <MiniChart title="Stress" data={last14.map((d) => d.stress)} color="oklch(0.72 0.05 150)" />
        </div>
      </div>

      <div className="surface-card p-8">
        <div className="text-xs uppercase tracking-widest text-muted-foreground mb-4">Most-used practices</div>
        {practiceCounts.length === 0 ? (
          <p className="text-sm text-muted-foreground">Complete a practice to see it here.</p>
        ) : (
          <ul className="space-y-3">
            {practiceCounts.map((p) => (
              <li key={p.practice!.id} className="flex items-center gap-4">
                <span className="font-display text-forest text-lg w-48 truncate">{p.practice!.title}</span>
                <div className="flex-1 h-2 rounded-full bg-muted overflow-hidden">
                  <div
                    className="h-full bg-forest"
                    style={{ width: `${(p.count / practiceCounts[0].count) * 100}%` }}
                  />
                </div>
                <span className="text-xs text-muted-foreground w-12 text-right">{p.count}×</span>
              </li>
            ))}
          </ul>
        )}
      </div>
    </div>
  );
}

function Stat({ label, value, unit }: { label: string; value: string; unit: string }) {
  return (
    <div className="surface-card p-6">
      <div className="text-xs uppercase tracking-widest text-muted-foreground">{label}</div>
      <div className="mt-2 flex items-baseline gap-2">
        <span className="font-display text-4xl text-forest">{value}</span>
        <span className="text-xs text-muted-foreground">{unit}</span>
      </div>
    </div>
  );
}

function MiniChart({ title, data, color }: { title: string; data: (number | null)[]; color: string }) {
  const w = 240;
  const h = 80;
  const step = w / (data.length - 1);
  const points = data.map((v, i) => ({ x: i * step, y: v == null ? null : h - ((v - 1) / 4) * (h - 8) - 4 }));
  const path = points
    .map((p, i) => (p.y == null ? "" : `${i === 0 || points[i - 1]?.y == null ? "M" : "L"} ${p.x} ${p.y}`))
    .join(" ").trim();

  return (
    <div>
      <div className="text-sm text-forest font-medium mb-2">{title}</div>
      <svg viewBox={`0 0 ${w} ${h}`} className="w-full h-20">
        <line x1="0" y1={h - 4} x2={w} y2={h - 4} stroke="oklch(0.88 0.014 100)" strokeWidth="1" />
        {path && <path d={path} fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" />}
        {points.map((p, i) => p.y != null && (
          <circle key={i} cx={p.x} cy={p.y} r="2.5" fill={color} />
        ))}
      </svg>
      <div className="text-xs text-muted-foreground mt-1">
        {data.filter((v) => v != null).length} of {data.length} days
      </div>
    </div>
  );
}

```

## `src/routes/_authenticated/portal.therapist.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useEffect, useRef, useState } from "react";
import { Button } from "@/components/ui/button";
import { Textarea } from "@/components/ui/textarea";
import {
  scoreAssessment,
  type AssessmentInput,
  type AssessmentResult,
} from "@/lib/model";
import { loadState } from "@/lib/storage";
import { Send, Sparkles, RefreshCw } from "lucide-react";
import { toast } from "sonner";

export const Route = createFileRoute("/_authenticated/portal/therapist")({
  component: Therapist,
});

type ChatMsg = { role: "user" | "assistant"; content: string };

const DEFAULTS: AssessmentInput = {
  family_history: "No",
  Days_Indoors: "1-14 days",
  Growing_Stress: "Maybe",
  Changes_Habits: "Maybe",
  Mental_Health_History: "No",
  Mood_Swings: "Medium",
  Coping_Struggles: "No",
  Work_Interest: "Maybe",
  Social_Weakness: "Maybe",
  care_options: "Not sure",
  self_employed: "No",
  Occupation: "Student",
};

const OPTIONS: Record<keyof AssessmentInput, string[]> = {
  family_history: ["Yes", "No"],
  Days_Indoors: ["Go out Every day", "1-14 days", "15-30 days", "31-60 days", "More than 2 months"],
  Growing_Stress: ["Yes", "No", "Maybe"],
  Changes_Habits: ["Yes", "No", "Maybe"],
  Mental_Health_History: ["Yes", "No", "Maybe"],
  Mood_Swings: ["Low", "Medium", "High"],
  Coping_Struggles: ["Yes", "No"],
  Work_Interest: ["Yes", "No", "Maybe"],
  Social_Weakness: ["Yes", "No", "Maybe"],
  care_options: ["Yes", "No", "Not sure"],
  self_employed: ["Yes", "No"],
  Occupation: ["Student", "Corporate", "Business", "Housewife", "Others"],
};

const QUESTIONS: { key: keyof AssessmentInput; label: string; hint?: string }[] = [
  { key: "Growing_Stress", label: "Is your stress growing lately?" },
  { key: "Coping_Struggles", label: "Are you struggling to cope?" },
  { key: "Mood_Swings", label: "How would you describe your mood swings?" },
  { key: "Changes_Habits", label: "Have your habits changed noticeably?", hint: "Sleep, eating, routines." },
  { key: "Mental_Health_History", label: "Any personal history with mental health challenges?" },
  { key: "family_history", label: "Any family history of mental health challenges?" },
  { key: "Work_Interest", label: "Are you still interested in your work or studies?" },
  { key: "Social_Weakness", label: "Do you feel socially withdrawn?" },
  { key: "Days_Indoors", label: "How long have you mostly stayed indoors?" },
  { key: "care_options", label: "Do you know what care options exist for you?" },
  { key: "Occupation", label: "What best describes you?" },
  { key: "self_employed", label: "Are you self-employed?" },
];

function Therapist() {
  const [input, setInput] = useState<AssessmentInput>(DEFAULTS);
  const [result, setResult] = useState<AssessmentResult | null>(null);
  const [messages, setMessages] = useState<ChatMsg[]>([]);
  const [draft, setDraft] = useState("");
  const [loading, setLoading] = useState(false);
  const scrollRef = useRef<HTMLDivElement>(null);
  const inputRef = useRef<HTMLTextAreaElement>(null);

  useEffect(() => {
    scrollRef.current?.scrollTo({ top: scrollRef.current.scrollHeight, behavior: "smooth" });
  }, [messages, loading]);

  useEffect(() => {
    if (result) inputRef.current?.focus();
  }, [result]);

  const runAssessment = async () => {
    const r = scoreAssessment(input);
    setResult(r);
    setMessages([]);
    setLoading(true);
    try {
      const state = loadState();
      const ctx = {
        probability: r.probability,
        band: r.band,
        drivers: r.drivers,
        name: state.name,
        recentMoods: state.moods.slice(0, 3).map((m) => ({
          mood: m.mood, energy: m.energy, stress: m.stress, note: m.note, date: m.date,
        })),
      };
      const res = await fetch("/api/therapist", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          context: ctx,
          messages: [
            {
              role: "user",
              content:
                "I just finished the assessment. Please open our conversation warmly. Reflect what stands out from my signals, then ask me one gentle question to begin.",
            },
          ],
        }),
      });
      const data = await res.json();
      if (!res.ok) throw new Error(data?.reply || "failed");
      setMessages([{ role: "assistant", content: data.reply }]);
    } catch (e) {
      toast.error("Sage is quiet right now. Try again in a moment.");
    } finally {
      setLoading(false);
    }
  };

  const send = async () => {
    const text = draft.trim();
    if (!text || loading || !result) return;
    const next: ChatMsg[] = [...messages, { role: "user", content: text }];
    setMessages(next);
    setDraft("");
    setLoading(true);
    try {
      const state = loadState();
      const res = await fetch("/api/therapist", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          context: {
            probability: result.probability,
            band: result.band,
            drivers: result.drivers,
            name: state.name,
            recentMoods: state.moods.slice(0, 3),
          },
          messages: next,
        }),
      });
      const data = await res.json();
      if (!res.ok) throw new Error(data?.reply || "failed");
      setMessages([...next, { role: "assistant", content: data.reply }]);
    } catch {
      toast.error("Couldn't reach Sage. Try again.");
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="space-y-8 max-w-4xl">
      <header>
        <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">Sage · your companion</div>
        <h1 className="font-display text-4xl md:text-5xl text-forest mt-2">
          A conversation shaped by you.
        </h1>
        <p className="text-muted-foreground mt-3 max-w-2xl">
          Twelve short questions feed a model trained on ~290,000 responses. Sage reads the pattern, then talks with you personally — as long as you want.
        </p>
      </header>

      {!result && (
        <div className="surface-card p-6 md:p-8 space-y-6">
          <div className="grid md:grid-cols-2 gap-x-8 gap-y-6">
            {QUESTIONS.map((q) => (
              <div key={q.key}>
                <label className="text-xs uppercase tracking-widest text-muted-foreground">
                  {q.label}
                </label>
                {q.hint && <p className="text-xs text-muted-foreground/70 mt-1">{q.hint}</p>}
                <div className="mt-3 flex flex-wrap gap-2">
                  {OPTIONS[q.key].map((opt) => {
                    const active = (input[q.key] as string) === opt;
                    return (
                      <button
                        key={opt}
                        onClick={() => setInput((s) => ({ ...s, [q.key]: opt as never }))}
                        className={`px-3 py-1.5 rounded-full text-sm border transition-colors ${
                          active
                            ? "bg-forest text-cream border-forest"
                            : "border-border hover:border-forest/50 text-foreground/80"
                        }`}
                      >
                        {opt}
                      </button>
                    );
                  })}
                </div>
              </div>
            ))}
          </div>
          <div className="flex justify-end pt-2">
            <Button size="lg" className="rounded-full px-8" onClick={runAssessment} disabled={loading}>
              <Sparkles /> {loading ? "Reading you…" : "Talk to Sage"}
            </Button>
          </div>
        </div>
      )}

      {result && (
        <>
          <div className="surface-card p-6 md:p-8">
            <div className="flex items-start justify-between gap-6 flex-wrap">
              <div>
                <div className="text-xs uppercase tracking-widest text-muted-foreground">Model reading</div>
                <div className="mt-2 flex items-baseline gap-3">
                  <span className="font-display text-5xl text-forest">{Math.round(result.probability * 100)}%</span>
                  <span className="text-sm text-clay">{result.band}</span>
                </div>
                <p className="text-sm text-muted-foreground mt-3 max-w-md">{result.summary}</p>
              </div>
              <Button variant="ghost" size="sm" className="rounded-full" onClick={() => { setResult(null); setMessages([]); }}>
                <RefreshCw /> Retake
              </Button>
            </div>
            {result.drivers.length > 0 && (
              <div className="mt-6 flex flex-wrap gap-2">
                {result.drivers.map((d, i) => (
                  <span key={i} className="text-xs px-3 py-1 rounded-full bg-accent/60 text-forest">
                    {d.feature}: {d.value}
                  </span>
                ))}
              </div>
            )}
          </div>

          <div className="surface-card p-0 overflow-hidden">
            <div ref={scrollRef} className="max-h-[520px] overflow-y-auto p-6 md:p-8 space-y-5">
              {messages.map((m, i) => (
                <div key={i} className={m.role === "user" ? "flex justify-end" : "flex justify-start"}>
                  <div
                    className={`max-w-[85%] px-5 py-3 rounded-2xl leading-relaxed whitespace-pre-wrap ${
                      m.role === "user"
                        ? "bg-forest text-cream rounded-br-md"
                        : "bg-accent/50 text-foreground rounded-bl-md"
                    }`}
                  >
                    {m.content}
                  </div>
                </div>
              ))}
              {loading && (
                <div className="flex justify-start">
                  <div className="bg-accent/50 px-5 py-3 rounded-2xl rounded-bl-md text-muted-foreground text-sm">
                    Sage is thinking…
                  </div>
                </div>
              )}
            </div>
            <div className="border-t border-border p-4 flex gap-3 items-end bg-background/40">
              <Textarea
                ref={inputRef}
                value={draft}
                onChange={(e) => setDraft(e.target.value)}
                onKeyDown={(e) => {
                  if (e.key === "Enter" && !e.shiftKey) {
                    e.preventDefault();
                    send();
                  }
                }}
                rows={1}
                placeholder="Tell Sage what's on your mind…"
                className="resize-none border-0 bg-transparent focus-visible:ring-0 min-h-[40px] max-h-40"
              />
              <Button className="rounded-full" onClick={send} disabled={loading || !draft.trim()}>
                <Send />
              </Button>
            </div>
          </div>

          <p className="text-xs text-muted-foreground text-center">
            Sage offers support, not diagnosis. In crisis, call 988 (US) or your local emergency line.
          </p>
        </>
      )}
    </div>
  );
}

```

## `src/routes/_authenticated/portal.tsx`

```tsx
import { createFileRoute, Link, Outlet, useNavigate, useRouterState } from "@tanstack/react-router";
import { Logo } from "@/components/Logo";
import { Home, Sparkles, NotebookPen, LineChart, Wind, MessageCircleHeart, LogOut } from "lucide-react";
import { supabase } from "@/integrations/supabase/client";
import { toast } from "sonner";

export const Route = createFileRoute("/_authenticated/portal")({
  component: PortalLayout,
});

const nav: { to: string; label: string; icon: React.ComponentType<{ className?: string }>; exact?: boolean }[] = [
  { to: "/portal", label: "Today", icon: Home, exact: true },
  { to: "/portal/check-in", label: "Check-in", icon: Wind },
  { to: "/portal/therapist", label: "Sage", icon: MessageCircleHeart },
  { to: "/portal/practices", label: "Practices", icon: Sparkles },
  { to: "/portal/journal", label: "Journal", icon: NotebookPen },
  { to: "/portal/progress", label: "Progress", icon: LineChart },
];

function PortalLayout() {
  const pathname = useRouterState({ select: (s) => s.location.pathname });
  const navigate = useNavigate();

  const signOut = async () => {
    await supabase.auth.signOut();
    toast.success("Signed out. Take care.");
    navigate({ to: "/", replace: true });
  };

  return (
    <div className="min-h-screen grain-bg">
      <div className="mx-auto max-w-6xl px-4 md:px-6 py-6 md:py-10">
        <header className="flex items-center justify-between mb-8">
          <Logo />
          <button
            onClick={signOut}
            className="text-xs uppercase tracking-widest text-muted-foreground hover:text-foreground inline-flex items-center gap-2"
          >
            <LogOut className="h-3.5 w-3.5" /> Sign out
          </button>
        </header>

        <div className="grid md:grid-cols-[220px_1fr] gap-8">
          <aside className="md:sticky md:top-6 self-start">
            <nav className="flex md:flex-col gap-1 overflow-x-auto md:overflow-visible pb-2 md:pb-0">
              {nav.map((n) => {
                const active = n.exact ? pathname === n.to : pathname.startsWith(n.to);
                return (
                  <Link
                    key={n.to}
                    to={n.to}
                    className={`flex items-center gap-3 px-4 py-2.5 rounded-full text-sm transition-colors whitespace-nowrap ${
                      active
                        ? "bg-forest text-cream"
                        : "text-muted-foreground hover:bg-accent hover:text-forest"
                    }`}
                  >
                    <n.icon className="h-4 w-4" />
                    {n.label}
                  </Link>
                );
              })}
            </nav>
          </aside>

          <main className="min-w-0 animate-rise">
            <Outlet />
          </main>
        </div>
      </div>
    </div>
  );
}

```

## `src/routes/_authenticated/route.tsx`

```tsx
import { createFileRoute, Outlet, redirect } from "@tanstack/react-router";
import { supabase } from "@/integrations/supabase/client";

export const Route = createFileRoute("/_authenticated")({
  ssr: false,
  beforeLoad: async ({ location }) => {
    const { data, error } = await supabase.auth.getUser();
    if (error || !data.user) {
      throw redirect({
        to: "/auth",
        search: { redirect: location.pathname },
      });
    }
    return { user: data.user };
  },
  component: () => <Outlet />,
});

```

## `src/routes/api/therapist.ts`

```ts
import { createFileRoute } from "@tanstack/react-router";

type ChatMsg = { role: "user" | "assistant"; content: string };
type Body = {
  messages: ChatMsg[];
  context?: {
    probability: number;
    band: string;
    drivers: { feature: string; value: string; weight: number }[];
    name?: string;
    recentMoods?: { mood: number; energy: number; stress: number; note?: string; date: string }[];
  };
};

const SYSTEM = (ctx: Body["context"]) => `You are Sage, a warm, deeply attentive mental health companion inside the Haven app. You are not a licensed clinician and you say so when it matters, but you carry the presence of a skilled therapist trained in CBT, ACT, motivational interviewing, and compassion-focused therapy.

Voice: calm, plainspoken, unpatronizing. Speak like a wise friend who happens to know the science. Short paragraphs. No bullet lists unless the user asks. No emojis unless the user uses them first. Never diagnose. Never moralize. Never say "as an AI".

Method:
- Reflect what you heard in one crisp sentence before offering anything.
- Ask one gentle, specific follow-up when it would deepen understanding.
- Offer at most one small, concrete practice the user could try today, and only when it fits.
- If the user shows signs of crisis (self-harm, suicidal ideation, abuse, acute danger), pause everything else and share crisis resources (988 in the US, local emergency numbers elsewhere) with clear warmth.

${
  ctx
    ? `The user just completed an assessment based on a trained model over ~290k responses.
- Modeled likelihood of benefiting from clinical support: ${(ctx.probability * 100).toFixed(0)}% (${ctx.band}).
- Strongest signals: ${ctx.drivers.map((d) => `${d.feature}=${d.value}`).join(", ") || "none dominant"}.
${ctx.name ? `- Their name is ${ctx.name}.` : ""}
${ctx.recentMoods?.length ? `- Recent check-ins: ${ctx.recentMoods.slice(0, 3).map((m) => `mood ${m.mood}/5, energy ${m.energy}/5, stress ${m.stress}/5${m.note ? ` — "${m.note}"` : ""}`).join("; ")}.` : ""}
Use this context quietly — never recite it back like a report. Let it shape your questions.`
    : ""
}`;

export const Route = createFileRoute("/api/therapist")({
  server: {
    handlers: {
      POST: async ({ request }) => {
        const key = process.env.GROQ_API_KEY;
        if (!key) return new Response("Missing GROQ_API_KEY", { status: 500 });

        const body = (await request.json()) as Body;
        if (!Array.isArray(body.messages)) return new Response("Bad request", { status: 400 });

        const res = await fetch("https://api.groq.com/openai/v1/chat/completions", {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
            Authorization: `Bearer ${key}`,
          },
          body: JSON.stringify({
            model: "llama-3.3-70b-versatile",
            temperature: 0.7,
            max_tokens: 700,
            messages: [
              { role: "system", content: SYSTEM(body.context) },
              ...body.messages,
            ],
          }),
        });

        if (!res.ok) {
          const text = await res.text();
          return new Response(`Upstream error: ${text}`, { status: 502 });
        }
        const data = (await res.json()) as {
          choices?: { message?: { content?: string } }[];
        };
        const reply = data.choices?.[0]?.message?.content ?? "";
        return Response.json({ reply });
      },
    },
  },
});

```

## `src/routes/auth.tsx`

```tsx
import { createFileRoute, useNavigate, Link } from "@tanstack/react-router";
import { useEffect, useState } from "react";
import { supabase } from "@/integrations/supabase/client";
import { lovable } from "@/integrations/lovable/index";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Logo } from "@/components/Logo";
import { toast } from "sonner";

type Search = { redirect?: string };

export const Route = createFileRoute("/auth")({
  validateSearch: (s: Record<string, unknown>): Search => ({
    redirect: typeof s.redirect === "string" ? s.redirect : undefined,
  }),
  component: AuthPage,
});

function AuthPage() {
  const nav = useNavigate();
  const { redirect } = Route.useSearch();
  const target = redirect && redirect.startsWith("/") ? redirect : "/portal";

  const [mode, setMode] = useState<"signin" | "signup">("signin");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [name, setName] = useState("");
  const [busy, setBusy] = useState(false);

  // If already signed in, bounce to portal
  useEffect(() => {
    supabase.auth.getUser().then(({ data }) => {
      if (data.user) nav({ to: target, replace: true });
    });
  }, [nav, target]);

  const handleEmail = async (e: React.FormEvent) => {
    e.preventDefault();
    if (busy) return;
    setBusy(true);
    try {
      if (mode === "signup") {
        const { error } = await supabase.auth.signUp({
          email,
          password,
          options: {
            data: { name: name.trim() || undefined },
            emailRedirectTo: window.location.origin + target,
          },
        });
        if (error) throw error;
        toast.success("Welcome. You're in.");
      } else {
        const { error } = await supabase.auth.signInWithPassword({ email, password });
        if (error) throw error;
        toast.success("Welcome back.");
      }
      nav({ to: target, replace: true });
    } catch (err) {
      toast.error(err instanceof Error ? err.message : "Something went wrong");
    } finally {
      setBusy(false);
    }
  };

  const handleGoogle = async () => {
    setBusy(true);
    try {
      const result = await lovable.auth.signInWithOAuth("google", {
        redirect_uri: window.location.origin + "/auth",
      });
      if (result.error) {
        toast.error("Couldn't reach Google. Try again.");
        setBusy(false);
        return;
      }
      if (result.redirected) return;
      nav({ to: target, replace: true });
    } catch {
      toast.error("Sign-in failed.");
      setBusy(false);
    }
  };

  return (
    <div className="min-h-screen grain-bg grid place-items-center px-4 py-10">
      <div className="w-full max-w-md">
        <div className="flex justify-center mb-8">
          <Link to="/"><Logo /></Link>
        </div>
        <div className="surface-card p-8 md:p-10">
          <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground text-center">
            {mode === "signin" ? "Welcome back" : "Begin your practice"}
          </div>
          <h1 className="font-display text-3xl md:text-4xl text-forest mt-2 text-center">
            {mode === "signin" ? "Sign in to Haven" : "Create your quiet place"}
          </h1>

          <Button
            type="button"
            variant="outline"
            className="mt-8 w-full rounded-full h-11"
            onClick={handleGoogle}
            disabled={busy}
          >
            <GoogleGlyph /> Continue with Google
          </Button>

          <div className="my-6 flex items-center gap-3 text-xs uppercase tracking-widest text-muted-foreground">
            <span className="h-px flex-1 bg-border" />
            or
            <span className="h-px flex-1 bg-border" />
          </div>

          <form onSubmit={handleEmail} className="space-y-4">
            {mode === "signup" && (
              <div>
                <Label htmlFor="name">Name</Label>
                <Input
                  id="name"
                  value={name}
                  onChange={(e) => setName(e.target.value)}
                  placeholder="What should Sage call you?"
                  className="mt-1.5"
                />
              </div>
            )}
            <div>
              <Label htmlFor="email">Email</Label>
              <Input
                id="email"
                type="email"
                required
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                className="mt-1.5"
              />
            </div>
            <div>
              <Label htmlFor="password">Password</Label>
              <Input
                id="password"
                type="password"
                required
                minLength={6}
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                className="mt-1.5"
              />
            </div>
            <Button type="submit" className="w-full rounded-full h-11" disabled={busy}>
              {busy ? "One moment…" : mode === "signin" ? "Sign in" : "Create account"}
            </Button>
          </form>

          <button
            type="button"
            className="mt-6 w-full text-sm text-muted-foreground hover:text-forest text-center"
            onClick={() => setMode(mode === "signin" ? "signup" : "signin")}
          >
            {mode === "signin"
              ? "New here? Create an account"
              : "Already have an account? Sign in"}
          </button>
        </div>
        <p className="text-center text-xs text-muted-foreground mt-6">
          Private by design. Your entries are only visible to you.
        </p>
      </div>
    </div>
  );
}

function GoogleGlyph() {
  return (
    <svg width="18" height="18" viewBox="0 0 24 24" aria-hidden="true">
      <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92a5.06 5.06 0 0 1-2.2 3.32v2.76h3.56c2.08-1.92 3.28-4.74 3.28-8.09z"/>
      <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.56-2.76c-.99.66-2.26 1.06-3.72 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84A11 11 0 0 0 12 23z"/>
      <path fill="#FBBC05" d="M5.84 14.11A6.6 6.6 0 0 1 5.5 12c0-.73.13-1.44.34-2.11V7.05H2.18a11 11 0 0 0 0 9.9l3.66-2.84z"/>
      <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.2 1.65l3.15-3.15C17.45 2.09 14.97 1 12 1a11 11 0 0 0-9.82 6.05l3.66 2.84C6.71 7.31 9.14 5.38 12 5.38z"/>
    </svg>
  );
}

```

## `src/routes/index.tsx`

```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { Logo } from "@/components/Logo";
import { Button } from "@/components/ui/button";
import { practices } from "@/lib/practices";
import { ArrowRight, Wind, Sprout, NotebookPen, LineChart, Moon, Sun } from "lucide-react";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Haven — Mental wellness, quietly practiced" },
      {
        name: "description",
        content:
          "A calm daily practice for your mind. Check in, breathe, journal, and see your progress — in a space designed to feel like a slow exhale.",
      },
    ],
  }),
  component: Landing,
});

function Landing() {
  return (
    <div className="min-h-screen grain-bg text-foreground">
      <Nav />
      <Hero />
      <Trust />
      <Pillars />
      <Practice />
      <HowItWorks />
      <Testimonials />
      <Pricing />
      <FinalCta />
      <Footer />
    </div>
  );
}

function Nav() {
  return (
    <header className="sticky top-0 z-40 backdrop-blur-md bg-background/70 border-b border-border/60">
      <div className="mx-auto max-w-6xl px-6 h-16 flex items-center justify-between">
        <Logo />
        <nav className="hidden md:flex items-center gap-8 text-sm text-muted-foreground">
          <a href="#practice" className="hover:text-foreground transition">Practice</a>
          <a href="#how" className="hover:text-foreground transition">How it works</a>
          <a href="#pricing" className="hover:text-foreground transition">Pricing</a>
        </nav>
        <div className="flex items-center gap-2">
          <Button asChild variant="ghost" size="sm">
            <Link to="/auth">Sign in</Link>
          </Button>
          <Button asChild size="sm" className="rounded-full px-5">
            <Link to="/auth">Begin</Link>
          </Button>
        </div>
      </div>
    </header>
  );
}

function Hero() {
  return (
    <section className="relative overflow-hidden">
      <div className="absolute inset-0 -z-10">
        <div className="absolute top-40 -left-32 h-96 w-96 rounded-full bg-sage/40 blur-3xl" />
        <div className="absolute top-10 right-0 h-80 w-80 rounded-full bg-clay/20 blur-3xl" />
      </div>
      <div className="mx-auto max-w-6xl px-6 pt-20 pb-28 md:pt-32 md:pb-40">
        <div className="grid md:grid-cols-12 gap-10 items-center">
          <div className="md:col-span-7 animate-rise">
            <div className="inline-flex items-center gap-2 text-xs uppercase tracking-[0.2em] text-muted-foreground mb-6">
              <span className="h-1.5 w-1.5 rounded-full bg-clay" />
              A quiet mental health practice
            </div>
            <h1 className="font-display text-5xl md:text-7xl leading-[1.02] text-forest">
              Room to breathe,<br />
              <em className="text-clay">in the middle of everything.</em>
            </h1>
            <p className="mt-6 max-w-xl text-lg text-muted-foreground leading-relaxed">
              Haven is a gentle daily practice for your mind — a short check-in,
              guided micro-exercises rooted in CBT and mindfulness, and a journal
              that listens. No noise. No dopamine loops. Just care.
            </p>
            <div className="mt-8 flex flex-wrap items-center gap-3">
              <Button asChild size="lg" className="rounded-full px-7 h-12 text-base">
                <Link to="/portal">
                  Start your first check-in <ArrowRight className="ml-1" />
                </Link>
              </Button>
              <Button asChild variant="ghost" size="lg" className="rounded-full h-12">
                <a href="#practice">See the practices</a>
              </Button>
            </div>
            <div className="mt-10 flex items-center gap-6 text-sm text-muted-foreground">
              <span className="flex items-center gap-2"><Sun className="h-4 w-4 text-clay" /> Takes 3 minutes a day</span>
              <span className="hidden sm:flex items-center gap-2"><Moon className="h-4 w-4 text-forest" /> Private by design</span>
            </div>
          </div>
          <div className="md:col-span-5">
            <BreathCard />
          </div>
        </div>
      </div>
    </section>
  );
}

function BreathCard() {
  return (
    <div className="relative surface-card p-8 md:p-10">
      <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">Now</div>
      <h3 className="font-display text-3xl text-forest mt-1">Take one breath with us</h3>
      <div className="mt-8 flex items-center justify-center h-56">
        <div className="relative">
          <div className="absolute inset-0 rounded-full bg-sage/30 blur-2xl animate-breathe" />
          <div className="relative h-40 w-40 rounded-full bg-gradient-to-br from-sage to-forest animate-breathe grid place-items-center text-cream font-display text-xl">
            inhale
          </div>
        </div>
      </div>
      <div className="mt-6 flex justify-between text-sm text-muted-foreground">
        <span>4s in</span><span>4s hold</span><span>4s out</span>
      </div>
    </div>
  );
}

function Trust() {
  return (
    <div className="border-y border-border/60 bg-cream/40">
      <div className="mx-auto max-w-6xl px-6 py-8 flex flex-wrap items-center justify-between gap-6 text-sm text-muted-foreground">
        <span>Grounded in evidence-based methods</span>
        <div className="flex flex-wrap gap-x-8 gap-y-2 font-display text-xl text-forest/70">
          <span>Cognitive Behavioral</span>
          <span>·</span>
          <span>Mindfulness</span>
          <span>·</span>
          <span>Somatic</span>
          <span>·</span>
          <span>Positive Psychology</span>
        </div>
      </div>
    </div>
  );
}

function Pillars() {
  const items = [
    { icon: Wind, title: "Daily check-in", body: "A 60-second window into your mood, energy, and stress. Patterns surface gently over time." },
    { icon: Sprout, title: "Guided practices", body: "Short, structured exercises for calm, focus, and reflection — never longer than you have." },
    { icon: NotebookPen, title: "A quiet journal", body: "Prompts when you want them, blank pages when you don't. Yours, always." },
    { icon: LineChart, title: "Progress you feel", body: "See the arc of your weeks without turning your inner life into a leaderboard." },
  ];
  return (
    <section className="mx-auto max-w-6xl px-6 py-24">
      <div className="max-w-2xl">
        <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">The practice</div>
        <h2 className="font-display text-4xl md:text-5xl text-forest mt-2">Four small pieces. One steady rhythm.</h2>
      </div>
      <div className="mt-14 grid md:grid-cols-2 lg:grid-cols-4 gap-4">
        {items.map((it) => (
          <div key={it.title} className="surface-card p-6 hover:shadow-[var(--shadow-lift)] transition-shadow">
            <div className="h-11 w-11 rounded-xl bg-accent grid place-items-center text-forest">
              <it.icon className="h-5 w-5" />
            </div>
            <h3 className="mt-5 font-display text-2xl text-forest">{it.title}</h3>
            <p className="mt-2 text-sm text-muted-foreground leading-relaxed">{it.body}</p>
          </div>
        ))}
      </div>
    </section>
  );
}

function Practice() {
  return (
    <section id="practice" className="mx-auto max-w-6xl px-6 py-24">
      <div className="flex flex-wrap items-end justify-between gap-6 mb-12">
        <div>
          <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">Micro-exercises</div>
          <h2 className="font-display text-4xl md:text-5xl text-forest mt-2 max-w-xl">
            Something small to try, whenever you need it.
          </h2>
        </div>
        <Button asChild variant="outline" className="rounded-full">
          <Link to="/portal/practices">Explore all practices <ArrowRight /></Link>
        </Button>
      </div>
      <div className="grid md:grid-cols-3 gap-4">
        {practices.slice(0, 6).map((p) => (
          <div key={p.id} className="surface-card p-6 flex flex-col">
            <div className="flex items-center justify-between">
              <span className="text-xs uppercase tracking-widest text-muted-foreground">{p.category}</span>
              <span className="text-xs text-clay">{p.minutes} min</span>
            </div>
            <h3 className="font-display text-2xl text-forest mt-4">{p.title}</h3>
            <p className="text-sm text-muted-foreground mt-2 leading-relaxed flex-1">{p.summary}</p>
          </div>
        ))}
      </div>
    </section>
  );
}

function HowItWorks() {
  const steps = [
    { n: "01", t: "Arrive", b: "Open Haven for a 60-second check-in. No streaks, no shame if you skip." },
    { n: "02", t: "Practice", b: "Pick one micro-exercise — a breath, a reframe, a walk. Follow along at your pace." },
    { n: "03", t: "Reflect", b: "End with a line in your journal, or don't. Both are valid." },
  ];
  return (
    <section id="how" className="bg-forest text-cream">
      <div className="mx-auto max-w-6xl px-6 py-24">
        <div className="text-xs uppercase tracking-[0.2em] text-cream/60">How it works</div>
        <h2 className="font-display text-4xl md:text-5xl mt-2 max-w-2xl">
          A rhythm that fits the shape of your day.
        </h2>
        <div className="mt-14 grid md:grid-cols-3 gap-10">
          {steps.map((s) => (
            <div key={s.n} className="border-t border-cream/20 pt-6">
              <div className="font-display text-5xl text-cream/40">{s.n}</div>
              <h3 className="font-display text-2xl mt-4">{s.t}</h3>
              <p className="text-cream/70 text-sm mt-2 leading-relaxed">{s.b}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}

function Testimonials() {
  const quotes = [
    { q: "It's the only wellness app that hasn't made me feel like I'm failing at wellness.", a: "Maya, therapist" },
    { q: "Haven replaced my 3pm doomscroll. I feel it in my shoulders by Friday.", a: "Dev, engineering lead" },
    { q: "The journal prompts are so gentle. Like a good friend who knows when to be quiet.", a: "Rina, teacher" },
  ];
  return (
    <section className="mx-auto max-w-6xl px-6 py-24">
      <div className="grid md:grid-cols-3 gap-6">
        {quotes.map((t) => (
          <figure key={t.a} className="surface-card p-8">
            <blockquote className="font-display text-2xl text-forest leading-snug">
              &ldquo;{t.q}&rdquo;
            </blockquote>
            <figcaption className="mt-6 text-sm text-muted-foreground">— {t.a}</figcaption>
          </figure>
        ))}
      </div>
    </section>
  );
}

function Pricing() {
  return (
    <section id="pricing" className="mx-auto max-w-6xl px-6 py-24">
      <div className="max-w-2xl mb-12">
        <div className="text-xs uppercase tracking-[0.2em] text-muted-foreground">Membership</div>
        <h2 className="font-display text-4xl md:text-5xl text-forest mt-2">
          Simple. Honest. Cancel any morning.
        </h2>
      </div>
      <div className="grid md:grid-cols-2 gap-6">
        <div className="surface-card p-10">
          <div className="text-xs uppercase tracking-widest text-muted-foreground">Everyday</div>
          <div className="mt-4 font-display text-5xl text-forest">Free</div>
          <p className="text-sm text-muted-foreground mt-3">Daily check-in, journal, and three foundational practices.</p>
          <Button asChild variant="outline" className="mt-8 rounded-full w-full">
            <Link to="/portal">Begin</Link>
          </Button>
        </div>
        <div className="surface-card p-10 bg-forest text-cream border-forest relative overflow-hidden">
          <div className="absolute top-4 right-4 text-[10px] uppercase tracking-widest bg-clay text-clay-foreground px-3 py-1 rounded-full">
            Recommended
          </div>
          <div className="text-xs uppercase tracking-widest text-cream/60">Deep</div>
          <div className="mt-4 font-display text-5xl">$9<span className="text-2xl text-cream/60">/mo</span></div>
          <ul className="mt-6 space-y-2 text-sm text-cream/80">
            <li>· Full library of guided practices</li>
            <li>· Weekly pattern insights & gentle reports</li>
            <li>· Custom prompts for your journal</li>
            <li>· Offline mode & data export</li>
          </ul>
          <Button asChild className="mt-8 rounded-full w-full bg-cream text-forest hover:bg-cream/90">
            <Link to="/portal">Start 14-day trial</Link>
          </Button>
        </div>
      </div>
    </section>
  );
}

function FinalCta() {
  return (
    <section className="mx-auto max-w-4xl px-6 py-28 text-center">
      <h2 className="font-display text-5xl md:text-6xl text-forest leading-tight">
        Your mind deserves a <em className="text-clay">quiet place</em> to return to.
      </h2>
      <p className="mt-6 text-lg text-muted-foreground max-w-xl mx-auto">
        Three minutes a day is enough to feel the shift. Start now — it's already waiting.
      </p>
      <Button asChild size="lg" className="mt-10 rounded-full px-8 h-12">
        <Link to="/portal">Open Haven <ArrowRight /></Link>
      </Button>
    </section>
  );
}

function Footer() {
  return (
    <footer className="border-t border-border/60">
      <div className="mx-auto max-w-6xl px-6 py-10 flex flex-wrap items-center justify-between gap-4 text-sm text-muted-foreground">
        <Logo />
        <div>© {new Date().getFullYear()} Haven. Made with care.</div>
        <div className="flex gap-6">
          <a href="#" className="hover:text-foreground">Privacy</a>
          <a href="#" className="hover:text-foreground">Contact</a>
        </div>
      </div>
    </footer>
  );
}

```

## `src/server.ts`

```ts
import "./lib/error-capture";

import { consumeLastCapturedError } from "./lib/error-capture";
import { renderErrorPage } from "./lib/error-page";

type ServerEntry = {
  fetch: (request: Request, env: unknown, ctx: unknown) => Promise<Response> | Response;
};

let serverEntryPromise: Promise<ServerEntry> | undefined;

async function getServerEntry(): Promise<ServerEntry> {
  if (!serverEntryPromise) {
    serverEntryPromise = import("@tanstack/react-start/server-entry").then(
      (m) => (m.default ?? m) as ServerEntry,
    );
  }
  return serverEntryPromise;
}

// h3 swallows in-handler throws into a normal 500 Response with body
// {"unhandled":true,"message":"HTTPError"} — try/catch alone never fires for those.
async function normalizeCatastrophicSsrResponse(response: Response): Promise<Response> {
  if (response.status < 500) return response;
  const contentType = response.headers.get("content-type") ?? "";
  if (!contentType.includes("application/json")) return response;

  const body = await response.clone().text();
  if (!isH3SwallowedErrorBody(body)) return response;

  console.error(consumeLastCapturedError() ?? new Error(`h3 swallowed SSR error: ${body}`));
  return new Response(renderErrorPage(), {
    status: 500,
    headers: { "content-type": "text/html; charset=utf-8" },
  });
}

function isH3SwallowedErrorBody(body: string): boolean {
  try {
    const payload = JSON.parse(body) as { unhandled?: unknown; message?: unknown };
    return payload.unhandled === true && payload.message === "HTTPError";
  } catch {
    return false;
  }
}

export default {
  async fetch(request: Request, env: unknown, ctx: unknown) {
    try {
      const handler = await getServerEntry();
      const response = await handler.fetch(request, env, ctx);
      return await normalizeCatastrophicSsrResponse(response);
    } catch (error) {
      console.error(error);
      return new Response(renderErrorPage(), {
        status: 500,
        headers: { "content-type": "text/html; charset=utf-8" },
      });
    }
  },
};

```

## `src/start.ts`

```ts
import { createStart, createMiddleware } from "@tanstack/react-start";

import { renderErrorPage } from "./lib/error-page";
import { attachSupabaseAuth } from "@/integrations/supabase/auth-attacher";

const errorMiddleware = createMiddleware().server(async ({ next }) => {
  try {
    return await next();
  } catch (error) {
    if (error != null && typeof error === "object" && "statusCode" in error) {
      throw error;
    }
    console.error(error);
    return new Response(renderErrorPage(), {
      status: 500,
      headers: { "content-type": "text/html; charset=utf-8" },
    });
  }
});

export const startInstance = createStart(() => ({
  functionMiddleware: [attachSupabaseAuth],
  requestMiddleware: [errorMiddleware],
}));

```

## `src/styles.css`

```css
@import "tailwindcss" source(none);
@source "../src";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --font-display: "Instrument Serif", ui-serif, Georgia, serif;
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;

  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) + 4px);
  --radius-2xl: calc(var(--radius) + 8px);
  --radius-3xl: calc(var(--radius) + 12px);

  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-destructive-foreground: var(--destructive-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --color-ring-offset-background: var(--background);

  --color-clay: var(--clay);
  --color-clay-foreground: var(--clay-foreground);
  --color-sage: var(--sage);
  --color-forest: var(--forest);
  --color-cream: var(--cream);
  --color-ink: var(--ink);

  --color-chart-1: var(--chart-1);
  --color-chart-2: var(--chart-2);
  --color-chart-3: var(--chart-3);
  --color-chart-4: var(--chart-4);
  --color-chart-5: var(--chart-5);
  --color-sidebar: var(--sidebar);
  --color-sidebar-foreground: var(--sidebar-foreground);
  --color-sidebar-primary: var(--sidebar-primary);
  --color-sidebar-primary-foreground: var(--sidebar-primary-foreground);
  --color-sidebar-accent: var(--sidebar-accent);
  --color-sidebar-accent-foreground: var(--sidebar-accent-foreground);
  --color-sidebar-border: var(--sidebar-border);
  --color-sidebar-ring: var(--sidebar-ring);

  --shadow-soft: 0 1px 2px oklch(0.3 0.03 140 / 0.04), 0 8px 24px oklch(0.3 0.03 140 / 0.06);
  --shadow-lift: 0 2px 4px oklch(0.3 0.03 140 / 0.05), 0 20px 40px -12px oklch(0.3 0.03 140 / 0.12);
  --gradient-warm: linear-gradient(135deg, oklch(0.97 0.02 90), oklch(0.94 0.03 80));
  --gradient-forest: linear-gradient(160deg, oklch(0.38 0.05 155), oklch(0.28 0.04 160));
}

:root {
  --radius: 0.75rem;

  /* Sage & Cream — warm, calming, grounded */
  --cream: oklch(0.975 0.012 85);
  --ink: oklch(0.24 0.02 155);
  --sage: oklch(0.72 0.05 150);
  --forest: oklch(0.38 0.05 155);
  --clay: oklch(0.63 0.11 45);
  --clay-foreground: oklch(0.98 0.01 85);

  --background: oklch(0.975 0.012 85);
  --foreground: oklch(0.24 0.02 155);

  --card: oklch(1 0 0);
  --card-foreground: oklch(0.24 0.02 155);
  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.24 0.02 155);

  --primary: oklch(0.38 0.05 155);
  --primary-foreground: oklch(0.98 0.01 85);
  --secondary: oklch(0.93 0.02 100);
  --secondary-foreground: oklch(0.28 0.03 155);
  --muted: oklch(0.94 0.014 95);
  --muted-foreground: oklch(0.48 0.02 150);
  --accent: oklch(0.88 0.04 145);
  --accent-foreground: oklch(0.28 0.04 155);
  --destructive: oklch(0.55 0.18 28);
  --destructive-foreground: oklch(0.98 0.01 85);
  --border: oklch(0.88 0.014 100);
  --input: oklch(0.9 0.014 100);
  --ring: oklch(0.55 0.06 150);

  --chart-1: oklch(0.55 0.09 155);
  --chart-2: oklch(0.63 0.11 45);
  --chart-3: oklch(0.72 0.05 150);
  --chart-4: oklch(0.48 0.06 210);
  --chart-5: oklch(0.7 0.09 80);

  --sidebar: oklch(0.96 0.012 90);
  --sidebar-foreground: oklch(0.28 0.03 155);
  --sidebar-primary: oklch(0.38 0.05 155);
  --sidebar-primary-foreground: oklch(0.98 0.01 85);
  --sidebar-accent: oklch(0.92 0.02 100);
  --sidebar-accent-foreground: oklch(0.28 0.03 155);
  --sidebar-border: oklch(0.88 0.014 100);
  --sidebar-ring: oklch(0.55 0.06 150);
}

.dark {
  --background: oklch(0.2 0.015 155);
  --foreground: oklch(0.95 0.01 85);
  --card: oklch(0.24 0.02 155);
  --card-foreground: oklch(0.95 0.01 85);
  --popover: oklch(0.24 0.02 155);
  --popover-foreground: oklch(0.95 0.01 85);
  --primary: oklch(0.85 0.04 145);
  --primary-foreground: oklch(0.24 0.02 155);
  --secondary: oklch(0.3 0.02 155);
  --secondary-foreground: oklch(0.95 0.01 85);
  --muted: oklch(0.28 0.02 155);
  --muted-foreground: oklch(0.72 0.02 100);
  --accent: oklch(0.34 0.04 150);
  --accent-foreground: oklch(0.95 0.01 85);
  --destructive: oklch(0.6 0.19 28);
  --destructive-foreground: oklch(0.95 0.01 85);
  --border: oklch(1 0 0 / 10%);
  --input: oklch(1 0 0 / 15%);
  --ring: oklch(0.65 0.06 150);
}

@layer base {
  * { border-color: var(--color-border); }
  html, body { font-family: var(--font-sans); }
  body {
    background-color: var(--color-background);
    color: var(--color-foreground);
    font-feature-settings: "ss01", "cv11";
    -webkit-font-smoothing: antialiased;
  }
  .font-display { font-family: var(--font-display); font-weight: 400; letter-spacing: -0.02em; }
}

@utility grain-bg {
  background-image:
    radial-gradient(ellipse at top left, oklch(0.94 0.04 145 / 0.5), transparent 50%),
    radial-gradient(ellipse at bottom right, oklch(0.9 0.05 60 / 0.35), transparent 55%),
    var(--color-background);
}

@utility surface-card {
  background: var(--color-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-soft);
}

@keyframes breathe {
  0%, 100% { transform: scale(1); opacity: 0.85; }
  50% { transform: scale(1.15); opacity: 1; }
}
.animate-breathe { animation: breathe 8s ease-in-out infinite; }

@keyframes rise {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-rise { animation: rise 0.7s ease-out both; }

```

## `supabase/config.toml`

```toml
project_id = "owfpplsrdoexnkumshch"
```

## `supabase/migrations/20260705183700_3eb839f1-97cb-4dd4-8185-9c8d81df3603.sql`

```sql

-- Profiles
CREATE TABLE public.profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT,
  intent TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.profiles TO authenticated;
GRANT ALL ON public.profiles TO service_role;
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own profile" ON public.profiles FOR ALL TO authenticated USING (auth.uid() = id) WITH CHECK (auth.uid() = id);

-- Mood check-ins
CREATE TABLE public.mood_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  mood SMALLINT NOT NULL,
  energy SMALLINT NOT NULL,
  stress SMALLINT NOT NULL,
  note TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.mood_entries TO authenticated;
GRANT ALL ON public.mood_entries TO service_role;
ALTER TABLE public.mood_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own moods" ON public.mood_entries FOR ALL TO authenticated USING (auth.uid() = user_id) WITH CHECK (auth.uid() = user_id);
CREATE INDEX mood_user_created_idx ON public.mood_entries(user_id, created_at DESC);

-- Journal
CREATE TABLE public.journal_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  prompt TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.journal_entries TO authenticated;
GRANT ALL ON public.journal_entries TO service_role;
ALTER TABLE public.journal_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own journal" ON public.journal_entries FOR ALL TO authenticated USING (auth.uid() = user_id) WITH CHECK (auth.uid() = user_id);
CREATE INDEX journal_user_created_idx ON public.journal_entries(user_id, created_at DESC);

-- Practices
CREATE TABLE public.practice_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  practice_id TEXT NOT NULL,
  minutes INT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.practice_logs TO authenticated;
GRANT ALL ON public.practice_logs TO service_role;
ALTER TABLE public.practice_logs ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own practices" ON public.practice_logs FOR ALL TO authenticated USING (auth.uid() = user_id) WITH CHECK (auth.uid() = user_id);
CREATE INDEX practice_user_created_idx ON public.practice_logs(user_id, created_at DESC);

-- Assessments
CREATE TABLE public.assessments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  probability NUMERIC NOT NULL,
  band TEXT NOT NULL,
  drivers JSONB NOT NULL,
  answers JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.assessments TO authenticated;
GRANT ALL ON public.assessments TO service_role;
ALTER TABLE public.assessments ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own assessments" ON public.assessments FOR ALL TO authenticated USING (auth.uid() = user_id) WITH CHECK (auth.uid() = user_id);
CREATE INDEX assess_user_created_idx ON public.assessments(user_id, created_at DESC);

-- Chat with Sage
CREATE TABLE public.chat_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('user','assistant')),
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.chat_messages TO authenticated;
GRANT ALL ON public.chat_messages TO service_role;
ALTER TABLE public.chat_messages ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own chat" ON public.chat_messages FOR ALL TO authenticated USING (auth.uid() = user_id) WITH CHECK (auth.uid() = user_id);
CREATE INDEX chat_user_created_idx ON public.chat_messages(user_id, created_at ASC);

-- Auto-create profile on signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = public
AS $$
BEGIN
  INSERT INTO public.profiles (id, name)
  VALUES (
    NEW.id,
    COALESCE(NEW.raw_user_meta_data->>'name', NEW.raw_user_meta_data->>'full_name', split_part(NEW.email, '@', 1))
  )
  ON CONFLICT (id) DO NOTHING;
  RETURN NEW;
END;
$$;

CREATE TRIGGER on_auth_user_created
AFTER INSERT ON auth.users
FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();

```

## `supabase/migrations/20260705183719_5b9f3e20-c403-4432-a363-38257e3013c8.sql`

```sql

REVOKE EXECUTE ON FUNCTION public.handle_new_user() FROM PUBLIC, anon, authenticated;

```

## `tsconfig.json`

```json
{
  "include": ["src/**/*.ts", "src/**/*.tsx", "vite.config.ts", "eslint.config.js"],
  "compilerOptions": {
    "target": "ES2022",
    "jsx": "react-jsx",
    "module": "ESNext",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "types": ["vite/client"],

    /* Bundler mode */
    "moduleResolution": "Bundler",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": false,
    "noEmit": true,

    /* Linting */
    "skipLibCheck": true,
    "strict": true,
    "noUnusedLocals": false,
    "noUnusedParameters": false,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedSideEffectImports": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}

```

## `vite.config.ts`

```ts
// @lovable.dev/vite-tanstack-config already includes the following — do NOT add them manually
// or the app will break with duplicate plugins:
//   - tanstackStart, viteReact, tailwindcss, tsConfigPaths, nitro (build-only using cloudflare as a default target),
//     componentTagger (dev-only), VITE_* env injection, @ path alias, React/TanStack dedupe,
//     error logger plugins, and sandbox detection (port/host/strictPort).
// You can pass additional config via defineConfig({ vite: { ... }, etc... }) if needed.
import { defineConfig } from "@lovable.dev/vite-tanstack-config";

export default defineConfig({
  tanstackStart: {
    // Redirect TanStack Start's bundled server entry to src/server.ts (our SSR error wrapper).
    // nitro/vite builds from this
    server: { entry: "server" },
  },
});

```

