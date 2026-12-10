# Weather Report / Weather Report
![Weather Report](../images/18-weather-report.png)
## Skills
| Slot | Skill | Tag | What it does |
|---|---|---|---|
| Attack (LMB / right trigger) | Weather Rush | `Skill.WET.WeatherRush` | A rapid punch rush at close range. |
| Skill (Q / left trigger) | Heavy Rain | `Skill.WET.HeavyRain` | Fires a shot that passes through enemies. Each hit slows them more. |
| Ultimate (E / left grip) | Poison Dart Frog | `Skill.WET.PoisonDartFrog` | Hold to aim at the ground, release. Frogs rain and leave poison patches. The field and its poison damage both end 15 seconds after activation. |

Current values: search the tag in [`balance.json`](../../balance.json).
## Support skill
Cloud Barrier (G / chest + grip): A cloud absorbs the next damage taken by the nearest teammate in front of you (team modes) or by you. 20 damage shield, 15 s, 30 s wait.
## Original values (before our changes)
| Skill | Damage | Area | Per tick | Duration (s) | Effect (s) | Wait (s) | Energy | Range (m) | Radius (m) | Hits |
|---|---|---|---|---|---|---|---|---|---|---|
| Weather Rush | 28 | 0 | 0 | 1 | 1 | 0.5 | 130 | 7 | 0.8 | — |
| Heavy Rain | 7.5 | 0 | 0 | 5 | 5 | 0.8 | 560 | 40 | 0.8 | — |
| Poison Dart Frog | 0 | 0 | 2.7 | 21.5 | 15 | 1 | 0 | 35 | 15 | — |
