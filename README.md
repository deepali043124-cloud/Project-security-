<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SnakePeacock Cyber Shield</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #000000, #1a1a1a);
    color: #ffd700;
    text-align: center;
}

header {
    padding: 20px;
    font-size: 28px;
    font-weight: bold;
    background: black;
    border-bottom: 3px solid #ffd700;
    letter-spacing: 2px;
    box-shadow: 0 0 15px #ffd700;
}

.container {
    margin-top: 40px;
}

input {
    padding: 12px;
    width: 300px;
    border-radius: 8px;
    border: 2px solid #ffd700;
    background: black;
    color: #ffd700;
    font-size: 16px;
    outline: none;
}

input:focus {
    box-shadow: 0 0 10px #ffd700;
}

.strength-text {
    margin-top: 15px;
    font-weight: bold;
    font-size: 18px;
}

.progress {
    width: 300px;
    height: 10px;
    background: #333;
    margin: 10px auto;
    border-radius: 10px;
}

.progress-bar {
    height: 100%;
    width: 0%;
    background: #ffd700;
    border-radius: 10px;
    transition: width 0.4s;
}

.info {
    margin: 40px auto;
    width: 80%;
    max-width: 800px;
    padding: 20px;
    background: rgba(0,0,0,0.85);
    border-radius: 10px;
    border: 2px solid #ffd700;
    text-align: justify;
    color: #fff8dc;
}

.footer {
    margin-top: 40px;
    padding: 15px;
    background: black;
    border-top: 2px solid #ffd700;
}
</style>
</head>

<body>

<header>
🐍 BLACK COBRA CYBER SHIELD 🦚
</header>

<div class="container">
    <h2>Check Your Password Strength</h2>
    <input type="password" id="password" placeholder="Enter your password" onkeyup="checkStrength()">
    
    <div class="progress">
        <div class="progress-bar" id="progress-bar"></div>
    </div>

    <div class="strength-text" id="strength-text"></div>
</div>

<div class="info">
<h3>About Cyber Security</h3>
<p>
Cyber security is the protection of digital systems, networks, and sensitive data from cyber threats. In today’s connected world, passwords are the first line of defense against hackers. Weak passwords can easily be cracked using brute-force or dictionary attacks. A strong password should include uppercase letters, lowercase letters, numbers, and special symbols, and it should be at least eight to twelve characters long. Avoid using personal details such as your name or birth date. Cyber criminals use techniques like phishing, malware, ransomware, and social engineering to steal information. Regular software updates, antivirus protection, and two-factor authentication add extra layers of security. Just like a snake uses awareness and strength for survival and a peacock displays confidence and beauty, your digital presence must be both strong and secure. Always stay alert online, verify unknown links, and never share your passwords. Digital safety is your responsibility.
</p>
</div>

<div class="footer">
© 2026 Cyber Shield | Stay Safe Stay Powerful 🛡️
</div>

<script>
function checkStrength() {
    var password = document.getElementById("password").value;
    var strengthText = document.getElementById("strength-text");
    var progressBar = document.getElementById("progress-bar");
    var strength = 0;

    if (password.length >= 8) strength += 25;
    if (password.match(/[A-Z]/)) strength += 25;
    if (password.match(/[0-9]/)) strength += 25;
    if (password.match(/[@$!%*?&]/)) strength += 25;

    progressBar.style.width = strength + "%";

    if (strength <= 25) {
        strengthText.innerHTML = "Strength: Weak ❌";
        progressBar.style.background = "red";
    } else if (strength <= 50) {
        strengthText.innerHTML = "Strength: Medium ⚠️";
        progressBar.style.background = "orange";
    } else if (strength <= 75) {
        strengthText.innerHTML = "Strength: Good 👍";
        progressBar.style.background = "gold";
    } else {
        strengthText.innerHTML = "Strength: Strong 💪";
        progressBar.style.background = "#ffd700";
    }
}
</script>

</body>
</html># Project-security-
Password checker tool
