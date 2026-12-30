name: Build my profile

on:
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Write README
        run: |
          cat > README.md <<'README'
          <div align="center">

          <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:090979,50:0077B6,100:00D4FF&height=220&section=header&text=DEEPAK%20SINGH&fontSize=65&fontColor=ffffff&fontAlignY=38&animation=twinkling&desc=OTT%20HUB%20ENGINEER%20%7C%20DIGITAL%20STREAMING&descSize=18&descAlignY=60&descColor=ffffff" alt="Deepak Singh"/>

          <img width="100%" src="./assets/tech-pop.svg" alt="AWS, Linux, Docker, Kubernetes, Terraform, Grafana, Jenkins CI/CD"/>

          <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=22&duration=3000&pause=1000&color=00D4FF&center=true&vCenter=true&width=750&lines=Hello%2C+I'm+Deepak+Singh+%F0%9F%91%8B;OTT+Hub+Engineer+%7C+Digital+Streaming;Networking+%7C+AWS+%7C+Linux;DevOps+%7C+Docker+%7C+Cloud+Computing;Building+%E2%80%A2+Automating+%E2%80%A2+Learning" alt="Typing intro"/>

          <p>
          <a href="#-about-me"><img src="https://img.shields.io/badge/About-090979?style=for-the-badge"/></a>
          <a href="#-experience"><img src="https://img.shields.io/badge/Experience-023E8A?style=for-the-badge"/></a>
          <a href="#%EF%B8%8F-tech-stack"><img src="https://img.shields.io/badge/Tech_Stack-0077B6?style=for-the-badge"/></a>
          <a href="#-projects"><img src="https://img.shields.io/badge/Projects-0096C7?style=for-the-badge"/></a>
          <a href="#-connect"><img src="https://img.shields.io/badge/Connect-00B4D8?style=for-the-badge"/></a>
          </p>

          <img src="https://komarev.com/ghpvc/?username=deepaksrt&label=PROFILE%20VISITORS&color=00D4FF&style=flat-square" alt="Profile visitors"/>

          </div>

          <img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:090979,50:00D4FF,100:00FFA3&height=3"/>

          ## 🚀 About Me

          ```yaml
          name: Deepak Singh
          role: OTT Hub Engineer
          domain: Digital Streaming
          works_with: [SRT, HLS, RTMP, UDP, Linux, Networking]
          exploring: [AWS, DevOps, CI/CD, Automation]
          learning: [Docker, Containerization]
          goal: Cloud & DevOps Engineer
          ```

          ## 💼 Experience

          ### 📡 OTT Hub Engineer · Digital Streaming `Current`

          | Area | What I do |
          |:---|:---|
          | 🎥 **Live Streaming** | Manage OTT operations and live delivery over SRT, HLS, RTMP and UDP |
          | ☁️ **Cloud Workflows** | Work with AWS Elemental and CloudFront |
          | 🔧 **Troubleshooting** | Monitor live feeds; fix streaming and network connectivity issues |
          | 📈 **Monitoring** | Track infrastructure and services with Zabbix |
          | 🤝 **Coordination** | Work with clients and internal technical teams |

          ## 🛠️ Tech Stack

          <div align="center">

          | ☁️ Cloud & Infra | ⚙️ DevOps & Automation | 📊 Web & Monitoring |
          |:---:|:---:|:---:|
          | <img src="https://skillicons.dev/icons?i=aws,linux,ubuntu,docker,terraform&perline=3"/> | <img src="https://skillicons.dev/icons?i=jenkins,kubernetes,git,github,bash,python&perline=3"/> | <img src="https://skillicons.dev/icons?i=nginx,prometheus,grafana&perline=3"/> |

          **📺 Streaming**

          <img src="https://img.shields.io/badge/SRT-0077B6?style=for-the-badge"/> <img src="https://img.shields.io/badge/HLS-00A86B?style=for-the-badge"/> <img src="https://img.shields.io/badge/RTMP-6A5ACD?style=for-the-badge"/> <img src="https://img.shields.io/badge/UDP-FF8C00?style=for-the-badge"/> <img src="https://img.shields.io/badge/AWS%20Elemental-232F3E?style=for-the-badge"/>

          </div>

          ## 📚 Currently Learning

          | Technology | Focus |
          |:---|:---|
          | ☁️ AWS | Cloud Infrastructure |
          | 🐧 Linux | System Administration |
          | 🐳 Docker | Containerization |
          | ☸️ Kubernetes | Container Orchestration |
          | ⚙️ Jenkins | CI/CD Automation |
          | 🏗️ Terraform | Infrastructure as Code |
          | 🌐 Networking | CCNA & Cloud Networking |
          | 💻 Bash | Shell Scripting |

          ## 🚀 Projects

          | Project | Description |
          |:---|:---|
          | 🐳 Docker | Containerization & Deployment |
          | ☁️ AWS | Cloud Infrastructure Practice |
          | ⚙️ CI/CD Pipeline | Build & Deployment Automation |
          | 🐧 Linux | System Administration |
          | 🌐 Networking Labs | Configuration & Troubleshooting |

          > 🔨 More hands-on projects coming soon!

          ## 📊 GitHub Analytics

          <div align="center">

          <img width="49%" src="https://github-readme-stats.vercel.app/api?username=deepaksrt&show_icons=true&theme=tokyonight&hide_border=true"/>
          <img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=deepaksrt&layout=compact&theme=tokyonight&hide_border=true"/>

          <img width="75%" src="https://streak-stats.demolab.com?user=deepaksrt&theme=tokyonight&hide_border=true"/>

          ### 🐍 Contribution Snake

          <img width="100%" src="https://raw.githubusercontent.com/deepaksrt/deepaksrt/output/github-contribution-grid-snake-dark.svg" alt="Contribution snake"/>

          </div>

          ## 🤝 Connect

          <div align="center">

          <a href="https://github.com/deepaksrt"><img src="https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=00D4FF"/></a>
          <a href="https://www.linkedin.com/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge"/></a>

          ### 💻 Learn • Build • Automate • Grow

          <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00FFA3,50:0077B6,100:090979&height=130&section=footer&animation=twinkling"/>

          </div>
          README

      - name: Create animated logos
        run: |
          python3 - <<'EOF'
          import base64, pathlib, urllib.request

          TOOLS = [("aws", "AWS"), ("linux", "Linux"), ("docker", "Docker"),
                   ("kubernetes", "Kubernetes"), ("terraform", "Terraform"),
                   ("grafana", "Grafana"), ("jenkins", "Jenkins CI/CD")]

          STYLE = """
          .pop{animation:pop 8s cubic-bezier(.3,1.4,.5,1) infinite both}
          .float{animation:float 2.4s ease-in-out infinite}
          .pop,.float{transform-box:fill-box;transform-origin:center}
          text{font:600 13px Arial,sans-serif;fill:#00B4D8}
          @keyframes pop{0%{transform:scale(0);opacity:0}8%{transform:scale(1.2);opacity:1}
          12%,92%{transform:scale(1);opacity:1}100%{transform:scale(0);opacity:0}}
          @keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-7px)}}
          """

          def fetch(name):
              req = urllib.request.Request(f"https://skillicons.dev/icons?i={name}",
                                           headers={"User-Agent": "Mozilla/5.0"})
              with urllib.request.urlopen(req, timeout=30) as r:
                  return base64.b64encode(r.read()).decode()

          parts = []
          for i, (slug, label) in enumerate(TOOLS):
              d = i * 0.25
              parts.append(
                  f'<g transform="translate({20 + i * 115},18)">'
                  f'<g class="pop" style="animation-delay:{d}s">'
                  f'<g class="float" style="animation-delay:{d}s">'
                  f'<image x="23" width="64" height="64" href="data:image/svg+xml;base64,{fetch(slug)}"/>'
                  f'<text x="55" y="88" text-anchor="middle">{label}</text>'
                  '</g></g></g>')

          pathlib.Path("assets").mkdir(exist_ok=True)
          pathlib.Path("assets/tech-pop.svg").write_text(
              '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 840 130">'
              f'<style>{STYLE}</style>{"".join(parts)}</svg>', encoding="utf-8")
          EOF

      - name: Save changes
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add README.md assets/tech-pop.svg
          git diff --cached --quiet || git commit -m "Update profile"
          git push
