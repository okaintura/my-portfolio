# My Portfolio

A personal portfolio website showcasing my robotics and web development projects,
volunteer experience, and skills — built for college applications.

## Structure

```
index.html       Main page markup
css/styles.css   Styling
js/script.js     Mobile nav + small interactions
assets/          Put resume.pdf and any images here
```

No build tools or dependencies required — just plain HTML, CSS, and JavaScript.

## Viewing locally

Open `index.html` directly in your browser, or use VS Code's "Live Server" extension
for auto-reload while editing.

## TODOs before publishing

- [ ] Replace the two placeholder "Web App" project cards in the Projects section with
      your real web apps (name, description, tech stack, live demo/source links).
- [ ] Replace `your.email@example.com` in the Contact section with your real email.
- [ ] Add your real LinkedIn URL in the Contact section.
- [ ] Add a `assets/resume.pdf` file and confirm the Contact section's Resume link works.
- [ ] Double-check the GitHub link (`https://github.com/okaintura`) is correct.

## Deploying with GitHub Pages

1. Create a new GitHub repository (e.g. `my-portfolio`) and push this project to it:
   ```
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/my-portfolio.git
   git push -u origin main
   ```
2. On GitHub, go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to "Deploy from a branch", pick the
   `main` branch and `/ (root)` folder, then save.
4. Your site will be published at `https://<your-username>.github.io/my-portfolio/`
   after a minute or two.
