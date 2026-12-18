# 地形・環境・演出と制作手順の参照先（2026-12-19）

[参照一覧へ戻る](reference-links.md)

指定されたX投稿23件を公開読み取りAPIで投稿IDと本文まで照合した。下表は原典のREADMEを確認したもの。画像、動画、返信を含む全内容の検証や、VRChatでの動作確認は含まない。

## 導入した制作ツール

[Blender Agent Skills の固定版](https://github.com/EL4CTEO/blender-skills/tree/164b01d081a3a45920402b527c0dddb4b02a3b14)（MIT）から次の3件をCodexに導入。Unityプロジェクトへの依存追加なし。

| Skill | 用途 | 確認結果 |
|---|---|---|
| blender-core | バックグラウンド実行 | Steam版Blender 5.3.1で実行 |
| blender-environment-kits | 地形・植生・継ぎ目 | 80m四方、65×65頂点のテスト地形を別ファイルに保存。散布と継ぎ目の検査は未実施 |
| blender-game-optimization | LOD作成と計測 | 8,192 → 7,956 → 5,228三角形。保存後にLOD2を再読込して計測 |

これは制作経路の確認。NearCliffの造形、LODの見た目、フレーム時間は未判定。

## 設計・比較用の原典

| 参照先 | N.Worldsで比較する点 | 配布元の表記・注意 |
|---|---|---|
| [TreeGen Studio](https://github.com/SamG-Coder/ProcThreeTree) | 市街地と森林での樹冠、植生の密度と遠景代理 | コードMIT。内蔵モデルはApache 2.0、データや依存物は別表記 |
| [Material Maker](https://github.com/RodZill4/material-maker) | 岩肌の粗さと法線の作成 | MIT。素材ごとに条件を確認 |
| [AllWeatherJS](https://github.com/maxliebscher/AllWeatherJS) | N.EnvironmentSimulatorの雲と降水の遷移 | MIT。Three.js向け |
| [animaJS](https://github.com/maxliebscher/animaJS) | 森林の生物の歩様 | MIT。派生モデル、差し替え素材のクレジットを確認 |
| [TsubuNova](https://github.com/HarukiExplorer/tsubunova) | 雷や能力演出のUnity出力と透過連番の比較 | MIT。依存物・音源は別途確認。Udon互換性は未確認 |
| [Eteru](https://github.com/SunneV/Eteru-ThreeJS-VFX) | 発光と粒子の寿命の比較 | Apache 2.0。NOTICEと第三者表記を確認 |
| [Flexoki](https://github.com/kepano/flexoki) | IntegratedMenuの文字と背景の階調 | MIT。配色の出典を保持 |
| [motion-skills](https://github.com/iart-ai/motion-skills) | UI動作の設計例 | MIT。既存のモーション用Skillと重なるため参照のみ |

## 制作時の確認

- 依頼の目的、制約、観察できる合格条件を先に決める。旧モデル名で役割を固定せず、独立した大きな作業だけを分担する。
- 地形は小区画から試す。正面・斜め・背面・真上・屋上や通路の目線で変更前後を比較する。隙間、黒い裏面、同型の密集が見えた場合は複製前に形状を修正する。
- [Codex公式ガイド](https://developers.openai.com/codex/learn/best-practices/)も参照。投稿中の実行時間、料金、性能の宣伝値は判断基準に含めない。

<details>
<summary>紹介元23件と選定理由</summary>

1. [@kobaHUB](https://x.com/kobaHUB/status/2133905009762775273) — Blender関連の一覧から地形・軽量化と共通基盤を導入。
2. [@0xMovez](https://x.com/0xMovez/status/2133949526553567667) — 3D制作記事。視点と比較条件を固定する考え方を参考にした。
3. [@samsom32450](https://x.com/samsom32450/status/2133893417264726525) — 写実環境用Skill。本文に配布URLがなく作者とライセンスの照合は保留。
4. [@shikamarutsai](https://x.com/shikamarutsai/status/2133664651154202780) — プロンプト集。旧モデル固定や一律の多人数編成は採用しない。
5. [@Miduowa](https://x.com/Miduowa/status/2133550160064241753) — 引用記事から達成条件と検証を優先する考え方を採用。
6. [@BeyondTheBoxCN](https://x.com/BeyondTheBoxCN/status/2133834651311759406) — animaJS。動物の種類と歩様の比較用。
7. [@codexneo4](https://x.com/codexneo4/status/2133821061733224467) — 広告自動化。ワールド制作の対象外。
8. [@Y0urDumble](https://x.com/Y0urDumble/status/2133732830744080475) — Material Makerを選定。別のBlender接続は重複するため見送り。
9. [@0xnicc0](https://x.com/0xnicc0/status/2133588088622317890) — ゲーム基盤の一覧。別エンジンや物理系の追加は見送り。
10. [@0xCarnagee](https://x.com/0xCarnagee/status/2133711614025302268) — 画像内のプロンプトと引用記事は運用ルールに取り込まない。
11. [@\_SunneV\_](https://x.com/_SunneV_/status/2133673713253982629) — Eteru。粒子の時間変化と色の参考。
12. [@Ethanm876](https://x.com/Ethanm876/status/2133673100277670322) — モーション一覧。省略されたリンクは補完せず保留。
13. [@maxliebscher](https://x.com/maxliebscher/status/2133448311084323049) — AllWeatherJS。天候表現の比較用。
14. [@BeyondTheBoxCN](https://x.com/BeyondTheBoxCN/status/2133759161036914880) — TsubuNova。Unity出力と連番画像を比較。
15. [@BeyondTheBoxCN](https://x.com/BeyondTheBoxCN/status/2132996631536468214) — TreeGen Studio。樹冠と質感の比較。
16. [@rehan\_shei](https://x.com/rehan_shei/status/2132964165874782597) — 河川表現。本文に配布URLなし。返信の原典未確認。
17. [@Stefan\_3D\_AI](https://x.com/Stefan_3D_AI/status/2132073866931712415) — 写真から植生を作る例。外部有料サービスのため未導入。
18. [@0xclayo](https://x.com/0xclayo/status/2132240846791774615) — UI一覧からFlexokiとmotion-skillsを選定。
19. [@norio](https://x.com/norio/status/2132064425373016086) — 街路の光と情景を指定する例。生成時間は未検証。
20. [@BeyondTheBoxCN](https://x.com/BeyondTheBoxCN/status/2132339803752440099) — TreeGen Studio。植生と遠景。上記と同一リポジトリ。
21. [@pradeepXkapoor](https://x.com/pradeepXkapoor/status/2132203912140562936) — Gaussian Splatting。返信の手順と配布条件は未確認。
22. [@yu1dot](https://x.com/yu1dot/status/2132309618462253399) — UIの動きの例。映像の詳細は未評価。
23. [@max7dev](https://x.com/max7dev/status/2132184145828732989) — 反射表現。返信のプロンプトは未確認。

</details>
