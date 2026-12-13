わたしの街 ― 自分のURLで公開して、iPhoneで全画面で遊ぶための一式

■ 中身
  index.html            ゲーム本体（Claudeで公開しているものと同じ）
  manifest.webmanifest  ホーム画面に追加したときの設定（全画面・縦向き）
  icon-180/192/512.png  ホーム画面のアイコン

■ GitHub Pages で公開する例
  1. GitHub で新しいリポジトリを作る（例：my-town、Public）
  2. このフォルダの中身をそのままアップロード（Add file → Upload files）
  3. Settings → Pages → Branch を main / (root) にして Save
  4. 数分後に https://<ユーザー名>.github.io/my-town/ で開けます
  ※ HTTPS の場所ならどこでも動きます（S3 + CloudFront、Netlify なども可）

■ iPhone で全画面にする
  1. 上のURLを Safari で開く
  2. 共有ボタン → 「ホーム画面に追加」
  3. ホーム画面のアイコンから開くと、Safari のバーなしの全画面で起動します
  4. スマホを縦向きのまま遊べます

■ 注意
  ・セーブデータは開いた場所ごとに別々です。Claudeの画面で作った街は引き継がれません
  ・通信が必要です（3D エンジンを cdn.jsdelivr.net から読み込みます）


■ 3Dモデル版（v11）
  models/ フォルダに3Dモデル・写真素材が入っています。index.html と同じ場所に置いてください。

■ クレジット
アバター: Ready Player Me サンプルモデル（three.js examples / MIT）
動き: three.js examples Xbot（Mixamo）の idle/walk/run を変換
木・草・シダ・岩・地面と建物の写真テクスチャ: Poly Haven（CC0）
  tree_small_02, island_tree_02, jacaranda_tree, shrub_02, fern_02, rock_moss_set_01, boulder_01,
  brown_mud_dry, coast_sand_01, stone_tiles_02, rock_face_03, white_plaster_02, red_brick, roof_09, roof_slates_03, concrete_floor_02, wood_planks, stone_wall
芝生・海の波のテクスチャ: three.js examples（grasslight-big, waternormals / MIT）
Khronos glTF Sample Assets:
  GlamVelvetSofa, ChairDamaskPurplegold … © Wayfair, LLC, CC BY 4.0
  SheenChair … © Wayfair, LLC, CC0
  SheenWoodLeatherSofa, DiffuseTransmissionPlant, CarConcept, CommercialRefrigerator … © Darmstadt Graphics Group GmbH, CC BY 4.0
  Lantern … © Microsoft, CC0
  Fox … © tomkranis / AsoboStudio / smurrayatwork, CC BY 4.0

Poly Haven（CC0）: 家具・街灯・海岸の岩（sofa_03, GothicBed_01, WoodenTable_01, painted_wooden_chair_02, wooden_bookshelf_worn, potted_plant_02, outdoor_table_chair_set_01, painted_wooden_bench, street_lamp_01, planter_box_01, Television_01, ArmChair_01, coffee_table_round_01, wooden_crate_01, Barrel_01, wooden_picnic_table, coast_land_rocks_04, sand_rocks_small_01, coast_rocks_05）と地面の凹凸素材
Poly Haven（CC0）: 建物の設備（exterior_aircon_unit, utility_box_01, industrial_wall_lamp, rollershutter_door, security_light）

- 植物（Poly Haven, CC0）: pine_sapling_small, shrub_01, flower_gazania, flower_ursinia, flower_empodium, periwinkle_plant, dandelion_01, grass_medium_01/02, quiver_tree_02
