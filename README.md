# CAR-PROJECT

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAR main</title>
    <link rel="stylesheet" href="index.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Kanit:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&family=Open+Sans:ital,wght@0,300..800;1,300..800&display=swap" rel="stylesheet">

    <style>
      body{
    margin: 0;
    padding: 0;
    font-family: Arial,sans-serif;
     background: linear-gradient(to right, #f0f0f0, #d0d0d0);
}



img{
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 4px 10px rgba((0), 0, 0, 0.1);
    padding: 10px;
    transition: tranform 0.3s ease;
}

h1{
    
    background-color: black;
    color: white;
    padding: 25px;
    margin: 0;
    font-size: 40px;
    background-color: black;
    border-radius: 10px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}

.car-container{
   display: flex;
   flex-wrap: wrap;
   justify-content: center;
   gap: 20px;
   padding: 30px;
}

.car-item{
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 4px 10px rgba(142, 128, 128, 0.1);
    padding: 10px;
    transition: transform 0.3s ease;
   
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
    height: 250px;
    
}


.car-item:hover{
    transform: scale(1.05);
}

.car-item img{
    width: 100%;
    height: auto;
    max-width: 250px;
}

.navabar{
    display: flex;
    padding: 10px 0;
    justify-content: center;
    position: fixed;
    gap: 40px;
    left: 100px;
    top: 100%;
    top: 0;
    width: 100%;
    z-index: 100;
    color: white;
    text-decoration: none;
}

.car-item a {
    font-family: "Open Sans", sans-serif;
    font-size: 12px;
    text-decoration: none;
    color: black;

      display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
    height: 250px;
    
  
}

    </style>

    <i class="fa-solid fa-cart-shopping"></i>
    
    
</head>
<body>
<h1>CarTeen</h1>


<i class="fa-solid fa-cart-shopping"></i>



<center class="car-center"><img src="06rFkUjX6rFYULNp74TyZpd-5.fit_lim.v1668625634-removebg-preview.png" ></center>
<br>

<div class="car-container">
   <div class="car-item">
    <img src="2023NissanGT-R-2-removebg-preview.png"  height="250px">
    <a href="gtr.html">GO</a>
   </div>
   <div class="car-item">
    <img src="20230814072225_Mitsubishi_XForce_front-removebg-preview.png" height="250px">
    <a href="xforce.html">GO</a>
   </div>
   <div class="car-item">
    <img src="2023-Suzuki-S-Cross-8-scaled-removebg-preview.png" height="250px">
    <a href="scross.html">GO</a>
   </div>
   <div class="car-item">
    <img src="Honda-Civic-removebg-preview.png" height="250px">
    <a href="civic.html">GO</a>
   </div>
</div>

<divc class="navabar">
    <a href="#">หน้าหลัก</a>
    <a href="#">หมวดหมู๋</a>
    <a href="about.html">เกี่ยวกับเรา</a>
    <a href="#">ติดต่อ</a>
</divc>




</body>
</html>














Sign
<!DOCTYPE html>
<html lang="en">
<head>
    <!-- กำหนดการเข้ารหัสและขนาดหน้าจอ -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Car Signin</title>
    <!-- เชื่อมไฟล์ CSS -->
    <link rel="stylesheet" href="Sign.css">

    <style>
      h1{
    margin: 0;
    padding: 0;
    font-size: 46px;
    font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', Arial, sans-serif;
    border-radius: 15px;
}

body{
    background: linear-gradient(to right, rgb(242, 208, 208), rgb(239, 184, 198), rgb(234, 150, 164));
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    height: 100vh;
}

.container{
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 5px 15px rgb(12, 12, 12);
    position: relative;
    overflow: hidden;
    width: 768px;
    max-width: 100%;
    min-width: 480px;
}

.container p{
    font-size: 26px;
    line-height: 20px;
    letter-spacing: 0.3px;
    margin: 20px 0;
}

.container span{
    font-size:12px;
}

.container button{
    background-color: #d0021b;
    color: white;
    font: size 12px;
    padding: 10px 45px;
    border: 1px solid transparent;
    border-radius: 8px;
    font-weight: 600;
    letter-spacing: 0.5px;
    text-transform: uppercase;
    margin-top: 10px;
    cursor: pointer;
}

.container button.hidden{
    background-color: transparent;
    border-color: #fff;
}

.container form{
    background-color: #ffffff;
    display:flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    padding: 0 40px;
    height: 100%;
}

.container input{
    background-color: #eee;
    border:none;
    margin:8px 0;
    padding: 10px 15px;
    font-size: 13px;
    border-radius: 8px;
    width: 100%;
    outline: none;
}

.form-container{
    position: relative;
    top: 0;
    height: 100%;
    transition: all 0.6s ease-in-out;
}

.sign-in{
    left: 0;
    width: 50%;
    z-index: 2;
}

.sign-up{
    left: 0;
    width: 50%;
    z-index: 2;
    opacity: 1;
}






    </style>
    
    <script>
    // บันทึกข้อมูล Sign Up
    function validateSignUpForm(event) {
      event.preventDefault(); // หยุดส่งฟอร์ม

      const name = document.getElementById("signup-name").value;
      const email = document.getElementById("signup-email").value;
      const password = document.getElementById("signup-password").value;

      if (!name || !email || !password) {
        alert("Please fill in all fields for Sign Up");
        return;
      }

      // บันทึกข้อมูล
      localStorage.setItem("userEmail", email);
      localStorage.setItem("userPassword", password);
      alert("Sign Up Success! Now try to Sign In.");
    }

    // ตรวจสอบข้อมูล Sign In
    function validateSignInForm(event) {
      event.preventDefault(); // หยุดส่งฟอร์ม

      const email = document.getElementById("signin-email").value;
      const password = document.getElementById("signin-password").value;

      const savedEmail = localStorage.getItem("userEmail");
      const savedPassword = localStorage.getItem("userPassword");

      if (!email || !password) {
        alert("Please fill in all fields for Sign In");
        return;
      }

      if (email === savedEmail && password === savedPassword) {
        alert("Sign In Success!");
        window.location.href = "index.html"; // เข้าหน้าหลักเมื่อสำเร็จ
      } else {
        alert("Email or Password is incorrect");
      }
    }
    function validateSignUpForm(event) {
  event.preventDefault();

  const name = document.getElementById("signup-name").value;
  const email = document.getElementById("signup-email").value;
  const password = document.getElementById("signup-password").value;

  if (!name || !email || !password) {
    alert("Please fill in all fields for Sign Up");
    return;
  }

  // 🟢 เก็บชื่อผู้ใช้ด้วย
  localStorage.setItem("userName", name);
  localStorage.setItem("userEmail", email);
  localStorage.setItem("userPassword", password);
  alert("Sign Up Success!");
}


  </script>
</head>
<body>
    <!-- กล่องใหญ่ที่ครอบฟอร์มทั้งหมด -->
    <div class="container" id="container">
        <!-- ส่วนของฟอร์ม Sign Up -->
        <div class="form-container sign up">
            <!-- ฟอร์มสำหรับ Sign Up -->
            <form>
                <h1>Create Account</h1>
                <span>Sign up your account</span>
                <!-- ช่องกรอกชื่อ พร้อม id สำหรับ JavaScript ใช้งาน -->
                <input type="text" id="signup-name" placeholder="Name">
                <input type="email" id="signup-email" placeholder="Email">
                <input type="password" id="signup-password" placeholder="Password">
                <br>
                <!-- ปุ่ม Sign Up เชื่อมไปหน้า index.html ถ้าผ่านการตรวจสอบ -->
                <a href="index.html" onclick="validateSignUpForm(event)"><button type="button">Sign Up</button></a>
            </form>
        </div>

        <!-- ส่วนของฟอร์ม Sign In -->
        <div class="form-container sign in">
            <!-- ฟอร์มสำหรับ Sign In -->
            <form>
                <h1>Sign In</h1>
                <span>Log In your account</span>
                <input type="text" id="signin-email" placeholder="Email">
                <input type="password" id="signin-password" placeholder="Password">
                <br>
                <!-- ปุ่ม Sign In เชื่อมไปหน้า index.html ถ้าผ่านการตรวจสอบ -->
                <a href="index.html" onclick="validateSignInForm(event)"><button type="button">Sign in</button></a>
                
            </form>
        </div>
    </div>

    <form>
        <button onclick="alert('Your name is: ' + localStorage.getItem('userName'))">
  ดูชื่อที่เคยตั้งไว้
</button>

    </form>
</body>
</html>











pay
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pay money</title>

  <style>
    h1 {
      font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', Arial, sans-serif;
      text-align: center;
      box-shadow: 5px 5px 10px 0 rgba(0, 0, 0, 0.3);
      display: inline-block;
      padding: 10px;
    }

    .text-box, .text-item, .button-item {
      text-align: center;
    }

    .text-input {
      border: 1px solid;
      background-color: #f0f0f0;
      padding: 10px;
      border-radius: 12px;
      margin: 8px;
      box-shadow:  5px 5px 10px 0 rgba(0, 0, 0, 0.3); /* << เงากล่อง */
    }

    .button{
        border: none;
  outline: none;
  background-color: orange;
  color: white;
  padding: 10px 20px;
  border-radius: 10px;
  font-size: 16px;
  cursor: pointer;
    }

    .button:hover{
        background-color: darkorange;
        box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
    }

    .circle {
        width: 300px;
        height: 300px;
        background: radial-gradient(circle, #ffcc00, #ff6600);
        border-radius: 50%;
        position: absolute;
        top: -100px;
        left: -100px;
        z-index: -1;
        opacity: 0.7;
    }

    .circle2{
        width: 200px;
        height: 200px;
        background: radial-gradient(circle, #ffcc00, #ff6600);
        border-radius: 50%;
        position: absolute;
        top: -100px;
        left: -100px;
        z-index: -1;
        opacity: 0.6;
    }

    .circle3{
         width: 300px;
        height: 300px;
        background: radial-gradient(circle, #ffcc00, #ff6600);
        border-radius: 50%;
        position: absolute;
        top: -100px;
        left: 1690px;
        z-index: -1;
        opacity: 0.6;
    }

    .circle4{
         width: 200px;
        height: 200px;
        background: radial-gradient(circle, #ffcc00, #ff6600);
        border-radius: 50%;
        position: absolute;
        top: -100px;
        left: 1790px;
        z-index: -1;
        opacity: 0.6;
    }

    .circle5{
         width: 300px;
        height: 300px;
        background: radial-gradient(circle, #ffcc00, #ff6600);
        border-radius: 50%;
        position: absolute;
        top: 690px;
        left: 1690px;
        z-index: -1;
        opacity: 0.6;
    }

    .circle6{
           width: 200px;
        height: 200px;
        background: radial-gradient(circle, #ffcc00, #ff6600);
        border-radius: 50%;
        position: absolute;
        top: 790px;
        left: 1790px;
        z-index: -1;
        opacity: 0.6;
    }

    .circle7{
           width: 300px;
        height: 300px;
        background: radial-gradient(circle, #ffcc00, #ff6600);
        border-radius: 50%;
        position: absolute;
        top: 700px;
        left: -60px;
        z-index: -1;
        opacity: 0.6;
    }

    .circle8{
           width: 200px;
        height: 200px;
        background: radial-gradient(circle, #ffcc00, #ff6600);
        border-radius: 50%;
        position: absolute;
        top: 790px;
        left: -60px;
        z-index: -1;
        opacity: 0.6;
    }


  </style>
</head>
<body>

  <center><h1>Pay money</h1></center>

  <form class="text-box">
    <input type="text" class="text-input" placeholder="หมายเลขบัตรประชาชน"> 
    <br>
    <input type="text" class="text-input" placeholder="True money">
    <br>
    <input type="text" class="text-input" placeholder="bank">
  </form>

  <br>

  <form class="text-item">
    <input type="text" class="text-input private-box" placeholder="วัน">
    <input type="text" class="text-input private-box" placeholder="เดือน">
    <br>
    <input type="text" class="text-input private-box" placeholder="ปี">
  </form>

  <br>

  <form class="button-item">
    <button>Confirm</button>
  </form>
  <div class="circle"></div>
  <div class="circle2"></div>
  <div class="circle3"></div>
  <div class="circle4"></div>
  <div class="circle5"></div>
  <div class="circle6"></div>
  <div class="circle7"></div>
  <div class="circle8"></div>

</body>
</html>







gtr
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ร้านขายรถ CarShop</title>
  <style>
*{
margin: 0;
padding: 0;
box-sizing: border-box;
font-family: 'Arial', sans-serif;
}

body {
  background-color: #f4f4f4;
  padding: 20px;
}

header {
  text-align: center;
  padding: 20px 0;
  background: linear-gradient(to right, rgb(242, 208, 208), rgb(239, 184, 198), rgb(234, 150, 164));
  color: white;
  margin-bottom: 30px;
  box-shadow: 0 5px 15px rgb(12, 12, 12);
  border-radius: 5px;
}

.shop {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

.car-card {
  background: white;
  border-radius: 10px;
  box-shadow: 0 0 10px #ccc;
  width: 500px;
  padding: 20px;
  text-align: center;
}

.car-card img {
  width: 100%;
  height: auto;
  border-radius: 8px;
}

.car-card h2 {
  margin: 15px 0 10px;
  color: #333;
}

.car-card p {
  color: #666;
  margin-bottom: 15px;
}

.car-card button {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 15px;
  font-size: 16px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.car-card a {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 20px;
  font-size: 16px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.car-card button:hover {
  background-color: #0056b3;
}

            .details {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease;
      text-align: left;
      width: 100%;
    }

    .details.open {
      max-height: 300px;
      margin-top: 10px;
    }


    .car-card{
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 4px 10px rgba(142, 128, 128, 0.1);
    padding: 10px;
    transition: transform 0.4s ease;
    
}

.car-card:hover{
    transform: scale(1.05);
}

.car-card img{
    width: 100%;
    height: auto;
    max-width: 250px;
}

  </style>



</head>
<body>
  <header>
    <h1>ร้านขายรถ CarTeen</h1>
  </header>


  <section class="shop">
    <div class="car-card">
      <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQxFU0l_ctMYR-eLUVtKUFryXNA1UO3kf4viA&s" alt="รถ 1">"
      <h2>รถยนต์รุ่น A</h2>
      <p>ราคา: 5,000,000 บาท</p>
      <button class="add">ซื้อเลย</button>
      <div class="details">
        <p><strong>Nissan GT-R 2023</strong></p>
        <p>เครื่องยนต์ V6 ขนาด 3.8 ลิตร Twin-Turbo</p>
        <p>แรงม้า 565 แรงม้า</p>
        <p>ระบบขับเคลื่อน 4 ล้อ (AWD)</p>
        <p>เกียร์อัตโนมัติ 6 สปีดแบบ Dual-clutch</p>
        <center>
        <a href="pay.html">ยืนยันการสั่งซื้อ</a>
        </center>
    </div>
  </div>

  



  </section>

  <script>
    document.addEventListener("DOMContentLoaded", function () {
    const buttons = document.querySelectorAll(".add");

    buttons.forEach((btn) => {
      btn.addEventListener("click", function () {
        const details = btn.nextElementSibling;
        const isOpen = details.classList.toggle("open");

        btn.textContent = isOpen ? "ยกเลิกการสั่งซื้อ" : "ซื้อเลย";

        if (isOpen) {
          details.scrollIntoView({ behavior: "smooth", block: "start" });
        }
      });
    });
  });
  </script>
</body>
</html>






xforce
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ร้านขายรถ CarShop</title>
  <style>
*{
margin: 0;
padding: 0;
box-sizing: border-box;
font-family: 'Arial', sans-serif;
}

body {
  background-color: #f4f4f4;
  padding: 20px;
}

header {
  text-align: center;
  padding: 20px 0;
  background: linear-gradient(to right, rgb(242, 208, 208), rgb(239, 184, 198), rgb(234, 150, 164));
  color: white;
  margin-bottom: 30px;
  box-shadow: 0 5px 15px rgb(12, 12, 12);
  border-radius: 5px;
}

.shop {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

.car-card {
  background: white;
  border-radius: 10px;
  box-shadow: 0 0 10px #ccc;
  width: 500px;
  padding: 20px;
  text-align: center;
}

.car-card img {
  width: 100%;
  height: auto;
  border-radius: 8px;
}

.car-card h2 {
  margin: 15px 0 10px;
  color: #333;
}

.car-card p {
  color: #666;
  margin-bottom: 15px;
}

.car-card button {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 15px;
  font-size: 16px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.car-card a {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 20px;
  font-size: 16px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.car-card button:hover {
  background-color: #0056b3;
}

            .details {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease;
      text-align: left;
      width: 100%;
    }

    .details.open {
      max-height: 300px;
      margin-top: 10px;
    }


    .car-card{
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 4px 10px rgba(142, 128, 128, 0.1);
    padding: 10px;
    transition: transform 0.4s ease;
    
}

.car-card:hover{
    transform: scale(1.05);
}

.car-card img{
    width: 100%;
    height: auto;
    max-width: 250px;
}

  </style>



</head>
<body>
  <header>
    <h1>ร้านขายรถ CarTeen</h1>
  </header>


    <section class="shop">
    <div class="car-card">
      <img src="https://cdn.wheel-size.com/automobile/body/mitsubishi-xforce-2023-2024-1696833197.1568532.jpg" alt="รถ 4">"
      <h2>รถยนต์รุ่น B</h2>
      <p>ราคา: 3,000,000 บาท</p>
      <button class="add">ซื้อเลย</button>
      <div class="details">
<p><strong>Mitsubishi XForce 2023</strong></p>
<p>เครื่องยนต์ 1.5 ลิตร DOHC MIVEC</p>
<p>แรงม้า 105 แรงม้า</p>
<p>เกียร์อัตโนมัติ CVT</p>
<p>หน้าจอคู่ 12.3 นิ้ว + ระบบเสียง Yamaha</p>
        <center>
        <a href="pay.html">ยืนยันการสั่งซื้อ</a>
        </center>
    </div>
  </div>

  



  </section>

  <script>
    document.addEventListener("DOMContentLoaded", function () {
    const buttons = document.querySelectorAll(".add");

    buttons.forEach((btn) => {
      btn.addEventListener("click", function () {
        const details = btn.nextElementSibling;
        const isOpen = details.classList.toggle("open");

        btn.textContent = isOpen ? "ยกเลิกการสั่งซื้อ" : "ซื้อเลย";

        if (isOpen) {
          details.scrollIntoView({ behavior: "smooth", block: "start" });
        }
      });
    });
  });
  </script>
</body>
</html>








scross
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ร้านขายรถ CarShop</title>
  <style>
*{
margin: 0;
padding: 0;
box-sizing: border-box;
font-family: 'Arial', sans-serif;
}

body {
  background-color: #f4f4f4;
  padding: 20px;
}

header {
  text-align: center;
  padding: 20px 0;
  background: linear-gradient(to right, rgb(242, 208, 208), rgb(239, 184, 198), rgb(234, 150, 164));
  color: white;
  margin-bottom: 30px;
  box-shadow: 0 5px 15px rgb(12, 12, 12);
  border-radius: 5px;
}

.shop {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

.car-card {
  background: white;
  border-radius: 10px;
  box-shadow: 0 0 10px #ccc;
  width: 500px;
  padding: 20px;
  text-align: center;
}

.car-card img {
  width: 100%;
  height: auto;
  border-radius: 8px;
}

.car-card h2 {
  margin: 15px 0 10px;
  color: #333;
}

.car-card p {
  color: #666;
  margin-bottom: 15px;
}

.car-card button {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 15px;
  font-size: 16px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.car-card a {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 20px;
  font-size: 16px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.car-card button:hover {
  background-color: #0056b3;
}

            .details {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease;
      text-align: left;
      width: 100%;
    }

    .details.open {
      max-height: 300px;
      margin-top: 10px;
    }


    .car-card{
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 4px 10px rgba(142, 128, 128, 0.1);
    padding: 10px;
    transition: transform 0.4s ease;
    
}

.car-card:hover{
    transform: scale(1.05);
}

.car-card img{
    width: 100%;
    height: auto;
    max-width: 250px;
}

  </style>



</head>
<body>
  <header>
    <h1>ร้านขายรถ CarTeen</h1>
  </header>


    <section class="shop">
    <div class="car-card">
      <img src="https://www.headlightmag.com/hlmwp/wp-content/uploads/2021/11/Headlightmag_News_Suzuki_S-Cross_04.jpg" alt="รถ 3">"
      <h2>รถยนต์รุ่น B</h2>
      <p>ราคา: 6,000,000 บาท</p>
      <button class="add">ซื้อเลย</button>
      <div class="details">
<p><strong>2023 Suzuki S-Cross 8</strong></p>
<p>เครื่องยนต์ 1.4 ลิตร Boosterjet Mild Hybrid</p>
<p>แรงม้า 129 แรงม้า</p>
<p>ระบบขับเคลื่อน ALLGRIP 4WD</p>
<p>หน้าจอสัมผัส 9 นิ้ว พร้อม Apple CarPlay</p>
        <center>
        <a href="pay.html">ยืนยันการสั่งซื้อ</a>
        </center>
    </div>
  </div>

  



  </section>

  <script>
    document.addEventListener("DOMContentLoaded", function () {
    const buttons = document.querySelectorAll(".add");

    buttons.forEach((btn) => {
      btn.addEventListener("click", function () {
        const details = btn.nextElementSibling;
        const isOpen = details.classList.toggle("open");

        btn.textContent = isOpen ? "ยกเลิกการสั่งซื้อ" : "ซื้อเลย";

        if (isOpen) {
          details.scrollIntoView({ behavior: "smooth", block: "start" });
        }
      });
    });
  });
  </script>
</body>
</html>






civic
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ร้านขายรถ CarShop</title>
  <style>
*{
margin: 0;
padding: 0;
box-sizing: border-box;
font-family: 'Arial', sans-serif;
}

body {
  background-color: #f4f4f4;
  padding: 20px;
}

header {
  text-align: center;
  padding: 20px 0;
  background: linear-gradient(to right, rgb(242, 208, 208), rgb(239, 184, 198), rgb(234, 150, 164));
  color: white;
  margin-bottom: 30px;
  box-shadow: 0 5px 15px rgb(12, 12, 12);
  border-radius: 5px;
}

.shop {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

.car-card {
  background: white;
  border-radius: 10px;
  box-shadow: 0 0 10px #ccc;
  width: 500px;
  padding: 20px;
  text-align: center;
}

.car-card img {
  width: 100%;
  height: auto;
  border-radius: 8px;
}

.car-card h2 {
  margin: 15px 0 10px;
  color: #333;
}

.car-card p {
  color: #666;
  margin-bottom: 15px;
}

.car-card button {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 15px;
  font-size: 16px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.car-card a {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 20px;
  font-size: 16px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.car-card button:hover {
  background-color: #0056b3;
}

            .details {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease;
      text-align: left;
      width: 100%;
    }

    .details.open {
      max-height: 300px;
      margin-top: 10px;
    }


    .car-card{
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 4px 10px rgba(142, 128, 128, 0.1);
    padding: 10px;
    transition: transform 0.4s ease;
    
}

.car-card:hover{
    transform: scale(1.05);
}

.car-card img{
    width: 100%;
    height: auto;
    max-width: 250px;
}

  </style>



</head>
<body>
  <header>
    <h1>ร้านขายรถ CarTeen</h1>
  </header>


<section class="shop">
    <div class="car-card">
      <img src="https://www.kitsadagoodcar.com/news/wp-content/uploads/2022/07/57e1b3c8-honda-civic-type-r-2023-1280-03.jpg" alt="รถ 2">"
      <h2>รถยนต์รุ่น B</h2>
      <p>ราคา: 5,500,000 บาท</p>
      <button class="add">ซื้อเลย</button>
      <div class="details">
<p><strong>Honda Civic 2023</strong></p>
<p>เครื่องยนต์ 1.5 ลิตร VTEC Turbo</p>
<p>แรงม้าสูงสุด 178 แรงม้า</p>
<p>เกียร์อัตโนมัติ CVT</p>
<p>ระบบ Honda SENSING</p>
        <center>
        <a href="pay.html">ยืนยันการสั่งซื้อ</a>
        </center>
    </div>
  </div>

  



  </section>

  <script>
    document.addEventListener("DOMContentLoaded", function () {
    const buttons = document.querySelectorAll(".add");

    buttons.forEach((btn) => {
      btn.addEventListener("click", function () {
        const details = btn.nextElementSibling;
        const isOpen = details.classList.toggle("open");

        btn.textContent = isOpen ? "ยกเลิกการสั่งซื้อ" : "ซื้อเลย";

        if (isOpen) {
          details.scrollIntoView({ behavior: "smooth", block: "start" });
        }
      });
    });
  });
  </script>
</body>
</html>






about
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>about</title>

    <link rel="stylesheet" href="about.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Kanit:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&family=Open+Sans:ital,wght@0,300..800;1,300..800&display=swap" rel="stylesheet">


<style>
    body{
    background: linear-gradient(to right, wheat, white);
}

h1{
    margin: 0;
    font-family: Arial,sans-serif;
    display: inline;
    border: none;
    border-radius: 12px;
    box-shadow: 0 10px 20px rgb(12, 12, 12);

}



.text-item{
    font-family: "Kanit", sans-serif;
    font-size: 20px;
}

.text-align{
    font-family: "Kanit", sans-serif;
    position: absolute;
    left: 750px;
    font-size: 20px;
}

h4{
    font-family: "Kanit", sans-serif;
    text-align: center;
    position: absolute;
    top: 800px;
    left: 600px;
    border: none;
    border-radius: 5px;
    box-shadow: 0 5px 5px rgb(12, 12, 12);
}

.number{
    font-family: Arial,sans-serif;
    position: relative;
    top: 750px;
    left: 900px;
}

.sidebar {
    width: 200px;
    height: 100vh;
    background-color: #2c3e50;
    display: flex;
    flex-direction: column;
    padding-top: 20px;
    position: absolute;
    left: -10px;
    top: -10px; 
}

.tab{
    padding: 15px 20px;
    color: white;
    text-decoration: none;
    font-size: 18px;
    border-bottom: 1px solid #34495e;
    transition: background 0.3s;
}

.tab:hover{
    background-color: #34495e;
    cursor: pointer;
}

div{
    
}
</style>


</head>
<body>
    <center ><h1>about me</h1></center>
    <br>
  <center class="text-item"> <span>
       ยินดีต้อนรับสู่ [ชื่อเว็บไซต์ของคุณ] – แพลตฟอร์มออนไลน์สำหรับการซื้อ-ขายรถยนต์ที่คุณวางใจได้!
       <br>
       เราคือทีมงานผู้เชี่ยวชาญด้านยานยนต์ ที่มุ่งมั่นให้บริการอย่างโปร่งใส รวดเร็ว และปลอดภัย ไม่ว่าคุณกำลังมองหารถยนต์
       <br>
       ใหม่เอี่ยมหรือรถมือสองสภาพดี เรามีตัวเลือกมากมายให้คุณเลือก พร้อมข้อมูลครบถ้วนและภาพถ่ายชัดเจน
    </span></center>

    <ul class="text-align">
        <li>รถยนต์ใหม่และมือสองจากผู้ขายที่ผ่านการตรวจสอบแล้ว</li>
        <li>การเปรียบเทียบราคารถเพื่อช่วยให้คุณตัดสินใจได้ง่าย</li>
        <li>ระบบค้นหารถตามงบประมาณ รุ่น หรือยี่ห้อที่คุณต้องการ</li>
        <li>บริการให้คำปรึกษาและสนับสนุนลูกค้าโดยทีมงานมืออาชีพ</li>
    </ul>
    <br>
    
        <h4>
            contact 061-1931
            <br>
            เราหวังว่าจะได้เป็นส่วนหนึ่งในการช่วยคุณค้นหารถยนต์ในฝัน และมอบประสบการณ์การซื้อขายที่ดีที่สุดให้กับคุณ
        </h4>

        
 

    

    <div class="sidebar">
        <a class="tab" href="index.html">หน้าแรก</a>
        <a class="tab" href="#">หมวดหมู๋</a>
        <a class="tab" href="#">เกี่ยวกับเรา</a>
        <a class="tab" href="#">ติดต่อ</a>
    </div>
</body>
</html>

