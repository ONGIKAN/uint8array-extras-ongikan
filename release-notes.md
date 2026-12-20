# Release v1.6.0-ongikan.1

## 改了什么

- 新增 `getUintLE(view)`：`getUintBE` 的小端序配套读取器，按 1–6 字节 `DataView` 读取无符号整数（最高 48-bit），字节长度处理与 `getUintBE` 对齐。
- `indexOf(array, value, {fromIndex})` / `includes(array, value, options)`：新增可选 `fromIndex` 搜索起点；负值或非有限值钳制到 `0`，越界返回 `-1`；不传选项时行为与上游完全一致。
- `uint8ArrayToHex(array, {delimiter})`：新增可选分隔符，在相邻字节对之间插入（如 `':'`、`' '`）；默认 `delimiter` 为 `''`，输出与上游逐字节一致。
- 测试：52 个 AVA 用例覆盖以上三项；`xo` lint 与 `tsc --lib es2023` 类型检查通过。

## 怎么验证的

- 环境：Node.js v22.23.4 / npm 10.9.9，Linux 云主机；未使用 apt / sudo 安装任何系统级工具链，仅 `npm install` 安装开发依赖。
- 上游基线 v1.6.0（commit `339e05832ab40e45f505980524f053405276702f`）先在本机跑通：`npm test` 48 tests passed，退出码 0。
- 在基线之上完成三项改动后再次 `npm test`：`xo` → `ava`（52 tests passed）→ `tsc --lib es2023 index.d.ts`，退出码 0。
- 上游 `license` 文件与版权行原样保留未改；ONGIKAN 改动部分按上游 MIT 许可分发，见 `NOTICE`。

## 没验证什么

- 未在 Node.js 18 / 20 / 24、Windows 或 macOS 上运行测试（上游 engines 为 `>=18`，本次仅在 Node 22 / Linux 验证）。
- 未发布到 npm registry；包名 `uint8array-extras-ongikan` 仅在本仓 `package.json` 内声明。
- 未做浏览器端打包产物验证与性能基准；仓内 `benchmark.mjs` 未运行。
