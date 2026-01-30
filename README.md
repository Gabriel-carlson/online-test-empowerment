
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Stop Strand Discrimination Test</title>

<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}
body{
    margin:0;
    background:#000;
    color:#fff;
    text-align:center;
    overflow:hidden;
}
canvas{
    position:fixed;
    top:0;left:0;
    z-index:-1;
}

/* SECTIONS */
#intro,#outro{
    position:fixed;
    width:100%;
    height:100%;
    background:rgba(0,0,0,.85);
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    animation:fadeIn 1.5s;
}
#main{display:none;padding:20px}

h1{font-size:2.3em}
p{opacity:.8}

.question-box{
    background:rgba(20,20,20,.9);
    padding:25px;
    border-radius:12px;
    max-width:520px;
    margin:auto;
    animation:pop .5s;
}

button{
    width:100%;
    padding:12px;
    margin:10px 0;
    border:none;
    border-radius:6px;
    background:#fff;
    color:#000;
    font-weight:bold;
    cursor:pointer;
    transition:.3s;
}
button:hover{
    background:#ccc;
    transform:scale(1.05);
}

#disclaimer{
    font-size:.75em;
    opacity:.6;
    margin-top:15px;
}

/* ANIMATIONS */
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
@keyframes pop{from{transform:scale(.9)}to{transform:scale(1)}}
</style>
</head>

<body>

<canvas id="bg"></canvas>

<!-- INTRO -->
<div id="intro">
    <h1>STOP STRAND DISCRIMINATION TEST</h1>
    <p>All Senior High School strands are equal and valuable
    this formal assessment aims to promote respect, fairness, and equality among students.</p>
    <button onclick="startTest()">Start Test</button>
</div>

<!-- MAIN -->
<div id="main">
    <div class="question-box">
        <h2 id="question"></h2>
        <div id="answers"></div>
    </div>
    <div id="disclaimer">
        This online test is for educational purposes only.  
        It does not harm, insult, or discriminate against any strand.
    </div>
</div>

<!-- OUTRO -->
<div id="outro" style="display:none">
    <h1>ASSESSMENT COMPLETED</h1>
    <p id="scoreText"></p>
    <p>Respect every strand, everyone has a purpose
    always remember your strand does not define your value, <br>
    every student deserves equal respect.</p>
    <button onclick="restartTest()">Restart Test</button>
</div>

<script>
/* QUESTIONS: STOP STRAND DISCRIMINATION (1–10) */
const questions=[
{q:"What does strand discrimination mean?",a:["Respecting strands","Judging students by strand","Choosing a strand","Studying hard"],c:1},
{q:"Which statement is TRUE?",a:["Some strands are useless","Only one strand is smart","All strands have value","TVL is easy"],c:2},
{q:"Why should we respect all strands?",a:["They are equal","They have different skills","They contribute to society","All of the above"],c:3},
{q:"Which action shows strand discrimination?",a:["Encouraging others","Helping classmates","Mocking another strand","Listening respectfully"],c:2},
{q:"TVL students are best described as?",a:["Lazy","Skill-based learners","Failures","Not academic"],c:1},
{q:"STEM, HUMSS, ABM, and TVL are?",a:["Competitions","Equal SHS strands","Ranks","Labels"],c:1},
{q:"Respecting other strands builds?",a:["Conflict","Unity","Hate","Fear"],c:1},
{q:"A student's success depends on?",a:["Strand only","Teacher only","Effort and passion","Luck"],c:2},
{q:"Discriminating strands can cause?",a:["Confidence","Motivation","Division","Success"],c:2},
{q:"Best way to stop strand discrimination?",a:["Ignore it","Fight","Educate and respect","Laugh"],c:2}
];

let index=0, score=0;

function startTest(){
    intro.style.display="none";
    main.style.display="block";
    loadQ();
}

function loadQ(){
    if(index>=questions.length) return endTest();
    question.innerText=`${index+1}. ${questions[index].q}`;
    answers.innerHTML="";
    questions[index].a.forEach((txt,i)=>{
        let b=document.createElement("button");
        b.innerText=txt;
        b.onclick=()=>{
            if(i===questions[index].c) score++;
            index++;
            loadQ();
        };
        answers.appendChild(b);
    });
}

function endTest(){
    main.style.display="none";
    outro.style.display="flex";
    scoreText.innerText=`Your Score: ${score} / ${questions.length}`;
}

function restartTest(){
    index=0; score=0;
    outro.style.display="none";
    intro.style.display="flex";
}

/* COOL MOVING DOTS BACKGROUND */
const canvas=document.getElementById("bg");
const ctx=canvas.getContext("2d");
function resize(){canvas.width=innerWidth;canvas.height=innerHeight}
resize(); onresize=resize;

let dots=[];
for(let i=0;i<70;i++){
    dots.push({
        x:Math.random()*canvas.width,
        y:Math.random()*canvas.height,
        dx:(Math.random()-.5),
        dy:(Math.random()-.5)
    });
}

function animate(){
    ctx.clearRect(0,0,canvas.width,canvas.height);
    dots.forEach(d=>{
        d.x+=d.dx; d.y+=d.dy;
        if(d.x<0||d.x>canvas.width) d.dx*=-1;
        if(d.y<0||d.y>canvas.height) d.dy*=-1;

        ctx.fillStyle="#fff";
        ctx.beginPath();
        ctx.arc(d.x,d.y,2,0,Math.PI*2);
        ctx.fill();

        dots.forEach(o=>{
            let dist=Math.hypot(d.x-o.x,d.y-o.y);
            if(dist<120){
                ctx.strokeStyle="rgba(255,255,255,0.1)";
                ctx.beginPath();
                ctx.moveTo(d.x,d.y);
                ctx.lineTo(o.x,o.y);
                ctx.stroke();
            }
        });
    });
    requestAnimationFrame(animate);
}
animate();
</script>

</body>
</html>
