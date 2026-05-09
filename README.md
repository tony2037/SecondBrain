# SecondBrain

一個用 **Obsidian + Claude Code** 打造的個人第二大腦範本。Clone 之後,在資料夾裡開 Claude,它會自動幫你做完個性化部署 — 5 分鐘內就有一個屬於你自己的知識庫。

由 [@tony2037](https://github.com/tony2037) 設計,作為自己 vault 結構的可分享版本。

## 它是什麼

- **資料夾分工明確** — 讀書筆記、文章、靈感、工作、專案、會議、Web Clipper 素材、Canvas、可重用 Skills,各自有自己的位置與規則
- **Claude 知道規則** — 每個資料夾有 `instructions.md`,Claude 進入前會先讀,確保它按你的方式整理而不是按它自己的習慣
- **PDF → 結構化讀書筆記**內建 — `skills/pdf-to-notes/` 是一份完整工作流
- **個性化由 Claude 互動完成** — 不需要寫設定檔,首次開 Claude 它會問你幾個問題,自動把範本變成你的

## 快速部署

需求:
- macOS / Linux
- 已安裝 [Claude Code CLI](https://docs.claude.com/en/docs/claude-code)
- (選用)讀 PDF 需要 `brew install poppler`

部署:

```bash
git clone git@github.com:tony2037/SecondBrain.git my-vault
cd my-vault
claude
```

開 Claude 後隨便講一句話(例:「你好」),Claude 會偵測到 `context/profile.md` 還是 TEMPLATE,主動接手 onboarding,問你 5-7 個問題,把所有檔案個性化,完成後刪除自己的觸發區塊。

之後每次新 session 就會走正常流程,不會再觸發 onboarding。

## 結構一覽

```
my-vault/
├── CLAUDE.md                 # Claude 入口,讀檔順序與規則
├── .setup/onboarding.md      # 首次部署劇本(完成後不會再被觸發)
├── context/
│   ├── profile.md            # 你是誰、做什麼、目標
│   └── brand.md              # 寫作風格與語氣偏好
├── daily-notes/              # 每日 session log + 碎碎念
├── books/                    # PDF + 結構化讀書筆記
├── reading/                  # 文章/論文/影片筆記
├── ideas/                    # sparks → startup → dive
├── work/                     # 工作待辦、會議、學習
├── projects/                 # 個人/副業專案
├── clippings/                # Web Clipper 原始素材
├── canvas/                   # Obsidian Canvas 思維導圖
└── skills/                   # 可重用的 Claude 工作流
    └── pdf-to-notes/         # PDF → 讀書筆記
```

每個資料夾的 `instructions.md` 詳細定義了該資料夾的命名規則、檔案範本、AI 行為準則。

## 部署完成後做什麼

1. **打開 Obsidian**,把這個資料夾加成 Vault,自行設定 theme / plugins / hotkeys(範本不夾帶 `.obsidian/` 設定)
2. **開始用** — 把 PDF 丟進 `books/inbox/` 跟 Claude 說「整理這本書」是最快的試水溫方法
3. **每天結束 session 時**讓 Claude 寫 daily note,新 session 來時讀最近 3-7 天就能無縫接續

## 客製化

- **加新資料夾**:建資料夾 + 寫 `instructions.md`,並在 `CLAUDE.md` 的「資料夾地圖」加一行
- **加新 skill**:在 `skills/` 下建子資料夾,放 `SKILL.md`(frontmatter 要有 `name`、`description`、`when_to_use`)
- **改 brand voice**:直接編輯 `context/brand.md`,Claude 下次寫作前會自動讀取

## 設計哲學

- **漸進式披露** — Claude 不會一次掃完整個 vault,而是按需讀取對應 `instructions.md`
- **AI 是助手不是代寫** — 範本內建 daily-notes 流程鼓勵 human-in-the-loop
- **可擴充** — Skills 和資料夾規則隨使用累積,vault 跟著你長大

## 授權

範本本身採用 MIT。你的個人筆記內容理所當然不在版控範圍內(這個 repo 只放架構)。

---

問題或想交流可以開 issue 或 PR。Enjoy your second brain 🧠
