<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>I Remember Falling Piece by Piece</title>
  <style>
    body {
      background-color: #d4e7ff;
      font-family: 'Georgia', serif;
      line-height: 1.8;
      color: #333;
      padding: 40px;
      max-width: 800px;
      margin: auto;
    }

    h1 {
      text-align: center;
      font-size: 2.5em;
      color: #b83b5e;
      margin-bottom: 30px;
    }

    .refrain {
      font-weight: bold;
      color: #b83b5e;
      display: block;
      margin-top: 20px;
      margin-bottom: 10px;
    }

    .line {
      margin-bottom: 15px;
    }

    .vocab {
      position: relative;
      color: #1e2022;
      cursor: pointer;
      border-bottom: 1px dotted #1e2022;
    }

    .tooltip {
      display: none; /* hidden by default */
      position: relative;
      background-color: #ffe3e3;
      color: #000;
      padding: 10px;
      border-radius: 5px;
      margin-top: 5px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.2);
      width: 250px;
    }

    .vocab.active .tooltip {
      display: block; /* shows tooltip when clicked */
    }

    .video-container {
      text-align: center;
      margin: 40px 0;
    }

    .video-container iframe {
      width: 100%;
      max-width: 560px;
      height: 315px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }

    .tooltip img {
      width: 100%;
      border-radius: 5px;
      margin-top: 5px;
    }
  </style>
</head>
<body>

  <h1>I Remember Falling Piece by Piece</h1>

  <div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/vGJTaP6anOU"
      title="Can't Help Falling in Love by Elvis Presley"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen>
    </iframe>
    <p style="font-size:0.9em; color:#666;">🎵 Inspired by “Can't Help Falling in Love” by Elvis Presley</p>
  </div>

  <!-- Poem -->
  <span class="refrain">I remember</span>
  <div class="line">the first time my heart 
    <span class="vocab" onclick="toggleTooltip(this)">gave in
      <div class="tooltip">
        <strong>Denotative:</strong> My heart stopped resisting; it yielded.<br>
        <strong>Connotative:</strong> Surrendering to love, opening my heart to vulnerability.<br>
        <img src="https://i.imgur.com/Xj6xZ4r.png" alt="Heart image">
      </div>
    </span>,
  </div>

  <div class="line">how piece by piece, part by part, I 
    <span class="vocab" onclick="toggleTooltip(this)">unraveled
      <div class="tooltip">
        <strong>Denotative:</strong> To come apart gradually, like threads loosening.<br>
        <strong>Connotative:</strong> Emotionally falling apart, losing control in love.<br>
        <img src="https://i.imgur.com/qA3Hg5D.png" alt="Unraveling threads">
      </div>
    </span> within.
  </div>

  <div class="line">The 
    <span class="vocab" onclick="toggleTooltip(this)">world felt lighter
      <div class="tooltip">
        <strong>Denotative:</strong> The environment seemed less heavy.<br>
        <strong>Connotative:</strong> Feeling joy, hope, or relief; life feels brighter after love.<br>
        <img src="https://i.imgur.com/6XUo8Hh.png" alt="Bright sky">
      </div>
    </span>, colors 
    <span class="vocab" onclick="toggleTooltip(this)">brighter than before
      <div class="tooltip">
        <strong>Denotative:</strong> Hues appear more vivid.<br>
        <strong>Connotative:</strong> Life feels more exciting and full of possibility.<br>
        <img src="https://i.imgur.com/BfH1A4v.png" alt="Color explosion">
      </div>
    </span>,
  </div>

  <div class="line">and I kept walking, 
    <span class="vocab" onclick="toggleTooltip(this)">wanting just a little more
      <div class="tooltip">
        <strong>Denotative:</strong> Continuing forward while desiring a small amount.<br>
        <strong>Connotative:</strong> Longing for more love or connection; bittersweet pull of desire.<br>
        <img src="https://i.imgur.com/f7W4Crd.png" alt="Hands reaching out">
      </div>
    </span>.
  </div>

  <span class="refrain">I remember</span>
  <div class="line">the 
    <span class="vocab" onclick="toggleTooltip(this)">shadow
      <div class="tooltip">
        <strong>Denotative:</strong> A dark shape cast by an object blocking light.<br>
        <strong>Connotative:</strong> Fear, doubt, or heartbreak entering unexpectedly.<br>
        <img src="https://i.imgur.com/3PpDkX2.png" alt="Shadow">
      </div>
    </span> that crept in too soon,
  </div>

  <div class="line">the 
    <span class="vocab" onclick="toggleTooltip(this)">silence
      <div class="tooltip">
        <strong>Denotative:</strong> The absence of sound.<br>
        <strong>Connotative:</strong> Emotional emptiness after love fades.<br>
        <img src="https://i.imgur.com/Fy5mvRa.png" alt="Silent night">
      </div>
    </span> that hit like the 
    <span class="vocab" onclick="toggleTooltip(this)">waning of the moon
      <div class="tooltip">
        <strong>Denotative:</strong> The moon decreasing in visible size.<br>
        <strong>Connotative:</strong> Gradual fading of hope or love.<br>
        <img src="https://i.imgur.com/tbZ9uQp.png" alt="Waning moon">
      </div>
    </span>.
  </div>

  <div class="line">Even in the ache, I 
    <span class="vocab" onclick="toggleTooltip(this)">cradle that memory close
      <div class="tooltip">
        <strong>Denotative:</strong> Hold the memory gently.<br>
        <strong>Connotative:</strong> Protecting a fragile feeling, savoring nostalgia.<br>
        <img src="https://i.imgur.com/xtxwq1G.png" alt="Cradled hands">
      </div>
    </span>,
  </div>

  <div class="line">and I remember the 
    <span class="vocab" onclick="toggleTooltip(this)">warmth, soft and endless
      <div class="tooltip">
        <strong>Denotative:</strong> Physical warmth that has no limit.<br>
        <strong>Connotative:</strong> Lingering comfort, love, and eternal nostalgia.<br>
        <img src="https://i.imgur.com/Hh9wOZp.png" alt="Warm glow">
      </div>
    </span>.
  </div>

  <script>
    function toggleTooltip(element) {
      element.classList.toggle("active");
    }
  </script>

</body>
</html>
