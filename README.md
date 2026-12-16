# Good Inside 中文版（本地复刻站）

对 https://www.goodinside.com/ 的中文本地化复刻。完整保留原站的页面结构、样式与图片资源，将所有可见英文文案翻译为中文。

## 本地访问

在项目目录执行：

```bash
python -m http.server 9123 --bind 127.0.0.1
```

然后浏览器打开：**http://127.0.0.1:9123/index.html**

> 若 9123 端口被占用，换一个端口即可（如 8080）。

## 页面清单（26 个）

| 页面 | 文件 | 对应原站 |
|---|---|---|
| 首页 | index.html | / |
| 婴儿版 | baby.html | /lp/baby |
| 婴儿睡眠 | baby-sleep.html | /lp/baby-sleep |
| 婴儿喂养 | baby-feed.html | /lp/baby-feed-1 |
| 2-10 岁育儿 | core.html | /lp/core |
| 青少年育儿 | teen.html | /lp/teen-parenting |
| 新手引导 | quiz.html | /welcome/quiz/gigi-intro |
| 深度感受型孩子 101 | workshop-dfk.html | /lp/deeply-feeling-kids-program-2 |
| 行为改变界限工作坊 | workshop-boundaries.html | /lp/boundaries-for-behavior-change |
| 会员 | membership.html | /membership |
| 结账 | checkout.html | /welcome/checkout |
| 登录 / 注册 / 忘记密码 | login.html / register.html / forgot-password.html | /login /register /forgot-password |
| 工作坊 / 播客 / 评价 | workshops.html / podcast.html / reviews.html | /workshops /podcast /reviews |
| 下载应用 / 一对一辅导 | download-app.html / parent-coaching.html | /download-app /parent-coaching |
| 课程 / 面向机构 / 面向员工 | program.html / organization.html / employee.html | /program /organization-engagement /employee |
| 打破循环 / 条款 / 无障碍 / 搜索 | better.html / terms.html / accessibility.html / search.html | /better /terms /accessibility /search |

## 说明

- **视觉**：沿用原站 Tailwind CSS 与 Builder.io 内联样式，主色 `#FACD06`，字体 Montserrat + 中文回退。
- **图片**：168 张图片已下载至 `assets/img/` 本地化，不依赖外网。
- **字体**：Montserrat 通过 Google Fonts 加载（离线时自动回退到系统中文字体，不影响排版）。
- **链接**：站内导航、页脚、CTA 均已映射到本地页面，点击不会 404。
- **局限**：原站部分内容由 JavaScript 动态渲染（如登录态、支付流程、聊天机器人）；此为静态复刻，交互类功能保留界面但不接后端。图片内嵌的英文文字无法翻译。
