# Ziyang Huang — Academic Portfolio

A static, multi-page academic website built with HTML and CSS for GitHub Pages. No JavaScript, dependencies, or build step is required for the website.

## Pages

- `index.html`: profile image, identity, and introduction.
- `academics.html`: education, selected coursework, guided study with a PhD student and reading on PandaX detectors.
- `interests.html`: personal hobbies.
- `research.html`: developing research interests, confirmed summer 2027 research at Shanghai Jiao Tong University and projects.
- `projects.html`: redirect to the Projects section of Research for existing links.
- `cv.html`: view or download the one-page academic CV.
- `contact.html`: university email and existing GitHub profile.
- `style.css`: shared layout, typography, navigation, and responsive styles.

Open `index.html` directly in your browser. Internal page and asset links are relative and work locally and on GitHub Pages. Each of the six main pages contains the same navigation, with `aria-current="page"` indicating the active link.

## Projects

The [Double Pendulum Numerical Simulation](https://github.com/zhenda5106/double-pendulum-simulation) uses substantial AI-assisted coding with Codex. A separate exercise compares energy drift for RK4 and DOP853.

[Research Paper Production Assistant](https://github.com/zhenda5106/research-paper-production-assistant) organizes existing AI skills for reading, analysis, writing and presentations. Some components are restricted to noncommercial use.

## GitHub Pages

Keep the six main HTML pages, the legacy redirect, `style.css`, `.nojekyll`, and assets in the published directory. The `.nojekyll` file tells GitHub Pages to serve files directly instead of transforming them with Jekyll. No simulation project directory or website build workflow is necessary.
