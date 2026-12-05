<!DOCTYPE html>
<!-- Save as projects/project-2.html (Treasury Watch Pro is already on the project-1 card). -->
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Predicting Which Customers Will Leave | William Kiamilev</title>
<meta name="description" content="A customer churn project by William Kiamilev: predicting which SignalBay Wireless customers are likely to cancel.">
<style>
  :root {
    --bg: #f6f8fa;
    --surface: #ffffff;
    --ink: #1c2b3a;
    --muted: #5b6b7b;
    --line: #e1e7ed;
    --accent: #1f5f8b;
    --accent-soft: #e6f0f7;
    --radius: 14px;
    --shadow: 0 1px 2px rgba(28,43,58,.04), 0 6px 20px rgba(28,43,58,.06);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    background: var(--bg);
    color: var(--ink);
    line-height: 1.6;
    font-size: 16px;
  }
  a { color: var(--accent); }
  .wrap { max-width: 920px; margin: 0 auto; padding: 0 20px; }

  /* Top bar */
  nav {
    position: sticky; top: 0; z-index: 10;
    background: rgba(255,255,255,.92);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--line);
  }
  nav .wrap { padding-top: 14px; padding-bottom: 14px; }
  nav a {
    color: var(--muted); text-decoration: none;
    font-size: 14px; font-weight: 500;
  }
  nav a:hover { color: var(--accent); }

  /* Header */
  header {
    background: linear-gradient(135deg, #1c2b3a 0%, #24496a 100%);
    color: #fff;
    padding: 64px 0 56px;
  }
  header .eyebrow {
    font-size: 13px; text-transform: uppercase; letter-spacing: 2px;
    color: #a9c0d3; font-weight: 700;
  }
  header h1 { margin-top: 10px; font-size: 42px; line-height: 1.15; letter-spacing: -.5px; }
  header .headline { margin-top: 12px; font-size: 18px; color: #cfdeea; max-width: 640px; }

  /* Content */
  main { padding: 48px 0 64px; }
  .grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
  .card {
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: var(--radius);
    padding: 26px 28px;
    box-shadow: var(--shadow);
  }
  .card.wide { grid-column: 1 / -1; }
  .card.highlight { border-left: 4px solid var(--accent); }
  h2 {
    font-size: 13px; text-transform: uppercase; letter-spacing: 2px;
    color: var(--accent); margin-bottom: 12px; font-weight: 700;
  }
  .card p { font-size: 17px; color: #33475a; }
  .card.highlight p { color: var(--ink); }

  .tags { display: flex; flex-wrap: wrap; gap: 8px; list-style: none; }
  .tags li {
    background: var(--accent-soft); color: var(--accent);
    border-radius: 999px; padding: 6px 14px;
    font-size: 14px; font-weight: 500;
  }

  .back-bottom { margin-top: 32px; text-align: center; }
  .btn {
    display: inline-block; background: var(--accent); color: #fff;
    text-decoration: none; padding: 12px 26px; border-radius: 999px;
    font-weight: 600;
  }
  .btn:hover { background: #174a6d; }

  footer { text-align: center; color: var(--muted); font-size: 13px; padding: 0 0 40px; }

  /* Phone */
  @media (max-width: 680px) {
    header { padding: 44px 0 40px; }
    header h1 { font-size: 30px; }
    header .headline { font-size: 16px; }
    main { padding-top: 32px; }
    .grid { grid-template-columns: 1fr; }
    .card { padding: 20px; }
    .card p { font-size: 16px; }
  }
</style>
</head>
<body>

<nav aria-label="Back">
  <div class="wrap">
    <a href="../index.html">← Back to my portfolio</a>
  </div>
</nav>

<header>
  <div class="wrap">
    <p class="eyebrow">Project</p>
    <h1>Predicting Which Customers Will Leave</h1>
    <p class="headline">Which SignalBay Wireless customers are likely to cancel?</p>
  </div>
</header>

<main>
  <div class="wrap">
    <div class="grid">
      <section class="card wide">
        <h2>The business question</h2>
        <p>Which SignalBay Wireless customers are likely to cancel?</p>
      </section>

      <section class="card">
        <h2>The data</h2>
        <p>2,400 practice customers with their contract, monthly charge and support calls.</p>
      </section>

      <section class="card">
        <h2>What I did</h2>
        <p>I trained a decision tree in Python to sort customers into "stay" and "leave".</p>
      </section>

      <section class="card wide highlight">
        <h2>What I found</h2>
