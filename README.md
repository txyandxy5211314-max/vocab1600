# 初中英语 1600 词 · 每日打卡

一个纯静态的单词背诵 + 每日打卡网站。不需要服务器、不需要数据库，推到 GitHub 打开 Pages 就能用，手机和电脑共用一个进度。

## 功能

- **单词卡**：按 Day 01—89 翻页，严格按人教 2024 版六册（七上 → 九下）的 Unit 顺序，每天 16 词（附录 24 词）
- **每词三行**：释义 + 常考搭配 + 教材原句；点单词可发音（浏览器自带语音）
- **已会 / 打星**：认识的勾「已会」直接跳过，不认识的打星进复习表
- **自测**：看中文写英文，自动判对错，错的自动标星（提示里的目标词会挖空，不漏答案）
- **每日打卡**：英语单词 8′ / 阅读 8′ / 复测 4′ / 小四门 15′ / 数学精读 20′，数学刷题 60′ 单列；连续天数 + 28 天热力图
- **复习页**：只出现打星的词，按 Day 分组
- **进度**：总进度、各册已会率
- **跨设备同步**：进度存到你仓库里的 `progress.json`，手机电脑共用

## 文件

```
index.html   页面（HTML + CSS + JS，单文件）
data.js      1600 词数据（word / 词性 / 中文 / 搭配 / 教材原句 / Day / 单元）
progress.json  首次同步后由网页自动创建
```

## 部署到 GitHub Pages

1. 新建仓库（例如 `vocab1600`，Public 或 Private 都行；Private 需要 Pages 付费套餐，建议 Public）
2. 把 `index.html`、`data.js` 上传到仓库根目录（网页 “Add file → Upload files” 也行）
3. 仓库 **Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root) → Save**
4. 等 1 分钟，访问 `https://<你的用户名>.github.io/vocab1600/`

## 打开跨设备同步（可选）

1. GitHub → Settings → Developer settings → **Personal access tokens → Fine-grained tokens → Generate new token**
2. Repository access 只选这个仓库；Permissions 给 **Contents: Read and write**
3. 打开网站 → 底部「设置」→ 填用户名、仓库名、分支（main）、粘贴 token → **保存并同步**
4. 之后换设备：填同样四项，会自动拉取并合并进度

> token 只保存在这台设备的浏览器 localStorage 里，不上传到任何第三方；介意的话可以只在本机用「导出/导入进度」。
> 同步规则是并集合并：已会、打星、每天的任务勾选都会保留，不会因为换设备丢进度。

## 数据说明

- 1600 词：与人教版初中英语词表一致，未做删减
- 顺序：按 2024 版六册教材的册次与 Unit 排列（教材未单列的 528 词放在 Day 68—89 附录）
- 搭配与原句：取自教材词表与课文；少数纯名词（如 brown、carrot）没有固定搭配，卡片会注明「只要认得意思」
