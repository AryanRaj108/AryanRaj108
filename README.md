<!-- CUSTOM SELF-HOSTED ANIMATED SVG HEADER -->
name: Generate Snake Animation

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Generate github-contribution-grid-snake.svg
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: AryanRaj108
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Push to output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
<!-- CREATIVE ARCHITECTURE & ROLE BADGE MATRIX -->
<p align="center">
  <img src="https://img.shields.io/badge/⚡_ROLE-Full--Stack_%26_Cloud_Engineer-0F172A?style=for-the-badge&labelColor=F43F5E" />
  <img src="https://img.shields.io/badge/☁️_CLOUD-AWS_%7C_Microsoft_Azure-0F172A?style=for-the-badge&labelColor=38BDF8" />
  <img src="https://img.shields.io/badge/🧠_DSA-LeetCode_50%2B_Streak-0F172A?style=for-the-badge&labelColor=8B5CF6" />
</p>

<!-- SOCIAL & CONTACT PILLS -->
<p align="center">
  <a href="https://www.linkedin.com/in/aryanraj20" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:aryan.raj1082004@gmail.com">
    <img src="https://img.shields.io/badge/aryan.raj1082004%40gmail.com-F43F5E?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/AryanRaj108" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-1E293B?style=for-the-badge&logo=github&logoColor=38BDF8" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=AryanRaj108&label=PROFILE%20VIEWS&color=F43F5E&style=for-the-badge" />
</p>

<p align="center">
  <img src="https://media.giphy.com/media/LnQjpWaON8nhr21vNW/giphy.gif" width="45" /> <b>Welcome to my corner of GitHub!</b>
</p>

---

### ⚡ About Me & Engineering Journey

<table>
  <tr>
    <td width="40%" align="center">
      <img src="https://media.giphy.com/media/SWoSkN6DxTszqIKEqv/giphy.gif" width="100%" alt="Developer Workspace GIF" />
    </td>
    <td width="60%">
      <ul>
        <li>🎓 <b>Education:</b> Final-year B.Tech Computer Science & Engineering student at <b>Lovely Professional University (LPU)</b>.</li>
        <li>☁️ <b>Cloud & DevOps:</b> Selected for an <b>AWS Cloud Computing Internship</b>; experienced with AWS (EC2, VPC, IAM, S3) and Microsoft Azure (VMs, AKS, VNet Peering, Key Vault).</li>
        <li>🧠 <b>Competitive Coding:</b> Earned the <b>LeetCode 50-Day Streak Badge</b> and hold <b>3-Star Java</b> & <b>2-Star Python</b> ratings on HackerRank.</li>
        <li>📜 <b>Certifications & IP:</b> Certified in NPTEL's 12-week <i>Social Networks</i> course and drafted patent documentation for an AI-driven Smart Visitor Detection system.</li>
        <li>🤝 <b>Status:</b> Actively seeking <b>Software Engineer, Full-Stack, and Cloud/DevOps</b> roles.</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />
</p>

### 🚀 Featured Systems & Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">🛣️ SafeRoute — Road Intelligence Platform</h4>
      <p align="center">
        <code>Full-Stack</code> <code>AWS / Azure</code> <code>Cloud Databases</code>
      </p>
      <p>A cloud-hosted traveler safety web platform that aggregates historical road accident telemetry, safety incident records, active road hazards, and nearby emergency services into an actionable route-intelligence dashboard.</p>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">🤖 AI Coding Mentor</h4>
      <p align="center">
        <code>Python</code> <code>PHP</code> <code>JavaScript</code> <code>MySQL</code> <code>AI API</code>
      </p>
      <p>An interactive developer mentorship platform built across web and mobile interfaces that analyzes user-submitted source code in real time, delivering automated code reviews, debugging guidance, and personalized algorithmic hints.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">📚 EduPulse — Adaptive Learning Engine</h4>
      <p align="center">
        <code>C#</code> <code>.NET</code> <code>Visual Studio</code> <code>OOP</code>
      </p>
      <p>An adaptive learning and academic remediation application engineered in C# that dynamically evaluates student comprehension and tailors targeted practice modules to close knowledge gaps.</p>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">🔔 Smart Visitor Detection System</h4>
      <p align="center">
        <code>Computer Vision</code> <code>IoT</code> <code>Patent Drafted</code>
      </p>
      <p>An intelligent, weather-hardened doorbell detection architecture designed to accurately distinguish human visitors from animals under harsh environmental conditions.</p>
    </td>
  </tr>
</table>

---

### 🛠️ Tech Stack & Cloud Arsenal

<table>
  <tr>
    <td width="65%" valign="middle">
      <b>💻 Programming Languages</b><br/>
      <img src="https://skillicons.dev/icons?i=cpp,c,java,py,cs,js&theme=dark" /><br/><br/>
      <b>🌐 Web Frameworks & Databases</b><br/>
      <img src="https://skillicons.dev/icons?i=html,css,bootstrap,php,mysql,postgres,mongodb&theme=dark" /><br/><br/>
      <b>☁️ Cloud, Containers & DevOps</b><br/>
      <img src="https://skillicons.dev/icons?i=aws,azure,docker,git,github,linux,vscode,visualstudio&theme=dark" />
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="https://media.giphy.com/media/13HgwGsXF0aiGY/giphy.gif" width="100%" alt="Coding Animation GIF" />
    </td>
  </tr>
</table>

---

### 📊 Live GitHub Telemetry

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=AryanRaj108&show_icons=true&theme=radical&hide_border=true&bg_color=0F172A&title_color=F43F5E&icon_color=38BDF8&text_color=E2E8F0" alt="GitHub Stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=AryanRaj108&layout=compact&theme=radical&hide_border=true&bg_color=0F172A&title_color=F43F5E&text_color=E2E8F0" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=AryanRaj108&theme=radical&hide_border=true&background=0F172A&ring=F43F5E&fire=38BDF8&currStreakLabel=F43F5E" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=AryanRaj108&bg_color=0F172A&color=38BDF8&line=F43F5E&point=FFFFFF&area=true&area_color=881337&hide_border=true" width="95%" alt="Contribution Graph" />
</p>

---

### 💡 Engineering Philosophy

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical"e=Make%20it%20work%2C%20make%20it%20right%2C%20make%20it%20fast.&author=Kent%20Beck" alt="Dev Quote" />
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />
</p>
