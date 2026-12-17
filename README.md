# YYai影视工作台 · WorkBuddy 插件

把剧本、小说片段、故事大纲、广告脚本或一句话创意，直接变成一份能开拍、也能交给 AI 的分镜包：**一张分镜总表 + 每镜三条提示词**。

这是一个 [WorkBuddy](https://www.workbuddy.cn/) 插件，只含 1 个技能（`script-to-storyboard`），无连接器、无需授权、不调用外部 API、不消耗生图/生视频积分。

## 功能

- **模式**：剧本 → 分镜总表（镜号 / 场次地点 / 景别 / 运镜 / 角度 / 时长 / 画面 / 台词 / 音效 / 转场）
- 每镜三条提示词：
  - 关键帧图像提示词（中文，通用）
  - 通用视频提示词（中文，通用）
  - MiniMax H3 结构化英文提示词（默认 T2VA，支持 I2VA / FL2VA / L2VA）
- 风格锚 + 角色锚，保证全片风格统一、人物不串脸
- 默认只在对话里输出 Markdown，不自动建文件、不自动生图

未指定参数时默认：约 60 秒、12–18 镜、单镜 3–5 秒、16:9、写实电影感；短剧/漫剧/抖音短视频默认 9:16。

## 用法

安装启用后，在对话里直接说：

- 「用 YYai 影视工作台，把这段剧本转成分镜和提示词：〈粘贴剧本〉」
- 「把这段短剧做成 9:16 竖屏，30 秒、12 个镜头以内：〈粘贴剧本〉」
- 「只改第 3 镜」「合并 H3 段」「导出 HTML 分镜表」

## 安装到 WorkBuddy

### 方式一：作为插件市场添加（推荐）

1. 克隆本仓库，或下载 ZIP 解压。
2. 打开 WorkBuddy → 聊天输入框左下角 **「+」→「插件」** → **「添加市场」**。
3. 市场源填本仓库的 Git 地址，或本地解压后的绝对路径。
4. 市场列表出现后，进入找到 **「YYai影视工作台」**，点 **安装**。
5. 到 **已安装插件** 把开关打开；重启 WorkBuddy 或新开对话即可触发。

### 方式二：手动安装为技能

把 `yy-ai-film-workbench/skills/script-to-storyboard/` 整个文件夹复制到：

```
~/.workbuddy/skills/script-to-storyboard/
```

确保最终路径是 `~/.workbuddy/skills/script-to-storyboard/SKILL.md`，然后重启 WorkBuddy。

## 仓库结构

```
yyai-film-workbench/
├── README.md                       本文件
├── LICENSE                         MIT 协议
├── .gitignore
├── marketplace.json                 插件市场清单（供「添加市场」用，source 指向插件本体）
└── yy-ai-film-workbench/            插件本体
    ├── .codebuddy-plugin/plugin.json   插件清单
    ├── README.md                       插件说明
    ├── ai.workbuddy/assets/icon.svg    插件图标
    └── skills/script-to-storyboard/
        ├── SKILL.md                    核心技能
        └── references/                 分镜规则 / H3 规范 / 输出示例
```

## 协议

[MIT](LICENSE) © YYai
