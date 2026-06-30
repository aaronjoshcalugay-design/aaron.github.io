<html lang="en"><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>I have a question... 🥺</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Lato:wght@300;400&display=swap');

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    min-height: 100vh;
    background: #1a0a0f;
    font-family: 'Lato', sans-serif;
    overflow-x: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .petals-container {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 0;
    overflow: hidden;
  }

  .petal {
    position: absolute;
    top: -30px;
    font-size: 20px;
    animation: fall linear infinite;
    opacity: 0.6;
  }

  @keyframes fall {
    0%   { transform: translateY(-30px) rotate(0deg); opacity: 0.7; }
    100% { transform: translateY(110vh) rotate(360deg); opacity: 0; }
  }

  .stars {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 0;
  }

  .star {
    position: absolute;
    width: 2px; height: 2px;
    background: #fff;
    border-radius: 50%;
    animation: twinkle ease-in-out infinite alternate;
  }

  @keyframes twinkle {
    0%   { opacity: 0.1; transform: scale(1); }
    100% { opacity: 0.8; transform: scale(1.5); }
  }

  .page {
    display: none;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    width: 100%;
    padding: 2rem 1rem;
    position: relative;
    z-index: 1;
    text-align: center;
  }

  .page.active { display: flex; }

  .card {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,170,180,0.2);
    border-radius: 24px;
    padding: 2.5rem 2rem;
    max-width: 560px;
    width: 100%;
    backdrop-filter: blur(12px);
    position: relative;
    animation: fadeUp 0.8s ease forwards;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .big-heart {
    font-size: 64px;
    display: block;
    margin-bottom: 1rem;
    animation: heartbeat 1.4s ease-in-out infinite;
  }

  @keyframes heartbeat {
    0%, 100% { transform: scale(1); }
    14%      { transform: scale(1.2); }
    28%      { transform: scale(1); }
    42%      { transform: scale(1.15); }
    56%      { transform: scale(1); }
  }

  h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.6rem, 4vw, 2.2rem);
    color: #f9c8d0;
    margin-bottom: 0.5rem;
    line-height: 1.3;
  }

  h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.3rem, 3vw, 1.8rem);
    color: #f9c8d0;
    margin-bottom: 1rem;
    line-height: 1.4;
  }

  .subtitle {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: 0.95rem;
    color: rgba(249,200,208,0.6);
    margin-bottom: 1.5rem;
    letter-spacing: 0.5px;
  }

  p {
    color: rgba(255,255,255,0.75);
    line-height: 1.85;
    font-size: 0.98rem;
    font-weight: 300;
    margin-bottom: 1rem;
  }

  p strong {
    color: #f9c8d0;
    font-weight: 400;
  }

  .divider {
    display: flex;
    align-items: center;
    gap: 12px;
    margin: 1.2rem 0;
    opacity: 0.4;
  }
  .divider hr { flex: 1; border: none; border-top: 1px solid #f9c8d0; }

  .next-btn {
    margin-top: 1.5rem;
    background: linear-gradient(135deg, #c2185b, #880e4f);
    color: #fff;
    border: none;
    padding: 0.85rem 2.5rem;
    border-radius: 50px;
    font-family: 'Lato', sans-serif;
    font-size: 1rem;
    cursor: pointer;
    letter-spacing: 0.5px;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 4px 20px rgba(194,24,91,0.4);
  }
  .next-btn:hover { transform: translateY(-2px); box-shadow: 0 6px 28px rgba(194,24,91,0.55); }

  .question-text {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.5rem, 4vw, 2rem);
    color: #f9c8d0;
    margin: 1.2rem 0;
  }

  .btn-row {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 1.5rem;
  }

  #yes-btn {
    background: linear-gradient(135deg, #c2185b, #880e4f);
    color: #fff;
    border: none;
    padding: 0.9rem 2.5rem;
    border-radius: 50px;
    font-size: 1.1rem;
    cursor: pointer;
    font-family: 'Lato', sans-serif;
    letter-spacing: 0.5px;
    box-shadow: 0 4px 20px rgba(194,24,91,0.4);
    transition: transform 0.2s, box-shadow 0.2s;
  }
  #yes-btn:hover { transform: translateY(-3px); box-shadow: 0 8px 28px rgba(194,24,91,0.6); }

  #no-btn {
    background: transparent;
    color: rgba(255,255,255,0.5);
    border: 1px solid rgba(255,255,255,0.2);
    padding: 0.9rem 2rem;
    border-radius: 50px;
    font-size: 0.95rem;
    cursor: pointer;
    font-family: 'Lato', sans-serif;
    transition: all 0.2s;
    position: relative;
  }

  .note {
    font-size: 0.78rem;
    color: rgba(255,255,255,0.3);
    margin-top: 1rem;
    font-style: italic;
  }

  .no-excuses {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,170,180,0.15);
    border-radius: 16px;
    padding: 1.2rem 1.5rem;
    margin: 1rem 0;
    text-align: left;
  }
  .no-excuses p { margin: 0; font-size: 0.9rem; }
  .no-excuses p::before { content: '✗  '; color: rgba(255,100,120,0.6); }

  .reason-item {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,170,180,0.12);
    border-radius: 14px;
    padding: 0.9rem 1.1rem;
    margin: 0.6rem 0;
    text-align: left;
    font-size: 0.9rem;
    color: rgba(255,255,255,0.72);
    line-height: 1.6;
  }
  .reason-num {
    font-family: 'Playfair Display', serif;
    font-size: 0.8rem;
    color: rgba(249,200,208,0.5);
    min-width: 22px;
    padding-top: 1px;
  }

  .final-hearts {
    display: flex;
    justify-content: center;
    gap: 12px;
    font-size: 32px;
    margin: 1.2rem 0;
    animation: popIn 0.5s ease;
  }

  @keyframes popIn {
    0%   { transform: scale(0); opacity: 0; }
    70%  { transform: scale(1.2); }
    100% { transform: scale(1); opacity: 1; }
  }

  .confetti {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 0;
  }

  .confetti-piece {
    position: absolute;
    top: -20px;
    width: 8px; height: 8px;
    border-radius: 2px;
    animation: confettiFall linear infinite;
  }

  @keyframes confettiFall {
    0%   { transform: translateY(-20px) rotate(0deg); opacity: 1; }
    100% { transform: translateY(110vh) rotate(720deg); opacity: 0; }
  }

  .glowing-text {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 6vw, 3rem);
    color: #f9c8d0;
    text-shadow: 0 0 30px rgba(249,200,208,0.5);
    margin-bottom: 0.5rem;
  }
</style>
</head>
<body>

<div class="stars" id="stars"><div class="star" style="left: 10.0337vw; top: 67.8129vh; animation-duration: 5.93348s; animation-delay: 1.06157s; height: 2px; width: 2px;"></div><div class="star" style="left: 59.4347vw; top: 39.6669vh; animation-duration: 4.48724s; animation-delay: 1.66399s; height: 2px; width: 2px;"></div><div class="star" style="left: 97.2409vw; top: 30.7178vh; animation-duration: 5.90413s; animation-delay: 1.87324s; height: 2px; width: 2px;"></div><div class="star" style="left: 55.1505vw; top: 62.7618vh; animation-duration: 4.05492s; animation-delay: 0.685716s; height: 3px; width: 3px;"></div><div class="star" style="left: 99.6517vw; top: 12.0627vh; animation-duration: 4.14906s; animation-delay: 1.20673s; height: 2px; width: 2px;"></div><div class="star" style="left: 68.8158vw; top: 84.3365vh; animation-duration: 4.10572s; animation-delay: 0.474314s; height: 2px; width: 2px;"></div><div class="star" style="left: 70.2739vw; top: 83.2142vh; animation-duration: 3.61197s; animation-delay: 2.45035s; height: 2px; width: 2px;"></div><div class="star" style="left: 60.2063vw; top: 95.2577vh; animation-duration: 4.4279s; animation-delay: 2.57178s; height: 2px; width: 2px;"></div><div class="star" style="left: 74.7285vw; top: 88.1589vh; animation-duration: 3.70745s; animation-delay: 1.48392s; height: 2px; width: 2px;"></div><div class="star" style="left: 69.4893vw; top: 43.1581vh; animation-duration: 4.68217s; animation-delay: 0.475845s; height: 3px; width: 3px;"></div><div class="star" style="left: 68.2926vw; top: 66.3065vh; animation-duration: 3.61427s; animation-delay: 1.57465s; height: 2px; width: 2px;"></div><div class="star" style="left: 83.646vw; top: 24.9324vh; animation-duration: 4.28391s; animation-delay: 0.347039s; height: 2px; width: 2px;"></div><div class="star" style="left: 99.8216vw; top: 37.2401vh; animation-duration: 4.17306s; animation-delay: 3.87799s; height: 2px; width: 2px;"></div><div class="star" style="left: 11.4156vw; top: 44.0258vh; animation-duration: 3.39486s; animation-delay: 0.62419s; height: 2px; width: 2px;"></div><div class="star" style="left: 21.6361vw; top: 21.7284vh; animation-duration: 2.84811s; animation-delay: 3.24174s; height: 3px; width: 3px;"></div><div class="star" style="left: 17.7841vw; top: 37.2414vh; animation-duration: 4.016s; animation-delay: 1.85281s; height: 3px; width: 3px;"></div><div class="star" style="left: 25.0636vw; top: 37.0116vh; animation-duration: 3.38191s; animation-delay: 2.32519s; height: 2px; width: 2px;"></div><div class="star" style="left: 46.0088vw; top: 84.8219vh; animation-duration: 4.96765s; animation-delay: 1.15736s; height: 2px; width: 2px;"></div><div class="star" style="left: 35.9039vw; top: 18.9766vh; animation-duration: 2.17513s; animation-delay: 1.46202s; height: 3px; width: 3px;"></div><div class="star" style="left: 25.1989vw; top: 26.1008vh; animation-duration: 4.90731s; animation-delay: 1.44691s; height: 2px; width: 2px;"></div><div class="star" style="left: 74.22vw; top: 85.4046vh; animation-duration: 4.83399s; animation-delay: 3.4414s; height: 2px; width: 2px;"></div><div class="star" style="left: 92.0888vw; top: 16.8391vh; animation-duration: 4.20317s; animation-delay: 3.98425s; height: 2px; width: 2px;"></div><div class="star" style="left: 71.8274vw; top: 77.8839vh; animation-duration: 3.86219s; animation-delay: 1.1232s; height: 2px; width: 2px;"></div><div class="star" style="left: 99.0383vw; top: 43.4178vh; animation-duration: 2.59743s; animation-delay: 3.16715s; height: 2px; width: 2px;"></div><div class="star" style="left: 99.3396vw; top: 84.8607vh; animation-duration: 5.59762s; animation-delay: 1.2979s; height: 2px; width: 2px;"></div><div class="star" style="left: 58.7035vw; top: 95.3427vh; animation-duration: 2.79876s; animation-delay: 2.4284s; height: 3px; width: 3px;"></div><div class="star" style="left: 45.4252vw; top: 53.8697vh; animation-duration: 3.84508s; animation-delay: 3.95202s; height: 2px; width: 2px;"></div><div class="star" style="left: 15.0346vw; top: 79.9132vh; animation-duration: 4.84708s; animation-delay: 0.934136s; height: 3px; width: 3px;"></div><div class="star" style="left: 27.7098vw; top: 26.2772vh; animation-duration: 4.81759s; animation-delay: 1.14335s; height: 2px; width: 2px;"></div><div class="star" style="left: 46.1796vw; top: 21.8344vh; animation-duration: 3.82995s; animation-delay: 3.88877s; height: 2px; width: 2px;"></div><div class="star" style="left: 8.83178vw; top: 19.7978vh; animation-duration: 4.20067s; animation-delay: 0.869293s; height: 3px; width: 3px;"></div><div class="star" style="left: 74.9093vw; top: 92.6202vh; animation-duration: 3.06594s; animation-delay: 2.66153s; height: 3px; width: 3px;"></div><div class="star" style="left: 43.4662vw; top: 59.2181vh; animation-duration: 3.09065s; animation-delay: 1.42632s; height: 2px; width: 2px;"></div><div class="star" style="left: 83.0951vw; top: 54.6083vh; animation-duration: 3.27162s; animation-delay: 0.587709s; height: 3px; width: 3px;"></div><div class="star" style="left: 14.507vw; top: 82.4057vh; animation-duration: 5.51731s; animation-delay: 2.58801s; height: 3px; width: 3px;"></div><div class="star" style="left: 87.8899vw; top: 37.2509vh; animation-duration: 2.51768s; animation-delay: 0.66771s; height: 2px; width: 2px;"></div><div class="star" style="left: 88.9336vw; top: 32.8712vh; animation-duration: 3.71678s; animation-delay: 2.59033s; height: 3px; width: 3px;"></div><div class="star" style="left: 43.9801vw; top: 0.623367vh; animation-duration: 4.74158s; animation-delay: 3.63542s; height: 3px; width: 3px;"></div><div class="star" style="left: 17.6052vw; top: 88.9575vh; animation-duration: 2.33856s; animation-delay: 2.56792s; height: 2px; width: 2px;"></div><div class="star" style="left: 94.8066vw; top: 33.8754vh; animation-duration: 5.49512s; animation-delay: 1.15966s; height: 3px; width: 3px;"></div><div class="star" style="left: 30.5236vw; top: 0.772839vh; animation-duration: 2.77892s; animation-delay: 2.2492s; height: 2px; width: 2px;"></div><div class="star" style="left: 13.2832vw; top: 26.2634vh; animation-duration: 2.66793s; animation-delay: 2.11453s; height: 3px; width: 3px;"></div><div class="star" style="left: 16.7852vw; top: 58.7179vh; animation-duration: 5.55387s; animation-delay: 1.58068s; height: 3px; width: 3px;"></div><div class="star" style="left: 34.7209vw; top: 98.99vh; animation-duration: 4.91984s; animation-delay: 2.29756s; height: 2px; width: 2px;"></div><div class="star" style="left: 91.4406vw; top: 89.446vh; animation-duration: 4.709s; animation-delay: 0.0275356s; height: 3px; width: 3px;"></div><div class="star" style="left: 98.3431vw; top: 71.3004vh; animation-duration: 2.54382s; animation-delay: 1.75142s; height: 2px; width: 2px;"></div><div class="star" style="left: 83.0709vw; top: 76.5942vh; animation-duration: 2.4356s; animation-delay: 0.911267s; height: 3px; width: 3px;"></div><div class="star" style="left: 39.3178vw; top: 53.0474vh; animation-duration: 5.28166s; animation-delay: 3.0507s; height: 2px; width: 2px;"></div><div class="star" style="left: 19.9726vw; top: 28.8957vh; animation-duration: 3.75421s; animation-delay: 2.08406s; height: 3px; width: 3px;"></div><div class="star" style="left: 39.1553vw; top: 88.0715vh; animation-duration: 4.04965s; animation-delay: 2.40486s; height: 2px; width: 2px;"></div><div class="star" style="left: 19.7931vw; top: 81.9212vh; animation-duration: 3.98108s; animation-delay: 1.55469s; height: 3px; width: 3px;"></div><div class="star" style="left: 49.9503vw; top: 84.3074vh; animation-duration: 2.04271s; animation-delay: 3.14669s; height: 2px; width: 2px;"></div><div class="star" style="left: 41.3588vw; top: 81.3924vh; animation-duration: 2.57585s; animation-delay: 0.489208s; height: 2px; width: 2px;"></div><div class="star" style="left: 91.3658vw; top: 64.4804vh; animation-duration: 3.44384s; animation-delay: 0.899989s; height: 2px; width: 2px;"></div><div class="star" style="left: 20.9893vw; top: 15.3795vh; animation-duration: 2.65847s; animation-delay: 0.126868s; height: 2px; width: 2px;"></div><div class="star" style="left: 53.2813vw; top: 84.5821vh; animation-duration: 3.637s; animation-delay: 0.92638s; height: 2px; width: 2px;"></div><div class="star" style="left: 26.9542vw; top: 24.4263vh; animation-duration: 4.20825s; animation-delay: 2.38114s; height: 3px; width: 3px;"></div><div class="star" style="left: 31.0308vw; top: 59.911vh; animation-duration: 3.2663s; animation-delay: 0.565181s; height: 2px; width: 2px;"></div><div class="star" style="left: 91.1149vw; top: 65.3261vh; animation-duration: 3.109s; animation-delay: 2.2623s; height: 2px; width: 2px;"></div><div class="star" style="left: 25.097vw; top: 76.9215vh; animation-duration: 4.21086s; animation-delay: 2.12517s; height: 3px; width: 3px;"></div><div class="star" style="left: 57.3217vw; top: 55.0904vh; animation-duration: 3.46433s; animation-delay: 3.64742s; height: 2px; width: 2px;"></div><div class="star" style="left: 21.5673vw; top: 1.57287vh; animation-duration: 3.88219s; animation-delay: 0.653975s; height: 2px; width: 2px;"></div><div class="star" style="left: 25.6831vw; top: 87.4445vh; animation-duration: 3.04887s; animation-delay: 3.12454s; height: 2px; width: 2px;"></div><div class="star" style="left: 93.8766vw; top: 78.185vh; animation-duration: 2.87161s; animation-delay: 2.91782s; height: 3px; width: 3px;"></div><div class="star" style="left: 54.5816vw; top: 12.8211vh; animation-duration: 2.42532s; animation-delay: 1.29976s; height: 3px; width: 3px;"></div><div class="star" style="left: 41.3015vw; top: 59.4679vh; animation-duration: 3.89933s; animation-delay: 3.3725s; height: 2px; width: 2px;"></div><div class="star" style="left: 95.0291vw; top: 12.9016vh; animation-duration: 2.95877s; animation-delay: 0.535298s; height: 2px; width: 2px;"></div><div class="star" style="left: 37.2109vw; top: 82.9689vh; animation-duration: 3.45913s; animation-delay: 1.67369s; height: 2px; width: 2px;"></div><div class="star" style="left: 55.686vw; top: 15.5374vh; animation-duration: 3.74713s; animation-delay: 2.26099s; height: 2px; width: 2px;"></div><div class="star" style="left: 59.9169vw; top: 83.4427vh; animation-duration: 2.62119s; animation-delay: 1.81564s; height: 3px; width: 3px;"></div><div class="star" style="left: 20.6078vw; top: 56.2586vh; animation-duration: 4.18666s; animation-delay: 1.3427s; height: 3px; width: 3px;"></div><div class="star" style="left: 98.916vw; top: 66.0967vh; animation-duration: 5.07912s; animation-delay: 1.09556s; height: 3px; width: 3px;"></div><div class="star" style="left: 28.2194vw; top: 77.0199vh; animation-duration: 3.95406s; animation-delay: 2.05709s; height: 2px; width: 2px;"></div><div class="star" style="left: 55.2343vw; top: 32.9499vh; animation-duration: 3.47037s; animation-delay: 2.99947s; height: 2px; width: 2px;"></div><div class="star" style="left: 45.1789vw; top: 60.4775vh; animation-duration: 4.53246s; animation-delay: 2.27335s; height: 2px; width: 2px;"></div><div class="star" style="left: 69.2883vw; top: 1.34598vh; animation-duration: 5.11601s; animation-delay: 3.18903s; height: 2px; width: 2px;"></div><div class="star" style="left: 47.0225vw; top: 12.5722vh; animation-duration: 3.05606s; animation-delay: 0.670474s; height: 3px; width: 3px;"></div><div class="star" style="left: 57.9753vw; top: 96.81vh; animation-duration: 4.02115s; animation-delay: 1.44587s; height: 3px; width: 3px;"></div><div class="star" style="left: 83.8393vw; top: 49.9279vh; animation-duration: 5.54134s; animation-delay: 1.03504s; height: 2px; width: 2px;"></div><div class="star" style="left: 68.3362vw; top: 80.8967vh; animation-duration: 5.2412s; animation-delay: 3.31782s; height: 2px; width: 2px;"></div><div class="star" style="left: 50.6099vw; top: 77.4236vh; animation-duration: 2.00896s; animation-delay: 3.41958s; height: 2px; width: 2px;"></div><div class="star" style="left: 45.2828vw; top: 77.5567vh; animation-duration: 5.92929s; animation-delay: 0.690204s; height: 3px; width: 3px;"></div><div class="star" style="left: 69.0121vw; top: 33.0105vh; animation-duration: 3.60299s; animation-delay: 1.23962s; height: 3px; width: 3px;"></div><div class="star" style="left: 68.2598vw; top: 18.1637vh; animation-duration: 2.68749s; animation-delay: 1.2839s; height: 3px; width: 3px;"></div><div class="star" style="left: 18.2593vw; top: 58.7152vh; animation-duration: 4.88425s; animation-delay: 0.559891s; height: 3px; width: 3px;"></div><div class="star" style="left: 97.2553vw; top: 97.829vh; animation-duration: 2.76601s; animation-delay: 1.34836s; height: 3px; width: 3px;"></div><div class="star" style="left: 96.668vw; top: 35.3742vh; animation-duration: 5.55409s; animation-delay: 2.64581s; height: 3px; width: 3px;"></div><div class="star" style="left: 32.9638vw; top: 88.1302vh; animation-duration: 3.31939s; animation-delay: 1.71796s; height: 3px; width: 3px;"></div><div class="star" style="left: 31.9768vw; top: 70.3522vh; animation-duration: 5.37812s; animation-delay: 3.18534s; height: 3px; width: 3px;"></div><div class="star" style="left: 77.1201vw; top: 28.2827vh; animation-duration: 3.34833s; animation-delay: 2.03602s; height: 2px; width: 2px;"></div><div class="star" style="left: 64.8374vw; top: 35.4738vh; animation-duration: 4.38185s; animation-delay: 0.205317s; height: 3px; width: 3px;"></div><div class="star" style="left: 86.2585vw; top: 43.9174vh; animation-duration: 5.7223s; animation-delay: 2.02724s; height: 2px; width: 2px;"></div><div class="star" style="left: 90.3201vw; top: 6.00239vh; animation-duration: 4.56057s; animation-delay: 0.42429s; height: 3px; width: 3px;"></div><div class="star" style="left: 81.2792vw; top: 84.6809vh; animation-duration: 4.94278s; animation-delay: 3.09747s; height: 2px; width: 2px;"></div><div class="star" style="left: 85.0491vw; top: 73.6285vh; animation-duration: 3.81026s; animation-delay: 1.45827s; height: 2px; width: 2px;"></div><div class="star" style="left: 69.0362vw; top: 60.0225vh; animation-duration: 3.78989s; animation-delay: 0.928224s; height: 2px; width: 2px;"></div><div class="star" style="left: 13.7956vw; top: 45.8812vh; animation-duration: 3.34948s; animation-delay: 3.84966s; height: 3px; width: 3px;"></div><div class="star" style="left: 64.7938vw; top: 1.66153vh; animation-duration: 3.1772s; animation-delay: 2.35463s; height: 2px; width: 2px;"></div><div class="star" style="left: 96.1781vw; top: 21.0003vh; animation-duration: 2.62554s; animation-delay: 3.48602s; height: 2px; width: 2px;"></div><div class="star" style="left: 29.0696vw; top: 59.1047vh; animation-duration: 3.93588s; animation-delay: 0.61456s; height: 2px; width: 2px;"></div><div class="star" style="left: 12.7894vw; top: 72.3839vh; animation-duration: 4.91862s; animation-delay: 1.71321s; height: 2px; width: 2px;"></div><div class="star" style="left: 18.4194vw; top: 77.5871vh; animation-duration: 3.38712s; animation-delay: 3.60339s; height: 2px; width: 2px;"></div><div class="star" style="left: 9.56087vw; top: 90.0411vh; animation-duration: 4.63362s; animation-delay: 3.36924s; height: 2px; width: 2px;"></div><div class="star" style="left: 30.8715vw; top: 23.9714vh; animation-duration: 3.36324s; animation-delay: 0.923216s; height: 2px; width: 2px;"></div><div class="star" style="left: 81.0272vw; top: 83.9529vh; animation-duration: 5.67014s; animation-delay: 1.79325s; height: 2px; width: 2px;"></div><div class="star" style="left: 54.6539vw; top: 96.0057vh; animation-duration: 2.49601s; animation-delay: 1.1891s; height: 2px; width: 2px;"></div><div class="star" style="left: 68.7898vw; top: 54.7685vh; animation-duration: 5.58121s; animation-delay: 0.891563s; height: 3px; width: 3px;"></div><div class="star" style="left: 43.3268vw; top: 90.5139vh; animation-duration: 3.48929s; animation-delay: 1.61468s; height: 2px; width: 2px;"></div><div class="star" style="left: 3.49369vw; top: 20.3622vh; animation-duration: 3.66418s; animation-delay: 3.9261s; height: 2px; width: 2px;"></div><div class="star" style="left: 10.6033vw; top: 49.5937vh; animation-duration: 5.54501s; animation-delay: 3.37981s; height: 2px; width: 2px;"></div><div class="star" style="left: 70.0451vw; top: 99.142vh; animation-duration: 3.13075s; animation-delay: 3.95059s; height: 2px; width: 2px;"></div><div class="star" style="left: 63.3836vw; top: 73.3188vh; animation-duration: 2.10738s; animation-delay: 1.8025s; height: 3px; width: 3px;"></div><div class="star" style="left: 70.9248vw; top: 92.8406vh; animation-duration: 4.66646s; animation-delay: 3.44693s; height: 2px; width: 2px;"></div><div class="star" style="left: 46.8758vw; top: 86.3186vh; animation-duration: 2.81492s; animation-delay: 1.638s; height: 2px; width: 2px;"></div><div class="star" style="left: 34.8742vw; top: 70.3825vh; animation-duration: 3.82647s; animation-delay: 3.05171s; height: 3px; width: 3px;"></div><div class="star" style="left: 28.2427vw; top: 62.5337vh; animation-duration: 5.18239s; animation-delay: 2.162s; height: 2px; width: 2px;"></div><div class="star" style="left: 97.559vw; top: 10.9114vh; animation-duration: 5.26148s; animation-delay: 1.957s; height: 2px; width: 2px;"></div><div class="star" style="left: 42.7461vw; top: 4.4131vh; animation-duration: 5.25977s; animation-delay: 1.03834s; height: 2px; width: 2px;"></div><div class="star" style="left: 31.156vw; top: 21.7619vh; animation-duration: 3.26585s; animation-delay: 0.295062s; height: 2px; width: 2px;"></div><div class="star" style="left: 61.9564vw; top: 59.5954vh; animation-duration: 3.60909s; animation-delay: 2.23448s; height: 2px; width: 2px;"></div></div>
<div class="petals-container" id="petals"><div class="petal" style="left: 81.2196vw; font-size: 15.2017px; animation-duration: 13.9041s; animation-delay: -11.2627s;">🌺</div><div class="petal" style="left: 74.7055vw; font-size: 19.1393px; animation-duration: 13.0524s; animation-delay: -8.26026s;">💮</div><div class="petal" style="left: 50.0639vw; font-size: 26.8941px; animation-duration: 10.796s; animation-delay: -2.31575s;">✿</div><div class="petal" style="left: 85.4393vw; font-size: 23.7421px; animation-duration: 14.2815s; animation-delay: -11.1376s;">✿</div><div class="petal" style="left: 65.7948vw; font-size: 19.4989px; animation-duration: 14.5592s; animation-delay: -6.57681s;">🌹</div><div class="petal" style="left: 69.2192vw; font-size: 21.787px; animation-duration: 12.7257s; animation-delay: -3.33995s;">💮</div><div class="petal" style="left: 86.6337vw; font-size: 21.4418px; animation-duration: 18.6388s; animation-delay: -8.57632s;">🌸</div><div class="petal" style="left: 7.88322vw; font-size: 25.0847px; animation-duration: 18.8197s; animation-delay: -7.08804s;">🌺</div><div class="petal" style="left: 60.1913vw; font-size: 14.3908px; animation-duration: 15.8799s; animation-delay: -11.7986s;">🌸</div><div class="petal" style="left: 27.5582vw; font-size: 19.6329px; animation-duration: 12.134s; animation-delay: -8.33158s;">✿</div><div class="petal" style="left: 3.89816vw; font-size: 25.1754px; animation-duration: 10.3577s; animation-delay: -4.11463s;">✿</div><div class="petal" style="left: 99.6198vw; font-size: 16.4629px; animation-duration: 15.6545s; animation-delay: -10.9023s;">🌹</div><div class="petal" style="left: 96.0167vw; font-size: 27.0275px; animation-duration: 9.67762s; animation-delay: -0.468143s;">🌸</div><div class="petal" style="left: 36.9911vw; font-size: 20.4591px; animation-duration: 17.9956s; animation-delay: -8.17115s;">💮</div><div class="petal" style="left: 81.4933vw; font-size: 26.3108px; animation-duration: 8.68476s; animation-delay: -11.6625s;">✿</div><div class="petal" style="left: 74.5394vw; font-size: 27.7016px; animation-duration: 18.6533s; animation-delay: -3.30669s;">💮</div><div class="petal" style="left: 65.8439vw; font-size: 17.2749px; animation-duration: 8.33741s; animation-delay: -0.743368s;">✿</div><div class="petal" style="left: 67.07vw; font-size: 21.481px; animation-duration: 11.5464s; animation-delay: -5.23752s;">💮</div></div>

<!-- PAGE 1: Opening -->
<div class="page active" id="page-1">
  <div class="card">
    <span class="big-heart">💌</span>
    <p class="subtitle">— a letter I've been too scared to send —</p>
    <h1>Hey, you.</h1>
    <div class="divider"><hr>❤<hr></div>
    <p>There's something I've wanted to say for a while now, but every time I try, my heart starts racing, my words get clumsy, and I end up talking about something totally random like the weather or whether hot dogs are sandwiches.</p>
    <p>So I did what any <strong>completely normal, not-at-all-panicking</strong> person would do — I built a whole webpage about it. Very chill. Very calm. Totally not desperate at all.</p>
    <p style="opacity:0.5; font-size:0.85rem; font-style:italic;">(it's a little desperate.)</p>
    <button class="next-btn" onclick="goTo(2)">Okay… I'm listening 🥺</button>
  </div>
</div>

<!-- PAGE 2: The honest confession -->
<div class="page" id="page-2">
  <div class="card">
    <span class="big-heart">🌹</span>
    <h2>Let me be honest with you.</h2>
    <div class="divider"><hr>✦<hr></div>
    <p>I'm not perfect. Like, at all. I know that. And I think you probably know that too — which honestly makes this scarier.</p>
    <p>I get <strong>easily irritated</strong> over small things. I overthink. Sometimes I'll be quiet for no reason, and it has nothing to do with you, but I'll be bad at explaining that. I have rough edges. Lots of them.</p>
    <p>And here's the thing that keeps me up at night — I genuinely don't know if I <strong>deserve</strong> someone as wonderful as you. I ask myself that question more than I'd ever admit out loud. You deserve so much. Somebody steady. Somebody whole.</p>
    <p>But then I think about you, and something in me just… refuses to stay quiet anymore.</p>
    <button class="next-btn" onclick="goTo(3)">Keep going… 🌸</button>
  </div>
</div>

<!-- PAGE 3: Why you anyway -->
<div class="page" id="page-3">
  <div class="card">
    <span class="big-heart">🫀</span>
    <h2>Why you, though?</h2>
    <div class="divider"><hr>✦<hr></div>
    <p>Honestly? I wish I had a more poetic answer. But it's just… you. The way you are. The little things you probably don't even notice about yourself.</p>
    <p>The way you make any room feel like somewhere worth being. The fact that talking to you feels like finally exhaling after holding your breath too long. The way I find myself smiling at my phone like a complete fool and I don't even care.</p>
    <p>You make me want to be less of a mess. <strong>Not because you ask me to</strong> — but because someone like you deserves someone who tries.</p>
    <p>And I really, really want to try.</p>
    <button class="next-btn" onclick="goTo(4)">Okay my heart 😭</button>
  </div>
</div>

<!-- PAGE 4: Funny/romantic reasons page -->
<div class="page" id="page-4">
  <div class="card">
    <span class="big-heart">🫶</span>
    <h2>Also, here's my case.</h2>
    <div class="divider"><hr>✦<hr></div>
    <p>I've been quietly building a list of reasons why this could actually work. Very official. Very scientific. Peer-reviewed by me at 1am.</p>

    <div class="reason-item">
      <span class="reason-num">01</span>
      <span>I will never let you finish a meal alone. I'll eat with you even if I'm already full. That's love.</span>
    </div>
    <div class="reason-item">
      <span class="reason-num">02</span>
      <span>I will be your number one hype man. You look good? I'll say it. You did something brave? I'll brag about it to everyone.</span>
    </div>
    <div class="reason-item">
      <span class="reason-num">03</span>
      <span>I will remember the little things — your favorite food, the things that annoy you, the stuff that makes you light up.</span>
    </div>
    <div class="reason-item">
      <span class="reason-num">04</span>
      <span>I will be annoying sometimes. But I'll be <em>your</em> annoying. And honestly? That's kind of sweet.</span>
    </div>
    <div class="reason-item">
      <span class="reason-num">05</span>
      <span>I already like you more than I like Spiderman. And I <em>really</em> like Spiderman.</span>
    </div>

    <p style="margin-top:1.2rem; font-size:0.88rem; opacity:0.55;">Okay. That's the whole case. The jury is you. No pressure. (A little pressure.) 😅</p>
    <button class="next-btn" onclick="goTo(5)">Okay okay OKAY, what's the question 😭💕</button>
  </div>
</div>

<!-- PAGE 5: THE QUESTION -->
<div class="page" id="page-5">
  <div class="card">
    <span class="big-heart">🥺</span>
    <p class="subtitle">— okay. here it is. —</p>
    <p class="question-text">Will you be my girlfriend?</p>
    <p style="font-size:0.88rem; opacity:0.55;">Or — more accurately — can I have the unbelievable privilege of being <em>your</em> boyfriend?</p>

    <div class="btn-row">
      <button id="yes-btn" onclick="goTo('yes')">Yes! 💕</button>
      <button id="no-btn" onclick="handleNo()">No</button>
    </div>
    <p class="note" id="no-count-note"></p>
  </div>
</div>

<!-- PAGE: YES -->
<div class="page" id="page-yes">
  <div class="confetti" id="confetti"></div>
  <div class="card">
    <div class="glowing-text">She said YES!! 🎉</div>
    <div class="final-hearts">💗 💖 💗 💖 💗</div>
    <div class="divider"><hr>❤<hr></div>
    <p>I genuinely cannot believe it. Like — you actually said yes?? To me??</p>
    <p>I don't know if I deserve this, but I promise — <strong>absolutely promise</strong> — that I will spend every day trying to be worth it. Your patience, your kindness, your willingness to put up with all my chaotic little flaws.</p>
    <p>I'm going to annoy you sometimes. I'm going to be imperfect. But I'm also going to love you like it's the only thing I know how to do.</p>
    <p style="font-family: 'Playfair Display', serif; font-style: italic; font-size: 1.1rem; color: #f9c8d0; margin-top: 1rem;">Thank you for choosing me. I choose you right back. 🌹</p>
    <div class="divider" style="margin-top:1.5rem;"><hr>❤<hr></div>
    <p style="font-size:1rem; color:#f9c8d0; margin-top:0.5rem;">I love you so much, Jenny. 💗</p>
    <p style="font-size:0.85rem; opacity:0.55; font-style:italic;">— Your boyfriend, Aaron</p>
    <p style="font-size:0.82rem; color:rgba(249,200,208,0.5); margin-top:0.5rem;">Alright then — <strong style="color:#f9c8d0;">August 1st</strong> will be our first monthsary. 🗓️🌸</p>
  </div>
</div>

<script>
  const noMessages = [
    { label: "Oops? 🥺",        note: "Ooops, baka nadulas lang yung daliri mo. It's okay. We all make mistakes." },
    { label: "Sigurado ka? 💭",  note: "Sabi ng 'Yes' button, 'Wag mo ko iwan.' Nakakaawa naman." },
    { label: "Ay nako… 🌸",      note: "Yung 'No' button — mukhang nag-aapply pa rin siya kahit rejected na. Lakas ng loob." },
    { label: "Hala sige? 😅",    note: "Certified 'No' button na 'to. Wala pang lovelife. Malungkot. Tulad ng pinipigilan mong sabihin." },
    { label: "Seryoso ka ba? 😭", note: "Yung button na 'to, parang tayo — ayaw pa ring sumuko kahit masakit na. 🥺" },
    { label: "Grabe ka talaga.",  note: "Ang 'No' button, nag-iipon na ng pang-therapy. Ikaw ang dahilan." },
    { label: "...",               note: "Button na lang to ng puso mo. Ang 'Yes' naman, nag-aabang pa rin. Tiyaga talaga." },
    { label: "·",                 note: "Nawala na ang 'No' button. Lumipat na ng bansa. Nag-aaral ng bagong wika. Dahil sayo." },
  ];

  let noCount = 0;

  function handleNo() {
    const noBtn = document.getElementById('no-btn');
    const noteEl = document.getElementById('no-count-note');

    if (noCount < noMessages.length) {
      const msg = noMessages[noCount];
      noBtn.textContent = msg.label;
      noteEl.textContent = msg.note;

      const scale = Math.max(0.4, 1 - noCount * 0.08);
      noBtn.style.transform = `scale(${scale})`;
      noBtn.style.opacity = Math.max(0.15, 1 - noCount * 0.1);
      noBtn.style.fontSize = Math.max(0.5, 0.95 - noCount * 0.06) + 'rem';

      if (noCount === noMessages.length - 1) {
        noBtn.style.pointerEvents = 'none';
        noteEl.textContent = "Wala na talaga. Retired na ang 'No' button. Naglabas na ng white flag. Ikaw na bahala, Jenny. 🥺";
      }

      noCount++;
    }
  }

  function goTo(page) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    const next = document.getElementById('page-' + page);
    if (next) {
      next.classList.add('active');
      if (page === 'yes') launchConfetti();
    }
  }

  function launchConfetti() {
    const container = document.getElementById('confetti');
    const colors = ['#f9c8d0','#c2185b','#ffffff','#ff80ab','#f48fb1','#fce4ec'];
    for (let i = 0; i < 80; i++) {
      const p = document.createElement('div');
      p.className = 'confetti-piece';
      p.style.left = Math.random() * 100 + 'vw';
      p.style.background = colors[Math.floor(Math.random() * colors.length)];
      p.style.animationDuration = (2 + Math.random() * 3) + 's';
      p.style.animationDelay = (Math.random() * 2) + 's';
      p.style.width = (6 + Math.random() * 8) + 'px';
      p.style.height = (6 + Math.random() * 8) + 'px';
      container.appendChild(p);
    }
  }

  function makeStars() {
    const c = document.getElementById('stars');
    for (let i = 0; i < 120; i++) {
      const s = document.createElement('div');
      s.className = 'star';
      s.style.left = Math.random() * 100 + 'vw';
      s.style.top  = Math.random() * 100 + 'vh';
      s.style.animationDuration = (2 + Math.random() * 4) + 's';
      s.style.animationDelay    = (Math.random() * 4) + 's';
      s.style.width = s.style.height = (Math.random() > 0.7 ? 3 : 2) + 'px';
      c.appendChild(s);
    }
  }

  function makePetals() {
    const c = document.getElementById('petals');
    const symbols = ['🌸','🌺','✿','❀','🌹','💮'];
    for (let i = 0; i < 18; i++) {
      const p = document.createElement('div');
      p.className = 'petal';
      p.textContent = symbols[Math.floor(Math.random() * symbols.length)];
      p.style.left = Math.random() * 100 + 'vw';
      p.style.fontSize = (14 + Math.random() * 14) + 'px';
      p.style.animationDuration = (8 + Math.random() * 12) + 's';
      p.style.animationDelay    = -(Math.random() * 12) + 's';
      c.appendChild(p);
    }
  }

  makeStars();
  makePetals();
</script>


</body></html>
