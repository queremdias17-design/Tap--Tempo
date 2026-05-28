<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Metrônomo Visual Educativo</title>
    <!-- Tailwind CSS para um design moderno, limpo e responsivo -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Ícone amigável na aba do navegador (Favicon de Metrônomo/Relógio) -->
    <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2280%22>⏱️</text></svg>">
    
    <style>
        /* Transições suaves para tornar as piscadas mais agradáveis */
        .flash-transition {
            transition: background-color 0.08s ease-out;
        }
    </style>
</head>
<body class="bg-slate-900 text-slate-100 min-h-screen flex flex-col justify-between font-sans selection:bg-emerald-500 selection:text-slate-900">

    <!-- Cabeçalho (Header) -->
    <header class="w-full max-w-4xl mx-auto px-6 pt-8 pb-4 text-center">
        <h1 class="text-3xl md:text-4xl font-extrabold tracking-tight text-transparent bg-clip-text bg-gradient-to-r from-emerald-400 to-cyan-400">
            Metrônomo Visual ⏱️
        </h1>
        <p class="text-slate-400 mt-2 text-sm md:text-base">
            Uma ferramenta de apoio visual para prática rítmica e percepção musical.
        </p>
    </header>

    <!-- Conteúdo Principal -->
    <main class="w-full max-w-md mx-auto px-4 flex-grow flex flex-col justify-center gap-6">
        
        <!-- Área de Sinalização Visual (A tela que pisca) -->
        <div id="flash-screen" class="flash-transition w-full h-48 md:h-56 bg-slate-800 rounded-3xl border-4 border-slate-700/50 flex flex-col items-center justify-center shadow-2xl relative overflow-hidden">
            <span id="flash-text" class="text-slate-500 text-xs font-bold uppercase tracking-widest absolute top-4">Sinalizador Rítmico</span>
            <!-- Grande contador numérico do tempo atual -->
            <div id="beat-number" class="text-6xl md:text-7xl font-black text-slate-400 transition-transform duration-75">1</div>
        </div>

        <!-- Indicadores de bolinhas que mostram a contagem individual -->
        <div id="indicators-container" class="flex justify-center gap-3 py-2">
            <!-- As bolinhas serão geradas aqui dinamicamente pelo JavaScript -->
        </div>

        <!-- Painel de Controle de Andamento (BPM) e Compasso -->
        <div class="bg-slate-800/80 backdrop-blur-md rounded-3xl p-6 border border-slate-700/40 shadow-xl flex flex-col gap-6">
            
            <!-- Controle de BPM -->
            <div>
                <div class="flex justify-between items-baseline mb-2">
                    <span class="text-slate-400 font-medium text-sm">Andamento</span>
                    <div class="flex items-baseline gap-1">
                        <span id="bpm-value" class="text-4xl font-black text-emerald-400">120</span>
                        <span class="text-slate-500 font-semibold text-xs">BPM</span>
                    </div>
                </div>
                <!-- Controle Deslizante (Slider) de BPM -->
                <input type="range" id="bpm-slider" min="30" max="250" value="120" class="w-full h-2 bg-slate-700 rounded-lg appearance-none cursor-pointer accent-emerald-400">
                
                <!-- Botões de ajuste fino (-1, -5, +5, +1) -->
                <div class="grid grid-cols-4 gap-2 mt-3">
                    <button onclick="adjustBPM(-5)" class="py-1 px-2 bg-slate-700 hover:bg-slate-600 active:scale-95 transition rounded-lg text-xs font-bold text-slate-300">-5</button>
                    <button onclick="adjustBPM(-1)" class="py-1 px-2 bg-slate-700 hover:bg-slate-600 active:scale-95 transition rounded-lg text-xs font-bold text-slate-300">-1</button>
                    <button onclick="adjustBPM(1)" class="py-1 px-2 bg-slate-700 hover:bg-slate-600 active:scale-95 transition rounded-lg text-xs font-bold text-slate-300">+1</button>
                    <button onclick="adjustBPM(5)" class="py-1 px-2 bg-slate-700 hover:bg-slate-600 active:scale-95 transition rounded-lg text-xs font-bold text-slate-300">+5</button>
                </div>
            </div>

            <!-- Seleção do Compasso (Fórmula de Compasso) -->
            <div>
                <label for="time-signature" class="block text-slate-400 font-medium text-sm mb-2">Fórmula de Compasso</label>
                <select id="time-signature" class="w-full bg-slate-700 hover:bg-slate-650 text-slate-100 py-3 px-4 rounded-xl font-semibold border border-slate-600 focus:outline-none focus:ring-2 focus:ring-emerald-400 cursor-pointer">
                    <option value="2">2/4 (Binário Simples)</option>
                    <option value="3">3/4 (Ternário Simples)</option>
                    <option value="4" selected>4/4 (Quaternário Simples)</option>
                    <option value="5">5/4 (Quinário Simples)</option>
                    <option value="6">6/8 (Binário Composto - 6 Pulsos)</option>
                </select>
            </div>

            <!-- Botões Principais: Play/Pause e Tap Tempo -->
            <div class="grid grid-cols-5 gap-3">
                <!-- Botão de Iniciar/Parar -->
                <button id="btn-play" class="col-span-3 py-4 bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-lg rounded-2xl shadow-lg shadow-emerald-500/20 active:scale-95 transition duration-150 flex items-center justify-center gap-2">
                    <svg id="play-icon" class="w-6 h-6 fill-current" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
                    <span id="btn-text">Iniciar</span>
                </button>

                <!-- Botão de Tap Tempo (Clicar no Ritmo) -->
                <button id="btn-tap" class="col-span-2 py-4 bg-slate-700 hover:bg-slate-600 text-slate-200 font-bold text-sm rounded-2xl active:scale-95 transition duration-150 flex flex-col items-center justify-center leading-tight">
                    <span class="text-xs uppercase opacity-75">Tap</span>
                    <span>Ritmo</span>
                </button>
            </div>

        </div>

    </main>

    <!-- Rodapé (Footer) com guia explicativo rápido para o estudante -->
    <footer class="w-full max-w-md mx-auto px-4 py-6 text-center text-xs text-slate-500">
        <p>💡 <strong class="text-slate-400">Dica Pedagógica:</strong> O primeiro tempo pisca em <span class="text-rose-400 font-bold">Vermelho</span> (Forte) e os demais piscam em <span class="text-cyan-400 font-bold">Azul</span> (Fraco).</p>
        <p class="mt-2 text-[10px]">Desenvolvido com carinho para Educação Musical</p>
    </footer>

    <!-- SCRIPT DE FUNCIONAMENTO (O "Cérebro" do Metrônomo) -->
    <script>
        // --- CORES QUE VOCÊ PODE MUDAR ---
        // Se quiser personalizar, mude os nomes das classes do Tailwind abaixo:
        const COR_TEMPO_FORTE = "bg-rose-500";   // Vermelho/Rosa vibrante para o tempo 1
        const TEXTO_TEMPO_FORTE = "text-rose-100";
        
        const COR_TEMPO_FRACO = "bg-cyan-500";   // Azul ciano para os demais tempos
        const TEXTO_TEMPO_FRACO = "text-cyan-100";
        
        const COR_PADRAO = "bg-slate-800";       // Cor neutra quando está parado/entre piscadas
        const TEXTO_PADRAO = "text-slate-400";

        // --- ESTADOS INTERNOS DO APLICATIVO ---
        let rodando = false;              // Controla se o metrônomo está ligado ou desligado
        let bpm = 120;                    // Velocidade padrão em Batidas Por Minuto
        let compasso = 4;                 // Quantidade de tempos (ex: 4 para o compasso 4/4)
        let tempoAtual = 0;               // Controla em qual batida estamos atualmente (0 a compasso-1)
        let intervalId = null;            // Armazena a referência do cronômetro interno
        let tapTimes = [];                // Registra os cliques no botão "Tap" para calcular o andamento

        // --- REFERÊNCIAS DO HTML (ELEMENTOS QUE VAMOS ALTERAR) ---
        const flashScreen = document.getElementById("flash-screen");
        const flashText = document.getElementById("flash-text");
        const beatNumber = document.getElementById("beat-number");
        const indicatorsContainer = document.getElementById("indicators-container");
        
        const bpmSlider = document.getElementById("bpm-slider");
        const bpmValueText = document.getElementById("bpm-value");
        const timeSignatureSelect = document.getElementById("time-signature");
        
        const btnPlay = document.getElementById("btn-play");
        const btnText = document.getElementById("btn-text");
        const playIcon = document.getElementById("play-icon");
        const btnTap = document.getElementById("btn-tap");

        // --- FUNÇÕES DE INICIALIZAÇÃO ---

        // Atualiza a tela de indicadores (bolinhas) de acordo com o compasso escolhido
        function atualizarIndicadores() {
            indicatorsContainer.innerHTML = ""; // Limpa os indicadores antigos
            for (let i = 0; i < compasso; i++) {
                const dot = document.createElement("div");
                // Cria uma bolinha cinza
                dot.className = "w-4 h-4 rounded-full bg-slate-700 transition-all duration-150 transform scale-100";
                dot.id = `indicator-${i}`;
                indicatorsContainer.appendChild(dot);
            }
        }

        // Reseta as cores de todas as bolinhas para cinza
        function resetarBolinhas() {
            for (let i = 0; i < compasso; i++) {
                const dot = document.getElementById(`indicator-${i}`);
                if (dot) {
                    dot.className = "w-4 h-4 rounded-full bg-slate-700 transition-all duration-150 transform scale-100";
                }
            }
        }

        // Executa uma piscada visual completa na tela e na bolinha correspondente
        function piscar() {
            // Remove as classes de cores antigas da tela principal
            flashScreen.classList.remove(COR_PADRAO, COR_TEMPO_FORTE, COR_TEMPO_FRACO);
            beatNumber.classList.remove(TEXTO_PADRAO, TEXTO_TEMPO_FORTE, TEXTO_TEMPO_FRACO);

            // Reseta a cor de todas as bolinhas antes de acender a atual
            resetarBolinhas();

            // Descobre qual o número visual do tempo (ex: tempoAtual 0 vira Número 1)
            const numeroExibido = tempoAtual + 1;
            beatNumber.innerText = numeroExibido;

            // Identifica a bolinha que deve acender agora
            const bolinhaAtual = document.getElementById(`indicator-${tempoAtual}`);

            // Regra de Cores: Tempo 1 é Forte, outros tempos são Fracos
            if (tempoAtual === 0) {
                // Tempo Forte (Primeiro tempo)
                flashScreen.classList.add(COR_TEMPO_FORTE);
                beatNumber.classList.add(TEXTO_TEMPO_FORTE);
                flashText.className = "text-rose-200/60 text-xs font-bold uppercase tracking-widest absolute top-4";
                
                if (bolinhaAtual) {
                    bolinhaAtual.className = `w-4.5 h-4.5 rounded-full ${COR_TEMPO_FORTE} shadow-lg shadow-rose-500/50 transform scale-125 transition-all`;
                }
            } else {
                // Tempo Fraco
                flashScreen.classList.add(COR_TEMPO_FRACO);
                beatNumber.classList.add(TEXTO_TEMPO_FRACO);
                flashText.className = "text-cyan-200/60 text-xs font-bold uppercase tracking-widest absolute top-4";

                if (bolinhaAtual) {
                    bolinhaAtual.className = `w-4.5 h-4.5 rounded-full ${COR_TEMPO_FRACO} shadow-lg shadow-cyan-500/50 transform scale-125 transition-all`;
                }
            }

            // Efeito visual de leve aumento na escala do número durante o impacto do tempo
            beatNumber.style.transform = "scale(1.15)";

            // Agenda o desligamento da luz (flash) após 120 milissegundos para criar o efeito "piscar" rápido
            setTimeout(() => {
                flashScreen.classList.remove(COR_TEMPO_FORTE, COR_TEMPO_FRACO);
                flashScreen.classList.add(COR_PADRAO);
                
                beatNumber.classList.remove(TEXTO_TEMPO_FORTE, TEXTO_TEMPO_FRACO);
                beatNumber.classList.add(TEXTO_PADRAO);
                
                flashText.className = "text-slate-500 text-xs font-bold uppercase tracking-widest absolute top-4";
                
                beatNumber.style.transform = "scale(1)";
            }, 120);

            // Avança para o próximo tempo (se chegar no limite do compasso, volta para zero)
            tempoAtual = (tempoAtual + 1) % compasso;
        }

        // --- SISTEMA DE CONTROLE DE TEMPO (CRONÔMETRO) ---

        // Inicia o metrônomo calculando o tempo dinamicamente baseado no BPM
        function iniciarMetronomo() {
            if (intervalId) clearInterval(intervalId);
            
            // Fórmula para descobrir o intervalo em milissegundos:
            // 60.000 milissegundos (1 minuto) divididos pela quantidade de batidas (BPM)
            const intervaloEmMilissegundos = 60000 / bpm;
            
            // Inicia imediatamente a primeira piscada
            piscar();
            
            // Repete a piscada a cada intervalo calculado
            intervalId = setInterval(piscar, intervaloEmMilissegundos);
        }

        // Para totalmente o funcionamento do metrônomo
        function pararMetronomo() {
            clearInterval(intervalId);
            intervalId = null;
            tempoAtual = 0; // Volta para o tempo 1
            beatNumber.innerText = "1";
            resetarBolinhas();
            
            // Restaura a cor padrão da tela
            flashScreen.className = "flash-transition w-full h-48 md:h-56 bg-slate-800 rounded-3xl border-4 border-slate-700/50 flex flex-col items-center justify-center shadow-2xl relative overflow-hidden";
            beatNumber.className = "text-6xl md:text-7xl font-black text-slate-400 transition-transform duration-75";
        }

        // Gerencia a troca de estado quando o usuário aperta "Iniciar" / "Parar"
        function alternarMetronomo() {
            if (rodando) {
                // Se já estiver rodando, desliga
                pararMetronomo();
                btnPlay.className = "col-span-3 py-4 bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-lg rounded-2xl shadow-lg shadow-emerald-500/20 active:scale-95 transition duration-150 flex items-center justify-center gap-2";
                btnText.innerText = "Iniciar";
                playIcon.innerHTML = `<path d="M8 5v14l11-7z"/>`; // Ícone de Play
                rodando = false;
            } else {
                // Se estiver parado, liga
                btnPlay.className = "col-span-3 py-4 bg-rose-500 hover:bg-rose-400 text-slate-100 font-extrabold text-lg rounded-2xl shadow-lg shadow-rose-500/20 active:scale-95 transition duration-150 flex items-center justify-center gap-2";
                btnText.innerText = "Parar";
                playIcon.innerHTML = `<path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/>`; // Ícone de Pause
                rodando = true;
                iniciarMetronomo();
            }
        }

        // Ajusta o BPM por botões de atalho (+1, -5, etc) garantindo limites saudáveis
        function adjustBPM(amount) {
            let novoBpm = bpm + amount;
            if (novoBpm < 30) novoBpm = 30;   // Limite mínimo
            if (novoBpm > 250) novoBpm = 250; // Limite máximo
            atualizarBpm(novoBpm);
        }

        // Atualiza o valor do BPM nos textos, no controle deslizante e recalcula o tempo se estiver rodando
        function atualizarBpm(novoBpm) {
            bpm = novoBpm;
            bpmSlider.value = bpm;
            bpmValueText.innerText = bpm;
            
            // Se o metrônomo estiver ativo, precisamos reiniciar o cronômetro com o novo tempo calculado
            if (rodando) {
                iniciarMetronomo();
            }
        }

        // --- SISTEMA DE TAP TEMPO (CLIQUE NO RITMO) ---
        function tapTempo() {
            const tempoAgora = Date.now();
            tapTimes.push(tempoAgora);

            // Mantém apenas os últimos 4 cliques para calcular uma média recente realista
            if (tapTimes.length > 4) {
                tapTimes.shift();
            }

            if (tapTimes.length > 1) {
                let somasIntervalos = 0;
                // Calcula a diferença de tempo entre cada clique consecutivo
                for (let i = 1; i < tapTimes.length; i++) {
                    somasIntervalos += (tapTimes[i] - tapTimes[i - 1]);
                }
                const mediaIntervalos = somasIntervalos / (tapTimes.length - 1);
                
                // Converte milissegundos de volta para batidas por minuto
                let bpmCalculado = Math.round(60000 / mediaIntervalos);
                
                // Mantém o BPM dentro do limite visual permitido
                if (bpmCalculado >= 30 && bpmCalculado <= 250) {
                    atualizarBpm(bpmCalculado);
                }
            }

            // Adiciona efeito visual rápido no botão "Tap" ao ser clicado
            btnTap.classList.remove("bg-slate-700");
            btnTap.classList.add("bg-emerald-600");
            setTimeout(() => {
                btnTap.classList.remove("bg-emerald-600");
                btnTap.classList.add("bg-slate-700");
            }, 100);
        }

        // --- EVENTOS (ESCUDEIROS DO COMPORTAMENTO) ---

        // Escuta o movimento do Slider de BPM
        bpmSlider.addEventListener("input", (e) => {
            atualizarBpm(parseInt(e.target.value));
        });

        // Escuta a mudança de Fórmula de Compasso
        timeSignatureSelect.addEventListener("change", (e) => {
            compasso = parseInt(e.target.value);
            tempoAtual = 0; // Reinicia a contagem no tempo 1
            atualizarIndicadores();
            
            // Se estiver rodando, reinicia para sincronizar
            if (rodando) {
                iniciarMetronomo();
            }
        });

        // Escuta os botões principais de Play e Tap
        btnPlay.addEventListener("click", alternarMetronomo);
        btnTap.addEventListener("click", tapTempo);

        // Permite usar a BARRA DE ESPAÇO do teclado para Iniciar/Parar e a letra 'T' para o Tap Tempo
        document.addEventListener("keydown", (e) => {
            if (e.code === "Space") {
                e.preventDefault(); // Evita rolar a página para baixo
                alternarMetronomo();
            } else if (e.key === "t" || e.key === "T") {
                tapTempo();
            }
        });

        // Inicializa as bolinhas indicadoras assim que a página abre
        atualizarIndicadores();

    </script>
</body>
</html>
