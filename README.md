# 📘 新概念英语 New Concept English Notes (NCE 1-4)

A structured, single-lesson PDF note collection for **New Concept English**, covering levels 1 to 4.  
一份针对《新概念英语》（1~4册）精心整理的结构化**单课独立 PDF** 笔记集合。

- 📗 **NCE 1**: [在线阅读入口](https://www.ncego.com/books/nce1)
- 📘 **NCE 2**: [在线阅读入口](https://www.ncego.com/books/nce2)
- 📙 **NCE 3**: [在线阅读入口](https://www.ncego.com/books/nce3)
- 📕 **NCE 4**: [在线阅读入口](https://www.ncego.com/books/nce4)

All notes are carefully crafted and optimized for learning, review, and printing.  
所有的笔记均经过精心编排与打印优化，非常适合日常学习、复习以及打印使用。

## Demo: How to use the notes
https://github.com/user-attachments/assets/3e06b461-51ce-42b2-a808-061a656a025f

<p align="center">
  <img src="demo.png" alt="笔记演示">
</p>

---

## 💡 小小说明

本人是一个待业在家的互联网从业者，非专业的程序员。之所以要折腾这个站，是因为看到太多劣质课程坑钱；自己作为一个中年被动学习者（这份笔记最初也是写来给自己孩子使用的），在英语学习路上走过太多的弯路。

《新概念英语》来华几十年以来，我甚至翻遍了整个互联网，都没有找到一份真正排版好用、打印友好的完整笔记。有的事情总需要有人来做，那个人是我又何尝不可呢？

经历多次内容迭代，非常感谢通过“错误举报”帮我纠正语法、单词与内容拼写错误的同学们！在未来，我相信这份笔记会越来越好，大家一起加油~

---

## 📢 About This Project 关于本项目

This is a **non-commercial, public-benefit project**. 纯属公益，绝对不收钱。

- Completely free 自由分享，永久免费
- No paid services 无任何付费陷阱或套路
- Suitable for self-learners and parents 适合自学自修，也适合家长辅导打印
- Regular updates and error corrections 发现错误随时迭代更新

> 💡 **小贴士**：有平板电脑的同学，配合 Apple Pencil 使用，你会发现新大陆的哟~

项目的官方网站（功能更多、排版更实时）：
👉 **[https://www.ncego.com/](https://www.ncego.com/)**

---

## 📂 Project Structure 项目结构

仓库根目录下包含了《新概念英语》第 1 至第 4 册的全套**单课独立 PDF 文件**（按课程顺序编排命名）：

- 文件命名格式如：`Lesson 1 Excuse me!.pdf` 等。
- 可直接按需下载单课，或克隆整个仓库到本地完整拥有。

---

## ✨ Features 特色

- **Vocabulary breakdown with phonetics**：详细的重点词汇与音标解析
- **Yes/No Question structure explanations**：清晰的句型结构与疑问句拆解
- **Grammar comparison tables**：直观的语法对比表格
- **Sentence transformation exercises**：句型转换与回译练习
- **Natural phonics introduction**：自然拼读与发音规律点拨
- **Dolch Basic Word List extension**：高频核心词汇扩展
- **Idioms and practice questions**：丰富的实用习语与拓展练习
- **Printable layout design**：专为 A4 打印深度优化的清爽版式

---

## 📖 Example Content 示例说明

以《新概念英语第一册》第一课为例：

- "Excuse me!" 的日常应用场景与语调解析
- 一般疑问句 (Yes/No Question) 结构：
  > Is this your pen?  
  > Yes, it is.
- 语法转换对比表：

  | Statement (陈述句) | Question (一般疑问句) | Answer (回答) |
  | :--- | :--- | :--- |
  | You are a student. | Are you a student? | Yes, I am. |

---

## ⚠️ Usage Notice 注意事项

This project:

- ❌ Does NOT provide physical printed copies（需要你自己打印了使用）
- ❌ Does NOT provide paid services（绝对**不要拿去卖钱**，但你可以任意地免费分享给身边需要的人）
- ✅ Allows free sharing for non-commercial use（笔记是我花了几年时间慢慢整理的，且用且珍惜，分享给你身边学习英语的人吧~）

If you find any errors, or want to get in touch:  
如果你在使用过程中发现任何错误，或者想与我进一步交流，欢迎通过邮箱联系我：

📧 **hibenba@gmail.com**

---

## 🌱 Philosophy 鸡汤

Learning English is a long-term accumulation process.  
学习英语是一个长期积累的过程。

**Focus. Persist. Improve daily.**  
**专注。坚持。每天进步一点点。**

See you at the top. 顶峰相见。

---

## 🛠️ Developer Guide & Automation (开发者与自动化导出)

仓库内置了开源导出脚本 `export_nce.py`，基于 Python 3 + Playwright 框架开发，方便开发者进行本地复现或二次开发。

### 1. 技术亮点
- **路由直达 (Route Optimization)**：直接调用网站专有的 `?pdf` 渲染视图（`/lessons/{id}?pdf`），自动剥离所有 UI 杂讯，仅保留最干净的笔记正文。
- **语义化命名 (H1 Sanitization)**：自动提取页面 `<h1>` 标签作为文件名，保留 `&` 及常用标点，防止数字粘连与非法字符报错。
- **并发与防频 (Rate Limiting)**：基于 `asyncio` 协程处理，内置请求缓冲与重定向安全拦截。

### 2. 使用方法

环境准备与依赖安装：

```bash
# 1. 创建并激活虚拟环境
python3 -m venv venv
source venv/bin/activate

# 2. 安装 Playwright 及浏览器内核
pip install playwright
playwright install chromium

# 3. 运行自动化导出脚本
python export_nce.py
