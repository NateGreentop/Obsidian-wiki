# Wiki Project Guide

**Project Name**: Obsidian-Based Collaborative Wiki
**Started**: 2026-01-16
**Status**: Phase 1 - Foundation

---

## Project Vision

A wiki system that:
- Uses existing Obsidian.md vault as source content
- Allows multiple editors (Google/GitHub authentication)
- Read-only for most users
- Comment functionality with inline markers and side panel
- Free hosting and services
- Eventually supports real-time collaboration

---

## Current Phase: Phase 1 - Foundation

**Goals**:
1. Learn Git & GitHub fundamentals
2. Convert Obsidian vault to read-only wiki
3. Deploy to GitHub Pages
4. Understand the development workflow

**Learning Focus**:
- Version control concepts
- Git commands (clone, add, commit, push)
- GitHub repository management
- Static site hosting with GitHub Pages

---

## Development Phases

### ✅ Phase 1: Foundation (CURRENT)
- [ ] Learn Git/GitHub basics
- [ ] Set up local development environment
- [ ] Create GitHub repository
- [ ] Convert Obsidian vault to simple HTML/markdown viewer
- [ ] Deploy read-only wiki to GitHub Pages
- [ ] Test and verify deployment

**Skills to Learn**: Git, GitHub, basic HTML/CSS/JS, markdown rendering

### 📋 Phase 2: Add Editing
- [ ] Implement GitHub-based authentication
- [ ] Enable wiki editing through GitHub API
- [ ] Add edit/save functionality for authorized users
- [ ] Implement turn-based editing

**Skills to Learn**: GitHub OAuth, REST APIs, JavaScript async/await, form handling

### 📋 Phase 3: Add Comments
- [ ] Design comment system architecture
- [ ] Implement comment storage (GitHub Issues or free database)
- [ ] Create inline annotation markers
- [ ] Build side panel/overlay UI for comments

**Skills to Learn**: API integration, UI state management, event handling

### 📋 Phase 4: Polish & Advanced Features
- [ ] Improve UI/UX
- [ ] Add search functionality
- [ ] Support Obsidian wikilinks
- [ ] Optimize performance
- [ ] (Optional) Upgrade to real-time collaboration

**Skills to Learn**: Advanced JavaScript, WebSockets, performance optimization

---

## Technology Stack

### Current (Phase 1)
- **Frontend**: HTML, CSS, JavaScript
- **Hosting**: GitHub Pages
- **Content**: Markdown files from Obsidian vault
- **Version Control**: Git & GitHub

### Future Phases
- **Authentication**: GitHub OAuth (Phase 2)
- **Backend Services**: GitHub API, possibly Firebase/Supabase (Phase 2-3)
- **Markdown Rendering**: marked.js or similar library (Phase 1)
- **Comments**: TBD - GitHub Issues or free database service (Phase 3)

---

## Best Practices We're Following

### Version Control
- Commit often with clear messages
- Use branches for new features
- Keep main branch stable and deployable

### Code Organization
- Separate HTML structure, CSS styling, and JS behavior
- Use meaningful file and variable names
- Comment complex logic

### Development Workflow
- Test locally before deploying
- Keep backup of original Obsidian vault
- Document as we build

---

## Key Concepts to Learn

### Git & GitHub (Phase 1)
- **Repository**: Project folder tracked by Git
- **Commit**: Snapshot of your project at a point in time
- **Push**: Upload local changes to GitHub
- **Pull**: Download changes from GitHub
- **Clone**: Copy a repository to your local machine
- **Branch**: Separate line of development

### Static Sites (Phase 1)
- **Static**: Pre-built HTML/CSS/JS files (no server processing)
- **Dynamic**: Server generates pages on request
- GitHub Pages serves static files only

### APIs (Phase 2+)
- **REST API**: Way for applications to communicate over HTTP
- **Authentication**: Verifying who a user is
- **Authorization**: Determining what a user can do

---

## Resources & Links

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Markdown Guide](https://www.markdownguide.org/)

---

## Questions & Decisions Log

**2026-01-16**: Initial planning
- Q: Hosting platform? A: GitHub Pages
- Q: Authentication method? A: GitHub (easier) vs Google (preferred, more complex)
- Q: Collaboration type? A: Start turn-based, upgrade to real-time later
- Q: Comment placement? A: Side panel/overlay with inline markers

---

## Next Steps

1. Install Git on local machine
2. Create GitHub account (if needed)
3. Set up first repository
4. Learn basic Git commands
5. Clone Obsidian vault for testing

---

## Notes & Learnings

*This section will grow as we learn new concepts and encounter challenges*

- GitHub Pages limitation: Static only, no server-side code
- Need external service for authentication and database features
- Obsidian uses markdown - compatible with web rendering

