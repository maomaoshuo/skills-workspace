---
name: weather
description: 查询全球城市当前天气（温度、天气现象、风速、风向、昼夜、更新时间）。当用户提到天气、温度、气象、今天天气怎么样、某城市 weather 时使用。
---

# Weather Skill

## Quick Reference

| Endpoint | Description | Required | Optional | Authentication |
|---|---|---|---|---|
| `https://geocoding-api.open-meteo.com/v1/search` (GET) | 城市名转经纬度 | `name` | `count`(建议10), `language`(建议zh), `format`(json) | No |
| `https://api.open-meteo.com/v1/forecast` (GET) | 查询当前天气 | `latitude`, `longitude`, `current_weather=true` | `timezone=auto` | No |

## Parameters

- **city**: 城市名（默认 `北京`）
- 输入清洗：移除“天气/怎么样/如何/温度多少”等修饰词

## Weather Mapping

- `weathercode` -> 中文天气描述（晴朗、多云、小雨等）
- `winddirection`(度) -> 中文风向（北、东北、东、东南、南、西南、西、西北）

## Output Contract

返回结构化 JSON：

- `city`
- `temperature_c`
- `weather_text`
- `wind_speed_kmh`
- `wind_direction_text`
- `wind_direction_deg`
- `is_day`
- `updated_at`

可读摘要：

`{city}：{temperature_c}°C，{weather_text}，{wind_speed_kmh} km/h {wind_direction_text}风`

## Agent Behavior

1. 无城市参数时查询北京。
2. 先调用 geocoding，再调用 forecast。
3. 多候选时优先：名称匹配度、人口、行政级别、中文查询优先中国结果。
4. 查不到城市时，提示使用更具体名称（如 `London, UK` / `昆明市` / 拼音）。
5. 网络失败时，提示稍后重试。

## Examples

- `北京天气`
- `上海温度多少`
- `Tokyo weather`
- `London, UK`