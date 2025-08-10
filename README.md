# alert-tips
<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Alert Tips Free</title>
<style>
  body {
    margin: 0; padding: 0;
    background: #111;
    font-family: Arial, sans-serif;
    overflow: hidden;
    display: flex; justify-content: center; align-items: center;
    height: 100vh;
    color: white;
  }
  #alert {
    position: fixed;
    top: 20px;
    left: 50%;
    transform: translateX(-50%) translateY(-100%);
    background: #ff4081;
    padding: 15px 30px;
    border-radius: 10px;
    font-size: 24px;
    font-weight: bold;
    box-shadow: 0 0 10px #ff4081;
    opacity: 0;
    pointer-events: none;
    transition: transform 0.5s ease, opacity 0.5s ease;
    z-index: 9999;
  }
  #alert.show {
    transform: translateX(-50%) translateY(0);
    opacity: 1;
    pointer-events: auto;
  }
  #testBtn {
    position: fixed;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    padding: 12px 20px;
    font-size: 18px;
    cursor: pointer;
    background: #ff4081;
    border: none;
    border-radius: 8px;
    color: white;
    box-shadow: 0 0 8px #ff4081;
    user-select: none;
  }
</style>
</head>
<body>

<div id="alert">💸 Ai primit un tip de 10 tokens!</div>
<button id="testBtn">Trimite Test Tip</button>

<script>
  const alertBox = document.getElementById('alert');
  const testBtn = document.getElementById('testBtn');

  function showAlert(amount = 10) {
    alertBox.textContent = `💸 Ai primit un tip de ${amount} tokens!`;
    alertBox.classList.add('show');
    setTimeout(() => {
      alertBox.classList.remove('show');
    }, 4000);
  }

  testBtn.addEventListener('click', () => {
    showAlert();
  });
</script>

</body>
</html>
