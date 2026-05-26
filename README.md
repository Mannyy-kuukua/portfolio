# portfolio
index.html
style.css
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Portfolio</title>
  <link rel="stylesheet" href="style.css"/>
</head>

<body>

<div class="container">

  <div class="socials">
    <a href="#">LinkedIn</a>
    <a href="#">Email</a>
    <a href="#">GitHub</a>
  </div>

  <div class="text-section">
    <h1>Manasia<br>Dankwah</h1>

    <h3>Data Analyst</h3>

    <p>
      Passionate about data analysis, automation,
      and transforming raw data into actionable insights.
    </p>

    <button>Contact Me</button>
  </div>

  <div class="image-section">
    <img src="profile.jpg" alt="Profile Photo">
  </div>

</div>

</body>
</html>

body{
  margin:0;
  padding:0;
  font-family:Arial, sans-serif;
  background:#f1f1f1;
}

.container{
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  gap:60px;
}

.socials{
  display:flex;
  flex-direction:column;
  gap:20px;
}

.socials a{
  text-decoration:none;
  color:#9fbdb7;
  font-weight:bold;
}

.text-section h1{
  font-size:60px;
  margin:0;
  color:#222;
}

.text-section h3{
  color:#666;
}

.text-section p{
  max-width:350px;
  color:#555;
  line-height:1.5;
}

button{
  padding:12px 24px;
  border:none;
  background:#b9d3cc;
  border-radius:8px;
  cursor:pointer;
  font-weight:bold;
}

.image-section img{
  width:300px;
  border-radius:50%;
  background:#b9d3cc;
  padding:20px;
}
