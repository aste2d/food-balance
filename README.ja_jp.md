# Food Balance

[![Download on Modrinth](https://img.shields.io/badge/Download_on-Modrinth-00AF5C?style=for-the-badge&logo=modrinth&logoColor=white)](https://modrinth.com/datapack/food-balance) [![Join Discord](https://img.shields.io/badge/Join-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/EDyrpjbCv4) [![Star on GitHub](https://img.shields.io/badge/Star_on-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aste2d/food-balance) [![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/aste2d)

![Food Balance](https://cdn.modrinth.com/data/cached_images/bb4c087364c90e6d9e0474d38d054b3c5e066e71.jpeg)

Food Balance は、バニラの食べ物や飲み物に効果を追加します。食べたり飲んだりしたアイテムに応じて、異なるステータス効果を受けます。

Read in other languages: [English](https://github.com/aste2d/food-balance/blob/main/README.md) · [简体中文](https://github.com/aste2d/food-balance/blob/main/README.zh_cn.md) · [繁體中文](https://github.com/aste2d/food-balance/blob/main/README.zh_tw.md)

## 食べ物の効果

通常どおり食べると効果が発動します。一部の食べ物は、有益な効果と有害な効果の両方を与えます。

| 食べ物・飲み物 | 追加される効果 |
| --- | --- |
| パン | 体力増強、10 分間 |
| ビートルートスープ | 再生能力、10 分間 |
| クモの目 | 暗視、10 分間；巣張り、3 分間 |
| ハチミツ入りの瓶 | 採掘速度上昇 II、2 分間 |
| 腐った肉 | 攻撃力上昇 III、移動速度上昇 III に加え、空腹、衰弱、短時間の再生能力 |
| ウサギシチュー | 段階的にレベルが下がる跳躍力上昇と、一時的な体力増強 |

体力増強は最大体力を増やしますが、追加されたハートを即座に満たすものではありません。採掘にはハチミツ、暗い場所での視界確保にはクモの目など、目的に応じて食べ物を選べます。

<details>
<summary>導入と互換性</summary>

[Modrinth](https://modrinth.com/datapack/food-balance/versions) から、使用する Minecraft バージョンに対応したファイルをダウンロードしてください。

データパック版はワールドの `datapacks` フォルダーに入れ、ワールドを開き直すか `/reload` を実行します。マルチプレイではサーバーにのみ導入します。クライアント側の導入は不要です。

MOD 版を導入する場合は、選んだファイルのローダーと依存関係を確認してください。レシピや効果の値はリリースによって異なる場合があります。

</details>

<details>
<summary>技術情報</summary>

データパックはアイテム消費の進捗トリガーから関数を実行し、効果を付与します。発動後は対応する進捗を取り消し、次の消費でも発動できるようにします。

効果の定義は [`data/foodbuffs/function/foodstatus`](https://github.com/aste2d/food-balance/tree/main/data/foodbuffs/function/foodstatus) にあります。上の表はこのリポジトリの定義を説明しています。既存のステータス効果との相互作用はバニラの規則に従います。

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
