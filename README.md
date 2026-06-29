<Cafe Josefina html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Café Josefina | FREE Wifi</title>
    <style>
        /* Basic page styling */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
   
        }
        /* Header section banner */
        header {
            background-color: #4C553A;
            color: white;
            width: 100%;
            text-align: center;
            padding: 20px 0;
            box-shadow: 0 6px 8px rgba(0,0,0,0.1);
        }
        /* Grid container for portal cards */
        .portal-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 35px;
            max-width: 1400px;
            width: 90%;
            margin-top: 40px;
            padding: 20px;
        }
        /* Individual clickable portal link tiles */
        .portal-card {
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            text-align: center;
            padding: 30px 20px;
            transition: transform 0.2s, box-shadow 0.2s;
            text-decoration: none;
            color: #333;
        }
        /* Hover effects for interactive feel */
        .portal-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.15);
            background-color: #ebf5fb;
        }
        .portal-card h3 {
            margin: 10px 0 5px 0;
            color: #2980b9;
        }
        .portal-card p {
            font-size: 14px;
            color: #7f8c8d;
            margin: 0;
        }
    </style>
</head>

<head>
    <style>
        body {
            /* Path to your image file or a web URL */
            background-image: url('https://scontent.fmnl9-3.fna.fbcdn.net/v/t39.30808-6/474473147_919794233666544_5672724068572334011_n.jpg?stp=dst-jpg_tt6&cstp=mx2048x1536&ctp=s2048x1536&_nc_cat=100&ccb=1-7&_nc_sid=833d8c&_nc_ohc=loEaEueuiX8Q7kNvwGg5DJP&_nc_oc=Adqv8UKX5ZAP6s_gzUQiY2k2iMXVKeu5iYgXgDGDNvUqavwiHJW-_1br7ZMyTyyh9Ec&_nc_zt=23&_nc_ht=scontent.fmnl9-3.fna&_nc_gid=dFGS_rdPBc0uq0pRdtimHg&_nc_ss=7b289&oh=00_Af8eOirneoqh3DJU9KKOJtkgtFpRVHuDEl9o7_PdSDN4jw&oe=6A3C1DFE'); 
            
            /* Prevents the image from repeating like a grid */
            background-repeat: no-repeat; 
            
            /* Makes the image stretch or shrink to cover the entire viewport */
            background-size: cover; 
            
            /* Centers the image perfectly on the screen */
            background-position: center; 
            
            /* Keeps the background scroll in place while scrolling */
            background-attachment: scrolling; 

        }
    </style>
</head>

<body>

    <header>
        <h1>Welcome Café Josefina | Free Wifi</h1>
        <p>Kastelo Verde</p>
    </header>

       <div class="portal-grid">
        
        <a href="https://share.google/IPbNV6xdtQNCAbo3l" target="_blank" class="portal-card">
            <h3>Café Josefina</h3>
            <p>Access Café Josefina Facebook Page</p>
        </a>

        <a href="https://www.facebook.com/KasteloVerdeEventsPlace/" target="_blank" class="portal-card">
            <h3>La Fina Grand Hall & Emerald Hall</h3>
            <p>Explore Kastelo Verde</p>
        </a>

        <a href="https://www.facebook.com/cafejosefina.cateringandevents/" target="_blank" class="portal-card">
            <h3>Café Josefina Catering & Events</h3>
            <p>Check Menu</p>
        </a>

	 <a href="https://www.facebook.com/cafejosefina.cateringandevents/" target="_blank" class="portal-card">
            <h3>Café Josefina Catering & Events</h3>
            <p>Check Menu</p>
        </a>


    </div>

</head>

<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Click to Zoom Image Grid</title>
  <style>
    /* Reset & Base Styles */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      font-family: Arial, sans-serif;
      background-color: #f4f4f4;
      padding: 20px;
    }
   
    /* Responsive CSS Grid Container */
    .image-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 15px;
      max-width: 1200px;
      margin: 0 auto;
    }

    /* Individual Grid Items */
    .grid-item {
      overflow: hidden;
      border-radius: 8px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      cursor: pointer;
      aspect-ratio: 1 / 1; /* Makes the grid items perfectly square */
    }

    /* Thumbnail Images */
    .grid-item img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.3s ease;
    }

    /* Slight zoom effect on hover to indicate clickability */
    .grid-item:hover img {
      transform: scale(1.05);
    }

    /* Zoom Overlay (Hidden by Default) */
    .lightbox-overlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0, 0, 0, 0.9);
      display: flex;
      justify-content: center;
      align-items: center;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s ease;
      z-index: 1000;
    }

    /* Active state to display overlay */
    .lightbox-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* Zoomed Image Style */
    .lightbox-overlay img {
      max-width: 90%;
      max-height: 90%;
      border-radius: 4px;
      transform: scale(0.8);
      transition: transform 0.3s ease;
    }

    /* Zoom in the image smoothly when overlay opens */
    .lightbox-overlay.active img {
      transform: scale(1);
    }

    /* Close Button (X) */
    .close-btn {
      position: absolute;
      top: 20px;
      right: 30px;
      color: #fff;
      font-size: 40px;
      font-weight: bold;
      cursor: pointer;
      user-select: none;
    }
  </style>
</head>
<body>

  <!-- Picture Grid -->
  <div class="image-grid">
    <div class="grid-item">
      <img src="https://scontent.fmnl9-3.fna.fbcdn.net/v/t39.30808-6/474278015_921306573515310_7746253034044408894_n.jpg?stp=dst-jpg_tt6&cstp=mx2048x1152&ctp=s2048x1152&_nc_cat=102&ccb=1-7&_nc_sid=cc71e4&_nc_ohc=qmzMt_0l-DUQ7kNvwFIpdot&_nc_oc=Ado9pt6gpc4GY5gtDHFiijuDmOgjuRh4cOvfTqUMnKgPaZjlf5CshvHos5n3oaUGxNc&_nc_zt=23&_nc_ht=scontent.fmnl9-3.fna&_nc_gid=XJRwrzIaW52lkROflsin2Q&_nc_ss=7b289&oh=00_Af-bfByWLPCgz7zKwFXncJrND2llzNxyHRnxaGO4DIF4vw&oe=6A43BD78" alt="Gallery Image 1">
    </div>
    <div class="grid-item">
      <img src="https://scontent.fmnl9-5.fna.fbcdn.net/v/t39.30808-6/616843529_1194492419530972_870350826519728961_n.jpg?stp=dst-jpg_tt6&cstp=mx1440x960&ctp=s1440x960&_nc_cat=109&ccb=1-7&_nc_sid=833d8c&_nc_ohc=pqvhb0l2AgAQ7kNvwFF04fu&_nc_oc=AdqeTqduLLjNGNVCjnvK6ca8dYjzfsK27WACC0xcoLPfkSkOe5FnTRAiuVaBmZIc6Ow&_nc_zt=23&_nc_ht=scontent.fmnl9-5.fna&_nc_gid=8TBqdNKQ1GqY__qJaUdJfQ&_nc_ss=7b289&oh=00_Af8D6NN04wd8LcH-rl_EeS6-GJFe3wdRUay9pNfQgDDlKA&oe=6A43DA4B" alt="Gallery Image 2">
    </div>
    <div class="grid-item">
      <img src="https://scontent.fmnl9-2.fna.fbcdn.net/v/t39.30808-6/587350031_1391258815695319_5582218251644397990_n.jpg?stp=dst-jpg_tt6&cstp=mx2048x1536&ctp=s2048x1536&_nc_cat=101&ccb=1-7&_nc_sid=833d8c&_nc_ohc=sohCv64q2m0Q7kNvwHKgjsq&_nc_oc=AdohEwyzNlF8DtazXSH5BxXGDZ5wqUPRQyiz5942y1l_U6bsdl1zJe1TR18B46LcTjE&_nc_zt=23&_nc_ht=scontent.fmnl9-2.fna&_nc_gid=pwn22aqtLGGjLUz9QYIcJA&_nc_ss=7b289&oh=00_Af8Oljq_dX4f6hunx4SP-iv_awfrCkizvce_2BFRrgxxbw&oe=6A43D11C" alt="Gallery Image 3">
    </div>
    <div class="grid-item">
      <img src="https://scontent.fmnl9-5.fna.fbcdn.net/v/t39.30808-6/477803187_933055422341341_7277091677681554806_n.jpg?stp=dst-jpg_tt6&cstp=mx1365x2048&ctp=s1365x2048&_nc_cat=109&ccb=1-7&_nc_sid=833d8c&_nc_ohc=tHrCDGC6SW0Q7kNvwGS5J1_&_nc_oc=AdpgKgXX39zA-kGYoV25nvUWN_N1ejubxDeb2Tk08aaYwLuzW_TeGLJnYifAzrvJjqE&_nc_zt=23&_nc_ht=scontent.fmnl9-5.fna&_nc_gid=vWowGkJNyfPkyhXGeaVjeQ&_nc_ss=7b289&oh=00_Af-ir7-V99DFbioCsA1qpWn52_FHQ3j51kYi2v4V8L5cMg&oe=6A43E2EB" alt="Gallery Image 4">
    </div>
    <div class="grid-item">
      <img src="https://scontent.fmnl9-2.fna.fbcdn.net/v/t39.30808-6/705194272_1291355286511351_2245349802618544565_n.jpg?stp=dst-jpg_tt6&cstp=mx1440x960&ctp=s1440x960&_nc_cat=101&ccb=1-7&_nc_sid=833d8c&_nc_ohc=2frNpjz3uosQ7kNvwF3MrIB&_nc_oc=AdoOSN7ZQ-RwoUkY1lAceeJ6hp0P1msh1DIkF69luw1nrBqiTtE27W10duq6on5ZbOI&_nc_zt=23&_nc_ht=scontent.fmnl9-2.fna&_nc_gid=Ty33uREMMWobVXZj1-7zfQ&_nc_ss=7b289&oh=00_Af-ygRBTFcvfMD6Egs-uKVRRoFq8WIwvCt6D8Vaxo1-6Fg&oe=6A43AB41" alt="Gallery Image 5">
    </div>
    <div class="grid-item">
      <img src="https://scontent.fmnl9-1.fna.fbcdn.net/v/t39.30808-6/688773993_1277389897907890_7799516614188596335_n.jpg?stp=dst-jpg_tt6&cstp=mx1080x1350&ctp=s1080x1350&_nc_cat=108&ccb=1-7&_nc_sid=833d8c&_nc_ohc=HK6LVYyzVz8Q7kNvwGmhSLC&_nc_oc=Adr6z-pQvIGUOh_AUd5-CLC_nlvDtZk23Yqwg-ARwB6LdTyP8fxXJgW9KWA_JfZ-2xo&_nc_zt=23&_nc_ht=scontent.fmnl9-1.fna&_nc_gid=o-Y5hWdt5SGX6lQJse6_fw&_nc_ss=7b289&oh=00_Af84JeZnZRseeTUwUQ4jwJke26rr_jFD_29Ore8mjdKAiw&oe=6A43D5EB" alt="Gallery Image 6">
    </div>

<div class="grid-item">
      <img src="https://scontent.fmnl9-7.fna.fbcdn.net/v/t39.99422-6/727243767_1550484669964493_8307570101092464985_n.png?stp=dst-jpg_tt6&cstp=mx1080x1351&ctp=s1080x1351&_nc_cat=104&ccb=1-7&_nc_sid=833d8c&_nc_ohc=ij--pF66PMQQ7kNvwEhSd9k&_nc_oc=AdrGwmA_5SmRY9nd45mdQ3u4yXrky--cfHo56SFc-fD8pjSmZBqIqJ3lDROTl0Y2JAo&_nc_zt=14&_nc_ht=scontent.fmnl9-7.fna&_nc_gid=_35jtarUWldgidC_W8xBlg&_nc_ss=7b289&oh=00_Af_-BG7S0vbnVSTBIUN0WhvcN7E7VOEzFFXPzo9jX_zpYg&oe=6A43BCC3" alt="Gallery Image 7">

<div class="grid-item">
      <img src="https://picsum.photos" alt="Gallery Image 8">
    </div>

    </div>

  </div>

  <!-- Zoom Lighbox Overlay -->
  <div class="lightbox-overlay" id="lightbox">
    <span class="close-btn" id="closeBtn">&times;</span>
    <img id="lightboxImg" src="" alt="Zoomed View">
  </div>

  <script>
    // Get relevant DOM elements
    const gridItems = document.querySelectorAll('.grid-item img');
    const lightbox = document.getElementById('lightbox');
    const lightboxImg = document.getElementById('lightboxImg');
    const closeBtn = document.getElementById('closeBtn');

    // Open lightbox and set image source on click
    gridItems.forEach(img => {
      img.addEventListener('click', () => {
        lightboxImg.src = img.src;
        lightbox.classList.add('active');
      });
    });

    // Close lightbox when clicking the 'X' button
    closeBtn.addEventListener('click', () => {
      lightbox.classList.remove('active');
    });

    // Close lightbox when clicking anywhere on the dark background
    lightbox.addEventListener('click', (e) => {
      if (e.target === lightbox) {
        lightbox.classList.remove('active');
      }
    });
  </script>

</body>
</html>


</body>
</html>
