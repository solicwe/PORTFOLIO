# Sorawit Padungkul: portfolio

My portfolio website: the projects I have built, my internship, university activities, skills and how to reach me.

**Live site:** https://solicwe.github.io/PORTFOLIO/

I built this site on my own, from the design to the text and the screenshots.

## What is on it

| Section | What it shows |
|---|---|
| Summary | Who I am, what I like to work on and the kind of work I am looking for. |
| Work | Main projects: SepsisLens, Maintenance AI Chatbot, Warhammer Warband and SmartBrix. |
| Earlier projects | TedE grade calculator and BrainFit, from university courses. |
| Experience | Signal Guard, a finalist idea in AI for Future Workforce Competition 2026, and my summer internship at Toyota Motor Thailand. |
| Activities | Faculty and department events, and SWU Metaverse workshops and fairs. |
| Skills, Education, Contact | Tools I use, my degree, and email, GitHub and the resume. |

Each project has a "More info" page with what it is for, my part, links and screenshots. The competition, the internship and each activity have one too, with photos.

## How it is built

- Plain HTML and CSS, no framework and no JavaScript. Pages load fast and work without a build step.
- A tapped photo or screenshot opens over the page (the HTML popover attribute) and closes back to where you were.
- One stylesheet, `css/style.css`, for every page: white cards on a light background, one blue accent.
- Works on phones and computers. On a computer, cards lift when the pointer is over them; on a phone, they react when pressed. Pages fade into each other when you move between them.
- Animations turn off for visitors who set their device to reduce motion.
- Images are resized JPEGs, and those further down the page load only when you scroll to them.

```
index.html             the main page
Projects/              one page per project
Experience/            the competition and internship pages
Activities/            one page per activity
css/style.css          the styles for every page
pictures/              photos, project screenshots, profile picture, favicon
```

## View it locally

Open `index.html` in a browser. Every link between pages is relative, so the site also works from a folder.

The live site is published from `main` by GitHub Pages.
