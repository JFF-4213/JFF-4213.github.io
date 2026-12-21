# JFF AI 教学网站

网站网址：https://jff-4213.github.io

这个仓库就是整个网站。放上来的文件会自动变成网页，几分钟后生效。

## 文件放在哪里

| 位置 | 内容 |
| --- | --- |
| `_posts/` | 每一集的图文教学，一集一个文件 |
| `_data/series.yml` | 系列清单，以及每个系列预计有哪几集 |
| `colab-local-ai/` | 「用 Colab 免费跑本地 AI」系列的页面和素材 |
| `colab-local-ai/files/` | 每一集专用的 notebook（`ep01.ipynb`、`ep02.ipynb`…），以及完整版 `colab-local-ai.ipynb` |
| `colab-local-ai/chat/` | 聊天测试台网页 |
| `assets/` | 网站样式和机器人图片 |

## 新增一集的方法

1. 打开 `_posts/` 资料夹，点开上一集的文件，例如 `2026-12-20-colab-local-ai-ep01.md`
2. 复制全部内容
3. 回到 `_posts/`，点 **Add file → Create new file**
4. 文件名照这个格式：`日期-系列代号-ep集数.md`，例如 `2027-01-05-colab-local-ai-ep02.md`
5. 贴上内容，改最上面 `---` 之间的这几行：
   - `title`：这一集的标题
   - `episode`：集数，填数字
   - `permalink`：网址，例如 `/colab-local-ai/ep02/`
   - `summary`：一句话介绍
   - `colab`：这一集的 notebook，例如 `colab-local-ai/files/ep02.ipynb`
   - `youtube`：影片上传后，填影片 ID（YouTube 网址 `watch?v=` 后面那一串）；还没上传就留 `""`
6. 把下面的正文换成这一集的教学内容
7. 按 **Commit changes**

首页、系列页、上一集／下一集的按钮都会自动更新。

## 影片上传后补上影片

打开那一集的文件，点右上角的铅笔图示编辑，把 `youtube: ""` 改成例如 `youtube: "abc123XYZ"`，再按 **Commit changes**。

## 更新 notebook 或聊天测试台

进入 `colab-local-ai/files/` 或 `colab-local-ai/chat/`，点 **Add file → Upload files**，上传同名的新文件覆盖旧的。文件名要保持一样，网站上的链接才不会断。

## 开新系列

1. 在 `_data/series.yml` 照格式加一组新系列，`id` 用英文和横线，例如 `ai-search`
2. 复制 `colab-local-ai/index.html`，放到新资料夹，例如 `ai-search/index.html`，把里面的 `series: colab-local-ai` 改成新的 `id`，链接到素材的部分也一起改
3. 新系列的每一集，文件最上面写 `series: ai-search`

## 注意

- 这个仓库是公开的，**不要上传 API key、密码、Colab 隧道网址或个人资料**
- 删除的文件在修改记录里还看得到，上传前先检查
