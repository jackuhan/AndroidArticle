原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247484791&idx=1&sn=20c414e0f5a9f5b758922f2c1295830b&chksm=fb64dd99cc13548f0fe947a6d87c487677b8f21f3af232a318fa265b58719eca4acccef00001

# Android源码通关录01：让一次修改真正跑进系统

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-10-20 17:23

![封面图](Android源码通关录01：让一次修改真正跑进系统_img_12.jpg)

改了一行 Java，m Settings 也成功了。再打开模拟器，预想的变化却没有出现。

编辑器里的那一行已经改好，设备上却还没有它的踪影。它走到哪一步了？

这一章，我们在 Settings 首页留一块小小的路标：一行带固定标记的日志。重新构建、启动系统，再打开首页，直到设备日志里出现：

AOSP_CHAPTER1 settings homepage created

这条日志只回答一个具体问题：新加的代码，有没有在目标设备上执行。后面我们会清掉旧日志、重新触发首页，让看到的标记属于本轮运行。先把这一件小事查明白，再改页面、追系统服务，就有了可以落脚的地方。

接下来，就沿着它走一遍：找到源码，构建应用，把更新放进系统镜像，再到运行中的 Android 里寻找它。

![源码从工作站进入运行系统](Android源码通关录01：让一次修改真正跑进系统_img_01.jpg)

> **实验信息**适合有 Android 应用开发基础、首次接触 AOSP 的读者；需要认识 Activity、APK、ADB，并能执行基本 Bash 命令。环境为 Linux x86_64 工作站与 SDK Emulator。源码摘录按文末固定项目提交核对；下载命令跟随 android17-release 发布分支，实际提交可能不同，跟做前需按 1.2 核对版本与本地配置。终端 A 用于源码、构建和启动，终端 B 用于设备检查。两者都在 Host 上打开；adb shell 再进入 Android。代码块分别标注执行位置、源码摘录和示例输出。文中资料编号对应文末完整网址，可复制到浏览器打开；常用入口另附二维码。

## 1.1 先准备能构建和运行的工作站

先分清两个环境：**Host 是下载和编译源码的 Linux 工作站，Target 是运行 Android 的目标设备。** 平时写 App，电脑上的工程与手机里正在运行的应用是两处；这里也一样。即使模拟器就在这台电脑上，它里面的 Android 仍有自己的进程、文件系统和属性。

AOSP 官方环境文档在 2026 年 10 月 20 日查阅时列出的基础要求包括 64 位 x86 工作站、64 位 Linux、至少 400 GB 空闲磁盘和 64 GB RAM。磁盘预算同时覆盖源码与构建输出。先按官方环境准备〔R01〕安装对应发行版的基础依赖、Git 和 Repo。本文另用 rg 搜索源码、用 modinfo 读取模块信息；Ubuntu/Debian 可通过软件包管理器安装 ripgrep 和 kmod。再检查工具和资源：

![工作站的磁盘和内存预算](Android源码通关录01：让一次修改真正跑进系统_img_02.png)

终端 A · 执行命令

```
uname -m
nproc
free -h
df -h "$HOME"
git --version
repo version
rg --version
command -v modinfo
```

源码放在其他磁盘时，df 改查对应挂载点。out/ 还要保存中间文件和镜像，磁盘不能只按下载体积预留。Swap 和降低并发可以缓解部分压力，不能替代足够的可用内存。

下面在终端 A 设置两个目录。源码已有实际位置时修改 ch1_top；ch1_run 是这次新建的记录目录，请保存打印出来的路径，后面在终端 B 也会用到。重新打开终端时沿用这次的目录，不要再次创建一套记录目录：

终端 A · 执行命令

```
ch1_top="$HOME/aosp"
ch1_run=$(mktemp -d "$HOME/aosp-chapter1.XXXXXX")
printf 'source=%s\nrecord=%s\n' "$ch1_top" "$ch1_run"
```

记录目录保存本轮日志、备份和虚拟设备数据。下载、编译不依赖 KVM；运行虚拟设备前，检查 ls -l /dev/kvm 与 id，确认当前用户具有访问权限，再运行后文的 -accel-check；设备节点不存在时，先核对 CPU 虚拟化、BIOS/UEFI 设置与 KVM 模块。

## 1.2 下载源码时也要留下版本依据

AOSP 像一套分册修订的书：packages/apps/Settings 是一册，frameworks/base 是另一册，各有自己的版本。每一册对应一个 Git 项目。Repo 帮你统一取得这些项目；manifest 像取书清单，写明从哪里取、放在哪里、用哪个版本。项目之间还有依赖，不能随意换几册来拼凑。

新工作区可以这样初始化并同步；已有工作区先核实状态，不必重复下载：

终端 A · 执行命令

```
mkdir -p "$ch1_top"
cd "$ch1_top"
repo init -u https://android.googlesource.com/platform/manifest \
  -b android17-release --partial-clone --no-use-superproject
set -o pipefail
repo sync -c -j4 2>&1 | tee "$ch1_run/sync.log"
ch1_status=("${PIPESTATUS[@]}")
printf 'repo=%s tee=%s\n' "${ch1_status[0]}" "${ch1_status[1]}"
```

这里选择的是发布分支，好比按“这个系列的最新版”取书，过几天再取，版次可能已经变了。PIPESTATUS 要紧接着保存，分别检查 Repo 与日志保存命令的退出码。官方下载流程〔R02〕

同步成功后，把版本材料一起留下：

终端 A · 执行命令

```
repo manifest -r -o "$ch1_run/manifest-pinned.xml"
repo diff > "$ch1_run/local-changes.patch"
repo status > "$ch1_run/repo-status.txt"
```

repo manifest -r 给这次取回的每一册记下确切版次，也就是各项目的提交。你在书上写的批注、另外夹进去的纸，还得另存：它们好比本地修改和未跟踪素材。**精确 manifest 固定提交，补丁保存已跟踪差异，未跟踪素材要单独保存。**

先记下自己站在哪里。这份 manifest 记录的是**你刚下载的工作区**；文末列出的提交供核对关键源码，本文没有提供作者完整的工作区还原包。先在源码根目录打印四个项目的提交，与文末索引对照：

终端 A · 执行命令

```
git -C build/make rev-parse HEAD
git -C build/soong rev-parse HEAD
git -C device/generic/goldfish rev-parse HEAD
git -C packages/apps/Settings rev-parse HEAD
```

提交不同，先留意后文四处：Settings 首页入口、三参数 lunch、镜像构建目标、实际产物。走到哪一步发现接口或目录不同，就停在那一步查当前版本，不要把几份旧文件硬盖到新工作区。

版本之外，还有本地配置。作者曾把这个产品的动态分区容量从 1800 MiB 调到 3072 MiB，具体位置和判断方法在附录一。你的工作区是否需要调整，要看本轮镜像装不装得下。

清单本身也有版本，但只记 manifest 仓库的一个提交，不能代替逐项目的提交清单。repo diff 保存的差异恢复时也要按项目核对，不能在源码根目录一次 git apply 完成。

下载和版本核对完成后继续下一步；TLS、缺失对象或空目录等问题，遇到时查附录一。

## 1.3 从一个系统应用认识源码和模块

先记住几个坐标：packages/ 找系统应用，frameworks/ 找框架实现，system/ 找基础服务，device/ 找产品配置，build/ 找构建入口。out/ 是生成结果，不作为源码修改入口。

这次从 Settings 入手，是因为它有可定位的页面入口，也能从构建声明一路找到安装产物。先把三个对象分开，后面才知道每一步改的是谁：

![Git 项目 源码文件和构建模块的区别](Android源码通关录01：让一次修改真正跑进系统_img_03.png)

在源码根目录搜索首页入口和模块声明：

终端 A · 执行命令

```
cd "$ch1_top"
rg --files packages/apps/Settings/src -g 'SettingsHomepageActivity.java'
rg -n 'name: "Settings"|name: "Settings-core"|system_ext_specific' \
  packages/apps/Settings/Android.bp
```

本章文件位于 src/com/android/settings/homepage/SettingsHomepageActivity.java。Java 类写页面行为，AndroidManifest.xml 声明组件。你改的是一个 Java 文件，构建时却要点名“做出哪件成品”。

这里就要用到**模块**。Android.bp 中的模块声明像一张装配清单，列出要用的源码、依赖和生成规则。m Settings 点名构建 Settings 应用，生成 APK。本版本的 Settings-core 收集相关源码，再由 Settings 应用引用；不是每个模块都生成一个独立应用，Git 项目与模块也不必一一对应。

Android.bp 中的关键属性是：

源码摘录 · 仅阅读，无需执行

```
    system_ext_specific: true,
    privileged: true,
```

前者说明安装归属为 system_ext，后者说明它是特权应用。到这里，我们已找到要修改的 Java 文件和负责构建它的 Settings 模块。下一步选择产品配置，实际安装位置等系统启动后再用 pm path 确认。

## 1.4 把产品、发布配置和构建类型写清楚

开始构建前，先把三个选择说成大白话：准备做哪种设备的系统，采用哪组功能配置，保留哪些调试能力。它们分别对应 product、release、variant：

| 配置 | 本章示例 | 作用 |
| --- | --- | --- |
| product | sdk_phone64_x86_64 | 选择产品与设备组合 |
| release | aosp_current | 选择发布配置 |
| variant | userdebug | 选择构建和调试特征 |

这里的 release configuration 与 Git 分支是两种选择：分支决定代码版本，release 决定该代码中的构建配置。

在**当前 Bash 终端**加载脚本，先查询，再选择：

终端 A · 执行命令

```
source build/envsetup.sh
lunch --help
list_products
list_releases sdk_phone64_x86_64
list_variants
lunch sdk_phone64_x86_64 aosp_current userdebug
printf '%s\n' "$TARGET_PRODUCT / $TARGET_RELEASE / $TARGET_BUILD_VARIANT"
printf '%s\n' "$ANDROID_PRODUCT_OUT"
```

查询结果必须包含所选组合，lunch 成功后再继续。显式写全三项，避免使用默认配置；默认值与源码解释放在附录二。

**输出示例，用于对照格式，目录前缀以你的环境为准：**

示例输出 · 仅用于对照

```
sdk_phone64_x86_64 / aosp_current / userdebug
…/out/target/product/emu64x
```

产品名与输出目录也不必一样。该产品定义 PRODUCT_NAME := sdk_phone64_x86_64、PRODUCT_DEVICE := emu64x，因此默认输出落在 out/target/product/emu64x。以当前终端打印的 ANDROID_PRODUCT_OUT 为准。

source 只配置当前 shell。其他终端或后台服务中执行过 lunch，不能代替这里的设置。

## 1.5 看懂一次构建究竟做了什么

改好书稿，不会让读者手里的那本书自动换页。改源码也是一样：编辑器里的新内容，还要经过编译、资源处理和 APK 打包；本章再把更新放进系统镜像，让新启动的 Emulator 使用它。

m 发起构建请求。Soong/Kati 按模块与产品配置组织规则，编译器等工具生成文件，执行器按依赖安排任务。已有结果能复用时，不必全部重做；所需文件都已准备好、彼此无需等待的任务，也可以同时执行。先完成这次构建，想知道这些工具怎样协作，再读附录二。

先保存本轮配置，再请求当前产品的默认构建目标：

终端 A · 执行命令

```
printf 'product=%s\nrelease=%s\nvariant=%s\nout=%s\n' \
  "$TARGET_PRODUCT" "$TARGET_RELEASE" "$TARGET_BUILD_VARIANT" \
  "$ANDROID_PRODUCT_OUT" > "$ch1_run/build-config.txt"
set -o pipefail
m -j2 2>&1 | tee "$ch1_run/build.log"
ch1_status=("${PIPESTATUS[@]}")
printf 'build=%s tee=%s\n' "${ch1_status[0]}" "${ch1_status[1]}"
```

-j2 按资源调整，不保证每阶段都只用两个线程。失败先查具体动作，通常保留 out/ 继续增量构建；同一输出目录不要同时运行两轮构建。

两个退出码都为 0，表示这次构建与日志保存命令正常结束；接着核对产物。失败时按附录一定位对应阶段。

接下来先按作用认识产物，不必在这一章读懂每种镜像的内部格式：

• **应用所在分区：** Settings APK 安装到 system_ext，相应内容进入 system_ext.img。

• **组合与校验输入：** 本产品用 super.img 组织动态分区，配合 vbmeta.img、Emulator 使用的 system-qemu.img 和 VerifiedBootParams.textproto。它们需要来自同一轮产品构建。

• **内核与初始数据：**kernel-ranchu、ramdisk.img 用于系统启动，userdata.img 用来建立本次实验独立的 data。

![一行改动从源码到设备日志的构建与运行路径](Android源码通关录01：让一次修改真正跑进系统_img_04.png)

构建成功后，检查当前输出目录里是否有 system_ext.img、system-qemu.img、super.img、vbmeta.img、kernel-ranchu、ramdisk.img、userdata.img 和 VerifiedBootParams.textproto。缺失时回到该产品的构建目标核对，不要从其他产品目录拼镜像。

接下来给这些文件各留一枚“内容指纹”：sha256sum 会根据文件内容算出一串字符，称为 SHA256 摘要。以后再计算、对照，就能帮助核对文件内容有没有变化。它帮助我们认清文件；本次启动读了哪份文件、代码有没有执行，还要结合启动参数和设备日志判断。先在 Host 保存这些摘要：

终端 A · 执行命令

```
( cd "$ANDROID_PRODUCT_OUT" && sha256sum \
  system-qemu.img system_ext.img super.img vbmeta.img \
  kernel-ranchu ramdisk.img userdata.img VerifiedBootParams.textproto \
) > "$ch1_run/images-before.sha256"
```

产物缺失或摘要命令失败时，先回查对应的构建目标。镜像与校验参数要配套更新，混用可能导致启动失败。确认产物齐全并保存摘要后，启动所需的文件就准备好了；接下来让 Emulator 加载它们，核对实际运行结果。

## 1.6 启动 Android 并确认它用的是哪份产物

本章使用 Goldfish 产品与 SDK Emulator。Cuttlefish 有另一套产品、Host 组件和运行器，即使架构相同也不能混用。

在已经完成 lunch 的构建终端中，明确运行器与 ADB 路径：

终端 A · 执行命令

```
ch1_emulator="$ch1_top/prebuilts/android-emulator/linux-x86_64/emulator"
ch1_adb="$ch1_top/out/host/linux-x86/bin/adb"
"$ch1_emulator" -version
"$ch1_emulator" -accel-check
"$ch1_emulator" -help-gpu
"$ch1_adb" version
```

确认 KVM 加速可用、输出指向本次 emu64x。这里的 swiftshader_indirect 软件渲染模式须按运行器帮助核对；它不代表物理 GPU 的性能。

![终端 A 负责构建启动，终端 B 检查设备](Android源码通关录01：让一次修改真正跑进系统_img_05.png)

确认 5556/5557 端口空闲后，给本次实验分配独立 data，再前台冷启动。下面的变量和启动命令留在**终端 A**：

终端 A · 执行命令

```
ch1_runtime=$(mktemp -d "$ch1_run/runtime.XXXXXX")
cp --sparse=always "$ANDROID_PRODUCT_OUT/userdata.img" \
  "$ch1_runtime/userdata.img"
export ANDROID_BUILD_TOP="$ch1_top"
"$ch1_emulator" -port 5556 -no-snapshot -no-window \
  -gpu swiftshader_indirect -no-audio \
  -data "$ch1_runtime/userdata.img" \
  -cache "$ch1_runtime/cache.img" \
  2>&1 | tee "$ch1_run/emulator-before.log"
```

命令在前台持续运行。快照像保存下来的“暂停现场”，下次可以接着那个现场运行。-no-snapshot 禁用快照，让这次重新走启动流程，避免接回旧的运行现场。

用户数据是另一回事：-no-snapshot**不等于清空 data**。后面的对比实验仍用同一个 -data 文件，重新开机不等于恢复出厂。需要窗口时去掉 -no-window，前后实验保持相同条件。Emulator 命令说明〔R03〕

在 **终端 B** 重新设置 ch1_top、ch1_run 为终端 A 的实际路径，设置同一个 ADB 路径，并使用对应 serial：

终端 B · 执行命令

```
read -r -p '终端 A 的源码目录：' ch1_top
read -r -p '终端 A 的记录目录：' ch1_run
read -r -p '终端 A 的 ANDROID_PRODUCT_OUT：' ch1_product_out
ch1_adb="$ch1_top/out/host/linux-x86/bin/adb"
ch1_serial=emulator-5556
"$ch1_adb" devices -l
timeout 120 "$ch1_adb" -s "$ch1_serial" wait-for-device
```

终端 A 保留构建环境和 ch1_runtime；终端 B 保留目录、设备变量和下面的等待函数。后续重启仍使用这两个终端。

通道超时就先停止后续操作；连接成功后，在终端 B 定义等待函数，首次启动和后续重启均可调用：

终端 B · 执行命令

```
ch1_wait_boot() {
  local attempt boot
  for attempt in $(seq 1 120); do
    boot=$(timeout 5 "$ch1_adb" -s "$ch1_serial" shell \
      getprop sys.boot_completed 2>/dev/null | tr -d '\r')
    if [ "$boot" = 1 ]; then
      return 0
    fi
    sleep 2
  done
  return 1
}
ch1_wait_boot
ch1_boot_status=$?
printf 'boot_wait_exit=%s\n' "$ch1_boot_status"
```

退出码为 0 才继续。最多检查 120 次，每次 ADB 请求限时 5 秒、间隔 2 秒；超时保存启动日志和可取得的 logcat。**ADB 在线说明调试通道就绪，sys.boot_completed=1 才表示系统报告启动完成。** 两者都不能单独证明业务功能正常。

终端 B · 执行命令

```
"$ch1_adb" -s "$ch1_serial" shell getprop ro.build.fingerprint
"$ch1_adb" -s "$ch1_serial" shell pm path com.android.settings
```

pm path 应返回实际使用的 APK 路径。下例仅说明输出形式，具体目录和文件名可能因版本、产品而变化：

示例输出 · 仅用于对照

package:/system_ext/priv-app/Settings/Settings.apk

将设备属性与配置、产物对照。若实际路径在 /data 下，先核对是否有更新包覆盖系统包。到这里，你已经启动了目标系统，下一步只做一行日志改动。

## 1.7 用运行结果验证源码修改

现在修改 Settings 首页入口：增加一行带固定标记的日志，重建镜像，然后在设备上进入这个组件。日志出现，说明这份代码已经执行。

先在终端 B 关闭这次启动的实例，等待终端 A 的 Emulator 进程退出：

终端 B · 执行命令

"$ch1_adb" -s "$ch1_serial" emu kill

回到终端 A，记录现有修改并备份文件。备份保留当前已有的编辑：

终端 A · 执行命令

```
ch1_rel=src/com/android/settings/homepage/SettingsHomepageActivity.java
ch1_file="$ch1_top/packages/apps/Settings/$ch1_rel"
git -C "$ch1_top/packages/apps/Settings" diff -- "$ch1_rel" \
  > "$ch1_run/settings-existing.diff"
cp -p "$ch1_file" "$ch1_run/SettingsHomepageActivity.java.before"
```

在 onCreate 的 super.onCreate(savedInstanceState); 后新增下面这一行，其他逻辑保持原样。该固定提交的文件已有 Log 导入和 TAG：

修改源码 · 添加这一行

Log.i(TAG, "AOSP_CHAPTER1 settings homepage created");

把日志放在父类调用之后、后续条件分支之前，便于确认入口是否执行。再看 diff，确认相对于备份只多了这一行。构建时先请求 Settings，将本轮日志与首次构建分开保存：

终端 A · 执行命令

```
set -o pipefail
m Settings -j2 2>&1 | tee "$ch1_run/settings-build.log"
ch1_status=("${PIPESTATUS[@]}")
printf 'settings=%s tee=%s\n' "${ch1_status[0]}" "${ch1_status[1]}"
```

两个状态都为 0 后，才执行镜像打包；任一非零就停在当前阶段排查：

终端 A · 执行命令

```
m systemimage systemextimage -j2 2>&1 | tee "$ch1_run/images-build.log"
ch1_status=("${PIPESTATUS[@]}")
printf 'images=%s tee=%s\n' "${ch1_status[0]}" "${ch1_status[1]}"
```

同样确认两个状态均为 0，再保存这次待启动的配套镜像摘要：

终端 A · 执行命令

```
( cd "$ANDROID_PRODUCT_OUT" && sha256sum \
  system-qemu.img system_ext.img super.img vbmeta.img \
  kernel-ranchu ramdisk.img userdata.img VerifiedBootParams.textproto \
) > "$ch1_run/images-with-marker.sha256"
```

摘要保存成功后再启动。第一次部署选择重打包与冷启动，是为了让“生成了什么产物”和“这次启动加载了什么”更容易对应；暂时无需引入 remount 和在线替换系统应用的额外条件。

想想平时写 App：Build 成功，只说明新版 APK 做好了，还要把它安装到设备上，运行时才用得到。这里也是一样：m Settings 生成新版 Settings，正在运行的 Android 不会自动换上它。本章选择更新镜像、关闭旧实例，再用配套镜像重新启动，最后到设备上核对新增日志。

这里为什么还要 systemimage？在本文核对的固定规则中，它会更新本产品的 system-qemu.img，并将 VerifiedBootParams.textproto 纳入依赖。模块构建、镜像更新、实例启动，要一步步接上；重启本身还不能证明修改生效。

终端 A 使用同一份 data 冷启动，日志单独保存。下面直接给出完整启动命令；这里不再执行 mktemp 或复制 userdata：

终端 A · 执行命令

```
"$ch1_emulator" -port 5556 -no-snapshot -no-window \
  -gpu swiftshader_indirect -no-audio \
  -data "$ch1_runtime/userdata.img" \
  -cache "$ch1_runtime/cache.img" \
  2>&1 | tee "$ch1_run/emulator-with-marker.log"
```

终端 B 先等待设备和系统重新就绪。ch1_wait_boot 是 1.6 在这个终端定义的函数；若该终端已经关闭，需要先恢复目录与设备变量，再重新定义函数：

终端 B · 执行命令

```
timeout 120 "$ch1_adb" -s "$ch1_serial" wait-for-device
ch1_wait_boot
ch1_boot_status=$?
printf 'boot_wait_exit=%s\n' "$ch1_boot_status"
```

以上等待成功、退出码为 0 后，在终端 B 清空这台实验实例的旧日志，再重新创建 Settings 首页并读取标记：

终端 B · 执行命令

```
"$ch1_adb" -s "$ch1_serial" logcat -c
"$ch1_adb" -s "$ch1_serial" shell am force-stop com.android.settings
"$ch1_adb" -s "$ch1_serial" shell am start -W \
  -n com.android.settings/.homepage.SettingsHomepageActivity
"$ch1_adb" -s "$ch1_serial" logcat -d \
  -s SettingsHomepageActivity:I '*:S' \
  > "$ch1_run/settings-marker.log"
rg -F 'AOSP_CHAPTER1 settings homepage created' "$ch1_run/settings-marker.log"
```

先检查 am start -W 的启动结果为 Status: ok，再检查日志中包含这段文本：

![要匹配的日志标记 AOSP_CHAPTER1 settings homepage created](Android源码通关录01：让一次修改真正跑进系统_img_06.png)

实际日志还会带时间、进程和 tag 等字段。停止进程后再显式启动，是为了触发新的 onCreate，减少复用已有 Activity 的歧义。

把几次观察连起来看，就容易分清了：ADB 在线，说明联系得上设备；sys.boot_completed=1，说明系统报告启动完成；清掉旧日志后，新创建的 Settings 首页打印了唯一标记，才说明代码走到了我们加日志的位置。联系得上、启动完成、执行到这里，各自回答一个问题；这条日志也不替页面的其他功能作保证。

还没有找到标记时，先检查组件启动结果，再按构建到运行的顺序排查模块、镜像和运行实例；具体入口见附录一。

### 这一行日志说明了什么

![调试通道 启动状态 修改结果与按需恢复的验证依据](Android源码通关录01：让一次修改真正跑进系统_img_07.png)

回看四个关键问题：

• **模块构建成功之后，为什么还要更新镜像？** Settings APK 需要进入对应分区和产品镜像，新启动的实例才会加载更新后的产物。

• **如何确认启动的是预期实例？** 将 ADB serial 与启动端口对应，再核对产品输出目录、启动参数和设备上的实际 APK 路径。

• **如何确认新增代码确实执行过？** 确认目标组件启动成功，并在清空旧日志后找到这次新增的唯一标记。

• **新增日志没出现，先查哪里？** 先检查组件启动和日志过滤，再查模块、镜像及运行实例，具体步骤见附录一。

当设备日志里出现开头那行标记时，你就在运行的系统里看见了自己留下的路标。从编辑器里的一行字，到设备上的一次执行，这段路终于接上了。

再遇到“编译成功，行为却没变”，就沿着这条路回查：改的是哪份源码，生成了哪个 APK，更新了哪份镜像，又启动了哪个实例。哪一段还没接上，就从那里继续。

第一章走到这里。下一章，我们从 Settings 发出的一次跨进程请求出发，看它怎样通过 **Binder 与 AIDL** 到达另一个进程。

下面两份附录供需要时查阅：附录一处理失败与临时改动的恢复；附录二解释构建入口，并继续追溯运行实现的源码来源。

## 附录一 按失败阶段查问题

先确定失败发生在下载、构建、打包还是启动，再查对应的输入与输出。下面按阶段列出检查入口。

**下载失败，看连接与检出。** 一次源码同步同时报出 TLS 中断和 could not fetch … from promisor remote。部分克隆会按需补下载对象，连接中断就可能让检出停下来。先核对失败项目和最终退出码，再定向重试。

空目录也要区分空树与检出失败：用 git ls-tree HEAD 对照工作区状态。已有修改时不能全树强制检出；处理 index.lock 前，先排除仍在写该仓库的进程。

**构建失败，看具体动作。** 一次构建以 signal 9 终止，Host 上同一时间的 systemd-oomd 记录说明了内存压力导致的进程终止。另一次构建推进缓慢，观察到的却是频繁换页。把失败时间与 Host 日志对齐，才能区分进程终止、缓慢推进与阻塞。nsjail 权限错误则需要查看对应进程和路径的审计记录。

例如，构建失败返回命令提示符后，直接在**终端 A** 查询近期记录并搜索构建日志；此时尚不需要配置终端 B：

终端 A · 执行命令

```
journalctl -u systemd-oomd -n 80 --no-pager
journalctl -k -n 120 --no-pager
rg -n 'FAILED:|error:|Killed|Permission denied' "$ch1_run/build.log"
```

按失败时间对齐记录：oomd 的终止信息与内核日志分别看，AppArmor 拒绝结合具体进程和路径判断。读取权限不足时按 Host 管理策略获取日志；不据一个 Killed 就认定 OOM，也不据 Permission denied 就关闭安全保护。

**打包失败，先看“空间”属于哪里。**

一次镜像打包失败时，Host 磁盘还有空闲，但产品的动态分区只配置了 1800 MiB，需要装入的镜像却约为 1886 MiB。电脑上还能存下文件，目标分区里已经装不下这些内容。

这时需要检查产品的分区布局。这个工作区在 device/generic/goldfish/64bitonly/product/sdk_phone64_x86_64.mk 中，将 BOARD_EMULATOR_DYNAMIC_PARTITIONS_SIZE 从按 1800 MiB 计算改为按 3072 MiB 计算；同文件中的 BOARD_SUPER_PARTITION_SIZE 随它计算。这属于作者的本地构建输入，不包含在文末 Goldfish 上游提交里。

遇到同类错误，先保存该产品配置的 diff，再按当前分区布局和镜像需求评估容量，调整后重新构建配套镜像。关键是认清容量不足发生在哪一层，3072 MiB 只是这个工作区采用的值，不是所有产品的通用答案。

**启动失败，核对同批输入。**No AVD specified 先检查当前 shell 的产品环境；新镜像配旧校验参数则要更新配套产物。GPU 弹窗、ADB 工具提示、Android 无法开机可以同时出现，不能仅凭出现顺序认定因果。

### Settings 日志没出现时

沿这次实验的路径检查，每一步都确认后再往后走：

1. **首页是否启动成功？** 看 am start -W 返回的状态和组件，确认目标是 com.android.settings/.homepage.SettingsHomepageActivity。如果启动报错，先处理组件或启动条件问题。

2. **是否被日志过滤漏掉？** 在终端 B 用 "$ch1_adb" -s "$ch1_serial" logcat -d 查看未按 tag 过滤的日志，再核对 SettingsHomepageActivity、Info 级别与标记文本。保存输出后再调整过滤条件，避免反复清空线索。

3. **模块和镜像是否都更新成功？** 检查这次 m Settings 与镜像打包的日志和退出状态，并核对构建终端的产品配置。模块生成成功之后，还要完成相应镜像的更新。

4. **运行实例是否加载了这批产物？** 核对 devices -l 中的 serial、启动命令、产品输出目录和 pm path com.android.settings 的路径。检查是否恢复了快照，或有 /data 下的更新包覆盖系统包，再按 1.7 的条件冷启动验证。

以后换成启动动画、FallbackHome 或其他修改时，也先确定实际入口和所属模块，再沿产物、镜像与运行实例检查。

### 需要撤销临时修改时

需要撤销临时日志时，先在终端 B 关闭这台 Emulator，确认终端 A 的进程退出：

终端 B · 执行命令

"$ch1_adb" -s "$ch1_serial" emu kill

在终端 A 检查文件没有备份之后的新编辑，再恢复备份并重建。只恢复指定的日志示例文件，不覆盖其他改动：

终端 A · 执行命令

```
cp -p "$ch1_run/SettingsHomepageActivity.java.before" "$ch1_file"
cmp "$ch1_run/SettingsHomepageActivity.java.before" "$ch1_file"
m Settings systemimage systemextimage -j2
```

cmp 应无输出且退出码为 0。构建成功后，终端 A 按 1.7 的完整启动命令复用同一 data 冷启动，Host 日志名改为 emulator-rollback.log。终端 B 重复等待、清空日志、启动 Settings 首页和读取日志的命令，把设备日志文件改为 settings-rollback.log。

这次 am start -W 仍应成功，但 rg 应找不到新增标记。清空旧日志后做比较，避免把上次的日志当成恢复后的结果。恢复源码之后，还需这次运行检查才能确认镜像中的改动已经撤销。

### 保存这次实验的最小记录

把提交快照、本地改动与素材、构建配置与退出状态、镜像摘要、启动命令、运行属性和前后日志放在同一记录目录中。执行恢复时，再附恢复后的运行结果。

常用入口：repo status 看改动，repo manifest -r 固定项目提交，lunch 选择目标，m Settings 构建模块，m systemimage systemextimage 更新本章镜像，pm path 找实际 APK，logcat 观察执行。参数与条件回到对应步骤核对。

## 附录二 构建入口与底层来源

看到目标日志，就已经完成本章的主实验。想解释刚才的构建命令，可以读这份附录的前半；想为下一章确认运行实现，再继续读后半的底层来源追溯。这些进阶检查不影响主实验的完成判定。

![从源码到运行结果的六步工程路线](Android源码通关录01：让一次修改真正跑进系统_img_08.png)

### lunch 默认值与构建入口

查询结果必须包含所选组合，lunch 成功后再继续。本章固定提交支持这种三参数格式；它在新格式中省略 release、variant 时会分别补 trunk_staging、eng。所以学习时显式写全，不能把“只写产品名”当成选择了 userdebug。envsetup.sh 的新格式分支原文如下：

源码摘录 · 仅阅读，无需执行

```
        product=$1
        release=$2
        if [[ -z $release ]]; then
            release=trunk_staging
        fi
        variant=$3
        if [[ -z $variant ]]; then
            variant=eng
        fi
```

本章的 Soong 提交默认选择 Siso，SOONG_NINJA 可以覆盖它。日志中的 ninja 标签不必然代表实际执行器名称。

构建入口的转交关系可以直接从 build/soong/bin/m 读出来：

源码摘录 · 仅阅读，无需执行

_wrap_build "$TOP/build/soong/soong_ui.bash" --build-mode --all-modules --dir="$(pwd)" "$@"

"$@" 把 Settings、-j2 等参数继续传给 soong_ui.bash。该脚本准备 Host Go 工具后，以 exec 进入 soong_ui。Soong/Kati 组织规则，Clang 等工具执行具体编译，Siso 调度任务；入口脚本本身不会完成所有 Java/C++ 编译。

### 从运行对象追溯底层源码

完成上面的修改验证后，还可以继续追问：正在阅读的 Kernel、HAL、Driver，是否对应当前运行实现？**下载了 AOSP 用户空间，不代表拿到了匹配的完整 Kernel 源码。** 先认运行对象，再找产物，最后追到源码仓库与提交。

下面以 2026 年 10 月 19 日核对的一台 SDK Emulator 为例说明方法：使用现有镜像、新建临时 data，关闭快照。版本、设备名和后端结论仅对应这台示例设备。跟做时保持自己的实验实例运行，并在终端 B 沿用 1.6 的目录变量、ch1_product_out、ADB 路径和 serial；若实例已关闭，先按 1.6 的方式重新启动。

![Kernel 驱动与 HAL 的来源追溯方法](Android源码通关录01：让一次修改真正跑进系统_img_09.png)

**第一步 固定运行版本与读取权限。** 同时记录 fingerprint、ABI、Kernel 版本；Android 用户空间版本与 Kernel 名称中的 Android 分支数字可以不同。

终端 B · 执行命令

```
"$ch1_adb" -s "$ch1_serial" shell getprop ro.build.fingerprint
"$ch1_adb" -s "$ch1_serial" shell getprop ro.product.cpu.abilist
"$ch1_adb" -s "$ch1_serial" shell uname -r
```

示例设备为 Android 17、x86_64，Kernel 为 6.12.58-android16-6-gccafb60de224-ab14828483。短提交提供线索，还需和配置、产物一起核对。

后续读取模块参数、进程文件等可能受限。只对自己新建的 userdebug 实验实例使用以下步骤，adb root 会重启 adbd：

终端 B · 执行命令

```
"$ch1_adb" -s "$ch1_serial" root
timeout 120 "$ch1_adb" -s "$ch1_serial" wait-for-device
"$ch1_adb" -s "$ch1_serial" shell id
```

等待成功且身份显示 uid=0(root) 后，才继续受限检查。若设备拒绝 root，保留权限错误，停止该项检查；不能把“读不到”解释为功能不存在。

**第二步 把 Kernel 和模块接回源码。** Goldfish 产品配置默认选择 prebuilts/qemu-kernel/x86_64/6.12 下的预编译内核，再复制为产品输出中的 kernel-ranchu。这一步没有重新编译全部 Kernel 源码。

终端 B · 执行命令

```
sha256sum "$ch1_top/prebuilts/qemu-kernel/x86_64/6.12/kernel-6.12" \
  "$ch1_product_out/kernel-ranchu"
"$ch1_adb" -s "$ch1_serial" exec-out cat /proc/config.gz \
  > "$ch1_run/kernel.config.gz"
gzip -dc "$ch1_run/kernel.config.gz" > "$ch1_run/kernel.config"
rg 'CONFIG_ANDROID_BINDER|CONFIG_VIRTIO_BLK' "$ch1_run/kernel.config"
```

以上在终端 B 执行，ch1_product_out 必须对应终端 A 的实际输出目录。摘要相同表示文件内容一致。配置中的 =y 表示内建，=m 表示按模块构建，/proc/modules 则表示当前加载情况。

示例设备配置为 C Binder 内建、Rust Binder 按模块构建。结合下面的运行检查，impl 返回 c，/dev/binder 指向 binderfs，rust_binder 未加载。因此，第二章可沿当前 C Binder 实现继续阅读；模块目录中存在 Rust 文件，不代表正在使用它。

终端 B · 执行命令

```
"$ch1_adb" -s "$ch1_serial" shell cat /sys/module/binder/parameters/impl
"$ch1_adb" -s "$ch1_serial" shell ls -l /dev/binder
"$ch1_adb" -s "$ch1_serial" shell cat /proc/modules
```

存储 Driver 也要看实际绑定。示例设备的 /data 所在的 dm-6 下层为 vdc，其 sysfs Driver 链接指向 virtio_blk。换设备后要先查自己的挂载与从属关系，不能把 dm-6、vdc 当成固定名称。

在终端 B 查询 Host 上的模块来源与兼容信息：

终端 B · 执行命令

```
ch1_modules="$ch1_top/prebuilts/qemu-kernel/x86_64/6.12"
modinfo -F scmversion "$ch1_modules/gki_modules/virtio_blk.ko"
modinfo -F scmversion "$ch1_modules/goldfish_modules/goldfish_pipe.ko"
modinfo -F vermagic "$ch1_modules/goldfish_modules/goldfish_pipe.ko"
```

示例设备上 virtio_blk 的 scmversion 为 gccafb60de224，指向 kernel/common；goldfish_pipe 为 g544e91ec0222，来自 kernel/common-modules/virtual-device。**版本号、源码提交、文件摘要分别记录。** vermagic 用于检查版本与兼容信息，源码归属看 scmversion，具体文件则用设备端与 Host 端的摘要比较。

**第三步 从 HAL 服务找到进程与模块。** HAL 为硬件能力提供接口，具体实现可以运行在用户空间服务中。先查服务，确认当前 PID，再读取该进程对应的程序：

终端 B · 执行命令

```
ch1_composer=android.hardware.graphics.composer3.IComposer/default
"$ch1_adb" -s "$ch1_serial" shell service list
"$ch1_adb" -s "$ch1_serial" shell dumpsys --pid "$ch1_composer"
```

示例设备上的 Graphics Composer 对应 /vendor/bin/hw/android.hardware.graphics.composer3-service.ranchu。设备二进制与产品输出摘要一致；再由 Android.bp、hwc3.rc 和 VINTF 清单接回 device/generic/goldfish/hals/hwc3。服务列表表示实例已注册，VINTF 声明接口契约，二进制与模块声明说明具体程序从哪里来。

跟做时，从上面的查询结果取**本轮实际 PID**，不要照抄示例设备的进程号。输入前先确认服务查询成功、输出为单个数字；无 PID 或权限不足时先停止此项：

终端 B · 执行命令

```
read -r -p '本轮 Composer 服务的实际 PID：' ch1_hal_pid
ch1_hal_exe=$("$ch1_adb" -s "$ch1_serial" shell \
  readlink "/proc/$ch1_hal_pid/exe" | tr -d '\r')
printf 'device executable=%s\n' "$ch1_hal_exe"
```

确认返回的是该服务实际的绝对程序路径，再比较设备文件与当前产品输出的摘要：

终端 B · 执行命令

```
"$ch1_adb" -s "$ch1_serial" shell sha256sum "$ch1_hal_exe"
sha256sum "$ch1_product_out$ch1_hal_exe"
rg -n 'composer3-service.ranchu|hwc3.rc|hwc3.xml' \
  "$ch1_top/device/generic/goldfish/hals/hwc3/Android.bp"
```

两边摘要一致才说明这两个文件内容相同。若程序路径不同、Host 文件不存在或摘要不一致，保留结果并核对产品、产物批次与实际实例，不套用示例结论；模块名再沿上面的声明继续追到源码。

下面是 Main.cpp 的源码摘录，用于阅读，无需在终端执行：

源码摘录 · 仅阅读，无需执行

```
const std::string instance = std::string() + Composer::descriptor + "/default";
binder_status_t status =
    AServiceManager_addService(composer->asBinder().get(), instance.c_str());
CHECK(status == STATUS_OK);
```

**第四步 记录虚拟设备的 Host 后端。** 根据示例设备的属性与 Common.cpp、Device.cpp 的条件判断，对应的是 HostFrameComposer 分支；这是属性与源码推断，没有逐调用插桩。Composer 的文件描述符显示它打开了 /dev/goldfish_pipe_dprctd 等节点，Host 日志出现 gfxstream 与 Google SwiftShader。

这些结果建立了图形路径的阅读入口；逐帧请求追踪留待图形章节展开。所用 Emulator 为 36.3.10、build 14472402；精确重建 Host 后端，还需该预编译包对应的源码 manifest 与工具链，不能直接认定工作区 gfxstream HEAD 就是其构建源码。

第一章先建立代表性来源关系：运行对象、配置、产物、源码提交与核对结果。完整 Kernel 的可复现构建和其他硬件能力，后续按具体问题展开。

回看：为什么存在 rust_binder.ko，示例设备仍沿 C Binder 阅读？因为文件存在只说明实现可用，配置、impl 参数和加载状态共同表明了当前运行选择。

## 版本与源码索引

文中的 R 编号与下面的网址一一对应。**长按复制完整网址到浏览器打开**；两个常用入口也可长按识别二维码。网址保留原始字符，换行仅用于排版。

![R02 AOSP 官方下载流程二维码](Android源码通关录01：让一次修改真正跑进系统_img_10.png)

![R07 Settings 首页固定版本源码二维码](Android源码通关录01：让一次修改真正跑进系统_img_11.png)

本文直接分析的项目提交为 build/make 5ce6f787、build/soong 6722dd88、Goldfish 296e55aa、Settings 213829fb；Kernel 和虚拟设备模块另列固定提交。这些是源码阅读坐标，不是整棵 AOSP 的还原清单；本地配置也不包含在这些上游提交中。跟做时保存自己的完整 manifest、本地改动和必要素材，版本边界见 1.2。

**R01 官方环境准备**

https://source.android.com/docs/setup/start/requirements

**R02 官方下载流程**

https://source.android.com/docs/setup/download

**R03 Emulator 命令说明**

https://developer.android.com/studio/run/emulator-commandline

**R04 lunch 与环境脚本**

https://android.googlesource.com/platform/build/+/5ce6f787337d0223710bf7d4a16dbe6d2a35f777/envsetup.sh

**R05 Soong 执行器配置**

https://android.googlesource.com/platform/build/soong/+/6722dd8833db7482df1a2543ca3fcf67ddf0f7b1/ui/build/config.go

**R06 Goldfish 产品定义**

https://android.googlesource.com/device/generic/goldfish/+/296e55aa0244e8929e393e00e34471fef2a5d662/64bitonly/product/sdk_phone64_x86_64.mk

**R07 Settings 首页入口**

https://android.googlesource.com/platform/packages/apps/Settings/+/213829fb67f5e070029e0513a088f31bc8f5c1ed/src/com/android/settings/homepage/SettingsHomepageActivity.java

**R08 Settings 模块声明**

https://android.googlesource.com/platform/packages/apps/Settings/+/213829fb67f5e070029e0513a088f31bc8f5c1ed/Android.bp

**R09 镜像与校验参数构建规则**

https://android.googlesource.com/platform/build/+/5ce6f787337d0223710bf7d4a16dbe6d2a35f777/core/Makefile

**R10 m 构建入口**

https://android.googlesource.com/platform/build/soong/+/6722dd8833db7482df1a2543ca3fcf67ddf0f7b1/bin/m

**R11 Kernel 预编译选择**

https://android.googlesource.com/device/generic/goldfish/+/296e55aa0244e8929e393e00e34471fef2a5d662/board/kernel/x86_64.mk

**R12 C Binder 源码基线**

https://android.googlesource.com/kernel/common/+/ccafb60de224d35a8bc14de33e1cd47caaaa786b/drivers/android/binder.c

**R13 Goldfish pipe 源码基线**

https://android.googlesource.com/kernel/common-modules/virtual-device/+/544e91ec0222069e5477857d16614b453e137340/goldfish_drivers/goldfish_pipe.c

**R14 Graphics Composer 注册入口**

https://android.googlesource.com/device/generic/goldfish/+/296e55aa0244e8929e393e00e34471fef2a5d662/hals/hwc3/Main.cpp
