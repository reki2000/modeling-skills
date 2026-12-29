# modeling-skills

デモやゲーム作成向けの 3D モデリング・シーン構築エージェントスキル集です。

## Skills

| Skill | Description |
| :--- | :--- |
| [`realistic-3d-landscapes`](skills/realistic-3d-landscapes/SKILL.md) | ローカル AI モデルとプロシージャルツール（Blender, Infinigen, Blosm, BlenderGIS, Depth Anything 3, TRELLIS.2, three.js 等）を用いてリアルな 3D 風景を構築するためのガイドライン |
| [`photorealistic-characters`](skills/photorealistic-characters/SKILL.md) | フォトリアルな人・動物。目的志向の経路選択とアンチパターン集（不気味の谷、目・皮膚・髪／毛皮、歩容、肖像権・ライセンス）、素材サイト／ツールリポジトリの評価カタログ付き |
| [`stylized-low-poly-characters`](skills/stylized-low-poly-characters/SKILL.md) | 軽量でスタイリッシュなローポリの人・動物。目的志向の経路選択とアンチパターン集（変形・動作・色・輸出・ライセンス）、素材サイト／ツールリポジトリの評価カタログ付き |

## Structure

```text
modeling-skills/
├── README.md
└── skills/
    └── <skill-name>/
        ├── SKILL.md
        ├── references/   # 任意: 詳細リファレンス・ツールカタログ等
        ├── scripts/      # 任意: 補助スクリプト
        └── examples/     # 任意: サンプル
```
