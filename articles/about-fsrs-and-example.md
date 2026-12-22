---
title: "FSRS-7 を理解する"
emoji: "🐷"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["fsrs", "typescript"]
published: true
---

# はじめに

間隔反復アルゴリズムのFSRS-7についてまとめました。

自作の単語帳アプリや学習ツールを作るとき、FSRS（Free Spaced Repetition Scheduler）を用いると、少ない復習回数で目標の記憶定着率を維持できるような復習スケジュールを自動で生成してくれます。

:::message
この記事はFSRS-7と`ts-fsrs` v6（`6.0.1`時点）を扱います。SM-2やFSRS-6以前のバージョンについては基本的に取り扱いません。

また、`ts-fsrs`のバージョンによってはAPI名や型定義が変わる可能性があるため、実際に導入する際は公式ドキュメントや型定義もあわせて確認してください。理解しきれていない部分や認識違いがあれば、コメントなどでご指摘いただけると嬉しいです。
:::

# FSRSとは

## 目的

FSRSの目的は、「指定した確率（例：90%）で思い出せる状態を、できるだけ少ない復習回数で維持すること」です。
FSRSを用いることで、復習を適切なタイミングで行うことができ、記憶の定着率を維持しながら復習の負担を最小限に抑えられます。

- 復習が早すぎると、まだ覚えている内容を何度も解くことになり非効率
- 復習が遅すぎると、忘れてしまって再学習のコストが増える

従来のアルゴリズム（SM-2など）は固定ルールで間隔を決めていましたが、FSRSは過去の復習データから記憶の減衰を統計的にモデル化して、復習のタイミングを求めます。

## 全体像（入出力）

関係する要素を「ユーザー」「FSRS-7スケジューラ」「アプリ（DB・設定）」に分けると、次のような流れになります。

![](/images/about-fsrs-and-example/overview.png)

1. まずユーザーは、問題がどうだったかを`1: Again` / `2: Hard` / `3: Good` / `4: Easy`の4段階から選択する
2. アプリ側からは、その問題の現在の記憶状態$(S_{\text{long}}, S_{\text{short}}, D)$・前回からの経過時間・固定設定（重みパラメータ・目標定着率）をFSRS-7スケジューラに渡す
3. FSRS-7スケジューラはそれらを使って、新しい記憶状態$(S'_{\text{long}}, S'_{\text{short}}, D')$と、次の復習までの時間を計算してアプリへ返す
4. アプリは返ってきた結果を保存し、次回の入力としてそのまま使い回す

$S_{\text{long}}$・$S_{\text{short}}$・$D$は、次のDSRモデルで整理します。

# DSRモデル

FSRSは、記憶を$D$（難易度）・$S$（安定性）・$R$（想起可能性）の3要素で扱うDSRモデルをベースにしています。

前の図でアプリに保存していた「現在の記憶状態$(S_{\text{long}}, S_{\text{short}}, D)$」は、このDSRモデルのうちの$D$と$S$（短期・長期の2つ）にあたります。

残りの$R$は、前回からの経過時間$t$によって毎回変わる値なので、アプリに保存せずその場で計算します。

| 変数 | 名前 | イメージ | アプリに保存するか |
| --- | --- | --- | --- |
| $S_{\text{long}}$ | 長期安定性 | 長期的な記憶の定着度・忘れにくさ | 保存する |
| $S_{\text{short}}$ | 短期安定性 | 短期的な記憶の残りやすさ | 保存する |
| $D$ | 難易度 | そのカードの覚えにくさ・記憶の伸びにくさ（1〜10） | 保存する |
| $R$ | 想起可能性 | 今テストされたら思い出せる確率（0〜100%） | 保存しない（毎回計算） |

## `S_long`と`S_short`（Stability：安定性）

「記憶がどれくらい定着しているか」を表します。
値が大きいほど、時間が経っても$R$が下がりにくくなります。

実際の記憶には、覚えた直後に急激に落ちる成分と、じっくり残る成分が混ざっています。FSRS-7では短期（$S_{\text{short}}$）と長期（$S_{\text{long}}$）の2つに分けて忘却曲線を合成することで、ユーザーやカードの違いだけでなく、同じカードの学習が進む過程に応じて忘却曲線の形自体を変えられるようになっています。

## `D`（Difficulty：難易度）

「その情報の覚えにくさ」を1〜10の範囲で表します。

- 復習に正解したとき、安定性$S$がどれだけ伸びるかを抑える役割を持つ（$D$が高いカードほど、正解しても次の間隔が伸びにくい）
- FSRS-7では長期の忘却曲線$R_{\text{long}}(t)$にも$D$が含まれており、難しいカードほど時間が速く進むように振る舞う

## `R`（Retrievability：想起可能性）

$R$は今この瞬間にそのカードを思い出せる確率を表します。
復習直後は100%に近く、時間$t$が経つにつれて下がっていきます。

FSRS-7では、上で見た短期・長期の2つの安定性に対応して、$R$も次の2つに分けて計算します。

- **$R_{\text{short}}$**：短期の記憶がまだ残っている確率（すぐ忘れる成分）
- **$R_{\text{long}}$**：長期の記憶がまだ残っている確率（じっくり残る成分）

この2つを記憶状態に応じた重みで平均したものが、最終的な$R$（今思い出せる確率）です。

$R$・$R_{\text{short}}$・$R_{\text{long}}$はどれもアプリに保存せず、経過時間$t$を受け取って確率（0〜1）を返す関数として捉えることができます。

$$
\begin{aligned}
&R_{\text{short}}(t, S_{\text{short}}) \\
&R_{\text{long}}(t, S_{\text{long}}, D) \\
&R(R_{\text{short}}, R_{\text{long}}, S_{\text{long}}, S_{\text{short}}, D)
\end{aligned}
$$

# スケジューラの中身（連携の流れ）

ここまでに出てきた要素を、最初の図に展開すると次の3ステップになります。

![](/images/about-fsrs-and-example/scheduler-flow.png)

それぞれのステップで使う関係式は、すべて内部で重みパラメータ$w$を使います。

## 1. 今の確率を出す

評価を押す前の状態で、保存してある$(S_{\text{long}}, S_{\text{short}}, D)$と経過時間$t$を使って、今の思い出せる確率を出します。

$$
\begin{aligned}
&R_{\text{short}}(t, S_{\text{short}}) \\
&R_{\text{long}}(t, S_{\text{long}}, D) \\
&R(R_{\text{short}}, R_{\text{long}}, S_{\text{long}}, S_{\text{short}}, D)
\end{aligned}
$$

## 2. 評価を受けて記憶状態を更新する

ここでユーザーの評価（`Again`〜`Easy`）が入り、次の記憶状態$(S'_{\text{long}}, S'_{\text{short}}, D')$を計算します。

$$
\begin{aligned}
&S'_{\text{long}}(S_{\text{long}}, D, R, \text{rating}) \\
&S'_{\text{short}}(S_{\text{short}}, D, R_{\text{short}}, \text{rating}) \\
&D'(D, \text{rating})
\end{aligned}
$$

なお、忘却時（`Again`）は$S'_{\text{long}}$・$S'_{\text{short}}$の計算で$D$を使わず、$S'_{\text{short}} \le 0.8 \cdot S'_{\text{long}}$の上限がかかります。

## 3. 目標定着率から次回の復習日を逆算する

更新後の$(S'_{\text{long}}, S'_{\text{short}}, D')$を用いてもう一度$R(t^*, S'_{\text{long}}, S'_{\text{short}}, D')$を計算し、その値が目標定着率になる日数$t^*$を探します。

イメージとしては、次のような表から目標値に一致する日数$t^*$を探します。

| 経過日数 $t^*$ | 思い出せる確率 $R(t^*)$（イメージ） |
| --- | --- |
| 1日後 | 96% |
| 3日後 | 92% |
| **4日後** | **90%（目標定着率）** |
| 6日後 | 85% |

目標定着率を`0.90`（90%）に設定していれば、$R(t^*)$が`0.90`まで下がる**4日後**が次回の復習日になります。

FSRS-7は短期と長期の2つの忘却曲線を合成しているため、単純な1つの公式で$t^* = ...$の形には解けません。そのため、ライブラリ側では条件に合う$t^*$を反復計算で探して求めています。

# 1回の復習サイクルを実装する

ここからは、TypeScriptの公式ライブラリ`ts-fsrs`（v6）を使って、1回の復習サイクルをそのまま追う形で実装を整理します。

```bash
npm install ts-fsrs
```

`ts-fsrs` v6以降では`Node.js >= 24.0.0`が必要です。

## 全体の流れ

アプリ側で動く1回の復習は、大きく次の流れになります。

```mermaid
flowchart LR
    Init["準備<br/>初期化・カード作成"] --> Pick["① 出題対象を取る<br/>dueAt <= now"]
    Pick --> Preview["② 次回予定を表示<br/>4択プレビュー"]
    Preview --> Save["③ 評価を受けて保存<br/>card更新 / revlog追記"]
```

## 準備：スケジューラの初期化と新規カード作成

固定設定を渡してスケジューラを作り、新しいカードを用意します。
`DefaultScheduler()`は`version`を省略するとデフォルトで`"FSRS-7"`を使います。

```ts
import { DefaultScheduler, Rating } from "ts-fsrs";

const scheduler = await DefaultScheduler({
  version: "FSRS-7",
  desiredRetention: 0.9, // 目標定着率（90%）
  enableShortTerm: true,
  learningSteps: ["1m", "10m"],
  relearningSteps: ["10m"],
  enableFuzz: true,
  maximumInterval: 36_500,
});

const now = new Date();
const card = scheduler.newCard({ cardId: "card-1", now });
```

## ① 出題対象を取り出す

出題するカードの抽出は、`dueAt`が現在時刻以前のものを絞り込むだけです。

```ts
const dueCards = cards.filter((item) => item.fsrsCard.dueAt <= now);
```

DBを使う場合は、`fsrsCard.dueAt <= now`に相当する条件でクエリします。

## ② 4つの評価の次回予定をプレビューする

回答画面の各ボタンに「1日後」「4日後」のような目安を出したい場合は、`scheduler.preview()`を使います。4段階の評価（`Again` / `Hard` / `Good` / `Easy`）の結果をイテレート可能な形式で返します。

```ts
const preview = scheduler.preview({ card, now });

for (const { grade, card: previewCard } of preview) {
  console.log(grade, previewCard.dueAt.toISOString());
}
```

## ③ 評価を確定して保存する

ユーザーが評価を選んだら、`scheduler.review()`で新しい`card`と`revlog`を受け取ります。`review()`は元の`card`を変更しません。

```ts
const result = scheduler.review({
  card,
  grade: Rating.Good,
  now,
});

const updatedCard = result.card; // カードテーブルを上書き更新
console.log("次回出題日時:", updatedCard.dueAt.toISOString());
console.log("長期安定性 (S_long):", updatedCard.stability);
console.log("短期安定性 (S_short):", updatedCard.stabilityFast);
console.log("難易度 (D):", updatedCard.difficulty);

const revlog = result.revlog; // 復習ログテーブルに追加
```

## 保存するデータ（`card`と`revlog`）

③で返ってくる2つのデータは、保存の仕方が異なります。

| データ | 保存方法 | 役割 |
| --- | --- | --- |
| `card` | **上書き更新** | ①の出題判定と、次回計算の入力 |
| `revlog` | **追記専用** | `rollback()`と、将来のオプティマイザ用 |

型が必要な場合は、`DefaultScheduler`の戻り値からそのまま導出できます（ミドルウェア構成で増減するフィールドも含めて一致します）。

```ts
import type { DefaultScheduler } from "ts-fsrs";

type Scheduler = Awaited<ReturnType<typeof DefaultScheduler>>;
type SchedulerCard = ReturnType<Scheduler["newCard"]>;
type SchedulerRevlog = ReturnType<Scheduler["review"]>["revlog"];
```

1件の`revlog`は、`rollback()`で巻き戻せるよう復習前のカード状態のスナップショットと、`cardId`・`rating`・`reviewTime`をセットで持っています（経過時間は`reviewTime`と`lastReviewAt`の差分から計算します）。消さずに追記し続けることで、次章のオプティマイザで使える履歴が溜まります。

# オプティマイザ

普段の復習で動かすスケジューラとは別に、溜まった復習ログからそのユーザー向けの34個の重みパラメータ$w_0 \sim w_{33}$を算出する処理がオプティマイザです。

## 渡すデータ

オプティマイザが受け取るのは、カードごとの「評価（`rating`）」と「前回の復習からの経過日数（`deltaT`）」について、2回目以降の復習ごとにそれまでの履歴を積み上げた構造です（過去履歴がない初回単体は含まれません）。

```ts
// データ構造のイメージ
// 実際のコードでは convertCsvToFsrsItems() の戻り値か、
// new FSRSBindingItem([new FSRSBindingReview(rating, deltaT)]) のインスタンスを渡す
[
  { reviews: [{ rating: 3, deltaT: 0 }, { rating: 3, deltaT: 4 }] },
  { reviews: [{ rating: 3, deltaT: 0 }, { rating: 3, deltaT: 4 }, { rating: 1, deltaT: 4 }] },
]
```

CSVファイルから読み込む場合は、`card_id,review_time,review_rating,review_state,review_duration`の5列を用意すれば変換できます（CSV自体は必須ではなく、DBの`revlog`から直接`FSRSBindingItem`を組み立てることもできます）。

```csv
card_id,review_time,review_rating,review_state,review_duration
card-1,1767261600000,3,1,3000
card-1,1767607200000,3,2,3000
card-1,1767952800000,1,2,3000
```

$S_{\text{long}}$・$S_{\text{short}}$・$D$・$R$は、どれもパラメータ$w$を使って計算される値なので、履歴に渡す必要はありません。
オプティマイザは`{ rating, deltaT }`の履歴だけを使っていろいろな$w$を試し、予測した確率$R$と実際の結果（覚えていた／忘れた）が最も合う$w$を探します。

## 実行例（`@open-spaced-repetition/binding`）

JavaScript/TypeScriptから実行するときは、公式の`@open-spaced-repetition/binding`（旧`fsrs-rs-nodejs`、`Node.js >= 24`が必要）が使えます。

```bash
npm install @open-spaced-repetition/binding
```

```ts
import { readFileSync } from "node:fs";
import {
  computeParameters,
  convertCsvToFsrsItems,
} from "@open-spaced-repetition/binding";

const csvBuffer = readFileSync("./revlog.csv");
const modelVersion = "FSRS-7";

// 準備と最適化で同じ modelVersion を指定（第2引数の 4 は1日の区切り時刻＝午前4時）
const items = convertCsvToFsrsItems(csvBuffer, 4, "Asia/Tokyo", modelVersion);
const parameters = await computeParameters(items, {
  enableShortTerm: true,
  modelVersion,
  numRelearningSteps: 1,
  timeout: 500,
  progress: (current, total) => {
    console.log(`${current}/${total}`);
  },
});

// 算出された34個の重みを、次回以降の DefaultScheduler({ version: "FSRS-7", weights: parameters }) に渡す
console.log(parameters);
```

中身はRustの`fsrs-rs`を`napi-rs`/WASI（`wasm32-wasip1`）でビルドしたものです。

## 最初から入れなくていい

個人の復習ログが数百〜1,000件ほど溜まっていないと最適化の効果が出にくいため、開発初期にオプティマイザまで組み込む必要はありません。

まずはデフォルトパラメータで動かし、`revlog`の追記保存をしておくことがおすすめです。

# おわりに

FSRS-7の仕組みと、`ts-fsrs`を使って1回の復習サイクルを組む最小構成をまとめました。
アプリに復習スケジューリングを入れたいときの参考になれば嬉しいです。

# 参考文献

- [open-spaced-repetition/awesome-fsrs - The Algorithm (Wiki)](https://github.com/open-spaced-repetition/awesome-fsrs/wiki/The-Algorithm)
- [open-spaced-repetition/ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs)
- [open-spaced-repetition/fsrs-rs](https://github.com/open-spaced-repetition/fsrs-rs)
- [@open-spaced-repetition/binding (npm)](https://www.npmjs.com/package/@open-spaced-repetition/binding)

