# Crisp `2×` Retina Screenshots & Cache-Busting Guide

> **Purpose:** A beginner-friendly, step-by-step guide explaining how to capture **razor-sharp `2×` Retina screenshots** of any live web project, replace blurry `1×` images in your Next.js portfolio, **guarantee instant updates past every cache layer**, and deploy them cleanly to **[https://briankuria.co.ke](https://briankuria.co.ke)**.
>
> Everything below is based directly on the exact workflow used to upgrade **Kagua-Afya** from blurry `1024px` images to crisp `3200×1800` / `2880×1800` / `3520×2200` Retina PNGs.

---

## Table of Contents

1. [The Big Picture (Why Screenshots Looked Blurry & Why Old Images Stick)](#1-the-big-picture-why-screenshots-looked-blurry--why-old-images-stick)
2. [Choosing the Right Resolution & Aspect Ratio](#2-choosing-the-right-resolution--aspect-ratio)
3. [One-Time Prerequisites Check](#3-one-time-prerequisites-check)
4. [Method A (Manual, Zero Code): Chrome DevTools `2×` Capture](#4-method-a-manual-zero-code-chrome-devtools-2-capture)
5. [Method B (Automated): Headless Chrome + Python CDP Script](#5-method-b-automated-headless-chrome--python-cdp-script)
6. [How to Handle Tall Pages Without Cropping](#6-how-to-handle-tall-pages-without-cropping)
7. [Replacing Images in Your Portfolio (Cache-Safe Workflow)](#7-replacing-images-in-your-portfolio-cache-safe-workflow)
8. [Verifying, Pushing to GitHub & Syncing Your Oracle VM](#8-verifying-pushing-to-github--syncing-your-oracle-vm)
9. [Troubleshooting & Common Mistakes](#9-troubleshooting--common-mistakes)
10. [Quick Checklist for Future Projects](#10-quick-checklist-for-future-projects)
11. [Bonus: Copy-Paste Prompt to Have an AI Do This for You](#11-bonus-copy-paste-prompt-to-have-an-ai-do-this-for-you)

---

## 1. The Big Picture (Why Screenshots Looked Blurry & Why Old Images Stick)

There are **two separate problems** that people constantly run into with portfolio screenshots:

### Problem 1: Why the Old Screenshots Looked Low Quality
- Many automated browser tools shrink screenshots down to **`1024px` wide at `1×` resolution**.
- On a dense dashboard with small `10–12px` fonts, thin table lines, SVG maps, and chart axes, `1024px` throws away fine pixel detail—so text looks soft or fuzzy, especially on laptop Retina screens or when zoomed inside your portfolio's lightbox (which zooms up to `300%`).
- **Why NOT use an AI image upscaler?** Upscalers are great for photos of people or landscapes, but **bad for UI screenshots**—they guess missing pixels and warp tiny numbers (turning `Z=+5.57` or `KE-42` into weird squiggles).
- **The right fix:** Capture the live page natively at **`deviceScaleFactor: 2` (2× DPR / Retina)**. The browser itself draws every font, line, and SVG chart with **4× as many pixels** (double the width × double the height). Zero guesswork, crystal-clear text.

```text
Normal 1× Screenshot (1024 × 599)   → ~0.6 million pixels  → Blurry small text
Native 2× Retina    (2880 × 1800)   → ~5.2 million pixels  → Razor sharp even zoomed in
```

### Problem 2: Why Replacing a File Doesn't Always Update on Your Live Site
When you overwrite `public/images/projects/kagua-afya/cover.png` with a new file using the **exact same filename**, your site sits behind **3 cache layers**:

```text
[Visitor's Browser Cache] → [Cloudflare / Nginx Cache] → [Next.js .next/cache/images/] → [Your PNG]
```

1. **Next.js Server Cache (`.next/cache/images/`):** `next/image` saves optimized AVIF/WebP copies on disk keyed by the **URL path**, width, and quality—**not** by checking if the file contents changed. Running `npm run build` and `pm2 reload` does **not** wipe that cache.
2. **Browser Cache:** Anyone who already visited the page still has the old image saved locally under the same URL.
3. **CDN / Proxy Cache (Cloudflare / Nginx):** Proxies in front of `briankuria.co.ke` also cache by URL and can keep serving the old blurry copy until TTL expires or you purge it manually.

**The easiest, bulletproof fix — Filename Versioning ("Cache Busting"):**
Instead of overwriting `cover.png`, **delete `cover.png`** and save the new file as **`cover-2x.png`** (and next time, `cover-v3.png`, etc.), then update the path in `src/data/projects.ts`.

Because the URL changes, **all three cache layers immediately treat it as a brand-new image** and serve the sharp version on the very first visit—no hard refresh, no clearing `.next/cache`, no Cloudflare purge needed!

---

## 2. Choosing the Right Resolution & Aspect Ratio

Your portfolio renders images in two main container shapes. Matching those exact ratios prevents Next.js `object-cover` from slicing off edges of your dashboard:

| Portfolio Slot | Component Prop | Container Ratio | Recommended Viewport (`1×` CSS) | Captured PNG Size (`2×` DPR) |
| :--- | :--- | :--- | :--- | :--- |
| **Cover Banner** *(Home + Project Hero)* | `aspect="video"` | **`16:9`** | `1600 × 900` | **`3200 × 1800`** |
| **Gallery Screenshots** *(Visual Walkthrough)* | `aspect="wide"` | **`16:10`** | `1440 × 900` | **`2880 × 1800`** |
| **Tall Page Gallery Shot** *(e.g. two stacked cards)* | `aspect="wide"` | **`16:10`** | `1760 × 1100` | **`3520 × 2200`** |
| **Mobile App Shot** *(Phone UI)* | `aspect="phone"` | **`9:16`** | `390 × 844` *(or native phone)* | **`780 × 1688`**+ |

> **Why `1600 × 900` instead of `1440 × 900` for covers?** `1600 / 900 = 1.777` (exact `16:9`). If you use `1440 × 900` (`16:10`) in a `16:9` box, the top/bottom gets cropped slightly. Matching the ratio gives you zero surprise cuts.

---

## 3. One-Time Prerequisites Check

For **Method A (Manual Chrome DevTools)**, you only need Google Chrome.

For **Method B (Automated Python Script)**, verify you have Chrome + Python + 3 tiny packages (`websocket-client`, `requests`, `Pillow`). Run this in PowerShell:

```powershell
# 1. Check Chrome exists
Test-Path "C:\Program Files\Google\Chrome\Application\chrome.exe"

# 2. Check Python packages
python -c "import websocket, requests, PIL; print('ALL GOOD!')"
```

If Python prints `ModuleNotFoundError`, install just the missing packages once:

```powershell
pip install websocket-client requests pillow
```

---

## 4. Method A (Manual, Zero Code): Chrome DevTools `2×` Capture

Use this if you want complete visual control over scrolling, clicks, or hovering before snapping each image:

1. Open your live project URL in **Google Chrome**.
2. Press **`F12`** (or `Ctrl + Shift + I`) to open **DevTools**.
3. Click the **Toggle Device Toolbar** icon (or press **`Ctrl + Shift + M`**).
4. In the top toolbar:
   - Set mode to **Responsive**.
   - Set width/height to **`1600 × 900`** (for `cover`) or **`1440 × 900`** (for `shot-01`..`shot-03`).
   - If **DPR** is hidden, click the **⋮** menu on the far right of that device toolbar → check **Add device pixel ratio**, then set **`DPR: 2.0`**.
5. Wait until every chart, font, and map has completely finished loading (no spinners).
6. Press **`Ctrl + Shift + P`** → type **`Capture screenshot`** → press **Enter**.
   - *Tip:* Choose **"Capture screenshot"** (viewport only), **NOT** "Capture full size screenshot" (which creates a super tall skinny image that won't match `16:10`).
7. Chrome downloads a crisp **`3200×1800`** or **`2880×1800`** PNG straight to your **Downloads** folder!

Repeat for each view, rename them cleanly (e.g., `cover-2x.png`, `shot-01-2x.png`, `shot-02-2x.png`, `shot-03-2x.png`), and jump to [Section 7](#7-replacing-images-in-your-portfolio-cache-safe-workflow).

---

## 5. Method B (Automated): Headless Chrome + Python CDP Script

This is the **exact technique** that captured all 4 Kagua-Afya Retina screenshots in **~16 seconds**.

### How It Works (Plain English)
- Python launches your installed Chrome silently in **headless mode** (no visible window) with a **temporary profile folder** so it never touches your real Chrome tabs, cookies, or passwords.
- Python talks to Chrome over **Chrome DevTools Protocol (CDP)** — the exact same built-in remote control that DevTools uses.
- It sets the exact screen size + `deviceScaleFactor: 2`, navigates to each page, **waits until real content appears**, clicks buttons (like scenarios/tabs/demos) via JavaScript, saves the raw Retina PNG, then closes Chrome and deletes the temp profile.

### Step 1: Save the Script Outside Your Git Repo
Save this file anywhere temporary (for example, `C:\Users\YOBI\Desktop\capture_2x.py` or a scratch folder) — **never** inside `portfolio/`, so you don't accidentally commit it to GitHub.

```python
import base64
import json
import os
import shutil
import socket
import subprocess
import tempfile
import time
import requests
import websocket
from PIL import Image

# Path to Google Chrome on Windows
CHROME = r"C:\Program Files\Google\Chrome\Application\chrome.exe"

# Where to save captured screenshots (change this to wherever you like)
OUT_DIR = r"C:\Users\YOBI\Desktop\shots_2x"
os.makedirs(OUT_DIR, exist_ok=True)


def free_port():
    """Find an unused local port so Chrome never collides with other apps."""
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.bind(("127.0.0.1", 0))
        return s.getsockname()[1]


class CDP:
    """Tiny helper that sends commands to Chrome over a local WebSocket."""
    def __init__(self, ws_url):
        self.ws = websocket.create_connection(ws_url, timeout=60, suppress_origin=True)
        self.msg_id = 0

    def call(self, method, params=None):
        self.msg_id += 1
        mid = self.msg_id
        self.ws.send(json.dumps({"id": mid, "method": method, "params": params or {}}))
        while True:
            msg = json.loads(self.ws.recv())
            if msg.get("id") == mid:
                if "error" in msg:
                    raise RuntimeError(f"CDP error in {method}: {msg['error']}")
                return msg.get("result", {})

    def eval(self, js_expr):
        """Run JavaScript inside the page and return the result."""
        res = self.call("Runtime.evaluate", {
            "expression": js_expr,
            "returnByValue": True,
            "awaitPromise": True,
        })
        if "exceptionDetails" in res:
            raise RuntimeError(f"JS error: {res['exceptionDetails']}")
        return res.get("result", {}).get("value")

    def wait_for(self, js_condition, timeout=30, interval=0.35, label="condition"):
        """Keep checking until a JS expression becomes true (avoids blank screenshots)."""
        deadline = time.time() + timeout
        while time.time() < deadline:
            if self.eval(f"Boolean({js_condition})"):
                return
            time.sleep(interval)
        raise TimeoutError(f"Timed out waiting for: {label}")

    def set_viewport(self, width, height, scale=2):
        """Set CSS viewport size and DPR (scale=2 means crisp 2x Retina PNGs)."""
        self.call("Emulation.setDeviceMetricsOverride", {
            "width": width,
            "height": height,
            "deviceScaleFactor": scale,
            "mobile": False,
        })

    def navigate(self, url):
        """Open a URL and wait until the browser reports the page finished loading."""
        self.call("Page.navigate", {"url": url})
        self.wait_for("document.readyState === 'complete'", timeout=30, label=url)
        self.eval("document.fonts.ready.then(() => true)")

    def click_button(self, text_substring):
        """Click the first <button> whose visible text contains text_substring."""
        safe = json.dumps(text_substring.lower())
        return self.eval(f"""
            (() => {{
              const btn = Array.from(document.querySelectorAll('button'))
                .find(el => (el.innerText || '').toLowerCase().includes({safe}));
              if (btn) {{ btn.click(); return btn.innerText; }}
              return null;
            }})()
        """)

    def screenshot(self, filename):
        """Capture the current viewport as a full-resolution PNG."""
        res = self.call("Page.captureScreenshot", {"format": "png", "fromSurface": True})
        path = os.path.join(OUT_DIR, filename)
        with open(path, "wb") as f:
            f.write(base64.b64decode(res["data"]))
        img = Image.open(path)
        size_kb = os.path.getsize(path) // 1024
        print(f"SAVED {filename}: {img.size[0]}x{img.size[1]} ({size_kb} KB)")

    def close(self):
        try:
            self.ws.close()
        except Exception:
            pass


def main():
    port = free_port()
    user_dir = tempfile.mkdtemp(prefix="chrome_cdp_")
    proc = subprocess.Popen(
        [
            CHROME,
            "--headless=new",          # Modern headless Chrome (identical rendering to real Chrome)
            "--disable-gpu",           # Avoids Windows headless GPU driver glitches
            "--no-first-run",
            "--no-default-browser-check",
            "--disable-extensions",
            "--hide-scrollbars",       # Clean screenshots with no ugly scrollbar strip
            f"--remote-debugging-port={port}",
            f"--user-data-dir={user_dir}",
            "about:blank",
        ],
        stdout=subprocess.DEVNULL,
        stderr=subprocess.DEVNULL,
    )

    try:
        # Wait until Chrome's local debugging port is ready
        ws_url = None
        for _ in range(50):
            try:
                tabs = requests.get(f"http://127.0.0.1:{port}/json/list", timeout=2).json()
                ws_url = next((t["webSocketDebuggerUrl"] for t in tabs if t.get("type") == "page"), None)
                if ws_url:
                    break
            except Exception:
                pass
            time.sleep(0.2)
        if not ws_url:
            raise RuntimeError("Chrome did not start its debugging port.")

        cdp = CDP(ws_url)
        cdp.call("Page.enable")
        cdp.call("Runtime.enable")

        # ── 1. COVER (16:9 exact -> 3200x1800) ─────────────────────────
        cdp.set_viewport(1600, 900, scale=2)
        cdp.navigate("https://kagua-afya.briankuria.co.ke/")
        cdp.wait_for(
            "document.body.innerText.includes('exceed outbreak threshold')",
            label="main dashboard data",
        )
        time.sleep(1.0)  # Let animations/SVG finish settling
        cdp.screenshot("cover-2x.png")

        # ── 2. SHOT 01 (16:10 exact -> 2880x1800) ──────────────────────
        cdp.set_viewport(1440, 900, scale=2)
        cdp.click_button("lake basin malaria")
        cdp.wait_for(
            "document.body.innerText.includes('Kisumu County') && document.querySelectorAll('.recharts-surface').length >= 1",
            label="Kisumu drawer chart",
        )
        time.sleep(1.5)
        cdp.screenshot("shot-01-2x.png")

        # ── 3. SHOT 02 (16:10 exact -> 2880x1800) ──────────────────────
        cdp.click_button("generate situation brief")
        cdp.wait_for(
            "document.body.innerText.includes('EXECUTIVE SUMMARY') && "
            "(document.body.innerText.includes('GEMINI_GROUNDED') || document.body.innerText.includes('DETERMINISTIC_FALLBACK'))",
            timeout=45,
            label="AI situation brief",
        )
        time.sleep(0.8)
        cdp.screenshot("shot-02-2x.png")

        # ── 4. SHOT 03 — Tall Page (16:10 exact -> 3520x2200) ──────────
        cdp.set_viewport(1760, 1100, scale=2)
        cdp.navigate("https://kagua-afya.briankuria.co.ke/interoperability")
        cdp.wait_for(
            "document.body.innerText.includes('KE_IDSR_MALARIA_CASES')",
            label="interoperability page",
        )
        cdp.click_button("load sample csv")
        time.sleep(0.4)
        cdp.click_button("validate csv")
        cdp.wait_for(
            "document.body.innerText.includes('INVALID_COUNTY_CODE')",
            label="CSV validator diagnostics",
        )
        time.sleep(0.6)
        cdp.screenshot("shot-03-2x.png")

        cdp.close()
        print("DONE! Inspect your images in:", OUT_DIR)
    finally:
        proc.terminate()
        try:
            proc.wait(timeout=5)
        except Exception:
            proc.kill()
        shutil.rmtree(user_dir, ignore_errors=True)  # Always clean up temp profile


if __name__ == "__main__":
    main()
```

### Step 2: Run It
```powershell
python "C:\Users\YOBI\Desktop\capture_2x.py"
```

### Step 3: Always Visually Open & Inspect Every PNG!
Before copying anything into your portfolio, open all 4 PNGs and check:
- Is every font sharp and readable?
- Did any loading spinner or empty skeleton sneak in?
- Is the bottom card, button, or table cut off?

---

## 6. How to Handle Tall Pages Without Cropping

When a page (like `/interoperability`) is slightly taller than `900px`—for example **`1074px` tall**—capturing at `1440×900` cuts off the bottom rows.

**The simple trick:** Keep the **exact `16:10` ratio**, just scale the viewport up until `height >= scrollHeight`:
1. Find the page height by printing `cdp.eval("document.documentElement.scrollHeight")` (or checking in DevTools Console: `document.documentElement.scrollHeight`).
2. Pick a height just above that number (e.g. `1074` → pick **`1100`**).
3. Multiply height by `1.6` to get the matching `16:10` width: `1100 × 1.6 =` **`1760`**.
4. Capture at `set_viewport(1760, 1100, scale=2)` → **`3520 × 2200`** PNG!

Result: **Zero cropping, exact `16:10` ratio, ultra-sharp text.**

---

## 7. Replacing Images in Your Portfolio (Cache-Safe Workflow)

### Step 1: Delete Old Files & Copy New Versioned Files
Each project's images live inside:
```text
C:\My_Projects\VS Projects\Yobi Portfolio\BMK Portfolio\portfolio\public\images\projects\<project-slug>\
```

Example PowerShell commands to replace a project's images cleanly with `-2x` (or `-v2`, `-v3`):

```powershell
$src  = "C:\Users\YOBI\Desktop\shots_2x"
$dest = "C:\My_Projects\VS Projects\Yobi Portfolio\BMK Portfolio\portfolio\public\images\projects\kagua-afya"

# Remove the old cached filenames so they don't bloat your repo
Remove-Item "$dest\cover.png", "$dest\shot-01.png", "$dest\shot-02.png", "$dest\shot-03.png" -ErrorAction SilentlyContinue

# Copy the new sharp Retina PNGs
Copy-Item "$src\cover-2x.png", "$src\shot-01-2x.png", "$src\shot-02-2x.png", "$src\shot-03-2x.png" $dest -Force
```

*(If you ever re-capture those same images a second time later, bump the suffix to `-v3.png` and delete `-2x.png`!)*

### Step 2: Update the Paths in `projects.ts`
Open `portfolio/src/data/projects.ts`, find the project's `cover` and `shots` fields, and change the filenames to match:

```ts
cover: "/images/projects/kagua-afya/cover-2x.png",
shots: [
  { src: "/images/projects/kagua-afya/shot-01-2x.png", caption: "...", aspect: "wide" },
  { src: "/images/projects/kagua-afya/shot-02-2x.png", caption: "...", aspect: "wide" },
  { src: "/images/projects/kagua-afya/shot-03-2x.png", caption: "...", aspect: "wide" },
],
```

### Step 3: Double-Check Image Dimensions (1-Liner)
```powershell
python -c "from PIL import Image; import glob, os; [print(os.path.basename(p), Image.open(p).size, f'{os.path.getsize(p)//1024} KB') for p in sorted(glob.glob(r'C:\My_Projects\VS Projects\Yobi Portfolio\BMK Portfolio\portfolio\public\images\projects\kagua-afya\*.png'))]"
```

You should see widths like `2880`, `3200`, or `3520` (NOT `1024`).

---

## 8. Verifying, Pushing to GitHub & Syncing Your Oracle VM

Once your files are in place and `projects.ts` points to the new filenames, follow your standard deploy pipeline (see [GIT VM Sync Command.md](./GIT%20VM%20Sync%20Command.md) for the full line-by-line breakdown):

```powershell
cd "C:\My_Projects\VS Projects\Yobi Portfolio\BMK Portfolio\portfolio"

# 1. Verify TypeScript + Next.js build passes locally first
npm run build

# 2. Check only the intended image files & projects.ts changed
git status

# 3. Commit & push to GitHub
git add -A
git commit -m "chore(<project-slug>): replace screenshots with 2x Retina versioned assets"
git push origin main

# 4. Sync & reload Oracle Cloud VM (updates only briankuria-web)
ssh yoby-server "/var/www/briankuria/deploy.sh"
```

When you open **`https://briankuria.co.ke/projects/<project-slug>`**, the brand-new `2×` images load **immediately** because the URLs changed!

*(Bonus tip: If you ever want to double-check without editing filenames, you can also clear Next.js's server image cache on the VM with `ssh yoby-server "rm -rf /var/www/briankuria/app/.next/cache/images && pm2 reload briankuria-web"` — though versioning filenames is still much better because it also busts browser & Cloudflare caches automatically.)*

---

## 9. Troubleshooting & Common Mistakes

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| **Still seeing the old blurry image after deploy** | You kept the exact same filename (cached by Next.js / browser / Cloudflare). | Rename to `-v2.png` / `-2x.png`, delete the old file, update `projects.ts`, rebuild & redeploy. |
| **Screenshot looks blurry or `1024px` wide** | `DPR` was `1` or an automated tool downscaled it. | Use `deviceScaleFactor: 2` (or DevTools `DPR: 2.0`). Verify width is `2880+` with the Pillow 1-liner. |
| **Edges of the dashboard are cropped** | Cover (`16:9`) used a `16:10` shot, or a tall page overflowed `900px`. | Match ratios (`1600×900` for cover, `1440×900` for wide shots) or scale up `16:10` (e.g. `1760×1100`). |
| **Screenshot captured a loading spinner / blank chart** | Page hadn't finished fetching API data before `captureScreenshot`. | Add a more specific `wait_for(...)` check for real rendered text/elements plus a `time.sleep(1.0)`. |
| **Wrong font rendered in screenshot** | Fonts were still downloading. | Always run `document.fonts.ready.then(() => true)` before capturing. |
| **Fine dark-on-light UI text still looks slightly soft live** | Next.js serves `image/avif` ahead of `image/webp` in `next.config.ts`, and AVIF can slightly soften crisp UI text. | Only if needed *after* upgrading to `2×` PNGs: change `formats: ["image/avif", "image/webp"]` to `formats: ["image/webp"]` in `portfolio/next.config.ts`. |
| **Accidentally committed `capture_2x.py` or old PNGs** | Script was saved inside `portfolio/` or old PNGs weren't deleted. | Keep scripts outside `portfolio/`, always `Remove-Item` old filenames, and check `git status` before committing. |

---

## 10. Quick Checklist for Future Projects

- [ ] Target live project is loaded cleanly (use demo mode / seeded state so cards look rich, not empty).
- [ ] Captured at **`2×` DPR**: `1600×900` (`3200×1800`) for `cover`, `1440×900` (`2880×1800`) or scaled `16:10` for `shot-01`..`shot-03`.
- [ ] Opened and visually inspected **every** PNG (no spinners, no cropped text/tables, crisp fonts).
- [ ] Saved with a **new versioned filename** (`-2x.png`, `-v2.png`, `-v3.png`) and **deleted the old files**.
- [ ] Updated `cover` and `shots` paths in `portfolio/src/data/projects.ts`.
- [ ] Ran `npm run build` locally with **0 errors**.
- [ ] Checked `git status`, committed, pushed `origin main`, and ran `ssh yoby-server "/var/www/briankuria/deploy.sh"`.
- [ ] Checked the live URL in a normal tab to confirm sharp images appear immediately.

---

## 11. Bonus: Copy-Paste Prompt to Have an AI Do This for You

If you want to upgrade any other older `1024px` project in your portfolio (such as `sakamboka`, `dukasync`, `tfms`, `tuko-pamoja`, or `uongozi-254`), just paste this prompt:

```text
Re-capture the screenshots for <project-slug> (<live URL>) natively at 2× DPR Retina
using local headless Chrome + Python CDP:
- cover-<ver>.png at 1600×900 @ 2× (3200×1800, exact 16:9)
- shot-01-<ver>.png through shot-03-<ver>.png at 1440×900 @ 2× (2880×1800, exact 16:10)
  (or scaled 16:10 if a page is taller than 900px so nothing gets cropped).
Visually inspect every capture, delete the old files in
portfolio/public/images/projects/<project-slug>/, update the versioned paths in
portfolio/src/data/projects.ts for instant cache busting, verify npm run build,
and ask before pushing/deploying.
```
