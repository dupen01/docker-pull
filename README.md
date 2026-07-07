# docker-pull

## 说明

1. 利用 GitHub Actions 的服务器资源和个人私有镜像仓库，将 Docker Hub 或其他海外镜像仓库中的镜像中转复制到国内可访问的私有或公开镜像仓库。
2. 需要自行准备个人私有镜像仓库账号，例如阿里云、华为云等。
3. 支持自动构建多平台镜像。复制到私有仓库后，拉取同一个镜像地址时，x86 架构机器会拉取 `amd64` 版本，ARM 架构机器会拉取 `arm64` 版本，不需要额外关心镜像 CPU 架构。

## 使用

### 1. Fork 本项目

将本项目 Fork 到自己的 GitHub 账号下。

### 2. 配置私有镜像仓库信息

进入 Fork 后的项目页面，打开 `Settings -> Secrets and variables -> Actions`，集中配置个人私有镜像仓库相关信息。

在 `Repository secrets` 中添加：

| 名称 | 说明 |
| --- | --- |
| `REGISTRY_USER` | 私有镜像仓库用户名 |
| `REGISTRY_PASSWORD` | 私有镜像仓库密码或访问令牌 |

在 `Repository variables` 中添加：

| 名称 | 说明 | 示例 |
| --- | --- | --- |
| `REGISTRY` | 私有镜像仓库地址 | `registry.cn-hangzhou.aliyuncs.com` |
| `NAMESPACE` | 私有镜像仓库命名空间 | `my-namespace` |

> 项目不再使用 `.env` 或其他明文文件保存私有仓库登录信息，请统一使用 GitHub 的 Secrets / Variables 管理。

### 3. 填写需要复制的镜像列表

在 `images_to_copy.txt` 文件内添加需要复制到私有仓库的镜像名，支持使用 `#`、`//`、`--` 注释。

格式：

```text
源镜像名称:源镜像tag  私有仓库镜像名称:私有仓库镜像tag
```

如果不需要改写镜像名称或 tag，可仅填写原始镜像名称和 tag，例如：

```
# quay.io/minio/minio:RELEASE.2024-07-16T23-46-41Z  minio:20240716
nginx:1.27.0
nginx
```

上面的示例中，`nginx` 未指定 tag 时会默认使用 `latest`。

### 4. Push 至 master 分支

提交并推送到 `master` 分支后，等待 GitHub Actions workflow 自动构建完成。

### 5. 使用私有仓库中的镜像

GitHub Actions 执行成功后，镜像会被推送到你的私有镜像仓库。最终镜像全限定名一般为：

```text
$REGISTRY/$NAMESPACE/$new_image_name:$new_image_tag
```

其中：

| 名称 | 说明 |
| --- | --- |
| `$REGISTRY` | GitHub Actions Variables 中配置的私有镜像仓库地址 |
| `$NAMESPACE` | GitHub Actions Variables 中配置的私有镜像仓库命名空间 |
| `$new_image_name` | 目标镜像名称；如果没有单独指定，默认使用源镜像名称 |
| `$new_image_tag` | 目标镜像 tag；如果没有单独指定，默认使用源镜像 tag，源镜像也未指定时使用 `latest` |

例如，GitHub Actions Variables 配置为：

```text
REGISTRY=registry.cn-hangzhou.aliyuncs.com
NAMESPACE=my-namespace
```

`images_to_copy.txt` 中填写：

```text
quay.io/minio/minio:RELEASE.2024-07-16T23-46-41Z  minio:20240716
nginx:1.27.0
nginx
```

Action 执行成功后，可以这样拉取镜像：

```bash
docker pull registry.cn-hangzhou.aliyuncs.com/my-namespace/minio:20240716
docker pull registry.cn-hangzhou.aliyuncs.com/my-namespace/nginx:1.27.0
docker pull registry.cn-hangzhou.aliyuncs.com/my-namespace/nginx:latest
```

### 6. 通知

如果需要接收构建成功通知，可在 <https://github.com/settings/notifications> 将 Actions 通知策略中的 `Only notify for failed workflows` 取消勾选。默认情况下，GitHub 仅在 workflow 失败时发送通知。
