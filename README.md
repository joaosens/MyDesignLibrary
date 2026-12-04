# My Design Library

## Overview
A collection of reusable React components delivering high‑performance visual effects such as light rays, side rays, spotlights, flux lines, light tunnels, noise textures, meteors, particles, squiggly text and text reveal. Designed for modern web apps requiring WebGL2‑accelerated graphics and seamless Tailwind/Aceternity integration.

## Tech Stack
- **Framework:** React 18 (client components)
- **Language:** TypeScript & JavaScript (JSX/TSX)
- **Graphics:** WebGL2 shaders (GLSL ES 3.0) via canvas
- **Styling:** Tailwind CSS, CSS modules
- **Utilities:** clsx, tailwind‑merge, motion (compatible with framer‑motion), shadcn/ui helpers
- **Package Manager:** pnpm / npm
- **Build:** Vite / Next.js (compatible)

## Architecture & Features
- **Component Isolation:** Each effect lives in `components/ui/` with a dedicated `.jsx/.tsx` file and a matching `.css` file.
- **Shader Management:** Vertex and fragment shaders are defined as template literals and compiled at runtime, keeping shader code co‑located with the component.
- **Performance Controls:** Pixel budget constants, pulse limits, and dynamic throttling to stay within GPU limits.
- **Responsive Interaction:** Cursor tracking, pointer‑based orientation, and optional click‑triggered pulses.
- **Theming:** Props allow color overrides; Tailwind utilities enable easy styling.
- **Documentation:** Auto‑generated Markdown per component with usage examples and prop tables.

## Quick Setup
```bash
# Install the library
npm i my-design-library   # or pnpm add my-design-library

# Install peer dependencies
npx shadcn@latest add @react-bits/LightRays-JS-CSS @react-bits/SideRays-JS-CSS @react-bits/FluxLines-JS-CSS @react-bits/LightTunnel-JS-CSS @aceternity/spotlight @magicui/noise-texture @magicui/meteors @magicui/particles @aceternity/squiggly-text @magicui/text-reveal

# Add Tailwind plugins if not present
# tailwind.config.js
module.exports = {
  content: ["./src/**/*.{js,ts,jsx,tsx}", "./node_modules/my-design-library/**/*.tsx"],
  theme: { extend: {} },
  plugins: [],
};
```
Import and use any component:
```tsx
import { LightRays, SpotLight } from "my-design-library/components/ui";

function App() {
  return (
    <div className="relative min-h-screen">
      <LightRays origin="top-center" />
      <SpotLight className="text-white" />
    </div>
  );
}
```

## License
MIT © 2024 My Design Library contributors.