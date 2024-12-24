
# <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chocolate Surprise</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Welcome to the Chocolate Surprise!</h1>
        <p>Scan the QR code to get your sweet surprise!</p>
    </header>

    <section class="form-section">
        <h2>Enter Your Details</h2>
        <form id="detailsForm">
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" required>

            <label for="email">Gmail:</label>
            <input type="email" id="email" name="email" required>

            <label for="phone">Phone (optional):</label>
            <input type="text" id="phone" name="phone">

            <button type="submit">Submit</button>
        </form>
    </section>

    <section class="ad-section">
        <p>Sponsored: Enjoy our chocolate ads!</p>
        <!-- Placeholder for Ads -->
        <div id="ad-space">[Ad Here]</div>
    </section>

    <div id="popup" class="popup">
        <div class="popup-content">
            <h2>CONGRATULATIONS!</h2>
            <p id="chocolateMessage"></p>
            <button onclick="closePopup()">Close</button>
        </div>
    </div>

    <footer>
        <p>&copy; 2024 Chocolate Surprise. All rights reserved.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
## body {
    font-family: 'Arial', sans-serif;
    background-color: #f9f1e4;
    color: #4a2a14;
    margin: 0;
    padding: 0;
}

header {
    background-color: #7b4d1c;
    color: #fff;
    padding: 20px;
    text-align: center;
}

h1 {
    font-size: 2.5em;
}

h2 {
    font-size: 1.8em;
}

.form-section {
    padding: 30px;
    background-color: #d3a76f;
    text-align: center;
    border-radius: 10px;
    margin: 20px auto;
    width: 80%;
    max-width: 600px;
}

form {
    display: flex;
    flex-direction: column;
    gap: 15px;
}

input[type="text"], input[type="email"] {
    padding: 10px;
    border: 1px solid #c2a377;
    border-radius: 5px;
    width: 80%;
    margin: 0 auto;
}

button {
    padding: 10px 20px;
    background-color: #7b4d1c;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    width: 80%;
    margin: 0 auto;
}

button:hover {
    background-color: #5a3411;
}

.ad-section {
    text-align: center;
    padding: 20px;
    background-color: #f2e1c1;
}

#ad-space {
    margin-top: 20px;
    padding: 20px;
    background-color: #7b4d1c;
    color: white;
    border-radius: 5px;
    font-size: 1.2em;
}

footer {
    text-align: center;
    background-color: #7b4d1c;
    color: white;
    padding: 15px;
    position: fixed;
    width: 100%;
    bottom: 0;
}

.popup {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    justify-content: center;
    align-items: center;
}

.popup-content {
    background-color: #fff;
    padding: 20px;
    text-align: center;
    border-radius: 10px;
    width: 80%;
    max-width: 400px;
}

.popup-content h2 {
    color: #7b4d1c;
    font-size: 2em;
}

.popup-content p {
    font-size: 1.5em;
}

.popup-content button {
    padding: 10px 20px;
    background-color: #7b4d1c;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}
### document.getElementById('detailsForm').addEventListener('submit', function(event) {
    event.preventDefault();

    // Get form values
    const name = document.getElementById('name').value;
    const email = document.getElementById('email').value;
    
    // Display pop-up with a random chocolate number
    showPopup(name);
});

function showPopup(name) {
    const randomChocolate = Math.floor(Math.random() * 9) + 1;
    const chocolateMessage = `CONGRATULATIONS! You get ${randomChocolate} CHOCOLATE`;
    document.getElementById('chocolateMessage').innerText = chocolateMessage;

    // Show the popup
    document.getElementById('popup').style.display = 'flex';
}

function closePopup() {
    document.getElementById('popup').style.display = 'none';
}