# Creating Microsoft Copilot Presentations with PptxGenJS

Use [PptxGenJS](https://gitbrent.github.io/PptxGenJS/) to create presentations from scratch that match the Microsoft Copilot brand design.

## Installation

```bash
npm install pptxgenjs
# or globally
npm install -g pptxgenjs
```

## Microsoft Copilot Theme Configuration

### Color Constants

```javascript
const COPILOT_COLORS = {
  // Primary gradient colors
  gradientStart: 'C03BC4',    // Magenta/Pink
  gradientMid: '8661C5',       // Purple
  gradientEnd: '0078D4',       // Microsoft Blue
  
  // Theme colors
  darkBackground: '091F2C',    // Deep navy
  lightBackground: 'F4F3F5',   // Off-white
  cardBackground: 'F2F2F2',    // Light gray for cards
  
  // Accent colors
  accent1: 'C5B4E3',           // Light purple
  accent2: '8661C5',           // Purple
  accent3: '463668',           // Dark purple
  accent4: '0078D4',           // Microsoft Blue
  accent5: '2A446F',           // Navy
  accent6: 'C03BC4',           // Magenta
  
  // Text colors
  textDark: '000000',
  textLight: 'FFFFFF',
  
  // Title gradient (for text)
  titleGradientStart: '3E76D4',
  titleGradientMid: '8661C5',
  titleGradientEnd: 'C73ECC'
};
```

### Presentation Setup

```javascript
const PptxGenJS = require('pptxgenjs');

function createCopilotPresentation() {
  const pptx = new PptxGenJS();
  
  // Set slide dimensions (16:9 widescreen)
  pptx.defineLayout({ 
    name: 'COPILOT_16x9', 
    width: 13.333, 
    height: 7.5 
  });
  pptx.layout = 'COPILOT_16x9';
  
  // Set default font
  pptx.theme = {
    headFontFace: 'Segoe UI Semibold',
    bodyFontFace: 'Segoe UI'
  };
  
  return pptx;
}
```

---

## Slide Templates

### Title Slide

```javascript
function addTitleSlide(pptx, title, subtitle) {
  const slide = pptx.addSlide();
  
  // Dark background
  slide.background = { color: COPILOT_COLORS.darkBackground };
  
  // Title with gradient effect (simulated with solid color)
  slide.addText(title, {
    x: 0.5,
    y: 2.5,
    w: 8,
    h: 1.5,
    fontSize: 44,
    fontFace: 'Segoe UI Semibold',
    color: COPILOT_COLORS.accent5,  // Navy for title
    bold: true
  });
  
  // Subtitle
  slide.addText(subtitle, {
    x: 0.5,
    y: 4.2,
    w: 8,
    h: 0.8,
    fontSize: 20,
    fontFace: 'Segoe UI',
    color: COPILOT_COLORS.textLight
  });
  
  // Copilot logo (if available)
  // slide.addImage({ path: 'copilot-logo.png', x: 0.2, y: 0.2, w: 0.5, h: 0.5 });
  
  return slide;
}
```

### Content Slide with Gradient Border Frame

```javascript
function addContentSlide(pptx, pageTitle, sectionLabel, content) {
  const slide = pptx.addSlide();
  
  // White background
  slide.background = { color: COPILOT_COLORS.lightBackground };
  
  // Copilot logo placeholder
  slide.addShape('rect', {
    x: 0.15,
    y: 0.15,
    w: 0.5,
    h: 0.45,
    fill: { color: COPILOT_COLORS.gradientMid },
    line: { color: 'FFFFFF', width: 0 }
  });
  
  // Page title (gradient text simulated)
  slide.addText(pageTitle, {
    x: 0.75,
    y: 0.15,
    w: 10,
    h: 0.6,
    fontSize: 36,
    fontFace: 'Aptos Display',
    bold: true,
    color: COPILOT_COLORS.gradientMid  // Purple as primary
  });
  
  // Gradient border frame (outer)
  slide.addShape('roundRect', {
    x: 0.55,
    y: 1.0,
    w: 10.5,
    h: 5.8,
    fill: { type: 'none' },
    line: {
      color: COPILOT_COLORS.gradientStart,
      width: 2,
      dashType: 'solid'
    },
    rectRadius: 0.15
  });
  
  // Section badge pill
  slide.addShape('roundRect', {
    x: 0.8,
    y: 0.85,
    w: 2,
    h: 0.35,
    fill: { color: COPILOT_COLORS.gradientMid },
    line: { type: 'none' },
    rectRadius: 0.175
  });
  
  // Section label text
  slide.addText(sectionLabel, {
    x: 0.8,
    y: 0.85,
    w: 2,
    h: 0.35,
    fontSize: 14,
    fontFace: 'Segoe UI Semibold',
    bold: true,
    color: COPILOT_COLORS.textLight,
    align: 'center',
    valign: 'middle'
  });
  
  // Content area
  slide.addText(content, {
    x: 0.8,
    y: 1.5,
    w: 10,
    h: 5,
    fontSize: 14,
    fontFace: 'Segoe UI',
    color: COPILOT_COLORS.textDark,
    valign: 'top',
    lineSpacing: 22
  });
  
  return slide;
}
```

### Content Slide with Inner Card

```javascript
function addCardContentSlide(pptx, pageTitle, sectionLabel, bulletPoints) {
  const slide = pptx.addSlide();
  
  slide.background = { color: COPILOT_COLORS.lightBackground };
  
  // Page title
  slide.addText(pageTitle, {
    x: 0.75,
    y: 0.15,
    w: 10,
    h: 0.6,
    fontSize: 36,
    fontFace: 'Aptos Display',
    bold: true,
    color: COPILOT_COLORS.gradientMid
  });
  
  // Outer gradient border frame
  slide.addShape('roundRect', {
    x: 0.55,
    y: 1.0,
    w: 10.5,
    h: 5.8,
    fill: { type: 'none' },
    line: { color: COPILOT_COLORS.gradientStart, width: 2 },
    rectRadius: 0.15
  });
  
  // Section badge
  slide.addShape('roundRect', {
    x: 0.8,
    y: 0.85,
    w: 2,
    h: 0.35,
    fill: { color: COPILOT_COLORS.gradientMid },
    line: { type: 'none' },
    rectRadius: 0.175
  });
  
  slide.addText(sectionLabel, {
    x: 0.8,
    y: 0.85,
    w: 2,
    h: 0.35,
    fontSize: 14,
    fontFace: 'Segoe UI Semibold',
    bold: true,
    color: COPILOT_COLORS.textLight,
    align: 'center',
    valign: 'middle'
  });
  
  // Inner content card
  slide.addShape('roundRect', {
    x: 2,
    y: 3,
    w: 7,
    h: 2.5,
    fill: { color: COPILOT_COLORS.cardBackground },
    line: { type: 'none' },
    rectRadius: 0.1
  });
  
  // Bullet points inside card
  const bulletText = bulletPoints.map(point => ({
    text: point,
    options: { bullet: { type: 'bullet' }, indentLevel: 0 }
  }));
  
  slide.addText(bulletText, {
    x: 2.2,
    y: 3.2,
    w: 6.6,
    h: 2.1,
    fontSize: 12,
    fontFace: 'Segoe UI',
    color: COPILOT_COLORS.textDark,
    valign: 'top',
    lineSpacing: 18
  });
  
  return slide;
}
```

### Stats/Data Slide

```javascript
function addStatsSlide(pptx, pageTitle, stats) {
  const slide = pptx.addSlide();
  
  slide.background = { color: COPILOT_COLORS.lightBackground };
  
  // Title
  slide.addText(pageTitle, {
    x: 0.75,
    y: 0.15,
    w: 10,
    h: 0.6,
    fontSize: 36,
    fontFace: 'Aptos Display',
    bold: true,
    color: COPILOT_COLORS.gradientMid
  });
  
  // Stats cards
  const cardWidth = 3;
  const cardHeight = 2.5;
  const startX = 1.5;
  const startY = 2.5;
  const gap = 0.5;
  
  stats.forEach((stat, index) => {
    const x = startX + (index * (cardWidth + gap));
    
    // Card background
    slide.addShape('roundRect', {
      x: x,
      y: startY,
      w: cardWidth,
      h: cardHeight,
      fill: { color: COPILOT_COLORS.cardBackground },
      line: { type: 'none' },
      rectRadius: 0.1
    });
    
    // Large number
    slide.addText(stat.value, {
      x: x,
      y: startY + 0.3,
      w: cardWidth,
      h: 1,
      fontSize: 48,
      fontFace: 'Segoe UI Semibold',
      bold: true,
      color: COPILOT_COLORS.gradientMid,
      align: 'center'
    });
    
    // Label
    slide.addText(stat.label, {
      x: x,
      y: startY + 1.5,
      w: cardWidth,
      h: 0.8,
      fontSize: 14,
      fontFace: 'Segoe UI',
      color: COPILOT_COLORS.textDark,
      align: 'center',
      valign: 'top'
    });
  });
  
  return slide;
}
```

---

## Complete Example

```javascript
const PptxGenJS = require('pptxgenjs');

// Initialize
const pptx = createCopilotPresentation();

// Title slide
addTitleSlide(
  pptx,
  'Copilot ROI Measurement Strategy',
  'A detailed approach to assessing the holistic impact of M365 Copilot'
);

// Overview slide
addContentSlide(
  pptx,
  'Overview',
  'Purpose',
  'Measuring the value of an organization\'s Copilot investment requires a holistic lens. ' +
  'While we have a wealth of data and dashboards, it\'s important to piece them together ' +
  'in a thoughtful and cohesive way.'
);

// Key metrics slide
addStatsSlide(
  pptx,
  'Key Metrics',
  [
    { value: '70%', label: 'Users report time savings' },
    { value: '40%', label: 'Reduction in meeting time' },
    { value: '3x', label: 'Faster document creation' }
  ]
);

// Save
pptx.writeFile({ fileName: 'copilot-presentation.pptx' })
  .then(() => console.log('Presentation created!'))
  .catch(err => console.error(err));
```

---

## Limitations

PptxGenJS has some limitations with the Copilot design:

1. **Gradient text** - Not directly supported; use solid purple as approximation
2. **Gradient borders** - Not directly supported; use solid colored borders
3. **Complex radial gradients** - Limited support for badge fills

For full gradient fidelity, edit the generated PPTX XML directly or use as a starting point.

---

## Best Practices

1. **Always use Segoe UI** font family for body text
2. **Use Aptos Display** for titles (fall back to Segoe UI Semibold)
3. **Apply rounded corners** to all shapes (0.1-0.2 inch radius)
4. **Use the purple color** (`8661C5`) as primary accent when gradients unavailable
5. **Include section badge pills** for content categorization
6. **Maintain consistent margins** (0.5" minimum from edges)
7. **Add visual elements** to every slide — no text-only slides
