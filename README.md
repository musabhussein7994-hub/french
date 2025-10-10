# french
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Turbo-French: Question Words Edition</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap');
    body {
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #004aad, #0070f3);
      color: white;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 40px 20px;
    }
    h1 {
      font-size: 2em;
      margin-bottom: 10px;
    }
    .subtitle {
      font-size: 1em;
      margin-bottom: 25px;
      opacity: 0.9;
    }
    .tenses {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      margin-bottom: 25px;
    }
    button {
      background: white;
      color: #004aad;
      border: none;
      padding: 10px 18px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 1em;
      font-weight: 600;
      transition: all 0.2s;
    }
    button:hover {
      background: #004aad;
      color: white;
      border: 2px solid white;
    }
    #game {
      background: rgba(255, 255, 255, 0.15);
      border-radius: 16px;
      padding: 30px;
      text-align: center;
      width: 100%;
      max-width: 500px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
    }
    #prompt {
      font-size: 1.3em;
      font-weight: 600;
      margin-bottom: 15px;
    }
    #answer {
      width: 90%;
      padding: 10px;
      font-size: 1em;
      border: none;
      border-radius: 8px;
      margin-bottom: 10px;
    }
    #check {
      margin-top: 10px;
    }
    #feedback {
      margin-top: 15px;
      font-size: 1.1em;
    }
    #score {
      margin-top: 20px;
      font-weight: bold;
      font-size: 1.1em;
    }
    footer {
      margin-top: 40px;
      font-size: 0.9em;
      opacity: 0.8;
    }
  </style>
</head>
<body>
  <h1>🇫🇷 Turbo-French: Question Words</h1>
  <div class="subtitle">Practice “Who, What, Where, When, Why, How, Which” in Present, Past & Future!</div>

  <div class="tenses">
    <button onclick="setTense('present')">Present</button>
    <button onclick="setTense('past')">Past</button>
    <button onclick="setTense('future')">Future</button>
  </div>

  <div id="game">
    <div id="prompt">Choose a tense to begin!</div>
    <input id="answer" placeholder="Type your French translation..." />
    <button id="check" onclick="checkAnswer()">Check</button>
    <div id="feedback"></div>
    <div id="score"></div>
  </div>

  <footer>Created with ❤️ using ChatGPT | 2025</footer>

  <script>
    const questions = [
      // PRESENT
      { tense: "present", en: "What are you doing?", fr: "Qu’est-ce que tu fais ?" },
      { tense: "present", en: "Who is coming?", fr: "Qui vient ?" },
      { tense: "present", en: "Where are we going?", fr: "Où allons-nous ?" },
      { tense: "present", en: "When does he arrive?", fr: "Quand arrive-t-il ?" },
      { tense: "present", en: "Why are they studying?", fr: "Pourquoi étudient-ils ?" },
      { tense: "present", en: "How are you?", fr: "Comment ça va ?" },
      { tense: "present", en: "Which one do you prefer?", fr: "Lequel préfères-tu ?" },

      // PAST
      { tense: "past", en: "What did you do?", fr: "Qu’est-ce que tu as fait ?" },
      { tense: "past", en: "Who called you?", fr: "Qui t’a appelé ?" },
      { tense: "past", en: "Where did they go?", fr: "Où sont-ils allés ?" },
      { tense: "past", en: "When did she leave?", fr: "Quand est-elle partie ?" },
      { tense: "past", en: "Why did he come?", fr: "Pourquoi est-il venu ?" },
      { tense: "past", en: "How did we learn that?", fr: "Comment avons-nous appris cela ?" },
      { tense: "past", en: "Which one did you choose?", fr: "Lequel as-tu choisi ?" },

      // FUTURE
      { tense: "future", en: "What will you do?", fr: "Qu’est-ce que tu feras ?" },
      { tense: "future", en: "Who will help us?", fr: "Qui nous aidera ?" },
      { tense: "future", en: "Where will they live?", fr: "Où habiteront-ils ?" },
      { tense: "future", en: "When will he arrive?", fr: "Quand arrivera-t-il ?" },
      { tense: "future", en: "Why will she leave?", fr: "Pourquoi partira-t-elle ?" },
      { tense: "future", en: "How will we travel?", fr: "Comment voyagerons-nous ?" },
      { tense: "future", en: "Which one will you choose?", fr: "Lequel choisiras-tu ?" },
    ];

    let currentTense = null;
    let currentQuestion = null;
    let score = 0;
    let total = 0;

    function setTense(tense) {
      currentTense = tense;
      score = 0;
      total = 0;
      nextQuestion();
    }

    function nextQuestion() {
      const filtered = questions.filter(q => q.tense === currentTense);
      currentQuestion = filtered[Math.floor(Math.random() * filtered.length)];
      document.getElementById("prompt").textContent = currentQuestion.en;
      document.getElementById("answer").value = "";
      document.getElementById("feedback").textContent = "";
      document.getElementById("answer").focus();
    }

    function normalize(str) {
      return str
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .toLowerCase()
        .replace(/[?.!]/g, "")
        .trim();
    }

    function checkAnswer() {
      if (!currentQuestion) return;
      const user = normalize(document.getElementById("answer").value);
      const correct = normalize(currentQuestion.fr);

      total++;
      const feedback = document.getElementById("feedback");

      if (user === correct) {
        score++;
        feedback.textContent = "✅ Correct!";
        feedback.style.color = "lightgreen";
      } else {
        feedback.textContent = `❌ Incorrect. Correct: ${currentQuestion.fr}`;
        feedback.style.color = "pink";
      }

      document.getElementById("score").textContent = `Score: ${score} / ${total}`;
      setTimeout(nextQuestion, 1500);
    }
  </script>
</body>
</html>