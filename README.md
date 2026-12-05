# Infinity X 4.3 · OnePlus Ace 3V (`audi`)

Android 17，目标 `infinity_audi-user`（CP2A）。这里记录 Project Infinity X 4.3 同步后实机可用的源码与设备依赖。`manifests.xml` 是可直接交给 Android Repo 的设备清单，项目均固定到完整 Git 提交号。`xxwqaq2` 的仓库通过 SSH 拉取，OPlus 相机和部分设备文件使用 Git LFS。

## 全新检出：重现这次构建的源码

在空目录执行（需安装 `repo`、`git`、`git-lfs`，并配置 GitHub SSH 密钥）：

```sh
git lfs install
repo init -u git@github.com:xxwqaq2/local_manifests.git -b 17.0 \
  -m standalone/43.xml --git-lfs --depth=1 -g default,-mips,-darwin,-notdefault
repo sync -c --no-clone-bundle --no-tags -j8
```

`standalone/43.xml` 先加载固定到提交号的 Infinity X 平台清单，再加载设备清单。平台快照对应 `ProjectInfinity-X/manifest@c42471d`（v4.x 初始化提交），保留了本次检出使用的北外 AOSP 镜像。两个文件合并后共 1,247 个项目。

## 已有 Infinity X 17 源码树：仅叠加设备改动

若尚未配置其他本地清单，直接克隆本仓即可：

```sh
git clone --branch 17.0 --depth 1 git@github.com:xxwqaq2/local_manifests.git .repo/local_manifests
repo sync -c --no-clone-bundle --no-tags -j8
```

若已有 `.repo/local_manifests/`，只需把本仓根目录的 `manifests.xml` 放入其中，确保其他本地 XML 没有重复声明同一个设备路径。此方式保留宿主清单的其他平台版本；要复现整棵树请使用上面的全新检出方式。

## 构建

```sh
source build/envsetup.sh
lunch infinity_audi-user
m bacon
```

`m bacon` 生成 target-files 与未签名 OTA；使用 `~/.android-certs/releasekey` 签名后再做 A/B OTA 打包。GAPPS 与 VANILLA 通过 `device/oneplus/audi/infinity_audi.mk` 的 `WITH_GAPPS` 开关切换。

本次 4.3 修改涉及 Soong 引导类路径白名单、Java 和 native 图形缓冲区兼容、相机 RAW16 时间戳、OPlus 线性马达、SELinux、相机应用及 Dolby Codec2 服务。相机源码仓沿用 `17-audi` 分支，其余组织项目使用 `17.0`；`hardware/oplus` 已合并 crdroid 17.0 并保留本地相机增强，因此改由 `xxwqaq2` 分支提供。内核已同步 crdroid 上游，`17.0` 分支即包含实测提交。

## 版本记录

- 4.3（构建号 `1796389772` GAPPS / `1796407641` VANILLA）：上游切到 v4.x，内核同步，crdroid 设备树与 `hardware/oplus` 合并，引入 `packages/resources/apps` 提供 `com.crdroid.apps.resources`。
- 4.2 FixBug-7（构建号 `1795791654`）：对应 Git 标签 `4.2-fixbug7`，平台快照为 `standalone/upstream-17.xml` 与 `standalone/manifests-42-fixbug7.xml`，仍可通过 `-m standalone/fixbug7.xml` 重现。
