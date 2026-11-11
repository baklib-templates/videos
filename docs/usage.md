# 怎么用

1. 用这个模板建 cms 站点。课时写在站点页面上，不要再建知识库。
2. 还没有自己的内容时，可以用 `seeds/` 里的示例站看结构。示例会跳过编排。
3. 自己搭栏目时：首页用 `index`，下面建 `channel`（侧边栏模块）或 `channel.grid`（网格）。模块里建课时 `page`。
4. 从网址或文件导入时，正文写成 `page`，挂到确认后的模块下。不要把 `channel` 或 `channel.grid` 写成导入正文。
5. 视频放 `video_asset_url`，外链备用写 `external_video_url`。正文写 `content`，会员可见的部分写 `protected_content`。
6. 没有 `templates/search.liquid`。提问入口仍是 `-/search`。

编排方案见 [activation.yml](activation.yml)：课程沿原目录往下排、每个顶层目录一个课程模块，或课时都收到首页下。
