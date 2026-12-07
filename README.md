# 白读 · 数据

「白读」（The Quiet Brief）每日简报的结构化数据，每天早上更新。

- `briefings-data/<日期>.json`：AI 与科技两栏简报（headline / summary / 值得注意 / 出处）
- `time-data/<日期>.json`：时代周刊 TIME 编译精选
- `press-data/<日期>.json`：七家国际名媒（BBC、CNN、路透社、美联社、纽约时报、卫报、半岛电视台）编译头条
- `normalized/<日期>.json`：当日全部条目归一成统一形状（字段见 `schema.json`），给其他 AI 读优先用这份
- `index.json`：全部日期与各栏条数索引
- `archive.jsonl`：简报全量存档，每天一行
- `feed.xml`：最近 3 期全部条目的 RSS

站点：https://readaily.pages.dev/
