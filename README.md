<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Om Enterprises - Patanjali Store</title>
<style>
body {
    margin:0;
    font-family: Arial;
    background: linear-gradient(120deg,#0f2027,#203a43,#2c5364);
    color:white;
}
header {
    background:#111;
    padding:15px;
    text-align:center;
    font-size:24px;
}
.container {
    padding:20px;
}
button {
    padding:10px;
    margin:5px;
    background:orange;
    border:none;
    cursor:pointer;
}
.card {
    background:#222;
    padding:15px;
    margin:10px;
    border-radius:10px;
}
input {
    padding:10px;
    margin:5px;
    width:90%;
}
.hidden { display:none; }
</style>
</head>

<body>

<header>🛒 Om Enterprises (Patanjali Store)</header>

<div class="container">

<!-- LOGIN -->
<div id="loginPage">
    <h2>Login</h2>
    <input type="text" placeholder="Username" id="loginUser"><br>
    <input type="password" placeholder="Password" id="loginPass"><br>
    <button onclick="login()">Login</button>
    <p>New user? <button onclick="showRegister()">Register</button></p>
</div>

<!-- REGISTER -->
<div id="registerPage" class="hidden">
    <h2>Register</h2>
    <input type="text" placeholder="Username" id="regUser"><br>
    <input type="password" placeholder="Password" id="regPass"><br>
    <button onclick="register()">Register</button>
</div>

<!-- HOME -->
<div id="homePage" class="hidden">
    <h2>Welcome to Om Enterprises</h2>

    <div class="card">
        <h3>🛍 Products</h3>
        <p>Aloe Vera Juice - ₹200</p>
        <p>Honey - ₹150</p>
        <p>Toothpaste - ₹90</p>
        <button onclick="alert('Order Placed!')">Order Now</button>
    </div>

    <div class="card">
        <h3>🎁 Offers</h3>
        <p>Festival Discount: Up to 10%</p>
        <p>Referral: 3% + 5%</p>
    </div>

    <div class="card">
        <h3>🚚 Delivery Rules</h3>
        <p>Under ₹1000: ₹50 (within 5km)</p>
        <p>Under ₹1000: ₹100 (above 5km)</p>
        <p>Above ₹1000: Free (within 5km)</p>
        <p>Above ₹3000: Free everywhere + 3% discount</p>
    </div>

    <div class="card">
        <h3>⭐ Rewards</h3>
        <p>Spend ₹1500 = 1 star</p>
        <p>10 stars = 10% discount</p>
    </div>

    <div class="card">
        <h3>📞 Contact</h3>
        <p>Phone: 9637111227</p>
        <p>Email: omnawale13@gmail.com</p>
    </div>

</div>

</div>

<script>
let users = {};

function showRegister(){
    document.getElementById("loginPage").classList.add("hidden");
    document.getElementById("registerPage").classList.remove("hidden");
}

function register(){
    let u = document.getElementById("regUser").value;
    let p = document.getElementById("regPass").value;
    users[u] = p;
    alert("Registered Successfully!");
}

function login(){
    let u = document.getElementById("loginUser").value;
    let p = document.getElementById("loginPass").value;

    if(users[u] === p){
        document.getElementById("loginPage").classList.add("hidden");
        document.getElementById("homePage").classList.remove("hidden");
    } else {
        alert("Invalid Login");
    }
}
</script>

</body>
</html>
