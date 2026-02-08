# session-gateway
Testing user session flow and navigation decision handling
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>System Check</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      height: 100vh;
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      text-align: center;
      overflow: hidden;
    }

    h1 {
      font-size: 2em;
    }

    p {
      font-size: 1.1em;
      color: #555;
    }

    .buttons {
      margin-top: 30px;
      position: relative;
      width: 320px;
      height: 200px;
    }

    button {
      font-size: 1.1em;
      padding: 12px 22px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      position: absolute;
      user-select: none;
      touch-action: manipulation;
    }

    .primary {
      background-color: #4caf50;
      color: white;
      left: 20px;
      top: 80px;
    }

    .secondary {
      background-color: #9e9e9e;
      color: white;
      right: 20px;
      top: 80px;
    }
  </style>
</head>

<body>

<div id="app">
  <h1 id="title">Initializing system…</h1>
  <p id="subtitle">Please wait</p>

  <div class="buttons" id="buttons" style="display:none;">
    <button id="primary" class="primary">Continue</button>
    <button id="secondary" class="secondary">Back</button>
  </div>
</div>

<script>
  /* Neutralize browser back / swipe-back (best possible) */
  history.pushState(null, null, location.href);
  window.onpopstate = function () {
    history.pushState(null, null, location.href);
    subtitle.innerText = "Nice try 😏";
  };

  const title = document.getElementById("title");
  const subtitle = document.getElementById("subtitle");
  const buttons = document.getElementById("buttons");
  const primaryBtn = document.getElementById("primary");
  const secondaryBtn = document.getElementById("secondary");

  let stage = 0;
  let dodgeCount = 0;

  function dodge(btn) {
    const x = Math.random() * 260;
    const y = Math.random() * 120;
    btn.style.left = x + "px";
    btn.style.top = y + "px";
  }

  function taunt(messages) {
    dodgeCount++;
    if (messages[dodgeCount]) {
      subtitle.innerText = messages[dodgeCount];
    }
  }

  /* Stage 1 → Fake system loading */
  setTimeout(() => {
    title.innerText = "Authentication required";
    subtitle.innerText = "Do you want to continue?";
    buttons.style.display = "block";
    stage = 1;
  }, 2500);

  /* Back / No button dodges */
  function dodgeHandler() {
    dodge(secondaryBtn);
    taunt({
      2: "Back is unavailable 😅",
      4: "You can’t go back 😏",
      6: "Just continue 😎"
    });
  }

  secondaryBtn.addEventListener("mouseover", dodgeHandler);
  secondaryBtn.addEventListener("touchstart", dodgeHandler);

  /* Primary button logic */
  primaryBtn.addEventListener("click", () => {
    dodgeCount = 0;

    if (stage === 1) {
      // Stage 2 → Valentine question
      stage = 2;
      title.innerText = "Will you be my Valentine? 💘";
      subtitle.innerText = "Choose wisely.";
      primaryBtn.innerText = "Yes";
      secondaryBtn.innerText = "No";
    } else if (stage === 2) {
      // Final reveal
      document.body.innerHTML = `
        <h1>I knew you would say YES 🤣❤️</h1>
        <p>Happy Valentine’s 😎</p>
      `;
    }
  });
</script>

</body>
</html>