# 8. Design System Documentation

## Theme Explanation
The Web-Nexus design system is built around a "Dark Hacker/Retro" theme. It avoids clinical, corporate white layouts in favor of deep blues, slates, and blacks, accented by vibrant, highly contrasting colors like yellow and blue. The use of custom cursors and GIF thumbnails reinforces an interactive, slightly gamified learning environment.

## Color Palette
The color system relies heavily on Tailwind CSS default scales, specifically tailored for dark mode.

- **Backgrounds**:
  - Primary Base: `bg-[#020617]` (Very deep slate/black) - Used for the main body and sections.
  - Card/Container Base: `bg-gray-800` - Used for vulnerability tiles and review cards to create depth against the darker background.
  - Footer Base: `bg-gray-950`
- **Text**:
  - Primary: `text-white`
  - Secondary/Body: `text-gray-200` to `text-gray-300` (Reduces eye strain compared to pure white on black).
  - Accents: `text-blue-400` (Links, subheadings), `text-yellow-400` (Selection styling).
- **Accents & Borders**:
  - Buttons: Base `bg-yellow-300`, Hover `bg-yellow-600`, Border `rgb(221,170,16)`.
  - Borders: `border-[#3E4B5E]` (Header separation), `border-blue-500` (Avatar rings).

## Typography System
The project uses two distinct Google Fonts to balance aesthetics and readability.

1. **Display/Heading Font: `Press Start 2P`**
   - **Usage**: Main headers, button text, logo text.
   - **Characteristics**: A blocky, pixelated, 8-bit retro font.
   - **Styling**: Often combined with text shadows (`drop-shadow-[5px_5px_0px_black]`) to create a 3D, embossed look.

2. **Body/UI Font: `Lexend`**
   - **Usage**: Paragraphs, descriptions, form inputs, navigation links.
   - **Characteristics**: A clean, modern sans-serif designed specifically to improve reading proficiency and reduce visual crowding.
   - **Styling**: Usually rendered with medium to bold weights (`font-semibold`, `font-bold`) to maintain presence against the dark background.

## UI Principles
1. **Tactile Feedback**: Every interactive element must react. Buttons have 3D depression effects, cards scale up on hover, and custom cursors change state to indicate clickability.
2. **High Contrast**: Critical elements (like the yellow Call-to-Action buttons) must stand out aggressively against the dark background.
3. **Visual Depth**: Achieved through layered drop shadows (both text and box shadows) and distinct background shades for overlapping containers.
4. **Atmosphere over Minimalism**: The use of background GIFs and stylized components creates an immersive atmosphere, prioritizing engagement over strict minimalist constraints.

## Component Consistency
- **3D Retro Buttons**: Constructed consistently using a wrapper div, a relative inner div for the button face, and an absolute positioned div shifted slightly to create the "shadow/edge" of the button.
- **Module Cards**: All follow the exact same structure: Image top, Title, Description, "Try It >" footer, unified by `bg-gray-800` and `rounded-lg`.
