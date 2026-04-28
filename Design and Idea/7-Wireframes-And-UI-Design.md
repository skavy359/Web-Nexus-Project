# 7. Wireframes & UI Design

## UX Structure and Layout Concepts

The UI design is rooted in a dark, cyberpunk/retro-gaming aesthetic meant to evoke feelings of "hacking" and deep technical exploration, while remaining highly usable.

### 1. Global Navigation (Header)
- **Position**: Fixed at the top (`fixed z-[999] top-0`).
- **Layout**: Flex container spread across the screen (`justify-between`).
- **Elements**:
  - Left: Logo and Brand Name (`Web-Nexus`).
  - Center: Navigation links (Vulnerabilities, Home, Contact Us).
  - Right: Dynamic Login/Logout retro-styled button.

### 2. Homepage Hero Section
- **Concept**: A full-screen immersive introduction.
- **Background**: A subtle, looping GIF (`lake_side.gif`) with low opacity to provide atmosphere without distracting from text.
- **Typography**: Large, bold, centered headings using the `Press Start 2P` font with drop shadows for a 3D effect.
- **Calls to Action (CTAs)**: Two primary buttons ("Get Started", "Learn More") centered below the main text.

### 3. Vulnerability Dashboard (Grid)
- **Concept**: A visual catalog of the OWASP Top 10.
- **Layout**: A responsive CSS Grid (`grid-cols-1 md:grid-cols-3 gap-8`).
- **Card Design (Tile)**:
  - Container: Dark gray (`bg-gray-800`), rounded corners, subtle shadow.
  - Image: A thematic GIF representing the specific vulnerability, covering the top portion.
  - Content: Title, brief description in a readable sans-serif font.
  - Footer: A "Try It >" link indicating interactivity.
  - Interaction: The entire card scales up slightly on hover (`hover:scale-105`) and uses a custom pointer cursor.

### 4. Interactive Module Interface (Vulnerable vs. Secure)
- **Concept**: Side-by-side or tabbed comparison.
- **Layout**: Often split vertically or horizontally depending on screen size.
- **Left Panel (Theory/Input)**: Explains the vulnerability and provides an input form (e.g., a URL field for SSRF).
- **Right Panel (Code/Output)**: Displays the resulting output of the exploit, alongside a syntax-highlighted block of the underlying PHP code.
- **Toggle**: Users can toggle between the "Vulnerable" implementation and the "Secure" implementation to see how the code and behavior change.

## Screen Relationships and Navigation Flow
1. **Entry**: All users start at `index.php` (Hero Section).
2. **Scroll**: Scrolling down reveals the Vulnerability Grid.
3. **Branching**: Clicking a grid item routes the user to a specific module subdirectory (e.g., `Vulnerabilities/SSRF/index.php`).
4. **Deep Dive**: Inside the module, users interact with the payload forms (`ssrf_vulnerable.php`).
5. **Return**: The global header allows immediate return to the homepage or navigation to other sections.

## Component Positioning Concepts
- **Centering**: Heavy use of Flexbox (`flex items-center justify-center`) to center content in full-height sections (`h-screen`).
- **Z-Index**: The header is kept above all content (`z-[999]`) to ensure navigation is always accessible.
- **Absolute Elements**: Used for decorative background elements or creating the 3D button effects (layering an absolute div behind a relative div).
