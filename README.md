# yusheng-sanshuyunliucheng

三黍生物云平台（[sanshubio.com](https://www.sanshubio.com)）「一键重分析」流程自动化技能，供 WorkBuddy 使用。

## 这个技能能做什么

给定账号、合同编号、项目名称关键词后，自动完成：

1. 登录 `https://www.sanshubio.com/login`
2. 个人中心 → 项目管理 → 我的报告 → 按合同编号搜索 → 按项目名称进入报告
3. 进入在线报告页 → 点击「一键重分析」
4. 第③步「分组数据」：按需批量改「分组」列；**剔除样本**时取消对应样本行首勾选框
5. 第④步「设计分析差异方案」：批量填写比较组方案（比较组名称 / 比较组方法 / 实验组(分子) / 对照组(分母)）；默认方法按项目类型：转录组 `DESeq2/edgeR`；蛋白组 / 16s / 非靶代谢 两组比较用 t 检验（蛋白组页面 `t_test`、16s 与非靶代谢 `t.test`），三组比较 `A VS B VS C` 用 `ANOVA`；用户给了方法则以用户为准
6. 填完停手，由使用者验收后自行保存/运行（除非明确要求代点保存）

> 每个项目的样本名、分组名、比较组都不同，技能不硬编码任何组名；全部以使用者当次提供的材料为准。账号密码**不会**写入任何文件或日志。

## 安装

把本仓库克隆（或下载解压）到 WorkBuddy 的用户技能目录，文件夹名必须保持 `yusheng-sanshuyunliucheng`：

- Windows：`C:\Users\<你的用户名>\.workbuddy\skills\yusheng-sanshuyunliucheng`
- macOS / Linux：`~/.workbuddy/skills/yusheng-sanshuyunliucheng`

```bash
git clone https://github.com/Boyce-ui/yusheng-sanshuyunliucheng.git \
  ~/.workbuddy/skills/yusheng-sanshuyunliucheng
```

要求：

- WorkBuddy 桌面端
- Edge 浏览器，并已安装 WorkBuddy 浏览器扩展（技能通过浏览器自动化操作网页）
- 已有三黍生物账号，且账号下能看到对应报告

## 使用

在 WorkBuddy 对话里说「用 yusheng-sanshuyunliucheng」，并一次性提供：

| 需要提供 | 示例 |
|---|---|
| 账号 + 密码 | 登录 sanshubio.com 的账号密码（每次对话提供即可） |
| 合同编号 | `SNBS0000000000000000`（示例占位） |
| 项目名称关键词 | `转录组测序`（示例；同名多条时说明选哪条，如按发布时间） |
| 第③步分组表（可选） | 截图 / 表格文字，含 样本ID、样品别名、分组；若材料里样本不全，缺的样本会被当作「剔除」处理（取消勾选） |
| 第④步比较组清单 | 每组的 实验组 / 对照组；比较组名称默认 `实验组 VS 对照组`（三组为 `A VS B VS C`）；方法不写则按项目类型默认（转录组 DESeq2/edgeR；蛋白组/16s/非靶代谢：A VS B 用 t_test / t.test，A VS B VS C 用 ANOVA） |
| 是否代点保存 | 默认不代点，由你验收后自行保存/运行 |

## 目录结构

```
yusheng-sanshuyunliucheng/
├── SKILL.md                 # 主流程与规则（技能入口）
├── references/
│   └── ui-map.md            # 页面坐标 / DOM 结构 / 下拉顺序 / 踩坑速查
├── CHANGELOG.md             # 版本记录（v1.0.0 / v1.1.0 / ... 各版本改了什么）
└── README.md
```

当前版本：**v1.3.0**（历史版本见 `CHANGELOG.md`、GitHub 的 `Tags` / `Releases`，旧版本永久保留可下载/回退）

## 更新维护

- 页面改版时：优先改 `SKILL.md` 的流程描述与 `references/ui-map.md` 的坐标/DOM 记录。
- 改完在对话里让 WorkBuddy 用该技能跑一次真实项目验证；并把校验命令跑一遍：
  ```bash
  python <WorkBuddy安装目录>/resources/plugins/workbuddy-builtin/skills/skill-creator/scripts/quick_validate.py \
    ~/.workbuddy/skills/yusheng-sanshuyunliucheng
  ```
- 提交并推送：
  ```bash
  cd ~/.workbuddy/skills/yusheng-sanshuyunliucheng
  git add -A && git commit -m "update: 描述改动"
  git push
  ```
- 发新版本（每次功能/规则更新都发一个版本，旧版本保留不变）：
  1. 在 `CHANGELOG.md` 顶部按倒序加入新版本条目（如 `## v1.4.0`）。
  2. 更新本 README 的「当前版本」行。
  3. 提交后打标签并推送标签：
     ```bash
     git tag -a v1.4.0 -m "v1.4.0: 简述改动"
     git push origin main --tags
     ```
  4. 在 GitHub 网页 `Releases` → `Draft a new release` → 选刚推的 tag → 填标题/说明 → `Publish release`（每个版本会自动生成源码 zip 与安装说明页）。

## 注意

- 不要把账号、密码、合同号、项目数据等敏感信息写进仓库（`SKILL.md` / `references/` / 提交记录都不要）。
- 本技能只对使用者自己有权限的账号操作；默认不点「保存方案信息 / 保存分组信息 / 一键运行」。
- 若仓库要公开分享，建议自行补充 `LICENSE` 文件（如 MIT）。
