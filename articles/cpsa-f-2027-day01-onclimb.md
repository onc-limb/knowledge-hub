---
title: "なぜ今、CPSA-Fでソフトウェアアーキテクチャを学ぶのか"
emoji: "📐"
type: "tech"
topics: ["architecture", "cpsa", "isaqb"]
published: true
---

## はじめに

本記事は「[CPSA-F 2027年版で学ぶソフトウェアアーキテクチャ](https://qiita.com/advent-calendar/2026/cpsa-f-2027)」アドベントカレンダーの1日目の記事です。

断片的な知識の習得にとどまらず、知識同士の関係性や全体像を理解するため、CPSA-Fの次期カリキュラム（2027.1-RC1）に沿って、ソフトウェアアーキテクチャを体系的に学んでいきます。

今回は、「なぜ今、CPSA-Fでソフトウェアアーキテクチャを学ぶのか」について考えます。

## なぜソフトウェアアーキテクチャを学ぶのか

AIによって具体的な実装が速くなった分、人間にはより抽象的な取り組みが求められるようになっていると思います。

プロダクトの方向性を定めるのは、プロダクトマネージャーの役割です。エンジニアが関与できる抽象的な取り組みは、その方向性をシステムの構造に落とし込むこと、そして方向性が変わっても追従できる状態を保つことだと考えています。

そう考えるようになったのは、開発の現場で苦労した経験があるからです。ビジネスオーナーやプロダクトオーナーの視点では、似ている機能は同じ仕組みで実現できるように見えます。そのため「あの機能と同じように、これもやりたい」と依頼されます。しかし実装上は、2つの機能がまったく別の仕組みで作られていて、同じようには実現できないことがありました。反対に、ビジネス上は関係のない機能同士が実装では余計なところでつながっており、片方だけを変えたいのに、もう片方に影響してしまうため変更できないこともありました。ビジネス側から見える機能のまとまりと、実装上の構造が一致していませんでした。

AIが実装を担うようになって、この問題はより起きやすくなったと感じています。AIは既存の実装に引きずられて追加実装するため、気づいたらビジネスの意図とは異なる構造になり、方向性を変えようとしたときに動かせなくなってしまいます。また、AIの実装速度が速すぎて、生成されたコードをすべて読むことは難しくなっています。それならば、構造の枠組みをしっかりと定義し、AIに守らせなければ、システムの責任を取れません。

世の中には、名前のついたアーキテクチャの手法について、断片的な情報が数多くあります。その中で体系的に学ぶことは、個々のテクニックをどの場面で使うべきかを判断するのに役立ちます。さらに、非エンジニアへの説明や、AIへの指示にも活用できます。

## CPSA-Fとは何か

### 運営団体

CPSA-F（Certified Professional for Software Architecture – Foundation Level）は、iSAQB（International Software Architecture Qualification Board）が定めるソフトウェアアーキテクトの資格である。iSAQBは2008年にドイツで設立された登録社団で（前身は2001年に設立されたGerman Software Architecture Board）、製品やベンダーに依存しない、ソフトウェアアーキテクトの教育と認定の標準を策定している。

iSAQB自身は研修も試験も行わない。iSAQBが基準を定め、その基準を満たした研修機関と認定機関（試験を実施する団体）が、それぞれ研修と試験を担う。資格には、基礎となるFoundation Levelと、その上のAdvanced Levelがある。

### 対象としている知識

CPSA-Fのカリキュラムは、ソフトウェアアーキテクトの基本的な活動に沿って構成されている。

- ステークホルダーの要求と制約を明らかにする
- ソフトウェアアーキテクチャを設計・開発する
- アーキテクチャをステークホルダーに伝え、文書化する
- アーキテクチャを分析・評価する

カリキュラムでは、対象を小〜中規模のシステムとし、特定の開発プロセスに依存しない方法や原則を扱うとしている。反対に、特定のフレームワークやプログラミング言語、要求工学やテストそのものは対象外としている。

2027年版のカリキュラム（2027.1-RC1）は、次の6章で構成されている。

1. Basic Concepts of Software Architecture（基本概念）
2. Requirements and Constraints（要求と制約）
3. Design and Development of Software Architectures（設計と開発）
4. Specification and Communication of Software Architectures（記述とコミュニケーション）
5. Use and Risks of Artificial Intelligence（AIの利用とリスク）
6. Examples of Software Architectures（事例）

各章には学習目標（Learning Goal、LG）が並び、それぞれに試験での重要度（R1：出題される、R2：出題されることがある、R3：出題されない）が付いている。第5章のAIは2027年版で新しく加わった章で、第6章は試験の対象外である。

ちなみに、LG 04-04には「Learning Goal not Found」という名前が付いている。中身は「想定外の状況にうまく対処できる」という1文で、参考文献にはHTTPの仕様が挙がっている。

### 試験の概要

| 項目 | 内容 |
|---|---|
| 形式 | 多肢選択式、約40問 |
| 時間 | 75分（試験の言語が母語でない場合は、申請により90分） |
| 合格基準 | 60%以上 |
| 受験資格 | 制限なし（研修の受講は推奨だが必須ではない。前提として18か月以上の開発実務経験などが挙げられている） |
| 有効期限 | なし |

### 日本で受けるには

iSAQBの試験ページによると、試験は英語・ドイツ語・イタリア語・スペイン語などで提供されており、日本語の試験はない。申込みは、iSAQBが認めた認定機関に直接行うとしている。受験方法は、自宅のPCで受けるオンライン試験と、Pearson VUEのテストセンターでの受験があり、試験の言語が母語でない場合は、申込み時に申請すると試験時間を90分に延長できるという。受験料は国によって異なるとしている。

なお、2027年版のカリキュラムが適用されるのは2027年4月1日からで、現在の試験は2025年版のカリキュラムに基づいている。この連載はリリース候補版（RC1）を基準にしているため、正式版で内容が変わる可能性があります。

## なぜCPSA-Fを選んだのか

アーキテクチャに関する資格はいくつかある中で、CPSA-Fを選んだ理由は2つあります。

1つ目は、エンタープライズアーキテクチャではなく、ソフトウェアアーキテクチャに特化していることです。たとえばTOGAFは、組織全体のアーキテクチャ（エンタープライズアーキテクチャ）を対象にしている。また、日本の情報処理技術者試験のシステムアーキテクト試験は、要件定義などの上流工程も含めた広い範囲を扱う（なお、IPAの現行の試験制度は2026年度で終了し、2027年度から新試験制度に移行する予定である）。私が学びたいのは、前述のとおりプロダクトの方向性をソフトウェアの構造に落とし込むことなので、ソフトウェアアーキテクチャを扱うCPSA-Fが合っていました。

2つ目は、研修を受けずに直接受験できることです。ソフトウェアアーキテクチャに特化した資格の中には、指定コースの受講が前提になっているものもあるが、CPSA-Fは研修の受講が必須ではない。

## この連載の進め方

12月2日から25日まで、2027年版カリキュラムの章の順に学んでいきます。

| 日付 | 章 | 主な内容 |
|---|---|---|
| 12/02〜03 | 第1章 基本概念 | アーキテクチャとは何か、アーキテクトの役割 |
| 12/04〜06 | 第2章 要求と制約 | 要求と制約、品質、品質シナリオ |
| 12/07〜16 | 第3章 設計と開発 | 設計の進め方、設計原則、依存関係、インターフェース、パターン、横断的関心事、評価 |
| 12/17〜21 | 第4章 記述とコミュニケーション | arc42、ビュー、C4モデル、ADR |
| 12/22〜24 | 第5章 AIの利用とリスク | AIに任せる範囲、AI生成物の検証、AIのリスク |
| 12/25 | 第6章 事例・総まとめ | 学んだことを実際の設計に適用する |

メインの教材は、カリキュラム本文（2027.1-RC1）、iSAQBの用語集（Glossary）、教科書『Software Architecture Fundamentals』第2版（Gharbiほか、2024年）です。教科書は2023年版のカリキュラムに準拠している。そのため、2027年版で変わった部分はカリキュラム本文で補います。このほか、関連する書籍やWebサイトも参考にしながら学習し、各回で使用したものは参考文献に記載します。

なお、この連載はiSAQBの公式企画ではありません。また、試験問題の内容は扱いません。

## この連載で目指すこと

25日間の学習を通じて、次の3つを目指します。

- CPSA-Fの模擬試験で合格圏内に入ること
- ソフトウェアアーキテクチャ設計の必要性を説明できること
- アーキテクチャ決定の根拠を説明できること

なお、現在公開されている模擬試験は2025年版のカリキュラムに基づいているため、2027年版で新しく加わったAIの章（第5章）は出題範囲に含まれていない。

最終日の12月25日に、この3つを達成できたかを振り返ります。

## まとめ

今回は、ソフトウェアアーキテクチャを学ぶ理由と、CPSA-Fを選んだ理由、そしてこの連載の進め方を整理しました。25日間かけて、プロダクトの方向性を構造に落とし込むための知識を体系的に身につけていきます。

次回は、「ソフトウェアアーキテクチャとは何か」を学びます。

## 参考文献

公式資料（iSAQB）

- [CPSA-F Curriculum 2027.1-RC1](https://public.isaqb.org/curriculum-foundation/release-candidate/curriculum-foundation-en.html)（2027.1-RC1-EN-20261113）
  - License and Copyright（iSAQBはドイツ法上の登録社団）
  - Introduction（カリキュラムの構成・対象外・学習目標の重要度R1〜R3）、第6章（試験の対象外）
  - LG 04-04（第4章）
  - LG 01-01, 01-02（アーキテクチャの定義と目的。構造・設計判断・変更容易性）
  - LG 05-01, 05-02（AIの利用判断と、AI生成物の責任は人間に残ること）
- [CPSA-F Curriculum 2025.1-rev2](https://public.isaqb.org/curriculum-foundation/curriculum-foundation-en.html)（2025.1-rev2-EN-20250427。第5章はAnalysis and Assessment）
- [isaqb-org/curriculum-foundation](https://github.com/isaqb-org/curriculum-foundation)（カリキュラムの版と適用日。2025年版は2025年4月1日から、2027年版は2027年4月1日から）
- [iSAQB Glossary of Software Architecture Terminology](https://public.isaqb.org/glossary/glossary-en.html)（連載の教材）
- [iSAQB CPSA-F Mock Exam（英語）](https://public.isaqb.org/foundation-exam-questions/mock-en.pdf)（目標に使う模擬試験。2025.1-rev2準拠）
- [CPSA-F Foundation Level Exam](https://www.isaqb.org/certifications/cpsa-exams/foundation-level-exam/)（試験の形式・合格基準・受験資格と前提・言語・オンライン受験・テストセンター・時間延長・申込み方法・有効期限）
- [About iSAQB](https://www.isaqb.org/about/association/)（iSAQBの設立と沿革、iSAQB自身は研修・試験を行わないこと、FoundationとAdvancedの2レベル）

その他

- [Certible: iSAQB CPSA-F](https://www.certible.com/iSAQB/CPSA/F-Foundation-Level/)（認定機関の例。iSAQBは研修・試験を行わないこと）
- Mahbouba Gharbi, Arne Koschel, Andreas Rausch, Holger Tiemeyer, *Software Architecture Fundamentals: iSAQB-Compliant Study Guide for the Certified Professional for Software Architecture – Foundation Level Exam*, 2nd, revised and updated edition, Rheinwerk Publishing, 2024.
  - Preface to the 2nd Edition（2023.1-rev2準拠）、1.2〜1.3（pp.3–6。iSAQBの設立の背景、FoundationとAdvanced、研修の受講は必須でないこと）
- [The Open Group: TOGAF Certification Portfolio](https://www.opengroup.org/certifications/togaf-certification-portfolio)（エンタープライズアーキテクチャの資格の例）
- [IPA: システムアーキテクト試験](https://www.ipa.go.jp/shiken/kubun/sa.html)（対象者像。要件定義からアーキテクチャ設計・開発の主導まで。現行制度は2026年度で終了予定）
- [SEI Software Architecture Professional Certificate](https://sei.cmu.edu/credentials/sei-software-architecture-professional-certificate/)（コース受講が前提の資格の例）

（いずれも2026年11月30日閲覧）
