---
name: figma-design
description: Design UI components and pages in Figma Desktop using figma-cli. Use this skill whenever the user wants to create, modify, or prototype UI designs in Figma — including app screens, components, icons, color systems, or page layouts. Also trigger when the user mentions Figma design, UI mockups, design systems, or wants to visualize app interfaces. This skill covers the full workflow from connecting to Figma through component creation to page assembly.
---

# Figma Design Workflow

Design UI in Figma Desktop programmatically via figma-cli. No Figma API key needed — connects directly to the desktop app.

## Prerequisites

- **Figma Desktop** must be open (not browser version)
- **figma-cli** installed at `~/Developer/figma-cli`
- Run `cd ~/Developer/figma-cli && npm install` if first time

## Core Principle: Component-First Design

Never build full pages directly. Always follow this sequence:

1. **Design each element as an independent component** — verify it looks correct in isolation
2. **Convert to Figma Component** — `createComponentFromNode` makes it reusable
3. **Compose pages using instances** — `createInstance` references the component
4. **Modify the component to update all instances** — single source of truth

This mirrors how professional design systems work and avoids duplicated effort.

## Connection

```bash
cd ~/Developer/figma-cli
node src/index.js connect
```

Wait for `✔ Connected to Figma` and `✔ Speed daemon running`. Check status anytime:

```bash
node src/index.js daemon status
```

## Creating Elements

Use `eval` with native Figma API. Do NOT use the `render` command (it depends on `figma-use` which may not be installed).

### Template: Creating a Component

```javascript
node src/index.js eval "(async () => {
  // 1. Load fonts
  await figma.loadFontAsync({ family: 'Inter', style: 'Bold' });
  await figma.loadFontAsync({ family: 'Inter', style: 'Medium' });
  await figma.loadFontAsync({ family: 'Inter', style: 'Regular' });

  // 2. Find safe position (avoid overlapping existing work)
  const nodes = figma.currentPage.children.map(n => ({ x: n.x, w: n.width }));
  const startX = Math.max(0, ...nodes.map(n => n.x + n.w)) + 100;

  // 3. Create frame
  const frame = figma.createFrame();
  frame.name = 'MyComponent';
  frame.x = startX; frame.y = 0;
  frame.resize(358, 1); // Fixed width, auto height
  frame.fills = [{ type: 'SOLID', color: { r: 1, g: 1, b: 1 } }];
  frame.cornerRadius = 20;
  frame.layoutMode = 'VERTICAL';       // or 'HORIZONTAL'
  frame.primaryAxisSizingMode = 'AUTO'; // Height hugs content (vertical layout)
  frame.counterAxisSizingMode = 'FIXED'; // Width stays fixed (vertical layout)
  frame.itemSpacing = 8;
  frame.paddingTop = frame.paddingBottom = 16;
  frame.paddingLeft = frame.paddingRight = 16;

  // 4. Add children...
  // (see patterns below)

  // 5. Convert to component
  const comp = figma.createComponentFromNode(frame);
  comp.name = 'MyComponent';

  figma.viewport.scrollAndZoomIntoView([comp]);
  return { id: comp.id, name: comp.name };
})()"
```

### Critical Sizing Rules

These prevent the most common visual bugs:

```
// Fixed-size elements (badges, circles, icons) MUST use FIXED sizing
// Otherwise auto-layout will squish them
badge.layoutSizingHorizontal = 'FIXED';
badge.layoutSizingVertical = 'FIXED';
badge.resize(56, 56);

// Text that should wrap MUST use FILL
text.layoutSizingHorizontal = 'FILL';

// In VERTICAL layout:
//   primaryAxis = vertical (height), counterAxis = horizontal (width)
//   primaryAxisSizingMode = 'AUTO' → height hugs content
//   counterAxisSizingMode = 'FIXED' → width stays fixed

// In HORIZONTAL layout:
//   primaryAxis = horizontal (width), counterAxis = vertical (height)
//   Grow to fill: element.layoutGrow = 1;
```

### Color Helper

```javascript
function hex(h) {
  const r = parseInt(h.slice(1,3),16)/255;
  const g = parseInt(h.slice(3,5),16)/255;
  const b = parseInt(h.slice(5,7),16)/255;
  return { r, g, b };
}

// Usage
frame.fills = [{ type: 'SOLID', color: hex('#E8724A') }];

// Gradient
frame.fills = [{
  type: 'GRADIENT_LINEAR',
  gradientStops: [
    { position: 0, color: { r: 0.91, g: 0.45, b: 0.29, a: 1 } },
    { position: 1, color: { r: 0.88, g: 0.38, b: 0.38, a: 1 } }
  ],
  gradientTransform: [[0, 1, 0], [-1, 0, 1]]
}];
```

### Common Patterns

**Text node:**
```javascript
const text = figma.createText();
text.characters = 'Hello';
text.fontSize = 16;
text.fontName = { family: 'Inter', style: 'Bold' };
text.fills = [{ type: 'SOLID', color: hex('#333333') }];
text.textAlignHorizontal = 'CENTER';
parent.appendChild(text);
text.layoutSizingHorizontal = 'FILL'; // After appendChild!
```

**Stroke & border:**
```javascript
frame.strokes = [{ type: 'SOLID', color: hex('#F0E0D0') }];
frame.strokeWeight = 1;
```

**Rounded circle (e.g., number badge):**
```javascript
const circle = figma.createFrame();
circle.resize(64, 64);
circle.cornerRadius = 32;
circle.fills = [{ type: 'SOLID', color: hex('#FFF0E5') }];
circle.strokes = [{ type: 'SOLID', color: hex('#E8724A') }];
circle.strokeWeight = 2;
circle.layoutMode = 'HORIZONTAL';
circle.primaryAxisSizingMode = 'FIXED';
circle.counterAxisSizingMode = 'FIXED';
circle.primaryAxisAlignItems = 'CENTER';
circle.counterAxisAlignItems = 'CENTER';
```

**Spacer (push items apart):**
```javascript
const spacer = figma.createFrame();
spacer.fills = []; spacer.resize(10, 1);
parent.appendChild(spacer);
spacer.layoutGrow = 1;
```

**Tag / pill:**
```javascript
const tag = figma.createFrame();
tag.fills = [{ type: 'SOLID', color: hex('#FFF0E5') }];
tag.cornerRadius = 6;
tag.paddingLeft = tag.paddingRight = 8;
tag.paddingTop = tag.paddingBottom = 4;
tag.layoutMode = 'HORIZONTAL';
tag.primaryAxisSizingMode = 'AUTO';
tag.counterAxisSizingMode = 'AUTO';
parent.appendChild(tag);
const t = figma.createText();
t.characters = 'Label';
t.fontSize = 12;
t.fontName = { family: 'Inter', style: 'Medium' };
t.fills = [{ type: 'SOLID', color: hex('#C4956A') }];
tag.appendChild(t);
```

## Icons via Iconify API

SF Symbols aren't directly available, but Lucide icons are visually similar. Fetch SVG with curl, then insert via `createNodeFromSvg`.

### Step 1: Fetch SVG
```bash
curl -s "https://api.iconify.design/lucide/settings.svg?width=20&height=20&color=%23C4956A"
```

### Step 2: Insert in eval
```javascript
const svgString = '<svg ...>...</svg>'; // From curl output
const node = figma.createNodeFromSvg(svgString);
node.name = 'icon-settings';
node.resize(20, 20);
parentFrame.appendChild(node);
```

### Common icon mappings (lucide library)
| Icon | Name | SF Symbol equivalent |
|------|------|---------------------|
| Settings | `lucide/settings` | gearshape |
| Plus | `lucide/plus` | plus |
| Close | `lucide/x` | xmark |
| Back | `lucide/chevron-left` | chevron.left |
| Down | `lucide/chevron-down` | chevron.down |
| Search | `lucide/search` | magnifyingglass |
| Edit | `lucide/pencil` | pencil |
| Delete | `lucide/trash-2` | trash |
| Refresh | `lucide/refresh-cw` | arrow.clockwise |
| Clock | `lucide/clock` | clock |

Other libraries: `mdi`, `material-symbols`, `heroicons`. Full list at iconify.design.

## Verification

The `verify` command's resolution is low. Always use `exportAsync` at 2x for accurate verification:

```javascript
node src/index.js eval "(async () => {
  const node = await figma.getNodeByIdAsync('NODE_ID');
  const bytes = await node.exportAsync({
    format: 'PNG',
    constraint: { type: 'SCALE', value: 2 }
  });
  return { base64: figma.base64Encode(bytes) };
})()" | node -e "
const fs = require('fs');
let d = '';
process.stdin.on('data', c => d += c);
process.stdin.on('end', () => {
  const obj = JSON.parse(d);
  fs.writeFileSync('/tmp/component-2x.png', Buffer.from(obj.base64, 'base64'));
  console.log('Saved');
});
"
```

Then read `/tmp/component-2x.png` to visually confirm.

## Composing Pages

After building individual components, compose them into full pages using instances:

```javascript
node src/index.js eval "(async () => {
  // Create phone frame
  const phone = figma.createFrame();
  phone.name = 'PageName';
  phone.resize(390, 844); // iPhone 15 Pro
  phone.fills = [{ type: 'SOLID', color: hex('#FFF8F3') }];
  phone.layoutMode = 'VERTICAL';
  phone.primaryAxisSizingMode = 'FIXED';
  phone.counterAxisSizingMode = 'FIXED';
  phone.itemSpacing = 0;
  phone.cornerRadius = 40;
  phone.clipsContent = true;

  // Status bar spacer
  const sb = figma.createFrame();
  sb.name = 'StatusBar'; sb.fills = [];
  phone.appendChild(sb);
  sb.layoutSizingHorizontal = 'FILL';
  sb.resize(390, 54);

  // Insert component instances
  const headerComp = await figma.getNodeByIdAsync('HEADER_COMP_ID');
  const headerInst = headerComp.createInstance();

  // Wrap with padding if needed
  const wrapper = figma.createFrame();
  wrapper.fills = [];
  wrapper.layoutMode = 'HORIZONTAL';
  wrapper.paddingLeft = wrapper.paddingRight = 16;
  wrapper.paddingTop = 8; wrapper.paddingBottom = 12;
  phone.appendChild(wrapper);
  wrapper.layoutSizingHorizontal = 'FILL';
  wrapper.appendChild(headerInst);
  headerInst.layoutSizingHorizontal = 'FILL';

  // Scrollable content area
  const content = figma.createFrame();
  content.fills = [];
  content.layoutMode = 'VERTICAL';
  content.paddingLeft = content.paddingRight = 16;
  content.paddingTop = 8;
  content.itemSpacing = 16;
  phone.appendChild(content);
  content.layoutSizingHorizontal = 'FILL';
  content.layoutGrow = 1; // Fill remaining space
  content.clipsContent = true;

  // Add more instances...
  const cardComp = await figma.getNodeByIdAsync('CARD_COMP_ID');
  const cardInst = cardComp.createInstance();
  content.appendChild(cardInst);
  cardInst.layoutSizingHorizontal = 'FILL';

  figma.viewport.scrollAndZoomIntoView([phone]);
  return { id: phone.id };
})()"
```

## Inspecting Existing Designs

```bash
# List all top-level nodes
node src/index.js eval "figma.currentPage.children.map(n => ({ id: n.id, name: n.name, type: n.type }))"

# Check node dimensions and children
node src/index.js eval "(async () => {
  const n = await figma.getNodeByIdAsync('NODE_ID');
  return {
    w: n.width, h: n.height,
    layoutMode: n.layoutMode,
    children: n.children ? n.children.map(c => ({ id: c.id, name: c.name, type: c.type, w: Math.round(c.width), h: Math.round(c.height) })) : []
  };
})()"

# Screenshot existing design
node src/index.js verify "NODE_ID" --save
```

## Modifying Existing Nodes

```javascript
node src/index.js eval "(async () => {
  const node = await figma.getNodeByIdAsync('NODE_ID');

  // Change properties
  node.cornerRadius = 0;
  node.fills = [{ type: 'SOLID', color: hex('#FF0000') }];
  node.layoutSizingHorizontal = 'FIXED';
  node.resize(64, 64);

  // Delete a node
  node.remove();

  // Find child by name
  const child = node.findOne(n => n.name === 'ChildName');

  return { done: true };
})()"
```

## Documentation

After creating components, maintain a reference document in the project with:

1. **Component list** — ID, name, description for each component
2. **Color palette** — All colors used with hex codes and purpose
3. **Page list** — Full page compositions and which components they use

This ensures future sessions can reference existing work without re-exploring the Figma file.

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Element squished in auto-layout | Sizing mode is HUG/AUTO | Set `layoutSizingHorizontal = 'FIXED'` + `resize()` |
| Component height = 1px | Wrong axis sizing | For vertical layout: `primaryAxisSizingMode = 'AUTO'`, `counterAxisSizingMode = 'FIXED'` |
| `render` command fails | `figma-use` not installed | Use `eval` with Figma API instead |
| Fonts not rendering | Font not loaded | Add `await figma.loadFontAsync(...)` before creating text |
| Daemon not running | Connection lost | `node src/index.js daemon restart` or reconnect |
| Overlapping elements | No smart positioning | Calculate `startX` from existing nodes before creating |
