# Modern LaTeX Resume (ZH) | 现代中文 LaTeX 简历模板

一份基于 `tcolorbox` 构建的现代、模块化、商务风中文 LaTeX 个人简历模板。

![简历预览](./preview.png) *(注：请将生成的简历截图命名为 preview.png 传到仓库中替换此文字)*

## ✨ 核心特性 (Features)

与传统的 LaTeX 简历模板相比，本项目解决了几个常见的排版痛点：

*   🎨 **红白蓝商务配色**：严谨的“海军深蓝 + 纯白底色 + 典雅深红”点缀，适合大部分职场/学术场景。
*   📏 **完美的等高双栏**：利用 `tcbraster` 宏包，彻底告别传统 `minipage` 导致的左右框高度不一致问题。
*   ✂️ **无缝全宽标题**：使用“出血线裁切”法，顶部深蓝横幅 100% 贴死物理边缘，**彻底消灭白边**。
*   📄 **自动跨页支持**：底层引入 `breakable` 属性，长实习经历或项目经验会自动且丝滑地跨入第二页。
*   🇨🇳 **原生中文支持**：基于 `ctexart` 文档类，无需复杂的字体配置。

## 🚀 如何使用 (Usage)

### 方法一：使用 Overleaf (强烈推荐，免配环境)
1. 在 [Overleaf](https://www.overleaf.com/) 中新建一个 Blank Project。
2. 将 `resume.tex` 的代码全选复制粘贴进去。
3. 点击左上角 Menu，将 **Compiler** 设置为 **XeLaTeX**。
4. 编译即可查看效果。

### 方法二：本地编译 (VS Code / TeXstudio)
1. 确保已安装完整的 TeX Live 或 MiKTeX。
2. 使用 **XeLaTeX** 引擎进行编译。
3. ⚠️ **核心提醒**：由于使用了网格计算与绝对定位技术，**请务必连续点击两次“编译”**，左右两栏才会等高对齐！

## 🛠️ 如何修改 (Customization)

*   **修改个人照片**：
    在代码的 `个人信息` 模块中，取消注释 `\includegraphics...` 那一行，并将 `your_photo.jpg` 替换为你自己的照片文件名（建议比例 3:4）。并删除掉下方用于占位的 `\rule` 代码。
*   **修改主题颜色**：
    在代码顶部的 `\definecolor` 区域，直接修改 RGB 数值即可全局更换“主题色”、“点缀色”和“底色”。
*   **更换小图标**：
    模板使用了 `fontawesome5`，你可以前往 [FontAwesome 官网](https://fontawesome.com/) 搜索并替换对应的图标命令（如 `\faGithub`）。
