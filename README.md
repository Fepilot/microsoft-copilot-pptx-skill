# Microsoft Copilot PPTX Skill

A Claude Code skill for creating PowerPoint presentations that match the official **Microsoft Copilot brand design system**.

## Overview

This skill enables Claude Code to generate professional presentations with:

- 🎨 **Microsoft Copilot purple-to-blue gradients**
- 📝 **Segoe UI / Aptos Display typography**
- 🔲 **Rounded card layouts with gradient borders**
- ✨ **Section badge pills with gradient fills**
- 🏢 **Enterprise-grade professional styling**

## Usage in Claude Code

Add this skill to your Claude Code configuration to enable Copilot-styled presentation generation.

### Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/Fepilot/microsoft-copilot-pptx-skill.git
   ```

2. Add to your Claude Code skills configuration

3. Reference the skill when creating presentations:
   ```
   Create a presentation about [topic] using the Microsoft Copilot style
   ```

## Design System

### Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Gradient Start | `#C03BC4` | Magenta/Pink |
| Gradient Mid | `#8661C5` | Purple |
| Gradient End | `#0078D4` | Microsoft Blue |
| Dark Background | `#091F2C` | Title slides |
| Light Background | `#F4F3F5` | Content slides |

### Typography

| Element | Font | Size |
|---------|------|------|
| Slide Title | Aptos Display | 36pt |
| Section Headers | Segoe UI Semibold | 20-24pt |
| Body Text | Segoe UI | 14pt |
| Badge Text | Segoe UI Semibold | 14pt |

## Files

- [SKILL.md](SKILL.md) - Main skill documentation
- [editing.md](editing.md) - Guide for editing existing presentations
- [pptxgenjs.md](pptxgenjs.md) - Guide for creating presentations programmatically
- [templates/](templates/) - Template files and assets

## Dependencies

```bash
# Text extraction
pip install "markitdown[pptx]"

# Creating presentations
npm install -g pptxgenjs

# Image conversion (optional)
# Requires LibreOffice and Poppler
```

## License

Proprietary. See [LICENSE.txt](LICENSE.txt) for complete terms.

---

*Based on the Microsoft Copilot brand design system used by Microsoft teams.*
