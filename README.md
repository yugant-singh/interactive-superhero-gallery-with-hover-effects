# Superhero Gallery - Interactive Hover Effect
# 📋 Project Overview
This project is an interactive superhero gallery webpage featuring four Marvel superheroes (Ironman, Spiderman, Captain America, and Hulk) with a custom cursor effect that displays character images on hover.

#  Features
* Interactive Hover Effects: Each superhero section reveals a character image when hovered
* Custom Cursor Tracking: Character images follow mouse movement within each section
* Responsive Design: Adapts to different screen sizes with mobile-friendly adjustments
* Visual Appeal:
* Dark theme with contrasting text
* Smooth transitions and animations

# Blend mode effects for text

* Circular character images with shadows
* Technical Implementation
## HTML Structure
Semantic HTML5 with proper document structure
Four .elem div containers, each containing:
Character name as <h1>
Character image as <img>

CSS Styling
Layout: Full-viewport dark background with divided sections
Typography: White text with blend mode difference effect
Images: Circular, positioned absolutely with smooth opacity transitions
Responsive: Media queries for mobile devices (max-width: 768px)

# JavaScript Functionality
* Event Listeners: mouseenter, mouseleave, and mousemove
* Dynamic Positioning: Images track mouse coordinates
* Smooth Transitions: Opacity changes for reveal/hide effects

## 📁 File Structure
text
project/
├── index.html      # Main HTML structure
├── style.css       # Styling and responsive design
└── script.js       # Interactive functionality
🎯 How It Works
Hover Detection: When mouse enters a superhero section

Image Reveal: Character image fades in (opacity: 0 → 1)

Mouse Tracking: Image position updates to follow cursor

Hide Effect: Image fades out when mouse leaves the section

💡 Key Code Features
mix-blend-mode: difference for text visibility

pointer-events: none on images to prevent interaction

Transform-based positioning for smooth movement

CSS transitions for all animated properties

📱 Responsive Design
Font sizes scale from 5vw to 8vw on mobile

Image dimensions adjust for better mobile viewing

Maintains functionality across all device sizes

Commit Message:

text
feat: implement interactive superhero gallery with hover effects

- Add four Marvel superhero sections with hover-triggered images
- Implement mouse tracking for dynamic image positioning
- Create smooth opacity transitions and visual effects
- Add responsive design for mobile compatibility
- Include blend mode effects and shadow styling

