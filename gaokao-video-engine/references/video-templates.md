# Video Templates

Use this file to choose the best template for a Gaokao admission-planning article.

## City Recommendation

Template type:

```text
city-recommendation
```

Use for:

- 文科生适合报哪些城市
- 理科生适合去哪类城市
- 广东考生去外省读大学值不值
- 一线城市、新一线城市、省会城市对比
- 普通家庭选城市建议

Repeated unit:

- City.

Typical sections:

- 一线城市
- 新一线和其他城市
- 省会城市
- 总结

Core item fields:

- `name`
- `subtitle`
- `score`
- `tags`
- `bullets`
- `risk`
- `fitFor`
- `keyPoint`

Renderable status: implemented.

## University Review

Template type:

```text
university-review
```

Use for:

- 宝藏普通本科院校
- 非 985/211 但就业不错的大学
- 广东考生值得关注的外省大学
- 某地区普通本科推荐
- 某分数段能报哪些学校

Repeated unit:

- University or college.

Typical sections:

- 地区
- 分数段
- 学校类型
- 批次 or recommendation tier

Core item fields:

- `name`
- `city`
- `tags`
- `aceMajors`
- `employment`
- `fitFor`
- `scoreBand`
- `keyPoint`

Renderable status: implemented.

## Professional Ranking

Template type:

```text
professional-ranking
```

Use for:

- 文科生最值钱专业
- 理科生专业分档
- 美术生就业分档
- 普通家庭不建议报的专业
- 哪些专业正在变香

Repeated unit:

- Major.

Typical sections:

- S+
- S
- A
- B
- C
- D

Renderable status: schema reserved; visual template may need implementation.

## Admission Knowledge

Template type:

```text
admission-knowledge
```

Use for:

- 城市、学校、专业哪个最重要
- 冲稳保怎么排
- 什么专业不要只看名字
- 普通家庭志愿填报避坑
- 广东考生填报策略

Repeated unit:

- Strategy point or decision step.

Typical sections:

- 选城市
- 选学校
- 选专业
- 看就业
- 避坑

Renderable status: schema reserved; visual template may need implementation.

## Selection Rule

Pick the template by the repeated visual object:

- Cities -> `city-recommendation`
- Schools or score-band school lists -> `university-review`
- Majors ranked into tiers -> `professional-ranking`
- Abstract strategy steps -> `admission-knowledge`
