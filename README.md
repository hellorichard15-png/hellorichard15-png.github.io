# 版本号替换为 Releases 中的实际版本（也可用 /api/status 返回的 version 核对）
VER="<版本>"
mkdir -p libretv                      # 包内没有顶层目录，目标目录必须先存在
tar -xzf "libretv-${VER}-standalone.tar.gz" -C libretv
cd libretv
PASSWORD=your-password PORT=8080 node server.js
