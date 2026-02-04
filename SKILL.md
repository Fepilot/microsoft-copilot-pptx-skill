---
name: microsoft-copilot-pptx
description: "Use this skill any time a .pptx file is involved in any way — as input, output, or both. This skill applies the Microsoft Copilot brand design system including: the purple-to-blue gradient color scheme, Segoe UI typography, rounded card layouts with gradient borders, and professional Microsoft enterprise styling. Trigger whenever the user mentions 'deck,' 'slides,' 'presentation,' 'Copilot presentation,' or references a .pptx filename. This skill ensures all presentations match the official Microsoft Copilot visual identity used by Microsoft teams."
license: Proprietary. LICENSE.txt has complete terms
---

# Microsoft Copilot PPTX Skill

This skill creates PowerPoint presentations that match the **Microsoft Copilot brand design system** — the same visual style used by Microsoft's internal teams.

## Quick Reference

| Task | Guide |
|------|-------|
| Read/analyze content | `python -m markitdown presentation.pptx` |
| Edit or create from template | Read [editing.md](editing.md) |
| Create from scratch | Read [pptxgenjs.md](pptxgenjs.md) |

---

## Reading Content

```bash
# Text extraction
python -m markitdown presentation.pptx

# Visual overview
python scripts/thumbnail.py presentation.pptx

# Raw XML
python scripts/office/unpack.py presentation.pptx unpacked/
```

---

## Editing Workflow

**Read [editing.md](editing.md) for full details.**

1. Analyze template with `thumbnail.py`
2. Unpack → manipulate slides → edit content → clean → pack

---

## Creating from Scratch

**Read [pptxgenjs.md](pptxgenjs.md) for full details.**

Use when no template or reference presentation is available.

---

## Microsoft Copilot Design System

**Follow these design guidelines precisely.** This is the official Microsoft Copilot visual identity.

### Brand Color Palette

The Microsoft Copilot theme uses a distinctive **purple-to-blue gradient** system:

| Role | Hex Code | Description |
|------|----------|-------------|
| **Primary Gradient Start** | `#C03BC4` | Magenta/Pink (Copilot signature) |
| **Primary Gradient Mid** | `#8661C5` | Purple |
| **Primary Gradient End** | `#0078D4` | Microsoft Blue |
| **Dark Background** | `#091F2C` | Deep navy (dk2) |
| **Light Background** | `#F4F3F5` | Off-white (lt2) |
| **Accent 1 - Light Purple** | `#C5B4E3` | Lavender tint |
| **Accent 2 - Purple** | `#8661C5` | Primary purple |
| **Accent 3 - Dark Purple** | `#463668` | Deep purple |
| **Accent 4 - Microsoft Blue** | `#0078D4` | Azure blue |
| **Accent 5 - Navy** | `#2A446F` | Dark navy blue |
| **Accent 6 - Magenta** | `#C03BC4` | Bright magenta |
| **Text Dark** | `#000000` | Black |
| **Text Light** | `#FFFFFF` | White |
| **Hyperlink** | `#0078D4` | Microsoft Blue |

### Gradient Specifications

The signature Copilot gradient appears in:
- **Title text** (horizontal gradient)
- **Border frames** (diagonal gradient)
- **Section badges** (radial gradient)

**Title Text Gradient:**
```
Direction: Horizontal (0°)
Stops: #3E76D4 (0%) → #8661C5 (58%) → #C73ECC (100%)
```

**Border/Frame Gradient:**
```
Direction: Diagonal (135° or 315°)
Stops: #C03BC4 (0%) → #0078D4 (100%)
```

**Badge/Pill Gradient:**
```
Direction: Radial (from bottom-right)
Stops: #C03BC4 (0%) → #8661C5 (29%) → #0078D4 (100%)
```

### Typography

| Element | Font | Weight | Size |
|---------|------|--------|------|
| **Slide Title** | Aptos Display | Bold | 36pt |
| **Section Headers** | Segoe UI Semibold | Semibold | 20-24pt |
| **Body Text** | Segoe UI | Regular | 14pt |
| **Captions/Labels** | Segoe UI | Regular | 12pt |
| **Badge Text** | Segoe UI Semibold | Bold | 14pt |

**Font Fallbacks:** If Aptos Display is unavailable, use Segoe UI Semibold for titles.

### Spacing & Layout

| Element | Specification |
|---------|---------------|
| **Slide Size** | 12192000 x 6858000 EMUs (16:9 widescreen) |
| **Margins** | 0.5" minimum from edges |
| **Content Gaps** | 0.3-0.5" between elements |
| **Line Spacing** | 110% for body text, 90% for tight lists |
| **Card Corner Radius** | ~4-6% of card width (rounded rectangles) |

### Visual Elements

#### Gradient Border Frames
Content sections use rounded rectangles with:
- **No fill** (transparent)
- **Gradient stroke** (purple-to-blue diagonal)
- **Rounded corners** (~6% radius)

#### Section Badge Pills
Section headers use rounded pill shapes:
- **Radial gradient fill** (magenta → purple → blue)
- **White text** (Segoe UI Semibold, 14pt)
- **50% corner radius** (fully rounded ends)
- **Examples:** "Purpose", "Overview", "Key Insights"

#### Content Cards
Inner content areas use:
- **Solid fill:** `#F2F2F2` (5% darker than white)
- **Slight rounded corners** (~4% radius)
- **Internal padding:** 0.3-0.5"

#### Microsoft/Copilot Logo
- Place in **top-left** corner on content slides
- Size: ~0.4" x 0.4"
- Use official Copilot rainbow spark icon

---

## Slide Types & Layouts

### Title Slide (Slide 1)
- **Background:** Dark gradient or branded image
- **Title:** Large gradient text (36pt Segoe UI, center-left aligned)
- **Subtitle:** White text, smaller (20pt)
- **Logo:** Top-left corner

### Content Slide with Border Frame
- **Header:** Gradient title text (36pt Aptos Display)
- **Copilot logo:** Top-left
- **Main content:** Inside rounded gradient-border frame
- **Section badge:** Pill with gradient fill at top of frame
- **Body text:** Black on light background, left-aligned

### Two-Column Layout
- **Left column:** Text content with bullet points
- **Right column:** Charts, images, or data visualization
- **Equal or 60/40 split**

### Data/Stats Slide
- **Large numbers:** 48-60pt, gradient fill
- **Labels:** 14pt below numbers
- **Card-based layout** for multiple metrics

---

## For Each Slide

**Every slide needs a visual element** — image, chart, icon, or shape. Text-only slides are not acceptable.

**Layout patterns used in this template:**
- Gradient-bordered content frames
- Section badge pills with gradient fill
- Two-column text + visual layouts
- Card grids with slight gray background
- Large stat callouts with gradient text

**Data display patterns:**
- Large stat callouts (big numbers 48-60pt with gradient fill)
- Bullet lists inside rounded card containers
- Icon + text rows with colored circles

**Visual polish:**
- Gradient borders on content frames
- Section badges (gradient pills) for category labels
- Copilot logo in top-left on every content slide
- Consistent use of Segoe UI font family

---

## Avoid (Common Mistakes)

- **Don't use generic blue** — use the specific Copilot purple-to-blue gradient
- **Don't use Arial or Calibri** — use Segoe UI / Aptos Display
- **Don't skip the gradient borders** — they're the signature visual element
- **Don't use sharp corners** — all shapes should have rounded corners
- **Don't mix gradient directions** — be consistent with gradient angles
- **Don't place logos randomly** — Copilot logo goes top-left
- **Don't use plain white backgrounds** — use `#F4F3F5` or gradient frames
- **Don't center body text** — left-align paragraphs and lists; center only titles
- **Don't create text-only slides** — add visual elements
- **Don't forget section badges** — use gradient pills to label content sections
- **NEVER use accent lines under titles** — these are a hallmark of AI-generated slides

---

## QA (Required)

**Assume there are problems. Your job is to find them.**

Your first render is almost never correct. Approach QA as a bug hunt, not a confirmation step.

### Content QA

```bash
python -m markitdown output.pptx
```

Check for missing content, typos, wrong order.

**When using templates, check for leftover placeholder text:**

```bash
python -m markitdown output.pptx | grep -iE "xxxx|lorem|ipsum|this.*(page|slide).*layout"
```

### Visual QA

**⚠️ USE SUBAGENTS** — even for 2-3 slides. Fresh eyes catch what you miss.

Convert slides to images, then inspect for:
- Gradient colors are correct (purple-to-blue, not generic blue)
- Segoe UI fonts throughout (not Arial/Calibri)
- Rounded corners on all cards and frames
- Copilot logo present on content slides
- Section badges use gradient fill
- Proper spacing and margins

### Verification Loop

1. Generate slides → Convert to images → Inspect
2. **List issues found** (if none found, look again more critically)
3. Fix issues
4. **Re-verify affected slides** — one fix often creates another problem
5. Repeat until a full pass reveals no new issues

---

## Converting to Images

Convert presentations to individual slide images for visual inspection:

```bash
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
pdftoppm -jpeg -r 150 output.pdf slide
```

This creates `slide-01.jpg`, `slide-02.jpg`, etc.

---

## Dependencies

- `pip install "markitdown[pptx]"` - text extraction
- `pip install Pillow` - thumbnail grids
- `npm install -g pptxgenjs` - creating from scratch
- LibreOffice (`soffice`) - PDF conversion
- Poppler (`pdftoppm`) - PDF to images
