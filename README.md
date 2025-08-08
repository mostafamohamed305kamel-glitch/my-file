#<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ARIKA</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background-color: black;
      color: white;
    }

    header {
      background-color: black;
      color: white;
      padding: 20px;
      text-align: center;
      font-size: 2em;
      font-weight: bold;
    }

    section {
      padding: 10px;
    }

    section h2 {
      text-align: left;
      margin-bottom: 15px;
    }

    .image-grid {
      display: flex;
      flex-direction: row;
      overflow-x: auto;
      gap: 10px;
      padding-bottom: 10px;
    }

    .image-grid img {
      height: 150px;
      width: auto;
      border-radius: 5px;
      flex-shrink: 0;
    }

    /* لإخفاء شريط التمرير في بعض المتصفحات */
    .image-grid::-webkit-scrollbar {
      height: 8px;
    }
    .image-grid::-webkit-scrollbar-thumb {
      background: #555;
      border-radius: 4px;
    }
  </style>
</head>
<body>

  <header>ARIKA</header>

 <!-- Loop for 8 sections -->
    <section>
      <h2>Natural</h2>
      <div class="image-grid">
        <img src="https://picsum.photos/300?random=1" alt="">
        <img src="https://picsum.photos/300?random=2" alt="">
        <img src="https://picsum.photos/300?random=3" alt="">
        <img src="https://picsum.photos/300?random=4" alt="">
        <img src="https://picsum.photos/300?random=5" alt="">
        <img src="https://picsum.photos/300?random=6" alt="">
        <img src="https://picsum.photos/300?random=7" alt="">
        <img src="https://picsum.photos/300?random=8" alt="">
        <img src="https://picsum.photos/300?random=9" alt="">
        <img src="https://picsum.photos/300?random=10" alt="">
        <img src="https://picsum.photos/300?random=11" alt="">
        <img src="https://picsum.photos/300?random=12" alt="">
        <img src="https://picsum.photos/300?random=13" alt="">
        <img src="https://picsum.photos/300?random=14" alt="">
        <img src="https://picsum.photos/300?random=15" alt="">
      </div>
    </section>
<!-- Section 1 -->
<section>
  <h2>Love </h2>
  <div class="image-grid">
    <img src="https://picsum.photos/300?random=101" alt="">
    <img src="https://picsum.photos/300?random=102" alt="">
    <img src="https://picsum.photos/300?random=103" alt="">
    <img src="https://picsum.photos/300?random=104" alt="">
    <img src="https://picsum.photos/300?random=105" alt="">
    <img src="https://picsum.photos/300?random=106" alt="">
    <img src="https://picsum.photos/300?random=107" alt="">
    <img src="https://picsum.photos/300?random=108" alt="">
    <img src="https://picsum.photos/300?random=109" alt="">
    <img src="https://picsum.photos/300?random=110" alt="">
    <img src="https://picsum.photos/300?random=111" alt="">
    <img src="https://picsum.photos/300?random=112" alt="">
    <img src="https://picsum.photos/300?random=113" alt="">
    <img src="https://picsum.photos/300?random=114" alt="">
    <img src="https://picsum.photos/300?random=115" alt="">
  </div>
</section>

<!-- Section 2 -->
<section>
  <h2>Animals</h2>
  <div class="image-grid">
    <img src="https://picsum.photos/300?random=201" alt="">
    <img src="https://picsum.photos/300?random=202" alt="">
    <img src="https://picsum.photos/300?random=203" alt="">
    <img src="https://picsum.photos/300?random=204" alt="">
    <img src="https://picsum.photos/300?random=205" alt="">
    <img src="https://picsum.photos/300?random=206" alt="">
    <img src="https://picsum.photos/300?random=207" alt="">
    <img src="https://picsum.photos/300?random=208" alt="">
    <img src="https://picsum.photos/300?random=209" alt="">
    <img src="https://picsum.photos/300?random=210" alt="">
    <img src="https://picsum.photos/300?random=211" alt="">
    <img src="https://picsum.photos/300?random=212" alt="">
    <img src="https://picsum.photos/300?random=213" alt="">
    <img src="https://picsum.photos/300?random=214" alt="">
    <img src="https://picsum.photos/300?random=215" alt="">
  </div>
</section>

<!-- Section 3 -->
<section>
  <h2>Buildings</h2>
  <div class="image-grid">
    <img src="https://picsum.photos/300?random=301" alt="">
    <img src="https://picsum.photos/300?random=302" alt="">
    <img src="https://picsum.photos/300?random=303" alt="">
    <img src="https://picsum.photos/300?random=304" alt="">
    <img src="https://picsum.photos/300?random=305" alt="">
    <img src="https://picsum.photos/300?random=306" alt="">
    <img src="https://picsum.photos/300?random=307" alt="">
    <img src="https://picsum.photos/300?random=308" alt="">
    <img src="https://picsum.photos/300?random=309" alt="">
    <img src="https://picsum.photos/300?random=310" alt="">
    <img src="https://picsum.photos/300?random=311" alt="">
    <img src="https://picsum.photos/300?random=312" alt="">
    <img src="https://picsum.photos/300?random=313" alt="">
    <img src="https://picsum.photos/300?random=314" alt="">
    <img src="https://picsum.photos/300?random=315" alt="">
  </div>
</section>

<!-- Section 4 -->
<section>
  <h2>Mood</h2>
  <div class="image-grid">
    <img src="https://picsum.photos/300?random=401" alt="">
    <img src="https://picsum.photos/300?random=402" alt="">
    <img src="https://picsum.photos/300?random=403" alt="">
    <img src="https://picsum.photos/300?random=404" alt="">
    <img src="https://picsum.photos/300?random=405" alt="">
    <img src="https://picsum.photos/300?random=406" alt="">
    <img src="https://picsum.photos/300?random=407" alt="">
    <img src="https://picsum.photos/300?random=408" alt="">
    <img src="https://picsum.photos/300?random=409" alt="">
    <img src="https://picsum.photos/300?random=410" alt="">
    <img src="https://picsum.photos/300?random=411" alt="">
    <img src="https://picsum.photos/300?random=412" alt="">
    <img src="https://picsum.photos/300?random=413" alt="">
    <img src="https://picsum.photos/300?random=414" alt="">
    <img src="https://picsum.photos/300?random=415" alt="">
  </div>
</section>

<!-- Section 5 -->
<section>
  <h2>Reality</h2>
  <div class="image-grid">
    <img src="https://picsum.photos/300?random=501" alt="">
    <img src="https://picsum.photos/300?random=502" alt="">
    <img src="https://picsum.photos/300?random=503" alt="">
    <img src="https://picsum.photos/300?random=504" alt="">
    <img src="https://picsum.photos/300?random=505" alt="">
    <img src="https://picsum.photos/300?random=506" alt="">
    <img src="https://picsum.photos/300?random=507" alt="">
    <img src="https://picsum.photos/300?random=508" alt="">
    <img src="https://picsum.photos/300?random=509" alt="">
    <img src="https://picsum.photos/300?random=510" alt="">
    <img src="https://picsum.photos/300?random=511" alt="">
    <img src="https://picsum.photos/300?random=512" alt="">
    <img src="https://picsum.photos/300?random=513" alt="">
    <img src="https://picsum.photos/300?random=514" alt="">
    <img src="https://picsum.photos/300?random=515" alt="">
  </div>
</section>
  <!-- باقي السكاشن نفس الشكل -->
    <footer style="
    text-align: center; 
    padding: 20px; 
    font-size: 1.2em; 
    font-weight: bold; 
    color: #fff; 
    background-color: #111; 
    border-top: 2px solid #444;">
    © 2025 - Made by MOSTAFA AMER
  </footer>

</body>
</html>
