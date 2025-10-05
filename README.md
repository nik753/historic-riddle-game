<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Historic Riddle Challenge</title>
<style>
    body {
        font-family: 'Georgia', serif;
        background: url('https://i.imgur.com/9bZ9kZk.jpg') no-repeat center center fixed;
        background-size: cover;
        color: #fff;
        text-align: center;
        padding: 50px;
    }
    .container {
        background: rgba(0,0,0,0.7);
        padding: 30px;
        border-radius: 15px;
        max-width: 600px;
        margin: auto;
    }
    input[type=text] {
        padding: 10px;
        font-size: 16px;
        border-radius: 5px;
        border: none;
        margin-top: 15px;
        width: 80%;
    }
    button {
        padding: 10px 20px;
        font-size: 16px;
        margin-top: 15px;
        border-radius: 5px;
        border: none;
        cursor: pointer;
        background-color: #8b4513;
        color: #fff;
    }
    .hint {
        margin-top: 10px;
        color: #ffd700;
    }
    .level {
        margin-top: 20px;
        font-size: 18px;
        font-weight: bold;
    }
</style>
</head>
<body>
<div class="container">
    <h1>Historic Riddle Challenge 🏺</h1>
    <p id="riddle">Loading...</p>
    <input type="text" id="answer" placeholder="Type your answer here">
    <br>
    <button onclick="checkAnswer()">Submit</button>
    <p class="hint" id="hint"></p>
    <p class="level" id="level">Level: 1</p>
</div>

<script>
const riddles = [
    {q: "I have cities, but no houses; forests, but no trees; and rivers, but no water. What am I?", a: "map"},
    {q: "I speak without a mouth and hear without ears. I have nobody, but I come alive with wind. What am I?", a: "echo"},
    {q: "The more you take, the more you leave behind. What am I?", a: "footsteps"},
    {q: "I am not alive, but I grow; I don’t have lungs, but I need air; I don’t have a mouth, but water kills me. What am I?", a: "fire"},
    {q: "I am the beginning of eternity, the end of time and space, the beginning of every end, and the end of every place. What am I?", a: "e"}
];

let level = 0;

function loadRiddle() {
    document.getElementById('riddle').innerText = riddles[level].q;
    document.getElementById('answer').value = '';
    document.getElementById('hint').innerText = '';
    document.getElementById('level').innerText = 'Level: ' + (level + 1);
}

function checkAnswer() {
    const userAnswer = document.getElementById('answer').value.toLowerCase().trim();
    if(userAnswer === riddles[level].a) {
        level++;
        if(level < riddles.length){
            alert('Correct! Next riddle...');
            loadRiddle();
        } else {
            alert('🎉 Congratulations! You solved all riddles!');
            level = 0;
            loadRiddle();
        }
    } else {
        document.getElementById('hint').innerText = "Hint: Try thinking historically or logically.";
    }
}

// Load first riddle
loadRiddle();
</script>
</body>
</html>
