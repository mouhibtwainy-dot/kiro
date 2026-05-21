```
# Project, Twainy PLast

## What this is
what is a project that help people find the plumbing solution by twainyplast help, they call Twainy Plast and remianing proccess they take it

## Stack
- React 18, TypeScript, Vite, Tailwind
- GSAP for timeline animations
- Framer Motion for UI animations
- Lenis for smooth scroll
- React Three Fiber for 3D

## Performance budget
- Lighthouse Performance >= 90
- LCP < 2.5s, CLS < 0.1
- No animation should run when prefers-reduced-motion is set
- No layout-shifting properties (use transform and opacity)

## Folders
- /src/components
- /src/animations
- /src/scenes (3D)
- /src/lib (utils)

## Conventions
- Named exports only
- Animation hooks live in /src/animations
- No inline keyframes, use Tailwind transitions or GSAP
- All copy in src/copy.ts

```

