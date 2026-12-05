---
name: reasonr-primitive
description: Order and implement a ReasonR primitive — a screen block the standard catalog does not have — declared in the model (src/primitives/*.rr) and implemented in TypeScript and React for the web runtime (a platform's UI package such as pilot-ui), with its props from the model, its test-driver attributes, its tests and its configuration. Use when a screen needs a control or a view no standard primitive gives (a card form, a softphone, a point on a map, a device token), or when a primitive's implementation must change.
---

# Primitives

A model says which primitive is where; a primitive's implementation decides how it looks and behaves. When the catalog has none for the case, the product engineer **orders** one: declares it in the model, and the automatic UI draws a stand-in until a UI developer implements it.

## Order it in the model

```rr
# src/primitives/push.rr

## The device's push token: the browser's push subscription with the
## company's push key; without one, in test mode, a token the device keeps.
primitive PushToken
  binds(input string)
```

- `binds(input T)` is an input (a form's field: `token(PushToken)`); `binds(V)` or `binds(page<Row> | list<Row>)` shows data, with `field<Row>` parameters (`Softphone(extension: extension, desk: desk)`).
- The layout uses it like any other: `Edit(Driver.RegisterDevice) token(PushToken)`. `reasonr check` is green before the implementation exists; the engine warns (C0016) that the build has none.

## Implement it on the web

In the platform's UI package (pilot-ui: `web/primitives/`):

1. `npm run types` regenerates `primitives/reasonr-ui.ts` from the model (`PushTokenProps`: `value`, `onChange`, `error`, `caption`, `rr`). Commit it: CI checks it matches the model.
2. `web/primitives/PushToken.tsx` exports the component by default; the file's name is the primitive's (`virtual:reasonr/primitives` collects them).
3. Spread `rr.root` on the root element and `rr.input("value")` on the input element: the web test driver finds the place by them.
4. Configuration is build-time (`VITE_PUSH_KEY`, `VITE_PBX_WS`); a default works in test mode (Stripe's test cards, a token the device keeps).
5. Keep what touches the world behind an injectable function (`make: UAFactory` for JsSIP, a storage for `localStorage`) so the tests drive it.

```tsx
export default function PushToken({ value, onChange, error, rr }: PushTokenProps) {
  useEffect(() => { if (!value) void subscribe().then((t) => onChange(t ?? deviceToken())); }, [value, onChange]);
  return (
    <Space direction="vertical" {...rr.root}>
      <Typography.Text {...rr.input("value")}>{value ? `This device: ${value}` : "Asking the device…"}</Typography.Text>
      {error && <Typography.Text type="danger">{error}</Typography.Text>}
    </Space>
  );
}
```

## Test it

Vitest with Testing Library, as the package's other primitives:

- it is the platform's primitive: `expect(std.X).toBeUndefined(); expect({ ...std, ...own }.X).toBe(X)`;
- what it gives (`onChange` with the value) and shows, with a fake of what it touches;
- the degraded paths: no microphone, no push key, no network.

Then `npm run typecheck`, `npm test`, `npm run build`, and the model's web tests with `reasonrd dev --ui <the build>` or the platform image.

## Rules that bite

- Plain HTTP on a LAN address has no `crypto.randomUUID`: use `crypto.getRandomValues`.
- A browser asks for permissions (microphone, notifications) once; answer the "denied" path in the UI, not with an exception.
- A primitive does not call the API: it gives values to its form or shows the data it is bound to; actions are the layout's.
- The primitive's texts are the platform's: keep them short and plain; the model's texts label the fields around it.
