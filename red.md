"""Builds assets/tech-pop.svg: tool logos that pop up one by one.
Icons are downloaded from skillicons.dev and embedded, because GitHub
does not load external images from inside an SVG."""
import base64
import pathlib
import urllib.request

TOOLS = [("aws", "AWS"), ("linux", "Linux"), ("docker", "Docker"),
         ("kubernetes", "Kubernetes"), ("terraform", "Terraform"),
         ("grafana", "Grafana"), ("jenkins", "Jenkins CI/CD")]

STYLE = """
.pop{animation:pop 8s cubic-bezier(.3,1.4,.5,1) infinite both}
.float{animation:float 2.4s ease-in-out infinite}
.pop,.float{transform-box:fill-box;transform-origin:center}
text{font:600 13px 'Segoe UI',Arial,sans-serif;fill:#00B4D8}
@keyframes pop{0%{transform:scale(0);opacity:0}8%{transform:scale(1.2);opacity:1}
12%,92%{transform:scale(1);opacity:1}100%{transform:scale(0);opacity:0}}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-7px)}}
"""

def fetch(name):
    req = urllib.request.Request(f"https://skillicons.dev/icons?i={name}",
                                 headers={"User-Agent": "Mozilla/5.0"})
    with urllib.request.urlopen(req, timeout=30) as r:
        return base64.b64encode(r.read()).decode()

def main():
    parts = []
    for i, (slug, label) in enumerate(TOOLS):
        delay = i * 0.25
        parts.append(
            f'<g transform="translate({20 + i * 115},18)">'
            f'<g class="pop" style="animation-delay:{delay}s">'
            f'<g class="float" style="animation-delay:{delay}s">'
            f'<image x="23" width="64" height="64" href="data:image/svg+xml;base64,{fetch(slug)}"/>'
            f'<text x="55" y="88" text-anchor="middle">{label}</text>'
            '</g></g></g>')
    svg = ('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 840 130" width="840" height="130">'
           f'<style>{STYLE}</style>{"".join(parts)}</svg>')
    out = pathlib.Path("assets/tech-pop.svg")
    out.parent.mkdir(exist_ok=True)
    out.write_text(svg, encoding="utf-8")
    print("Created", out)

if __name__ == "__main__":
    main()
