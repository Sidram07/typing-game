# Typing Speed Game

A bold black & white typing game with timed rounds, a high score, shareable results, light/dark mode and an about-me section. Single file, no build step.

## Edit the text
Open `index.html` and change the `CONFIG` block at the top of the `<script>` section (name, headings, round lengths, ranks, share message, about text, word list). Colours are the CSS variables at the top of `<style>`.

## Add your photo
Put `photo.jpg` in this folder and set `photo:"photo.jpg"` in `CONFIG`.

## Run in VS Code
1. File > Open Folder and choose this folder.
2. Install the **Live Server** extension (Ritwick Dey).
3. Right-click `index.html` > **Open with Live Server**.
(Double-clicking `index.html` also works.)

## Push to GitHub
1. Create an empty repo on github.com (no README).
2. In the VS Code terminal, replacing YOUR-USERNAME:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git init
git add .
git commit -m "Typing speed game"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/typing-game.git
git push -u origin main
```

## Publish free with GitHub Pages
Repo > Settings > Pages > Deploy from a branch > `main` and `/ (root)` > Save.
Live at `https://YOUR-USERNAME.github.io/typing-game/` after a minute or two.

## Update later
```bash
git add .
git commit -m "update"
git push
```
