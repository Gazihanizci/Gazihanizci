<div align="center">

<!-- Üst Dalga Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,45:4c1d95,100:0891b2&height=190&section=header&text=Gazihan%20%C4%B0zci&fontSize=50&fontColor=ffffff&animation=twinkling&desc=Computer%20Engineer%20%7C%20Java%20%26%20Spring%20Boot%20%7C%20AppSec%20%26%20AI&descAlignY=74&descSize=17" width="100%" alt="Gazihan İzci Banner" />

<!-- Dinamik Yazı Animasyonu -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=2600&pause=850&color=22D3EE&center=true&vCenter=true&width=780&lines=Java+21+%26+Spring+Boot+Backend+Architect;Multi-Step+Workflow+Engine+%26+RBAC+Systems;Web+AppSec%2C+CAPT+%26+Post-Quantum+Crypto+R%26D;Flutter+%26+React+Native+Cross-Platform+Apps;gazihanizci.com.tr+%E2%80%94+Full+Portfolio" alt="Typing SVG" />
</a>

<br />

<!-- Rozetler -->
<p>
  <a href="https://gazihanizci.com.tr">
    <img src="https://img.shields.io/badge/Portfolio-gazihanizci.com.tr-0891B2?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Gazihanizci&label=VIEWS&color=0891b2&style=for-the-badge" />
  <img src="https://img.shields.io/github/followers/Gazihanizci?label=FOLLOWERS&color=6d28d9&style=for-the-badge" />
  <img src="https://img.shields.io/github/stars/Gazihanizci?affiliations=OWNER&label=STARS&color=d97706&style=for-the-badge" />
</p>

<!-- Java & Güvenlik Odaklı Öne Çıkan Rozetler -->
<p>
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20Security-JWT%20%26%20RBAC-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" />
  <img src="https://img.shields.io/badge/Hibernate%20%2F%20JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" />
  <img src="https://img.shields.io/badge/CAPT-Penetration%20Tester-DC2626?style=flat-square&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/PQC-CRYSTALS--Kyber-7C3AED?style=flat-square&logo=letsencrypt&logoColor=white" />
</p>

</div>

---

## 👨‍💻 About & Engineering Profile

<table>
  <tr>
    <td width="56%" valign="top">
      <h3>Bilgisayar Mühendisi • Backend, Güvenlik &amp; Uygulamalı AI</h3>
      <ul>
        <li>☕ <b>Java &amp; Spring Boot</b> merkezli ölçeklenebilir REST API, katmanlı mimari ve iş akışı motorları geliştiriyorum.</li>
        <li>🔐 <b>Security-by-Design</b> yaklaşımıyla JWT/RBAC, saldırı yüzeyi azaltma, tersine mühendislik ve kriptografi araştırmaları yürütüyorum.</li>
        <li>📱 <b>Flutter &amp; React Native</b> ile uçtan uca mobil istemciler; <b>React &amp; TypeScript</b> ile web arayüzleri kurguluyorum.</li>
        <li>🧠 <b>1D-CNN, NLP ve finansal veri analizi</b> alanlarında deneysel ve Ar-Ge odaklı modeller üretiyorum.</li>
        <li>🌍 Tüm projeler, vaka analizleri ve özgeçmiş detayları: <a href="https://gazihanizci.com.tr"><b>gazihanizci.com.tr</b></a></li>
      </ul>
    </td>
    <td width="44%" align="center" valign="middle">
      <img src="https://github-readme-stats.vercel.app/api?username=Gazihanizci&show_icons=true&theme=tokyonight&hide_border=true&bg_color=090d16&ring_color=22d3ee&title_color=22d3ee&icon_color=a78bfa" width="100%" alt="GitHub Stats" />
    </td>
  </tr>
</table>

---

## ☕ Java &amp; Backend Architecture Graph

```mermaid
flowchart LR
    subgraph Clients["Clients"]
        WEB["React / TS Web"]
        MOB["Flutter & RN Mobile"]
        EXT["External / Webhook"]
    end

    subgraph Edge["Gateway & Security"]
        GW["API Gateway / CORS"]
        SEC["Spring Security · JWT · RBAC"]
    end

    subgraph Core["Java 21 · Spring Boot Core"]
        API["REST / OpenAPI Controllers"]
        WF["Workflow Engine\n(Multi-Step · SLA · Subflows)"]
        JPA["Hibernate / JPA · Tx"]
        EVT["Event / Audit & PDF Export"]
    end

    subgraph Data["Persistence & Infra"]
        SQL[("MySQL / PostgreSQL")]
        DOC["Docker · Linux · CI/CD"]
    end

    WEB --> GW
    MOB --> GW
    EXT --> GW
    GW --> SEC --> API
    API --> WF --> JPA --> SQL
    WF --> EVT --> DOC
