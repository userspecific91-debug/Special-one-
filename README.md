# Special-one-
Happy birthday my darling I hope always stand on with me as a friend or girl friend.i love you dhana 🥰😘
<!DOCTYPE html>
<html>
<head>
<title>I Love You</title>

<style>

body{
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    font-family:Arial;
    background:linear-gradient(135deg,#ff9a9e,#fad0c4,#fbc2eb,#a18cd1);
}

h1{
    font-size:50px;
    color:white;
    text-shadow:2px 2px 10px red;
}

.buttons{
    margin-top:40px;
}

button{
    font-size:22px;
    padding:12px 25px;
    margin:10px;
    border:none;
    border-radius:30px;
    cursor:pointer;
}

#yes{
    background:#ff4d6d;
    color:white;
}

#no{
    background:#444;
    color:white;
    position:absolute;
}

</style>
</head>

<body>

<h1>Will You Be Mine? ❤️</h1>

<div class="buttons">
<button id="yes" onclick="love()">Yes ❤️</button>
<button id="no" onmouseover="move()">No 😢</button>
</div>

<script>

function love(){
    alert("Yay! I Love You ❤️🌸");
}

function move(){
    var x = Math.random()*window.innerWidth;
    var y = Math.random()*window.innerHeight;

    var btn = document.getElementById("no");
    btn.style.left = x + "px";
    btn.style.top = y + "px";
}

</script>

</body>
</html>
