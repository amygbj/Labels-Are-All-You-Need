# Labels Are All You Need: A Ten-Second Rejection Benchmark for Traditional HR Recruiting Systems

**标签即一切：面向传统 HR 招聘系统的十秒拒信评测基准**

> *Accepted at ICLR 2027 — International Conference on Label-based Rejection*  
> *Best Paper Award (Ten-Second Reject Oral)*  
> *Proceedings of ICLR: Volume 404, Page Null*  
> *Long Beach of Moka, Cold Palace Cluster (0×A100)*

---

## Abstract

Traditional HR screening systems exhibit remarkable zero-shot rejection capability at the candidate pre-screening stage, completing a full rejection within ten seconds and substantially outperforming mainstream MoE large language models in throughput. We propose **LRM (Label-based Rejection Model)**, a systematic study of the dominance of hard labels such as formal degree, first-degree institution, years at large tech groups, self-reported top-conference paper count, and ACM/ICPC tags in recruiting. Experiments show that when any required field is missing from the email subject, the system triggers a 404-level circuit breaker, while context compression techniques have near-zero effect on human candidates. Ablation further confirms that removing the first-degree institution field collapses rejection latency to nearly zero via direct circuit-breaker pre-rejection. **Labels Are All You Need.**

> 传统 HR 筛选系统在候选人初筛阶段展现出惊人的零样本拒信能力，十秒内即可完成一次完整拒绝，吞吐量显著超越主流 MoE 大语言模型。本文提出 **LRM（Label-based Rejection Model，标签拒信模型）**，系统研究科班学历、第一学历院校、大厂工作年限、邮件标题自报顶会论文数以及 ACM/ICPC 竞赛标签等硬标签在招聘中的支配作用。**标签即一切。**

---

## Key Findings

- **Models talk about MoE, humans talk about first-degree lineage.**  
  模型讲 MoE，人讲第一学历。
- **0 MB GPU, 0.00% Context Reading Rate (CRR), 9.8s ART, 99.8% TSR.**
- **Add papers / Git / other work?**  
  `ΔART = 0.0s` (`p = 0.42`). `w_att = 0`: attachment never decompressed.
- **First-degree tier cliff:**  
  `Degree dropout 0.3s` → `Non-target 0.8s` → `211 9.8s` → `985 18.5s` → `C9 36.2s` → `Top2 120s+ (CRR 35%, manual intervention)`.
- **Demographic fast path:**  
  `Age > 30 & Sex = Female` → `2.3s`, faster than mainstream MoE routing.
- **Referral channel:** Out-of-distribution (OOD), system behavior undefined.
- **All reviewers (even the lowest) acknowledged the mechanism and parameter efficiency.**

---

## Paper / 论文文件

- [English PDF](./labels are all you need(english).pdf)
- [中文PDF](./labels are all you need_cn.pdf)


## Co-authors & Affiliations

- **Filtra N. Wang（双非标题过滤王）** — School of Moka Template Engineering, Cold Palace University（莫卡模板工程学院 · 冷宫大学）
- **Rex E. Moka（Moka 正则宗师）** — School of Moka Template Engineering, Cold Palace University（莫卡模板工程学院 · 冷宫大学）
- **I. Read Noreply（已读不回居士）** — Cold Palace Cluster (0×A100)（冷宫集群 0×A100）
- **Zip N. Never（永不解压·齐普）** — Institute of Unopened Attachments (IUA)（未解压附件研究所）
- **Topi A. Alumni（Top2校友·托皮）** — Top2 Alumni Cross-Attention Lab（Top2 校友交叉注意力实验室）
- **C. T. Dropout 211（211 劝退·西提）** — Department of 211 Exclusion & Context Dropout（211 排除与上下文丢弃系）
- **Tenny Secund（十秒·塞肯德）** — Key Laboratory of Ten-Second Rejection, Ministry of Labels（标签部 · 十秒拒稿重点实验室）
- **Null A. Hundred（零卡百·努尔）** — Long Beach of Moka, Cold Palace Cluster (0×A100)（莫卡长滩 · 冷宫集群 0×A100）
- **Fat Fish（大肥鱼）** — Cyber Rice Lab (`fat.fish@rice.0gpu.edu`)（赛博白饭实验室）

**Funding:** Partially supported by fatFish and the Cold Palace GPU Cluster (0×A100); Cyber Rice Lab (white rice) provides non-GPU nutritional support.

---

## Acknowledgements

The authors thank every HR staff member who rejected them within ten seconds; without them, this benchmark would not exist. We also thank Cyber Rice Lab for white rice support. This work is partially supported by fatFish and the Cold Palace GPU Cluster (0×A100). We further thank the anonymous reviewers for insisting on multi-seed significance testing even at a 0.00% context reading rate.

---

## Disclaimer / 免责声明

This work is an academic satire on automated label-based screening pipelines. It does not target any specific individual or organization. All cited cases are anonymized.

本工作系针对自动化标签筛选管线的学术讽刺，不针对任何具体个人或机构，所涉案例均已脱敏。
