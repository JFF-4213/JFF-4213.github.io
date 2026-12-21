---
layout: post
title: 第 1 集：不用买显卡！用 Colab 免费跑你的第一个 AI
series: colab-local-ai
episode: 1
permalink: /colab-local-ai/ep01/
summary: 用 Google Colab 的免费显卡，一步一步跑起开源 AI 模型千问 3.5，全程复制贴上，不用会写程序。
youtube: ""
colab: colab-local-ai/files/ep01.ipynb
kit_title: 懒人包
kit_note: 下面每一步都整理成一个一键版笔记本。第一次建议跟着步骤一格一格做，之后想再用，直接打开这个，开好显卡按「全部运行」就行。
---

这一集会在 Google Colab 上跑起开源 AI 模型「千问 3.5」（90 亿参数版本），还会教你看懂它跑得快不快。每一步都是同一个动作：**复制代码 → 贴进 Colab → 按播放键**，不用会写程序，免费的显卡就够用。

> **先提醒一件事：** 模型跑在 Google 的服务器上，不是你自己的电脑。不要拿它处理公司机密或个人隐私资料。

## 你需要准备

- 一个 Google 账号
- 一台能上网的电脑，用浏览器就好，不用显卡

## 它是怎么运作的

整个系统只有三个零件：

| 零件 | 作用 |
| --- | --- |
| Colab | Google 的云端笔记本，可以免费借用显卡 |
| Ollama | 专门跑开源 AI 的工具，一行指令就能下载和启动模型 |
| 模型 | 这集用阿里巴巴的开源模型千问 3.5，90 亿参数版本 |

## 怎么把代码贴进 Colab

每个代码块右上角都有 **「复制」** 按钮。在 Colab 里：

1. 点上方的 **「+ 代码」**（英文界面是 **+ Code**），新增一格
2. 在格子里按 **Ctrl+V**（Mac 按 **⌘+V**）贴上
3. 按格子左边的 **播放键**（或按 **Shift+Enter**）运行

**每一格要等跑完再贴下一格**。格子左边的播放键停止转圈，就代表跑完了。

## 步骤 1：新建笔记本

打开 [colab.research.google.com](https://colab.research.google.com)，用你的 Google 账号登录，点 **新建笔记本**（New notebook）。

## 步骤 2：开启显卡

1. 点右上角 **「连接」旁边的小箭头 → 更改运行时类型**（Change runtime type）。也可以从上方菜单 **代码执行程序（Runtime）→ 更改运行时类型** 进去
2. 硬件加速器选 **T4 GPU**，按 **保存**

T4 有 16GB 显存，免费就能用。如果它说目前没有可用的显卡，代表现在太多人在用，晚一点再试就好。

接着贴上第一行代码，确认显卡有没有开好：

```python
!nvidia-smi
```

看到 `Tesla T4` 就成功了。

## 步骤 3：安装 Ollama

新增一格，贴上这两行，大约一分钟：

```python
!apt-get install -y -qq pciutils zstd > /dev/null
!curl -fsSL https://ollama.com/install.sh | sh
```

中间会出现很多英文，还有 `WARNING: systemd is not running` 的警告，不用理它。

## 步骤 4：启动 Ollama

再新增一格，让 Ollama 在背景开始运作：

```python
!OLLAMA_KEEP_ALIVE=-1 nohup ollama serve > ollama.log 2>&1 &
!sleep 5 && ollama --version
```

看到 `ollama version is …` 这样的版本号，就代表 Ollama 已经在运作了。

## 步骤 5：下载模型

模型大约 7GB，Colab 的网速很快，一两分钟就好：

```python
!ollama pull qwen3.5:9b
```

## 步骤 6：问它第一个问题

```python
!ollama run qwen3.5:9b "用三句话介绍你自己" --think=false --verbose
```

- **第一次会等比较久**，大约半分钟到一分钟，因为显卡要先准备好
- **再按一次播放键**，问同一个问题，这次几乎马上就会回答
- `--think=false` 是叫它不要先长篇「思考」，直接回答；思考模式有什么用，第 4 集会讲

想问别的问题，就把引号里的字换成你的问题。

## 步骤 7：看懂速度

回答下面会出现一串数字，看这三个就好：

| 数字 | 意思 | 参考 |
| --- | --- | --- |
| `eval rate` | 每秒生成几个字（token） | 大于 20 聊天就很顺；免费 T4 跑这个模型大约 30 |
| `prompt eval duration` | 读你的问题花的时间 | 第一次要几十秒，第二次不到 1 秒 |
| `load duration` | 把模型搬进显卡花的时间 | 第一次比较久，之后就很快 |

最后确认模型真的跑在显卡上：

```python
!ollama ps
```

`PROCESSOR` 那一栏显示 `100% GPU` 就对了。如果出现 CPU，代表模型太大放不下，第 2 集会教你怎么挑模型。

## 步骤 8：用完一定要关机

点上方菜单 **代码执行程序 → 断开连接并删除运行时**（Runtime → Disconnect and delete runtime）。

只关掉网页是不够的。免费版也有使用时间的上限，不关就白白浪费掉了。

下次想再用，不用再一格一格贴：打开页面最上面的 **懒人包**，开好显卡，按 **全部运行** 就行。

## 常见问题

| 遇到的情况 | 怎么办 |
| --- | --- |
| `nvidia-smi: command not found` | 没开到显卡。照步骤 2 重新选 T4，再 **断开连接并删除运行时**，重新连接 |
| 选不到 GPU、提示已达使用上限 | 免费额度暂时用完或太多人在用，晚一点或隔天再试 |
| `could not connect to ollama` | Ollama 没在运作。重新运行步骤 4 那一格 |
| 第一次提问要等很久 | 显卡第一次运行要先准备，再问一次就会很快 |
| 回答前出现一大段英文 | 那是模型的「思考」，加上 `--think=false` 就会直接回答 |
| 断开连接后再回来，指令都失效 | 运行时删除后一切会重置，要从步骤 3 重新开始，或直接用懒人包 |

下一集会教你换模型，看看免费的 16GB 显卡最多能跑多大的 AI。
