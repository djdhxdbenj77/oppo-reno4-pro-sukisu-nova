# OPPO Reno4 Pro 5G 临时 Root + SukiSU Nova 交接文档

更新时间：2026-12-21 03:28（Asia/Shanghai）

## 1. 目标与最终结果

- 目标：在不解锁 BL、不刷 KernelSU 的前提下，用临时 root 方案让 SukiSU Nova 管理器正常工作。
- 结果：已成功。SukiSU Nova 显示“工作中”，不再出现“获取 Root 失败”。
- 方案组成：
  1. 用 `gl_pdnm00`（GhostLock 适配版）在同一 aShell Shizuku 会话里拿临时 root（uid=0、SELinux Permissive、root 命令通道）。
  2. 加载自编译内核模块 `pdnm00-debug10.ko`，用 `ksu_patch_text` 把 ColorOS 的 `oplus_root_check_succ` 和 `oplus_root_reboot` 首条指令改成 `ret`，绕开 `OPLUS_ROOT_CHECK` 杀进程逻辑。
  3. 强行停止并重新打开 SukiSU Nova（`com.sukisu.nova`），管理器保持“工作中”。

## 2. 设备信息

- 机型：OPPO Reno4 Pro 5G，型号 PDNM00
- 芯片：高通骁龙 765G（SM7250）
- 系统：ColorOS V12.1，Android 12
- 内存/存储：8GB / 128GB
- 固件：`PDNM00_11_F.13`
- 内核：`4.19.157-perf+`，构建 `#1 SMP PREEMPT Wed Aug 16 22:01:59 CST 2023`
- vermagic：`4.19.157-perf+ SMP preempt mod_unload modversions aarch64`
- 管理器：SukiSU Nova v3.0.0 / 35000，包名 `com.sukisu.nova`，UID 10316，进程名 `u_0_a316`
- 工具：aShell（Shizuku 模式，uid=2000）、MT 管理器、Termux

## 3. 为什么之前一直失败（根因）

ColorOS 内核开启了 `CONFIG_OPLUS_ROOT_CHECK` 保护：

- 每个系统调用进入时记录 uid/euid/fsuid，返回时比较。
- 如果非 root 进程在系统调用过程中被改成 root，会依次调用 `oplus_root_check_succ`、`oplus_root_reboot`，最后 `do_group_exit(9)` 杀掉进程。
- 内核日志会打印 `[OPLUS_ROOT_CHECK]:Kill the process of escalation...`。
- 因此 ksud / minisu 用 ioctl 拿到 root 的瞬间，进程在返回用户空间前就被 SIGKILL，表现为“管理器获取 Root 失败”、进程瞬间消失。
- 只有进入系统调用时 uid=0 的任务，或者 `is_unlocked()` 为真（读取全局 `g_boot_state`，等于 1）时跳过检查。

### 关键符号地址（固件 PDNM00_11_F.13）

- `oplus_invoke_syscall = 0xffffff80080a64c8`
- `oplus_root_check_succ = 0xffffff80080a5e50`
- `oplus_root_reboot = 0xffffff80080a6098`
- `is_unlocked = 0xffffff80080a64b0`
- `g_boot_state = 0xffffff800a0bf478`
- `do_group_exit = 0xffffff80080c4438`

### 走过的弯路（不要再重复）

- 直接写 `g_boot_state = 1` 会死机：该变量所在页面是只读的，写入触发内核崩溃。
- 早期小模块 `pdnmguard.ko` 编译时缺少 `compat/compat419.h`，struct module 的 init 偏移错（0x170 应为 0x178），模块加载了但 init 没执行，无效果。
- `pdnmguard2.ko` 能执行但同样是直接写 `g_boot_state`，会导致死机，已废弃。
- 各种 ksud 转发程序、minisu 替身、sutest 测试只能证明被 signal 9 杀死，没有解决问题。

## 4. 当前有效文件与位置

### 手机上

| 文件 | 位置 | 说明 |
|---|---|---|
| 临时 root 程序 | `/data/local/tmp/gl_pdnm00` | GhostLock 适配版，必须保留 |
| 内核模块 | `/sdcard/Download/pdnm00-debug10.ko` | md5 `0e1042020b2ed6d2930d03a7217dbbfc`，412928 字节 |
| 模块运行副本 | `/data/local/tmp/kernelsu-pdnm00.ko` | 脚本自动复制 |
| 一键脚本 | `/sdcard/Download/ksu-up.bin` | 下载链接见下 |
| root 命令通道 | `/data/local/tmp/rootcmd.sh`、`/data/local/tmp/rootout` | rootd 每秒检查并执行，执行后自动删 rootcmd.sh |
| 管理器原版库备份 | `/data/local/tmp/libksud_orig`、`/data/local/tmp/ksudpath` | 管理器 native 库当前已还原为原版 |
| 其他测试残留 | `/data/local/tmp/minisu*`、`sutest*`、`ksudwrap*` 等 | 已不用，可忽略，勿删 gl_pdnm00 和 libksud_orig |

### 下载链接（保持 pomf2.lain.la 直链）

- 一键脚本 `ksu-up.bin`：https://pomf2.lain.la/f/ca43p6mk.bin
- 内核模块 `pdnm00-debug10.ko`：https://pomf2.lain.la/f/h7n7cvsj.ko

### 电脑工作目录（Buffy 工作区 `/mnt/archil/buffy/work`）

- `pdnm00_boot/vmlinux.elf`：从 boot.img 提取的内核
- `pdnm00_ksu/sukisu/`：SukiSU Nova 模块源码、编译脚本 `build.sh`、补丁 `patches/`（到 `0030-patch-oplus-root-guard.patch`）
- `pdnm00_ksu/sukisu/guard/`：早期小模块源码（已废弃）
- `pdnm00_ksu/sukisu/pdnm00-debug10.ko`：当前有效模块
- `pdnm00_work/ksu-up.sh`、`ksu-up.bin`：一键脚本源文件
- `pdnm00_work/minisu*.c`、`sutest*.c`、`ksudwrap*.c`：调试历史
- `files/`：用户发来的 aShell 日志

## 5. 日常使用方法（每次手机重启后）

重启后临时 root 和内核模块都会消失，需要重新执行一次。前提：`/sdcard/Download/pdnm00-debug10.ko` 和 `/sdcard/Download/ksu-up.bin` 仍在，`/data/local/tmp/gl_pdnm00` 仍在。

1. 打开 aShell，保持 Shizuku 授权会话。
2. 输入并执行：

```sh
sh /sdcard/Download/ksu-up.bin
```

3. 脚本会自动完成：
   - 后台运行 `gl_pdnm00` 拿临时 root；
   - 等待 root 通道就绪；
   - 通过 `/data/local/tmp/rootcmd.sh` 用 root 权限加载内核模块；
   - 检查 `insmod=0` 和补丁结果 `r1=0 ... r2=0`；
   - 强行停止并打开 SukiSU Nova。
4. 看到 `[1/3]`、`[2/3]`、`[3/3]`、`完成` 后，管理器应显示“工作中”。
5. 不要关闭 aShell 的这个会话，关闭后临时 root 失效；手机重启后重新跑脚本即可。

## 6. 脚本内部实际执行的命令（备查）

### 拿临时 root

```sh
GL_ATTR=cred GL_AUTO=1 GL_TMODE=2 GL_PERM=1 GL_RCRED=1 GL_ROOTD=1 GL_NOPICLEAR=1 GL_ZEROSIG=1 /data/local/tmp/gl_pdnm00
```

### 通过 root 通道加载模块

写入 `/data/local/tmp/rootcmd.sh`，由 rootd 以 root 执行：

```sh
cp -f /sdcard/Download/pdnm00-debug10.ko /data/local/tmp/kernelsu-pdnm00.ko
echo 0 > /proc/sys/kernel/kptr_restrict
set -- $(grep ' kallsyms_lookup_name$' /proc/kallsyms)
if [ -n "$1" ] && [ "${1#000000000000}" = "$1" ]; then
  insmod /data/local/tmp/kernelsu-pdnm00.ko kln=0x$1 level=3 pdnm_stage=33 pdnm_enforce=0
  echo insmod=$?
else
  echo bad_kln
fi
dmesg | grep 'pdnm guard patch' | tail -1
```

输出读取：`cat /data/local/tmp/rootout`。成功标志：`insmod=0` 和 `pdnm guard patch: succ=0xffffff80080a5e50 r1=0 reboot=0xffffff80080a6098 r2=0`。

### 重新打开管理器

```sh
am force-stop com.sukisu.nova
monkey -p com.sukisu.nova -c android.intent.category.LAUNCHER 1
```

注意：`am`/`monkey` 只能在 aShell 的 Shizuku 会话里用；root 通道里的 rootd 执行 `am` 会报 `cmd: Can't find service: activity`。

## 7. 模块实现的要点

- 模块名 `kernelsu`，由 SukiSU Nova 3.0.0 源码改出，使用手机真实内核头和 `compat/compat419.h` 编译，保证 struct module 偏移正确（init 在 `0x178`）。
- 新补丁 `patches/0030-patch-oplus-root-guard.patch` 在 `core/init.c` 初始化流程里：
  1. 用 `kallsyms_lookup_name` 查 `oplus_root_check_succ` 和 `oplus_root_reboot` 地址；
  2. 用 `ksu_patch_text(..., KSU_PATCH_TEXT_FLUSH_ICACHE)` 把两处首条指令写成 AArch64 `ret`（机器码 `0xd65f03c0`）。
- 这样系统调用返回时保护检查函数直接返回，不再发事件也不调用杀进程逻辑，root 进程可以正常存活。
- 补丁只改内存中的内核代码，不持久；重启后模块重新加载时会再次打上。

## 8. 验证方法

1. aShell 运行脚本后看输出：
   - `insmod=0`
   - `pdnm guard patch: succ=0x... r1=0 reboot=0x... r2=0`
2. 打开 SukiSU Nova，首页/状态显示“工作中”。
3. 可选：找需要 root 的应用触发一次授权，确认弹窗与授权正常。
4. 如需排查：`dmesg | grep -E "pdnm|OPLUS_ROOT_CHECK|kernelsu" | tail -30`。

## 9. 注意事项与限制

- 临时 root 依赖 gl_pdnm00 在当前 aShell 会话存活，不能关闭会话，不能重启。
- 手机重启后需要重新运行 `sh /sdcard/Download/ksu-up.bin`。
- 不解锁 BL、不刷 KernelSU，root 不持久。
- 管理器 native 库必须保持原版（`/data/local/tmp/libksud_orig`），不要用替身。
- 不要删除 `/data/local/tmp/gl_pdnm00`、`/sdcard/Download/pdnm00-debug10.ko`、`/sdcard/Download/ksu-up.bin`。
- 如果脚本报“模块加载失败”：确认 aShell 会话里 gl_pdnm00 已运行、root 通道能读 `/data/local/tmp/rootout`。
- 如果报“保护补丁没有打成功”：重启手机后重新跑脚本；仍失败则检查模块 md5 是否为 `0e1042020b2ed6d2930d03a7217dbbfc`。
- 下载链接保持 pomf2.lain.la 直链，不要换网盘格式。
