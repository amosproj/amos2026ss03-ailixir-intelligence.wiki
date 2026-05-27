# Frontend Architecture

This document describes how the Ailixir frontend is structured.
## Tech stack

### App runtime

| Technology | Purpose |
| --- | --- |
| Expo SDK 55 | Mobile and web application runtime |
| React 19 | UI rendering model |
| React Native 0.83 | Native view layer |

### State and data

| Technology | Purpose |
| --- | --- |
| Jotai | Auth state and lightweight global state |
| TanStack Query | Server-state cache, refetching, and request lifecycle |
| Axios | HTTP client for backend API calls |

### UI system

| Technology | Purpose |
| --- | --- |
| Tamagui | Cross-platform styling and layout primitives |

### Backend integration

| Technology | Purpose |
| --- | --- |
| Firebase Auth | User identity and session state |
| Firebase client SDK | Auth listener and sign-in/out flows |

## Frontend Repository layout

```text
src/
├── app/                    # expo-router screens and layouts
│   ├── (auth)/             # login and signup flow
│   └── (private)/          # authenticated app experience
├── components/             # atoms, molecules, organisms
├── hooks/                  # data and upload hooks
├── lib/                    # Firebase, axios, and auth state
├── tamagui/                # tokens, themes, and UI configuration
└── constants/              # copy and typography helpers
```


## Route protection

Route protection is handled with `Stack.Protected` guards:

- authenticated users go to the `(private)` stack
- unauthenticated users go to the `(auth)` stack

This keeps the auth boundary in one place instead of scattering it across screens.

### Public/auth screens

The auth stack under `src/app/(auth)/` contains the sign-in and sign-up flow, which can be accessed before the user is authenticated

### Private screens

The private stack under `src/app/(private)/` contains the main application experience:

- `index.tsx` is the dashboard with quick actions and recent chats
- `documents/index.tsx` is the document overview and entry point for upload/capture flows
- `documents/[id].tsx` shows a single document
- `documents/upload.tsx` and `documents/capture.tsx` handle file acquisition
- `chats/index.tsx` and `chats/[id].tsx` handle chat navigation
- `settings.tsx` shows the signed-in user and logout action

## Component architecture

The codebase uses a small design system pattern:

- atoms in `src/components/atoms/`
- molecules in `src/components/molecules/`
- organisms in `src/components/organisms/`


