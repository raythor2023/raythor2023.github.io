# raythor2023.github.io — app-ads.txt 托管仓库

这个仓库是 **AdMob 账号级**基础设施，服务于 `raythor2023` 账号下的**所有 App**，不是只给 PoseFunity 用的。

- 根路径文件：`app-ads.txt` → `https://raythor2023.github.io/app-ads.txt`
- AdMob publisher ID：`pub-7670197263155760`
- 开发者网站 / 营销网址统一填：`https://raythor2023.github.io/`

## ID 层级（别搞混）

| 层级 | 例子 | 作用范围 | 写在 app-ads.txt 里吗 |
|---|---|---|---|
| publisher ID | `pub-7670197263155760` | 整个 AdMob 账号 | **是**（一行） |
| App ID | `ca-app-pub-7670197263155760~5311608407` | 单个 App | 否 |
| 广告单元 ID | `ca-app-pub-7670197263155760/8399410280` | 单个广告位 | 否 |

App ID 必须**每个 App 单独在 AdMob 后台注册**，不能跨 App 复用（iOS 侧一个 App 只能有一个 `GADApplicationIdentifier`）。广告单元 ID 技术上可以跨 App 复用，但会让报表混在一起，建议每个 App 各建各的。

## 什么时候不用改这个文件

- 新增 App（同一 AdMob 账号、同一开发者网站域名）
- 新增广告位 / 广告格式（开屏、横幅、插屏、激励视频）
- 改 App 代码、发新版本、换广告单元 ID

这些情况只要保证新 App 的商店页「营销网址」指向本域名即可，文件本身一个字都不用动。

## 什么时候必须改

1. **换 AdMob 账号 / 新增第二个 publisher ID** → 加一行对应的 `google.com, pub-新ID, DIRECT, f08c47fec0942fa0`
2. **接入聚合 / 中介平台**（AppLovin MAX、Unity LevelPlay、Pangle、Meta、Mintegral 等）→ 每个平台会提供自己的 app-ads.txt 记录行，逐行追加；移除平台时删掉对应行
3. **换开发者网站域名** → 新域名根目录也要能返回同样内容的 `app-ads.txt`，并同步更新各 App 商店页的营销网址
4. **publisher ID 变更** → 更新 Google 那一行

## 注意事项

- 文件名必须是字面量 `app-ads.txt`，不能改、不能加点前缀
- 必须返回 HTTP 200 且 `Content-Type: text/plain; charset=utf-8`，不要重定向到 HTML 页面
- `robots.txt` 必须允许 `Google-adstxt`、`Mediapartners-Google`、`Googlebot`
- 修改后 AdMob 最长 24 小时重新抓取；可在 AdMob 后台 app-ads.txt 页点「检查是否更新」，详细状态页会显示爬虫实际请求的 URL
- 若某个 App 用了**不同的**开发者网站域名，那个域名根目录必须单独放一份内容相同的 app-ads.txt

## 自测

```
curl -I https://raythor2023.github.io/app-ads.txt
curl    https://raythor2023.github.io/app-ads.txt
curl    https://raythor2023.github.io/robots.txt
```
