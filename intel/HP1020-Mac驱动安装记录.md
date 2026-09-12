# HP LaserJet 1020 macOS (Intel) 驱动安装记录

> 日期：2026-09-11
> 环境：MacBook Pro（Intel x86_64），macOS 15.6，打印机 USB 直连（serial: S42PKN5）
> 参考：https://github.com/FZJ-SDU/hp-laserjet-1020-plus-macos-driver（该仓库二进制仅支持 Apple Silicon，Intel Mac 不能直接用）

## 一、最终架构

```
应用打印（PDF）
   ↓ CUPS 队列 HP_LaserJet_1020
cgpdftopdf（系统自带）
   ↓ application/vnd.cups-pdf
foomatic-rip（bash 脚本，仓库方案的自定义 filter）
   ├─ 1. lp -oraw 后台重发打印机固件（HP1020 断电即丢固件，每次打印前重发）
   ├─ 2. gs-static：PDF/PS → PBM 位图（1200x600）
   └─ 3. foo2zjs：PBM → ZJS 打印机格式 → usb 后端 → 打印机
```

## 二、关键文件清单

| 文件 | 说明 |
|---|---|
| `/usr/libexec/cups/filter/foomatic-rip` | bash 脚本，重写过（见附录），指向下面三个文件 |
| `/usr/libexec/cups/gs/gs-static` | **源码静态编译**的 Ghostscript 10.08.0（仅依赖 /usr/lib，沙箱可用） |
| `/usr/libexec/cups/gs/Resource/` | gs 字体资源（16MB，含 CJK 支持） |
| `/usr/libexec/cups/gs/sihp1020.dl` | 打印机固件 |
| `/usr/libexec/cups/filter/foo2zjs` | 源码编译的 x86_64 版（源码：github.com/koenkooi/foo2zjs） |
| `/etc/cups/ppd/HP_LaserJet_1020.ppd` | 仓库提供的 PPD（foo2zjs-z1） |

## 三、踩坑记录（按发现顺序）

### 坑 1：安装过程中的瞬时报错（可忽略）
```
E [21:40:59] 文件"/usr/libexec/cups/filter/foomatic-rip"不可用：No such file or directory
```
发生在 filter 文件被替换的间隙（21:40:59 报错，21:41 装好），一次性现象，不用处理。

### 坑 2：仓库二进制是 ARM 版 → "Bad CPU type"
```
bad CPU type in executable: /usr/local/bin/gs-static
```
- 仓库自带的 `gs-static` 和 `foo2zjs` 都是 **arm64** 二进制，Intel Mac 无法运行
- 脚本最后 `exit 0` **掩盖了所有失败**，CUPS 照常标记任务"打印成功"，极具迷惑性
- 诊断命令：`lipo -info <二进制>`；Mac 架构：`uname -m`
- 解决：`foo2zjs` 从源码 `make` 编译；`gs` 用 Homebrew 装（后又因坑 4 改为源码编译）

### 坑 3：任务显示完成但打印机毫无反应（灯都不闪）
排查顺序（由外向内逐段验证）：
1. `lpstat -o` 确认任务被消化、`/var/log/cups/error_log` 无新报错
2. `system_profiler SPUSBDataType` 确认打印机在 USB 上枚举正常
3. `lp -oraw` 直接发固件 → 打印机灯有反应 → **USB 通道正常**
4. 手动跑 gs → foo2zjs → `lp -oraw` 发 ZJS 数据 → **出纸**
5. 结论：数据链路全通，问题出在 CUPS filter 沙箱环境（见坑 4）

### 坑 4：macOS CUPS 沙箱禁止加载 /usr/local 下的动态库（最隐蔽）
```
dyld: Library not loaded: /usr/local/opt/jbig2dec/lib/libjbig2dec.0.dylib
Reason: tried: '/usr/local/opt/jbig2dec/lib/...' (blocked by sandbox)
...
Not a pbm file!
```
- Homebrew 的 gs 依赖 `/usr/local/opt/*` 下的动态库（jbig2dec、fontconfig、libidn 等），在 CUPS filter 沙箱里全部被拒
- 手动跑一切正常、走 CUPS 就废，日志里 filter 却显示 "exited with no errors"
- **解决**：从 ghostscript 源码（brew 下载缓存里的 `ghostpdl-10.08.0.tar.xz`）编译，configure 参数：

```bash
./configure --without-x --disable-cups --without-tesseract --disable-fontconfig --without-libidn
make -j4 gs
otool -L bin/gs   # 验证：只允许出现 /usr/lib/... 的系统库
```

- 编译产物 + Resource 目录 + 固件全部装到 `/usr/libexec/cups/gs/`（沙箱允许的路径）
- 脚本中必须 `export GS_LIB` 指向 Resource/Init 和 Resource/Font，否则 gs 找不到字体

### 坑 5：手机 AirPrint 打印被拒（client-error-not-authorized）
```
E [Client 212] Returning IPP client-error-not-authorized for Print-Job from 192.168.1.83.
```
- 开启打印机共享后，macOS 自动给队列加了用户白名单（`@everyone`、`@_lpadmin`）
- 手机以匿名访客身份连接，不在白名单内 → 提交任务被拒（`Validate-Job` 能过但 `Print-Job` 被拒）
- 查看方法：`lpstat -l -p HP_LaserJet_1020` 看"允许的用户"
- **解决**：`sudo lpadmin -p HP_LaserJet_1020 -u allow:all`（已验证，手机 AirPrint 正常出纸）

## 四、排障工具箱（速查）

```bash
lipo -info /usr/libexec/cups/filter/foo2zjs   # 确认二进制架构
lpstat -o HP_LaserJet_1020                     # 任务队列
lpstat -W all -o HP_LaserJet_1020              # 历史任务（含用户名）
sudo cupsctl --debug-logging                   # 开调试日志（排查完记得关）
tail -50 /var/log/cups/error_log               # 看报错
grep "Job N" /var/log/cups/error_log           # 单个任务的完整链路日志
lp -oraw -d HP_LaserJet_1020 <文件>            # 跳过 filter 直发数据（分段定位用）
system_profiler SPUSBDataType                  # USB 设备枚举
lpstat -l -p HP_LaserJet_1020                  # 队列属性（允许用户、共享状态）
```

## 五、日常使用须知

1. **打印机断电重启后，第一张打印会慢几秒**（脚本在自动重发固件），属正常现象
2. 系统更新后如果 `/usr/libexec/cups/` 下的文件被清掉，按本文档附录重装
3. Ghostscript 升级后需同步修改 `foomatic-rip` 脚本中的路径

## 附录：foomatic-rip 脚本最终版

```bash
#!/bin/bash
# foomatic-rip replacement for HP LaserJet 1020 (Intel版, 沙箱兼容)
FIRMWARE="/usr/libexec/cups/gs/sihp1020.dl"
FOO2ZJS="/usr/libexec/cups/filter/foo2zjs"
GS="/usr/libexec/cups/gs/gs-static"
export GS_LIB="/usr/libexec/cups/gs/Resource/Init:/usr/libexec/cups/gs/Resource/Font:/usr/libexec/cups/gs/lib"
PRINTER="HP_LaserJet_1020"

# 自动发送固件（每次打印前，断电重启后需要）
if [ -f "$FIRMWARE" ]; then
    lp -oraw -d "$PRINTER" "$FIRMWARE" 2>/dev/null &
    sleep 1
fi

# PDF/PS -> PBM -> ZJS
"$GS" -q -dBATCH -dSAFER -dNOPAUSE \
    -sDEVICE=pbmraw -r1200x600 \
    -sPAPERSIZE=a4 \
    -sOutputFile=- - | \
"$FOO2ZJS" -r1200x600 -p9 -P -z1 -L0

exit 0
```
