# 外贸展示站模板库 · Trade Showcase Templates

6 套给外贸客户用的展示站模板：3 套讲工厂能力，3 套讲产品目录。
纯 HTML + CSS，没有构建步骤，也没有外部依赖；页面上有 EN / 中 切换，手机端直接适配。

> Six ready-to-deliver showcase templates for B2B trade sites.
> Single-file HTML, no build, no dependencies, bilingual, responsive.

## 模板清单

| 文件 | 类型 | 适合谁 | 页面结构 |
| --- | --- | --- | --- |
| `f1.html` Forge & Flow | 工厂类 | 中小型代工厂，产能是卖点 | 产能数字 → 四个生产单元 → 接单流程 → 询盘 |
| `f2.html` Bright Works | 工厂类 | 要验厂、做长期订单 | 车间大图 → 四段质检 → 车间画廊 → 客户墙 |
| `f3.html` Precision Dark | 工厂类 | 工程能力强的 ODM | 能力矩阵 → 三档合作模式 → FAQ |
| `p1.html` Catalog Grid | 产品类 | SKU 多、要白牌 | 商品网格 → 单品详情 → 三个卖点 |
| `p2.html` Dark Gear | 产品类 | 单品爆款、参数即卖点 | 单品区 → 四个数字 → 完整参数 |
| `p3.html` Long Story | 产品类 | 要讲清定制能力 | 系列交替长页 → 应用场景 → 下单四步 |

每套页面 10–15 KB，`assets/base.css` 是 6 页共用的基础样式（字体、按钮、区块、页脚、语言切换条），每个页面只再带自己那一段。首页 `index.html` 是目录页。

## 部署到 GitHub Pages

1. 新建仓库（Public），把本目录文件推到 `main`。
2. 仓库 Settings → Pages，Source 选 **Deploy from a branch**，Branch 选 `main`，目录 `/ (root)`。
3. 一分钟左右后打开 `https://<用户名>.github.io/<仓库名>/`。

目录里的 `.nojekyll` 是为了让 Jekyll 别插手，`_` 开头的文件也能原样发出去。
要用自己的域名，就在 Pages 里填域名，然后到 DNS 服务商加一条 CNAME 指向 `<用户名>.github.io`。

## 交付给客户时改这几处

文案直接改 `.html` 里的文字，中英两份都在文件末尾的 `I18N` 对象里，改完两边会同步。图片位都写了建议尺寸（`data-label`），照尺寸换图就行。

询盘表单现在是 `onsubmit="return false"`，不会发出去。接法两种：Formspree（`action="https://formspree.io/f/你的ID"` 加 `method="POST"`），或者自己写个 Cloudflare Worker 转邮件。

换品牌色看每个文件头部的 CSS 变量和主色值，改 3 到 4 个色号就能整套换肤。

## 结构

```
index.html        目录页
assets/base.css   共用样式
f1 f2 f3 .html    工厂类
p1 p2 p3 .html    产品类
.nojekyll
LICENSE
```

## 一点说明

模板里的公司名、认证、产能、价格、客户 logo 全是占位内容，交付前必须换成客户真实信息。认证（CE / FCC / RoHS / UL）和产能数字尤其不能照抄，写错了是客户担责任。

这里没有后端、数据库、支付和账号系统。要询盘入库、多语言路由、内容后台，得另外接。

## License

MIT © wk-悟空方舟 (github.com/01316)。可以商用、可以改、可以交付给客户，保留版权声明即可。
