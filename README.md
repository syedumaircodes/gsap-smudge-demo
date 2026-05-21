# Farmaish – Interactive Mask Reveal Hero

A bold, culture-forward landing page hero component built with HTML, CSS, and JavaScript, powered by GSAP (GreenSock Animation Platform). This component features an interactive "smudge to reveal" mask effect, where the user's mouse cursor acts as a brush, organically erasing or smudging away the foreground layer to uncover the brand's core tagline underneath.

![UI Showcase](README.png)

## Creative Direction & Motion

- Bold Minimalist Branding: A striking dual-tone orange and off-white layout utilizing heavy geometric sans-serif typography for maximum visual presence.
- Tactile Smudge Reveal: Instead of a generic fade or slide transition, the headline text is progressively revealed via mouse movement. Moving the cursor over the canvas acts as a dynamic clipping path, creating an engaging, physical scratch-card or smudge experience.
- Orchestrated Layout: GSAP handles the underlying layout alignment, entry text staggers, and smooth interaction smoothing to ensure the cursor masking behaves fluidly across devices.

## Tech Stack

- Animation Engine: GSAP (GreenSock Animation Platform) + Custom canvas or CSS clip-path blending
- Structure & Style: Semantic HTML5 and modern CSS3 (utilizing layout flex/grid constraints and explicit color contrasts)
- Language: Vanilla JavaScript (ES6 Modules)

## Getting Started

1. Project Setup

Because this uses dynamic mouse tracking coordinates and potentially local asset textures/fonts, it is best experienced running over a local development server. If you are using the VS Code Live Server extension (running on 127.0.0.1:5500 as seen in your local environment), simply open this directory and hit Go Live.
