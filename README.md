# Aditya Jadhav — Portfolio

A single-page portfolio for a Java backend engineer, designed as a running production system:

- **Boot sequence**: Spring Boot-style startup logs (shown once per session; click or press a key to skip)
- **Live topology**: an interactive microservices graph. Hover nodes for details, click to send traffic
- **Sections as API endpoints**: `GET /about` (JSON), `GET /experience` (Kafka topic), `GET /services` (actuator), `GET /stack` (`mvn dependency:tree`)
- **Working terminal**: try `help`, `projects`, `hire`, `coffee`, `sudo`

Plain HTML/CSS/JS with no build step. Open `index.html` or host the folder on GitHub Pages, Netlify or Vercel.

To update content, edit the text in `index.html`; skills live in the `tree()` function and terminal commands in `terminal()`.
