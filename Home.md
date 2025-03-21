Welcome to the extra-income wiki!
/*
Theme Name: Rider Income Theme
Theme URI: https://yourwebsite.com
Author: Your Name
Author URI: https://yourwebsite.com
Description: Tema WordPress ringan dan pantas untuk landing page Rider Extra Income.
Version: 1.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: rider-income-theme
*/

<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rider Bijak, Income Lebat!</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>🔥 Rider Bijak, Income Lebat! 🔥</h1>
        <p>Setiap ride, <span class="highlight">duit extra RM30 masuk!</span> Tak perlu kerja lebih, cuma hantar flyers sambil ride.</p>
        <p>📢 <b>Slot terhad! Nak income lebih?</b> Daftar sekarang!</p>
        
        <form id="signupForm">
            <div class="form-group">
                <input type="text" id="name" placeholder="Nama Penuh" required>
            </div>
            <div class="form-group">
                <input type="tel" id="phone" placeholder="Nombor Telefon" required>
            </div>
            <button type="submit" class="cta-btn">Daftar Sekarang</button>
        </form>
    </div>
    
    <script>
        document.getElementById("signupForm").addEventListener("submit", function(event) {
            event.preventDefault();
            alert("Terima kasih! Kami akan hubungi anda segera.");
        });
    </script>
</body>
</html>
