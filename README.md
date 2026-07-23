# ⭐ Star Shooter

Blast the falling stars. Rack up points. A free browser game — no install, no build step.

## Play locally

Double-click `index.html`, or serve it:

```bash
cd ~/AI/projects/star-shooter
python3 -m http.server 8137
# open http://localhost:8137
```

## Controls

| Input | Action |
|-------|--------|
| ← → or A / D | Move ship |
| SPACE or click | Shoot |
| R | Restart after game over |
| Touch | Drag to move, auto-fires |

## Scoring

- Regular star: **+10**
- Gold star (orange, faster): **+50**
- Star hits your ship: **-1 life** (3 lives total)
- Stars fall faster the longer you survive

Best score is saved in the browser.

## Deploy

Static site — push to GitHub, then `vercel --prod` from this folder.
