# Rymos

Rymos 是用 Rym 语言实现的异步框内核操作系统，专为 LoongArch64 指令集设计。

## 架构

- **base 环** — 特权层，直接对接 LoongArch 硬件（CSR、TLB、MMIO）
- **safe 环** — OS 服务层（异步调度器、文件系统、网络栈、设备驱动）
- **runtime** — 用户态异步运行时库
- **apps** — 随系统附带的应用（shell、httpd 等）

## 目标平台

**龙芯 LoongArch64**（LA64），可在 QEMU `loongarch64` target 上验证。

## 仓库结构

```
base/       特权框架（内存、中断、上下文切换、硬件 I/O）
safe/       异步 OS 服务（调度器、文件系统、网络栈、驱动）
runtime/    用户态异步运行时
apps/       shell、httpd 等
```

## 关联项目

- [rym](https://github.com/anxiong2025/rym) — Rym 编程语言
