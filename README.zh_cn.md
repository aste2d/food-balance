# Food Balance

[![Download on Modrinth](https://img.shields.io/badge/Download_on-Modrinth-00AF5C?style=for-the-badge&logo=modrinth&logoColor=white)](https://modrinth.com/datapack/food-balance) [![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/EDyrpjbCv4) [![Star on GitHub](https://img.shields.io/badge/Star_on-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aste2d/food-balance) [![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/aste2d)

![Food Balance](https://cdn.modrinth.com/data/cached_images/bb4c087364c90e6d9e0474d38d054b3c5e066e71.jpeg)

Food Balance 为原版食物与饮品添加效果。玩家吃下或喝下不同物品，会获得不同的状态效果。

Read in other languages: [English](https://github.com/aste2d/food-balance/blob/main/README.md) · [繁體中文](https://github.com/aste2d/food-balance/blob/main/README.zh_tw.md) · [日本語](https://github.com/aste2d/food-balance/blob/main/README.ja_jp.md)

## 食物效果

正常食用即可触发效果。部分食物会同时带来有益与有害效果。

| 食物或饮品 | 添加的效果 |
| --- | --- |
| 面包 | 生命提升，10 分钟 |
| 甜菜汤 | 生命恢复，10 分钟 |
| 蜘蛛眼 | 夜视，10 分钟；盘丝，3 分钟 |
| 蜂蜜瓶 | 急迫 II，2 分钟 |
| 腐肉 | 力量 III、速度 III，同时施加饥饿、凋零和短暂的生命恢复 |
| 兔肉煲 | 等级逐渐降低的跳跃提升，以及短暂的生命提升 |

生命提升会增加生命值上限，但不会立即填满新增的心。不同效果为携带多种食物提供了用途，例如用蜂蜜辅助挖矿，或用蜘蛛眼在黑暗中看清环境。

<details>
<summary>安装与兼容性</summary>

从 [Modrinth](https://modrinth.com/datapack/food-balance/versions) 下载标注了对应 Minecraft 版本的文件。

数据包版放入存档的 `datapacks` 文件夹，然后重新加载存档或执行 `/reload`。多人游戏只需安装在服务器上，玩家无需在客户端安装。

安装模组版前，请确认所选文件的加载器和依赖。配方与效果数值可能因版本而异。

</details>

<details>
<summary>技术说明</summary>

数据包通过食用物品的进度触发器执行函数，施加食物效果。每次触发后会撤销对应进度，使下一次食用仍可触发。

效果定义位于 [`data/foodbuffs/function/foodstatus`](https://github.com/aste2d/food-balance/tree/main/data/foodbuffs/function/foodstatus)。上表描述本仓库中的定义；与已有状态效果的交互遵循原版规则。

</details>

## License

**All Rights Reserved**

✅ **You are free to:**

- Add this datapack to your modpacks (provided with the **[Modrinth download link](https://modrinth.com/datapack/food-balance)**).
- Share the official [Modrinth page](https://modrinth.com/datapack/food-balance) with others.
- Modify the code strictly for **personal use**.

❌ **Without explicit permission, you CANNOT:**

- Reupload this datapack or its files anywhere else.
- Use the code, assets, or mechanics in other public projects.
