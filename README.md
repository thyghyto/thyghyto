from xml.sax.saxutils import escape

CARDS = {
    "frontend": ("FRONTEND", ["HTML5", "CSS3", "JavaScript", "React"]),
    "backend": ("BACKEND & BANCO DE DADOS", ["Python", "PHP", "MariaDB", "SQL", "JSON"]),
    "ferramentas": ("FERRAMENTAS & SISTEMAS", ["Git", "GitHub", "Linux", "Windows", "VS Code"]),
    "hardware": ("HARDWARE & GAMEDEV", ["Arduino", "Pygame", "Ren'Py"]),
}
W, PAD, PH, GAP, TOP = 420, 22, 26, 8, 78

def layout(skills):
    x, y, out = PAD, TOP, []
    for s in skills:
        w = int(len(s) * 7.6 + 30)
        if x + w > W - PAD:
            x, y = PAD, y + PH + GAP
        out.append((s, x, y, w))
        x += w + GAP
    return out, y + PH + 24

laid = {k: layout(v[1]) for k, v in CARDS.items()}
H = max(h for _, h in laid.values())

for key, (title, _) in CARDS.items():
    pills, _ = laid[key]
    p = []
    for s, x, y, w in pills:
        p.append(f'<g><rect x="{x}" y="{y}" width="{w}" height="{PH}" rx="3" fill="#121212" stroke="#4a4a4a"/>'
                 f'<text x="{x+12}" y="{y+17}" fill="#b8b8b8" font-family="Consolas,Menlo,monospace" font-size="12">'
                 f'<tspan fill="#7a1f2b">†</tspan> {escape(s)}</text></g>')
    svg = f'''<svg xmlns="http://www.w3.org/2000/svg" width="{W}" height="{H}" viewBox="0 0 {W} {H}">
<defs>
<linearGradient id="bg" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#232323"/><stop offset="1" stop-color="#0a0a0a"/></linearGradient>
<linearGradient id="ln" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#7a1f2b" stop-opacity="0"/><stop offset=".5" stop-color="#7a1f2b"/><stop offset="1" stop-color="#7a1f2b" stop-opacity="0"/></linearGradient>
</defs>
<rect x="1" y="1" width="{W-2}" height="{H-2}" rx="6" fill="url(#bg)" stroke="#3a3a3a"/>
<rect x="7" y="7" width="{W-14}" height="{H-14}" rx="3" fill="none" stroke="#2a2a2a"/>
<g fill="#5a5a5a" font-family="Georgia,'Times New Roman',serif" font-size="14">
<text x="12" y="23">✠</text><text x="{W-26}" y="23">✠</text>
<text x="12" y="{H-12}">✠</text><text x="{W-26}" y="{H-12}">✠</text></g>
<text x="{W/2}" y="46" text-anchor="middle" fill="#d0d0d0" font-family="Georgia,'Times New Roman',serif" font-size="16" letter-spacing="3" font-weight="bold">{escape(title)}</text>
<rect x="{PAD}" y="56" width="{W-2*PAD}" height="1.5" fill="url(#ln)"/>
{chr(10).join(p)}
</svg>'''
    open(f"assets/card-{key}.svg", "w", encoding="utf-8").write(svg)

open("assets/divider.svg", "w", encoding="utf-8").write('''<svg xmlns="http://www.w3.org/2000/svg" width="900" height="24" viewBox="0 0 900 24">
<defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#3a3a3a" stop-opacity="0"/><stop offset=".5" stop-color="#7a1f2b"/><stop offset="1" stop-color="#3a3a3a" stop-opacity="0"/></linearGradient></defs>
<rect x="0" y="11" width="900" height="1.5" fill="url(#g)"/>
<text x="450" y="17" text-anchor="middle" fill="#8a8a8a" font-family="Georgia,serif" font-size="16" style="paint-order:stroke" stroke="#0d1117" stroke-width="8">✠</text>
</svg>''')
