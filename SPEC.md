# Todo List Web App Specification

## Project Overview
- **Type**: Single HTML file web app
- **Core Functionality**: A clean, modern todo list with full CRUD operations, filtering, and persistence
- **Target Users**: Anyone needing a simple task management tool

## Visual Specification

### Layout
- Centered container (max-width: 600px)
- Responsive: full-width on mobile with padding
- Header with app title
- Input section with text field + add button
- Filter tabs (All / Active / Completed)
- Todo list with individual items
- Counter showing remaining items

### Color Palette (Dracula-inspired)
- Background: `#282a36`
- Card/Container: `#44475a`
- Text Primary: `#f8f8f2`
- Text Secondary: `#6272a4`
- Accent (purple): `#bd93f9`
- Success (green): `#50fa7b`
- Danger (red): `#ff5555`
- Highlight: `#ff79c6`

### Typography
- Font: "JetBrains Mono" (monospace) from Google Fonts
- Fallback: monospace

### Components
- **Input**: Rounded input field with purple focus ring
- **Add Button**: Purple background, hover brightness
- **Todo Item**: Rounded card with checkbox, text, delete button
- **Checkboxes**: Custom styled circular checkbox
- **Delete Button**: Red on hover, appears on hover state
- **Filter Tabs**: Underline active state, purple highlight
- **Completed todos**: strikethrough text, dimmed opacity

## Functionality Specification

### Core Features
1. **Add Todo**: Text input, Enter key or click button to add
2. **Mark Complete**: Click checkbox to toggle, visual strikethrough
3. **Delete Todo**: Click X button to remove
4. **Filter**: All / Active / Completed tabs
5. **Persistence**: Save to localStorage on every change
6. **Item Counter**: Shows "X items left"

### Data Model
```javascript
{
  id: number (timestamp),
  text: string,
  completed: boolean
}
```

### localStorage Key
- `todos` - JSON array of todo objects

## Acceptance Criteria
- [ ] Can add new todos via input + Enter/button
- [ ] Can mark todos as complete/incomplete
- [ ] Can delete individual todos
- [ ] Filter tabs correctly show All/Active/Completed
- [ ] Todos persist after page refresh
- [ ] Clean, modern Dracula-themed design
- [ ] Responsive on mobile devices
- [ ] Smooth hover/transition effects
