<!DOCTYPE html><html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>LoopFeed</title>
  <style>
    body { margin:0; background:black; overflow:hidden; }
    video { width:100vw; height:100vh; object-fit:cover; }
    #counter { position:fixed; top:10px; left:10px; color:white; font-size:16px; }
    input { position:fixed; bottom:10px; left:10px; }
  </style>
</head>
<body><div id="counter">0</div>
<input type="file" id="upload" accept="video/*">
<video id="player" autoplay loop></video><script>
let videos = [];
let myVideo = null;
let index = 0;
let count = 0;
let repeatEvery = 5;

const player = document.getElementById('player');
const counter = document.getElementById('counter');

document.getElementById('upload').onchange = e => {
  myVideo = URL.createObjectURL(e.target.files[0]);
  alert('تم حفظ الفيديو الخاص بك');
};

// فيديوهات افتراضية (ضع روابط)
videos.push('https://www.w3schools.com/html/mov_bbb.mp4');

function nextVideo() {
  count++;
  counter.innerText = count;

  if (myVideo && count % repeatEvery === 0) {
    player.src = myVideo;
  } else {
    player.src = videos[index % videos.length];
    index++;
  }
  player.play();
}

let startY = 0;
document.addEventListener('touchstart', e => startY = e.touches[0].clientY);
document.addEventListener('touchend', e => {
  let endY = e.changedTouches[0].clientY;
  if (startY - endY > 50) nextVideo();
});

nextVideo();
</script></body>
</html># sshohh9-wq.github.io
