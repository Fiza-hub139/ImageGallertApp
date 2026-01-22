
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Gallery App</title>
    <!-- <link rel="stylesheet" href="style.css"> -->

  </head>
  <body>
    <h2>Image Gallery App</h2>

    <!-- Gallery Section -->
    <div class="gallery">
      <img src="/src/ (1).jpg" onclick="openImage(this)" height="90%"/>
      <img src="src/ (2).jpg" onclick="openImage(this)" />
      <img src="/src/1 (3).jpg" onclick="openImage(this)" />
      <img src="/src/ (5).jpg" onclick="openImage(this)" />
      <img src="/src/ (6).jpg" onclick="openImage(this)"  height="90%"/>
      <img src="/src/ (7).jpg" onclick="openImage(this)" height="90%"/>
      <img src="/src/ (1).jpg" onclick="openImage(this)" height="90%"/>
      <img src="src/ (2).jpg" onclick="openImage(this)" />
      <img src="/src/1 (3).jpg" onclick="openImage(this)" />
      <img src="/src/ (5).jpg" onclick="openImage(this)" />
      <img src="/src/ (6).jpg" onclick="openImage(this)"  height="90%"/>
      <img src="/src/ (7).jpg" onclick="openImage(this)" height="90%"/>
      <img src="/src/ (1).jpg" onclick="openImage(this)" height="90%"/>
      <img src="src/ (2).jpg" onclick="openImage(this)" />
      <img src="/src/1 (3).jpg" onclick="openImage(this)" />
      <img src="/src/ (5).jpg" onclick="openImage(this)" />
      <img src="/src/ (6).jpg" onclick="openImage(this)"  height="90%"/>
      <img src="/src/ (7).jpg" onclick="openImage(this)" height="90%"/>

    </div>

    <!-- Popup / Modal -->
    <div id="modal">
      <span class="close" onclick="closeImage()">&times;</span>
      <img id="modalImg" />
    </div>

    <script>
      function openImage(img) {
        document.getElementById("modal").style.display = "block";
        document.getElementById("modalImg").src = img.src;
      }

      function closeImage() {
        document.getElementById("modal").style.display = "none";
      }
    </script>
  </body>
</html>
