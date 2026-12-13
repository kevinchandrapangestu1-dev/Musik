<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Web Project Saya</title>
  <style>
    /* Gaya tombol musik melayang di pojok kanan bawah */
    .music-btn {
      position: fixed;
      bottom: 20px;
      right: 20px;
      padding: 12px 18px;
      background-color: #1f2937;
      color: #ffffff;
      border: none;
      border-radius: 50px;
      font-size: 14px;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
    }
    .music-btn:hover {
      background-color: #374151;
    }
  </style>
</head>
<body>

  <!-- Konten utama website Anda di sini -->
  <h1>Selamat Datang</h1>

  <!-- Elemen audio tersembunyi (tanpa atribut 'controls') -->
  <audio id="bgMusic" src="pujaningsih.mp3" loop preload="auto"></audio>

  <!-- Tombol kontrol Play / Pause -->
  <button id="toggleMusic" class="music-btn" onclick="toggleAudio()">
    ▶ Putar Musik
  </button>

  <script>
    const audio = document.getElementById('bgMusic');
    const btn = document.getElementById('toggleMusic');

    function toggleAudio() {
      if (audio.paused) {
        audio.play();
        btn.textContent = '⏸ Jeda Musik';
      } else {
        audio.pause();
        btn.textContent = '▶ Putar Musik';
      }
    }
  </script>

</body>
</html>
