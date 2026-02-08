# Nuxt + Cloudflare Pages `#imports` Resolution Bug

Minimal reproduction for a Nitro dev server error when using **cloudflare-pages** preset with Nuxt 4 (`compatibilityVersion: 5`) and `compatibilityDate: 'latest'`.

## Bug

Nitro's own cloudflare dev plugin (`nitropack/dist/presets/cloudflare/runtime/plugin.dev.mjs`) imports from `#imports`, which resolves to `.nuxt/imports`. This file does not exist — only `.nuxt/imports.d.ts` is generated.

### Error (dev)

```
[nitro] ERROR Error: Could not load /path/to/.nuxt/imports
  (imported by nitropack/dist/presets/cloudflare/runtime/plugin.dev.mjs):
  ENOENT: no such file or directory, open '/path/to/.nuxt/imports'
```

### Root cause

`nitropack/dist/presets/cloudflare/runtime/plugin.dev.mjs` line 1:

```js
import { useRuntimeConfig, getRequestURL } from "#imports";
```

`#imports` is a virtual module that should be resolved by Nuxt/Nitro's build pipeline, but in dev mode with `compatibilityVersion: 5`, it resolves to the physical path `.nuxt/imports` — a file that is never generated (only `imports.d.ts` exists).

## Reproduction steps

```bash
pnpm install
rm -rf .nuxt node_modules/.cache
pnpm dev
```

### Expected

Dev server starts without errors.

### Actual

```
[nitro] ERROR Error: Could not load .nuxt/imports ...
```

## Trigger conditions (ALL required)

| Config | Value |
|--------|-------|
| `future.compatibilityVersion` | `5` |
| `compatibilityDate` | `'latest'` |
| `nitro.preset` | `'cloudflare-pages'` |

Removing ANY of these three makes the error disappear.

## Environment

- **Nuxt**: 4.3.1
- **Nitro**: 2.13.1
- **Vite**: 7.3.1
- **Vue**: 3.5.27
- **Node**: v24.x
- **OS**: macOS (Apple Silicon)
- **Package Manager**: pnpm 10.x
