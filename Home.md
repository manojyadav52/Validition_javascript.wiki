Welcome to the Validition_javascript wiki!


//HTML Code here......


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>we are learning React js</title>
    <link rel="stylesheet" href="index.css">
</head>
<body>
    <div class="wrapper">
        <h2>Contact us</h2>
        <div id="err_message"></div>
        <form action="" id="myform" onsubmit="return hello()">
        <div class="inputfield">
            <input type="text" placeholder="Ente your name" id="name">
        </div>

        <div class="inputfield">
            <input type="text" placeholder="Ente your subject" id="subject">
        </div>

        <div class="inputfield">
            <input type="text" placeholder="Ente your email" id="email">
        </div>

        <div class="inputfield">
            <textarea placeholder="Enter your message" id="message"></textarea>
        </div>

        <div class="btn">
            <input type="submit" value="Registration">
        </div>
        </form>

    </div>

    <script src="index.js"></script>
    
</body>
</html>


//css code here



*{
    padding: 0;
    margin: 0;
    box-sizing: border-box;
    outline: none;
}
body{
    background-color: grey;
}
.wrapper{
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%,-50%);
    max-width: 350px;
    width: 100%;
    background-color: azure;
    border-radius: 5px;
    box-shadow: 4px 4px 2px rgb(170, 170 ,270);

}
.wrapper h2{
    text-align: center;
    margin-bottom: 20px;
    text-transform: uppercase;
    letter-spacing: 3px;
    color: blueviolet;
}
.wrapper .inputfield input[type="text"], .wrapper textarea{
    border: 1px solid rgb(241, 241, 195);
    width: 100%;
    padding: 10px;
}
.wrapper textarea{
    resize: none;
    height: 80px;
}
.wrapper .btn input[type="submit"]
{
    border: 0px;
    margin-top: 15px;
    padding: 10px;
    text-align: center;
    width: 100%;
    background-color: yellow;
    color: rgb(17, 115, 17);
    text-transform: uppercase;
    letter-spacing: 5px;
    font-weight: bold;
    border-radius: 27px;
    cursor: pointer;

}
#err_message{
    margin-bottom: 20px;
    background-color: rgb(205, 26, 26);
    padding: 0px;
    text-align: center;
    font-size: 14px;
    color: yellow;
}


//js code here



function hello(){
    var name=document.getElementById("name").value;
    var subject=document.getElementById("subject").value;
    var email=document.getElementById("email").value;
    var message=document.getElementById("message").value;
    var err_message=document.getElementById("err_message");

    err_message.style.padding="10px";

    var text;

    if(name=="")
    {
        text="*Enter your name";
        err_message.innerHTML=text;
        return false;
    }
    if(name.length<5)
    {
        text="*char must be 5";
        err_message.innerHTML=text;
        return false;
    }
    if(name.length>10)
    {
        text="*char must be 10";
        err_message.innerHTML=text;
        return false;
    }
    if(email.indexOf('@')==-1)
    {
        text="*enter valid email id";
        err_message.innerHTML=text;
        return false;
    }
    if(message.length<=100)
    {
        text="* please enter charactor must be 100";
        err_message.innerHTML=text;
        return false;
    }
}
