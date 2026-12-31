# LedgeMemo beta test guide · 内测指南

Thank you for testing LedgeMemo. Total commitment: ~10 minutes on day one, three days of real use, and a five-minute feedback form at the end.

## Day 0 — guided tasks (~10 minutes)

1. Download the portable ZIP from Releases and verify the SHA-256 checksum.
2. Extract to a fixed folder and run the app. It is unsigned, so SmartScreen will prompt: **More info → Run anyway**.
3. Press `Ctrl+Alt+N`, create a note, and type a short code-like text (e.g. a fake verification code).
4. Drag the note to a screen edge so it collapses into the preview strip. Hover to peek at it.
5. Copy some text anywhere, then press `Ctrl+Alt+V` to capture it into a note.
6. On the last line of a note, type `@` and set a reminder 30 minutes ahead.
7. Watch a fullscreen video or play a game, and sweep the mouse past the screen edge a few times. Note any false triggers.

## Days 1–3 — real use

Use LedgeMemo for real temporary notes. Keep a rough count of three events:

- **False triggers** — the note appeared when you did not want it.
- **Missed captures** — you wanted to note something but did not reach for LedgeMemo. Why?
- **Reminder misreads** — a code, phone number or amount was treated as a time, or a reminder did not fire.

## Day 3 — feedback form (5 minutes)

Open a **Beta feedback** issue in this repository and answer the template questions. Testers who complete the beta (three days of use plus this form, or a reproducible bug report) receive the premium version free at Microsoft Store launch via a single-use promotional code. Leave an email or GitHub handle we can send the code to — only if you are comfortable sharing it in the issue; otherwise say so and we will arrange another way.

## Safety notes

- Beta build is unsigned; verify the SHA-256 before running.
- Notes are stored locally as plain text. Do not store passwords or other secrets.
- Reminder sounds are temporary placeholders in the beta.

---

## 中文简版

感谢参与边笺 · LedgeMemo 内测。总投入：第 1 天约 10 分钟任务清单 + 3 天真实使用 + 最后 5 分钟反馈表。

- **Day 0**：从 Releases 下载便携版并核对 SHA-256；解压运行（未签名，SmartScreen 点「更多信息 → 仍要运行」）；`Ctrl+Alt+N` 新建记一段验证码式短文本；拖到屏幕边缘收起、悬停预览；复制一段文字后 `Ctrl+Alt+V` 捕获；末行输入 `@` 设 30 分钟后提醒；全屏视频/游戏时甩鼠标过边缘，看误触。
- **Day 1–3**：真实使用，粗记三类事件次数：误触弹出、想记却没用它、提醒误解析/漏提醒。
- **Day 3**：在本仓库开一个 Beta feedback issue 回答模板问题。有效完成内测（用满 3 天 + 反馈表，或可复现 bug 报告）的用户，正式版上架 Microsoft Store 后免费获得高级版单次兑换码。
- 数据本地明文存储，请勿记录密码等敏感信息；提醒音效为临时占位。
