# Food Balance

[![Download on Modrinth](https://img.shields.io/badge/Download_on-Modrinth-00AF5C?style=for-the-badge&logo=modrinth&logoColor=white)](https://modrinth.com/datapack/food-balance) [![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/EDyrpjbCv4) [![Star on GitHub](https://img.shields.io/badge/Star_on-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aste2d/food-balance) [![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/aste2d)

![Food Balance food effects](https://cdn.modrinth.com/data/cached_images/bb4c087364c90e6d9e0474d38d054b3c5e066e71.jpeg)

Food Balance adds effects to vanilla foods and drinks. Food choice determines which effects a player receives after eating or drinking.

Read in other languages: [简体中文](https://github.com/aste2d/food-balance/blob/main/README.zh_cn.md) · [繁體中文](https://github.com/aste2d/food-balance/blob/main/README.zh_tw.md) · [日本語](https://github.com/aste2d/food-balance/blob/main/README.ja_jp.md)

## Food effects

Eat or drink the item normally to receive its effects. Some foods provide benefits alongside harmful effects.

| Food or drink | Added effects |
| --- | --- |
| Bread | Health Boost for 10 minutes |
| Beetroot Soup | Regeneration for 10 minutes |
| Spider Eye | Night Vision for 10 minutes and Weaving for 3 minutes |
| Honey Bottle | Haste II for 2 minutes |
| Rotten Flesh | Strength III and Speed III, together with Hunger, Wither and a brief Regeneration effect |
| Rabbit Stew | Jump Boost that steps down through lower levels, plus temporary Health Boost |

Health Boost increases maximum health; it does not immediately fill the added hearts. Food effects give players reasons to carry different foods for different tasks, such as honey for mining or spider eyes for visibility in dark areas.

<details>
<summary>Installation and compatibility</summary>

Download the file tagged for your Minecraft version from [Modrinth](https://modrinth.com/datapack/food-balance/versions).

For the datapack edition, place the downloaded pack in the world's `datapacks` folder, then reload the world or run `/reload`. In multiplayer, install it on the server. Players do not need a client-side installation.

Check the selected release's loader and dependencies before installing a mod package. Recipes and effect values may differ between releases.

</details>

<details>
<summary>Technical details</summary>

The datapack uses item-consumption advancements to run functions that apply food effects. Each trigger is revoked after use so it can activate again on the next consumption.

Effect definitions are stored in [`data/foodbuffs/function/foodstatus`](https://github.com/aste2d/food-balance/tree/main/data/foodbuffs/function/foodstatus). The table above describes the definitions in this repository. Effects interact with existing status effects under vanilla rules.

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
