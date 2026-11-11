# 结构

范围是 cms。快速开始放入网址或文件时，只建这个模板的站点，确认栏目后再写成站点页面，不建知识库。

`seeds/` 里有一套示例站。选「先用示例体验」时用这套种子，种子自己已有栏目，会跳过编排。

## 三层

1. 首页 `templates/index.liquid`。子页面是课程模块 `channel`，以及网格模块 `channel.grid`。
2. 两种模块都是壳。`channel` 和 `channel.grid` 下面都是课时 `page`。
3. 课时才是正文。`templates/page.liquid` 有可写的 `title`、`content`，以及视频字段 `video_asset_url`、`external_video_url`。另有会员专享 `protected_content`。课时没有子页面模板。

导入正文用 `page`。不要把 `channel` 或 `channel.grid` 写成导入正文。

## 提问

没有 `templates/search.liquid`。`feedback*` 没有字段 schema，不是内容模板。提问入口仍是 `-/search`。
