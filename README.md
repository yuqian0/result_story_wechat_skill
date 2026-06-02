# 结果故事型公众号文章 Skill

这是一个可上传 GitHub 的公众号写作 + 排版 Skill。

它可以把原始文案、朋友圈内容、直播复盘、项目案例、商家案例、学员案例，改写成“结果故事型公众号长文”，并生成可直接预览的手机端 HTML/CSS/JS 排版稿。

## 核心风格

不是写成“知识课件”，也不是“老师教育用户”，而是写成：

> 我做了一个项目 → 遇到了一个问题 → 做了哪些调整 → 拿到了什么反馈 → 最后复盘出一个判断。

## 文件结构

```txt
result_story_wechat_skill/
├── SKILL.md                         # Skill 主说明文件
├── README.md                        # GitHub 仓库说明
├── templates/
│   └── result_story_wechat_template.html
├── examples/
│   ├── example_input.md
│   ├── example_article_data.json
│   └── example_output_outline.md
├── prompts/
│   └── trigger_prompt.md
└── .gitignore
```

## 如何使用

对 AI 说：

```txt
启动结果故事型公众号 Skill。
我下面给你一段文案，请你帮我改成公众号长文，并直接输出可预览的 HTML/CSS/JS 排版稿。
```

或者：

```txt
按这个 Skill 改，直接给我排版 HTML。
```

## 输出内容

每次输出应包含：

1. 公众号标题备选
2. 完整公众号正文
3. 导语框
4. Part 分段
5. 绿色重点句/金句
6. 图片插入位置
7. 每张图片的标题与画面建议
8. 中间轻转化
9. 结尾 CTA
10. 可直接预览的 HTML/CSS/JS 排版代码

## 排版模板

模板在：

```txt
templates/result_story_wechat_template.html
```

打开后可以直接在浏览器里预览手机端公众号长文效果。

## 文章核心结构

```txt
标题：结果型标题
导语框：讲清楚这篇文章的真实项目和转折
Part 1：我为什么开始注意到这个问题
Part 2：我一开始以为问题在哪里
Part 3：真正拆完后，我发现问题不是这个
Part 4：我做了哪些调整
Part 5：第一轮反馈出来后，结果给了我们什么信号
Part 6：这件事让我重新确认了什么
```

## 图片结构

```txt
图1：结果/冲突图
图2：过程图
图3：转折图
图4：调整图
图5：结果图
图6：复盘图
```

## 上传 GitHub

```bash
git init
git add .
git commit -m "Add result story WeChat article skill"
git branch -M main
git remote add origin <你的 GitHub 仓库地址>
git push -u origin main
```

