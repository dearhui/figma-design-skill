---
name: figma-design
description: Design UI components and pages in Figma Desktop using figma-cli (figma-ds-cli). Use this skill whenever the user wants to create, modify, or prototype UI designs in Figma — including app screens, components, icons, color systems, design tokens, slots, or page layouts. Also trigger when the user mentions Figma design, UI mockups, design systems, wireframes, prototyping, or wants to visualize app interfaces. Even if the user just says "design a card" or "make a login screen" without mentioning Figma, use this skill if Figma Desktop is the likely target. This skill covers the full workflow from setup and connecting through component creation, variable systems, and page assembly.
---

# Figma Design Workflow

Design UI in Figma Desktop programmatically via figma-cli. No Figma API key needed — connects directly to the desktop app.

## Before You Start — Setup Checklist

Every time this skill is invoked, run through this checklist silently before doing any design work. Do not show raw commands to the user — just handle it and report status.

### Step 1: Check if figma-cli is installed

```bash
ls ~/Developer/figma-cli/package.json 2>/dev/null
```

If the file does NOT exist, figma-cli is not installed. Clone and install it:

```bash
git clone https://github.com/silships/figma-cli.git ~/Developer/figma-cli
cd ~/Developer/figma-cli && npm install
```

If it exists but `node_modules` is missing, just run install:

```bash
ls ~/Developer/figma-cli/node_modules/.package-lock.json 2>/dev/null || (cd ~/Developer/figma-cli && npm install)
```

### Step 2: Check if Figma Desktop is running

```bash
pgrep -x Figma >/dev/null 2>&1 && echo "running" || echo "not running"
```

If not running, tell the user: "Please open Figma Desktop and open a design file, then let me know when ready." Do not proceed until Figma is confirmed running.

### Step 3: Connect to Figma

Check daemon status first — if already connected, skip this step:

```bash
cd ~/Developer/figma-cli && node src/index.js daemon status 2>&1
```

If not connected, establish connection:

```bash
cd ~/Developer/figma-cli && node src/index.js connect
```

Wait for `Connected to Figma` and `Speed daemon running`.

If connection fails with permission errors (macOS), tell the user:
> "Figma connection needs Full Disk Access. Go to System Settings → Privacy & Security → Full Disk Access, add your Terminal app, then restart Terminal."

Alternatively, use Safe Mode (no patching needed):
```bash
cd ~/Developer/figma-cli && node src/index.js connect --safe
```
Then tell the user: "Please start the FigCli plugin in Figma: Plugins → Development → FigCli"

### Step 4: Ready

Once connected, tell the user something like: "Connected to Figma! What would you like to design?" Then proceed with their request.

All commands below run from `~/Developer/figma-cli`.

## Two Ways to Create Elements

### Method 1: JSX `render` (Preferred for Quick Creation)

The `render` command uses JSX-like syntax with **smart positioning** (auto-avoids overlaps). Best for most UI creation tasks.

```bash
node src/index.js render '<Frame name="Card" w={320} h={200} bg="#18181b" rounded={12} flex="col" p={24} gap={12}>
  <Text size={18} weight="bold" color="#fff">Title</Text>
  <Text size={14} color="#a1a1aa" w="fill">Description text that wraps properly</Text>
  <Frame bg="#3b82f6" px={16} py={8} rounded={6} flex="row" justify="center">
    <Text size={14} weight="medium" color="#fff">Button</Text>
  </Frame>
</Frame>'
```

**JSX Props Reference:**

| Category | Props |
|----------|-------|
| Layout | `flex="row\|col"` `gap={16}` `justify="start\|center\|end\|between"` `items="start\|center\|end"` |
| Size | `w={320}` `h={200}` `w="fill"` `grow={1}` `minW={100}` `maxW={500}` |
| Padding | `p={24}` `px={16}` `py={8}` `pt={8}` `pr={16}` `pb={8}` `pl={16}` |
| Appearance | `bg="#fff"` `stroke="#000"` `strokeWidth={2}` `opacity={0.5}` `rounded={16}` |
| Effects | `shadow="0 4 12 #0001"` `blur={10}` `overflow="hidden"` `rotate={45}` |
| Text | `<Text size={18} weight="bold" color="#000" font="Inter" w="fill">` |
| Position | `position="absolute"` `x={12}` `y={12}` |
| Wrap | `wrap={true}` `rowGap={12}` |

**Critical: Text wrapping requires `w="fill"` on EVERY Text node AND its parent Frame.**

**Common prop mistakes (silently ignored!):**
```
WRONG              → RIGHT
layout="horizontal"  flex="row"
padding={24}         p={24}
fill="#fff"          bg="#fff"
cornerRadius={12}    rounded={12}
fontSize={18}        size={18}
```

### Method 2: `eval` with Figma API (For Complex Logic)

Use `eval` when you need programmatic control — loops, conditionals, variable detection, or complex component hierarchies.

```javascript
node src/index.js eval "(async () => {
  await figma.loadFontAsync({ family: 'Inter', style: 'Bold' });
  await figma.loadFontAsync({ family: 'Inter', style: 'Regular' });

  // Smart positioning
  const nodes = figma.currentPage.children.map(n => ({ x: n.x, w: n.width }));
  const startX = Math.max(0, ...nodes.map(n => n.x + n.w)) + 100;

  const frame = figma.createFrame();
  frame.name = 'MyComponent';
  frame.x = startX; frame.y = 0;
  frame.resize(358, 1);
  frame.fills = [{ type: 'SOLID', color: { r: 1, g: 1, b: 1 } }];
  frame.cornerRadius = 20;
  frame.layoutMode = 'VERTICAL';
  frame.primaryAxisSizingMode = 'AUTO';
  frame.counterAxisSizingMode = 'FIXED';
  frame.itemSpacing = 8;
  frame.paddingTop = frame.paddingBottom = 16;
  frame.paddingLeft = frame.paddingRight = 16;

  // Add text (FILL sizing AFTER appendChild)
  const text = figma.createText();
  text.characters = 'Hello';
  text.fontSize = 16;
  text.fontName = { family: 'Inter', style: 'Bold' };
  text.fills = [{ type: 'SOLID', color: { r: 0.2, g: 0.2, b: 0.2 } }];
  frame.appendChild(text);
  text.layoutSizingHorizontal = 'FILL';

  const comp = figma.createComponentFromNode(frame);
  figma.viewport.scrollAndZoomIntoView([comp]);
  return { id: comp.id, name: comp.name };
})()"
```

### Batch Creation

```bash
node src/index.js render-batch '[
  "<Frame name=\"Card 1\" w={300} bg=\"#fff\" rounded={12} p={16}><Text>Card 1</Text></Frame>",
  "<Frame name=\"Card 2\" w={300} bg=\"#fff\" rounded={12} p={16}><Text>Card 2</Text></Frame>"
]' -d row -g 40
```

### Quick Primitives

```bash
node src/index.js create rect "Card" -w 320 -h 200 --fill "#fff" --radius 12
node src/index.js create circle "Avatar" -w 48 --fill "#3b82f6"
node src/index.js create text "Hello" -s 24 -c "#000" -w bold
node src/index.js create icon lucide:star -s 24 -c "#f59e0b"
node src/index.js create autolayout "Container" -d col -g 16 -p 24 --fill "#fff"
```

## Core Principle: Component-First Design

1. **Design each element independently** — verify it looks correct
2. **Convert to Component** — `node src/index.js node to-component "NODE_ID"` or `figma.createComponentFromNode(frame)` in eval
3. **Compose pages using instances** — `comp.createInstance()`
4. **Modify the component to update all instances** — single source of truth

## Design Tokens & Variables

### Presets (One Command)

```bash
node src/index.js tokens preset shadcn   # 276 vars: Light/Dark mode semantic tokens
node src/index.js tokens tailwind        # 242 vars: full Tailwind color palette
node src/index.js tokens ds              # IDS Base design system colors
node src/index.js tokens spacing         # Spacing tokens
```

### Variable Binding with `var:` Syntax

Bind design tokens inline at creation time — no separate bind commands needed:

```bash
# In render JSX
node src/index.js render '<Frame bg="var:card" stroke="var:border" rounded={12} p={24}>
  <Text color="var:foreground" size={18}>Title</Text>
  <Frame bg="var:primary" px={16} py={8} rounded={8}>
    <Text color="var:primary-foreground">Button</Text>
  </Frame>
</Frame>'

# In create commands
node src/index.js create rect "Card" --fill "var:card" --stroke "var:border"
node src/index.js set fill "var:primary"
```

**Available shadcn variables:** `background`, `foreground`, `card`, `card-foreground`, `primary`, `primary-foreground`, `secondary`, `secondary-foreground`, `muted`, `muted-foreground`, `accent`, `accent-foreground`, `border`, `input`, `ring`

### Variable Management

```bash
node src/index.js var list               # Show all variables
node src/index.js var visualize          # Render color swatches on canvas
node src/index.js var delete-all         # Remove all
node src/index.js bind fill "primary/500"  # Bind to node
```

## Icons (150k+ via Iconify)

```bash
# Direct creation
node src/index.js create icon lucide:star -s 24 -c "#f59e0b"
node src/index.js create icon lucide:settings -s 20 -c "#a1a1aa"
node src/index.js create icon mdi:home -s 24 -c "#3b82f6"
```

In `eval`, fetch SVG then insert:
```bash
curl -s "https://api.iconify.design/lucide/settings.svg?width=20&height=20&color=%23666"
```
```javascript
const node = figma.createNodeFromSvg('<svg ...>...</svg>');
node.resize(20, 20);
parentFrame.appendChild(node);
```

Common icons: `lucide/settings`, `lucide/plus`, `lucide/x`, `lucide/chevron-left`, `lucide/chevron-down`, `lucide/search`, `lucide/pencil`, `lucide/trash-2`, `lucide/clock`, `lucide/heart`

## Slots (Flexible Component Content)

Figma's native slots allow designers to add/remove/reorder content in component instances.

```bash
node src/index.js slot create "Content" --flex col --gap 8 --padding 16
node src/index.js slot list
node src/index.js slot preferred "Slot#1:2" "comp-id-1" "comp-id-2"
node src/index.js slot convert "frame-id" --name "Actions"
```

In JSX:
```jsx
<Frame name="Card" w={300} bg="#18181b" rounded={12} flex="col" p={16} gap={12}>
  <Text size={18} weight="bold" color="#fff">Title</Text>
  <Slot name="Content" flex="col" gap={8} w="fill">
    <Text size={14} color="#a1a1aa">Default content</Text>
  </Slot>
</Frame>
```

**Note:** `isSlot = true` does NOT work in eval. Use `slot convert` command instead.

## Verification

Always verify after creating visual elements:

```bash
node src/index.js verify "NODE_ID"    # Quick screenshot
```

For higher quality (2x export):
```javascript
node src/index.js eval "(async () => {
  const node = await figma.getNodeByIdAsync('NODE_ID');
  const bytes = await node.exportAsync({ format: 'PNG', constraint: { type: 'SCALE', value: 2 } });
  return { base64: figma.base64Encode(bytes) };
})()" | node -e "
const fs=require('fs'); let d='';
process.stdin.on('data',c=>d+=c);
process.stdin.on('end',()=>{
  fs.writeFileSync('/tmp/component-2x.png',Buffer.from(JSON.parse(d).base64,'base64'));
});"
```
Then read `/tmp/component-2x.png` to visually confirm.

## Composing Pages

Build individual components first, then compose into phone frames:

```javascript
node src/index.js eval "(async () => {
  const phone = figma.createFrame();
  phone.name = 'PageName';
  phone.resize(390, 844); // iPhone 15 Pro
  phone.fills = [{ type: 'SOLID', color: { r: 1, g: 0.97, b: 0.95 } }];
  phone.layoutMode = 'VERTICAL';
  phone.primaryAxisSizingMode = 'FIXED';
  phone.counterAxisSizingMode = 'FIXED';
  phone.cornerRadius = 40;
  phone.clipsContent = true;

  // Status bar spacer
  const sb = figma.createFrame();
  sb.name = 'StatusBar'; sb.fills = [];
  phone.appendChild(sb);
  sb.layoutSizingHorizontal = 'FILL'; sb.resize(390, 54);

  // Insert component instances
  const comp = await figma.getNodeByIdAsync('COMP_ID');
  const inst = comp.createInstance();
  phone.appendChild(inst);
  inst.layoutSizingHorizontal = 'FILL';

  figma.viewport.scrollAndZoomIntoView([phone]);
  return { id: phone.id };
})()"
```

For webpage designs, use one parent frame with all sections:
```bash
node src/index.js render '<Frame name="Landing" w={1440} flex="col" bg="#0a0a0f">
  <Frame name="Hero" w="fill" h={800} flex="col" justify="center" items="center" gap={24} p={80}>
    <Text size={64} weight="bold" color="#fff">Headline</Text>
  </Frame>
</Frame>'
```

## Inspecting & Modifying

```bash
node src/index.js canvas info            # What's on canvas
node src/index.js find "Button"          # Find by name
node src/index.js get "1:234"            # Get node properties
node src/index.js node tree "1:234"      # Show tree structure
node src/index.js set fill "#3b82f6" -n "1:234"   # Change fill
node src/index.js set radius 12          # Set corner radius
node src/index.js set autolayout row -g 8 -p 16   # Apply auto-layout
node src/index.js arrange -g 100 -c 3    # Arrange in grid
```

## Export

```bash
node src/index.js export node "1:234" -s 2 -f png  # Export node at 2x
node src/index.js export css              # Variables as CSS
node src/index.js export tailwind         # Tailwind config
node src/index.js export-jsx "1:234"      # Export as React JSX
node src/index.js export-storybook "1:234"  # Storybook stories
```

## Lint & Analysis

```bash
node src/index.js lint                    # Check all design rules
node src/index.js lint --fix              # Auto-fix issues
node src/index.js lint --preset accessibility  # WCAG checks
node src/index.js analyze colors          # Color usage report
node src/index.js analyze typography      # Typography audit
node src/index.js analyze spacing         # Spacing consistency
node src/index.js analyze clusters        # Find repeated patterns
```

## Critical Sizing Rules (for eval)

```
// Fixed-size elements (badges, circles, icons) — use FIXED sizing
badge.layoutSizingHorizontal = 'FIXED';
badge.layoutSizingVertical = 'FIXED';
badge.resize(56, 56);

// Text that should wrap — use FILL (AFTER appendChild!)
text.layoutSizingHorizontal = 'FILL';

// VERTICAL layout: primaryAxis=height, counterAxis=width
//   primaryAxisSizingMode = 'AUTO' → height hugs content
//   counterAxisSizingMode = 'FIXED' → width stays fixed

// HORIZONTAL layout: primaryAxis=width, counterAxis=height
//   Grow to fill: element.layoutGrow = 1;
```

## Color Helper (for eval)

```javascript
function hex(h) {
  return { r: parseInt(h.slice(1,3),16)/255, g: parseInt(h.slice(3,5),16)/255, b: parseInt(h.slice(5,7),16)/255 };
}
frame.fills = [{ type: 'SOLID', color: hex('#E8724A') }];
```

## Component Documentation

After creating components, maintain a reference document with:
1. **Component list** — ID, name, description
2. **Color palette** — hex codes and purpose
3. **Page list** — compositions and component usage

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Text cut off in render | Add `w="fill"` to ALL Text nodes and parent Frame |
| Element squished in auto-layout | Set `layoutSizingHorizontal = 'FIXED'` + `resize()` |
| Component height = 1px | `primaryAxisSizingMode = 'AUTO'`, `counterAxisSizingMode = 'FIXED'` |
| Fonts not rendering in eval | Add `await figma.loadFontAsync(...)` before creating text |
| Connection lost | `node src/index.js daemon restart` or re-run `connect` |
| Overlapping elements | Use `render` (has smart positioning) or calculate `startX` in eval |
| render-batch timeout | Break into smaller `render` calls, or use `eval` for complex UIs |
| Permission error (macOS) | System Settings → Privacy → Full Disk Access → add Terminal |
| Slot `isSlot=true` not working | Use `node src/index.js slot convert` command instead |
