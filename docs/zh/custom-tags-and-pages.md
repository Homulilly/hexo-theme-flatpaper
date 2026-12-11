# 自定义标签与页面

## Note 标签

```markdown
{% note success %}
一个 success 提示。
{% endnote %}

{% note warning 注意事项 %}
提供标题时，note 会渲染为可折叠 disclosure。
{% endnote %}
```

支持类型：

- `default`
- `primary`
- `success`
- `info`
- `warning`
- `danger`

添加标题会让 note 渲染为原生 `<details>` 折叠块。

## VitePress 风格容器

FlatPaper 也支持把 VitePress 风格容器改写为 note：

```markdown
::: success
一个 success 提示。
:::

::: warning 注意事项
提供标题时会折叠。
:::
```

改写发生在 `before_post_render`。代码块和四空格缩进代码里的 `:::` 会被保留。

## Tabs 标签

```markdown
{% tabs 标签, 1 %}
<!-- tab -->
**选项卡 1**
<!-- endtab -->
<!-- tab 自定义名称 -->
内容...
<!-- endtab -->
{% endtabs %}
```

参数：

- 第一个参数：未命名 tab 的基础名称
- 第二个参数：从 1 开始的默认 tab 索引
- 第二个参数为 `-1` 时启用折叠模式

折叠模式下所有 tab 初始关闭，点击当前 tab 可再次折叠。

## 特殊页面

front-matter 中的 `type:` 会把页面路由到自定义布局：

```yaml
---
title: 友情链接
type: links
---
```

识别值：

- `404`
- `links`
- `friends-feed`
- `guestbook`
- `tags`
- `categories`

其他值会回退到默认页面布局。

独立页面和特殊 `type:` 页面可在该页面 front-matter 中设置页面自己的顶部图：

```yaml
---
title: 友情链接
type: links
top_img: /images/pages/links.jpg
---
```

页面顶部图只读取当前页面的 `top_img`，没有主题级回退或配置；不填写 `top_img` 时不会渲染顶部图。唯一的例外是留言板页面，它还会读取 `cover`，见下文「留言板页面」。

要生成静态 404 页面，可在 Hexo 站点中创建 `source/404.md`：

```yaml
---
title: 页面不存在
layout: 404
permalink: /404.html
comments: false
---
```

线上托管时请确保站点根目录保留 `404.html`，必要时在托管平台配置为自定义 404 页面。

## 友链页数据

`type: links` 读取 `source/_data/links.yml`：

```yaml
- class_name: DEMO
  class_desc: 用于测试卡片渲染的链接示例。
  flink_style: demo
  link_list:
    - name: GitHub
      link: https://github.com/
      avatar: https://github.githubassets.com/favicons/favicon.svg
      descr: 代码托管与协作平台。
      rss: https://github.blog/feed/
```

页面 front-matter 下方的 markdown 正文仍会渲染在卡片网格后面。

## Friend-Circle-Lite 数据

FlatPaper 会在构建时读取 `source/_data/links.yml`，并默认输出 Friend-Circle-Lite 可读取的 `/friend.json`。只有配置了非空 `rss` 字段的友链会写入该文件：

```json
{
  "friends": [
    ["GitHub", "https://github.com/", "https://github.githubassets.com/favicons/favicon.svg"]
  ]
}
```

字段映射：

- `name` -> 站点名称
- `link` -> 站点首页
- `avatar` -> 头像
- `rss` -> 是否写入 `/friend.json`；该字段本身不会写入 Friend-Circle-Lite 的数组
- `linkpage` / `link_page` / `linkPage` -> 可选友链页地址；存在时会输出四项数组，供 Friend-Circle-Lite 做反链检测

在 Friend-Circle-Lite 的 `conf.yaml` 中填写：

```yaml
spider_settings:
  json_url: "https://example.com/friend.json"
```

如果某个友链的 RSS 无法自动探测，可在 Friend-Circle-Lite 的 `specific_RSS` 中按友链 `name` 单独指定。

## 友链朋友圈页面

`type: friends-feed` 会读取页面 front-matter 中的 Friend-Circle-Lite `all.json` 地址，并使用 FlatPaper 内置 UI 渲染文章流：

```yaml
---
title: 朋友圈
type: friends-feed
comments: false
fcl_all_json: https://raw.githubusercontent.com/OWNER/REPO/page/all.json
page_size: 20
source_label: 数据源
---
```

`fcl_all_json` 也可写作 `all_json`。`page_size` 和 `source_label` 可省略；不同页面可以填写不同的 `all.json`。

如果使用 GitHub raw 地址，不需要给 FCL 的 `page` 分支绑定 GitHub Pages 或自定义域名。

## 留言板页面

`type: guestbook` 会把页面做成一桌摊开的信件。页面标题与正文是最上面的一张大明信片，右上角的「写留言」邮票会跳到底部评论框，留言总数以邮戳的形式盖在邮票旁。该页面自己的评论则被重新渲染成一张张明信片：左上角是昵称和日期，右上角是带齿孔的邮票（头像）和盖着留言日期的邮戳，留言写在横线上。纸张（白卡、航空信边，或黄、粉、蓝、绿、紫、橙的浅色彩卡）、邮票色、邮戳墨色与歪斜角度由留言 id 确定性派生。默认最新优先，也可以切换为随机排序。页面底部仍是常规评论区，访客在那里发言，刷新后留言就会出现在页面上：

```yaml
---
title: 留言板
type: guestbook
page_size: 12
---
```

前置条件：主题配置中启用了 Twikoo（`comments: twikoo` + `twikoo.envId`）或 Artalk（`comments: artalk` + `artalk.server`）。未配置时页面显示提示，不出现「写留言」邮票，底部评论区不受影响。

行为说明：

- 只展示主楼留言（最新 100 条以内），楼中楼回复请在底部评论区查看；每张明信片有「查看留言」链接可跳转过去。
- 「最新 / 随机」可切换排序，再点一次「随机」会重新洗牌。两种排序都按从左到右的顺序排版，高度不一的明信片会自动错落填满各列。
- 明信片展示纯文本，并从 Twikoo HTML 或 Artalk markdown/HTML 中提取图片、表情缩略图；富文本格式不会重新渲染，不安全的图片 URL 会被忽略，底部评论区仍显示完整评论 UI。
- 很短的留言（14 个字以内、单行、不带图）会用大字书写；超过 8 行的留言先折叠，可点「展开全文」。
- Twikoo 的头像会印在邮票上。Gravatar 头像（以及 `/avatar/<hash>` 形式的镜像地址）会以 `d=blank` 请求并叠在昵称首字符上，没有设置头像的访客会透出首字符，而不是 Gravatar 的灰色默认头像。Artalk 的公开接口不返回头像地址，邮票统一使用昵称首字符。
- 邮戳上的地名取自站点域名，日期取自留言时间。
- `page_size` 控制每批展示的张数（默认 12，上限 50），超出部分通过「展开更多留言」按钮加载。
- front-matter 正文（markdown）会写在最上面那张大明信片上，可用作开场白；`subtitle` 显示在标题下方。站点 `_config.yml` 的 `author` 会出现在「寄给 …」一行。
- 大明信片可以带一张题图：在 front-matter 填写 `top_img` 或 `cover` 即可，两者都写时使用 `top_img`，`top_img: false` 关闭题图。有题图时标题压在图片下缘，「写留言」邮票贴在图片与纸面的交界处。

## 堆叠相册（Stack Album）

一组像扑克牌一样堆叠的照片：点击最上层，它会被抽起并滑到牌堆底部（澎湃 OS 相册风格）。最上层清晰，下方各层做模糊处理。

```markdown
{% stackalbum %}
![横图](https://example.com/landscape.jpg "h")
![竖图](https://example.com/portrait.jpg "v")
![自动](https://example.com/auto.jpg)
{% endstackalbum %}
```

- 可选参数 `宽,高` 控制容器尺寸（默认 `480,480`）。
- 每张图可用 markdown title 声明方向：`"h"` 横屏卡（480×320）或 `"v"` 竖屏卡（320×480）；不填的按图片自身宽高比在客户端判断。
- `object-fit: cover` 铺满卡片，横图横向满铺、无上下留白。
- 抽起 0.26s → 滑落 0.38s；动画期间锁定点击，防止连点交错。
- 键盘可用：牌堆本身可聚焦，`Enter` 或 `→` 翻到下一张（堆叠状态下只有最上层清晰，否则不用指针的读者看不到其余照片）。`Space` 有意不绑定——它是页面滚动键。
- 容器高度按卡片实际占位计算，取 `高` 参数与内容所需高度中的较大值，所以竖图多、张数多时不会溢出到后文。
- 窄容器（手机、窄栏）自动整体缩放到放得下为止；缩放看的是牌堆所在的可用宽度，不是某个像素断点。

### 悬停翻牌（小号牌堆 + 名字列表）

`{% stackalbumnav <数据路径> %}` 渲染一个小号牌堆 + 名字列表。鼠标悬停或键盘聚焦某个名字，对应封面翻到最上层；移开或失焦后恢复配置顺序。适合关于页的番剧 / 书单 / 影单一类的清单。

数据路径是必填参数：第一段是 `source/_data/` 下的文件名（不含扩展名），其余按点号逐级下钻，最终要指向一个列表。主题不假定任何具体的文件名或键名。

```markdown
{% stackalbumnav about.comic.comic_list %}
{% stackalbumnav anime.list %}
{% stackalbumnav books %}
```

第一个例子对应 `source/_data/about.yml`：

```yaml
comic:
  comic_list:
    - name: 鲤氏侦探事务所
      href: https://www.bilibili.com/bangumi/media/md28351530
      cover: https://img.example.com/cover.webp
```

每个条目的字段都接别名，和主题其它地方一致：名字用 `name` 或 `title`，链接用 `href` / `link` / `url`，封面用 `cover` / `image` / `src`。路径解析不到、指向的不是列表、或列表为空时，标签不输出任何内容。

行为说明：

- 图片统一带 `referrerpolicy="no-referrer"`，可正常加载防盗链图床（如 B 站 `i0.hdslb.com`）；单张图片加载失败时会补该策略并重试一次，只作用于相册图片，不会改写页面上其它图片。
- `cover` 与 `href` 都经过与主题其它链接相同的 URL 校验：被拒的条目整条不渲染，因此封面与名字的序号永远对齐。
- 相册图片带 `no-zoom`，主题的 Fancybox 不会包裹它们，点击只翻牌、不弹灯箱。
- 无 JS 降级：卡片保持普通块级排列，所有照片完整可见。
- 样式与脚本随主题的 `style.css` / `js/main.js` 一起加载，不往页面里注入任何内联 `<style>` / `<script>`。

## 赞赏名单（Reward List）

`{% rewardlist %}` 把赞赏者列成手账便签风的纸条卡片，一行一位，字段用 `|` 分隔，顺序为 `昵称 | 金额 | 日期 | 头像`，只有昵称必填：

```markdown
{% rewardlist %}
晓美焰 | ¥100 | 2026-08-14
鹿目圆 | ¥50 | 2026-08-09 | /images/madoka.jpg
{% endrewardlist %}
```

`{% rewardlistfrom <数据路径> %}` 从 `source/_data/` 下的列表读取同样的字段（`name` / `amount` / `date` / `avatar`），数据路径的写法与 `stackalbumnav` 相同。两个标签后都可以加 `nototal` 去掉名单下方的汇总行。

完整字段、数据文件示例与配色规则见[功能说明 · 赞赏名单](features.md#赞赏名单)。
