# Asseddiq International Schools — AI in Education

This project is Asseddiq International Schools’ entry for the **OASIS Research Institute Trophy — AI in Education Competition**.

## Project details

- **School:** Asseddiq International Schools
- **Division:** American Diploma Division
- **Department:** Computer Department
- **Affiliation:** UNESCO Associated Schools, Sharqia Governorate
- **Prepared by:** Miss Shahd Soliman
- **Academic year:** 2026–2027
- **Research title:** *Think First, AI Second*
- **Proposal subtitle:** Developing an educational approach with AI: a guided study coach and an interactive lesson for high school ICT
- **Interactive lesson:** Face Detection and Recognition, Grade 11 ICT

## Research proposal

### Abstract

Students can now get a finished answer from artificial intelligence (AI) in seconds, which may raise homework scores while weakening real understanding. This study takes an established educational approach, in which learners try first, receive gradual support and then explain in their own words, and develops it using AI. The model, “Think First, AI Second”, combines an AI study coach that gives hints instead of answers with an AI-assisted interactive lesson on Face Detection and Recognition. We propose a four-week quasi-experimental pilot with two Grade 11 ICT classes, comparing guided AI use with usual study through a pre-test, a post-test without AI, a short oral explanation and a survey. The study aims to find out whether AI can enrich learning and strengthen students’ own abilities without replacing their thinking or the teacher’s role.

**Keywords:** artificial intelligence in education, scaffolding, productive failure, self-explanation, ICT, high school.

### Research problem

Generative AI is already part of how many students study. The question for schools is no longer only whether students will use it, but how. Students may treat chatbots as answer machines and skip the thinking. A randomized trial with nearly 1,000 high school mathematics students in Turkey found that students using standard GPT-4 chat scored 17% lower than students without AI once access was removed. A version with learning safeguards largely reduced this harm, but did not show a clear gain (Bastani et al., 2025). A practical classroom model is needed to offer support when students get stuck while keeping the thinking with the student.

### Research question

**How can schools use AI to enrich learning and strengthen students’ abilities without replacing their own thinking or the teacher’s role?**

- Does guided AI coaching affect students’ achievement on a test taken without AI?
- Does it improve students’ ability to explain their reasoning?
- How do students and the teacher experience the model?

### Proposed pilot

The proposal describes a four-week quasi-experimental pilot with two Grade 11 ICT classes. It compares guided AI use with usual study and proposes collecting evidence through:

1. A pre-test.
2. A post-test taken without AI.
3. A short oral explanation.
4. A survey.

The educational model pairs an AI study coach that gives hints rather than finished answers with an AI-assisted interactive lesson about Face Detection and Recognition. Its goal is to support learning while preserving students’ own reasoning and the teacher’s role.

## Website

The repository includes a self-contained interactive Grade 11 ICT lesson in [`index.html`](./index.html). It covers face detection and recognition, centers lesson and quiz cards, and includes a review activity. Learners can control spoken narration, optional background music, and sound effects independently. The school and competition introduction also uses motion effects.

The browser title, description, theme color, Open Graph and Twitter metadata are configured for the competition entry. The repository includes a trophy SVG favicon. Raster image files, including the school and UNESCO logos in `local-images/`, are kept locally and excluded from Git. The deployed page keeps its text branding and hides a logo if its local image file is unavailable.

### Run locally

Open `index.html` in a modern browser. No build step, package installation, or server is required. Local logo images are loaded from `local-images/`. Google Fonts are loaded over the internet; system font fallbacks are provided.

### Publish with GitHub Pages

1. Upload the project files to the root of a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then save.
5. Wait for the Pages deployment to finish and open the URL shown in the Pages settings.

The site is static, so no build workflow or secrets are needed.

After GitHub Pages assigns the final public URL, add that absolute URL as the canonical URL and set an absolute `og:image` URL if a social preview image is required. These URLs are intentionally not guessed before the repository address exists.

## Source-material note

The supplied proposal text covered pages 1–2 of a 7-page document. This README records the information provided; pages 3–7 and the full reference entry for Bastani et al. (2025) were not included in the supplied material.
