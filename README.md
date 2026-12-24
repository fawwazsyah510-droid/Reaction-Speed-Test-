<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Reaction Speed Test</title>
    <style>
        body, html{
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        #firstPage{
             background-color: blue;
            font-family: Arial, sans-serif;
            min-height: 100vh;
            width: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            cursor: pointer;
            margin: 0;
            padding: 0;
            box-sizing: border-box;

        }
        #secondPage{
            background-color: red;
            font-family: Arial, sans-serif;
            min-height: 100vh;
            width: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            cursor: pointer;
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        #tooEarlyPage{
            font-family: Arial, sans-serif;
            min-height: 100vh;
            width: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            cursor: pointer;
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        #thirdPage{
             background-color: green;
            font-family: Arial, sans-serif;
            min-height: 100vh;
            width: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            cursor: pointer;
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }        
        .styleFirstPage{
            background-color: white;
            border-radius: 20px;
            padding: 25px 45px;
            margin-bottom: 20px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
            
        }
        .outerFirstPage{
            margin-top: 20px;
            align-items: center;
        }
        button{
            background-color: blue;
            min-height: 100vh;
        }
        .page{
             background-color: cyan;
            font-family: Arial, sans-serif;
            display: flex;
            min-height: 100vh;
            width: 100%;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            cursor: pointer;
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        .result-box {
            background-color: white;
            border-radius: 20px;
            padding: 25px 45px;
            margin-bottom: 20px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
        }

        .result-box h3 {
            color: black;
            margin: 0 0 10px 0;
        }

        .result-box h1 {
            color: green;
            margin: 0;
        }
    </style>
</head>
<body>
    <body>
    <div id="firstPage">
        <div class="styleFirstPage" id="page1">
            <h1 style="color: black;">Reaction Speed Test</h1>
            <h3 style="color: orangered;">Let's see how fast reaction you are.
            </h3>     
        </div>
        <div>
            <h4 class="outerFirstPage" style="color: lightgreen;">Press anywhere to get started!</h4>
        </div>
    </div> 

    <div id="secondPage" style="display: none;">
        <h3 style="color: white;">Just wait, it just takes a moment</h3>
    </div>

    <div class="tooSoonPage" id="tooEarlyPage" style="background-color: lightblue; display: none;"><h1 style="color: white;">
        Too early!
    </h1>
    <h3 style="color: whitesmoke">Press anywhere to get restarted.</h3>
    </div>

    <div id="thirdPage" style="display: none;">
        <h1 style="color: white;">CLICK NOW!</h1>
    </div>
    <div id="resultPage" class="page" style="display: none;">
        <div class="result-box">
            <h3>Your reaction time is:</h3>
            <h1 id="reactionTimeText">0 ms</h1>
             <h4 id="littleNote"></h4>
        </div>
    </div>
    <script>
            const firstPage = document.getElementById('firstPage')
            const secondPage = document.getElementById('secondPage')
            const tooEarlyPage = document.getElementById('tooEarlyPage')
            const thirdPage = document.getElementById('thirdPage')
            const resultPage = document.getElementById('resultPage')
            const reactionTimeText = document.getElementById('reactionTimeText')
            const littleNote = document.getElementById('littleNote')
            let startTime = 0;
            let timerId = null;
        firstPage.addEventListener('click', function () {
            firstPage.style.display = "none"
            secondPage.style.display = "flex"

            timerId = setTimeout(() => {
                secondPage.style.display = "none"
                thirdPage.style.display = "flex"
                startTime = performance.now()
            }, 4000);
        });
        secondPage.addEventListener('click', function () {
            secondPage.style.display = "none";
            tooEarlyPage.style.display = "flex";
        });
        tooEarlyPage.addEventListener('click', function () {
            tooEarlyPage.style.display = "none";
            firstPage.style.display = "flex"
        });
        thirdPage.addEventListener('click', function () {
          const endTime = performance.now()
          const reactionTime = Math.round(endTime - startTime);

          thirdPage.style.display = "none"
          resultPage.style.display = "flex"
          reactionTimeText.textContent = reactionTime + " ms"
          if (reactionTime > 450){
            littleNote.textContent = "Seriously?";
          } else if (reactionTime > 350 ){
            littleNote.textContent = "Kinda slow"
          } else if (reactionTime > 300){
            littleNote.textContent = "Not bad"
          } else if (reactionTime > 250){
            littleNote.textContent = "Pretty fast"
          } else if (reactionTime > 200){
            littleNote.textContent = "That was fast"
          } else if (reactionTime > 100) {
            littleNote.textContent = "Excellent"
          } else {
            littleNote.textContent = "That's impossible. Screenshot this reaction time, and send it to me. I've a present to be given."
          }
        });
        resultPage.addEventListener('click', function (){
            resultPage.style.display = "none"
            firstPage.style.display = "flex"
        });
    </script>
</body>
</html>