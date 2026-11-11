# 字段

以设置项的 `id` 为准。界面文案来自语言包。下面这些字段都可写。

## 全站

| id | 类型 | 作用 |
| --- | --- | --- |
| `brand_name` | 文本 | 品牌名称 |
| `brand_slogan` | 多行文本 | 课程简介（首页） |
| `hero_image_url` | 图片 | 首页主视觉背景图 |
| `head_html` | HTML | Head HTML |
| `header_menu_html` | HTML | 页头菜单 |
| `footer_menu_html` | HTML | 页脚菜单 |
| `weixin_app_id` / `weixin_app_secret` / `weixin_enabled` / `weixin_debug` | 文本或开关 | 微信分享 |

## 首页

`index` 没有页面字段。子页面是 `channel` 和 `channel.grid`。主视觉用全站的 `hero_image_url` 和 `brand_slogan`。

## 课程模块

`channel` 与 `channel.grid` 都是壳，字段相同。不是导入正文。

| id | 类型 | 作用 |
| --- | --- | --- |
| `description` | 多行文本 | 描述 |

## 课时

导入正文用 `page`。

| id | 类型 | 作用 |
| --- | --- | --- |
| `title` | 文本 | 标题 |
| `description` | 多行文本 | 简短描述 |
| `video_asset_url` | 视频 | 视频资源 |
| `external_video_url` | 文本 | 外部视频链接（备用） |
| `thumb_image_url` | 图片 | 封面图 |
| `content` | 富文本 | 正文 |
| `protected_content` | 富文本 | 会员专享内容 |
