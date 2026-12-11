# Q-style AI-Generated Custom Icons for iOS

运用 AI 生图能力，将任意 App 图标转化为画风统一的 Q 版二次元大头图标，用于 DIY iOS 自定义桌面。

Use AI image generation to create custom icons for the iOS system

> **核心思路**：固定角色模板与构图比例（白发、呆毛、极简五官、左下角探头、右上角大面积纯色留白），仅根据目标 App 自动替换品牌配色、眼睛/挑染颜色以及 Q 版小发饰，从而让整套 iOS 主屏幕图标保持高度一致的视觉风格。

## 示例效果与过程

示例图片待上传。

<!--
### 输入素材（图 1 & 图 2）

<p align="center">
  <img src="images/01.jpg" width="23%" alt="哔哩哔哩（浅蓝色）">
  <img src="images/02.jpg" width="23%" alt="微信">
</p>

### 生成过程

<p align="center">
  <img src="images/03.jpg" width="23%" alt="美团（袋鼠发夹）">
  <img src="images/04.jpg" width="23%" alt="GitHub">
  <img src="images/05.jpg" width="23%" alt="哔哩哔哩（浅粉色）">
  <img src="images/06.jpg" width="23%" alt="网易云音乐">
</p>

### 最终效果

<p align="center">
  <img src="images/07.jpg" width="23%" alt="美团（骑手发夹）">
  <img src="images/08.jpg" width="23%" alt="5E 对战平台">
  <img src="images/09.jpg" width="23%" alt="红色电竞图标">
  <img src="images/10.jpg" width="23%" alt="薄荷绿圆环图标">
</p>
<p align="center">
  <img src="images/11.jpg" width="23%" alt="藏蓝色圆环图标">
  <img src="images/12.jpg" width="23%" alt="抖音">
  <img src="images/13.jpg" width="23%" alt="淘宝">
  <img src="images/14.jpg" width="23%" alt="小黑盒">
</p>
<p align="center">
  <img src="images/15.jpg" width="23%" alt="黑底眨眼图标">
  <img src="images/16.jpg" width="23%" alt="哔哩哔哩（玫粉色）">
  <img src="images/17.jpg" width="23%" alt="紫色火箭图标">
  <img src="images/18.jpg" width="23%" alt="蓝色 A 字图标">
</p>

-->

## 文件说明

| 文件 | 说明 |
| :--- | :--- |
| [提示词.md](./提示词.md) | 完整的结构化 AI 生图提示词模板，使用时直接复制全文 |
| [原帖全文.md](./原帖全文.md) | 分享原帖的前言说明与完整提示词 |
| [LICENSE.md](./LICENSE.md) | PolyForm Noncommercial License 1.0.0 非商业许可协议 |

## 推荐工具

- **AI 生图工具**：需要支持**多图参考（同时上传两张图）**且具备较强中文长提示词遵循能力的多模态生图工具，例如 **Gemini**、**ChatGPT (GPT Image)**、**即梦 AI** 等。
- **iOS 图标替换**：使用 iOS 系统自带的 **「快捷指令」（Shortcuts）** 即可将生成的图片设置为桌面应用图标。

## 需要准备的文件

开始前，针对要制作的 App 准备以下内容：

1. **应用 ID（App 名称）**：目标应用的准确名称，填入提示词开头的 `应用 ID：` 处。
2. **图 1（应用图标）**：目标 App 的高清原版图标（PNG/JPG），用于提取品牌主色、辅助色和 Logo 视觉元素。
3. **图 2（输出参考图）**：用于锁定构图比例与画风的基准模板图。建议使用 **哔哩哔哩拟人图标**，实测效果较好。  
   *(注：本仓库未附带参考图原图，请自行准备并固定使用同一张图 2，以保证整套图标风格统一。)*

## 使用方法

1. 打开 [提示词.md](./提示词.md) 并复制全部内容。
2. 在提示词顶部的 `输入信息` 中，填好 **`应用 ID：`**（目标 App 名称）。
3. 在 AI 生图工具中**按顺序上传两张参考图**：
   - **图 1**：目标 App 原版图标
   - **图 2**：输出参考图
4. 发送提示词生成图标。如果生成效果偏离预期，可按提示词中的三层规则自行微调：
   - **构图与画风（由图 2 决定）**：左下角大比例探头、右上角纯色留白、无黑边 Q 版平涂。
   - **品牌识别（由图 1 与应用 ID 决定）**：主色映射到眼睛、少量挑染与背景，品牌符号转化为小巧发饰而非生硬贴 Logo。
   - **角色底板（固定模板）**：白色/近白色蓬松头发、呆毛、浅肤色、淡粉腮红、无鼻无嘴的极简五官。
5. 保存满意的成品图到 iPhone 相册，通过 **快捷指令 → 新建「打开 App」→ 添加到主屏幕** 即可替换桌面图标。

## License

本项目采用 [PolyForm Noncommercial License 1.0.0](./LICENSE.md) 协议开源，仅限个人学习与非商业用途，请勿用于商业售卖或付费分发。
