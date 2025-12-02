<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>My Wiki</title>

<style>
  body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #111;
    color: #fff;
    display: flex;
    height: 100vh;
  }

  /* Sidebar */
  #sidebar {
    width: 250px;
    background: #1c1c1c;
    padding: 20px;
    overflow-y: auto;
    border-right: 2px solid #333;
  }

  #sidebar h2 { margin-top: 0; }

  .link {
    padding: 10px;
    background: #222;
    margin-bottom: 8px;
    border-radius: 8px;
    cursor: pointer;
  }

  .link:hover { background: #333; }

  /* Content area */
  #content {
    flex: 1;
    padding: 25px;
    overflow-y: auto;
  }

  .page { display: none; }
  .active { display: block; }
</style>

</head>
<body>

<div id="sidebar">
  <h2>My Wiki</h2>

  <div class="link" onclick="showPage('home')">🏠 Home</div>
  <div class="link" onclick="showPage('characters')">👤 Characters</div>
  <div class="link" onclick="showPage('locations')">🌍 Locations</div>
  <div class="link" onclick="showPage('items')">📦 Items</div>
</div>

<div id="content">
  <!-- HOME -->
  <div class="page active" id="home">
    <h1>Welcome to My Wiki</h1>
    <p>This wiki is built in ONE file only. No folders. No additional pages.</p>
    <p>Use the sidebar to switch pages instantly.</p>
  </div>

  <!-- CHARACTERS -->
  <div class="page" id="characters">
    <h1>Characters</h1>
    <p>List your characters here.</p>
  </div>

  <!-- LOCATIONS -->
  <div class="page" id="locations">
    <h1>Locations</h1>
    <p>Your world locations appear here.</p>
  </div>

  <!-- ITEMS -->
  <div class="page" id="items">
    <h1>Items</h1>
    <p>All items go here.</p>
  </div>
</div>

<script>
function showPage(pageId) {
  // hide all
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));

  // show selected
  document.getElementById(pageId).classList.add('active');
}
</script>

</body>
</html>
