# 功能说明

## 响应式布局

FlatPaper 使用：

- 首页 / 列表页三栏
- 文章页两栏
- 窄屏下移动端侧栏抽屉

移动端顶部导航只保留：

- 侧栏菜单
- 站点标题
- 搜索
- 明暗切换

Brandmark 链接组会移动到侧栏作者卡片下方，主题色点则直接显示在抽屉顶部，与关闭按钮同排。

根层会裁剪横向溢出，避免固定全屏背景 / 遮罩在移动调试视口里产生横向滚动条。

## 首页开屏 Hero

`home_hero` 可在首页第 1 页增加一个可选的首屏介绍区。

它可以展示：

- 站点标题或自定义开屏标题
- profile 中的角色、简介、头像、社交链接与 RSS 链接
- 内置手账纸张背景
- 固定背景图，或从图片数组中随机选择一张
- 可配置的图片暗色遮罩
- 跳入首页内容区的底部纸片贴纸按钮，内置 9 组颜色 + 贴纸预设，跟随暗色模式
- 可拖动的手账贴纸
- 最多 5 张自定义图片贴纸，并可带访问确认链接

Hero 默认关闭；只有设置 `home_hero.enable: true` 后才会替换普通首页开头。

可用配置见[配置说明 → 首页开屏](configuration.md#首页开屏)。

### 渐进式大图加载

`home_hero.image_progressive` 为开屏背景启用 Medium 风格的渐进加载与滚动离场：

```yaml
home_hero:
  enable: true
  image: /images/hero.jpg
  image_progressive: true
  image_placeholder: /images/hero-lqip.jpg   # 可选
```

- 先铺一张高斯模糊的小图（`image_placeholder`），照片层在它上方淡入完成交接，中途不会露出底色；未配置小图时不渲染模糊层，照片直接在纸面底色上淡入
- 入场：大图加载完成后，照片层从 `scale(1.5)` 缩回 `1` 并由透明淡入，2.2s（沿用 pr-9 的曲线）。入场由加载完成触发而不是按页面解析计时，所以有缓存时立刻开始，慢网下也不会在图片到达前空放
- 多图轮播的随机选图与上述加载流程都在开屏内的一段内联脚本里完成，先于首帧执行，不依赖 `main.js`：不会先请求第一张图再换掉，慢网下也不会因为脚本包没到而失效
- 滚动离场：照片固定在视口中不随页面滚走，原地放大 `+0.3` 并随进度逐渐高斯模糊（最大 `12px`），开屏下缘像幕布一样从它上面收起。照片全程不透明，不会透出纸张底色。效果只作用在照片层（位于贴纸与 profile 卡片之下），内容不受影响
- **渐进加载是 `image` 的加载表现，不是第二个图源**：照片层由模板渲染、始终存在、消费同一个 `--hero-bg-image`，所以 `image_overlay`、`mobile_image`、多图轮播全部照常生效
- 失败即降级：禁用 JS 时直接显示 `image` 本身（模糊层带 `hidden`，只由内联脚本解除）；图片 404 时撤掉模糊层，露出纸面底色；请求超过 8 秒仍未完成则放开照片层，图片到达后直接盖在模糊层上
- 滚动只驱动照片层的 `transform` 与 `filter`。该层固定定位、独立合成，模糊半径变化由 GPU 完成，不触发重绘
- `prefers-reduced-motion` 下不注册滚动监听，照片也不固定，随开屏一起滚走
- `image_placeholder` 不要填随机图接口，否则模糊层预览的是另一张照片

### 滚动渐入

首页模块（featured 轮播、章节标题、文章卡片，以及侧栏的 profile / 分类 / 标签卡）进入视口时逐个上浮渐显：

- 元素带 `reveal` 类，`main.js` 用 IntersectionObserver 在进入视口时添加 `is-revealed`，只触发一次
- 文章卡片按索引交错出场（每 60ms 递增，上限 300ms），延迟通过 `--reveal-delay` 自定义属性传入，不会影响卡片自身的 hover 过渡
- 出场动画结束后不残留任何 `transform` 声明，因此卡片的 hover 抬升照常生效
- 隐藏由 `<html class="reveal-ready">` 控制，该类由 head 内联脚本在首屏绘制前添加。没有 JS、浏览器不支持 IntersectionObserver、或 `main.js` 未能执行时都不会隐藏（最后一种由 2 秒兜底移除该类），内容始终可见
- `prefers-reduced-motion` 下直接显示，不做动画
- 自定义页面给元素加 `reveal` 类即可复用；需要错开出场时再加内联 `--reveal-delay`

## 封面图

文章卡片和精选图按以下顺序解析：

1. `cover`
2. `thumbnail`
3. `image`
4. `banner`
5. 渲染正文中的第一张 `<img>`

没有图片时使用 CSS 插画回退。

当 `post_top_img.mode` 为 `top_img` 或 `fallback` 时，文章页顶部会渲染解析到的顶部图。标题直接叠加在图片上，图片在下方渐变回纸面。文章 front-matter 中的 `top_img` 优先级最高，`top_img: false` 可关闭单篇顶部图。

独立页面和特殊 `type:` 页面也支持页面自己的 `top_img`。页面顶部图不读取 `post_top_img`，也不回退到其它字段；只有当前页面 front-matter 写了 `top_img` 时才会显示。留言板页面例外：未填写 `top_img` 时会使用 `cover`。

## 搜索

点击 Header 放大镜或按 `Ctrl+K` / `Cmd+K` 打开搜索。

搜索索引在构建时生成为独立文件 `flatpaper-search.json`，首次打开搜索面板时按需加载，不内联进页面。`search.limit` 可限制为最新 N 篇文章。匹配关键词会用 `<mark>` 高亮。

## 深色模式与主题色

深色模式存储在 `localStorage['flatpaper-mode']`，并在绘制前恢复状态。

主题色由 `color` 配置默认值，用户也可以手动切换：

- 桌面端：Header 调色盘
- 移动端：侧栏顶部色点

选择结果存储在 `flatpaper-accent` cookie。

## 精选轮播

`featured` 可在首页第 1 页置顶最多四篇文章。

行为：

- 1 篇：静态卡片
- 2 到 4 篇：轮播
- 支持箭头按钮
- 支持圆点指示器
- 支持键盘左右键
- 自动播放会在 hover / focus 时暂停

## 文章体验

文章页包含：

- 粘性 TOC
- 封面感知的文章头部
- 上一篇 / 下一篇
- 相关文章卡片
- 评论跳转按钮
- 分享按钮
- 可选自定义 reaction 按钮

## 代码块

代码块包含：

- 从 highlight class 自动识别语言徽标
- 复制按钮
- 折叠按钮
- 单击 gutter 行号高亮
- 双击 gutter 行号复制该行
- `dark`、`sand`、`light`、`simple` 代码主题

纯文本别名（`plain`、`plaintext`、`text`、`txt`、`none`、`raw`）会隐藏语言徽标。

## 友链页

`type: links` 读取 `source/_data/links.yml`。

卡片支持：

- 分组
- 头像图片
- 首字母头像回退
- 描述
- 可选 RSS 徽标
- hover 信号脉冲动画
- 链接数据下方继续渲染页面 markdown 正文

## 赞赏名单

在关于页等独立页面的正文中用 `rewardlist` 标签列出赞赏者，即可获得手账便签风格的赞赏名单卡片。每张卡片是带胶带、轻微歪斜的纸条，右上角是圆形头像。

一行一位，字段用 `|` 分隔，顺序为 `昵称 | 金额 | 日期 | 头像`。只有昵称必填，中间的字段可以留空（`昵称 || 2026-01-01`）：

```markdown
{% rewardlist %}
晓美焰 | ¥100 | 2026-08-14
鹿目圆 | ¥50 | 2026-08-09 | /images/madoka.jpg
巴麻美
{% endrewardlist %}
```

名单较长时可以放进站点数据文件，用 `rewardlistfrom` 读取。参数是数据路径：第一段是 `source/_data/` 下的文件名，其余是文件内的键。

```yaml
# source/_data/rewards.yml
list:
  - name: 晓美焰
    amount: ¥100
    date: 2026-08-14
  - name: 鹿目圆
    amount: ¥50
    date: 2026-08-09
    avatar: /images/madoka.jpg
```

```markdown
{% rewardlistfrom rewards.list %}
```

两个标签都会在名单下方输出一行汇总（人数与最近的日期）；在标签名或数据路径后加 `nototal` 可以去掉，例如 `{% rewardlist nototal %}`、`{% rewardlistfrom rewards.list nototal %}`。

标签输出的就是下面这段结构，所以也可以继续手写 HTML：

```html
<div class="reward-list">
  <div class="reward-list__item reward-list__item--p1">
    <img class="reward-list__avatar no-zoom" src="/images/donor.jpg" alt="昵称" loading="lazy" referrerpolicy="no-referrer">
    <span class="reward-list__name">昵称</span>
    <div class="reward-list__bottom">
      <span class="reward-list__amount">¥100</span>
      <time class="reward-list__date">2026-01-01</time>
    </div>
  </div>
</div>
<p class="reward-list__total">共 <strong>1</strong> 人 · 最新更新时间：<time datetime="2026-01-01">2026-01-01</time></p>
```

特性：

- **金额档位配色**：JS 自动解析金额文本并着色，无需手写样式类——≥100 红、≥50 绿、≥20 棕黄、≥10 蓝、≥5 紫、≥1 橄榄绿（对应人民币纸币色）。手动添加 `reward-list__amount--100` 之类的类可显式覆盖。
- **循环配色**：`--p1` 到 `--p5` 五个纸色档位（红/蓝/绿/橙/紫），胶带颜色随纸色切换。
- **头像**：圆形头像贴在右上角；标签里不填头像时自动显示昵称首字。手写 HTML 时用带 `no-zoom` 的 `img`，或 `.reward-list__avatar--text`。
- **响应式**：桌面多列自动排布，窄屏降为单列；支持深色模式与 `prefers-reduced-motion`。

## 多语言界面

FlatPaper 的内置界面文案已本地化，根据 Hexo 站点 `language` 配置选择，支持 `zh-CN` 与 `en`，并回退到 `zh-CN`。

- 模板文案通过主题 i18n helper 解析，数据来自 `languages/zh-CN.yml` 与 `languages/en.yml`。
- `source/js/main.js` 运行时用到的文案（搜索状态、代码控件、锚点标签）以 `window.FLATPAPER_I18N` 注入页面，不在脚本中硬编码。
- 只翻译主题界面文案，文章内容和站点数据保持原样。

选择规则见[配置说明 → 语言](configuration.md#语言)。

## 可选集成

FlatPaper 内置可选接入：

- Twikoo
- Artalk
- Fancybox
- Umami
- Google Analytics 4
- Google AdSense
- RSS 资料链接
- 自定义 HTML 注入
