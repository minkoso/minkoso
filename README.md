# Chihiro Hamazaki (Hama) · 濱崎 千尋

I am an IT infrastructure project manager in Osaka, Japan, working across proposals, design reviews, and project delivery. I also serve as representative director of [Minkoso](https://www.mk-allright.org/about.html), a nonprofit supporting families in Osaka.

I changed industries in 2022, moving from construction site management into IT infrastructure. In both fields I have worked on systems that must stay in service. I design automation the same way, settling who decides, when it stops, and how it recovers before I build it, and I help small teams do the same with their routine work.

## Case: publishing a website from a shared calendar

Families use the [Minkoso website](https://www.mk-allright.org/) to find activities and learn how to join. Each update used to require a separate request, and the monthly schedule was compiled by hand. I built a system to replace that process. It publishes from our shared calendar, with approval rules that depend on the type of change.

Cancellation notices, and recurring sessions I have cleared in advance, can be published without a separate approval. One-off events require approval every time, and the monthly schedule requires it once a month. If sources conflict, a time looks wrong, or a page cannot be read, the system publishes nothing and notifies me.

Before publishing without approval, the system rebuilds the change from the source data and compares every file. If anything differs, the change goes back to a person. The outcome is written back to the calendar entry, where whoever added the event can confirm whether it is on the website.

The scheduled process runs on fixed rules and does not call an AI model. AI agents write and review the code. I decide how far they may proceed without approval, and a person remains accountable for what goes live.

The system was deployed in December 2026. It has not yet published an event on its own or completed a full monthly cycle, and whether the approach extends to other routine work remains to be tested.

<details>
<summary>Engineering notes: tracking approval separately from publishing, and recovering stalled AI agents</summary>

During our [site relaunch](https://www.mk-allright.org/news-2026-12-15-website-renewal.html), the interface reported an error after an approval had already succeeded. I separated approval status from publishing progress and added recovery for interrupted jobs.

AI agents have a similar failure mode. After a network interruption, an agent can be left waiting for input while its process is still running, and a process check alone does not detect this. I built a recovery path that identifies interrupted work and resumes the same session, then verified it by simulating a connection failure and confirming that the expected result arrived.

</details>

## 日本語

大阪でITインフラのプロジェクトマネージャーを務め、提案、設計レビュー、プロジェクト管理を担当しています。建設の施工管理から、2022年に異業界のITインフラ分野へ転職しました。大阪・枚方のNPO法人「みんなの子育てAll Right」（みんこそ）の代表理事も兼ねています。

施工管理でもITインフラでも、止められないシステムを扱ってきました。自動化の設計も同じで、判断者、停止条件、復旧手順を定めてから実装に入ります。この方針で、少人数の現場の定例業務を自動化することにも取り組んでいます。

### 事例：共有カレンダーを起点とした公式サイトの更新

みんこその[公式サイト](https://www.mk-allright.org/)の更新には、都度個別の依頼が必要で、月間予定表も手作業で作成していました。この運用を改めるため、共有カレンダーの予定をもとに開催案内と月間予定表を更新する仕組みを構築し、2026年12月に配備しました。

承認なしで公開できるのは、中止の案内と、事前に私が認めた定例の活動に限ります。単発のイベントは都度、月間予定表は月に1回、人が承認します。情報源の内容が食い違う、時刻が不自然であるといった異常があれば、公開せずに私へ通知します。

承認を経ない公開では、元データから変更内容を作り直して全ファイルを照合し、差異があれば公開を止めて人の確認に回します。結果はカレンダーの予定に書き戻すので、サイトに反映されたかどうかは、予定の登録者もそこで確認できます。

日々の処理は固定のルールで実行し、AIモデルは呼び出しません。AIエージェントはコードの作成とレビューに使用し、どこまで承認なしで進めさせるかは私が決めています。

現時点で、承認なしで公開した実績はありません。月間予定表の運用もまだ一巡しておらず、ほかの定例業務に適用できるかどうかは今後の検証課題です。

## Contact

For inquiries about Minkoso and nonprofit technology collaborations: [support@mk-allright.org](mailto:support@mk-allright.org)
