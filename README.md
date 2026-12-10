<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Chess AI</title>
<style>
body {
  background:#171717;
  color:white;
  text-align:center;
  font-family:Arial;
}
#board {
  display:grid;
  grid-template-columns:repeat(8,1fr);
  width:min(94vw,400px);
  margin:20px auto;
}
.cell {
  aspect-ratio:1;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:clamp(25px,8vw,42px);
}
.light {background:#eee;color:black}
.dark {background:#769656;color:white}
.selected {outline:4px solid yellow}
</style>
</head>
<body>
<h2>♟ Chess AI Assistant</h2>
<div id="board"></div>
<p id="status">Оқ фигуралар навбати</p>
<button onclick="resetGame()">Янги ўйин</button>
<script>
const initial=[
"♜","♞","♝","♛","♚","♝","♞","♜",
"♟","♟","♟","♟","♟","♟","♟","♟",
"","","","","","","","",
"","","","","","","","",
"","","","","","","","",
"","","","","","","","",
"♙","♙","♙","♙","♙","♙","♙","♙",
"♖","♘","♗","♕","♔","♗","♘","♖"
];
let pieces=[...initial];
let selected=-1;
let whiteTurn=true;

function draw(){
 const board=document.getElementById("board");
 board.innerHTML="";
 pieces.forEach((p,i)=>{
  const cell=document.createElement("div");
  cell.className="cell "+((Math.floor(i/8)+i%8)%2?"dark":"light");
  if(i===selected) cell.classList.add("selected");
  cell.textContent=p;
  cell.onclick=()=>move(i);
  board.appendChild(cell);
 });
}
function move(i){
 if(selected===-1){
  if(!pieces[i]) return;
  selected=i;
 }else{
  if(i===selected){selected=-1;draw();return;}
  pieces[i]=pieces[selected];
  pieces[selected]="";
  selected=-1;
  whiteTurn=!whiteTurn;
  document.getElementById("status").textContent=
  whiteTurn?"Оқ фигуралар навбати":"Қора фигуралар навбати";
 }
 draw();
}
function resetGame(){
 pieces=[...initial];
 selected=-1;
 whiteTurn=true;
 document.getElementById("status").textContent="Оқ фигуралар навбати";
 draw();
}
draw();
</script>
</body>
</html>
