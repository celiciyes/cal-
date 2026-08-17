# cal-
calculate
!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>calculator</title>
    <style>
        .calc{
            width: 300px;
           
            background-color: rgb(80, 74, 74);
            border-radius: 15px;
            padding: 15px;
        }
        body{
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }
        .dis{
            width:280px;
            height: 40px;
            background-color: black;
            color: blanchedalmond;
            font-size: 30px;
        }
        .but{
             display: grid;
            grid-template-columns: repeat(3, 1fr);
        gap: 10px;
        margin: 10px;
        }
        button{
            padding: 20px;
            border-radius: 10px;
            background-color: rgb(121, 124, 123);
            font-size: 16px;
            color: white;
            transition: all 0.5s;
        }
        .ac{
            grid-column: span 2;
            background-color: rgb(67, 26, 172);
        }
        .equal{
            grid-column: span 3;
            background-color: blueviolet;
        }
        button:hover{
            transform: scale(1.2);
            background-color: black;
            box-shadow: 0 0 10px rgb(255, 255, 255);

        }
    </style>
</head>
<body>
    <div class="calc">
 <div id="display" class="dis"></div>
 <div class="but">
<button CLASS="ac">AC</button>
<button>DEL</button>
<button onclick="clickK('1')">1</button>
<button onclick="clickK('2')">2</button>
<button onclick="clickK('3')">3</button>
<button onclick="clickK('4')">4</button>
<button onclick="clickK('5')">5</button>
<button onclick="clickK('6')">6</button>
<button onclick="clickK('7')">7</button>
<button onclick="clickK('8')">8</button>
<button onclick="clickK('9')">9</button>
<button onclick="clickK('0')">0</button>
<button onclick="TEMP2()">C TO F</button>
<button onclick="clickK('-')">F TO C</button>
<button onclick="TEMP1()">C TO K</button>
<button onclick="clickK('/')">K TO C</button>
<button onclick="clickK('.')">.</button>
<button class="equal" onclick="equ()">F TO K</button>
<button onclick="clickK('/')">K TO F</button>




 </div>






    </div>
    <script>

        function clickK(value) {
   
      document.getElementById("display").textContent += value;
    }
    function equ(){
         document.getElementById("display").textContent =

      eval(document.getElementById("display").textContent);
    }
    function TEMP1(){
        let a=Number(document.getElementById("display").textContent);
        document.getElementById("display").textContent=eval(a+273)+ "in Kalvin"
        
    }
    function TEMP2(){
        let a=Number(document.getElementById("display").textContent);
        document.getElementById("display").textContent=
        eval(a*(9/5)+32)+ "in degree farheniet"
    }
    </script>
</body>
</html>