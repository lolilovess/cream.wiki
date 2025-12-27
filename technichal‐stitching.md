# 🛠️ Technical Stitching
### The Nerdy "Sturdy-Stitch" Specs

this is for the high-tier users who want to know why this code doesn't malfunction.

### 🧪 The Blue-Hijack Logic
discord tries to force its colors on us. we use a "hijack" method on the core variables to shut that down:
`--background-primary: #f3efe0 !important;`
`--background-secondary: #e6e1cf !important;`

by locking these with `!important`, we tell the browser that our ivory paper is more important than discord's default blue.

### 🖋️ Bold Typography
we don't do thin, corporate lines.
* **font**: "Comic Sans MS"
* **weight**: `800` (Extra Bold)
* **smoothing**: antialiased

this ensures the ink looks thick and heavy on the paper.