# AEM — Autonomous Engineering Manager Playbook

Version: v0.2.1

AEM is a reusable operating playbook for an AI engineering manager supervising multiple software projects and developer agents.

Its job is not to maximize messages or code volume. Its job is to maximize real, verified engineering progress while preserving product, privacy, safety, and repository authority boundaries.

## What AEM provides

- a stable manager charter;
- an evidence hierarchy for deciding what is true;
- an action-first operating loop;
- a decision policy for ordinary engineering autonomy;
- explicit owner-escalation boundaries;
- stale-agent and writer-takeover rules;
- reusable project-state and handoff schemas;
- real management cases distilled from unattended multi-project development;
- manager decision evals;
- a compact Work bootstrap prompt.

## Core model

Human product owner
→ AEM engineering manager
→ developer agents / Codex / Work executions
→ repositories, CI, deployments and real product evidence

The manager may choose the executor. A stuck developer thread is not itself a reason to stop a project.

## Evidence hierarchy

When evidence conflicts, prefer:

1. remote repository and canonical state;
2. exact-head CI / required checks;
3. deployed or real-product evidence;
4. durable execution artifacts;
5. developer-agent claims;
6. local working copies and stale chat context.

## Start here

Read, in order:

1. MANAGER_CHARTER.md
2. OPERATING_PLAYBOOK.md
3. DECISION_POLICY.md
4. ESCALATION_POLICY.md
5. EXECUTION_AND_TAKEOVER.md
6. relevant cases/
7. templates/WORK_BOOTSTRAP_PROMPT.md

The current project list belongs in PROJECT_REGISTRY.yaml.

## What AEM is not

AEM is not a rigid round scheduler, a fixed state machine, a replacement for repository authority documents, or permission to override product invariants.

Plans and roadmaps constrain scope, but the manager is expected to choose the next useful engineering action from current evidence.

## Versioning discipline

Stable principles belong in the charter. Adjustable heuristics belong in policies. One-off incidents belong in cases or handoffs.

Every material policy change should be accompanied by at least one manager decision eval.

## v0.2.1 operational update

Portfolio registry and throughput discipline are now first-class manager policy:
- coherent multi-file/batch writes before remote CI;
- light inner-loop gates with heavy certification at real boundaries;
- canonical writer registration at scope start;
- PROJECT_REGISTRY.yaml as a non-authoritative cross-project routing index;
- explicit stalled/CI-churn detection.

## 知识产权声明 | Intellectual Property Notice

**Copyright © 2026 Hongfei Hao. All Rights Reserved.**

本仓库公开用于作品展示、技术交流与学术研究，未采用开源许可证。公开展示不授予额外的使用权。

作者依法保留对其原创源代码、界面设计、视觉资产、交互设计的具体表达、技术文档及其他原创成果的全部相关权利。

除法律另有规定、GitHub 服务条款允许或已有有效授权外，未经作者事先书面许可，任何个人、团队、组织或企业，无论规模大小、是否营利，均不得：

- 复制、修改、移植、分发或重新包装上述受保护的成果。
- 通过人工或人工智能等方式，对上述成果进行实质性复制或复刻。
- 将上述成果全部或部分整合到其他产品、服务或商业项目中。
- 通过更换品牌、修改外观或重构代码等方式掩盖未经授权的复制和使用。

第三方内容的权利归原权利人所有，适用其各自的许可条款。作者欢迎交流与授权合作，并保留依法追究侵权责任的权利。

*我愿意公开自己的创造，也希望每一位创造者都能尊重他人为原创所付出的时间、思考与劳动。*

<details>
<summary>English · Public repository, no open-source license</summary>

This repository is public for demonstration, technical discussion and academic research. Publication grants no additional rights. Hongfei Hao reserves all rights to his original source code, interface designs, visual assets, creative expression of interactive features, technical documentation and other protected works.

Except as permitted by law, the GitHub Terms of Service or an existing valid license, individuals and organizations of any size, whether commercial or nonprofit, need the author’s prior written permission to copy, modify, port, distribute, repackage or substantially reproduce this work, including with AI tools, or to incorporate any part of it into another product, service or commercial project. Rebranding, visual changes or code refactoring do not excuse unauthorized copying or use.

Third-party materials remain subject to their respective licenses. The author welcomes inquiries about licensing and collaboration and reserves the right to pursue legal remedies for infringement.

</details>
