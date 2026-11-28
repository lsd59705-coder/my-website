
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>التقاط صورة بالكاميرا</title>
<style>
body {
  font-family: Arial;
  text-align: center;
  padding: 20px;
  background: #f2f2f2;
}
button {
  padding: 12px 25px;
  margin: 10px;
  border: 0;
  border-radius: 8px;
  background: #16834a;
  color: white;
  font-size: 18px;
}
video, canvas {
  width: 100%;
  max-width: 350px;
  border-radius: 12px;
  margin-top: 15px;
}
</style>
</head>
<body>

<h2>📸 التقاط صورة</h2>
<p>اضغط على الزر لفتح الكاميرا والتقاط صورتك بنفسك.</p>

<button onclick="openCamera()">فتح الكاميرا</button>
<br>

<video id="video" autoplay playsinline></video>
<br>

<button onclick="takePhoto()">التقاط الصورة</button>

<canvas id="canvas"></canvas>
<br>

<a id="download" style="display:none">تحميل الصورة</a>

<script>
const video = document.getElementById("video");
const canvas = document.getElementById("canvas");

async function openCamera() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: "user" }
    });
    video.srcObject = stream;
  } catch (error) {
    alert("يرجى السماح باستخدام الكاميرا.");
  }
}

function takePhoto() {
  if (!video.srcObject) {
    alert("افتح الكاميرا أولاً");
    return;
  }

  canvas.width = video.videoWidth;
  canvas.height = video.videoHeight;
  canvas.getContext("2d").drawImage(video, 0, 0);

  const link = document.getElementById("download");
  link.href = canvas.toDataURL("image/png");
  link.download = "my-photo.png";
  link.style.display = "inline-block";
  link.textContent = "تحميل الصورة";
}
</script>

</body>
</html>
