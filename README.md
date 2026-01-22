
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Gallery App</title>
    <!-- <link rel="stylesheet" href="style.css"> -->
    <style>
      body {
        font-family: Arial, sans-serif;
        text-align: center;
      }

      /* Gallery Grid */
      .gallery {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 1%;
        padding: 20px;
      }

      .gallery img {
        /* height: 10%; */
        width: 90%;
        cursor: pointer;
        border-radius: 8px;
        transition: transform 0.3s;
      }

      .gallery img:hover {
        transform: scale(1.05);
      }

      /* Modal Background */
      #modal {
        display: none;
        position: fixed;
        top: 0;
        left: 0;
        height: 100%;
        width: 100%;
        background: rgba(0, 0, 0, 0.8);
      }

      /* Modal Image */
      #modalImg {
        height: 90vh;
        margin-top: 5%;
        max-width: 80%;
        max-height: 80%;
      }

      /* Close Button */
      .close {
        color: white;
        font-size: 40px;
        position: absolute;
        top: 20px;
        right: 30px;
        cursor: pointer;
      }
    </style>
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
