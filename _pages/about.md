---
permalink: /
title: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

## 👩🏻‍🎓 About Me {#about-me}

I am a Ph.D. candidate in the College of Computer Science and Artificial Intelligence at **Fudan University**, advised by Prof. Min Yang, Prof. Yuan Zhang, and Prof. Lei Zhang. From October 2025 to August 2026, I was a visiting Ph.D. student in the Whiting School of Engineering at **Johns Hopkins University**, advised by Prof. Yinzhi Cao. Prior to Fudan, I received my B.Eng. in Cyberspace Security *(Elite Program)* from **Xidian University** in 2022.

My research focuses on **automated vulnerability detection and exploitation in complex, evolving software systems**. By synergizing static and dynamic program analysis with constrained large language models, I build techniques that automatically extract security-relevant semantics, search and compose multi-step program behaviors into end-to-end attack chains, and synthesize execution-verified exploit payloads. Across widely deployed open-source infrastructure and enterprise software, my systems have uncovered **200+ zero-day vulnerabilities** and **80+ CVEs** (including multiple critical CVSS 9.8–10.0 flaws).

Toward long-term **self-evolving vulnerability governance**, I investigate closed-loop frameworks that distill validated knowledge from vulnerability discovery, exploit verification, and patch porting into reusable semantic specifications that continually strengthen downstream analysis. I also study emerging attack surfaces in **AI agent systems**, targeting security risks across agent planning, tool invocation, and host execution boundaries.

## 🔥 News {#news}

<ul class="news-list">
  <li><span class="news-date">[2026]</span> Awarded the <strong>National Scholarship</strong> <em>(top graduate honor)</em> at Fudan University.</li>
  <li><span class="news-date">[2026]</span> Our paper on third-party (de)serialization gadget-chain detection (<strong>OmniSpecter</strong>) was accepted to <strong>IEEE S&amp;P 2027</strong> <em>(acceptance rate: 15.8%)</em>.</li>
  <li><span class="news-date">[2026]</span> Our paper on patch-guided Java API security rule extraction (<strong>VulGenie</strong>) was accepted to <strong>USENIX Security 2026</strong> <em>(software security track: 10.9%)</em>.</li>
  <li><span class="news-date">[2026]</span> <strong>JDD</strong> was officially selected as a <strong>CFP reference exemplar for Black Hat 2026</strong>, following its top-scoring briefing at <strong>Black Hat Asia 2025</strong>.</li>
  <li><span class="news-date">[2025]</span> Two papers (<strong>LLMPort</strong> and <strong>LLMTaint</strong>) were accepted to <strong>IEEE/ACM ASE 2025</strong>.</li>
</ul>

## 🎓 Education {#education}

- **Fudan University**, Ph.D. in Cyberspace Security, *College of Computer Science and Artificial Intelligence*, Sep 2022 – Jun 2027 *(Expected)*
  * Advisors: Prof. Min Yang, Prof. Yuan Zhang, Prof. Lei Zhang
- **Johns Hopkins University**, Visiting Ph.D. Student in Cyberspace Security, *Whiting School of Engineering*, Oct 2025 – Aug 2026
  * Advisor: Prof. Yinzhi Cao
- **Xidian University**, B.Eng. in Cyberspace Security *(Elite Program)*, *School of Cyber Engineering*, Sep 2018 – Jun 2022

## 🔍 Research Interests {#research-interests}

- Software and System Security
- Automated Vulnerability Detection and Exploitation
- AI-Assisted Program Analysis
- Software Supply Chain and AI Agent Security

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
    <span class="pub-badge">Black Hat Asia '25</span> <strong>JDD: In-depth Mining of Java Deserialization Gadget Chains via Bottom-up Gadget Search and Dataflow-aided Payload Construction.</strong> [<a href="https://blackhat.com/asia-25/briefings/schedule/#jdd-in-depth-mining-of-java-deserialization-gadget-chains-via-bottom-up-gadget-search-and-dataflow-aided-payload-construction-44141">Briefing</a>]<br />
    <strong>Bofei Chen</strong>, Lei Zhang, Xinyou Huang, Yinzhi Cao, Yuan Zhang, Min Yang.<br />
    <strong>Black Hat Asia</strong>, 2025. <em>(One of the top-scoring submissions; officially selected as a <strong>CFP reference exemplar for Black Hat 2026</strong>)</em>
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

- **Black Hat Recognition & Open-Source Adoption ([JDD](https://github.com/fdu-sec/JDD), 210+ GitHub Stars)**: Ranked among the **top-scoring submissions at [Black Hat Asia 2025](https://blackhat.com/asia-25/briefings/schedule/#jdd-in-depth-mining-of-java-deserialization-gadget-chains-via-bottom-up-gadget-search-and-dataflow-aided-payload-construction-44141)** and officially designated by the Black Hat Review Board as a **Call-for-Papers (CFP) reference exemplar for Black Hat 2026**.
- **Apache MINA — Critical Remote Code Execution ([CVE-2024-52046](https://www.cve.org/CVERecord?id=CVE-2024-52046), <span class="cvss-crit">CVSS 10.0</span>)**: Discovered a maximum-severity **Remote Code Execution (RCE)** vulnerability in **[Apache MINA](https://mvnrepository.com/artifact/org.apache.mina/mina-core)**, the **#2 most popular network application framework on Maven** powering foundational infrastructure such as Apache SSHD, FtpServer, and Camel. The disclosure prompted emergency upstream security releases across three major branches and a statewide advisory from the **[California Cybersecurity Integration Center (Cal-CSIC)](https://www.caloes.ca.gov/wp-content/uploads/Homeland-Security/Documents/Cyber-Advisories/Cal-CSIC-Cyber-Advisory-Apache-Multiple-Vulnerabilities.pdf)** alerting government agencies and critical infrastructure partners.
- **Apache Dubbo — Critical Remote Code Execution ([CVE-2023-29234](https://github.com/advisories/GHSA-6x49-w35h-wqrj), <span class="cvss-crit">CVSS 9.8</span>)**: Discovered a critical **Remote Code Execution (RCE)** vulnerability in **[Apache Dubbo](https://github.com/apache/dubbo)**, a **top-5 Apache RPC and microservices framework (41.6K+ GitHub stars, 26K+ forks)** widely deployed across large-scale cloud, fintech, telecom, and e-commerce production clusters, driving codebase-wide upstream security remediation and an official Apache advisory.
- **jBPM (Red Hat) — Enterprise Remote Code Execution (CVE-2025-14238, High Impact)**: Discovered a **Remote Code Execution (RCE)** vulnerability in **[jBPM](https://github.com/kiegroup/jbpm)**, a leading business process automation engine **upstream of Red Hat enterprise products** and widely deployed across enterprise and government workflow systems; confirmed and resolved by **Red Hat Product Security** as a high-impact flaw.

## 🛡️ Selected Zero-day Vulnerabilities {#zero-day-vulnerabilities}

Across widely deployed open-source infrastructure (1K+ GitHub stars) and commercial enterprise software maintained by the Apache Software Foundation, Red Hat, Spring, Ant Group, and Weibo, my systems have uncovered **200+ confirmed zero-day vulnerabilities** and **80+ CVEs**:

| CVE | Project | Impact & Severity |
| --- | --- | --- |
| [CVE-2024-52046](https://www.cve.org/CVERecord?id=CVE-2024-52046) | [Apache MINA](https://mvnrepository.com/artifact/org.apache.mina/mina-core) *(Rank 2 in Network App Frameworks on Maven)* | RCE · <span class="cvss-crit">CVSS 10.0</span> |
| [CVE-2023-29234](https://github.com/advisories/GHSA-6x49-w35h-wqrj) | [Apache Dubbo](https://github.com/apache/dubbo) | RCE · <span class="cvss-crit">CVSS 9.8</span> |
| CVE-2025-14238 | [jBPM (Red Hat)](https://github.com/kiegroup/jbpm) | RCE · Upstream of Red Hat products *(acknowledged as high risk)* |
| [CVE-2026-40967](https://spring.io/security/cve-2026-40967) | [Spring AI](https://github.com/spring-projects/spring-ai) | Expression Injection · **CVSS 8.6** |
| [CVE-2026-41856](https://spring.io/security/cve-2026-41856/) | [Spring for GraphQL](https://github.com/spring-projects/spring-graphql) | Authorization Bypass · **CVSS 7.5** |
| [CVE-2024-7885](https://github.com/advisories/GHSA-9623-mqmm-5rcf) | [Undertow (Red Hat)](https://github.com/undertow-io/undertow) | Information Leak · **CVSS 7.5** |
| CVE-2026-57611 | [Apache Commons JEXL](https://github.com/apache/commons-jexl), [Apache Hive](https://github.com/apache/hive) | RCE |
| [CVE-2024-46983](https://github.com/advisories/GHSA-c459-2m73-67hj) | [SOFABolt (Ant Group)](https://github.com/sofastack/sofa-bolt) | RCE |
| [CVE-2023-41331](https://github.com/sofastack/sofa-rpc/security/advisories/GHSA-chv2-7hxj-2j86), [CVE-2024-23636](https://github.com/advisories/GHSA-7q8p-9953-pxvr) | [SOFARPC (Ant Group)](https://github.com/sofastack/sofa-rpc) | RCE |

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

## 🎤 Teaching, Mentoring, and Academic Service {#academic-services}

- **Teaching Assistant**: *Cybersecurity Attack and Defense* (Undergraduate Course, 40 students), Fudan University
- **Research Mentoring**: Mentored junior graduate students on vulnerability detection and patch porting projects published at *USENIX Security* and *IEEE/ACM ASE*
- **Journal Reviewer**: *ACM Transactions on Privacy and Security (TOPS)*, 2024, 2026
- **External / Sub-Reviewer**: *ACM CCS* 2024, *IEEE S&P* 2023

## 🎋 Misc {#misc}

I play the Chinese bamboo flute and was a member of the Xidian University Folk Music Ensemble during my undergraduate years. I also enjoy Chinese folk dance.
