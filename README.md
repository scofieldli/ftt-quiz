# CDC Final Theory 刷题（离线版）

6 套 × 50 题 = 300 题，英文原题，纯静态单文件，无需联网。

## 在线使用
打开：<https://scofieldli.github.io/ftt-quiz/> （手机/电脑均可）

## 离线使用
下载 `index.html`（或 `quiz.html`）后用浏览器打开即可，题库内嵌在文件里。

## 功能
- **开始练习**：逐题作答，即时显示对错
- **模拟考**：交卷后统一评分（新增「提前交卷」，不必答完 50 题）
- **提前交卷**：练习/考试模式任何时刻可交卷；有未答题时按钮会变成「再点一次确认交卷」（不用浏览器弹窗），4 秒内再点一次即交卷，未答题按错计入
- **只练错题**：Paper 1 / Paper 4 有上次错题记录
- 进度自动保存在浏览器 localStorage
- 键盘 A / B / C 选择答案

## 题库文件（data/）
- `Final-Theory-AllPapers-EN.md|csv`：300 题汇总（含答案）
- `Final-Theory-Paper{1,2,3,4,8,10}-EN.md`：分套卷
- `Final-Theory-Paper{1,4}-WRONG.md`：错题清单（48/50、46/50 两套）
