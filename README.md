# Chihiro Hamazaki (Hama) · 濱崎 千尋

I help small teams hand routine work to automation while keeping it clear who decides what.

I manage IT infrastructure projects and lead [Minkoso](https://www.mk-allright.org/about.html), a nonprofit supporting families in Osaka, Japan. My background runs from construction site management to network infrastructure: systems that can't simply stop. I design automation the same way, starting with who decides, where it stops, and how to recover.

## What I can help with

- **Planning and delivery.** IT infrastructure proposals, design reviews, and project management.
- **Deciding what to automate.** What runs on its own, what waits for a person, and when the system must stop.
- **Building with AI agents.** They write and review code. A person stays accountable for what goes live.

## Case: from a calendar entry to a public schedule

Families use our [website](https://www.mk-allright.org/) to find activities and learn how to join. Each update used to need a separate request, and the monthly schedule was made by hand. I built a system that starts from our shared calendar instead.

- **Runs on its own.** Cancellations, and recurring sessions I have cleared in advance, can go to the website without a separate approval.
- **Waits for a person.** One-off events need approval each time. The monthly schedule needs it once a month.
- **Stops and tells me.** If sources disagree, a time looks wrong, or a page can't be read, nothing is published.
- **Reports back.** The result is written into the calendar entry, so whoever added it can see whether it is on the website.

Before it publishes without approval, the system rebuilds the change from the source data and compares every file. Any difference sends the change back to a person. The scheduled flow uses fixed rules and doesn't call an AI model.

**Status, December 2026:** The system is deployed. It has not yet published an event on its own, and the first full monthly cycle is still ahead.

<details>
<summary>Engineering note · When "error" doesn't mean "failed", and "running" doesn't mean "working"</summary>

During our [site relaunch](https://www.mk-allright.org/news-2026-12-15-website-renewal.html), the interface reported an error after approval had already succeeded. I separated approval status from publishing progress and added recovery for interrupted jobs.

AI agents have a similar problem. An agent can still be running after a network interruption leaves it waiting for input, and a process check alone misses that. I built a recovery path that detects interrupted work and resumes the same session, then tested it by simulating a connection failure and checking that the expected result arrived.

</details>

## 日本語

少人数の現場で、何を自動化に任せ、何を人に残すかを決め、実際に動く形にすることに取り組んでいます。

ITインフラの提案・設計レビュー・プロジェクト管理に携わり、大阪・枚方のNPO法人「みんなの子育てAll Right」で代表理事を務めています。建設の施工管理からITインフラへ進み、止められないシステムを扱ってきました。自動化でも、誰が決めるか、どこで止めるか、どう戻すかを先に決めます。

みんこそでは、共有カレンダーの予定をもとに、公式サイトの開催案内と月の予定表を更新する仕組みを作りました。自動で進めるのは、中止の案内と、あらかじめ私が認めた定例の活動だけです。単発の催しはそのつど、月の予定表は月に1回、人が承認します。情報が食い違うときは公開せずに止まり、結果は予定を入れた人がカレンダーで確かめられます。

日々の処理は決まったルールで動き、AIを呼びません。AIエージェントはコードの作成とレビューに使い、どこまで承認なしで進めてよいかは私が決めています。

2026年12月に配備したばかりで、承認なしで公開した実績はまだありません。同じ考え方をほかの定例業務にも広げられるか、これから確かめていきます。

## Contact

For inquiries about Minkoso and nonprofit technology collaborations: [support@mk-allright.org](mailto:support@mk-allright.org)
