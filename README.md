# raythor2023.github.io — app-ads.txt 托管仓库

这个仓库是 **AdMob 账号级**基础设施，服务于 `raythor2023` 账号下的**所有 App**，不是只给 PoseFunity 用的。

- 根路径文件：`app-ads.txt` → `https://raythor2023.github.io/app-ads.txt`
- AdMob publisher ID：`pub-7670197263155760`
- 开发者网站 / 营销网址统一填：`https://raythor2023.github.io/`

## 多个 App 需要多个文件吗？不需要

**app-ads.txt 按「开发者网站域名」组织，不按 App、也不按 Git 仓库组织。**

官方 FAQ 原文：`You must host your app-ads.txt file in the root directory of your developer website`，访问地址固定为 `域名/app-ads.txt`。文件名是字面量，不能改成 `posefunity-app-ads.txt`、`pongtrace-app-ads.txt` 之类按 App 命名；同一根路径下也没有「多个 app-ads.txt」的余地。

| 场景 | 文件数量 | 说明 |
|---|---|---|
| 多个 App 都用同一域名（推荐） | **1 个** | 所有 App 的营销网址都填本域名，共用这一份 |
| 多个 App 用了不同域名 | 每个域名各 1 份 | 是内容相同的**副本**，要同步维护，不是按 App 拆配置 |
| 新增 App / 广告位 / 聚合平台 | 仍是 1 个 | 聚合平台的记录行追加进同一个文件 |

多个 App 各自在 AdMob 后台验证状态，是因为爬虫从**各自的商店页**读到营销网址再去抓文件；文件本身只有一份。不同 App 接了不同广告平台也不需要分文件——所有授权卖方记录都合并写在这一个文件里。

**一个 Git 仓库里放多个 App 的网页（例如 web-server 同时有 PongTrace 和 PoseFunity 页面）完全正常**，跟 app-ads.txt 放几份没有关系。

### 唯一权威位置

```
https://raythor2023.github.io/app-ads.txt     ← 爬虫抓这个
```

`web-server` 仓库 `public/` 下曾放过一份相同内容，部署后位于 `/web-server/app-ads.txt`。爬虫**不会**请求这个带路径的地址，因此它是无效副本，仅作历史参考，不要以它为准。以后维护只改本仓库根目录这一份。

## pub ID 到底是什么

`pub-7670197263155760` 是 **AdMob 账号编号**（publisher ID），不是「一个 App 一张广告许可证」。证据就在本项目自己的配置里，三个 ID 共享同一串数字前缀：

```
app-ads.txt 里的账号：  pub-7670197263155760
PoseFunity 的 App ID：  ca-app-pub-7670197263155760~5311608407
开屏广告单元 ID：       ca-app-pub-7670197263155760/8399410280
横幅广告单元 ID：       ca-app-pub-7670197263155760/4264724154
```

以后 PongTrace 或任何新 App 注册时，拿到的 App ID 仍是 `ca-app-pub-7670197263155760~另一个编号`，**前缀不变**。所以不管多少个 App，账号只有一个，app-ads.txt 里代表这个账号的记录也只有一行。

### 文件里可以放很多行吗

可以，但每一行代表一个**授权卖方**（有权销售这个账号广告库存的平台），不是一个 App：

```
google.com, pub-7670197263155760, DIRECT, f08c47fec0942fa0
applovin.com, <平台给的ID>, DIRECT, <平台给的TAGID>      ← 接入 AppLovin 时追加
google.com, pub-第二个账号ID, DIRECT, f08c47fec0942fa0    ← 只有开了第二个 AdMob 账号才加
```

- 多个 App、同一账号 → 永远只占 Google 那一行
- 接了新的聚合 / 中介平台 → 加一行该平台的记录
- 注册了第二个 AdMob 账号（例如换公司主体）→ 才会出现第二个不同的 `pub-` 编号

类比：这份文件是公司官网上的一份「授权经销商名单」。公司只有一家，名单只贴一份；公司在很多商场开店（多个 App），每家店门牌写着官网地址（营销网址），检查的人顺着地址找到官网看同一份名单即可。名单上可以列好几家经销商（多个平台），但那是「谁有权卖货」，不是「哪家店」。

### AdMob 的验证链条

1. 从**每个 App 各自的商店页**读取营销网址
2. 对该域名请求 `/app-ads.txt`（所有 App 指向同一域名 → 抓到同一份文件）
3. 检查文件里的 pub ID 是否等于该 App 所属 AdMob 账号的 pub ID，对上就把**这个 App** 标记为已验证

所以验证状态是逐个 App 显示的，但读取的是同一份文件。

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
