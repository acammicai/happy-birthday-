<div align="center">

# 🎉 SYSTEM BIRTHDAY PROTOCOL ACTIVATED 🎉

<h2>Sporting Queen Detected 👑🔥</h2>

<p>Main Character Energy: MAX LEVEL</p>
<p>Chaos Mode: ENABLED</p>

</div>

---

<!-- 
SECRET MESSAGE (only smart people inspect this 👀)

Name Encoded in Base64:
U0hFUkVBTExZSVNDT09M

Decode it if you're curious 😌
-->

---

## 🎂 Click Below (Trust The Process)

<button onclick="startParty()" style="padding:10px 20px; font-size:18px; border-radius:15px; border:none; background:hotpink; color:white; cursor:pointer;">
Start Birthday Mode 🎊
</button>

<canvas id="confetti"></canvas>

<audio id="music" loop>
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<script>
function startParty() {
    document.getElementById("music").play();
    launchConfetti();
    alert("HAPPY BIRTHDAY YOU SPORTING LEGEND 👑🔥");
}

function launchConfetti() {
    const canvas = document.getElementById("confetti");
    const ctx = canvas.getContext("2d");
    canvas.width = window.innerWidth;
    canvas.height = 300;

    let pieces = [];
    for (let i = 0; i < 150; i++) {
        pieces.push({
            x: Math.random() * canvas.width,
            y: Math.random() * canvas.height,
            size: Math.random() * 10,
            speed: Math.random() * 3 + 2
        });
    }

    function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = "pink";
        pieces.forEach(p => {
            ctx.fillRect(p.x, p.y, p.size, p.size);
            p.y += p.speed;
            if (p.y > canvas.height) p.y = 0;
        });
        requestAnimationFrame(draw);
    }

    draw();
}
</script>
