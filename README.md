# Imposter-Game
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Pass & Play Impostor</title>
  <style>
    body { font-family: sans-serif; text-align: center; background: #222; color: #fff; }
    button, select, input, textarea { padding: 12px; font-size: 18px; margin: 8px; border-radius: 8px; }
    .role { font-size: 26px; margin-top: 30px; }
    textarea { width: 80%; height: 100px; }
  </style>
</head>
<body>
  <h1>Pass & Play Impostor 🎭</h1>

  <!-- Language selector -->
  <label>Language / Idioma:</label>
  <select id="lang">
    <option value="en">English</option>
    <option value="pt">Português</option>
  </select><br>

  <!-- Topic selector -->
  <label>Topic / Tema:</label>
  <select id="topic" onchange="toggleCustom()">
    <option value="animals">Animals / Animais</option>
    <option value="food">Food / Comida</option>
    <option value="sports">Sports / Esportes</option>
    <option value="custom">Custom / Personalizado</option>
  </select><br>

  <!-- Custom topic input -->
  <div id="customWords" class="hidden">
    <p>Enter words separated by commas:</p>
    <textarea id="customList" placeholder="e.g. Pizza, Dog, Movie, Soccer"></textarea>
  </div>

  <!-- Player names -->
  <p>Enter player names (comma separated):</p>
  <textarea id="playerNames" placeholder="e.g. Ana, João, Maria"></textarea><br>

  <label>Number of players:</label>
  <input id="players" type="number" min="3" max="12" value="5"><br>

  <!-- Number of impostors -->
  <label>Number of impostors:</label>
  <input id="impostors" type="number" min="1" max="3" value="1"><br>

  <button onclick="startGame()">Start Game</button>
  <button onclick="restartGame()">Restart</button>

  <div id="game"></div>

  <script>
    let roles = [];
    let current = 0;
    let names = [];
    let summary = [];
    let words = {
      animals: { en:["Dog","Cat","Lion","Elephant"], pt:["Cachorro","Gato","Leão","Elefante"] },
      food:    { en:["Pizza","Burger","Apple","Rice"], pt:["Pizza","Hambúrguer","Maçã","Arroz"] },
      sports:  { en:["Soccer","Basketball","Tennis","Swimming"], pt:["Futebol","Basquete","Tênis","Natação"] }
    };

    function toggleCustom() {
      const topic = document.getElementById('topic').value;
      document.getElementById('customWords').classList.toggle('hidden', topic !== 'custom');
    }

    function startGame() {
      const num = parseInt(document.getElementById('players').value);
      const lang = document.getElementById('lang').value;
      const topic = document.getElementById('topic').value;
      const impostorsCount = Math.min(parseInt(document.getElementById('impostors').value), num);

      // Player names
      const nameInput = document.getElementById('playerNames').value;
      names = nameInput.split(',').map(n => n.trim()).filter(n => n.length > 0);
      while (names.length < num) {
        names.push((lang==="en"?"Player":"Jogador")+" "+(names.length+1));
      }

      let wordList;
      if (topic === 'custom') {
        const customInput = document.getElementById('customList').value;
        wordList = customInput.split(',').map(w => w.trim()).filter(w => w.length > 0);
      } else {
        wordList = words[topic][lang];
      }

      // Pick ONE word for all non-impostors
      const commonWord = wordList[Math.floor(Math.random()*wordList.length)];

      roles = Array(num).fill(null);
      summary = [];

      // Randomly assign impostors
      let impostorIndices = [];
      while (impostorIndices.length < impostorsCount) {
        const idx = Math.floor(Math.random() * num);
        if (!impostorIndices.includes(idx)) impostorIndices.push(idx);
      }

      for (let i=0; i<num; i++) {
        if (impostorIndices.includes(i)) {
          roles[i] = "Impostor";
        } else {
          roles[i] = commonWord;
        }
        summary.push({ name: names[i], role: roles[i] });
      }

      current = 0;
      showRole(lang);
    }

    function showRole(lang) {
      if (current < roles.length) {
        document.getElementById('game').innerHTML = `
          <div class="role">
            ${names[current]}: <b>${roles[current]}</b>
          </div>
          <button onclick="nextPlayer('${lang}')">${lang==="en"?"Next Player":"Próximo Jogador"}</button>
        `;
      } else {
        // Show reveal button instead of summary directly
        document.getElementById('game').innerHTML = `
          <h2>${lang==="en"?"All roles assigned!":"Todos os papéis foram atribuídos!"} 🎉</h2>
          <button onclick="revealSummary('${lang}')">${lang==="en"?"Reveal Summary":"Revelar Resumo"}</button>
        `;
      }
    }

    function nextPlayer(lang) {
      current++;
      showRole(lang);
    }

    function revealSummary(lang) {
      let html = `<h2>${lang==="en"?"Summary":"Resumo"} 🎉</h2><ul>`;
      summary.forEach(s => {
        html += `<li>${s.name}: ${s.role}</li>`;
      });
      html += "</ul>";
      document.getElementById('game').innerHTML = html;
    }

    function restartGame() {
      document.getElementById('game').innerHTML = "";
      roles = [];
      names = [];
      summary = [];
      current = 0;
    }
  </script>
</body>
</html>