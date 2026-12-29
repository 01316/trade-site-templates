# 外贸展示站模板库 · Trade Showcase Templates

9 套给外贸客户用的展示站：3 套工厂站、3 套产品站、3 套实验款（编辑式、霓虹科技、便当格）。
纯 HTML + CSS，没有构建步骤，也没有外部依赖；页面上有 EN / 中 切换，手机端直接适配，每张图都带中英图注。

> Nine ready-to-deliver showcase templates for B2B trade sites.
> Plain HTML and CSS, no build, no dependencies, bilingual, responsive.

## 模板清单

| 文件 | 类型 | 适合谁 | 页面结构 |
| --- | --- | --- | --- |
| `f1.html` Forge & Flow | 工厂 / 产能 | 中小型代工厂，产能是卖点 | 产能数字 → 四个生产单元 → 接单五步 → 现场照片 → 询盘 |
| `f2.html` Bright Works | 工厂 / 验厂 | 要验厂、做长期订单 | 车间大图 → 四段质检 → 画廊 → 客户墙 → 照片带 |
| `f3.html` Precision Dark | 工厂 / 工程 | 工程能力强的 ODM | 能力矩阵 → 三档合作 → FAQ → 照片带 |
| `p1.html` Catalog Grid | 产品 / 目录 | SKU 多、要走白牌 | 商品网格 → 单品详情 → 三个卖点 → 实拍带 |
| `p2.html` Dark Gear | 产品 / 单品 | 一款爆品，参数即卖点 | 单品英雄 → 四个数字 → 完整参数 → 实拍图 |
| `p3.html` Long Story | 产品 / 长页 | 客单高，要讲定制 | 系列交替长页 → 场景 → 下单四步 → 仓储与产线 |
| `n1.html` Werkstatt | 编辑式 / 杂志 | 买家愿意读字、看重工艺 | 衬线标题 → 首字下沉 → 编号章节 → 引文 → 公差表 |
| `n2.html` Volt Series | 科技 / 霓虹暗色 | 消费电子，参数就是卖点 | 发光首屏 → 环形指标 → 玻璃卡 → 横滑参数表 |
| `n3.html` Grid Supply | 便当格 / 现货 | 现货、起订量、价格要一眼看清 | 便当格拼图 → 商品卡 + 筛选 → 跑马灯 → 客户评价 |

页面 10–18 KB，`assets/base.css` 是共用的基础样式（字体、按钮、区块、页脚、语言切换条、图注规则），每个页面只再带自己那一段。首页 `index.html` 是目录。

## 结构

```
index.html          目录页（9 张卡片，带缩略图）
assets/base.css     共用样式
assets/img/*.jpg    示例照片 8 张（贴片线、注塑、质检、线束、仓储、充电器、充电宝、端子）
f1 f2 f3 .html      工厂站
p1 p2 p3 .html      产品站
n1 n2 n3 .html      实验款
.nojekyll
LICENSE
```

## 关于里面的照片

仓库里的 8 张照片是专门生成的示意图，不是任何一家真实工厂的实拍，目的是让你一眼看出排版放上真图之后是什么样子。

交付给客户前必须换成客户自己的车间和产品照片，尺寸按 1200×800 裁。别把示意图当案例发出去，这是底线。

## 部署到 GitHub Pages

1. 新建仓库（Public），把本目录推到 `main`。
2. 仓库 Settings → Pages，Source 选 **Deploy from a branch**，Branch 选 `main`，目录 `/ (root)`。
3. 一两分钟后打开 `https://<用户名>.github.io/<仓库名>/`。

`.nojekyll` 是为了让 Jekyll 别插手，`_` 开头的文件也能原样发出去。要绑自己的域名，在 Pages 里填域名，DNS 加一条 CNAME 指向 `<用户名>.github.io`。

## 交付给客户时改这几处

| 要改的 | 位置 |
| --- | --- |
| 文案 | `.html` 里可见文字，以及文件末尾 `I18N` 对象（英文一份、中文一份，改一边两边同步） |
| 照片 | `assets/img/` 里同名替换，或在 `<figure>` 里改 `src`。图注在 `figcaption` 里，中英各一段 |
| 品牌色 | 文件头部 CSS 变量与主色值，改 3–4 个色号整套换肤 |
| 询盘表单 | 默认 `onsubmit="return false"`，不发信。接 Formspree 填 `action` 和 `method="POST"`，或自建 Worker 转邮件 |

## 一点说明

公司名、电话、地址、认证、产能、价格、客户 logo 全是占位内容，交付前必须换成客户真实信息。CE / FCC / RoHS / UL 这类认证和产能数字尤其不能照抄，写错了是客户担责任。

这里没有后端、数据库、支付和账号系统。要询盘入库、多语言路由、内容后台，得另外接。

## License

MIT © wk-悟空方舟 (github.com/01316)。可以商用、可以改、可以交付给客户，保留版权声明即可。
