# CLI & Library Recipes (On-Demand Reference)

Load this file only when invoking a tool for the first time in a session or checking exact syntax.

## 1. Tectonic (LaTeX On-The-Fly)
Check if installed; if missing, install single Linux binary to `~/.local/bin`:
```bash
command -v tectonic || (mkdir -p ~/.local/bin && curl --proto '=https' --tlsv1.2 -fsSL https://drop-sh.fullyjustified.net | sh && mv tectonic ~/.local/bin/ && export PATH="$HOME/.local/bin:$PATH")
```
Compile report (auto-downloads missing TeX packages):
```bash
tectonic -X compile report.tex --outdir ./out
# or classic CLI:
tectonic report.tex
```

## 2. Python Ephemeral Execution (`uv run`)
Never install global packages with `pip`. Declare exact dependencies inline:
```bash
# Mechanical / 2D drawings / numerical modeling
uv run --with numpy,scipy,matplotlib,sympy python3 calc_and_plot.py

# Control systems (Bode, Nyquist, step metrics, LQR)
uv run --with control,scipy,matplotlib python3 control_design.py

# Electrical schematics
uv run --with schemdraw,matplotlib python3 draw_circuit.py
```

### Matplotlib 2D Drawing Defaults (Clean Technical Plans)
```python
import matplotlib.pyplot as plt
plt.rcParams.update({
    "figure.dpi": 300,
    "savefig.dpi": 300,
    "savefig.bbox": "tight",
    "font.size": 9,
    "axes.edgecolor": "#333333",
})
# Use ax.set_aspect("equal") for mechanical drawings/sections.
# Use FancyArrowPatch(arrowstyle="<->") for dimension lines.
# Reserve margin with ax.margins(0.15) to prevent clipped callouts.
```

### Python-Control Metrics Snippet
```python
import control as ct
info = ct.step_info(sys_cl)
gm, pm, wcg, wcp = ct.margin(sys_ol)
print(f"tr={info['RiseTime']:.3f}s | Mp={info['Overshoot']:.2f}% | ts={info['SettlingTime']:.3f}s | PM={pm:.1f}deg")
```

## 3. Electrical Simulation (`ngspice` Batch Mode)
Install on-demand if missing:
```bash
command -v ngspice || (sudo apt-get update -qq && sudo apt-get install -y -qq ngspice)
ngspice -b circuit.cir -o sim.log
```
Keep `.control ... wrdata out.txt v(out) ... .endc` inside the netlist to export clean numeric columns for `matplotlib`.

## 4. Architecture & Flowcharts for PDF (`d2`)
For Markdown/chat, always use native **Mermaid** blocks. For high-DPI PDF figures where Mermaid is unsupported:
```bash
command -v d2 || curl -fsSL https://d2lang.com/install.sh | sh -s --
d2 --pad 20 diagram.d2 diagram.png
```
