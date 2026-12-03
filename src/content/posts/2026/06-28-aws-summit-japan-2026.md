---
title: AWS Summit Japan 2026 に参加してきたお話
description: AWS Summit Japan 2026の参加記録です。AIエージェントが当たり前になり、エージェントをいかにコスト効率よく作るかに関心が移ったと感じた印象と、一番興味深かったAWSのオントロジー製品Project Orion（現Context Ontology Accelerator）の展示を紹介します。
date: 2026-06-28
lastModified: 2026-08-04
tags:
  - tech
  - aws
---

## はじめに

今年もAWS Summit Japanに参加してきたので、そのお話です。

![1日目終了時に落書きボード](./06-28-aws-summit-japan-2026/board.png)

## 全体的なお話

全体を通して感じたのが、「AI（エージェント）が当たり前になった」という点です。

企業でAIエージェントをデプロイするのは当たり前として、どのように使えるエージェントをコスト効率よくデプロイするかという実用面に軸足が移ったと感じました。

各社フロンティアモデルであれば業務を遂行させるのに十分な性能を持っており、あとはAIにどのようにコンテキストを与えますか？エージェントの設計はどのようにしますか？という方向にトレンドが移っていると感じます。

そんな感じのお仕事をしている私にとってはワクワクした内容でしたが、全体的に展示内容としては猫も杓子もAIになっているので、AI周りに食傷気味な方にとっては少しつまらない内容になってたかもしれません。

## AWS謹製のオントロジー

個人的に一番興味深かったのが、AWSが開発中としているオントロジー製品（Project Orion）のデモの展示があったことです。

既存のRDSやJDBC・Snowflake（や、たぶんDatabricksも）をラップする形で定義する、既存のDB構造やドキュメントからオントロジーを構築し人間が承認する形式を取るとのことでした。

現在は規制業界でAIエージェントが厳格に回答をしないといけない領域をターゲットとしているらしく、デモでは某金融機関のロゴが見えてました。（このロゴは見えていいのでしょうか？）

DatabricksのData + AI Summit 2026でも[Genie Ontology](https://www.databricks.com/jp/blog/introducing-genie-one-genie-ontology-and-genie-agents)というオントロジー製品の発表がありましたが、AIにコンテキストを理解させるコンテキストレイヤーとしてオントロジーを各社注目していること、開発を進めていることはAIエージェントを開発している1人として注目せざる負えませんでした。

オントロジーが一般企業に使いこなせるかどうか・お仕事で使う（使わせてもらえる）かはなんともかんともですが、ひとまずはこのあたりの製品は追い続けたいですね。

## おわりに

Project Orionは個人的にはビッグニュースなのですが、誰も何も書いてないんですよね。
もしかしたら私が幻覚を見せられていた説や、ほんとはしゃべっちゃいけない内容で途中から見せなくなったとかじゃないですよね・・・

## 追記（2026年8月4日）

Project Orionとして展示されていたものは[Context Ontology Accelerator](https://aws.github.io/context-ontology-accelerator/)という名前になってOSSで公開されたようです。

すでにAWS Japanの方が記事を書いて下さっているようなので、そのうち触ってみたいですね。

[オントロジーで AI に業務知識を渡す — AWS の OSS「Context Ontology Accelerator」を試してみた](https://zenn.dev/aws_japan/articles/context-ontology-accelerator-deploy)

おわり
