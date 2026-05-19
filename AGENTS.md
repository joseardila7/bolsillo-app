# bolsillo-app

Expo v55 app with file-based routing (`expo-router`). Read the exact versioned docs at https://docs.expo.dev/versions/v55.0.0/ before writing any code.

## Commands

| What | Command |
|------|---------|
| Install deps | `npm install` |
| Dev server | `npx expo start` |
| Run on Android | `npm run android` |
| Run on iOS | `npm run ios` |
| Run on web | `npm run web` |
| Lint | `npm run lint` |
| Reset to blank | `npm run reset-project` |

No test framework is configured yet.

## Architecture

- **Entry**: `expo-router/entry` (package.json `"main"`)
- **Routes**: `src/app/` — file-based routing. `_layout.tsx` is the root layout.
- **Path aliases**: `@/*` → `./src/*`, `@/assets/*` → `./assets/*`
- **Components**: `src/components/` — some have `.web.tsx` platform-specific variants
- **Hooks**: `src/hooks/` — color scheme / theme
- **Constants**: `src/constants/theme.ts` — spacing, sizing tokens
- **Global CSS**: `src/global.css` — CSS custom properties for fonts only (not Tailwind)

## Key quirks

- **React 19** + **React Native 0.83** — do not assume older API patterns
- **reactCompiler** enabled in `app.json` experiments — avoid manual `useMemo`/`useCallback` unless necessary
- **typedRoutes** enabled — route types are generated under `.expo/types/`
- **Web output**: static (`"output": "static"` in app.json)
- **Native dirs** (`/ios`, `/android`) are gitignored — they are generated, do not hand-edit
- **Env files**: `.env*.local` is gitignored; Expo loads these automatically
