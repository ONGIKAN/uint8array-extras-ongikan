# uint8array-extras-ongikan

> ONGIKAN variant of [`uint8array-extras`](https://github.com/sindresorhus/uint8array-extras) — useful utilities for working with [`Uint8Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array) (and [`Buffer`](https://nodejs.org/api/buffer.html)).

It's time to [transition from `Buffer` to `Uint8Array`](https://sindresorhus.com/blog/goodbye-nodejs-buffer), and this package helps fill in the gaps. Note that `Buffer` is a `Uint8Array` subclass, so you can use this package with `Buffer` too. This package is tree-shakeable and browser-compatible.

## Upstream & baseline

| | |
| --- | --- |
| Upstream repository | https://github.com/sindresorhus/uint8array-extras |
| Upstream baseline version | `v1.6.0` |
| Upstream commit | `339e05832ab40e45f505980524f053405276702f` |
| Upstream license | MIT (see [`license`](license); copyright (c) Sindre Sorhus) |

This repository is a modified fork. The upstream `license` file and its copyright
line are retained verbatim; see [`NOTICE`](NOTICE) for provenance.

## What ONGIKAN changed on top of v1.6.0

1. **Added `getUintLE(view)`** — a little-endian companion to the existing
   `getUintBE` reader. It reads a 1–6 byte `DataView` as an unsigned number in
   little-endian order (up to 48-bit), mirroring the byte-length handling of
   `getUintBE`. (`index.js`, `index.d.ts`, `test.js`)
2. **Added an optional `fromIndex` search offset to `indexOf`** — `indexOf(array, value, {fromIndex})`
   starts searching at the given position; negative or non-finite offsets are
   clamped to `0`, and an offset past the end of the array returns `-1`.
   `includes(array, value, options)` forwards its options to `indexOf` so the
   same offset applies. Default behavior (no options) is unchanged.
   (`index.js`, `index.d.ts`, `test.js`)
3. **Added an optional `delimiter` to `uint8ArrayToHex`** — `uint8ArrayToHex(array, {delimiter})`
   inserts the delimiter string between consecutive byte pairs (for example `':'`
   or `' '`). The default `delimiter` is `''`, which keeps the upstream output
   byte-for-byte identical. (`index.js`, `index.d.ts`, `test.js`)

All three changes ship with tests in `test.js` (AVA) and type checks in
`index.d.ts` (TypeScript).

## Install

```sh
npm install uint8array-extras-ongikan
```

## Usage

```js
import {concatUint8Arrays} from 'uint8array-extras-ongikan';

const a = new Uint8Array([1, 2, 3]);
const b = new Uint8Array([4, 5, 6]);

console.log(concatUint8Arrays([a, b]));
//=> Uint8Array [1, 2, 3, 4, 5, 6]
```

```js
import {getUintLE, indexOf, uint8ArrayToHex} from 'uint8array-extras-ongikan';

const bytes = new Uint8Array([0xab, 0x90, 0x78, 0x56, 0x34, 0x12]);

console.log(getUintLE(new DataView(bytes.buffer)));
//=> 20015998341291

console.log(indexOf(bytes, new Uint8Array([0x78, 0x56]), {fromIndex: 1}));
//=> 2

console.log(uint8ArrayToHex(bytes, {delimiter: ':'}));
//=> 'ab:90:78:56:34:12'
```

## API

The upstream API surface is retained unchanged. The ONGIKAN additions and adjusted
signatures are documented below; see the upstream README for the full original
reference.

### `getUintBE(view: DataView): number`

Read `DataView#byteLength` number of bytes from the given view, up to 48-bit, in
big-endian order. Replacement for [`Buffer#readUIntBE`](https://nodejs.org/api/buffer.html#bufreaduintbeoffset-bytelength).

### `getUintLE(view: DataView): number` — ONGIKAN addition

Read `DataView#byteLength` number of bytes from the given view, up to 48-bit, in
**little-endian** order. Companion to `getUintBE`.

```js
import {getUintLE} from 'uint8array-extras-ongikan';

const byteArray = new Uint8Array([0xab, 0x90, 0x78, 0x56, 0x34, 0x12]);

console.log(getUintLE(new DataView(byteArray.buffer)));
//=> 20015998341291
```

### `indexOf(array: Uint8Array | ArrayBuffer, value: Uint8Array | ArrayBuffer, options?: {fromIndex?: number}): number`

Find the index of the first occurrence of the given sequence of bytes (`value`)
within the given `Uint8Array` (`array`). Replacement for [`Buffer#indexOf`](https://nodejs.org/api/buffer.html#bufindexofvalue-byteoffset-encoding).

- `options.fromIndex` — Position to start searching at. Negative or non-finite
  values are clamped to `0`. Default: `0`.

```js
import {indexOf} from 'uint8array-extras-ongikan';

const byteArray = new Uint8Array([0x12, 0x34, 0x56, 0x78, 0x90, 0xab, 0x12, 0x34]);

console.log(indexOf(byteArray, new Uint8Array([0x78, 0x90])));
//=> 3

console.log(indexOf(byteArray, new Uint8Array([0x12, 0x34]), {fromIndex: 1}));
//=> 6
```

### `includes(array: Uint8Array | ArrayBuffer, value: Uint8Array | ArrayBuffer, options?: {fromIndex?: number}): boolean`

Checks if the given sequence of bytes (`value`) is within the given `Uint8Array`
(`array`). Returns true if the value is included, otherwise false. `options.fromIndex`
is forwarded to `indexOf`.

### `uint8ArrayToHex(array: Uint8Array | ArrayBuffer, options?: {delimiter?: string}): string`

Convert a `Uint8Array` to a Hex string. Replacement for [`Buffer#toString('hex')`](https://nodejs.org/api/buffer.html#buftostringencoding-start-end).

- `options.delimiter` — String inserted between consecutive byte pairs.
  Default: `''` (no separator).

```js
import {uint8ArrayToHex} from 'uint8array-extras-ongikan';

const byteArray = new Uint8Array([72, 101, 108, 108, 111]);

console.log(uint8ArrayToHex(byteArray));
//=> '48656c6c6f'

console.log(uint8ArrayToHex(byteArray, {delimiter: ':'}));
//=> '48:65:6c:6c:6f'
```

### Other upstream functions

The following upstream functions are unchanged and are documented in the [upstream README](https://github.com/sindresorhus/uint8array-extras#api):
`isUint8Array`, `assertUint8Array`, `assertUint8ArrayOrArrayBuffer`, `toUint8Array`,
`concatUint8Arrays`, `areUint8ArraysEqual`, `compareUint8Arrays`, `uint8ArrayToString`,
`stringToUint8Array`, `uint8ArrayToBase64`, `base64ToUint8Array`, `stringToBase64`,
`base64ToString`, `hexToUint8Array`.

## Run tests

Requires Node.js 18+ (verified on Node.js 22).

```sh
npm install
npm test
```

`npm test` runs the upstream test chain unchanged: [`xo`](https://github.com/xojs/xo)
(lint) → [`ava`](https://github.com/avajs/ava) (unit tests) → `tsc --lib es2023`
(type check on `index.d.ts`).

## License

MIT © Sindre Sorhus (upstream); ONGIKAN modifications are distributed under the
same MIT terms. See [`license`](license) and [`NOTICE`](NOTICE).
