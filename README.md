# Pokemon Go Away

Pest removal, same day.

## Getting started

1. Unzip this folder somewhere you will find it again.
2. Open the folder in VS Code.
3. In the terminal, run `npm install`.
4. Run `npm run dev` and open the address it prints.

The list of pests comes from a public API. Nothing in here is finished.

## Async Components
- As of now only server components can be async
- `await` goes straight in the component body. No `useEffect or `useState`

## Sever to Client
-  a server component can fetch and hand the result down as a prop

## loading.tsx
- the filename is fixed, Next.JS looks for it next to the page
- Shown while the page is still waiting for it's data
