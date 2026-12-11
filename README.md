# notion-diet-tracker

用 Notion + Claude 记录饮食和消耗的一套方法，打包成 Claude 的 skill。

- **吃了什么**：吃完饭把照片或一句话发给 Claude，它查营养、算热量，写进 Notion 的「饮食记录」。
- **消耗了多少**：iPhone 快捷指令从「健康」App 读活动能量和静息能量，写进 Notion 的「每日汇总」。
- **看数据**：Claude 做一个图表页面（每日 / 周 / 月），每周一自动发周报。

全程用 Notion 免费版就够了。

## 需要准备

| 东西 | 用来做什么 |
| --- | --- |
| Notion（免费版即可） | 存所有记录 |
| Claude（付费版） | 记录、算营养、做图表、写周报；要在设置 → 连接器里连上 Notion |
| iPhone + 智能手表 | 记录消耗，数据汇总在「健康」App |
| iPhone「快捷指令」App | 把消耗写进 Notion |

## 安装这个 skill

1. 在本页点 **Code → Download ZIP**，下载后解压。
2. 把里面的 `notion-diet-tracker` 文件夹（里面有 `SKILL.md`）单独压缩成一个 zip。
3. 在 Claude 的设置里找到技能（Skills），上传这个 zip。

装好后，在 Claude 里说「帮我用 Notion 搭一个饮食记录」就会按这个 skill 来做。

## 建议的开始顺序

1. 在 Claude 设置 → 连接器里连上 Notion
2. 让 Claude 建好「饮食记录」和「每日汇总」两个数据库
3. 告诉 Claude 你的目标（减脂、增肌、蛋白质多少克）和饮食忌口，让它记住
4. 先用一周：每顿饭发给 Claude 记录
5. 有手表的话，再搭快捷指令（先做手动选日期的版本，跑通了再加定时）
6. 让 Claude 做图表页面，固定到侧边栏
7. 数据累积两周后，再建每周一的周报定时任务

食材库存、采购、出库这些是加分项，常自己做饭、想算清楚成本和精确营养时再加。

## 注意

- Notion 的集成 token 相当于密码，只放在自己的快捷指令里，不要发给别人或传到 GitHub。
- 详细做法和常见问题都在 [`notion-diet-tracker/SKILL.md`](notion-diet-tracker/SKILL.md) 里。
