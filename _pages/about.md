---
permalink: /
title: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

## 👩🏻‍🎓 About Me {#about-me}

I am a Ph.D. candidate in the College of Computer Science and Artificial Intelligence at Fudan University, advised by Prof. Min Yang, Prof. Yuan Zhang, and Prof. Lei Zhang. Previously, I was a visiting Ph.D. student at Johns Hopkins University working with Prof. Yinzhi Cao, and received my B.Eng. from Xidian University.

I am a computer security researcher focusing on software and systems security. I combine program analysis with large language models (LLMs) to automate vulnerability discovery, exploitability verification, and remediation in complex software systems, uncovering **200+ confirmed zero-day vulnerabilities** and **80+ CVEs** across widely deployed open-source infrastructure and enterprise software. My research progresses along three connected directions:

- **Web Code-Reuse Attacks:** Determining when untrusted inputs can chain existing application and framework code into working exploits, advancing from scalable fragment-based gadget search (*JDD*, IEEE S&P '24; Black Hat Asia '25) to automatically inferring executable semantics across third-party frameworks (*OmniSpecter*, IEEE S&P '27).
- **Learning from Security Patches:** Whereas implementations show how a program behaves, developers' patches reveal *how it should behave*, allowing us to connect code edits to protected operations to infer reusable API security rules (*VulGenie*, USENIX Security '26) and port dependency-complete fixes across versions (*LLMPort*, IEEE/ACM ASE '25).
- **AI-Integrated Software & Agent Security:** Evaluating where LLMs and autonomous agents succeed or fail on program reasoning and cyber tasks (*LLMCapLens*, IEEE/ACM ASE '25; *AgentCyberRange*), guiding web exploration with frontend program logic (*FCRAWL*, NDSS '27 minor revision), and keeping AI agents within user-granted authority as software evolves.

## 🔥 News {#news}

<ul class="news-list">
  <li><span class="news-date">[2026]</span> Our paper on third-party (de)serialization gadget-chain detection (<strong>OmniSpecter</strong>) was accepted to <strong>IEEE S&amp;P 2027</strong> <em>(acceptance rate: 15.8%)</em>.</li>
  <li><span class="news-date">[2026]</span> Our paper on patch-guided Java API security rule extraction (<strong>VulGenie</strong>) was accepted to <strong>USENIX Security 2026</strong> <em>(software security track: 10.9%)</em>.</li>
  <li><span class="news-date">[2026]</span> <strong>JDD</strong> was officially selected as a <strong>CFP reference exemplar for Black Hat 2026</strong>, following its top-scoring briefing at <strong>Black Hat Asia 2025</strong>.</li>
  <li><span class="news-date">[2025]</span> Two papers (<strong>LLMPort</strong> and <strong>LLMCapLens</strong>) were accepted to <strong>IEEE/ACM ASE 2025</strong>.</li>
</ul>

## 🎓 Education {#education}

- **Fudan University**, Ph.D. in Cyberspace Security, *College of Computer Science and Artificial Intelligence*, Sep 2022 – Jun 2027 *(Expected)*
  * Advisors: Prof. Min Yang, Prof. Yuan Zhang, Prof. Lei Zhang
- **Johns Hopkins University**, Visiting Ph.D. Student in Cyberspace Security, *Whiting School of Engineering*, Oct 2025 – Aug 2026
  * Advisor: Prof. Yinzhi Cao
- **Xidian University**, B.Eng. in Cyberspace Security *(Elite Program)*, *School of Cyber Engineering*, Sep 2018 – Jun 2022

## 🔍 Research Interests {#research-interests}

- Web Code-Reuse Attacks
- Automated Vulnerability Detection, Exploitation, and Patching
- Program Analysis and LLMs for Security
- Security of AI-Integrated Applications

## 📄 Publications {#publications}

<h3 class="pub-group-title" id="refereed-papers">Refereed Conference &amp; Briefing Papers</h3>

<ol class="pub-list">
  <li>
    <span class="pub-badge">IEEE S&amp;P '27</span> <strong>Speak Your Dialect: Detecting Java Object Injection Gadget Chains in Third-Party (De)serialization Frameworks.</strong><br />
    <strong>Bofei Chen</strong>, Lei Zhang, Haoran Zhao, Jiarun Dai, Min Yang, Yinzhi Cao.<br />
    To appear in <em>Proceedings of the IEEE Symposium on Security and Privacy</em> (<strong>IEEE S&amp;P</strong>), 2027. <em>(Acceptance rate: 15.8%)</em>
  </li>
  <li>
    <span class="pub-badge">USENIX Security '26</span> <strong>Patch-Guided Vulnerability Detection: Extracting Java API Security Rules via Attack-Defense Cross-Analysis.</strong><br />
    <strong>Bofei Chen</strong>, Shuang Liao, Lei Zhang, Chibin Zhang, Mathias Payer, Yuan Zhang.<br />
    In <em>Proceedings of the 35th USENIX Security Symposium</em> (<strong>USENIX Security</strong>), 2026. <em>(Acceptance rate: 14.0%; <a href="https://docs.google.com/document/d/e/2PACX-1vSnHpeTFReelMZ124SzmgObXrHDN_B-UgxhOaE2RKfnfHn_qWuobI7kPg4TKBMhhZy_qxYtggCo7vjK/pub#h.8ikyncjiiqxm">software security track</a>: 10.9%)</em>
  </li>
  <li>
    <span class="pub-badge">IEEE S&amp;P '24</span> <strong>Efficient Detection of Java Deserialization Gadget Chains via Bottom-up Gadget Search and Dataflow-aided Payload Construction.</strong> [<a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&amp;arnumber=10646692">Paper</a>] [<a href="https://github.com/fdu-sec/JDD">Code</a>] <a href="https://github.com/fdu-sec/JDD"><img src="https://img.shields.io/github/stars/fdu-sec/JDD?style=social" alt="GitHub stars" /></a><br />
    <strong>Bofei Chen</strong>, Lei Zhang, Xinyou Huang, Yinzhi Cao, Yuan Zhang, Min Yang.<br />
    In <em>Proceedings of the 45th IEEE Symposium on Security and Privacy</em> (<strong>IEEE S&amp;P</strong>), 2024. <em>(Acceptance rate: 14.9%)</em>
  </li>
  <li>
    <span class="pub-badge">Black Hat Asia '25</span> <strong>JDD: In-depth Mining of Java Deserialization Gadget Chains via Bottom-up Gadget Search and Dataflow-aided Payload Construction.</strong> [<a href="https://i.blackhat.com/Asia-25/Asia-25-JDD-Chen-InDepth-Mining-of-JavaDeserialization-GadgetChains.pdf">Slides</a>] [<a href="https://i.blackhat.com/briefings/Black%20Hat%20Briefings%20Submission%20Samples.pdf#page=6">CFP Exemplar</a>]<br />
    <strong>Bofei Chen</strong>, Lei Zhang, Xinyou Huang, Yinzhi Cao, Yuan Zhang, Min Yang.<br />
    <strong>Black Hat Asia</strong>, 2025. <em>(One of the top-scoring submissions; officially selected as a <a href="https://i.blackhat.com/briefings/Black%20Hat%20Briefings%20Submission%20Samples.pdf#page=6"><strong>CFP reference exemplar for Black Hat 2026</strong></a>)</em>
  </li>
  <li>
    <span class="pub-badge">IEEE/ACM ASE '25</span> <strong>LLMPort: Cross-file Patch Porting via Task Decomposition and Self-correction.</strong> [<a href="https://yuanxzhang.github.io/paper/LLMPort-ase25.pdf">Paper</a>]<br />
    <strong>Bofei Chen</strong>, Lei Zhang, Peng Deng, Nan Wang, Haoyu Xu, Mingda Guo, Yuan Zhang, Min Yang.<br />
    In <em>Proceedings of the 40th IEEE/ACM International Conference on Automated Software Engineering</em> (<strong>ASE</strong>), 2025.
  </li>
  <li>
    <span class="pub-badge">IEEE/ACM ASE '25</span> <strong>Exploring Static Taint Analysis in LLMs: A Dynamic Benchmarking Framework for Measurement and Enhancement.</strong> [<a href="https://yuanxzhang.github.io/paper/LLMTaint-ase25.pdf">Paper</a>]<br />
    Haoran Zhao, Lei Zhang, Keke Lian, Fute Sun, <strong>Bofei Chen</strong>, Yongheng Liu, Zhiyu Wu, Yuan Zhang, Min Yang.<br />
    In <em>Proceedings of the 40th IEEE/ACM International Conference on Automated Software Engineering</em> (<strong>ASE</strong>), 2025.
  </li>
</ol>

<h3 class="pub-group-title" id="preprints-and-submissions">Preprints &amp; Manuscripts Under Review</h3>

<ol class="pub-list" start="7">
  <li>
    <span class="pub-badge pub-badge--sub">NDSS '27 (Minor Revision)</span> <strong>FCRAWL: Frontend-Logic-Guided Exploration of Client-Side-Rendered Web Applications.</strong><br />
    Ziao Li, Jiarun Dai, Yuhan Chen, Zining Li, Youkun Shi, <strong>Bofei Chen</strong>, et al.<br />
    <em>Under minor revision at Network and Distributed System Security Symposium (<strong>NDSS</strong>), 2027.</em>
  </li>
  <li>
    <span class="pub-badge pub-badge--sub">ICLR '27 (Under Review)</span> <strong>AgentCyberRange: Benchmarking Frontier AI Systems in Realistic Cyber Ranges.</strong> [<a href="https://arxiv.org/pdf/2606.14295">arXiv</a>]<br />
    Fengyu Liu, Jiarun Dai, Yihe Fan, Wuyuao Mai, Ziao Li, <strong>Bofei Chen</strong>, et al.<br />
    <em>arXiv:2606.14295; under review at International Conference on Learning Representations (<strong>ICLR</strong>), 2027.</em>
  </li>
</ol>

## 🌍 Real-World Impact {#real-world-impact}

<h3 class="pub-group-title" id="talks-and-briefings">Selected Talks &amp; Industry Briefings</h3>

- **Black Hat Asia 2025 Briefings**: Presented [*JDD: In-depth Mining of Java Deserialization Gadget Chains via Bottom-up Gadget Search and Dataflow-aided Payload Construction*](https://i.blackhat.com/Asia-25/Asia-25-JDD-Chen-InDepth-Mining-of-JavaDeserialization-GadgetChains.pdf); ranked among the **top-scoring submissions** and officially selected by the Black Hat Review Board as a [**Call-for-Papers (CFP) reference exemplar for Black Hat 2026**](https://i.blackhat.com/briefings/Black%20Hat%20Briefings%20Submission%20Samples.pdf#page=6).

<h3 class="pub-group-title" id="zero-day-vulnerabilities">Selected Zero-day Vulnerabilities</h3>

Across widely deployed open-source infrastructure (1K+ GitHub stars) and commercial enterprise software maintained by the Apache Software Foundation, Red Hat, Spring, Hugging Face, Ant Group, and Weibo, the vulnerability discovery tools I developed have uncovered **200+ confirmed zero-day vulnerabilities** and **80+ CVEs**:

- **Apache MINA Critical RCE & Supply-Chain Impact ([CVE-2024-52046](https://www.cve.org/CVERecord?id=CVE-2024-52046), <span class="cvss-crit">CVSS 10.0</span>)**: Discovered a critical **deserialization vulnerability** leading to **Remote Code Execution (RCE)** in **[Apache MINA](https://mvnrepository.com/artifact/org.apache.mina/mina-core)** *(the **#2 most popular foundational network framework on Maven**, powering core infrastructure such as Apache SSHD, FtpServer, Directory, and Camel)*. Beyond urgent upstream patches across three release lines, the flaw triggered enterprise security advisories across **Oracle** *(enabling unauthenticated takeover of **Oracle Access Manager**)*, **Dell** *(**ECS** and **ObjectScale**)*, **IBM** *(**Db2** and **Storage Defender**)*, **NetApp**, and **Red Hat**, alongside government advisories from **[Cal-CSIC](https://www.caloes.ca.gov/wp-content/uploads/Homeland-Security/Documents/Cyber-Advisories/Cal-CSIC-Cyber-Advisory-Apache-Multiple-Vulnerabilities.pdf)** and **[NCSC-NL](https://vulnerabilities.ncsc.nl/vulnerability.html?id=2024/cve-2024-52046)**.
- **Apache Dubbo Critical RCE ([CVE-2023-29234](https://github.com/advisories/GHSA-6x49-w35h-wqrj), <span class="cvss-crit">CVSS 9.8</span>)**: Discovered a critical **deserialization vulnerability** leading to **Remote Code Execution (RCE)** in **[Apache Dubbo](https://github.com/apache/dubbo)** *(a **top-5 Apache project with 42K GitHub Stars**)*. Following upstream remediation, the vulnerability was widely studied by security researchers; for example, **Tencent Security** included it in its *December 2023 Must-Patch Vulnerability List*, and **Tencent Cloud Yunding Lab** published a dedicated technical analysis.
- **jBPM (Red Hat) Enterprise RCE (CVE-2025-14238, High Impact)**: Discovered a **deserialization vulnerability** leading to **Remote Code Execution (RCE)** in **[jBPM](https://github.com/kiegroup/jbpm)** *(an upstream business-process automation engine widely deployed across **Red Hat** enterprise and government workflow systems)*, confirmed by Red Hat Product Security as a high-impact flaw and patched upstream.
- **Apache Commons JEXL & Apache Hive Sandbox Escape RCE ([CVE-2026-57611](https://www.cve.org/CVERecord?id=CVE-2026-57611))**: Discovered a **sandbox escape vulnerability** leading to **Remote Code Execution (RCE)** in **[Apache Commons JEXL](https://mvnrepository.com/artifact/org.apache.commons/commons-jexl3)** *(the **#3 most popular expression language on Maven**, depended on by 760+ artifacts)*, prompting coordinated upstream security fixes across both Commons JEXL and **[Apache Hive](https://github.com/apache/hive/pull/6592)**.
- **Spring AI (VMware / Broadcom) Expression Injection ([CVE-2026-40967](https://spring.io/security/cve-2026-40967), CVSS 8.6)**: Discovered a high-severity **expression injection vulnerability** in **[Spring AI](https://github.com/spring-projects/spring-ai)** *(the official enterprise AI framework for the Spring ecosystem)*, prompting **[urgent security releases across three active branches](https://spring.io/blog/2026/04/27/spring-ai-1-0-6-1-1-5-2-0-0-M5-available-now)** and an official VMware/Broadcom Spring security advisory.
- **Hugging Face sentence-transformers Critical RCE ([CVE-2026-68770](https://www.cve.org/CVERecord?id=CVE-2026-68770), <span class="cvss-crit">CVSS 9.8</span>)**: Discovered a critical **security-control bypass vulnerability** leading to **Remote Code Execution (RCE)** in **[sentence-transformers](https://github.com/huggingface/sentence-transformers)** *(Hugging Face's foundational embedding and RAG library with **22.6M+ monthly PyPI downloads** and **18K+ GitHub Stars**)*, patched upstream and tracked in threat advisories by **[OX Security](https://www.ox.security/ox-radar/cve/CVE-2026-68770/)**, **SentinelOne**, and **Tenable**.
- **ComfyUI Critical RCE ([CVE-2026-68771](https://www.cve.org/CVERecord?id=CVE-2026-68771), <span class="cvss-crit">CVSS 9.8</span>)**: Discovered a critical **deserialization vulnerability** leading to **Remote Code Execution (RCE)** in **[ComfyUI](https://github.com/Comfy-Org/ComfyUI)** *(the most widely adopted open-source generative AI workflow engine with **151K+ GitHub Stars**)*, highlighted in security advisories by **[Rapid7](https://www.rapid7.com/db/vulnerabilities/cve-2026-68771/)**, **[IONIX Threat Center](https://www.ionix.io/threat-center/cve-2026-68771/)**, and **SentinelOne**.

## 🏅 Honors and Awards {#honors-and-awards}

- **2025–2026**: **Black Hat Recognition** — *JDD* ranked among top-scoring briefings at **Black Hat Asia 2025** and officially selected as a **CFP reference exemplar for Black Hat 2026**
- **2026**: **National Scholarship** *(top graduate honor)*, Fudan University
- **2025**: First-Class Academic Scholarship for Doctoral Students, Fudan University
- **2024**: Outstanding Doctoral Candidate Scholarship, Fudan University
- **2023**: National First Prize, "Huawei Cup" China Graduate Cybersecurity Innovation Competition *(Challenge Track)*
- **2023 & 2024**: Academic Scholarship for Doctoral Students, Fudan University
- **2022**: Outstanding Graduate of Shaanxi Province *(**ranked 1st in both academic GPA and overall evaluation**, School of Cyber Engineering, Xidian University)*
- **2022**: 4th "Gratitude to Modern Chinese Scientists" Scholarship *(RMB 20,000)*
- **2021**: National Scholarship, Xidian University
- **2020**: National First Prize, 14th National College Information Security Contest
- **2019**: Provincial First Prize, National College Mathematics Competition

## 🎤 Academic Service {#academic-services}

- **Journal Reviewer**: *ACM Transactions on Privacy and Security (TOPS)*, 2024, 2026
- **External / Sub-Reviewer**: *ACM CCS* 2024, *IEEE S&P* 2023

## 🎋 Misc {#misc}

I play the Chinese bamboo flute and was a member of the Xidian University Folk Music Ensemble during my undergraduate years. I also enjoy Chinese folk dance.
