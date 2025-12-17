# mac-zoom-changer

**A simple macOS workaround to simulate global display scaling (125%, 150%) on ultrawide monitors.**

macOS does not support true DPI scaling like Windows.  
On ultrawide displays (e.g. 3440×1440), this makes text and UI elements uncomfortably small.

This script solves the problem by **simulating zoom levels** through dynamic resolution switching — keeping everything sharp and readable.

---

## ✨ Features

- ✅ Simulates global zoom levels (e.g. 125%, 150%)
- ✅ Designed for ultrawide monitors
- ✅ No blurry UI scaling
- ✅ Instant resolution switching
- ✅ Simple CLI usage
- ✅ Open-source & lightweight

---

## 🤔 Why This Exists

On Windows, you can simply set:

> Display Scaling → 125%

On macOS:
- ❌ No global zoom percentage
- ❌ No DPI scaling
- ❌ Scaled resolutions often look blurry
- ✅ Only per-app zoom

This script provides a **practical workaround** by adjusting the rendering resolution to match the desired zoom level.

---

## 🖥️ Ideal Use Cases

- Ultrawide monitors (34”, 38”, 49”)
- Developers (IDEs, terminals, dashboards)
- Designers who want sharp UI
- Office / productivity setups
- External monitor + MacBook setups

---

## 📐 How It Works

Instead of scaling UI elements, the script:

1. Calculates an equivalent resolution based on the requested zoom level
2. Applies it instantly to the active display

Example for a 3440×1440 monitor:

| Zoom Level | Applied Resolution |
|----------|-------------------|
| 100% | 3440×1440 |
| 125% | ~2752×1152 |
| 150% | ~2293×960 |

The result:
- Larger text
- Sharper UI
- No per-app zooming

---

## 🚀 Installation

You can run the script in **two ways**:

### 1️⃣ Quick method (no clone)

Open Terminal and run a one-liner that downloads and executes the script:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/napangelo/mac-zoom-changer/main/zoom_changer.sh)"
```


### 2️⃣ Local method (clone the repository)

```bash
git clone https://github.com/napangelo/mac-zoom-changer.git
cd mac-zoom-changer
chmod +x zoom_changer.sh
./zoom_changer.sh
```

## Final Note

macOS works great on Retina displays, but struggles with ultrawide monitors.

Until Apple introduces real global scaling, this script offers a clean and practical solution to improve daily usability.

If this helps you, consider leaving a ⭐ on the repo!