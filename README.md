<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KING D OVER E — Underground Electronic &amp; Hip-Hop</title>
  <meta
    name="description"
    content="Independent electronic recording artist, rapper, and self-producer from Buffalo, NY crafting grungy underground music."
  />

  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "MusicGroup",
    "@id": "https://kingdovere.bandcamp.com/#music",
    "name": "KING D OVER E",
    "url": "https://kingdovere.bandcamp.com/",
    "description": "Independent electronic recording artist, rapper, and self-producer from Buffalo, NY crafting grungy underground music.",
    "genre": [
      "Electronic",
      "Hip-Hop",
      "Rap",
      "Alternative Hip-Hop",
      "Underground Electronic"
    ],
    "foundingLocation": {
      "@type": "Place",
      "name": "Buffalo, NY",
      "address": {
        "@type": "PostalAddress",
        "addressLocality": "Buffalo",
        "addressRegion": "NY",
        "addressCountry": "US"
      }
    },
    "album": [
      {
        "@type": "MusicAlbum",
        "name": "VoidWalker (EP)",
        "url": "https://kingdovere.bandcamp.com/album/voidwalker-ep"
      }
    ],
    "sameAs": [
      "https://soundcloud.com/kingdovere",
      "https://kingdovere.bandcamp.com",
      "https://www.youtube.com/@KINGDOVERE",
      "https://music.amazon.com/artists/B07PS7N3PL",
      "https://www.instagram.com/_kingdovere/"
    ],
    "subjectOf": {
      "@type": "WebPage",
      "url": "https://kingdovere.bandcamp.com/"
    }
  }
  </script>

  <style>
    :root {
      --bg: #0c0c0e;
      --surface: #141418;
      --surface-2: #1c1c22;
      --text: #f2f1ed;
      --muted: #a3a1ab;
      --accent: #e63946;
      --accent-2: #c8ff00;
      --border: rgba(255, 255, 255, 0.12);
      --max-w: 980px;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      background:
        radial-gradient(circle at 80% 10%, rgba(230, 57, 70, 0.16), transparent 40%),
        radial-gradient(circle at 15% 35%, rgba(200, 255, 0, 0.08), transparent 35%),
        var(--bg);
      color: var(--text);
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.55;
      -webkit-font-smoothing: antialiased;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .wrap {
      width: min(var(--max-w), calc(100% - 2.5rem));
      margin: 0 auto;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(10px);
      background: rgba(12, 12, 14, 0.8);
      border-bottom: 1px solid var(--border);
    }

    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      padding: 0.9rem 0;
    }

    .brand {
      font-weight: 900;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      font-size: 0.95rem;
    }

    .nav-links {
      display: flex;
      flex-wrap: wrap;
      gap: 1.1rem;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .nav-links a:hover {
      color: var(--text);
    }

    .hero {
      padding: 5.2rem 0 3.6rem;
      border-bottom: 1px solid var(--border);
    }

    .kicker {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--accent-2);
      border: 1px solid rgba(200, 255, 0, 0.35);
      padding: 0.3rem 0.65rem;
      border-radius: 2px;
      margin-bottom: 1.25rem;
    }

    h1 {
      margin: 0;
      font-size: clamp(2.8rem, 8vw, 5.5rem);
      line-height: 0.96;
      letter-spacing: -0.03em;
      text-transform: uppercase;
      font-weight: 900;
    }

    .bio {
      max-width: 60ch;
      color: var(--muted);
      font-size: 1.1rem;
      margin: 1.35rem 0 2rem;
    }

    .cta-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.8rem 1.25rem;
      border: 1px solid var(--border);
      font-weight: 700;
      font-size: 0.9rem;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      transition: transform 140ms ease, background 140ms ease, border-color 140ms ease;
    }

    .btn:hover {
      transform: translateY(-1px);
      border-color: rgba(255, 255, 255, 0.35);
    }

    .btn-primary {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }

    section {
      padding: 3.4rem 0;
      border-bottom: 1px solid var(--border);
    }

    h2 {
      margin: 0 0 1.25rem;
      font-size: 1.1rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      color: var(--muted);
    }

    .embed-shell {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 1.15rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 1.5rem;
    }

    .embed-frame {
      border: 0;
      width: 350px;
      max-width: 100%;
      height: 470px;
      display: block;
      background: var(--surface-2);
    }

    .embed-meta {
      flex: 1 1 260px;
    }

    .embed-title {
      font-size: 1.35rem;
      font-weight: 800;
      margin: 0 0 0.4rem;
    }

    .embed-note {
      margin: 0 0 1rem;
      color: var(--muted);
      font-size: 0.92rem;
    }

    .embed-note a {
      color: var(--accent-2);
      text-decoration: underline;
    }

    .genres {
      display: flex;
      flex-wrap: wrap;
      gap: 0.55rem;
    }

    .tag {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 0.45rem 0.8rem;
      font-size: 0.85rem;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    }

    .links-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 0.9rem;
    }

    .card {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 0.75rem;
      padding: 1.15rem;
      background: var(--surface);
      border: 1px solid var(--border);
      transition: border-color 140ms ease, background 140ms ease;
    }

    .card:hover {
      background: var(--surface-2);
      border-color: var(--accent);
    }

    .card-title {
      font-weight: 800;
      font-size: 1rem;
    }

    .card-meta {
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.78rem;
      color: var(--muted);
      word-break: break-all;
    }

    .meta-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1rem;
    }

    .meta-box {
      padding: 1.1rem;
      background: var(--surface);
      border: 1px solid var(--border);
    }

    .meta-label {
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.74rem;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 0.35rem;
    }

    footer {
      padding: 2.2rem 0 3rem;
      color: var(--muted);
      font-size: 0.85rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 1rem;
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap nav">
      <a class="brand" href="#top">KING D OVER E</a>
      <nav class="nav-links" aria-label="Primary">
        <a href="#player">VoidWalker (EP)</a>
        <a href="#listen">Listen</a>
        <a href="#genres">Sound</a>
        <a href="#origin">Origin</a>
      </nav>
    </div>
  </header>

  <main id="top">
    <section class="hero">
      <div class="wrap">
        <div class="kicker">Buffalo, NY &bull; Self-Produced</div>
        <h1>KING D OVER E</h1>
        <p class="bio">
          Independent electronic recording artist, rapper, and self-producer from Buffalo, NY crafting grungy underground music.
        </p>
        <div class="cta-row">
          <a class="btn btn-primary" href="#player">Play VoidWalker (EP)</a>
          <a class="btn" href="https://kingdovere.bandcamp.com" target="_blank" rel="noopener noreferrer">
            Bandcamp
          </a>
          <a class="btn" href="https://soundcloud.com/kingdovere" target="_blank" rel="noopener noreferrer">
            SoundCloud
          </a>
          <a class="btn" href="https://www.youtube.com/@KINGDOVERE" target="_blank" rel="noopener noreferrer">
            YouTube
          </a>
        </div>
      </div>
    </section>

    <section id="player">
      <div class="wrap">
        <h2>Featured Release</h2>
        <div class="embed-shell">
          <iframe
            class="embed-frame"
            src="https://bandcamp.com/EmbeddedPlayer/album=1123623089/size=large/bgcol=141418/linkcol=e63946/tracklist=false/transparent=true/"
            seamless
            title="VoidWalker (EP) by KING D OVER E"
          >
            <a href="https://kingdovere.bandcamp.com/album/voidwalker-ep">VoidWalker (EP) by KING D OVER E</a>
          </iframe>
          <div class="embed-meta">
            <h3 class="embed-title">VoidWalker (EP)</h3>
            <p class="embed-note">
              Stream or support directly on
              <a href="https://kingdovere.bandcamp.com/album/voidwalker-ep" target="_blank" rel="noopener noreferrer">Bandcamp</a>.
            </p>
            <a class="btn" href="https://kingdovere.bandcamp.com/album/voidwalker-ep" target="_blank" rel="noopener noreferrer">
              Open Release Page
            </a>
          </div>
        </div>
      </div>
    </section>

    <section id="listen">
      <div class="wrap">
        <h2>Streams &amp; Profiles</h2>
        <div class="links-grid">
          <a class="card" href="https://kingdovere.bandcamp.com" target="_blank" rel="noopener noreferrer">
            <span class="card-title">Bandcamp</span>
            <span class="card-meta">kingdovere.bandcamp.com</span>
          </a>
          <a class="card" href="https://soundcloud.com/kingdovere" target="_blank" rel="noopener noreferrer">
            <span class="card-title">SoundCloud</span>
            <span class="card-meta">soundcloud.com/kingdovere</span>
          </a>
          <a class="card" href="https://www.youtube.com/@KINGDOVERE" target="_blank" rel="noopener noreferrer">
            <span class="card-title">YouTube</span>
            <span class="card-meta">youtube.com/@KINGDOVERE</span>
          </a>
          <a class="card" href="https://music.amazon.com/artists/B07PS7N3PL" target="_blank" rel="noopener noreferrer">
            <span class="card-title">Amazon Music</span>
            <span class="card-meta">music.amazon.com/artists/B07PS7N3PL</span>
          </a>
          <a class="card" href="https://www.instagram.com/_kingdovere/" target="_blank" rel="noopener noreferrer">
            <span class="card-title">Instagram</span>
            <span class="card-meta">instagram.com/_kingdovere</span>
          </a>
        </div>
      </div>
