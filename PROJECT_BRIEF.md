# Portfolio Concept

## Working Name

Portfolio Concept

Suggested GitHub repository name:

```txt
portfolio-concept
```

## Goal

Build a clean, fast, stylish, minimal multi-page portfolio for graphic design and photography work. The site should feel editorial, tactile, image-led, and confident without becoming crowded or overly animated.

## Stack

```txt
Astro
Tailwind CSS
MDX
GitHub
Vercel
Codex
```

## Motion Direction

Start with lightweight motion and only add more where it improves the feeling of the site.

Potential animation tools to investigate:

```txt
Astro View Transitions
CSS transitions
Motion One
GSAP
```

GSAP is worth looking into for polished page transitions, image reveals, hover interactions, and scroll-based motion, but the overall motion should stay simple, snappy, and restrained.

## Site Structure

```txt
Home
Work
Lab / Hobby Projects
About Me
Contact
Project Detail Pages
```

## Content Areas

Primary work:

```txt
Graphic design
Brand identity
Editorial/layout work
Selected client or concept projects
```

Photography:

```txt
Selected photography
Wedding imagery
Portraits
Personal visual stories
```

Hobby or experimental work:

```txt
Lab
Side projects
Experiments
Personal projects
Visual sketches
```

## Design Direction

The references point toward:

```txt
large confident typography
minimal navigation
black and white contrast
dark editorial gallery sections
thin divider lines
strong project imagery
lots of negative space
subtle tactile texture
image grids and archive-like layouts
snappy but restrained interactions
```

The site should borrow structure, pacing, and typographic attitude from the references without copying their content.

## Typography

Use a font direction similar to Usual:

```txt
clean grotesk sans
neutral but not generic
strong at large display sizes
good for small navigation and metadata
modern, editorial, designerly
```

Potential usage:

```txt
Hero: bold or black weight
Nav: medium
Body: regular
Metadata/captions: regular or medium
```

## Page Concepts

### Home

Big typographic hero, simple navigation, one strong visual element or image treatment, short positioning text, and selected work preview.

### Work

Clean project index with polished professional projects. Could use a grid, list/grid hybrid, hover previews, category filtering, or a dark gallery-style layout.

### Lab / Hobby

A more open area for personal projects, experiments, photography, wedding stories, sketches, or pieces that do not need to behave like formal case studies.

### Project Pages

Large title, project metadata, editorial image layout, short text, captions where useful, and next/previous project navigation.

### About Me

Short personal bio, disciplines/services, background, selected clients or experience, and possibly a portrait or detail image.

### Contact

Start as a clear nav button/link. A dedicated contact page can be added later if needed.

## Build Philosophy

Keep the first version focused and sharp. Use real or representative content early so the layout can be tuned around actual imagery. Avoid overbuilding CMS infrastructure until a CMS editing interface is truly needed.

Default content approach:

```txt
MDX files in the repo
optimized web images
project metadata through Astro content collections
```

CMS can be considered later if editing through a visual admin panel becomes important.

## Future Hosting Flow

```txt
1. Build locally
2. Push to GitHub
3. Create/import project on Vercel
4. Use Vercel preview URL while iterating
5. Connect custom domain only when ready to launch
```
