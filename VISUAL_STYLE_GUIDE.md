# Visual Style Guide

## 🎨 Overall Design Philosophy

### Core Aesthetic
**Style**: Modern pixel art with a professional office simulation feel
**Inspiration**: Blend of Stardew Valley's warmth with Game Dev Tycoon's business focus
**Target Feel**: Productive, welcoming, and energetic development studio atmosphere
**Resolution**: Scalable pixel art designed for 2x, 3x, and 4x scaling on different displays

### Color Psychology
- **Warm Colors**: Foster collaboration and creativity (oranges, warm yellows)
- **Cool Colors**: Represent focus and productivity (blues, teals)
- **Neutral Base**: Professional foundation (grays, beiges)
- **Accent Colors**: Status indicators and personality expression (greens, purples, reds)

---

## 🏢 Office Environment Design

### Floor Plan Layout
```
┌─────────────────────────────────────────────────────────────┐
│  ☕ Break Room   │  📋 Meeting Room A  │  🚪 Conf Room B    │
├─────────────────┼────────────────────┼─────────────────────┤
│                 │                    │                     │
│     Open Work Area (Main Floor)      │   Manager Office    │
│                 │                    │   (Sarah)           │
│  🖥️ 🖥️ 🖥️ 🖥️   │   🖥️ 🖥️ 🖥️ 🖥️     │                     │
│                 │                    │                     │
│  🖥️ 🖥️ 🖥️ 🖥️   │   🖥️ 🖥️ 🖥️       │   Reception Area    │
│                 │                    │   & Customer Space  │
└─────────────────┴────────────────────┴─────────────────────┘
```

### Zone Specifications

#### Open Work Area (60% of floor space)
- **Layout**: 3x4 grid of workstations with walking paths
- **Desk Style**: Modern L-shaped desks with dual monitors
- **Spacing**: 2-tile walkways between desk clusters
- **Atmosphere**: Collaborative, energetic, primary activity zone

#### Break Room (10% of floor space)
- **Features**: Coffee machine, small tables, comfortable seating
- **Function**: Social interactions, mood recovery, informal meetings
- **Props**: Coffee cups, snacks, bulletin board with announcements

#### Meeting Rooms (15% of floor space)
- **Room A**: Large conference table for team meetings (6-8 people)
- **Room B**: Small huddle room for 2-3 person discussions
- **Equipment**: Whiteboards, presentation screen, conference phones

#### Manager Office (10% of floor space)
- **Occupant**: Sarah (Project Manager)
- **Features**: Desk, guest chairs, project planning boards
- **Privacy**: Glass walls for visibility with ability to close for confidential talks

#### Reception/Customer Area (5% of floor space)
- **Purpose**: Customer meetings, contract discussions
- **Furniture**: Professional seating, coffee table, company displays
- **Atmosphere**: Polished, client-facing professional environment

---

## 👥 Character Design Specifications

### Art Style Requirements
- **Resolution**: 16x16 base sprites, scalable to 32x32, 48x48
- **Color Depth**: 16-color palette per sprite for clarity and performance
- **Animation Frames**: 4 directions (up, down, left, right) with 3 frames each
- **Idle Animations**: 2-frame breathing/subtle movement every 3-4 seconds

### Character Differentiation

#### Visual Hierarchy Indicators
- **Managers**: Slightly taller sprites, professional attire (suit/blazer)
- **Seniors**: Confident posture, quality clothing, optional accessories (glasses, watch)
- **Mid-Level**: Casual business attire, relaxed but professional appearance
- **Juniors**: Younger features, more casual clothing, eager expression

#### Personality Expression
- **Hair Styles**: Varied cuts and colors to create individual identity
- **Clothing Colors**: Subtle personality reflection (Elena: blues, Alex: creative colors)
- **Accessories**: Glasses, jewelry, scarves, hoodies to show personal style
- **Posture**: Body language reflecting confidence levels and personality traits

### Character Animation States

#### Movement Animations
- **Walking**: 3-frame cycle for each direction (12 frames total)
- **Speed**: 16 pixels per second for normal walking
- **Pathfinding**: Smooth movement along tile grid with diagonal transitions

#### Activity Animations
- **Typing**: 2-frame hand movement while at desk
- **Thinking**: Hand to chin gesture, subtle head tilt
- **Celebrating**: Arms raised, jumping motion (2-3 frames)
- **Frustrated**: Head in hands, slumped shoulders
- **Talking**: Animated speech bubbles with gesture variations

#### Status Indicators
- **Mood Visualization**: Subtle color tinting (warm = happy, cool = sad)
- **Activity Icons**: Small floating symbols (gear for coding, lightbulb for ideas)
- **Relationship Hearts**: Small hearts between friends, tension lines for conflicts

---

## 🖥️ Workspace Design

### Desk Configurations
#### Standard Developer Desk
```
┌─────────────────┐
│  🖥️      🖥️     │  ← Dual monitors
│      ⌨️        │  ← Keyboard
│   📄  📄  ☕   │  ← Papers, coffee
└─────────────────┘
```

#### Senior Developer Desk
```
┌─────────────────┐
│  🖥️   📊   🖥️   │  ← Monitors + tablet
│      ⌨️        │  ← Mechanical keyboard
│  📚  📄   ☕   │  ← Books, documents
└─────────────────┘
```

#### Manager Desk
```
┌─────────────────┐
│  💻      📋     │  ← Laptop + clipboard
│    📞   📄     │  ← Phone, papers
│  📅   ☕   📝  │  ← Calendar, notes
└─────────────────┘
```

### Environmental Details
- **Cable Management**: Visible but organized cables under desks
- **Personal Items**: Small plants, family photos, collectibles
- **Reference Materials**: Technical books, printouts, sticky notes
- **Lighting**: Overhead office lighting with individual desk lamps

---

## 💬 UI Communication Elements

### Speech Bubbles
#### Design Specifications
- **Shape**: Rounded rectangles with tail pointing to speaker
- **Colors**: White background with colored border matching speaker's theme
- **Typography**: 8pt pixel font, maximum 40 characters per line
- **Duration**: 3-5 seconds based on text length

#### Bubble Types
- **Casual Chat**: Light blue border, relaxed font
- **Technical Discussion**: Dark blue border, slightly smaller font
- **Question**: Yellow border with question mark icon
- **Frustration**: Red border with appropriate emoji
- **Celebration**: Green border with celebration effects

### Status Indicators
#### Agent Status Badges
- **Coding**: Gear icon with typing animation
- **Review**: Magnifying glass with document
- **Meeting**: Multiple person icon
- **Break**: Coffee cup icon
- **Stuck**: Question mark with confused expression

#### Relationship Indicators
- **Friendship**: Small heart symbols between agents
- **Mentorship**: Arrow pointing from mentor to mentee
- **Conflict**: Small lightning bolt or tension lines
- **Collaboration**: Handshake icon or connected circles

---

## 🎮 User Interface Layout

### Main Application Window
```
┌─────────────────────────────────────────────────────────────┐
│ File Edit View Tools Help                        [_][□][X] │
├─────────────────────────────────────────────────────────────┤
│ ⏸️ ⏩ ⏭️ │ Speed: 1x │ 💰$10,000 │ 📊Agents: 11 │ 🎯Active: 3 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                 Main Office View                           │
│                 (PySide6 Graphics Scene)                    │
│                                                             │
│                                                             │
│                                                             │
├─────────────────────────────┬───────────────────────────────┤
│     Agent Details Panel     │    Project Status Panel      │
│                             │                               │
│  👤 Elena Vasquez          │  📋 Contract #0001           │
│  💼 Senior Backend         │  ⏱️ 2 days remaining         │
│  😊 Mood: Happy (85)       │  ✅ 60% complete             │
│  🔧 Working on: Auth API   │  👥 3 agents assigned        │
└─────────────────────────────┴───────────────────────────────┘
```

### Panel System
#### Collapsible Information Panels
- **Agent Details**: Selected agent information, stats, current activity
- **Project Status**: Active contracts, progress, deadlines
- **Financial Dashboard**: Budget, earnings, expenses
- **Relationship Matrix**: Team dynamics visualization
- **Performance Metrics**: Code quality, productivity charts

#### Panel Styling
- **Background**: Semi-transparent dark panels (#1E1E1E with 85% opacity)
- **Text**: White/light gray for readability
- **Borders**: Subtle blue glow (#3498DB)
- **Icons**: Consistent icon set with 16x16 pixel icons

---

## 🎯 Interactive Elements

### Click Targets
#### Agent Interaction
- **Click**: Select agent and show details panel
- **Double-Click**: Follow agent camera with zoom
- **Right-Click**: Context menu (assign task, view relationships)
- **Hover**: Show quick tooltip with name and current activity

#### Office Elements
- **Desks**: Click to see who sits there and their current project
- **Meeting Rooms**: Show current occupants and meeting topic
- **Coffee Machine**: Display recent conversations that happened there
- **Whiteboards**: Show project diagrams and team notes

### Visual Feedback
#### Hover Effects
- **Agents**: Subtle glow outline in their theme color
- **Interactive Objects**: Slight brightening and tooltip appearance
- **UI Buttons**: Standard hover states with color transitions

#### Selection States
- **Selected Agent**: Bright outline with pulsing animation
- **Active Workspace**: Highlighted desk area with soft glow
- **Current Focus**: Camera smoothly follows interesting activities

---

## 🌈 Color Palette

### Primary Colors
```
#2C3E50  - Dark Blue Gray (Primary Background)
#3498DB  - Bright Blue (UI Accents, Links)
#E74C3C  - Red (Alerts, Urgent Tasks)
#2ECC71  - Green (Success, Completed Tasks)
#F39C12  - Orange (Warnings, In Progress)
#9B59B6  - Purple (Special Events, Achievements)
```

### Agent Theme Colors
```
Sarah (Manager):     #8E44AD (Purple)
Marcus (Customer):   #E67E22 (Orange)
Elena (Sr Backend):  #2980B9 (Blue)
Alex (Sr Frontend):  #E91E63 (Pink)
Jordan (DevOps):     #27AE60 (Green)
Riley (Full-Stack):  #F39C12 (Amber)
Sam (QA):           #16A085 (Teal)
Taylor (Database):  #8E44AD (Violet)
Casey (Jr Backend): #3498DB (Light Blue)
Jamie (Jr Frontend): #E74C3C (Coral)
Morgan (Intern):    #95A5A6 (Gray)
```

### Office Environment Colors
```
Floor:          #ECF0F1 (Light Gray)
Walls:          #BDC3C7 (Medium Gray)
Desks:          #34495E (Dark Gray)
Chairs:         #2C3E50 (Navy)
Plants:         #27AE60 (Green)
Coffee:         #8B4513 (Brown)
Monitors:       #2C3E50 (Dark)
```

---

## 📱 Responsive Design

### Window Size Adaptations
#### Minimum Size (1024x768)
- **Office View**: 800x500 pixels
- **Side Panels**: Collapsible to icon-only mode
- **UI Elements**: Compact toolbar, smaller agent sprites

#### Optimal Size (1920x1080)
- **Office View**: 1400x800 pixels
- **Side Panels**: Full width with detailed information
- **UI Elements**: All features visible, comfortable spacing

#### Large Displays (2560x1440+)
- **Office View**: Up to 2000x1200 pixels
- **Side Panels**: Extended information, multiple panels open
- **UI Elements**: Larger text, more detailed agent sprites

### Scaling Considerations
- **Pixel Art**: Clean scaling at 2x, 3x, 4x multipliers
- **Text**: Vector fonts that remain crisp at all sizes
- **UI Elements**: Maintain minimum touch target sizes (44px)
- **Performance**: Efficient rendering at all scale levels

---

## 🎵 Audio & Effects

### Sound Design (Optional Enhancement)
#### Ambient Office Sounds
- **Keyboard Typing**: Subtle mechanical keyboard sounds
- **Mouse Clicks**: Soft click sounds for interactions
- **Coffee Machine**: Brewing sounds during break times
- **Conversations**: Low murmur of background chatter

#### Event Sounds
- **Notifications**: Gentle chimes for new contracts
- **Success**: Satisfying "ding" for completed tasks
- **Errors**: Subtle warning sound for bugs or conflicts
- **Celebrations**: Cheerful sounds for achievements

#### Music (Very Optional)
- **Background**: Subtle lo-fi or ambient music
- **Volume**: Very low, not interfering with concentration
- **Toggle**: Easy to disable for users who prefer silence

---

## 🔧 Technical Implementation Notes

### Asset Organization
```
assets/
├── sprites/
│   ├── agents/
│   │   ├── elena_16x16.png
│   │   ├── alex_16x16.png
│   │   └── ...
│   ├── furniture/
│   │   ├── desk_modern.png
│   │   ├── chair_office.png
│   │   └── ...
│   └── ui/
│       ├── icons_16x16.png
│       ├── buttons.png
│       └── panels.png
├── animations/
│   ├── walking/
│   ├── working/
│   └── emotes/
└── ui_elements/
    ├── speech_bubbles.png
    ├── status_icons.png
    └── relationship_indicators.png
```

### Performance Optimization
- **Sprite Atlases**: Combine related sprites for efficient rendering
- **Animation Caching**: Pre-compute common animation sequences
- **LOD System**: Simpler sprites when zoomed out
- **Occlusion Culling**: Don't render off-screen elements

### Accessibility Considerations
- **Color Blind Support**: Patterns and icons in addition to colors
- **High Contrast Mode**: Alternative color schemes for visibility
- **Text Scaling**: UI text that scales with system preferences
- **Screen Reader**: Alt text for important visual elements

This visual style guide ensures CubicleCoders has a cohesive, professional, yet approachable aesthetic that enhances the simulation experience while maintaining excellent usability and performance.
