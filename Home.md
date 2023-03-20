<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>J&J Electronics - Home</title>

    <style>
      * {
        box-sizing: border-box;
      }

      body {
        margin: 0;
        padding: 0;
        font-family: Arial, sans-serif;
        background-color: #fff;
      }

      header {
        background-color: #fff;
        color: #333;
        padding: 20px;
        display: flex;
        align-items: center;
        justify-content: space-between;
      }

      h1 {
        margin: 0;
        font-size: 32px;
      }

      nav a {
        color: #333;
        text-decoration: none;
        margin-right: 20px;
        transition: all 0.2s ease-in-out;
      }

      nav a:last-child {
        background-color: red;
        color: #fff;
        padding: 10px 15px;
        border-radius: 5px;
      }

      nav a:hover {
        color: red;
      }

      main {
        margin: 20px;
      }

      .search-container {
        display: flex;
        align-items: center;
        justify-content: flex-end;
        margin-bottom: 20px;
      }

      input[type="text"] {
        padding: 10px;
        border-radius: 5px;
        border: none;
        margin-right: 10px;
      }

      button[type="submit"] {
        padding: 10px;
        border-radius: 5px;
        border: none;
        background-color: #f2f2f2;
        color: #333;
        transition: all 0.2s ease-in-out;
      }

      button[type="submit"]:hover {
        background-color: red;
        color: #fff;
      }

      .button-container {
        display: flex;
        justify-content: space-between;
        margin: 20px;
      }

      .button-container button {
        padding: 10px;
        border-radius: 5px;
        border: none;
        background-color: #f2f2f2;
        color: #333;
        transition: all 0.2s ease-in-out;
      }

      .button-container button:hover {
        background-color: red;
        color: #fff;
      }
    </style>
  </head>

  <body>
    <header>
      <h1>J&J Electronics</h1>
      
    </header>

    <main>
      <div class="search-container">
        <form>
          <input type="text" placeholder="Suche">
          <button type="submit">Suchen</button>
        </form>
      </div>
    </main>

    <div class="button-container">
      <button onclick="window.location.href='kontakt.html'">Kontakt</button>
      <button onclick="window.location.href='event.html'">Event</button>
	<button onclick="window.location.href='jobs.html'">Jobs</button>
	<button onclick="window.location.href='liste.html'">Liste</button>
    </div>
  </body>
</html>