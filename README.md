<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Local Login Lab — Training Only</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f4f4f4; margin: 0; }
    main { max-width: 420px; margin: 60px auto; background: #fff; padding: 24px; border-radius: 8px; }
    .warning { background: #fff3cd; padding: 10px; border-left: 4px solid #d39e00; }
    label, input, button { display: block; width: 100%; box-sizing: border-box; }
    input { margin: 6px 0 14px; padding: 8px; }
    button { padding: 10px; margin-top: 8px; cursor: pointer; }
    #status { margin-top: 14px; white-space: pre-wrap; }
  </style>
</head>
<body>
  <main>
    <p class="warning">
      Training mockup — not a real service. Do not enter a real password.
    </p>

    <h1>Mock Login Lab</h1>

    <form id="lab-form" autocomplete="off">
      <label for="user">Fake username</label>
      <input id="user" value="student" autocomplete="off">

      <label for="pass">Fake password</label>
      <input id="pass" type="password" value="lab-only" autocomplete="off">

      <button type="submit">Run local demo</button>
    </form>

    <p id="status" role="status"></p>
    <button id="clear" type="button">Clear fake token</button>
  </main>

  <script>
    const form = document.getElementById('lab-form');
    const status = document.getElementById('status');

    form.addEventListener('submit', (event) => {
      event.preventDefault();

      // No network request is made. Only the fake values are accepted.
      const user = document.getElementById('user').value.trim();
      const pass = document.getElementById('pass').value;

      if (user !== 'student' || pass !== 'lab-only') {
        status.textContent =
          'Use the fake lab values shown in the fields. Nothing was sent.';
        return;
      }

      // Deliberately insecure example: a fake token in localStorage.
      localStorage.setItem('lab_token', 'LAB_TOKEN_123');
      status.textContent =
        'Fake token stored locally: LAB_TOKEN_123\nNo data was sent.';
    });

    document.getElementById('clear').addEventListener('click', () => {
      localStorage.removeItem('lab_token');
      status.textContent = 'Fake token cleared.';
    });
  </script>
</body>
</html>
