# zustand-chrome-storage

[Zustand](https://github.com/pmndrs/zustand) `persist` storage backed by the
[`chrome.storage`](https://developer.chrome.com/docs/extensions/reference/api/storage)
API (`local`, `sync` and `session` areas), for Chrome extensions.

Maintained by [Anytech](https://anytech.click)
([GitHub](https://github.com/anytech-click)). Source and issues:
<https://github.com/anytech-click/zustand-chrome-storage>.

This package works inside Chrome extensions only. It needs the `"storage"`
permission in the extension's manifest, and the area you pick must exist in the
browser.

## Install

```sh
npm install zustand-chrome-storage zustand
```

`zustand` (`>=4.5.0 <6`) is a peer dependency. Types for `chrome` come from
[`@types/chrome`](https://www.npmjs.com/package/@types/chrome) if you want them;
the package does not require it.

## Usage

Pass one of the getters to `createJSONStorage` and use the result as the
`storage` option of `persist`:

```ts
import { create } from "zustand";
import { createJSONStorage, persist } from "zustand/middleware";
import {
  getChromeLocalStorage,
  getChromeSessionStorage,
  getChromeSyncStorage,
} from "zustand-chrome-storage";

type FishState = { fishes: number; addAFish: () => void };

export const useFishStore = create<FishState>()(
  persist(
    (set, get) => ({
      fishes: 0,
      addAFish: () => set({ fishes: get().fishes + 1 }),
    }),
    {
      name: "food-storage", // key in chrome.storage.local
      storage: createJSONStorage(getChromeLocalStorage),
    }
  )
);
```

Use `getChromeSyncStorage` for `chrome.storage.sync` or
`getChromeSessionStorage` for `chrome.storage.session` in the same way.

Each getter checks that its area exists and throws
`chrome.storage.<area> is unavailable` if not. `createJSONStorage` catches that
error, so a store created where Chrome storage is missing (for example in a
test or on the server) works without persisting instead of crashing at import.

Values are stored as the JSON string `persist` produces, under the `name` you
give. A `chrome.runtime.lastError` makes the read, write or remove reject with
an `Error`.

## API

All exports are from `zustand-chrome-storage`.

| Export | Description |
| --- | --- |
| `getChromeLocalStorage()` | Returns a `StateStorage` for `chrome.storage.local`. Throws if the area is unavailable. |
| `getChromeSyncStorage()` | Same, for `chrome.storage.sync`. |
| `getChromeSessionStorage()` | Same, for `chrome.storage.session`. |
| `ChromeLocalStorage`, `ChromeSyncStorage`, `ChromeSessionStorage` | The `StateStorage` objects themselves, kept for existing code. They resolve the area on each call. Prefer the getters. |
| `getChromeStorageArea(area)` | Returns the raw `chrome.storage` area for `"local"`, `"sync"` or `"session"`. Throws if unavailable. |
| `createChromeStorage(areaOrGetter)` | Builds a `StateStorage` from any area-like object `{ get, set, remove }` or a function returning one. Useful for tests or custom areas. |
| `ChromeStorageArea`, `ChromeStorageAreaName` | Types. |

## Development

```sh
npm install
npm test   # builds with microbundle, type-checks test/types.ts, runs node --test
```

## License

ISC, as declared in `package.json`.
