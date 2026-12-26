# Product copy and examples

Give each line a job in the current task. Use the audience's vocabulary, name actions by their outcome, and keep terms consistent across screens. Ground claims and state messages in actual behavior.

Keep prompts and design rationale out of product copy, including in prototypes. Mention implementation details when they matter to the audience, as in a developer tool or design tutorial.

Check labels, hints, tooltips, messages, and accessible names in context across affected languages. Cut repetition while preserving meaning, accessibility, and guidance about requirements, costs, permissions, consequences, and recovery. In copy reviews, quote the phrase at issue and suggest a replacement or deletion.

| Builder's requirement | Unhelpful text on screen | Better treatment |
| --- | --- | --- |
| Keep the interface compact and responsive | “高信息密度 · 响应式布局” | Let the layout show it. Omit the badge. |
| Reveal advanced options progressively | “采用渐进式披露，降低认知负担” | An “高级设置” disclosure that opens the actual options. |
| Support filtering and sorting | “支持多维筛选与排序的数据表格” | Useful filters and sortable column headers. |
| Store data in the browser | “采用 localStorage 本地存储架构” | “保存在此浏览器中”, if location affects the user's expectations. |
| Allow retry after a save failure | “完善的错误恢复机制” | “保存失败，请重试” and a working retry action. |

## Sources

Original research notes from 2026-11-05.

- [Anthropic frontend-design](https://github.com/anthropics/skills/blob/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f/skills/frontend-design/SKILL.md) informed visual direction and typography.
- [Frontend guidance](https://developers.openai.com/api/docs/guides/frontend-prompt) informed control choices, layout stability, and preview delivery.
- [Impeccable: clarify](https://impeccable.style/docs/clarify/) informed action labels and recovery messages.
- [Developer discussion: auditing 92 screens](https://www.reddit.com/r/SideProject/comments/1x4p7k6/we_had_claude_audit_all_92_screens_of_our_app_for/) describes one author's approach to reviewing specific wording.
- [OJO: UI anti-patterns](https://github.com/touchine-ojo/OJO-Design-Skills/blob/main/skills/app-ui-ux-best-practices/references/anti-patterns.md) illustrates how design instructions can leak into product labels.
