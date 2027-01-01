# 巡影 Mediary Scout · Unraid

[官网 / Website](https://mediaryscout.app/) · [问题反馈 / Support](https://github.com/fancydirty/mediary-scout/issues) · [0BSD](LICENSE)

## 在 Unraid 上安装

本仓库提供巡影的官方 Unraid 模板，使用镜像 `ghcr.io/fancydirty/mediary-scout:v2027.01.01`。模板只启动巡影，**需要另行准备 PostgreSQL 16**。

1. 在容器可访问的 PostgreSQL 16 实例上创建专用用户和数据库，让该用户拥有该数据库。
2. 打开 [mediary-scout.xml](mediary-scout.xml)，选择 **Raw**，将原始 XML 保存到 Unraid 主机的 `/boot/config/plugins/dockerMan/templates-user/my-mediary-scout.xml`。如已有同名配置，请勿覆盖。
3. 在 Unraid 中打开 **Docker → Add Container**，从 **Template** 下拉菜单选择 `mediary-scout`，填写下表中的两个必填项。
4. 确认端口和数据目录后点击 **Apply**。容器启动后，点击容器图标，选择 **WebUI**。

| 必填项 | 填写方式 |
| --- | --- |
| PostgreSQL 16 URL（`MEDIA_TRACK_POSTGRES_URL`） | 按 `postgres://USER:PASSWORD@HOST:5432/DATABASE` 填写。将占位符替换为实际连接信息，对用户名和密码中的特殊字符做 URL 百分号编码。使用容器可访问的数据库地址，`localhost` 指向巡影容器自身。 |
| Worker Secret（`MEDIA_TRACK_WORKER_SECRET`） | 在终端执行 `openssl rand -hex 32`，将生成的随机密钥粘贴到此处，用于保护 `/api/workflows/*`。请妥善保管密钥。 |

默认将宿主机的 TCP 端口 `3000` 映射至容器端口 `3000`，将 `/mnt/user/appdata/mediary-scout` 挂载到 `/app/data`。请分别备份数据目录和 PostgreSQL 数据库。内置远程访问和 Tailnet 默认关闭，请仅在可信网络中开放 WebUI。

## Install on Unraid

This official template runs `ghcr.io/fancydirty/mediary-scout:v2027.01.01`. It starts only the application. **Provide a separate PostgreSQL 16 instance** before installing.

1. Create a dedicated role and a database owned by that role on a PostgreSQL 16 server reachable from the container.
2. Open [mediary-scout.xml](mediary-scout.xml), select **Raw**, and save the XML on the Unraid host as `/boot/config/plugins/dockerMan/templates-user/my-mediary-scout.xml`. Keep any existing configuration with that name intact.
3. Open **Docker → Add Container** in Unraid, select `mediary-scout` from **Template**, and fill in both required fields below.
4. Check the port and data path, then click **Apply**. Once the container starts, click its icon and choose **WebUI**.

| Required field | Value |
| --- | --- |
| PostgreSQL 16 URL (`MEDIA_TRACK_POSTGRES_URL`) | Use `postgres://USER:PASSWORD@HOST:5432/DATABASE`. Replace the placeholders and percent-encode special characters in the username and password. Use a reachable database host. Inside this container, `localhost` points to Mediary Scout itself. |
| Worker Secret (`MEDIA_TRACK_WORKER_SECRET`) | Run `openssl rand -hex 32` in a terminal and paste the generated random key here to protect `/api/workflows/*`. Keep the key private. |

By default, Unraid maps host TCP port `3000` to container port `3000` and mounts `/mnt/user/appdata/mediary-scout` at `/app/data`. Back up the data directory and PostgreSQL database separately. Built-in remote access and Tailnet are off by default. Keep the WebUI on a trusted network.
