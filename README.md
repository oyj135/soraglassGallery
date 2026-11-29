# SoraglassGallery 光影画廊

Typecho 相册管理插件：后台相册/照片管理、可替换云存储适配器（腾讯云 COS / 阿里云 OSS）、文章附件接管与服务端 WebP 转换。是 [Soraglass 主题](https://github.com/oyj135/soraglass)的配套插件，也可独立配合其他主题使用。

## 特性

- **云存储上传**：照片直传腾讯云 COS 或阿里云 OSS，上传走「prepare → upload → status」任务模型，失败请求会留下可寻址的任务，可一键恢复重传；
- **文章附件接管**：接管 Typecho 原生附件上传（附件记录仍是 Typecho 原生数据），服务端自动转 WebP（质量可配 40–95），重传覆盖时同步更换对象 key；
- **相册管理**：新建/编辑相册、照片备注与排序、相册筛选、删除空相册；照片状态以角标呈现，支持网格/列表两种视图；
- **前台输出**：公开目录（Catalog）为主题画廊与相册页提供只读数据，缓存载荷只含公开字段；对象 URL 按冻结的存储快照生成，更换自定义域名或 CDN 不需要重新上传；
- **安全设计**：
  - 云凭据 AES-256-GCM 加密落库，后台默认显示掩码，登录管理员可用眼睛按钮查看或直接输入新值替换；
  - 支持环境变量 `SG_GALLERY_{COS|OSS}_KEY_ID` / `SG_GALLERY_{COS|OSS}_KEY_SECRET` 覆盖后台保存值；
  - 删除照片时对象目标取自上传时冻结的存储快照、凭据取自当前配置——今天配置的钥匙永远碰不到别的 Bucket 里的对象；
  - 事务不跨网络操作，请求失败不产生半成品状态。

## 环境要求

| 项目 | 要求 |
|---|---|
| PHP | ≥ 8.2 |
| Typecho | 1.2 / 1.3 |
| PHP 扩展 | curl、fileinfo、openssl、mbstring、simplexml |
| 云存储 | 腾讯云 COS 或 阿里云 OSS（已创建 Bucket 并拿到访问凭据） |

## 安装

1. 下载 Release 里的 `SoraglassGallery.zip`，解压到 `usr/plugins/SoraglassGallery/`（保证 `Plugin.php` 位于该目录下）；
2. 后台「控制台 → 插件」启用 **SoraglassGallery**；
3. 按提示配置云存储，然后打开「管理 → 光影画廊」开始使用。

> 启用插件会接管文章附件上传。如果其他插件也接管了 `Widget_Upload` 钩子，启用会失败并提示先关闭对方——这是防止两个插件争抢钩子的保护行为。

## 配置项

| 配置 | 说明 | 默认 |
|---|---|---|
| 存储适配器 | `cos`（腾讯云）或 `oss`（阿里云） | `cos` |
| Bucket / Region | 云控制台中的标识；COS 的 Bucket 需要包含 APPID（如 `photos-1250000000`） | — |
| 上传 Endpoint | 可选，仅填 HTTPS 主机，不含目录、端口与查询参数 | 空 |
| 图片域名 | 可选，自定义 CDN / 自定义域名，HTTPS；更换不影响已上传对象 | 空 |
| 对象目录 | 对象 key 前缀，仅字母、数字、斜杠、下划线、连字符 | `gallery` |
| 上传超时 | 30–3600 秒 | `300` |
| WebP 质量 | 40–95；低于 40 暗部出色带，高于 95 几乎不压缩，推荐 75 | `75` |
| 后台每页照片数 | 6–60（移动端自动降为 12） | `24` |

**凭据**：`SecretId/AccessKeyId` 与 `SecretKey/AccessKeySecret` 保存时用 AES-256-GCM 加密（密钥取 `SG_GALLERY_ENCRYPTION_KEY` 环境变量或 Typecho 站点密钥派生）。更推荐用环境变量注入凭据，数据库里就不存明文：

```
SG_GALLERY_COS_KEY_ID、SG_GALLERY_COS_KEY_SECRET
SG_GALLERY_OSS_KEY_ID、SG_GALLERY_OSS_KEY_SECRET
```

## 前台展示

Soraglass 主题的「光影画廊」（相册墙/相册页/灯箱）直接消费本插件公开目录，装好插件、传好照片后主题侧自动可用，无需额外配置。

## 卸载

后台停用插件即可移除钩子与菜单；删除插件目录前如需清空云端对象，请在管理页逐张删除并勾选「同时删除云端对象」。卸载不会自动删除数据库中的相册/照片元数据，重新启用后数据仍在。

## 开发

```
composer install          # 安装 COS / OSS SDK 到 vendor/
php tests/run.php         # 回归测试（隔离数据库 + 假驱动，不读站点配置与真实凭据）
```

目录速览：

```
Plugin.php        插件入口（启用/停用/配置面板）
Attachments.php   文章附件钩子接管 + 服务端 WebP
Upload.php        上传任务模型（prepare/upload/status/recover）
manage.php        后台「光影画廊」管理页
Catalog.php       前台公开目录（有界读取 + 公开缓存）
Repository.php    相册/照片元数据与任务状态持久化
Removal.php       删除（记录必删，云端对象可选）
Schema.php        幂等建表/升级
Settings.php      配置读取/校验/凭据加解密
Storage/          存储驱动（Cos / Oss / Driver 接口 / Registry）
tests/            回归测试
```

## 作者

oyj135 · [soraglassGallery](https://github.com/oyj135/soraglassGallery)
