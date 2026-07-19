---
title: "TypeScript - Frontend - Next.js"
author: "AlexD_"
toc: true
toc-depth: 3
numbersections: true
geometry:
    - left=2cm
    - right=2cm
    - top=2cm
    - bottom=2cm
---

\newpage

# Built-in Next.js functions

\vspace{0.5cm}
## cookies() Function

**cookies()** is a built-in function that allows you to read cookies from incomming requests, as well as write or delete cookies in outgoing responses.

\vspace{0.5cm}

It is designed to be used exlucively on the server-side, meaning you can use it in:

- Server Componentes
- Server Actions
- Route Handlers (API Endpoints).

\vspace{0.5cm}

The **cookies()** function is asynchronous. This means you must add the **await** keyword before using it. When you call this funtion, it returns an object(a cookie store) that provides the following core methods:

\vspace{0.5cm}
### Reading Cookies - get() and getAll()

You can look up a specific cookie by its name or list them all. This work inside server components, route handlers and server actions.

```ts
import { cookies } from 'next/headers';

export default async function ProfilePage() {
  // 1. Get the cookie store
  const cookieStore = await cookies();
  
  // 2. Read a specific cookie
  const userToken = cookieStore.get('session_token');
  
  // 3. Read all cookies
  const allCookies = cookieStore.getAll();

  return (
    <div>
      <p>Session Value: {userToken?.value}</p>
      <p>Total cookies stored: {allCookies.length}</p>
    </div>
  );
}
```

\vspace{0.5cm}
### Creating or modifying Cookies - set()

**Important:** Due to security reasons and the nature of the HTTP protocol, you cannot write cookies inside a regular Server Component. You can only use **set()** inside Server Actions or Route Handlers.

```ts
// Marks this file/function as a Server Action
'use server'

import { cookies } from 'next/headers';

export async function login() {
  const cookieStore = await cookies();

  // Create a secure cookie
  cookieStore.set('session_token', 'my-secret-token-123', {
    // Protects against XSS attacks (not accessible via client-side JS)
    httpOnly: true, 
    // Only sent over HTTPS
    secure: true,   
    // Expires in 1 week
    maxAge: 60 * 60 * 24 * 7 
  });
}
```

\vspace{0.5cm}
### Deleting Cookies - delete()

Just like **set()**, you can only delete cookies inside Server Actions o Route Handlers.

```ts
'use server'

import { cookies } from 'next/headers';

export async function logout() {
  const cookieStore = await cookies();
  
  // Deletes the cookie from the user's browser
  cookieStore.delete('session_token');
}
```

\vspace{0.5cm}
### Important Side Effect: Dynamic Rendering

By default, Next.js tries to optimize your application by pre-rendering your pages statically (Static Rendering) during the build process.

However, the moment you use the **cookies()** function inside a route, Next.js realizes that the page's content depends on who is visiting(since cookies vary from user to user). Therefore, Next.js will automatically switch that route to Dynamic Rendering, meaning the page will be processed on the server for every single request in real-time.

## headers() Function

Category: Request

## redirect() Funtion

Category: Navigation

## notFound() Funtion

Category: Navigation

## revalidatePath() Function

Category: Cache

## revalidateTag() Function

Category: Cache

## generateMetadata() Function

Category: SEO

## generateStaticParams() Function

Category: Static Generation

## NextRequest Function

Category: Route Handlers

## NextResponse Function

Category: Route Handlers

## useRouter() Function

Category: Client Navigation

## useSearchParams() Function

Client Navigation

\newpage
# Directives (File-level declaractions)

\vspace{0.5cm}
## "use client"

Marks a file as a Client Component.

```ts
'use client'
```

Nedeed for:

- hooks(**useState** and **useEffect**)
- browser APIs
- event handlers

\vspace{0.5cm}
## "use server"

Marks server actions/functions

```ts
'use server'
```

Used for:

- form actions
- mutations
- secure backend logic

\vspace{0.5cm}
## "use cache"

Related to caching behavior in server rendering

```ts
'use cache'
```

This is much less common and still evolving.

\newpage
# Security and Architecture Imports (Poisoning Packages)

These are npm packages provided by Next.js/React that act as guardrails. Developers call them poisoning packages because if they are imported into the wrong environment, they intentionally crash the build to prevent security leaks.

\vspace{0.5cm}
## import "server only"

It ensures modules containing sensitive data (like database passwords or API keys) never accidentally slip into the user's browser.

\vspace{0.5cm}
## import "client only"

The exact opposite of server only. You use this to mark files that rely strictly on browser-only APIs (like window, document or local storage).

Importing client only tellls Next.js: Do not even attempt to run this code during server-side pre-rendering.

\newpage
# Cheat Sheet: Directives & Poisoning Packages

\begin{tabular}{|l|l|l|p{8cm}|}
\hline
    Tool & 
    Type & 
    Where does it run? & 
    Main Purpose \\
\hline
    use client &
    Directive &
    Server -> Client &
    Marks a boundary where React can use state and hooks. \\
\hline
    use server &
    Directive &
    Server &
    Exposes a server-side function so the client can call it. \\
\hline
    use cache &
    Directive &
    Server &
    Caches the output of a component or data fetch. \\
\hline
    server-only &
    Import &
    Server &
    Blocks code from being bundled into de browser. \\
\hline
    client-only &
    Import &
    Client &
    Blocks code from being run on the Node.js server. \\
\hline
    useActionState &
    Hook &
    Client &
    Handles form states linked to Server Actions. \\
\hline
\end{tabular}
