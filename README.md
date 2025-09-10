<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Single Page Website</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

  <!-- Header (always visible) -->
  <header>
    <h1>My Legit SPA Website</h1>
    <nav>
      <a href="#" data-page="home">Home</a>
      <a href="#" data-page="second">Second Page</a>
    </nav>
  </header>

  <!-- Main container where content will be swapped -->
  <main id="content"></main>

  <footer>
    &copy; 2025 MyWebsite. All rights reserved.
  </footer>

  <script>
    // Pages as JS objects
    const pages = {
      home: `
        <div class="card">
          <h2>🏠 Home</h2>
          <p>Welcome! Click the button to go to the second page.</p>
          <button class="btn" onclick="navigate('second')">Click Me</button>
        </div>
      `,
      second: `
        <div class="card">
          <h2>✨ Second Page ✨</h2>
          <p>This is the decorated background page with glassmorphism.</p>
          <button class="btn" onclick="navigate('home')">Go Back</button>
        </div>
      `
    };

    // Navigation function
    function navigate(page) {
      document.getElementById("content").innerHTML = pages[page];
      window.history.pushState({page}, "", "#" + page); // update URL hash
    }

    // Handle nav clicks
    document.querySelectorAll("nav a").forEach(link => {
      link.addEventListener("click", e => {
        e.preventDefault();
        navigate(e.target.dataset.page);
      });
    });

    // Load initial page (from URL or default home)
    const initialPage = window.location.hash.replace("#", "") || "home";
    navigate(initialPage);
  </script>

</body>
</html>
