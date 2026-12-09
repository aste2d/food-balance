# Food Balance

[![Download on Modrinth](https://img.shields.io/badge/Download_on-Modrinth-00AF5C?style=for-the-badge&logo=modrinth&logoColor=white)](https://modrinth.com/datapack/food-balance) [![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/EDyrpjbCv4) [![Star on GitHub](https://img.shields.io/badge/Star_on-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aste2d/food-balance) [![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/aste2d)

![Food Balance](https://cdn.modrinth.com/data/cached_images/bb4c087364c90e6d9e0474d38d054b3c5e066e71.jpeg)

Food Balance 為原版食物與飲品加入效果。玩家吃下或喝下不同物品，會獲得不同的狀態效果。

Read in other languages: [English](https://github.com/aste2d/food-balance/blob/main/README.md) · [简体中文](https://github.com/aste2d/food-balance/blob/main/README.zh_cn.md) · [日本語](https://github.com/aste2d/food-balance/blob/main/README.ja_jp.md)

## 食物效果

正常食用即可觸發效果。部分食物會同時帶來有益與有害效果。

| 食物或飲品 | 加入的效果 |
| --- | --- |
| 麵包 | 生命值提升，10 分鐘 |
| 甜菜湯 | 回復，10 分鐘 |
| 蜘蛛眼 | 夜視，10 分鐘；結網，3 分鐘 |
| 蜂蜜瓶 | 挖掘加速 II，2 分鐘 |
| 腐肉 | 力量 III、加速 III，同時施加飢餓、凋零和短暫的回復 |
| 兔肉湯 | 等級逐漸降低的跳躍提升，以及短暫的生命值提升 |

生命值提升會增加生命值上限，但不會立即填滿新增的心。不同效果為攜帶多種食物提供了用途，例如用蜂蜜輔助採礦，或用蜘蛛眼在黑暗中看清環境。

<details>
<summary>安裝與相容性</summary>

從 [Modrinth](https://modrinth.com/datapack/food-balance/versions) 下載標註了對應 Minecraft 版本的檔案。

資料包版放入存檔的 `datapacks` 資料夾，然後重新載入存檔或執行 `/reload`。多人遊戲只需安裝於伺服器，玩家無須在用戶端安裝。

安裝模組版前，請確認所選檔案的載入器和相依套件。配方與效果數值可能因版本而異。

</details>

<details>
<summary>技術說明</summary>

資料包透過食用物品的進度觸發器執行函式，施加食物效果。每次觸發後會撤銷對應進度，使下一次食用仍可觸發。

效果定義位於 [`data/foodbuffs/function/foodstatus`](https://github.com/aste2d/food-balance/tree/main/data/foodbuffs/function/foodstatus)。上表描述本儲存庫中的定義；與現有狀態效果的互動遵循原版規則。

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
