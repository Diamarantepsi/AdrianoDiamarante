<!DOCTYPE html>
<html lang="pt-PT">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Questionário de Apego</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Pequenos ajustes para transições suaves */
        .fade-in { animation: fadeIn 0.3s ease-in-out; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="font-sans text-slate-800 bg-slate-50 min-h-screen">

    <!-- VIEW: INTRODUÇÃO -->
    <div id="intro-view" class="min-h-screen flex items-center justify-center p-4">
        <div class="max-w-2xl bg-white rounded-2xl shadow-xl overflow-hidden w-full">
            <div class="bg-rose-600 p-8 text-white text-center">
                <!-- Ícone HeartPulse -->
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-16 h-16 mx-auto mb-4 opacity-90"><path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"/><path d="M3.22 12H9.5l.5-1 2 4.5 2-7 1.5 3.5h5.27"/></svg>
                <h1 class="text-3xl font-bold mb-2">Descubra o seu Estilo de Apego</h1>
                <p class="text-rose-100 text-lg">Questionário de Experiências em Relacionamentos Próximos (ECR-R)</p>
            </div>
            <div class="p-8">
                <p class="text-lg leading-relaxed text-slate-600 mb-6">
                    Este questionário foi desenvolvido para avaliar como vivencia relacionamentos românticos. Ele mapeia duas dimensões principais: <strong>Ansiedade</strong> e <strong>Evitação</strong>.
                </p>
                <div class="bg-blue-50 border border-blue-100 rounded-xl p-5 mb-8 flex items-start gap-4 text-blue-800">
                    <!-- Ícone Info -->
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-6 h-6 shrink-0 mt-0.5"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4"/><path d="M12 8h.01"/></svg>
                    <div class="text-sm space-y-2">
                        <p><strong>Instruções:</strong> Pense em como geralmente se sente em relacionamentos íntimos, não apenas no seu relacionamento atual. Responda o mais sinceramente possível.</p>
                        <p>São 36 afirmações curtas. Leva cerca de 5 a 10 minutos para concluir.</p>
                    </div>
                </div>
                <button onclick="startQuiz()" class="w-full bg-rose-600 hover:bg-rose-700 text-white font-semibold py-4 px-8 rounded-xl transition-all shadow-lg hover:shadow-rose-500/30 flex items-center justify-center gap-2 text-lg">
                    Começar Avaliação 
                    <!-- Ícone ArrowRight -->
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
                </button>
            </div>
        </div>
    </div>

    <!-- VIEW: QUESTIONÁRIO -->
    <div id="quiz-view" class="hidden min-h-screen flex-col p-4 max-w-3xl mx-auto w-full">
        <!-- Header / Progress -->
        <div class="py-6 mb-4">
            <div class="flex items-center justify-between mb-2 text-sm font-medium text-slate-500">
                <span id="question-counter">Questão 1 de 36</span>
                <span id="progress-text">0% Concluído</span>
            </div>
            <div class="w-full bg-slate-200 h-2.5 rounded-full overflow-hidden">
                <div id="progress-bar" class="bg-rose-500 h-full transition-all duration-500 ease-out rounded-full" style="width: 0%"></div>
            </div>
        </div>

        <!-- Question Card -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-100 p-6 md:p-10 mb-6 flex-1 flex flex-col justify-center fade-in" id="question-card">
            <h2 id="question-text" class="text-2xl md:text-3xl font-bold text-slate-800 text-center mb-10 leading-tight">
                "Pergunta"
            </h2>
            <div id="options-container" class="flex flex-col gap-3 max-w-xl mx-auto w-full">
                <!-- Opções serão injetadas via JS -->
            </div>
        </div>

        <!-- Controls -->
        <div class="flex justify-between items-center py-4 mt-auto">
            <button id="btn-back" onclick="goBack()" class="flex items-center gap-2 font-medium px-4 py-2 rounded-lg transition-colors text-slate-500 hover:bg-slate-200">
                <!-- Ícone ChevronLeft -->
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5"><path d="m15 18-6-6 6-6"/></svg>
                Anterior
            </button>
            <div class="text-sm text-slate-400">
                As suas respostas são confidenciais
            </div>
        </div>
    </div>

    <!-- VIEW: RESULTADOS -->
    <div id="results-view" class="hidden min-h-screen p-4 py-12">
        <div class="max-w-4xl mx-auto space-y-8 fade-in">
            <div class="bg-white rounded-3xl shadow-xl overflow-hidden border border-slate-100">
                <div class="bg-emerald-600 p-8 text-white text-center">
                    <!-- Ícone CheckCircle Grande -->
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-16 h-16 mx-auto mb-4 opacity-90"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><path d="m9 11 3 3L22 4"/></svg>
                    <h1 class="text-3xl font-bold mb-2">Os Seus Resultados</h1>
                    <p class="text-emerald-100 text-lg">Com base nas suas 36 respostas</p>
                </div>
                
                <div class="p-8 md:p-12">
                    <div class="text-center mb-10">
                        <h2 class="text-slate-500 uppercase tracking-widest text-sm font-semibold mb-2">O Seu Perfil Predominante</h2>
                        <div id="result-title" class="text-4xl font-extrabold text-slate-800 mb-4">Apego</div>
                        <p id="result-desc" class="text-lg text-slate-600 max-w-2xl mx-auto">Descrição...</p>
                    </div>

                    <div class="grid md:grid-cols-2 gap-10 items-center mb-12">
                        <!-- Barras de Pontuação -->
                        <div class="space-y-8">
                            <div>
                                <div class="flex justify-between items-end mb-2">
                                    <div>
                                        <h3 class="font-bold text-slate-700">Evitação</h3>
                                        <p class="text-xs text-slate-400">Medo de intimidade / Dificuldade em confiar</p>
                                    </div>
                                    <span id="score-avoidance" class="text-2xl font-bold text-blue-600">0.00</span>
                                </div>
                                <div class="h-3 w-full bg-slate-100 rounded-full overflow-hidden relative">
                                    <div class="absolute top-0 bottom-0 left-[50%] w-0.5 bg-slate-300 z-10"></div>
                                    <div id="bar-avoidance" class="h-full bg-blue-500 rounded-full transition-all duration-1000" style="width: 0%"></div>
                                </div>
                            </div>

                            <div>
                                <div class="flex justify-between items-end mb-2">
                                    <div>
                                        <h3 class="font-bold text-slate-700">Ansiedade</h3>
                                        <p class="text-xs text-slate-400">Medo de rejeição / Necessidade de aprovação</p>
                                    </div>
                                    <span id="score-anxiety" class="text-2xl font-bold text-rose-600">0.00</span>
                                </div>
                                <div class="h-3 w-full bg-slate-100 rounded-full overflow-hidden relative">
                                    <div class="absolute top-0 bottom-0 left-[50%] w-0.5 bg-slate-300 z-10"></div>
                                    <div id="bar-anxiety" class="h-full bg-rose-500 rounded-full transition-all duration-1000" style="width: 0%"></div>
                                </div>
                            </div>
                            <p class="text-sm text-slate-500 italic mt-4">
                                As pontuações variam de 1 a 7. O ponto médio é 4.
                            </p>
                        </div>

                        <!-- Gráfico 2D / Matriz -->
                        <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200">
                            <h3 class="text-center font-bold text-slate-600 mb-6">Mapa de Apego</h3>
                            
                            <div class="relative aspect-square w-full max-w-xs mx-auto border-2 border-slate-300 bg-white shadow-inner">
                                <!-- Quadrantes -->
                                <div class="absolute inset-0 grid grid-cols-2 grid-rows-2">
                                    <div class="border-r border-b border-slate-200 bg-emerald-50/50 flex items-center justify-center text-xs font-semibold text-slate-400 text-center p-2">Seguro<br/>(Baixa Ans, Baixa Evit)</div>
                                    <div class="border-b border-slate-200 bg-blue-50/50 flex items-center justify-center text-xs font-semibold text-slate-400 text-center p-2">Evitativo-Desapegado<br/>(Baixa Ans, Alta Evit)</div>
                                    <div class="border-r border-slate-200 bg-rose-50/50 flex items-center justify-center text-xs font-semibold text-slate-400 text-center p-2">Preocupado<br/>(Alta Ans, Baixa Evit)</div>
                                    <div class="bg-purple-50/50 flex items-center justify-center text-xs font-semibold text-slate-400 text-center p-2">Evitativo-Medroso<br/>(Alta Ans, Alta Evit)</div>
                                </div>

                                <!-- Labels de Eixo -->
                                <div class="absolute -left-6 top-0 bottom-0 flex items-center">
                                    <span class="text-[10px] uppercase font-bold text-slate-500 -rotate-90 whitespace-nowrap">Ansiedade</span>
                                </div>
                                <div class="absolute -bottom-6 left-0 right-0 flex justify-center">
                                    <span class="text-[10px] uppercase font-bold text-slate-500">Evitação</span>
                                </div>

                                <!-- Ponto do Utilizador -->
                                <div id="map-dot" class="absolute w-5 h-5 bg-slate-800 border-2 border-white rounded-full shadow-md transform -translate-x-1/2 -translate-y-1/2 z-10 transition-all duration-1000" style="left: 50%; top: 50%;">
                                    <div class="absolute -top-8 left-1/2 transform -translate-x-1/2 bg-slate-800 text-white text-[10px] px-2 py-1 rounded">Você</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="flex justify-center mt-8 pt-8 border-t border-slate-100">
                        <button onclick="startQuiz()" class="text-slate-500 hover:text-slate-800 font-medium px-6 py-2 rounded-lg hover:bg-slate-100 transition-colors">
                            Refazer o Teste
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- JAVASCRIPT -->
    <script>
        // --- DADOS ---
        const ORIGINAL_QUESTIONS = [
            { id: 1, text: "Tenho medo de perder o amor do meu(minha) parceiro(a).", scale: "anxiety", reverse: false },
            { id: 2, text: "Costumo preocupar-me que o meu(minha) parceiro(a) não queira ficar comigo.", scale: "anxiety", reverse: false },
            { id: 3, text: "Muitas vezes preocupo-me que o meu(minha) parceiro(a) não me ame de verdade.", scale: "anxiety", reverse: false },
            { id: 4, text: "Preocupo-me que os meus parceiros românticos não se importem tanto comigo quanto eu me importo com eles.", scale: "anxiety", reverse: false },
            { id: 5, text: "Muitas vezes desejo que os sentimentos do(a) meu(minha) parceiro(a) por mim fossem tão fortes quanto os meus por ele(a).", scale: "anxiety", reverse: false },
            { id: 6, text: "Eu preocupo-me muito com os meus relacionamentos.", scale: "anxiety", reverse: false },
            { id: 7, text: "Quando o meu(minha) parceiro(a) está longe, preocupo-me que ele(a) possa interessar-se por outra pessoa.", scale: "anxiety", reverse: false },
            { id: 8, text: "Quando demonstro os meus sentimentos por parceiros românticos, tenho medo de que eles não sintam o mesmo por mim.", scale: "anxiety", reverse: false },
            { id: 9, text: "Raramente me preocupo com a possibilidade de o meu(minha) parceiro(a) me deixar.", scale: "anxiety", reverse: true },
            { id: 10, text: "O meu(minha) parceiro(a) romântico(a) faz-me duvidar de mim mesmo(a).", scale: "anxiety", reverse: false },
            { id: 11, text: "Não costumo preocupar-me em ser abandonado(a).", scale: "anxiety", reverse: true },
            { id: 12, text: "Percebo que o(s) meu(s) parceiro(s) não quer(em) ter tanta intimidade quanto eu gostaria.", scale: "anxiety", reverse: false },
            { id: 13, text: "Às vezes, os parceiros românticos mudam de sentimento em relação a mim sem motivo aparente.", scale: "anxiety", reverse: false },
            { id: 14, text: "O meu desejo de ter muita intimidade às vezes afasta as pessoas.", scale: "anxiety", reverse: false },
            { id: 15, text: "Tenho medo de que, assim que um(a) parceiro(a) romântico(a) me conhecer melhor, ele(a) não goste de quem eu realmente sou.", scale: "anxiety", reverse: false },
            { id: 16, text: "Fico irritado(a) por não receber o afeto e o apoio que preciso do(a) meu(minha) parceiro(a).", scale: "anxiety", reverse: false },
            { id: 17, text: "Preocupo-me em não estar à altura de outras pessoas.", scale: "anxiety", reverse: false },
            { id: 18, text: "O meu(minha) parceiro(a) só parece notar-me quando estou com raiva.", scale: "anxiety", reverse: false },
            
            { id: 19, text: "Prefiro não mostrar a um(a) parceiro(a) como me sinto no fundo.", scale: "avoidance", reverse: false },
            { id: 20, text: "Sinto-me confortável em partilhar os meus pensamentos íntimos e sentimentos com o meu(minha) parceiro(a).", scale: "avoidance", reverse: true },
            { id: 21, text: "Acho difícil permitir-me depender de parceiros românticos.", scale: "avoidance", reverse: false },
            { id: 22, text: "Sinto-me muito confortável em ter intimidade com parceiros românticos.", scale: "avoidance", reverse: true },
            { id: 23, text: "Não me sinto confortável em abrir-me com parceiros românticos.", scale: "avoidance", reverse: false },
            { id: 24, text: "Prefiro não ter muita intimidade com parceiros românticos.", scale: "avoidance", reverse: false },
            { id: 25, text: "Fico desconfortável quando um(a) parceiro(a) romântico(a) quer muita intimidade.", scale: "avoidance", reverse: false },
            { id: 26, text: "Acho relativamente fácil ter intimidade com o meu(minha) parceiro(a).", scale: "avoidance", reverse: true },
            { id: 27, text: "Não é difícil para mim ter intimidade com o meu(minha) parceiro(a).", scale: "avoidance", reverse: true },
            { id: 28, text: "Geralmente discuto os meus problemas e preocupações com o meu(minha) parceiro(a).", scale: "avoidance", reverse: true },
            { id: 29, text: "Ajuda recorrer ao meu(minha) parceiro(a) romântico(a) em momentos de necessidade.", scale: "avoidance", reverse: true },
            { id: 30, text: "Conto quase tudo ao meu(minha) parceiro(a).", scale: "avoidance", reverse: true },
            { id: 31, text: "Converso sobre as coisas com o meu(minha) parceiro(a).", scale: "avoidance", reverse: true },
            { id: 32, text: "Fico nervoso(a) quando parceiros se aproximam demais de mim.", scale: "avoidance", reverse: false },
            { id: 33, text: "Sinto-me confortável em depender de parceiros românticos.", scale: "avoidance", reverse: true },
            { id: 34, text: "Acho fácil depender de parceiros românticos.", scale: "avoidance", reverse: true },
            { id: 35, text: "É fácil para mim ser afetuoso(a) com o meu(minha) parceiro(a).", scale: "avoidance", reverse: true },
            { id: 36, text: "O meu(minha) parceiro(a) compreende-me realmente e às minhas necessidades.", scale: "avoidance", reverse: true },
        ];

        const OPTIONS = [
            { value: 7, label: "Concordo Totalmente" },
            { value: 6, label: "Concordo" },
            { value: 5, label: "Concordo Parcialmente" },
            { value: 4, label: "Neutro / Nem concordo, nem discordo" },
            { value: 3, label: "Discordo Parcialmente" },
            { value: 2, label: "Discordo" },
            { value: 1, label: "Discordo Totalmente" }
        ];

        // --- ESTADO ---
        let shuffledQuestions = [];
        let currentIndex = 0;
        let answers = {};
        let isTransitioning = false;

        // --- FUNÇÕES UTILITÁRIAS ---
        function shuffleArray(array) {
            const newArr = [...array];
            for (let i = newArr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [newArr[i], newArr[j]] = [newArr[j], newArr[i]];
            }
            return newArr;
        }

        function setView(viewId) {
            document.getElementById('intro-view').classList.add('hidden');
            document.getElementById('quiz-view').classList.add('hidden');
            document.getElementById('results-view').classList.add('hidden');
            
            document.getElementById('intro-view').classList.remove('flex');
            document.getElementById('quiz-view').classList.remove('flex');
            document.getElementById('results-view').classList.remove('block');

            if (viewId === 'intro-view') document.getElementById(viewId).classList.add('flex');
            if (viewId === 'quiz-view') document.getElementById(viewId).classList.add('flex');
            if (viewId === 'results-view') document.getElementById(viewId).classList.add('block');
            
            document.getElementById(viewId).classList.remove('hidden');
        }

        // --- LÓGICA DA APP ---
        function startQuiz() {
            shuffledQuestions = shuffleArray(ORIGINAL_QUESTIONS);
            currentIndex = 0;
            answers = {};
            isTransitioning = false;
            setView('quiz-view');
            renderQuestion();
        }

        function renderQuestion() {
            const currentQuestion = shuffledQuestions[currentIndex];
            const progress = (currentIndex / shuffledQuestions.length) * 100;
            
            // Atualizar UI Geral
            document.getElementById('question-counter').innerText = `Questão ${currentIndex + 1} de ${shuffledQuestions.length}`;
            document.getElementById('progress-text').innerText = `${Math.round(progress)}% Concluído`;
            document.getElementById('progress-bar').style.width = `${progress}%`;
            document.getElementById('question-text').innerText = `"${currentQuestion.text}"`;
            
            // Botão Anterior
            const btnBack = document.getElementById('btn-back');
            if (currentIndex === 0) {
                btnBack.classList.add('text-slate-300', 'cursor-not-allowed');
                btnBack.classList.remove('text-slate-500', 'hover:bg-slate-200');
                btnBack.disabled = true;
            } else {
                btnBack.classList.remove('text-slate-300', 'cursor-not-allowed');
                btnBack.classList.add('text-slate-500', 'hover:bg-slate-200');
                btnBack.disabled = false;
            }

            // Renderizar Opções
            const container = document.getElementById('options-container');
            container.innerHTML = '';
            
            const currentAnswer = answers[currentQuestion.id];

            OPTIONS.forEach(opt => {
                const isSelected = currentAnswer === opt.value;
                const button = document.createElement('button');
                
                button.className = `relative p-4 rounded-xl border-2 text-left font-medium transition-all duration-200 ${
                    isSelected 
                    ? 'border-rose-500 bg-rose-50 text-rose-700 shadow-sm' 
                    : 'border-slate-200 hover:border-rose-300 hover:bg-slate-50 text-slate-600'
                }`;
                
                button.onclick = () => handleAnswer(opt.value);

                // Check Ícone se selecionado
                let iconHtml = isSelected ? `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="w-5 h-5 text-rose-500"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><path d="m9 11 3 3L22 4"/></svg>` : '';

                button.innerHTML = `
                    <div class="flex items-center justify-between">
                        <span>${opt.label}</span>
                        ${iconHtml}
                    </div>
                `;
                container.appendChild(button);
            });

            // Reativar animação
            const card = document.getElementById('question-card');
            card.classList.remove('fade-in');
            void card.offsetWidth; // trigger reflow
            card.classList.add('fade-in');
        }

        function handleAnswer(value) {
            if (isTransitioning) return;
            isTransitioning = true;

            const currentQuestion = shuffledQuestions[currentIndex];
            answers[currentQuestion.id] = value;
            
            // Re-render para mostrar seleção imediata
            renderQuestion(); 

            if (currentIndex < shuffledQuestions.length - 1) {
                setTimeout(() => {
                    currentIndex++;
                    renderQuestion();
                    isTransitioning = false;
                }, 250);
            } else {
                setTimeout(() => {
                    calculateResults();
                    isTransitioning = false;
                }, 250);
            }
        }

        function goBack() {
            if (currentIndex > 0 && !isTransitioning) {
                currentIndex--;
                renderQuestion();
            }
        }

        function calculateResults() {
            let anxietySum = 0;
            let avoidanceSum = 0;

            ORIGINAL_QUESTIONS.forEach(q => {
                let rawScore = answers[q.id] || 4; 
                let finalScore = q.reverse ? (8 - rawScore) : rawScore;

                if (q.scale === 'anxiety') {
                    anxietySum += finalScore;
                } else {
                    avoidanceSum += finalScore;
                }
            });

            const anxScore = (anxietySum / 18).toFixed(2);
            const avoScore = (avoidanceSum / 18).toFixed(2);
            const anxFloat = parseFloat(anxScore);
            const avoFloat = parseFloat(avoScore);

            let attachmentStyle = "";
            let styleDescription = "";
            
            if (anxFloat < 4 && avoFloat < 4) {
                attachmentStyle = "Apego Seguro";
                styleDescription = "Tende a sentir-se confortável com a intimidade emocional e geralmente não se preocupa muito com a rejeição ou com parceiros a tornarem-se muito próximos.";
            } else if (anxFloat >= 4 && avoFloat < 4) {
                attachmentStyle = "Apego Preocupado (Ansioso)";
                styleDescription = "Deseja muita intimidade emocional, mas frequentemente teme que os outros não queiram aproximar-se tanto quanto gostaria. Pode ser muito sensível aos sinais do relacionamento.";
            } else if (anxFloat < 4 && avoFloat >= 4) {
                attachmentStyle = "Apego Evitativo-Desapegado";
                styleDescription = "Valoriza muito a independência e autossuficiência. Pode sentir-se desconfortável com a intimidade excessiva e prefere não depender muito dos outros ou que dependam de si.";
            } else {
                attachmentStyle = "Apego Evitativo-Medroso";
                styleDescription = "Deseja relacionamentos íntimos, mas sente dificuldade em confiar ou depender completamente dos outros. Existe um conflito entre o desejo de intimidade e o medo de se magoar.";
            }

            // Atualizar UI de Resultados
            document.getElementById('result-title').innerText = attachmentStyle;
            document.getElementById('result-desc').innerText = styleDescription;
            
            document.getElementById('score-avoidance').innerText = avoScore;
            document.getElementById('bar-avoidance').style.width = `${(avoFloat / 7) * 100}%`;
            
            document.getElementById('score-anxiety').innerText = anxScore;
            document.getElementById('bar-anxiety').style.width = `${(anxFloat / 7) * 100}%`;

            const xPos = ((avoFloat - 1) / 6) * 100;
            const yPos = ((anxFloat - 1) / 6) * 100;
            
            document.getElementById('map-dot').style.left = `${xPos}%`;
            document.getElementById('map-dot').style.top = `${yPos}%`;

            setView('results-view');
        }

    </script>
</body>
</html>
