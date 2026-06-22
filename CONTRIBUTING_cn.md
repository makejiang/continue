# Continue 贡献指南

## 目录

- [为 Continue 做贡献](#为-continue-做贡献)
  - [目录](#目录)
- [❤️ 贡献方式](#️-贡献方式)
  - [👋 Continue 贡献灵感](#-continue-贡献灵感)
  - [🐛 报告 Bug](#-报告-bug)
  - [✨ 提出改进建议](#-提出改进建议)
  - [📖 更新 / 改进文档](#-更新--改进文档)
    - [在本地运行文档服务器](#在本地运行文档服务器)
      - [方式 1：NPM 脚本](#方式-1npm-脚本)
      - [方式 2：VS Code 任务](#方式-2vs-code-任务)
  - [🧑‍💻 参与代码贡献](#-参与代码贡献)
    - [环境配置](#环境配置)
      - [前置要求](#前置要求)
      - [Fork Continue 仓库](#fork-continue-仓库)
      - [VS Code](#vs-code)
        - [调试](#调试)
      - [JetBrains](#jetbrains)
    - [我们的 Git 工作流](#我们的-git-工作流)
    - [开发流程](#开发流程)
    - [格式化](#格式化)
    - [主题颜色](#主题颜色)
    - [测试](#测试)
    - [代码审查流程](#代码审查流程)
    - [获取帮助](#获取帮助)
  - [贡献新的 LLM 提供方 / 模型](#贡献新的-llm-提供方--模型)
    - [添加 LLM 提供方](#添加-llm-提供方)
    - [添加模型](#添加模型)
  - [📐 Continue 架构](#-continue-架构)
    - [Continue VS Code 扩展](#continue-vs-code-扩展)
    - [Continue JetBrains 扩展](#continue-jetbrains-扩展)
  - [贡献者许可协议（CLA）](#贡献者许可协议cla)

# ❤️ 贡献方式

## 👋 Continue 贡献灵感

[这个 GitHub 项目看板](https://github.com/orgs/continuedev/projects/2)列出了你可以为 Continue 贡献的想法。这些并不是唯一的方式，但如果你是项目新手，这是一个很好的起点。你也可以浏览[适合新手的 issue](https://github.com/continuedev/continue/issues?q=is:issue%20state:open%20label:good-first-issue)。

## 🐛 报告 Bug

如果你发现了 bug，请[创建一个 issue](https://github.com/continuedev/continue/issues)来报告它！一份好的 bug 报告应包含：

- Bug 的描述
- 复现步骤
- 你期望发生的结果
- 实际发生了什么
- 截图或视频

## ✨ 提出改进建议

Continue 正在快速增加新功能，我们很乐意听到你认为哪些功能最重要。提出改进建议的最佳方式有：

- 创建 issue

  - 先检查是否已有类似提案
  - 如果没有，请[创建一个 issue](https://github.com/continuedev/continue/issues)
  - 请尽可能详细描述这个改进建议，以及它为什么有用

- 加入 [GitHub Discussions](https://github.com/continuedev/continue/discussions) 并告诉我们你的想法

## 📖 更新 / 改进文档

Continue 一直在持续改进，但如果某个功能没有体现在文档中，那就还不算完整！如果你发现某些内容过时或缺失，可以点击 [docs.continue.dev](https://docs.continue.dev) 页面底部的 “Edit this page” 来帮忙修改。

### 在本地运行文档服务器

你可以用以下任一方式在本地运行文档服务器：

#### 方式 1：NPM 脚本

1. 打开终端并进入项目的 `docs` 子目录。你会看到 `favicon.png` 文件，这说明你来对地方了。

2. 运行以下命令安装文档服务器所需依赖：

   ```bash
   npm install
   ```

3. 运行以下命令启动文档服务器：

   ```bash
   npm run dev
   ```

#### 方式 2：VS Code 任务

1. 在项目根目录打开 VS Code。

2. 打开 VS Code 命令面板（`cmd/ctrl+shift+p`），然后选择 `Tasks: Run Task`。

3. 找到 `docs:start` 任务并选择它。

这将启动一个本地服务器，你可以在默认浏览器中查看渲染后的文档，通常可通过 `http://localhost:3000` 访问。

## 🧑‍💻 参与代码贡献

我们欢迎不同经验水平的开发者参与贡献——无论你是第一次参与开源，还是经验丰富的维护者。虽然我们努力保持高标准的可靠性和可维护性，但我们的目标仍然是让整个流程尽可能友好、直接。

### 环境配置

#### 前置要求

你需要安装 Node.js 20.20.1（LTS）或更高版本。你可以从 [nodejs.org](https://nodejs.org/en/download) 获取；如果你使用的是 NVM（Node Version Manager），可以在项目根目录运行以下命令来切换到正确版本：

```bash
nvm use
```

然后，全局安装 Vite：

```bash
npm i -g vite
```

#### Fork Continue 仓库

1. 前往 [Continue GitHub 仓库](https://github.com/continuedev/continue)，Fork 到你的 GitHub 账号下。

2. 将你 Fork 后的仓库克隆到本地。使用：`git clone https://github.com/YOUR_USERNAME/continue.git`

3. 进入克隆后的目录，并确保你在 main 分支上。从那里创建你的功能/修复分支，例如：

   ```bash
   git checkout -b 123-my-feature-branch
   ```

4. 将你的 Pull Request 提交到 main 分支。

#### VS Code

1. 打开 VS Code 命令面板（`cmd/ctrl+shift+p`），选择 `Tasks: Run Task`，然后选择 `install-all-dependencies`

2. 开始调试：

   1. 切换到 Run and Debug 视图
   2. 在下拉菜单中选择 `Launch extension`
   3. 点击播放按钮
   4. 这会以调试模式启动扩展，并打开一个新的 VS Code 窗口，且该扩展会被安装其中
      1. 新打开的 VS Code 窗口称为 _Host VS Code_
      2. 你开始调试的那个窗口称为 _Main VS Code_

3. 要打包扩展，请在 `extensions/vscode` 目录中运行 `npm run package`，选择 `Tasks: Run Task`，然后选择 `vscode-extension:package`。这会生成 `extensions/vscode/build/continue-{VERSION}.vsix`，你可以右键点击并选择 “Install Extension VSIX” 来安装它。

##### 调试

**断点** 可以在调试时用于 `core` 和 `extensions/vscode` 文件夹，但目前不支持在 `gui` 代码内部使用。

**热重载** 由 Vite 提供支持，因此如果你修改了 `gui`，这些改动应会自动反映出来，无需重新构建。在某些情况下，你可能需要刷新 _Host VS Code_ 窗口来看到变化。

同样，对 `core` 或 `extensions/vscode` 的任何改动，只需在 _Host VS Code_ 窗口中通过 `cmd/ctrl+shift+p` 执行 “Reload Window” 即可自动生效。

#### JetBrains

有关 JetBrains 扩展，请参见 [`intellij/CONTRIBUTING.md`](./extensions/intellij/CONTRIBUTING.md)。

### 我们的 Git 工作流

我们只保留一条永久分支：`main`。当我们准备创建一个“预发布”版本时，会在 `main` 分支上创建一个名为 `v1.3.x-vscode` 的标签，这会自动触发 [preview.yaml](./.github/workflows/preview.yaml) 中的工作流，从而构建并发布 VS Code 扩展的一个版本。当某个版本经过充分测试后，我们会创建一个名为 `v1.2.x-vscode` 的新发布标签，这会触发 [main.yaml](./.github/workflows/main.yaml) 中类似的工作流，从而构建并发布 VS Code 扩展的正式版本。任何热修复都可以通过从对应发布标签创建功能分支来完成。这个工作流很好地解释见 <http://releaseflow.org>。

### 什么是好的 PR？

为了保持 Continue 代码库整洁且易维护，我们对自己团队和所有贡献者有以下期望：

- 在编写代码之前先打开一个新 issue 或在已有 issue 下留言。这能确保你的提案方向与项目一致
- 保持改动聚焦。多个互不相关的修复应拆分成多个 PR
- 为新功能编写或更新测试
- 更新 `docs` 目录下的相关文档
- **对于新功能**：附上一段简短的录屏或截图，演示新功能。这会让我们���容易审查并理解你的改动。见 [...]
- 向 `main` 分支发起 PR。请确保填写 PR 模板

### 格式化

Continue 使用 [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) 来格式化 JavaScript/TypeScript。请在 VS Code 中安装 Prettier 扩展，并在设置中启用 “Format on Save”。

### 主题颜色

Continue 具有一组命名主题颜色，我们会将其映射到扩展颜色和 Tailwind 类中，可在 [gui/src/styles/theme.ts](gui/src/styles/theme.ts) 中找到。

使用主题颜色的指导原则：

- 尽量使用 Tailwind 颜色。如果你在 VS Code 中开发，请安装 [Tailwind CSS Intellisense 扩展](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
- 避免在主题之外使用任何显式类名和 CSS 变量（例如 `text-yellow-400`）

添加 / 更新主题颜色的指导原则：

- 选择合适的 VS Code 变量添加/更新到 [gui/src/styles/theme.ts](gui/src/styles/theme.ts) 中（参见 [这里](https://code.visualstudio.com/api/references/theme-color) 和 [这里](https://www.not[...]
- 选择合适的 JetBrains 命名颜色添加/更新到 `GetTheme.kt` 中（旗舰 LLM 通常可以给出很好的建议）
- 必要时更新 `tailwind.config.js`
- 使用 Theme Test Page 检查颜色。���以在 dev/debug 模式下，通过 `Settings` -> `Help` -> `Theme Test Page` 打开。

### 测试

我们有单元测试、功能测试和端到端测试套件，其中主要侧重于功能测试。这些测试会在每个 Pull Request 上运行。如果你的 PR 导致其中某项测试失败，我们会要求你先修复问题再合并。

在贡献时，请更新或创建合适的测试，以帮助验证你的实现是否正确。

### 代码审查流程

- **初始审查** - 会分配一位维护者作为主要审查人
- **反馈循环** - 审查人可能会请求修改。我们重视你的工作，但也希望确保代码可维护并遵循我们的模式
- **批准与合并** - 一旦 PR 获得批准，它会被合并到 `main` 分支

### 获取帮助

加入 [GitHub Discussions](https://github.com/continuedev/continue/discussions) 与维护者和其他贡献者交流。

## 贡献新的 LLM 提供方 / 模型

### 添加 LLM 提供方

Continue 支持十多个不同的 LLM“提供方”，可以方便地使用运行在 OpenAI、Ollama、Together、LM Studio、Msty 等平台上的模型。你可以在[这里](https://github.com/continuedev/continue/tree/main/core/llm/llms)找到现有的所有提供方；如果发现缺少某个，可以按以下步骤添加：

1. 在 `core/llm/llms` 目录中新建一个文件。文件名应为提供方名称，并导出一个继承自 `BaseLLM` 的类。这个类应包含如下最小实现。建议先查看已有提供方以了解更多细节。[LlamaCpp Provider](./core/llm/llms/LlamaCpp.ts) 是一个不错的简单示例。
2. 将你的提供方添加到 [core/llm/llms/index.ts](./core/llm/llms/index.ts) 中的 `LLMs` 数组。
3. 如果你的提供方支持图像，将其添加到 [core/llm/autodetect.ts](./core/llm/autodetect.ts) 中的 `PROVIDER_SUPPORTS_IMAGES` 数组。
4. 在 [docs/customize/model-providers/more](./docs/customize/model-providers/more) 下添加一个关于该提供方的文档页面。内容应展示如何在 `config.yaml` 中配置该提供方，并说明可用选项。

### 添加模型

虽然任何与受支持提供方兼容的模型都可以在 Continue 中使用，但我们维护了一份推荐模型列表，可在 UI 或 `config.json` 中自动配置。添加新模型时，需要更新以下文件：

- [AddNewModel 页面](./gui/src/pages/AddNewModel/configs/) - 该目录定义了侧边栏模型选择 UI 中显示哪些模型选项。要添加新模型：
  1. 将该模型的 `ModelPackage` 条目添加到 [configs/models.ts](./gui/src/pages/AddNewModel/configs/models.ts) 中，并参考文件顶部附近的众多示例
  2. 将该���型加入到其提供方对应的数组中，位于 [configs/providers.ts](./gui/src/pages/AddNewModel/configs/providers.ts)（如有需要先添加提供方）
- LLM 提供方：由于许多提供方会使用自己自定义的字符串来标识模型，你还需要为以下提供方添加从 Continue 的模型名（你在 `index.d.ts` 中添加的那个）到模型字符串的映射： [Ollama](./core/llm/llms/Ollama.ts)、[Together](./core/llm/llms/Together.ts) 和 [Replicate](./core/llm/llms/Replicate.ts)。你可以在这里找到它们的完整模型列表：[Ollama](https://ollama.ai/library)、[Together](https://docs.together.ai/docs/inference-models)、[Replicate](https://replicate.com/collections/streaming-language-models)。
- [Prompt 模板](./core/llm/autodetect.ts) - 在这个文件中可以找到 `autodetectTemplateType` 函数。请确保对于你刚添加的模型，这个函数会返回正确的模板类型。前提是该模型的聊天模板已经内置于 Continue 中。如果没有，你就需要添加模板类型以及相应的编辑与聊天模板。

## 贡献者许可协议（CLA）

我们要求所有贡献者通过在 PR 下留言来接受 CLA，并尽量让这件事变得很简单：

1. 打开你的 Pull Request。
2. 粘贴以下评论（如果你之前已签署过，则回复 `recheck`）：

   ```text
   I have read the CLA Document and I hereby sign the CLA
   ```

3. CLA-Assistant bot 会在仓库中记录你的签名，并将状态检查标记为通过。
