# Pixel 3 Kernel Patches for ReSukiSU

Pixel 3 (blueline/sargo) 内核编译补丁集，集成 **SuSFS** 与 **KPM** 支持，用于构建 **ReSukiSU** 版本的 root 内核。

> 本仓库中的补丁脚本与文件大部分源自 [NonGKI_Kernel_Build_2nd](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd)，此处仅针对 Pixel 3 (4.9 内核) 做微调适配。

## 补丁内容

### SuSFS (Su Compatibility + Hiding)

| 文件 | 说明 |
|------|------|
| `susfs_inline_hook_patches.sh` | SuSFS v2.1.00 inline hook 补丁脚本，对 exec、open、stat、devpts、input 等内核文件打补丁以支持 Su 兼容模式与隐藏 |
| `susfs_patch_4.9.patch` | 针对 4.9 内核的 SuSFS 补丁文件 |
| `syscall_hook_patches.sh` | 系统调用 hook 补丁脚本，覆盖 execveat、faccessat、read、stat、setresuid 等系统调用 |

### SELinux Backport

| 文件 | 说明 |
|------|------|
| `backport_selinux_patches.sh` | SELinux `selinux_inode()` / `selinux_cred()` 辅助函数 backport 补丁，适配 4.9 等低版本内核 |
| `backport_kernel_read_and_kernel_write_4.9.patch` | 4.9 内核 `kernel_read` / `kernel_write` 回移植补丁 |
| `set_memory_to_49_and_low.patch` | `set_memory` 相关补丁，用于 4.9 及更低版本内核 |

### HideStuff

| 文件 | 说明 |
|------|------|
| `HideStuff/function_hide_stuff.cocci` | SmPL (Coccinelle) 语义补丁 — 函数级隐藏 |
| `HideStuff/function_hide_stuff_partii.cocci` | SmPL 语义补丁 — 函数级隐藏（第二部分） |
| `HideStuff/added_show_vma_header_prefix_fake.cocci` | SmPL 语义补丁 — VMA header 伪装 |

### Re:Kernel

| 文件 | 说明 |
|------|------|
| `Rekernel/rekernel_patches.sh` | Re:Kernel 补丁脚本，修改 binder / binder_alloc / signal 以支持进程冻结唤醒 |
| `Rekernel/rekernel_extra.patch` | Re:Kernel 额外补丁文件 |

## 致谢

- [**ReSukiSU**](https://github.com/ReSukiSU/ReSukiSU) — ReSukiSU 内核级 root 解决方案
- [**NonGKI_Kernel_Build_2nd**](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) — Non-GKI 内核编译参考项目

## 适用内核版本

本仓库主要面向 Pixel 3 的 **4.9** 内核，其他版本可能需要酌情调整。

## 许可证

请参阅各上游项目的许可证条款。
