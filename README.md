# 5
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Qui veut gagner des millions - Chimie Analytique</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fontsource.org/roboto/400.css" rel="stylesheet">
    <link href="https://fontsource.org/roboto/700.css" rel="stylesheet">
    <style>
        body {
            font-family: 'Roboto', sans-serif;
            background: radial-gradient(circle at center, #1a237e 0%, #000000 100%);
            color: white;
            min-height: 100vh;
            overflow-x: hidden;
        }

        .game-container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }

        .question-box {
            background: linear-gradient(180deg, #0d47a1 0%, #000000 100%);
            border: 2px solid #ffd700;
            border-radius: 15px;
            padding: 30px;
            text-align: center;
            margin-bottom: 30px;
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.3);
            position: relative;
        }

        .question-box::before, .question-box::after {
            content: '';
            position: absolute;
            top: 50%;
            width: 50px;
            height: 2px;
            background: #ffd700;
        }
        .question-box::before { left: -50px; }
        .question-box::after { right: -50px; }

        .answer-btn {
            background: linear-gradient(90deg, #0d47a1 0%, #1a237e 50%, #0d47a1 100%);
            border: 1px solid #4fc3f7;
            color: white;
            padding: 15px 20px;
            border-radius: 30px;
            width: 100%;
            margin-bottom: 15px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: left;
            position: relative;
            font-size: 1.1rem;
        }

        .answer-btn:hover:not(:disabled) {
            background: linear-gradient(90deg, #1565c0 0%, #283593 50%, #1565c0 100%);
            border-color: #ffd700;
            transform: scale(1.02);
        }

        .answer-btn:disabled {
            cursor: not-allowed;
            opacity: 0.5;
        }

        .answer-btn.selected {
            background: #ffd700;
            color: black;
            border-color: white;
        }

        .answer-btn.correct {
            background: #2e7d32;
            border-color: #81c784;
            animation: flash 0.5s infinite alternate;
        }

        .answer-btn.wrong {
            background: #c62828;
            border-color: #ef9a9a;
        }

        .money-ladder {
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid #333;
            border-radius: 10px;
            padding: 10px;
            width: 250px;
            margin-left: auto;
        }

        .ladder-step {
            display: flex;
            justify-content: space-between;
            padding: 5px 10px;
            color: #ffd700;
            font-weight: bold;
        }

        .ladder-step.active {
            background: #1a237e;
            border-radius: 5px;
            color: white;
        }

        .ladder-step.passed {
            color: white;
        }

        .ladder-step.milestone {
            color: white;
        }

        .input-field {
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid #4fc3f7;
            color: white;
            padding: 15px;
            border-radius: 8px;
            width: 100%;
            max-width: 400px;
            margin: 20px auto;
            display: block;
            text-align: center;
            font-size: 1.2rem;
        }

        .start-btn, .send-btn {
            background: linear-gradient(45deg, #ffd700, #ff8f00);
            color: black;
            font-weight: bold;
            padding: 15px 40px;
            border: none;
            border-radius: 50px;
            font-size: 1.5rem;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(255, 215, 0, 0.5);
            transition: transform 0.2s;
        }

        .start-btn:hover, .send-btn:hover {
            transform: scale(1.05);
        }

        @keyframes flash {
            from { opacity: 1; }
            to { opacity: 0.7; }
        }

        .hidden { display: none; }

        @media (max-width: 768px) {
            .game-layout {
                flex-direction: column;
            }
            .money-ladder {
                width: 100%;
                margin: 20px 0;
                display: flex;
                overflow-x: auto;
                gap: 10px;
            }
            .ladder-step {
                writing-mode: vertical-rl;
                transform: rotate(180deg);
                min-width: 30px;
                justify-content: center;
            }
            .question-box::before, .question-box::after {
                display: none;
            }
        }

        .logo-container {
            margin-bottom: 30px;
        }

        .logo-circle {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            border: 4px solid #ffd700;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            background: radial-gradient(circle, #1a237e 0%, #000000 100%);
            box-shadow: 0 0 30px rgba(255, 215, 0, 0.4);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { box-shadow: 0 0 30px rgba(255, 215, 0, 0.4); }
            50% { box-shadow: 0 0 50px rgba(255, 215, 0, 0.6); }
        }

        .logo-circle svg {
            width: 80px;
            height: 80px;
            fill: #ffd700;
        }
    </style>
</head>
<body>

    <div id="start-screen" class="game-container flex flex-col items-center justify-center min-h-screen text-center">
        <div class="logo-container">
            <div class="logo-circle">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                    <path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z"/>
                </svg>
            </div>
        </div>
        
        <h1 class="text-4xl md:text-6xl font-bold text-yellow-400 mb-4 drop-shadow-lg">QUI VEUT GAGNER<br/>DES MILLIONS ?</h1>
        <p class="text-lg md:text-xl text-gray-300 mb-8">Spécial Chimie Analytique</p>
        
        <div class="bg-gray-900 p-6 md:p-8 rounded-xl border border-yellow-600 shadow-2xl w-full max-w-md">
            <label class="block text-yellow-400 mb-3 text-lg font-bold">ENTREZ VOTRE PSEUDO</label>
            <input type="text" id="user-pseudo" class="input-field" placeholder="Votre pseudo..." maxlength="20" required>
            <button onclick="startGame()" class="start-btn mt-4 w-full">COMMENCER LE JEU</button>
            <p class="text-gray-500 text-sm mt-4">15 questions - 1 million à gagner !</p>
        </div>
    </div>

    <div id="game-screen" class="game-container hidden min-h-screen flex flex-col justify-between py-10">
        <div class="game-layout flex flex-col md:flex-row justify-between items-start w-full gap-4">
            <div class="flex-1">
                <div class="text-yellow-400 font-bold text-lg md:text-xl mb-2">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 inline" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                    </svg>
                    <span id="display-pseudo"></span>
                </div>
                <div class="text-blue-300 text-sm md:text-base">Question <span id="q-number">1</span> / 15</div>
                <div class="text-green-400 text-sm md:text-base mt-1">Gain actuel: <span id="current-gain">0 €</span></div>
            </div>
            
            <div class="money-ladder"></div>
        </div>

        <div class="flex-1 flex flex-col justify-center">
            <div class="question-box">
                <h2 id="question-text" class="text-lg md:text-2xl lg:text-3xl font-bold text-white">Chargement...</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-3 md:gap-4" id="answers-container"></div>
        </div>

        <div class="text-center mt-8 text-gray-500 text-sm">
            🔒 Vos résultats seront envoyés à ia.tarek.kamergi@gmail.com
        </div>
    </div>

    <div id="end-screen" class="game-container hidden flex flex-col items-center justify-center min-h-screen text-center">
        <div class="logo-container">
            <div class="logo-circle">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                    <path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z"/>
                </svg>
            </div>
        </div>
        
        <h1 class="text-4xl md:text-5xl font-bold text-white mb-4">JEU TERMINÉ</h1>
        
        <div class="bg-gray-900 p-6 md:p-8 rounded-xl border border-yellow-600 shadow-2xl max-w-md w-full">
            <p class="text-gray-400 mb-2">Pseudo: <span id="end-pseudo" class="text-yellow-400 font-bold"></span></p>
            <p class="text-gray-400 mb-4">Votre score final est de :</p>
            <div id="final-score" class="text-5xl md:text-6xl font-bold text-yellow-400 mb-6">0 €</div>
            
            <p id="result-message" class="text-base md:text-lg mb-6 text-white"></p>

            <button onclick="sendResults()" id="send-btn" class="send-btn w-full mb-4 flex items-center justify-center gap-2 text-base md:text-lg">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
                ENVOYER LES RÉSULTATS
            </button>
            
            <button onclick="location.reload()" class="text-blue-400 hover:text-white underline mt-4 text-sm md:text-base">Rejouer avec un autre pseudo</button>
        </div>
    </div>

    <script>
        const questions = [
            { q: "La chromatographie est une technique qui permet principalement :", answers: ["La synthèse des composés", "La séparation des constituants d'un mélange", "La neutralisation des solutions", "La dilution des analytes"], correct: 1 },
            { q: "La chromatographie en phase gazeuse est adaptée surtout aux composés :", answers: ["Ionisés", "Non volatils", "Volatils et thermostables", "Insolubles"], correct: 2 },
            { q: "Une extraction liquide–liquide nécessite obligatoirement :", answers: ["Deux solvants miscibles", "Deux solvants non miscibles", "Un solide et un liquide", "Une réaction chimique"], correct: 1 },
            { q: "Dans une extraction, le soluté se répartit entre deux phases selon :", answers: ["Sa masse molaire", "Sa couleur", "Sa solubilité relative", "Son volume"], correct: 2 },
            { q: "Le partage d'un soluté correspond :", answers: ["À sa dégradation dans l'eau", "À sa répartition entre deux phases liquides", "À sa volatilisation", "À sa réaction avec le solvant"], correct: 1 },
            { q: "Un acide organique est mieux extrait par un solvant organique lorsqu'il est :", answers: ["Ionisé", "Sous forme de sel", "Non ionisé", "Complexé"], correct: 2 },
            { q: "En chromatographie gazeuse, la phase mobile est :", answers: ["Un liquide", "Un solide", "Un gaz", "Un gel"], correct: 2 },
            { q: "Une augmentation du débit de la phase mobile entraîne généralement :", answers: ["Une augmentation du temps de rétention", "Une diminution du temps de rétention", "Aucune influence", "Une disparition des pics"], correct: 1 },
            { q: "La séparation en chromatographie gazeuse dépend principalement :", answers: ["Du volume injecté uniquement", "De la volatilité et de la polarité", "De la couleur des composés", "Du rendement d'extraction"], correct: 1 },
            { q: "Une phase stationnaire polaire est plus adaptée à la séparation de composés :", answers: ["Apolaires", "Très lourds", "Polaires ou moyennement polaires", "Ionisés uniquement"], correct: 2 },
            { q: "Le coefficient de partage d'un soluté dépend principalement :", answers: ["Du nombre d'extractions", "De la nature des solvants et de la température", "Du rendement expérimental", "Du volume de la phase aqueuse"], correct: 1 },
            { q: "Effectuer deux extractions successives avec un petit volume est généralement :", answers: ["Moins efficace qu'une seule extraction", "Aussi efficace", "Plus efficace", "Sans influence sur le rendement"], correct: 2 },
            { q: "L'analogie de polarité entre l'analyte et la phase stationnaire permet :", answers: ["D'augmenter la volatilité", "De réduire le temps d'analyse", "De renforcer les interactions et améliorer la séparation", "D'éliminer les impuretés"], correct: 2 },
            { q: "En chromatographie gazeuse, un débit de phase mobile trop élevé entraîne :", answers: ["Une meilleure résolution", "Une perte d'efficacité de séparation", "Une augmentation du nombre de plateaux", "Une meilleure symétrie des pics"], correct: 1 },
            { q: "La méthode de l'étalon interne est utilisée afin de :", answers: ["Supprimer la phase stationnaire", "Corriger les variations liées à l'injection et à la matrice", "Éviter toute courbe d'étalonnage", "Augmenter la volatilité de l'analyte"], correct: 1 }
        ];

        const moneyValues = [
            "100 €", "200 €", "300 €", "500 €", "1 000 €", 
            "2 000 €", "4 000 €", "8 000 €", "16 000 €", "32 000 €", 
            "64 000 €", "125 000 €", "250 000 €", "500 000 €", "1 000 000 €"
        ];

        const milestones = [4, 9, 14];
        let currentQuestionIndex = 0;
        let userPseudo = "";
        let isAnswering = false;
        let currentMoney = 0;

        const startScreen = document.getElementById('start-screen');
        const gameScreen = document.getElementById('game-screen');
        const endScreen = document.getElementById('end-screen');
        const questionText = document.getElementById('question-text');
        const answersContainer = document.getElementById('answers-container');
        const ladderContainer = document.querySelector('.money-ladder');
        const qNumberDisplay = document.getElementById('q-number');
        const displayPseudo = document.getElementById('display-pseudo');
        const currentGainDisplay = document.getElementById('current-gain');
        const finalScoreDisplay = document.getElementById('final-score');
        const resultMessage = document.getElementById('result-message');
        const endPseudoDisplay = document.getElementById('end-pseudo');
        const sendBtn = document.getElementById('send-btn');

        const RECIPIENT_EMAIL = "ia.tarek.kamergi@gmail.com";

        function initLadder() {
            ladderContainer.innerHTML = '';
            [...moneyValues].reverse().forEach((val, index) => {
                const originalIndex = moneyValues.length - 1 - index;
                const div = document.createElement('div');
                div.className = `ladder-step ${milestones.includes(originalIndex) ? 'milestone' : ''}`;
                div.id = `ladder-${originalIndex}`;
                div.innerHTML = `<span>${originalIndex + 1}</span> <span>${val}</span>`;
                ladderContainer.appendChild(div);
            });
        }

        function startGame() {
            const pseudoInput = document.getElementById('user-pseudo');
            if (!pseudoInput.value || pseudoInput.value.trim().length < 2) {
                alert("Veuillez entrer un pseudo valide (minimum 2 caractères).");
                return;
            }
            userPseudo = pseudoInput.value.trim();
            displayPseudo.textContent = userPseudo;
            
            startScreen.classList.add('hidden');
            gameScreen.classList.remove('hidden');
            
            initLadder();
            loadQuestion();
        }

        function loadQuestion() {
            isAnswering = false;
            const qData = questions[currentQuestionIndex];
            
            qNumberDisplay.textContent = currentQuestionIndex + 1;
            questionText.textContent = qData.q;
            answersContainer.innerHTML = '';
            
            document.querySelectorAll('.ladder-step').forEach(el => el.classList.remove('active'));
            const currentLadderStep = document.getElementById(`ladder-${currentQuestionIndex}`);
            if(currentLadderStep) currentLadderStep.classList.add('active');

            const labels = ['A', 'B', 'C', 'D'];
            qData.answers.forEach((ans, idx) => {
                const btn = document.createElement('button');
                btn.className = 'answer-btn';
                btn.innerHTML = `<span class="text-yellow-400 font-bold mr-2">${labels[idx]})</span> ${ans}`;
                btn.onclick = () => selectAnswer(idx, btn);
                answersContainer.appendChild(btn);
            });
        }

        function selectAnswer(selectedIndex, btnElement) {
            if (isAnswering) return;
            isAnswering = true;

            btnElement.classList.add('selected');

            setTimeout(() => {
                const correctIndex = questions[currentQuestionIndex].correct;
                
                if (selectedIndex === correctIndex) {
                    btnElement.classList.remove('selected');
                    btnElement.classList.add('correct');
                    
                    currentMoney = moneyValues[currentQuestionIndex];
                    currentGainDisplay.textContent = currentMoney;
                    
                    const ladderStep = document.getElementById(`ladder-${currentQuestionIndex}`);
                    if(ladderStep) {
                        ladderStep.classList.remove('active');
                        ladderStep.classList.add('passed');
                    }

                    setTimeout(() => {
                        currentQuestionIndex++;
                        if (currentQuestionIndex < questions.length) {
                            loadQuestion();
                        } else {
                            endGame(true);
                        }
                    }, 1500);

                } else {
                    btnElement.classList.remove('selected');
                    btnElement.classList.add('wrong');
                    
                    const allBtns = answersContainer.children;
                    allBtns[correctIndex].classList.add('correct');

                    setTimeout(() => {
                        endGame(false);
                    }, 2000);
                }
            }, 2000);
        }

        function endGame(won) {
            gameScreen.classList.add('hidden');
            endScreen.classList.remove('hidden');
            
            endPseudoDisplay.textContent = userPseudo;
            
            let finalAmount = "0 €";
            if (currentQuestionIndex === 15) {
                finalAmount = "1 000 000 €";
                resultMessage.textContent = "🎉 FÉLICITATIONS ! VOUS ÊTES UN MILLIONNAIRE ! 🎉";
                resultMessage.className = "text-lg md:text-xl mb-6 text-yellow-400 font-bold";
            } else {
                if (currentQuestionIndex > 10) {
                    finalAmount = "32 000 €";
                } else if (currentQuestionIndex > 5) {
                    finalAmount = "1 000 €";
                } else {
                    finalAmount = "0 €";
                }
                
                resultMessage.textContent = "Dommage ! Vous repartez avec la somme garantie.";
                resultMessage.className = "text-base md:text-lg mb-6 text-gray-300";
            }

            finalScoreDisplay.textContent = finalAmount;
            currentMoney = finalAmount;
        }

        function sendResults() {
            sendBtn.disabled = true;
            sendBtn.classList.add('opacity-50');
            sendBtn.innerHTML = "⏳ ENVOI EN COURS...";

            const emailBody = `Bonjour,

Voici le résultat d'un joueur :

🎮 Pseudo: ${userPseudo}
💰 Score Final: ${currentMoney}
📊 Questions répondues: ${currentQuestionIndex} / 15
🕐 Date: ${new Date().toLocaleString('fr-FR')}

Cordialement,
Application Qui Veut Gagner Des Millions`;

            const emailSubject = `Résultat Jeu - Pseudo: ${userPseudo}`;

            setTimeout(() => {
                try {
                    window.location.href = `mailto:${RECIPIENT_EMAIL}?subject=${encodeURIComponent(emailSubject)}&body=${encodeURIComponent(emailBody)}`;
                    
                    sendBtn.innerHTML = "✅ RÉSULTATS ENVOYÉS !";
                    sendBtn.classList.remove('opacity-50');
                    sendBtn.classList.add('bg-green-500');
                    
                    setTimeout(() => {
                        alert(`Les résultats ont été préparés pour l'envoi à ${RECIPIENT_EMAIL}\n\nVeuillez cliquer sur "Envoyer" dans votre client mail.`);
                    }, 500);
                } catch (error) {
                    console.error("Erreur d'envoi:", error);
                    sendBtn.innerHTML = "❌ ERREUR D'ENVOI";
                    sendBtn.classList.remove('opacity-50');
                    sendBtn.classList.add('bg-red-500');
                    alert("Une erreur est survenue. Veuillez réessayer.");
                }
            }, 1000);
        }

        document.getElementById('user-pseudo').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                startGame();
            }
        });
    </script>
</body>
</html>

