# Graduated Skills

[English](README_EN.md) · [项目主页](https://yongxujin.github.io/graduated-skills/) · [GitHub 仓库](https://github.com/YongxuJin/graduated-skills)

Graduated Skills（仓库名：`graduated-skills`）是一套用于科研论文、学位论文综述与机制写作的开源 Codex 技能，支持中英文文献整合、学术润色、跨章节具体论述去重及引文记录核查，并附带可独立运行的离线审查辅助程序。

Graduated Skills 帮助助手按机制组织文献，检查跨章具体论述重复，并将结论对应到来源实际测量的内容。核心工作流可以独立使用。已另行安装的 Nature Skills 可作为写作、检索、阅读和引文核验的可选增强。

## 主要用途

- 起草、扩写、整合和润色综述或机制章节，遵循作者指定的语言与格式。
- 检查跨章重复的具体事实、底物、微生物、技术、定量结果和解释。换词或换引用不能代替内容去重。
- 章级综合扩写默认约20篇新增文献，通常18—22篇。局部润色服从当前任务范围，不自动扩大为20篇检索。
- 明确英文来源口径：中科院大类一区 SCI/SCIE 期刊，或 [Nature Index 官方来源期刊](https://www.nature.com/nature-index/faq#journals)，优先同时满足。作者可以另定口径或要求两项同时满足。JCR Q1、小类一区与中科院大类一区分别核验，Nature 品牌也不自动代表自然指数资格。
- 微生物、技术、单位、时间和数值分母只细化到来源能够支持的范围。
- 区分全文、相关章节、摘要和仅书目信息的阅读记录，避免把摘要核读说成全文精读。

文献语言、学校规范、引用格式及作者明确要求均可覆盖默认值。中文与英文文献的比例由实际论点和证据质量决定。

## 安装

离线程序和安装器需要 **Python 3.11 或更新版本**，运行依赖均来自 Python 标准库。下列命令中的 `python` 可按系统替换为 `python3` 或相应 Python 启动器。

先用 `python --version` 确认解释器可用。Windows 的 `python` 有时只是 Microsoft Store 占位命令；若未返回版本号，请安装 Python 3.11+，或使用已安装解释器的完整路径。

下载并解压本仓库 ZIP，或进入本地克隆目录，然后执行：

```sh
python scripts/install_skill.py --dry-run
python scripts/install_skill.py
```

默认安装到 `CODEX_HOME` 下的 `skills` 目录；未设置该变量时使用 `~/.codex/skills`。自定义技能目录：

```sh
python scripts/install_skill.py --skills-dir "/path/to/skills"
```

升级现有安装：

```sh
python scripts/install_skill.py --upgrade
```

升级前会将原安装备份到技能目录之外，再更新本项目管理的文件，并保留未知的用户文件。升级时请核对程序打印的目标与备份位置。

## 调用方法

在 Codex 中使用 `$graduated-skills`。其他支持本地指令文件的助手也可以读取 [SKILL.md](SKILL.md)，结合其可用工具执行工作流。

章节写作示例：

```text
使用 $graduated-skills，结合前文章节，重写这一节中文机制综述。
不要重复前文已经展开的具体机制和实验描述，按既定期刊条件补充约20篇
新增中英文文献。按机制组织正文，并说明实际阅读范围和影响结论的证据缺口。
```

局部修改示例：

```text
使用 $graduated-skills，只润色这两段，保留原有事实和引文，不新增检索或参考文献。
```

请提供可读取的前文章节、文献材料和必要约束。去重结论只能覆盖实际读取的范围，文件名“定稿”不自动表示作者已经审定。

## 离线核查程序

程序只读取输入并写出 JSON 报告，不访问学术网络服务，也不改写论文。

```sh
python scripts/graduated_audit.py doctor
python scripts/graduated_audit.py inventory \
  --paths "前章.docx" "已用引文.json" \
  --out ".graduated-skills/prior-inventory.json"
python scripts/graduated_audit.py check \
  --prior ".graduated-skills/prior-inventory.json" \
  --references "新增引文.json" \
  --draft "新增正文.txt" \
  --out ".graduated-skills/check.json" \
  --target 20 --tolerance 2
```

以上多行写法使用 shell 反斜杠。PowerShell 用户可将每条命令写在一行，或使用 PowerShell 的续行语法。各命令均可通过 `--help` 查看参数。

`inventory` 可输入明确的文件或目录。目录包含本次草稿或候选池时，使用 `--exclude` 排除。前文清单应纳入已写章节和已采用引文，不将原始搜索响应及其全部参考文献误计为“已用”。PDF、扫描页等未支持格式需要先通过适当的阅读步骤提取文本。

`check` 提示已用或列表内重复的 DOI/题名、引文目标缺失、阅读与资格记录不完整，以及较长字面重叠。报告始终保留：

```json
{
  "external_verification_performed": false,
  "semantic_review_required": true
}
```

**程序没有发现标记，不等于外部文献核验或语义原创性核查已经通过。**作者或助手仍需读取实际来源，判断具体描述及机制是否重复。字段与解释见[项目记录和核查指南](references/project-context-and-audit.md)。

## 可选 Nature Skills 增强

未安装 Nature Skills 时，核心工作流和离线程序仍可使用。已有兼容且允许使用的模块时，按[Nature 协同说明](references/nature-integration.md)调用。只有需要强制检查这些模块时才执行：

```sh
python scripts/graduated_audit.py doctor --require-nature
```

本仓库不打包或重新授权第三方 Nature Skills，不提供出版商凭据，也不授予付费文献访问权。模块名称仅表示可选本地适配。本项目与 Nature、Springer Nature 及 Nature Index 无官方隶属或背书关系。

## 证据边界

全文、相关章节、摘要和书目信息能够支持的结论不同。访问受限时，应如实记录阅读层级，并将结论限制在已读材料能够支持的范围。仅有题名或 DOI 不足以建立实验结论。合适文献数量不足时，报告实际覆盖和具体缺口，不编造或用不相关资料补齐数量。

实测结果、相关关系、模型预测和机制假说需分别表述。不能从宽泛标志物推断具体菌种，也不能把去除率或短期回收量直接解释为长期保存。作者对引用准确性、论证、原创性及最终稿负责。

## 示例与发布校验

[合成离线示例](examples/README.md)可用于演练核查命令，其中没有真实论文或个人文献库。

发布校验另需开发依赖，运行时安装器与核查工具仍只使用标准库：

```sh
python -m pip install -r requirements-dev.txt
python scripts/validate_release.py
python scripts/build_release.py --out dist
```

安装包仅包含经过检查的公共源文件。本地代码和压缩包不代表已经上传GitHub，公开发布由作者决定。

## 参与完善

本地检查：

```sh
python scripts/self_test.py
python scripts/test_install.py
```

问题反馈和修改要求见[贡献指南](CONTRIBUTING.md)，版本变化见[CHANGELOG.md](CHANGELOG.md)。云端 CI 结果由工作流实际运行后报告，本地检查不代表云端已经通过。

软件引用信息见 [CITATION.cff](CITATION.cff)。本项目尚未声明 DOI。

## 许可

本项目原创代码、文档和技能指令采用 [MIT 许可证](LICENSE)。第三方技能和出版物保留各自许可。发行内容不包含论文全文、个人论文、文献库、账户凭据或项目专属写作记录。
