# tbj606f-kernel-build

用于 Lenovo TB-J606F（m11_prc_wifi / J606F，Android 12，内核 `4.19.157-perf+`）的
只读分析构建仓库，**不用于刷机**。仅构建同配置 4.19.157 内核以导出
`vmlinux` / `System.map` / 结构体布局 / 关键函数反汇编，供 CVE-2026-43499
（GhostLock）研究中的偏移与栈布局分析使用。

## 来源

- 内核源码：`adazem009/kernel_lenovo_tbj606`，分支 `lineage-19.1`，固定提交
  `4132b38a2e9c58d5b309f9effe4fb6ac4f25656e`（GitHub tarball；其 sha256 记录在
  Actions 的 `kernel-source.sha256` 产物中）。
- 内核配置：`config/tbj606f_defconfig` 来自目标设备 `/proc/config.gz` 的解压内容
  （sha256 `816f9eb1abc1ca82251ef4f775988813f1136c4d7e8936b5778d9c31d8aa6efd`），
  与 ZUI 14.0.147 构建对应。
- 工具链：`CC0126/qcom-clang-prebuilt-qdevnet` 分支 `10.0.0.7`（Qualcomm clang
  10.0.7 for Android NDK，与设备内核 banner 中的编译器一致）；链接使用
  `aarch64-linux-gnu-ld`（GNU binutils）。
- 注意：Lenovo 没有公开 Android 11/12 的 4.19.157 内核源码（官方开源门户只有
  Android 10 的 4.19.95），因此本仓库构建产物只是**近似布局参考**，不能保证与设备
  2023-04 厂商内核逐字节一致。

## 使用

在 GitHub Actions 中手动触发 `Build TB-J606F 4.19.157 kernel (analysis)`，下载
`tbj606f-kernel-4.19.157-analysis` artifact。产物包含：

- `System.map`、`config.actual`、`Image`
- `vmlinux.gz`
- `pahole_*.txt`（task_struct / cred / rt_mutex_waiter / pipe_inode_info /
  file_operations / configfs_buffer / mm_struct / page）
- `disasm_*.txt`（do_futex、futex_wait_requeue_pi、futex_requeue、
  rt_mutex_start_proxy_lock、remove_waiter、rt_mutex_adjust_prio_chain、
  ashmem_*、configfs_*、generic_file_splice_read）

## 边界

- 本仓库只编译内核用于静态分析；不刷写、不签入设备工作区文档/证据。
- 不包含任何凭据或个人数据。
