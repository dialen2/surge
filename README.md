# Surge 模块仓

自用 Surge 模块集合。模块放在 `modules/`，模块引用的脚本放在 `scripts/`，脚本地址一律指向本仓 raw 链接，不依赖原作者仓库，更新时整仓一起维护。

## 目录结构

```
modules/    Surge 模块（.sgmodule）
scripts/    模块引用的脚本（.js）
```

## 模块列表

| 模块 | 说明 | 安装链接 |
| --- | --- | --- |
| 封面解密 | Rex 模块封面直连，加密封面本地解密 | [cover-decrypt.sgmodule](https://raw.githubusercontent.com/dialen2/surge/main/modules/cover-decrypt.sgmodule) |

## 封面解密（cover-decrypt）

原作者：[xhs134](https://github.com/xhs134/surge)，本仓为搬运自用版，逻辑未改，仅把脚本地址与主页换成本仓。

### 解决什么问题

部分 Rex 模块的封面图是加密的（图床返回的不是真图片字节），或者图床有防盗链，封面只能靠 Cloudflare 中转解密后才能显示。本模块在 Surge 本地完成解密与防盗链处理，封面直连显示，不再依赖中转服务。

覆盖的站点与算法：

- 黄果 / 51吃瓜 / 每日大赛 / 探花：AES-CBC 解密
- 91短视频：AES-ECB 解密
- 逼哩：XOR 解密
- jdbstatic 图床：经 images.weserv.nl 代理取图

### 工作原理

模块由三部分组成：

1. **MITM 名单**：对各站图床域名开启 MITM，脚本才能拿到图片响应体。名单包含 `pic.*.cn`、`pic.*.com`、各站图床后缀（`frcfwb.cn`、`ollkqg.cn`、`tukqxb.cn`、`ksfwni.cn`、`lkkwip.cn`）、`*.jdbstatic.com`、`th91jx.xyz` / `th91jx.com` 及一批已知的 `pic.` 镜像主机。
2. **URL Rewrite**：`*.jdbstatic.com` 的图片请求 302 重定向到 `images.weserv.nl` 代理取图。
3. **两个脚本**（`scripts/cover-decrypt.js`，同一脚本按触发类型分工）：
   - `cover-referer`（http-request）：按图床域名补正确的 Referer 过防盗链（黄果、51吃瓜、每日大赛、探花各有对应 Referer），逼哩图床则删除 Referer。
   - `cover-decrypt`（http-response，binary-body-mode，最大 4 MiB）：拿到响应体后先按魔数判断是不是真图片（JPEG/PNG/GIF/WebP），是真图直接放行；不是则按域名选算法解密（`frcfwb.cn` 走 AES-ECB，`lkkwip.cn` 走 XOR，其余走 AES-CBC），解密结果再验魔数，验过才回填并修正 Content-Type、加 7 天缓存头。CBC 家族在原主机空体或解不出时，会自动换镜像主机同路径重试兜底。

### 安装方法

1. Surge → 模块 → 安装新模块，粘贴安装链接：
   `https://raw.githubusercontent.com/dialen2/surge/main/modules/cover-decrypt.sgmodule`
2. 确认 MITM 已开启且 CA 证书已安装并信任（模块需要 MITM 图床域名才能解密）。
3. 把各 Rex 模块设置里的「封面中转地址」清空，封面即直连显示。中转地址留着也不冲突，走中转的封面不经过本模块。

### 维护说明

- 图床换新域名时，封面会再次不显示：需要把新域名加进模块的 MITM 名单；如果是新站点，还要在脚本里补 Referer 规则与解密算法分支。
- CBC 镜像主机名单在脚本的 `CBC_MIRRORS` 里，镜像失效时更新该数组。
- 本仓后续新增模块统一放 `modules/`，引用脚本放 `scripts/`，并在本 README 的模块列表里登记一行。

## 致谢

- 封面解密模块与脚本原作者：[xhs134](https://github.com/xhs134/surge)
- 脚本内嵌 CryptoJS（MIT 许可）
