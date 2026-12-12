# 量子算法与量子计算理论基础

- **日期 / Date:** 2026-12-12（Asia/Shanghai, UTC+8）
- **学科 / Field:** 物理学（量子信息理论 / 量子计算）
- **状态 / Status:** Open — formal statement, NOT proved
- **许可 / License:** Apache-2.0

> **诚实边界：** 「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，也不代表原创科研成果。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 1. 研究背景

经典计算建立在服从布尔逻辑的比特之上。1982 年 Richard Feynman 指出自然并非经典，用经典计算机模拟量子系统存在指数级开销，并提出由量子元件构成的计算机可高效模拟量子物理（Feynman，*Simulating Physics with Computers*，Int. J. Theor. Phys. 21:467-488，1982）。

David Deutsch（牛津大学）奠定了该领域的概念基础。1985 年他定义了量子版图灵机即通用量子计算机，证明它可以任意精度模拟服从量子力学定律的任何物理系统，并证明这样的计算机等价于少量量子逻辑门组成的网络（Deutsch，*Quantum theory, the Church-Turing principle and the universal quantum computer*，Proc. R. Soc. Lond. A 400:97-117，1985）。

为证明量子计算机能独特地完成有用任务，需要早期的分离结果。Deutsch 与 Jozsa（1992）给出首个对任何确定性经典算法具有指数级加速的确定性量子算法，用于判断 oracle 函数是平衡还是常数（Deutsch & Jozsa，*Rapid solution of problems by quantum computation*，Proc. R. Soc. Lond. A 439:553-558，1992）。Peter Shor（MIT）随后发明首个明确有用的量子算法：基于量子傅里叶变换的多项式时间大数分解与离散对数，可威胁经典公钥密码体系（Shor，*Polynomial-time algorithms for prime factorization and discrete logarithms on a quantum computer*，SIAM J. Comput. 26(5):1484-1509，1995；FOCS 1994 会议版）。Shor 还设计了早期量子纠错码（九量子比特码，1995）。Lov Grover 给出无结构搜索的最优二次加速（Grover，*A fast quantum mechanical algorithm for database search*，STOC 1996；Phys. Rev. Lett. 79:325，1997）。

认可（非诺贝尔奖）：2023 年基础物理学突破奖由 Charles H. Bennett、Gilles Brassard、David Deutsch 与 Peter Shor 共享，表彰他们在量子信息领域的奠基工作（BB84 量子密码、量子隐形传态、通用量子计算机、Shor 分解与量子纠错）。

## 2. 待解命题

`Topic.lean` 中的形式化陈述为占位（`candidateStatement : Prop := True`）。研究层面的开放方向包括：

- 在已知范例（Deutsch-Jozsa、Shor、Grover、周期查找）与黑盒查询模型之外，严格分类哪些问题可获得量子加速。
- 容错、可扩展的量子纠错，以及在现实器件上运行 Shor 规模分解的资源代价。
- 量子算法理论与量子测量/计量、量子引力之间的联系。

## 3. 预期贡献

本仓库记录量子算法理论的历史与理论骨架：Feynman 量子模拟提议、通用量子图灵机、首个指数加速、多项式时间分解、二次搜索与量子纠错，并附可引用的原始文献。它是一份中英双语学习 stub 与 Lean 4 开放命题占位，不声称已完成证明。

## 4. 局限与风险

- 2025 年诺贝尔物理学奖授予超导电路硬件（Clarke、Devoret、Martinis）；本课题是抽象的算法与计算理论，而非硬件。
- 2022 年诺贝尔物理学奖授予纠缠实验（Aspect、Clauser、Zeilinger）；BB84 密码与隐形传态（Bennett、Brassard）仅作为同奖并列背景提及，非主体。
- 可容错地分解密码学意义上的大整数尚未实现；器件噪声、量子比特数量与纠错开销仍未解决。
- 若干结果属黑盒或渐近结论；常数因子与实际优势因问题而异。
- 截至撰写时，Deutsch、Shor 及同奖者均未获得诺贝尔物理学奖。

## 5. 关键资料 References

1. 突破奖官方，2023 基础物理学突破奖（Bennett、Brassard、Deutsch、Shor）：https://breakthroughprize.org/News/73
2. APS Physics，《量子信息物理学的突破奖》（2022/2023）：https://physics.aps.org/articles/pdf/10.1103/Physics.15.148
3. MIT CSAIL，《Shor 获基础物理学突破奖》：https://www.csail.mit.edu/news/shor-awarded-breakthrough-prize-fundamental-physics
4. 牛津大学物理系，《Deutsch 教授获 IOP 认可》：https://www.physics.ox.ac.uk/news/professor-deutsch-recognised-iop
5. Nature Photonics，2023 突破奖量子报道：https://www.nature.com/articles/s41566-022-01097-6

## 6. 仓库结构

- `README.md` — 中文摘要（本文件）。
- `README.en.md` — 英文摘要，与中文章节逐条对齐。
- `Topic.lean` — Lean 4 开放命题 stub（`namespace NobelDaily`，`sorry` 占位，未证明）。
- `lakefile.toml` — Lake 构建文件，默认目标 `NobelDaily`。
- `lean-toolchain` — 固定工具链 `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore` — 忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`。
- `CHANGELOG.md` — 中英双语 0.1.0 初始条目。

## 7. 许可 License

Apache-2.0，见仓库许可头。本 README 事实可追溯至上述 References，所述内容非原创研究。
