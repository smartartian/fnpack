# MinIO for FNOS

## 项目简介

MinIO 是高性能对象存储服务，基于 GNU Affero General Public License v3.0 发布。它完全兼容 Amazon S3 云存储服务 API。

## 应用信息

- **应用名称**: minio-fnos
- **版本**: 1.0.0
- **显示名称**: MinIO
- **MinIO 镜像**: swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io/minio/minio:RELEASE.2022-11-17T23-20-09Z
- **架构**: x86_64
- **维护者**: MinIO, Inc.
- **分发者**: community

## 功能特性

- 高性能对象存储
- 兼容 Amazon S3 API
- 支持分布式部署
- 提供 Web 管理界面

## 端口说明

- **9010**: MinIO API 服务端口
- **9011**: MinIO 控制台端口

## 默认配置

- **用户名**: minioadmin
- **密码**: minioadmin

## 目录结构

```
minio-fnos/
├── app/                    # 应用相关文件
│   ├── docker/            # Docker 配置
│   │   └── docker-compose.yaml
│   └── ui/                # UI 界面配置
│       ├── images/        # 图标资源
│       └── config         # 配置文件
├── cmd/                   # 命令脚本
│   ├── config_callback
│   ├── config_init
│   ├── install_callback
│   ├── install_init
│   ├── main
│   ├── uninstall_callback
│   ├── uninstall_init
│   ├── upgrade_callback
│   └── upgrade_init
├── config/                # 配置文件
│   ├── privilege
│   └── resource
├── manifest               # 应用清单
├── ICON.PNG              # 应用图标
└── ICON_256.PNG          # 应用图标(大)
```

## fnpack 工具说明

### 下载 fnpack

fnpack 是飞牛系统的应用打包工具，用于将应用打包为 `.fpk` 格式。

1. 访问飞牛官方资源站点或社区下载 fnpack 工具
2. 根据你的操作系统选择对应版本（Linux/macOS/Windows）
3. 下载完成后，将 fnpack 可执行文件放置到系统 PATH 环境变量目录中

### 配置 fnpack

#### Linux/macOS

```bash
# 赋予执行权限
chmod +x fnpack

# 移动到系统 PATH 目录
sudo mv fnpack /usr/local/bin/

# 验证安装
fnpack --version
```

#### Windows

1. 将 `fnpack.exe` 移动到合适目录（如 `C:\Tools`）
2. 将该目录添加到系统 PATH 环境变量
3. 打开命令提示符验证：`fnpack --version`

### fnpack 常用命令

```bash
# 查看帮助
fnpack --help

# 构建应用包
fnpack build

# 指定输出目录
fnpack build -o ./output

# 查看版本
fnpack --version
```

## 打包说明

### 打包命令

```bash
fnpack build
```

### 打包产物

执行打包命令后，将生成 `minio-fnos.fpk` 文件，该文件为飞牛应用包格式。

## 安装说明

1. 将打包好的 `.fpk` 文件上传到飞牛系统
2. 在飞牛应用中心进行安装
3. 安装完成后，通过 9011 端口访问 MinIO 控制台

## 使用说明

1. 访问 `http://<服务器IP>:9011` 进入 MinIO 控制台
2. 使用默认账号密码登录（建议生产环境修改默认密码）
3. 创建 Bucket 并开始使用对象存储服务

## 注意事项

- 生产环境请务必修改默认的访问密钥和密码
- 数据存储在 `/var/apps/minio-fnos/shares/minio-fnos/data` 目录
- 请确保端口 9010 和 9011 未被其他服务占用

## 许可证

GNU Affero General Public License v3.0
