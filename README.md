# Claudeに羽ばたく鳥のからくりを頼んだら、作り方まで付いてきた

一回目は翼が消えていました。自分で絵を見て直すのをくり返し、八回目で、歯車で羽ばたく丹頂に。印刷する部品と買う部品まで分けてあります。

この記事に合わせて用意したものです。記事:https://ai-sns-site.pages.dev/a/claude-3d-builds-moving-automata

## 試す

Claude Code か Codex に、こう頼んでください。

> https://github.com/MGC-inc/article-claude-3d-builds-moving-automata を読んで、何ができるか説明してから、例を動かして見せて。

## 入っているもの

| どこ | 何 |
|---|---|
| [`claude-3d-builds/`](claude-3d-builds/) | Claudeに一言頼んで作った、動く機械（九つ） |
| [`data/before-after.csv`](data/before-after.csv) | 前のやり方と、3D Builds |
| [`data/slide-distance.csv`](data/slide-distance.csv) | ハンドルを回した時に、台がすべった距離。画面の中の計算 |
| [`data/walker-making.csv`](data/walker-making.csv) | 歩く生き物の部品を、作り方で分けた数 |
| [`data/friction-distance.csv`](data/friction-distance.csv) | 同じ24秒で歩いた距離。画面の中の計算 |
| [`sources.md`](sources.md) | 記事に出てきた事実の出典 |

ふだん使っているCLIの一式は [one-chat-kit](https://github.com/MGC-inc/one-chat-kit) にあります。MITライセンス。使ってみて分かったことがあれば、Issues に書いてもらえるとうれしいです。
