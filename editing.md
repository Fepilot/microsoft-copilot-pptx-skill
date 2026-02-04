# Editing Microsoft Copilot Presentations

This guide covers editing existing `.pptx` files to match the Microsoft Copilot brand design.

## Workflow Overview

1. **Analyze** the existing presentation structure
2. **Unpack** the PPTX (it's a ZIP file with XML inside)
3. **Modify** slides, themes, and content
4. **Clean** up unused resources
5. **Pack** back into PPTX format

---

## Step 1: Analyze

First, understand what you're working with:

```bash
# Extract text content
python -m markitdown presentation.pptx

# Generate thumbnail overview
python scripts/thumbnail.py presentation.pptx
```

## Step 2: Unpack

PPTX files are ZIP archives. Extract to inspect/edit XML:

```bash
# Using Python
python scripts/office/unpack.py presentation.pptx unpacked/

# Or manually (PowerShell)
Copy-Item presentation.pptx temp.zip
Expand-Archive temp.zip -DestinationPath unpacked
```

### Key Files to Edit

| Path | Purpose |
|------|---------|
| `ppt/theme/theme1.xml` | Color palette, fonts |
| `ppt/slides/slide1.xml` | Individual slide content |
| `ppt/slideMasters/slideMaster1.xml` | Master layout templates |
| `ppt/slideLayouts/` | Specific layout templates |
| `ppt/media/` | Images, icons |

---

## Step 3: Apply Copilot Branding

### Update Theme Colors

In `ppt/theme/theme*.xml`, ensure the color scheme matches:

```xml
<a:clrScheme name="Microsoft Copilot">
  <a:dk1><a:sysClr val="windowText" lastClr="000000"/></a:dk1>
  <a:lt1><a:sysClr val="window" lastClr="FFFFFF"/></a:lt1>
  <a:dk2><a:srgbClr val="091F2C"/></a:dk2>
  <a:lt2><a:srgbClr val="F4F3F5"/></a:lt2>
  <a:accent1><a:srgbClr val="C5B4E3"/></a:accent1>
  <a:accent2><a:srgbClr val="8661C5"/></a:accent2>
  <a:accent3><a:srgbClr val="463668"/></a:accent3>
  <a:accent4><a:srgbClr val="0078D4"/></a:accent4>
  <a:accent5><a:srgbClr val="2A446F"/></a:accent5>
  <a:accent6><a:srgbClr val="C03BC4"/></a:accent6>
  <a:hlink><a:srgbClr val="0078D4"/></a:hlink>
  <a:folHlink><a:srgbClr val="8661C5"/></a:folHlink>
</a:clrScheme>
```

### Update Fonts

```xml
<a:fontScheme name="Segoe UI">
  <a:majorFont>
    <a:latin typeface="Segoe UI Semibold"/>
  </a:majorFont>
  <a:minorFont>
    <a:latin typeface="Segoe UI"/>
  </a:minorFont>
</a:fontScheme>
```

### Add Gradient Borders

For the signature Copilot gradient border on shapes:

```xml
<a:ln>
  <a:gradFill flip="none" rotWithShape="1">
    <a:gsLst>
      <a:gs pos="0">
        <a:srgbClr val="C03BC4"/>
      </a:gs>
      <a:gs pos="100000">
        <a:srgbClr val="0078D4"/>
      </a:gs>
    </a:gsLst>
    <a:lin ang="13500000" scaled="1"/>
  </a:gradFill>
</a:ln>
```

### Add Gradient Text (for titles)

```xml
<a:rPr lang="en-US" sz="3600" b="1">
  <a:gradFill flip="none">
    <a:gsLst>
      <a:gs pos="0">
        <a:srgbClr val="3E76D4"/>
      </a:gs>
      <a:gs pos="58000">
        <a:srgbClr val="8661C5"/>
      </a:gs>
      <a:gs pos="100000">
        <a:srgbClr val="C73ECC"/>
      </a:gs>
    </a:gsLst>
    <a:lin ang="0" scaled="0"/>
  </a:gradFill>
  <a:latin typeface="Aptos Display"/>
</a:rPr>
```

---

## Step 4: Clean

Remove unused slide layouts, media, and relationships to reduce file size.

## Step 5: Pack

Re-compress the folder back into PPTX:

```bash
# PowerShell
Compress-Archive -Path unpacked\* -DestinationPath output.zip
Rename-Item output.zip output.pptx

# Or use Python
python scripts/office/pack.py unpacked/ output.pptx
```

---

## Common Edits

### Change Slide Title to Gradient

Find the title text run in `ppt/slides/slideX.xml` and wrap with gradient fill properties.

### Add Copilot Logo

1. Add logo image to `ppt/media/`
2. Update `[Content_Types].xml` if new format
3. Add relationship in `ppt/slides/_rels/slideX.xml.rels`
4. Add `<p:pic>` element in slide XML

### Create Section Badge Pill

```xml
<p:sp>
  <p:nvSpPr>
    <p:cNvPr id="55" name="Badge"/>
    <p:cNvSpPr/>
    <p:nvPr/>
  </p:nvSpPr>
  <p:spPr>
    <a:xfrm>
      <a:off x="700355" y="1129252"/>
      <a:ext cx="1811983" cy="273059"/>
    </a:xfrm>
    <a:prstGeom prst="roundRect">
      <a:avLst>
        <a:gd name="adj" fmla="val 50000"/>
      </a:avLst>
    </a:prstGeom>
    <a:gradFill flip="none" rotWithShape="1">
      <a:gsLst>
        <a:gs pos="0">
          <a:srgbClr val="C03BC4"/>
        </a:gs>
        <a:gs pos="29000">
          <a:srgbClr val="8661C5"/>
        </a:gs>
        <a:gs pos="100000">
          <a:srgbClr val="0078D4"/>
        </a:gs>
      </a:gsLst>
      <a:path path="circle">
        <a:fillToRect l="100000" t="100000"/>
      </a:path>
    </a:gradFill>
    <a:ln><a:noFill/></a:ln>
  </p:spPr>
  <p:txBody>
    <a:bodyPr anchor="ctr"/>
    <a:p>
      <a:pPr algn="ctr"/>
      <a:r>
        <a:rPr lang="en-US" sz="1400" b="1">
          <a:solidFill><a:srgbClr val="FFFFFF"/></a:solidFill>
          <a:latin typeface="Segoe UI Semibold"/>
        </a:rPr>
        <a:t>Section Name</a:t>
      </a:r>
    </a:p>
  </p:txBody>
</p:sp>
```

---

## Verification

After editing, always:

1. Open in PowerPoint to verify rendering
2. Check gradient colors display correctly
3. Verify fonts are applied
4. Test on multiple machines (font availability)
