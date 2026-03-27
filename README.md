# Adarsh Kumar Singh - Cinematic Video Portfolio

A high-performance, cinematic, single-page scrollytelling portfolio for video editors and motion designers. Built using pure HTML, CSS, and JavaScript for maximum portability, speed, and ease of deployment.

## Features
- **Scrollytelling Hero**: A 93-frame high-performance canvas image sequence tied directly to scroll progress.
- **Intersection Animations**: Smooth fade-in and slide-up animations for different sections as they enter the viewport.
- **Floating Skills Tags**: Custom particle-like drifting animations for skill keywords using `requestAnimationFrame`.
- **Responsive Design**: Adapts beautifully from desktop to mobile views.
- **Zero Dependencies**: Entirely vanilla zero-build-step architecture.

## How to Run the Dev Server
Since this is pure HTML/CSS/JS with no build steps, you don't need a Node dev server! You can use any simple local file server, such as:
- VS Code Live Server extension
- Python: `python -m http.server 8000`
- PHP: `php -S localhost:8000`
- npx: `npx serve .` (if npm is available)

Just serve the root directory and navigate to the localhost URL.

## How to Build
No build process is required! The `index.html` file is ready for production out of the box.

## How to Deploy to Vercel or Netlify

**Vercel:**
1. Push this code to a GitHub, GitLab, or Bitbucket repository.
2. Go to your Vercel dashboard and click **Add New Project**.
3. Import the repository.
4. Leave the "Framework Preset" as **Other** and Build/Output settings **blank**.
5. Click **Deploy**. Vercel will automatically serve the `index.html` file.

**Netlify:**
1. Log in to Netlify.
2. In the "Sites" tab, click **Add new site** > **Deploy manually**.
3. Drag and drop this folder (`portfolio website`) directly into the deployment box.
4. Netlify will instantly publish your site and provide a live URL!

## Replacing Media
- **Hero Sequence**: Place your exported image sequence in `sequence/`. Name them `frame_00_delay-0.066s.jpg` to `frame_92_delay-0.066s.jpg`.
- **Videos**: Replace the dummy paths (`/videos/long-form.mp4`, `/videos/short-1.mp4`, etc.) in `index.html` with your actual video files or CDN links.
