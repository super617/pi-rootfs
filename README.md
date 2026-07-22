# PI Rootfs Prebuilt Repository

Quectel PI SMARC / M2 开发板 Debian 预编译 rootfs 仓库。

## 用途

当本地构建 Debian 文件系统失败时（网络问题、live-build 超时等），
构建脚本会自动从本仓库的 GitHub Release 下载预编译的 rootfs 作为兜底。

## 目录结构

```
releases/
  └── {tag}/
      ├── linaro-{version}-{target}-alip-{date}-{build}.tar.gz   # base tarball
      └── rootfs.img                                              # 完整 rootfs 镜像
```

## 使用方式

构建脚本会自动处理下载，无需手动操作。

如需手动上传 rootfs，在本地构建成功后执行：

```bash
# 上传 base tarball
gh release upload {tag} debian/linaro-*-alip-*.tar.gz --clobber

# 上传 rootfs.img
gh release upload {tag} out/debian/linaro-rootfs.img --clobber
```

## 环境变量配置

在 SDK 中可通过环境变量控制 fallback 行为：

```bash
# GitHub 仓库（默认 super617/pi-rootfs）
export RK_GITHUB_RELEASE_REPO="super617/pi-rootfs"

# Release tag（默认 branch 名）
export RK_GITHUB_RELEASE_TAG="SMARC_SH603ZA_buildroot"

# 禁用 fallback（强制本地构建）
export RK_DISABLE_ROOTFS_FALLBACK=1
```
