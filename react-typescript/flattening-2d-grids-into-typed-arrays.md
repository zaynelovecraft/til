# Flattening 2D Grids into Typed Arrays (`Uint8Array` / `Uint16Array`) for 60fps UIs

> Date: 2026-12-12

When building dense browser visualizations, heatmaps, or interactive grids with hundreds of thousands of cells, storing state as a nested 2D array of objects (`grid[y][x] = { id, active }`) causes heavy V8 memory overhead, pointer chasing across row arrays, and garbage-collection frame drops when cloning objects.

Flattening the grid into a single 1D **Typed Array** stores every row back-to-back in one contiguous block of raw bytes and maps `(x, y)` with `y * width + x`:

```ts
const WIDTH = 2000;
const HEIGHT = 1000;

// 2,000,000 cells = 2 MB (1 byte/cell) + 4 MB (2 bytes/cell)
const flags = new Uint8Array(WIDTH * HEIGHT);
const state = new Uint16Array(WIDTH * HEIGHT);

const index = (x: number, y: number) => y * WIDTH + x;
const ID_MASK = 0xfff; // 12 bits (0–4095)
const ACTIVE_BIT = 1 << 12;

export function setCell(x: number, y: number, id: number, active: boolean) {
  const i = index(x, y);
  state[i] = (id & ID_MASK) | (active ? ACTIVE_BIT : 0);
}
```

### Takeaway

Keep plain JS objects for normal app state, but switch to flat Typed Arrays (`Uint8Array`, `Uint16Array`, `Float32Array`) plus a Web Worker whenever a dense client dataset starts triggering GC pauses or blocking the 16.6ms frame budget.
