# 3D Space Shooter Game

## Overview
A 3D space shooter game where the player controls a spaceship to shoot and destroy incoming meteors while avoiding collisions. The game is optimized for both desktop and mobile devices with ultra-smooth, non-choppy gameplay performance.

## Game Type
3D game

## Core Functionality

### Welcome Screen
- Welcome screen appears on app launch before entering the game
- Features a "Space Shooter" title rendered as true 3D text with realistic depth, bevel effects, and shadowing typical of 3D fonts, styled in silver tones matching the spaceship's color palette for visual consistency
- The "Space Shooter" 3D title text is sized at 50% of its original size while maintaining its visually appealing 3D silver-toned style with proper depth and dimensionality
- The 3D text effect is visually distinct with proper depth and dimensionality, not flat gradients or simple shadows
- All other text elements and descriptions on the Welcome screen are styled with 3D effects and silver tones for a cohesive, premium look
- Features a "Start Game" button to begin gameplay
- Displays a "Games Played" counter that shows the total number of games started
- Shows "App Version: 0.1.49" text just under the "Games Played" counter
- Includes a "Rules" button that opens a modal or overlay displaying the game rules
- Welcome screen uses space-themed styling consistent with the game's visual design
- All elements are mobile-friendly with appropriate touch targets

### Game Rules Modal
- Modal or overlay that displays when "Rules" button is clicked on welcome screen
- Contains clear, concise game rules and instructions including the shooting penalty system
- Explains that each shot fired decreases the player's score by 1 point to encourage strategic shooting
- Motivates players to shoot only when necessary for optimal scoring
- Explains that meteors come in different sizes (small, medium, large) with varying point values based on size and speed
- States that meteors can appear at different speeds, with faster meteors worth more points
- Includes a close button to return to welcome screen
- Mobile-responsive design with readable text and easy navigation

### Games Played Counter
- Persistent counter that tracks the total number of games started
- Counter increments each time a new game begins from the welcome screen
- Data is stored in the backend to persist across browser sessions
- Displayed prominently on the welcome screen

### Spaceship Control
- Player controls a spaceship that can move in 3D space
- Desktop: Movement controlled via keyboard or mouse input
- Mobile: Touch controls for spaceship movement with on-screen joystick or drag gestures
- Spaceship can rotate and translate within the game boundaries
- Spaceship uses silver tones for its color scheme, ensuring a clean, unified, and professional 3D appearance with no red tones
- Spaceship appears as a proper 3D model with clear depth, realistic lighting, and professional appearance
- Spaceship model is properly scaled and oriented for optimal gameplay visibility and performance
- Spaceship maintains compatibility with existing control systems and shooting mechanics
- Spaceship is visually distinct and maintains high visual fidelity from all camera angles
- Spaceship features a dynamic ion drive effect at the back with animated, glowing, and visually energetic fire that appears as a realistic propulsion system

### Meteor System
- Meteors spawn continuously at increased spawn rate with higher probability of very fast meteors
- Meteors move toward the player's spaceship from various directions
- Meteors have random sizes (small, medium, large) and spawn positions
- All meteor sizes (small, medium, large) can randomly be assigned slow, medium, or fast speeds with a higher proportion of fast meteors for increased challenge
- Meteors use the most realistic available assets including realistic-meteor-large, realistic-meteor-medium, realistic-meteor-small, metallic-meteor, volcanic-meteor, and comet-meteor for enhanced visual realism
- Meteors feature enhanced appearance with realistic textures and materials for greater visual fidelity
- All meteor speeds are reduced by 25% compared to previous values for more manageable gameplay
- Meteors are destroyed when hit by projectiles or when they collide with the spaceship
- Destroyed meteors are removed from the game scene and trigger explosion effects

### Shooting Mechanics
- Player can shoot projectiles from the spaceship
- Desktop: Shooting triggered by mouse click or spacebar press with automatic rapid fire (twice the current rate) when either is held down
- Mobile: Dedicated "FIRE" button positioned below the game screen that triggers shooting with automatic rapid fire (twice the current rate) when held
- Mobile shooting button appears as a professional, fancy, glossy square button with dark red base color, glossy highlights, subtle gradients, and a slight 3D effect
- Mobile shooting button features the word "FIRE" centered in the middle using a clean, modern font in a contrasting color
- Mobile shooting button has a premium, polished appearance with sophisticated visual styling
- Mobile shooting button is clearly distinct from any background or overlay elements
- Projectiles travel in straight lines from the spaceship's current position and orientation
- Projectiles destroy meteors on contact and are then removed from the scene
- Multiple projectiles can be active simultaneously
- Shooting controls are responsive and intuitive for both desktop and mobile users
- Each shot fired decreases the player's score by 1 point to encourage strategic shooting

### Collision Detection
- Detect collisions between projectiles and meteors with precise hit detection
- Fixed collision detection logic ensures every meteor is always destroyed when hit by a shot, even with slight contact
- No shots pass through undestroyed meteors - all projectile-meteor collisions result in meteor destruction
- Detect collisions between meteors and the spaceship
- Remove destroyed objects from the game scene immediately
- Ensure accurate and reliable hit detection for consistent gameplay responsiveness

### Explosion Effects
- Explosion effect is consistently triggered for every destroyed meteor without exception
- Visual explosion effects appear as circular, realistic explosions that radiate in all directions
- Explosion effects have no visible square or box background - only the circular explosion burst is visible
- Explosion effects feature realistic, radial burst patterns with glowing fragments and particle effects
- Explosion effects use transparent backgrounds to ensure seamless integration with the game scene
- Explosion effects are properly synchronized with meteor destruction and enhance the visual experience with impressive, realistic visuals

### Scoring System
- Progressive scoring system based on meteor characteristics:
  - Smaller, faster meteors award more points when destroyed
  - Larger, slower meteors award fewer points when destroyed
- Each shot fired decreases the player's score by 1 point to encourage strategic shooting and accuracy
- Display current score during gameplay
- Score resets when starting a new game
- Score display at game end

### Game States
- Welcome screen state on app launch
- Game running state with active gameplay
- Game over state when spaceship collides with meteor with final score display
- Ability to restart the game and return to welcome screen

### Mobile Optimization
- Touch-friendly controls with appropriate button sizes
- Responsive UI that adapts to different screen sizes
- Optimized performance for mobile devices with ultra-smooth, non-choppy gameplay
- Touch gestures for spaceship movement and shooting
- Dedicated professional, fancy, glossy square "FIRE" button below game screen for mobile devices

## Backend Requirements
- Store and retrieve games played counter
- Increment games played counter when new game starts
- Persist counter data across browser sessions

## Technical Requirements
- Use React Three Fiber for 3D graphics rendering with ultra-optimized performance settings
- Game state managed in the frontend
- Backend stores games played counter data
- HTML page title set to "Space Shooter"
- Ultra-smooth 3D animations and responsive controls with maximally optimized rendering performance
- Ultra-optimized game rendering and update logic for the smoothest possible gameplay including:
  - Minimized unnecessary re-renders through highly efficient component memoization
  - Maximum throttling efficiency for input handling and game loop updates
  - Finely tuned Three.js performance settings for optimal frame rates
  - Advanced object pooling and memory management
  - Optimized geometry and material handling for the silver-toned spaceship design
- Non-choppy, ultra-smooth gameplay on both desktop and mobile devices through maximally optimized game loop and rendering
- Mobile-responsive design with touch input support
- Advanced performance optimization including:
  - RequestAnimationFrame-based throttling for all game entity updates
  - Decoupled rendering from logic updates where possible
  - Geometry instancing for meteors and projectiles
  - Batch updates for all moving objects
  - Profiled and refactored update logic in Game.tsx, Spaceship.tsx, Meteors.tsx, and Projectiles.tsx to minimize unnecessary re-renders
  - Consistent high frame rate for all animations and state updates
  - Tuned Three.js renderer and scene settings for optimal performance
- Performance overlay visible only in development mode to monitor frame rate and detect bottlenecks

## User Interface
- Welcome screen with "Space Shooter" title rendered as true 3D text with realistic depth, bevel effects, and shadowing, styled in silver tones, sized at 50% of its original size while maintaining its visually appealing 3D style, start game button, rules button, games played counter, and app version display
- All other text elements and descriptions on the Welcome screen styled with 3D effects and silver tones for a cohesive, premium look
- App version "0.1.49" displayed just under the games played counter
- Rules modal with game instructions including shooting penalty explanation and strategic shooting motivation
- Display current score prominently during gameplay
- Show game over screen with final score
- Restart game functionality that returns to welcome screen
- Mobile: On-screen controls for movement and dedicated professional, fancy, glossy square "FIRE" button below game screen
- Desktop: Keyboard/mouse control instructions with mouse click or spacebar for shooting
- Simple, clean interface optimized for both desktop and mobile screens
- UI elements sized appropriately for touch interaction on mobile devices
- Space-themed visual consistency across all screens
- App content language: English
