# Chihiro Hamazaki (Hama) · 濱崎 千尋

I manage IT infrastructure projects and lead [Minkoso](https://www.mk-allright.org/about.html), a nonprofit supporting families in Osaka, Japan. I build tools that help small teams run their services with AI agents.

One question guides my work: **If an automated task stops halfway through, how will we know what actually happened?**

## Publishing updates at Minkoso

Families use our [website](https://www.mk-allright.org/) to find activities and learn how to join. I led the [site relaunch](https://www.mk-allright.org/news-2026-12-15-website-renewal.html) and built the workflow we use to publish updates.

- **Approval.** A person reviews the proposed change and decides whether to publish it.
- **Delivery.** GitHub Actions deploys approved changes to Azure Static Web Apps.
- **Verification.** We check the live pages. During the rollout, we caught a case where the interface reported an error after approval had already succeeded. I corrected the status display and added recovery for interrupted publishing jobs.

<details>
<summary>Engineering note · How I check whether an AI agent has finished</summary>

An agent can still be running after a network interruption leaves it waiting for input. A process check alone misses that failure.

In my own automation environment, I built a recovery path that detects interrupted work and resumes the same session. I tested it by simulating a connection failure and checking that the expected result arrived. I also use a separate review step for code changes and keep consequential decisions with a person.

</details>

## 日本語

ITインフラの提案・設計レビュー・プロジェクト管理に携わり、大阪・枚方のNPO法人「みんなの子育てAll Right」で代表理事を務めています。

みんこその公式サイトでは、担当者が内容を承認した後、公開と確認をどこまで自動化できるかに取り組みました。承認済みなのに画面にはエラーが出る事象をきっかけに、承認の成否と公開処理の進み具合を切り分け、途中で止まった処理を復旧できるようにしました。

個人でも、AIエージェントが作業を終えたかを検証し、通信が途切れたときに同じ作業を再開できる仕組みを開発しています。少人数の現場で、誰が判断し、何を確かめれば安心して次に進めるかを大切にしています。

## Contact

For inquiries about Minkoso and nonprofit technology collaborations: [support@mk-allright.org](mailto:support@mk-allright.org)
