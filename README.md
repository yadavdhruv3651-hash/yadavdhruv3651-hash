I want you to design and build an extraordinary, highly interactive GitHub profile README for me.

**My identity**
- Name: Dhruv
- GitHub username: `yadavdhruv3651-hash`
- Headline: Aspiring Software Engineer
- Primary language: C++
- Main interests: Data Structures & Algorithms, competitive programming, software development and building useful products.
- Currently building: NotesHub, a study-notes sharing platform using Next.js, TypeScript and Supabase.
- Theme preference: Cyan + Black.

## 1. Creative direction

I DO NOT want a typical AI-generated developer portfolio.

Avoid:
- Generic hero sections.
- Excessive badges and technology icons.
- Generic motivational quotes.
- Repetitive cards and grids.
- Huge GitHub statistics panels.
- Typical neon hacker templates.
- Unnecessary animations just for decoration.

I want something original, personal, experimental and thoughtfully designed.

Think of a combination of:
- A developer's personal operating system.
- An interactive digital workspace.
- A minimal command-line environment.
- An editorial-style personal journal.

The result should feel handcrafted by a creative developer, not generated from a template.

## 2. Main concept: DH RUV OS

Build a personal digital environment where visitors feel like they are exploring my workspace.

Possible elements:

**A. Boot sequence**
- An elegant animated startup sequence.
- A subtle loading animation.
- A personal welcome message.
- Smooth transition into the main interface.

**B. Interactive terminal**
- A terminal with commands such as:
  - `help`
  - `about`
  - `skills`
  - `projects`
  - `learning`
  - `github`
- Commands should reveal actual information.
- Include keyboard interaction where supported.

**C. Personal workspace**
- A unique introduction.
- My current interests and learning goals.
- A small now-playing/current-focus style section, without fake activity.
- A changelog showing how my skills and projects evolve.

**D. Interactive project explorer**
- Projects presented like folders in a file explorer.
- Expandable project descriptions.
- Technology stack and GitHub links.
- Special attention to NotesHub.
- Do not invent repository URLs or project achievements.

**E. Learning dashboard**
- C++ and DSA progress.
- LeetCode/problem-solving activity.
- Current learning topics.
- An editable weekly development log.

**F. GitHub activity**
- Live GitHub statistics.
- Contribution graph.
- Animated contribution snake.
- Profile visitor counter.
- Keep the statistics visually subtle and integrated into the interface.

## 3. Design system

- Background: near-black.
- Primary accent: cyan/turquoise.
- Typography: refined monospace combined with clean modern typography.
- Thin borders and carefully controlled spacing.
- Subtle hover effects.
- Smooth transitions.
- Beautiful micro-interactions.
- No excessive glow.
- Strong visual hierarchy.
- Excellent desktop and mobile experience.

Make the interface visually memorable without sacrificing readability.

## 4. Important technical distinction

First determine which features can genuinely work inside a GitHub Profile README.

GitHub README files do not support arbitrary JavaScript, custom event handlers, draggable windows or application state.

Therefore, I want TWO deliverables:

**Deliverable 1 — GitHub Profile README**
- Fully compatible Markdown.
- HTML only where GitHub supports it.
- Expandable sections using `<details>` and `<summary>`.
- Animated SVGs and externally hosted statistics where appropriate.
- GitHub Actions workflow for contribution snake.
- All links must work.
- No fake interactions.

**Deliverable 2 — Full interactive portfolio website**
- A genuinely interactive DH RUV OS experience.
- Clickable windows and folders.
- Working terminal commands.
- Keyboard shortcuts.
- Responsive layout.
- Smooth animations.
- Interactive project explorer.
- A link to this website from my GitHub README.

Suggested stack:
- Next.js
- TypeScript
- Tailwind CSS
- Framer Motion or Motion
- Lucide icons

Use the simplest reliable architecture.

## 5. Quality requirements

- Do not produce a generic template.
- Do not invent personal information.
- Do not invent GitHub statistics.
- Do not use fake project links.
- Do not create non-functional buttons.
- Keep the code maintainable.
- Optimize loading performance.
- Respect accessibility and reduced-motion preferences.
- Make mobile navigation genuinely usable.

## 6. How I want you to work

I am a beginner at some parts of web development, so guide me step by step.

Start by presenting:
1. Your original creative concept.
2. A visual description of the proposed interface.
3. The project architecture.
4. The complete GitHub README.
5. The GitHub Actions configuration.
6. The website folder structure.
7. Complete source code with exact file paths.
8. Installation and deployment instructions.

Do not skip code or provide incomplete placeholders where working implementations are possible.

If you need information about my actual projects, ask me rather than inventing it.

**Final objective:** When someone visits my GitHub profile, they should encounter something distinctive and memorable. It should feel like entering a developer's personal digital world, not looking at another collection of GitHub badges.
