# Node WASM 构建说明（基于 web）

本文说明 web 目录下 wasm-node 的编译流程、命令和产物位置。

## 前置条件

- 按根目录 `README.md` 的 Development/Build Prerequisites 准备环境（Emscripten、CMake、Ninja、Node 等）
- 安装 web 依赖：

```bash
cd web
npm install
```

## 常用命令

```bash
cd web

# 完整构建：先编译 wasm，再打包 JS/类型
npm run build:node

# 只打包 JS/类型（要求已有 web/lib-node/libpag.wasm）
npm run build:js:node
```

## 编译流程（wasm-node）

1. `npm run build:node` 先执行 `node script/cmake.demo.js -a wasm-node`。
   - `web/script/cmake.demo.js` 会调用根目录 `build_pag`。
   - 编译产物生成 `web/src/wasm-node/libpag.wasm`，然后复制到 `web/lib-node/libpag.wasm`。
2. 随后执行 `npm run build:js:node`。
   - Rollup 使用 `ARCH=wasm-node`，输出到 `web/lib-node/`。
   - `web/script/update.pag.import.js` 将 `web/src/pag.ts` 的 import 改成 `./wasm-node/libpag` 以便打包。
   - `web/script/restore.replace.js` 会在打包后恢复 `web/src/pag.ts`。
   - `tsc -p web/tsconfig.type.json` 生成类型到 `web/types/`，并复制 `web/tsconfig.json` 到 `web/types/web/`。

## 产物位置

- WASM：`web/lib-node/libpag.wasm`
- JS：`web/lib-node/libpag.umd.js`、`web/lib-node/libpag.min.js`、`web/lib-node/libpag.esm.js`、`web/lib-node/libpag.cjs.js`
- Types：`web/types/*`
- Demo：`web/demo/wasm-node/libpag.js`

## 调试构建

```bash
cd web
npm run build:debug:node
```
