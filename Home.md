# Kotonoha.js スクリプト仕様書 (実装版 v1.4)

## 概要

Kotonoha.jsは、Webブラウザで動作するノベルゲームを制作するための、宣言的なスクリプト言語です。
この仕様書は、実際に実装済みの機能に基づいて記述されています。

## ファイル構成

| 拡張子 | ファイル種別 | 役割 |
|--------|-------------|------|
| `.nvl` | シナリオファイル | 物語のテキスト、演出コマンド、ロジックを記述 |
| `assets.toml` | アセット定義ファイル | キャラクター、画像、音声などの素材情報を管理 |

## アセット定義ファイル (assets.toml)

### 基本構造
```toml
# キャラクター定義
[characters.character_id]
name = "表示名"

[characters.character_id.faces]
default = "char/character_id/default.png"
emotion_name = "char/character_id/emotion_name.png"

# 背景定義
[backgrounds]
bg_id = "img/background_file.png"

# CG・一枚絵定義
[images]
cg_id = "img/cg/cg_file.png"

# BGM定義
[music]
music_id = "audio/bgm/music_file.mp3"

# 効果音定義
[sounds]
sound_id = "audio/sfx/sound_file.ogg"
```

### 実装例
```toml
# キャラクター定義（28感情対応）
[characters.luu]
name = "ルー"

[characters.luu.faces]
default = "char/luu/neutral.png"
joy = "char/luu/joy.png"
sadness = "char/luu/sadness.png"
anger = "char/luu/anger.png"
surprise = "char/luu/surprise.png"
# ... 28種類の感情表現

[characters.sapi]
name = "サピ"

[characters.sapi.faces]
default = "char/sapi/neutral_01.png"
joy = "char/sapi/joy_01.png"
# ... 28種類の感情表現

# 背景定義
[backgrounds]
school_outside = "img/bg-school-outside.png"
school_corridor = "img/bg-school-corridor.png"
school_classroom = "img/bg-school-classroom.png"

# CG・一枚絵定義
[images]
electric_shock = "img/cg/professor-got-electlic-shock.png"
event_cg_01 = "img/cg/event01.webp"
rain_effect = "img/fx/rain.webp"

# BGM定義
[music]
daily_theme = "audio/bgm/daily_theme.mp3"
daily_theme02 = "audio/bgm/daily_theme02.mp3"

# 効果音定義
[sounds]
door_open = "audio/sfx/door_open.ogg"
shock = "audio/sfx/shock.ogg"
```

## シナリオファイル (.nvl) 構文

### 基本要素

#### コメント
```
# これはコメントです
```

#### 地の文
```
特別な記号のない行は地の文（ナレーション）として表示されます。
```

#### セリフ
```
# 基本セリフ
キャラクターID「セリフ内容」

# 表情指定セリフ
キャラクターID:表情ID「セリフ内容」

# 実例
luu「こんにちは！」
sapi:joy「嬉しい！」
```

#### ラベル
```
*ラベル名
```

### コマンド (@で始まる)

#### 背景設定
```
# 基本
@bg "背景ID"

# トランジション切り替え
@bg "背景ID" transition: トランジションタイプ

# 詳細設定
@bg "背景ID" transition: トランジションタイプ transitionTime: 時間

# キャラクターも巻き込む
@bg "背景ID" transition: トランジションタイプ transitionTime: 時間 includeCharacters: true

# 利用可能なトランジション
- instant: 即時切り替え
- fade: フェード
- crossfade: クロスフェード
- slide_left: 左からスライドイン
- slide_right: 右からスライドイン
- slide_up: 下からスライドイン
- slide_down: 上からスライドイン
- slide_out_left: 左にスライドアウト
- slide_out_right: 右にスライドアウト
- slide_out_up: 上にスライドアウト
- slide_out_down: 下にスライドアウト
- zoom_in: 小さくから拡大
- zoom_out: 大きくから縮小

# 実例
@bg "school_outside"
@bg "school_classroom" transition: fade transitionTime: 1.5
@bg "school_corridor" transition: slide_left transitionTime: 2.0
@bg "school_outside" transition: zoom_in transitionTime: 2.5
@bg "school_corridor" transition: slide_out_up transitionTime: 1.8 includeCharacters: true
```

#### キャラクター表示
```
# 基本表示
@show "キャラクターID"

# 位置指定
@show "キャラクターID" at: "position"

# トランジション指定
@show "キャラクターID" at: "position" with: "transition"

# 位置: left, center, right
# トランジション: 下記参照

# 実例
@show "luu" at: "center"
@show "sapi" at: "left" with: "fade"
@show "sapi" at: "right" with: "slide_left"
@show "luu" at: "center" with: "zoom_fade_in"
```

**キャラクター表示トランジション**:
- `instant`: 即時表示
- `fade`: フェードイン
- `slide_left`: 左からスライドイン
- `slide_right`: 右からスライドイン
- `slide_up`: 下からスライドイン
- `slide_down`: 上からスライドイン
- `slide_fade_left`: 左からスライド＋フェードイン
- `slide_fade_right`: 右からスライド＋フェードイン
- `slide_fade_up`: 下からスライド＋フェードイン
- `slide_fade_down`: 上からスライド＋フェードイン
- `zoom_in`: 小さくから拡大表示
- `zoom_out`: 大きくから縮小表示
- `zoom_fade_in`: 小さくから拡大＋フェードイン
- `zoom_fade_out`: 大きくから縮小＋フェードイン

#### キャラクター非表示
```
@hide "キャラクターID"
@hide "キャラクターID" with: "transition"

# 実例
@hide "luu" with: "fade"
@hide "sapi" with: "slide_out_up"
@hide "luu" with: "zoom_fade_out"
```

**キャラクター非表示トランジション**:
- `instant`: 即時非表示
- `fade`: フェードアウト
- `slide_out_left`: 左にスライドアウト
- `slide_out_right`: 右にスライドアウト
- `slide_out_up`: 上にスライドアウト
- `slide_out_down`: 下にスライドアウト
- `slide_fade_out_left`: 左にスライド＋フェードアウト
- `slide_fade_out_right`: 右にスライド＋フェードアウト
- `slide_fade_out_up`: 上にスライド＋フェードアウト
- `slide_fade_out_down`: 下にスライド＋フェードアウト
- `zoom_in`: 拡大しながら非表示
- `zoom_out`: 縮小しながら非表示
- `zoom_fade_in`: 拡大＋フェードアウト
- `zoom_fade_out`: 縮小＋フェードアウト

#### CG（一枚絵）表示
```
# 基本表示
@cg "CG_ID"

# トランジション指定
@cg "CG_ID" transition: fade
@cg "CG_ID" transition: instant

# トランジション時間指定
@cg "CG_ID" transition: fade transitionTime: 2.0

# 実例
@cg "electric_shock"
@cg "event_cg_01" transition: fade transitionTime: 1.5
```

**パラメータ**
- `CG_ID` (必須): assets.tomlの[images]セクションで定義されたCG ID
- `transition`: トランジション種類 (fade | instant)
  - `fade`: フェードイン (デフォルト)
  - `instant`: 即座に表示
- `transitionTime`: トランジション時間（秒）デフォルト: 1.0秒

**動作仕様**
- CGはフルスクリーンで表示される
- 複数のCGを同時表示はできない（新しいCGが前のCGを置き換える）
- レイヤー順序: 背景 < キャラクター < CG < UI要素
- 自動的にCGレイヤーを表示状態にする

#### CG非表示
```
# 基本非表示
@cg_hide

# トランジション指定
@cg_hide transition: fade
@cg_hide transition: instant

# トランジション時間指定
@cg_hide transition: fade transitionTime: 1.0
```

**パラメータ**
- `transition`: トランジション種類 (fade | instant)
  - `fade`: フェードアウト (デフォルト)
  - `instant`: 即座に非表示
- `transitionTime`: トランジション時間（秒）デフォルト: 1.0秒

**動作仕様**
- 現在表示中のCGを非表示にする
- CGが表示されていない場合は何もしない
- トランジション完了後にCGレイヤーを非表示状態にする

#### BGM再生
```
# 基本再生
@music "BGM_ID"

# 詳細設定
@music "BGM_ID" loop: true volume: 0.5

# フェード切り替え
@music "BGM_ID" transition: fade fadeTime: 2.0

# ノンループ再生（エンディング用など）
@music "BGM_ID" loop: false volume: 0.7

# 実例
@music "daily_theme"
@music "daily_theme02" volume: 0.3
@music "ending_theme" loop: false transition: fade fadeTime: 3.0
```

#### 効果音再生
```
@sound "効果音ID"

# 実例
@sound "door_open"
@sound "shock"
```

#### 待機コマンド（✅新規実装）
```
# 基本待機
@wait 時間

# 詳細設定
@wait 時間 skippable: true/false

# 実例
@wait 2.0                    # 2秒待機（スキップ可能）
@wait 3.5 skippable: false   # 3.5秒待機（スキップ不可）
@wait 1.0 skippable: true    # 1秒待機（スキップ可能）
```

**パラメータ**
- `時間` (必須): 待機時間（秒）
- `skippable`: スキップ可能か（デフォルト: true）
  - `true`: クリックでスキップ可能
  - `false`: 指定時間必ず待機

**動作仕様**
- 指定時間だけシナリオ進行を停止
- skippable=trueの場合、画面クリックで待機をスキップ可能
- 演出タイミング調整、間の演出に使用

#### BGM音量変更（✅新規実装）
```
# 再生中BGMの音量を変更
@music volume: 音量値

# 詳細設定
@music volume: 音量値 transition: トランジション fadeTime: 時間

# 実例
@music volume: 0.2                           # 音量を0.2に変更（即時）
@music volume: 0.5 transition: fade          # 音量を0.5にフェード変更
@music volume: 0.1 transition: fade fadeTime: 3.0  # 3秒かけて音量を0.1に
```

**パラメータ**
- `音量値` (必須): 0.0〜1.0の音量レベル
- `transition`: トランジション種類 (fade | instant)
  - `fade`: 徐々に音量変更
  - `instant`: 即座に音量変更（デフォルト）
- `fadeTime`: フェード時間（秒）デフォルト: 2.0秒

**動作仕様**
- 現在再生中のBGMがある場合のみ有効
- BGMが再生されていない場合は警告ログを出力

#### CG非表示（hide_cg）（✅新規実装）
```
# 基本非表示
@hide_cg

# トランジション指定
@hide_cg transition: fade
@hide_cg transition: instant

# トランジション時間指定
@hide_cg transition: fade transitionTime: 2.0

# 実例
@hide_cg                                     # フェードアウトで非表示
@hide_cg transition: instant                 # 即座に非表示
@hide_cg transition: fade transitionTime: 1.5  # 1.5秒でフェードアウト
```

**パラメータ**
- `transition`: トランジション種類 (fade | instant)
  - `fade`: フェードアウト（デフォルト）
  - `instant`: 即座に非表示
- `transitionTime`: トランジション時間（秒）デフォルト: 1.0秒

**動作仕様**
- 現在表示中のCGを非表示にする
- CGが表示されていない場合は何もしない
- トランジション完了後にCGレイヤーを非表示状態にする
- `@cg_hide`と同じ機能（別名コマンド）

#### ジャンプ
```
@jump "ラベル名"

# 実例
@jump "ending"
```

#### 選択肢（✅実装済み）
```
@choice title: "タイトル" timeLimit: 秒数 layout: レイアウト position: 位置
「選択肢1」: *label1 setVariable: "var1=value1" condition: "条件式"
「選択肢2」: *label2 playSound: "sound_id" triggerEvent: "event_id"

# 実例
@choice title: "今日の予定" timeLimit: 30 layout: vertical position: center
「図書館に行く」: *library setVariable: "location=library,mood=studious"
「カフェに行く」: *cafe condition: "money >= 500" playSound: "coin"
「家にいる」: *home setVariable: "location=home,energy=10"
```

#### 選択肢の詳細オプション
- **title**: 選択肢グループのタイトル
- **timeLimit**: 自動選択までの秒数
- **layout**: vertical（縦並び）, horizontal（横並び）, grid（グリッド）
- **position**: center（中央）, top（上部）, bottom（下部）
- **setVariable**: 選択時の変数設定（カンマ区切り）
- **condition**: 表示条件（JavaScript式）
- **playSound**: 選択時の効果音
- **triggerEvent**: 選択時のイベント発火

### Go Emotion対応表情一覧

実装済みの28種類の感情表現：

| 感情ID | 日本語 | 説明 |
|--------|--------|------|
| `admiration` | 賞賛 | 感嘆・尊敬 |
| `amusement` | 面白さ | 楽しさ・愉快 |
| `anger` | 怒り | 憤怒 |
| `annoyance` | 苛立ち | イライラ |
| `approval` | 承認 | 賛成・同意 |
| `caring` | 思いやり | 優しさ・世話 |
| `confusion` | 混乱 | 困惑 |
| `curiosity` | 好奇心 | 興味・関心 |
| `desire` | 欲求 | 願望 |
| `disappointment` | 失望 | がっかり |
| `disapproval` | 不承認 | 反対・不同意 |
| `disgust` | 嫌悪 | 不快感 |
| `embarrassment` | 恥ずかしさ | 当惑 |
| `excitement` | 興奮 | わくわく |
| `fear` | 恐怖 | 怖さ |
| `gratitude` | 感謝 | ありがたさ |
| `grief` | 悲嘆 | 深い悲しみ |
| `joy` | 喜び | 嬉しさ |
| `love` | 愛 | 愛情 |
| `nervousness` | 緊張 | 不安 |
| `optimism` | 楽観 | 前向きさ |
| `pride` | 誇り | 自誇 |
| `realization` | 気づき | 理解 |
| `relief` | 安堵 | ほっとした |
| `remorse` | 後悔 | 申し訳なさ |
| `sadness` | 悲しみ | 憂鬱 |
| `surprise` | 驚き | びっくり |
| `neutral` | 中立 | 普通の表情 |

### サンプルシナリオ

```nvl
# 28感情デモシナリオ

*start
@bg "school_classroom"
@show "luu" at: "center"
@show "sapi" at: "left"

luu「今日は感情表現のテストをしてみよう！」

sapi:excitement「わーい！楽しそう！」

luu:joy「まずは喜びの表情から」
sapi:amusement「面白いね！」

luu:sadness「悲しい時もあるよね…」
sapi:disappointment「がっかりすることも…」

luu:anger「時には怒ることも！」
sapi:fear「怖い時は震えちゃう」

luu:love「でも愛があれば大丈夫」
sapi:gratitude「ありがとう！」

# BGMを追加
@music "daily_theme" transition: fade

luu:neutral「普通の表情に戻って」
sapi:optimism「これからも頑張ろう！」

@hide "luu" with: "fade"
@hide "sapi" with: "fade"

感情表現テスト完了！
```

## 技術仕様

### サポートファイル形式
- **画像**: PNG, WEBP
- **音声**: MP3, OGG
- **設定**: TOML

### パフォーマンス
- フェード: 20fps での滑らかなトランジション
- 音声: HTML5 Audio API使用
- 表示: CSS3 + DOM操作

### ブラウザ対応
- モダンブラウザ（ES2016+）
- HTML5 Audio API対応
- CSS3 Animation対応

## 実装状況

### ✅ 実装済み
- [x] 基本テキスト表示
- [x] キャラクター表示・表情変更（28感情）
- [x] 背景表示・トランジション切り替え（12種類）
- [x] キャラクタートランジション（22種類）
- [x] 複合エフェクト（移動＋フェード、ズーム＋フェード）
- [x] レイヤー分離によるキャラクター巻き込み制御
- [x] 位置別座標系管理（center位置の正確な軸制御）
- [x] BGM再生・フェード切り替え
- [x] 効果音再生
- [x] ラベル・ジャンプ

### ✅ 新規実装済み（v1.1 - v1.5）
- [x] **選択肢システム** - 完全実装（複数レイアウト、条件分岐、変数設定対応）
- [x] **タイプライター効果** - 1文字ずつ表示、クリックスキップ対応
- [x] **CG表示システム** - フルスクリーンCG表示・非表示、トランジション対応
- [x] **フラグ・変数管理** - ゲーム状態管理、設定・参照・演算操作
- [x] **変数展開システム** - テキスト内での動的変数・フラグ表示、計算式対応
- [x] **条件分岐システム** - @if/@else/@endif による完全な分岐制御
- [x] **パーティクルエフェクト** - 雨・雪エフェクト
- [x] **雰囲気エフェクト** - 夜間・夕方の色彩演出
- [x] **ログ・バックログシステム** - 自動履歴記録とUI表示
- [x] **待機コマンド** - @wait による演出タイミング制御（スキップ対応）
- [x] **BGM音量制御** - @music volume: による再生中音楽の音量変更
- [x] **統合エラーログシステム** - パーサー・実行時エラーの詳細記録とファイル出力

## フラグ・変数システム

### 変数操作コマンド

#### 変数設定・参照
```nvl
# 変数の設定
@set_var "player_name" "太郎"
@set_var "score" 100
@set_var "level" 5

# 変数の増減
@inc_var "score" 25        # scoreを25増加
@dec_var "hp" 10           # hpを10減少

# 変数参照による増減
@set_var "bonus" 50
@inc_var "score" var:"bonus"  # scoreをbonus分増加
```

#### フラグ操作
```nvl
# フラグの設定
@set_flag "tutorial_complete" true
@set_flag "debug_mode" false

# フラグの切り替え
@toggle_flag "music_enabled"  # true/false反転
```

### 変数展開

テキスト内で変数・フラグの値を動的に表示できます：

```nvl
# 基本的な変数展開
professor:joy「あなたのスコアは${score}点です！」
professor:curiosity「現在のレベル: ${level}」

# フラグ展開
professor:realization「チュートリアル完了: ${flag:tutorial_complete}」

# 複数変数の組み合わせ
ナレーター「${player_name}さんのスコアは${score}点中${max_score}点です」
```

**対応する展開形式**:
- `${variable_name}`: 変数の値を表示
- `${flag:flag_name}`: フラグの真偽値を表示
- `${score + bonus_points}`: 計算式の結果を表示（✅新規実装）
- `${test_score * 1.2}`: 四則演算対応（+, -, *, /）
- 未定義変数: `${variable_name}` 形式で安全表示（エラーログに記録）

**計算式展開の例**:
```nvl
@set_var "base_score" 85
@set_var "bonus" 15

professor:joy「基本スコア: ${base_score}点」
professor:excitement「ボーナス: ${bonus}点」
professor:pride「合計スコア: ${base_score + bonus}点！」
professor:curiosity「倍率適用後: ${(base_score + bonus) * 1.2}点」
```

## 条件分岐システム

### 基本構文

```nvl
@if 条件式
    # 条件が真の場合の処理
    professor:joy「条件が満たされました」
@else
    # 条件が偽の場合の処理
    professor:concern「条件が満たされませんでした」
@endif
```

### 対応する条件式

#### 変数比較
```nvl
@if score >= 80             # 数値比較
@if player_name == "太郎"   # 文字列比較
@if debug_mode == true      # ブール値比較
```

#### フラグ判定
```nvl
@if flag:tutorial_complete == true  # フラグ真偽値
@if flag:first_time                 # フラグ存在・真偽
```

#### 対応演算子
- `==`: 等しい
- `!=`: 等しくない
- `>`, `<`: 大小比較
- `>=`, `<=`: 以上・以下

### ネスト（入れ子）分岐

```nvl
@if score >= 80
    professor:pride「素晴らしいスコア！」
    @if score >= 95
        professor:excitement「完璧です！」
        @set_flag "perfect_score" true
    @else
        professor:approval「とても良い成績です」
    @endif
@else
    @if score >= 60
        professor:caring「合格です」
    @else
        professor:concern「もう少し頑張りましょう」
        @set_flag "needs_improvement" true
    @endif
@endif
```

### 実用的な分岐例

```nvl
# 選択肢と条件分岐の組み合わせ
@choice
「コーヒー」: *coffee_choice setVariable: "drink=coffee"
「紅茶」: *tea_choice setVariable: "drink=tea"

*coffee_choice
@set_var "energy" 80
@jump *drink_result

*tea_choice
@set_var "energy" 40
@jump *drink_result

*drink_result
@if drink == "coffee"
    professor:excitement「コーヒーでエネルギー補給ですね！」
    @if energy >= 70
        professor:concern「でも飲み過ぎ注意です」
    @endif
@else
    professor:caring「紅茶でリラックスしましょう」
@endif

professor:curiosity「現在のエネルギー: ${energy}」
```

### 🚧 未実装
- [ ] セーブ・ロード
- [ ] ボイス再生
- [ ] 論理演算子（AND/OR）
- [ ] オートプレイ・スキップ機能
- [ ] 設定画面（音量・速度調整）