# Growth Autopsy

**转化下降，原因是流程还是人群变化？**

[English](README.md) · [案例](EXAMPLES.md) · [评测](tests/USAGE.md)

<a href="https://sebguo.github.io/agent-skills/?utm_source=dir_ghgrowthzhicon#demo-growth-autopsy-pro"><img width="64" height="64" src="https://sebguo.github.io/agent-skills/media/icons/growth-autopsy-pro.png" alt="Growth Autopsy Pro" title="Growth Autopsy Pro"></a>

**[观看 Growth Autopsy Pro 的 30 秒演示 ↗](https://sebguo.github.io/agent-skills/?utm_source=dir_ghgrowthzhvideo#demo-growth-autopsy-pro)**

> [!TIP]
> **[免费试算](https://sebguo.github.io/agent-skills/?utm_source=dir_ghgrowthzhcalc#conversion-drop)**  
> 拖动滑块，看看仅改变客群占比会怎样影响整体转化率。  
> **[购买 Growth Autopsy Pro · $19.99](https://www.agensi.io/r/SEBASTIANXYGUO?to=/skills/growth-autopsy-pro&utm_source=gh_growth_zh_growth1)**  
> 用本地 CSV 生成可排序的分析报告。

> 两组转化率保持 20% 和 5%，第一组流量占比从八成降至四成，为什么下降？

Overall conversion moves from 17% to 11%, a six-point mix effect with zero within effect.

## 选择一个任务

| 技能 | 示例问题 |
|---|---|
| [growth-autopsy](skills/growth-autopsy/SKILL.md) | 两组转化率保持 20% 和 5%，第一组流量占比从八成降至四成，为什么下降？ |
| [budget-surgeon](skills/budget-surgeon/SKILL.md) | 预算 100，必花 60，两个可选块各花 20，净增益为 8 和负 3，如何分？ |
| [retention-lab](skills/retention-lab/SKILL.md) | 100 人中 80 人已满 30 天，其中 24 人在第 30 天回来，留存多少？ |
| [offer-or-noise](skills/offer-or-noise/SKILL.md) | 随机两组各百人，成交 15 对 10，毛利 8 英镑，实验组成交均奖励 4 英镑，划算吗？ |
| [launch-commander](skills/launch-commander/SKILL.md) | 两个独立任务各三小时，同一人只剩四小时，能否按时上线？ |
| [vendor-negotiator](skills/vendor-negotiator/SKILL.md) | 甲报价 900 英镑另加 150 运费，乙包运 1000，条件相同怎么选？ |

## 单独安装

```sh
npx skills add SebGuo/growth-autopsy --skill growth-autopsy
```

按上表替换技能名。也可将目标目录复制到项目的 `.agents/skills/`，在新会话中用脱敏数据测试。运行 `python3 tests/check.py` 检查文件，实际回答需单独评测。

[Sebastian Guo](https://sebguo.github.io/profile/) · [All collections](https://github.com/SebGuo/fintech-agent-skills) · [Test prompts](tests/routes.json)

我销售这些工具，通过推广链接完成符合条件的购买时，我可能获得佣金。

## 免费版许可

[Growth Autopsy 免费版说明文件](skills/growth-autopsy/SKILL.md) 采用 [Mozilla Public License 2.0](skills/growth-autopsy/LICENSE)。本次授权仅涵盖该文件，不包括 Growth Autopsy Pro、其他技能或未附许可声明的历史版本。
