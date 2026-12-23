# Chihiro Hamazaki (Hama) · 濱崎 千尋

I manage network and IT infrastructure projects in Osaka, Japan, from proposal and design review through delivery. I am also representative director of [Minkoso](https://www.mk-allright.org/about.html), a nonprofit that supports families in Osaka.

I moved into IT in 2022 from construction site management. In both fields I have worked on systems that must stay in service. Before I automate anything, I decide who approves what, what makes the automation stop, and how to recover from a failure.

[日本語](#日本語)

## Current work

- The publishing system behind the [Minkoso website](https://www.mk-allright.org/news.html). Events are entered in a shared calendar, and the site is updated from it under the approval rules below.
- An AI operations platform that handles routine work for me and the nonprofit, running on Azure since July 2026. Claude Code and Codex write and maintain the code. I set the limits and decide what they may do without asking. It is a personal project, separate from my employer.

## Rules for the AI agents

- They never receive the passwords or tokens for my mail and calendar. A separate service holds those and accepts only the operations on its list.
- They can draft an email or an invitation, but it is sent only after I approve that exact version.
- Code they change unattended is reviewed by a different model before it is merged.
- If an unattended change touches the review or approval code itself, it is stopped and handed to me.

## Approval rules for the website

| Change in the calendar | What happens |
| --- | --- |
| Recurring sessions I have cleared in advance | Published after an automatic check |
| A session someone has marked as cancelled | Published after an automatic check |
| One-off events | I approve each one |
| Monthly schedule | I approve it once a month |
| Conflicting sources, or a time that looks wrong | Nothing is published, and I am notified |

A general version of these rules is available as a template: [agent-approval-template](https://github.com/minkoso/agent-approval-template).

The first update published without my approval, a change of venue, went live on December 22, 2026. The monthly schedule has not yet been through a full cycle.

## What I have learned so far

- Between mid-November and December 1, I gave nine approvals for software updates. None of them changed the outcome. When an update failed, automated checks caught it and restored the previous version. The two defects I did find were in the approval mechanism itself, and both were fixed the same day. That is where I now concentrate my review.
- One change the agents proposed cut my alerts about email that needs action from about three a day to one, and no deadline alert has gone out late. Few of their other improvements have measurably reduced my workload so far.

<details>
<summary>Engineering notes: checks before publishing, approval status, and stalled agents</summary>

When a website change needs no approval, the system rebuilds it from the source data just before publishing and compares every file with the version about to go out. The result is written back to the calendar entry, where whoever added the event can check it. This process runs on fixed rules and does not call an AI model.

During our [site relaunch](https://www.mk-allright.org/news-2026-12-15-website-renewal.html), the interface reported an error after an approval had already succeeded. Approval status is now tracked separately from publishing progress, and interrupted jobs are recovered.

After a network interruption, an AI agent can be left waiting for input while its process is still running, and a process check alone does not detect this. A recovery path now identifies the interrupted work and resumes the same session. It has passed a simulated connection failure and has not yet been needed in normal operation.

</details>

## 日本語

大阪で、ネットワークをはじめとするITインフラのプロジェクトマネージャーを務めています。提案や設計レビューも担当します。2022年に、建設の施工管理から異業界のITインフラ分野へ転職しました。大阪・枚方で子育てを支援するNPO法人「[みんなの子育てAll Right](https://www.mk-allright.org/about.html)」（みんこそ）の代表理事も兼ねています。

施工管理でもITインフラでも、停止が許されないシステムを扱ってきました。自動化に取り組むときも、誰が何を承認するか、自動処理をどの条件で止めるか、失敗からどう復旧するかを決めてから実装に入ります。

### 現在の取り組み

- みんこその[公式サイト](https://www.mk-allright.org/news.html)を更新する仕組み。担当者が共有カレンダーに予定を登録すると、下の承認ルールに沿ってサイトに反映されます。
- 個人の用務とNPOの事務を支えるAI運用基盤。2026年7月からAzure上で運用しています。コードの作成と保守はClaude CodeとCodexが行い、任せる範囲と制限は私が決めています。勤務先の業務とは関係のない、個人の取り組みです。

### AIエージェントの運用ルール

- メールやカレンダーの認証情報は、AIに渡しません。別のサービスが管理し、許可した操作だけを受け付けます。
- メールと招待は、AIが下書きまで作成します。送信するのは、私が内容を確認して承認した版だけです。
- 人が立ち会わずにAIが変更したコードは、別のモデルがレビューしてから統合します。
- レビューや承認の仕組みそのものに関わる変更は、自動では進めず、私の判断に回します。

### 公式サイトの承認ルール

| カレンダーの変更 | 扱い |
| --- | --- |
| 事前に認めた定例の活動 | 自動で照合して公開 |
| 登録者が中止と記した活動 | 自動で照合して公開 |
| 単発のイベント | 1件ずつ私が承認 |
| 月間予定表 | 月に1回、私が承認 |
| 情報源の食い違い、不自然な時刻 | 公開せず、私へ通知 |

この承認ルールを汎用化したひな形を、[agent-approval-template](https://github.com/minkoso/agent-approval-template)で公開しています。

個別の承認を経ずに公開した最初の例は、2026年12月22日の会場の変更です。月間予定表の運用は、まだ一巡していません。

### 運用して分かったこと

- 11月中旬から12月1日までに、ソフトウェアの更新を9回承認しました。私の承認で結果が変わったことは一度もなく、更新の失敗を見つけて前の版に戻したのは自動の検査でした。私が見つけた欠陥は2件で、どちらも承認の仕組み自体にあり、その日のうちに修正しました。現在は、この仕組みの確認に重点を置いています。
- AIの提案を採用した結果、対応が必要なメールの通知は1日約3回から約1回に減りました。期限の通知が遅れた例もありません。ほかの改善では、負担の減少を数字で確認できたものはまだ少数です。

## Contact · お問い合わせ

Inquiries about Minkoso and nonprofit technology collaborations are welcome at [support@mk-allright.org](mailto:support@mk-allright.org).

みんこその活動、NPOでのIT活用に関するご連絡は、上記のメールアドレスへお願いします。
