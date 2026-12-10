<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Chess AI Assistant</title>
<style>
body {
  background:#171717;
  color:white;
  font-family:Arial;
  text-align:center;
  padding:20px;
}
h1 { color:#f0c040; }
#board {
  display:grid;
  grid-template-columns:repeat(8,1fr);
  width:min(90vw,400px);
  margin:20px auto;
  border:3px solid white;
}
.cell {
  aspect-ratio:1;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:clamp(22px,8vw,42px);
}
.light { background:#eee; }
.dark { background:#769656; }
button {
  padding:12px 20px;
  margin:8px;
  font-size:16px;
}
#status { margin:15px; }
</style>
</head>
<body>
<h1>♟ Chess AI Assistant</h1>
<p>Шахмат доскаси</p>
<div id="board"></div>
<div id="status">Доска тайёр</div>
<button onclick="newGame()">Янги ўйин</button>

<script>
const start = [
"♜","♞","♝","♛","♚","♝","♞","♜",
"♟","♟","♟","♟","♟","♟","♟","♟",
"","","","","","","","",
"","","","","","","","",
"","","","","","","","",
"","","","","","","","",
"♙","♙","♙","♙","♙","♙","♙","♙",
"♖","♘","♗","♕","♔","♗","♘","♖"
];
function draw() {
 const board=document.getElementById("board");
 board.innerHTML="";
 start.forEach((p,i)=>{
  const cell=document.createElement("div");
  cell.className="cell "+((Math.floor(i/8)+i%8)%2?"dark":"light");
  cell.textContent=p;
  board.appendChild(cell);
 });
}
function newGame() {
 draw();
 document.getElementById("status").textContent="Янги ўйин бошланди";
}
draw();
</script>
</body>
</html>
