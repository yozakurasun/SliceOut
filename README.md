# SliceOut！

飛んでくるフルーツをブレードで切る、短期制作のゲームです。

| 項目 | 内容 |
| --- | --- |
| 制作環境 | Unity / C# |
| 制作期間 | 4日 |
| 実装テーマ | オブジェクトプール・切断判定・演出 |
| 担当 | 個人制作（すべて本人） |

- プレイ動画：https://youtu.be/NR7aA3EecYc
- ブラウザでプレイ：https://yozakurasun.github.io/

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `Manager/FruitShotManager.cs` | フルーツの発射 |
| `Object/Fruit.cs` | フルーツの挙動と、初速度の計算・切断判定 |
| `Manager/BladeManager.cs` | ブレードの操作 |
| `Manager/GameController.cs` | ゲーム進行 |
| `Manager/ObjectPool.cs` | オブジェクトプール |
| `Manager/SoundManager.cs` | サウンド再生 |

## 実装したこと

- フルーツの発射に斜方投射の式を使い、狙った位置へ届く初速度を計算して飛ばしました。
- フルーツの生成にオブジェクトプールを使いました。
- ブレードとフルーツの当たり判定で切断を判定し、切れた見た目への切り替え・果汁のパーティクル・効果音で演出しました。

## 作者

保坂 雅樹（yozakurasun）
- GitHub：https://github.com/yozakurasun
- ポートフォリオ：https://2450dg0013.weebly.com/

