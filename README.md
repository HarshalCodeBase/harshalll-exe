# Harshal Shintre — Personal Website

A responsive, static personal website built with HTML, CSS and JavaScript. Designed for Cloudflare Pages, GitHub Pages, Netlify or Vercel.

## Cloudflare Pages deployment (recommended)
1. Push the contents of this folder to the root of a GitHub repository.
2. In Cloudflare Dashboard, open **Workers & Pages → Create application → Pages → Connect to Git**.
3. Select the GitHub repository.
4. Set:
   - Framework preset: **None**
   - Build command: **leave empty** (or `exit 0` if the dashboard requires a command)
   - Build output directory: `/` or `.` (use the dashboard's accepted root-directory value)
   - Root directory: `/`
5. Deploy.

**Important:** Choose **Pages**, not the Workers deployment flow. This is a static site and does not use `wrangler deploy`.

## Update before making public
- GitHub, LinkedIn and Instagram links have been populated with the profile URLs provided.
- Public email has been set to `harshalpradeepshintre@gmail.com`.
- School shown: St Xavier's High School, Airoli.
- Add a real photo, project screenshots, repository URLs and verified certificate links if desired.
- Check the descriptions of your projects and adjust any wording that does not exactly match your work.

## Accuracy and privacy
- Current qualification shown: B.Tech in Computer Engineering, Direct Second Year, at SMT Indira Gandhi College of Engineering (SIGCE), Ghansoli.
- Diploma shown: Diploma in Information Technology at Navjeevan Polytechnic, Bhandup.
- School name is intentionally not invented.
- Location is broad: Airoli / Navi Mumbai. No home address, phone number, date of birth or private relationship information is published.
- Cybersecurity is described as a beginner learning interest, not a professional qualification.
- Programming is described as currently learning, not as an advanced skill.
- No analytics, tracking scripts, backend or database are included.

## Files
- `index.html` — content and page structure
- `styles.css` — layout, typography and responsive design
- `script.js` — mobile navigation and scroll reveal effects
