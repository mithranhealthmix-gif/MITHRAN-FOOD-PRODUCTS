<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mithran Food Products</title>

<style>
body{font-family:Arial;background:#f5f5f5;margin:0}
header{background:#2e7d32;color:#fff;padding:20px;text-align:center}
section{padding:15px}
.product{background:#fff;padding:15px;margin-bottom:10px;border-radius:8px}
.price{color:#2e7d32;font-weight:bold}
input,select,textarea,button{width:100%;padding:10px;margin-top:8px}
button{background:#2e7d32;color:white;border:none;border-radius:5px}
footer{background:#333;color:white;text-align:center;padding:10px}
</style>
</head>

<body>

<header>
<h1>MITHRAN FOOD PRODUCTS</h1>
<p>Healthy Traditional Foods</p>
</header>

<section>
<h2>Products</h2>
<div class="product">Health Mix Powder – <span class="price">₹299</span></div>
<div class="product">Choco Delight for Kids – <span class="price">₹349</span></div>
<div class="product">Aadai Dosai Mix (3 Flavours) – <span class="price">₹199</span></div>
<div class="product">Weight Loss Powder – <span class="price">₹399</span></div>
</section>

<section>
<h2>Scan & Pay</h2>
<img src="upi-qr.png" width="200">
<p>UPI ID: sabarikishore23@okaxis</p>
</section>

<section>
<h2>Order Form</h2>
<input id="name" placeholder="Customer Name">
<input id="phone" placeholder="Phone Number">
<select id="product">
<option>Health Mix Powder</option>
<option>Choco Delight</option>
<option>Aadai Dosai Mix</option>
<option>Weight Loss Powder</option>
</select>
<input id="quantity" placeholder="Quantity">
<input id="amount" placeholder="Amount Paid">
<textarea id="address" placeholder="Delivery Address"></textarea>
<button onclick="submitOrder()">Submit Order</button>
</section>

<section>
<button onclick="sendWhatsApp()">Send Order on WhatsApp</button>
</section>

<footer>
<p>WhatsApp: +91 99948 67036</p>
</footer>

<script>
function submitOrder(){
fetch("https://script.google.com/macros/s/AKfycbzF3KJR4izzdIkdf1Qyo75PmBARzyvUp9hrYtPbyiQhdc742b7csHeTooVpesH0HAJv/exec",{
method:"POST",
headers:{"Content-Type":"application/json"},
body:JSON.stringify({
name:name.value,
phone:phone.value,
product:product.value,
quantity:quantity.value,
amount:amount.value,
address:address.value
})
}).then(()=>alert("Order Saved Successfully"));
}

function sendWhatsApp(){
let msg=`Hello MITHRAN FOOD PRODUCTS
Name: ${name.value}
Product: ${product.value}
Quantity: ${quantity.value}
Amount: ₹${amount.value}
Address: ${address.value}`;
window.open("https://wa.me/919994867036?text="+encodeURIComponent(msg));
}
</script>

</body>
</html>
