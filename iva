<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pianificatore Familiare Condiviso</title>
    <style>
        :root {
            --bg-color: #f0f4f8;
            --card-bg: #ffffff;
            --text-color: #1e293b;
            --border-color: #cbd5e1;
            
            /* Nuovi Colori Categorie */
            --cat-casa: #eab308;     /* Giallo/Oro */
            --cat-palestra: #10b981; /* Verde */
            --cat-lavoro: #3b82f6;   /* Blu */
            --cat-scuola: #8b5cf6;   /* Viola */
            --cat-generale: #64748b; /* Grigio */
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        header {
            margin-bottom: 25px;
            text-align: center;
            width: 100%;
            max-width: 1400px;
        }

        header h1 {
            font-size: 2.2rem;
            color: #0f172a;
            margin-bottom: 15px;
        }

        /* Top Bar per Azioni e Legenda */
        .top-bar {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            justify-content: space-between;
            align-items: center;
            background: var(--card-bg);
            padding: 15px 25px;
            border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            margin-bottom: 20px;
        }

        .legend {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }

        .legend-item {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9rem;
            font-weight: 600;
        }

        .dot {
            width: 14px;
            height: 14px;
            border-radius: 4px;
        }
        .dot.casa { background-color: var(--cat-casa); }
        .dot.palestra { background-color: var(--cat-palestra); }
        .dot.lavoro { background-color: var(--cat-lavoro); }
        .dot.scuola { background-color: var(--cat-scuola); }

        /* Bottone Condividi */
        .share-btn {
            background-color: #0284c7;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            font-size: 0.9rem;
            transition: background 0.2s;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .share-btn:hover { background-color: #0369a1; }

        /* Griglia */
        .grid-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 15px;
            width: 100%;
            max-width: 1400px;
        }

        .day-card {
            background: var(--card-bg);
            border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            border: 1px solid #e2e8f0;
            padding: 15px;
            display: flex;
            flex-direction: column;
            min-height: 450px;
        }

        .day-header {
            font-size: 1.25rem;
            font-weight: 700;
            color: #0f172a;
            padding-bottom: 8px;
            margin-bottom: 12px;
            border-bottom: 2px solid #e2e8f0;
        }

        /* Form Inputs */
        .input-group {
            display: flex;
            flex-direction: column;
            gap: 6px;
            margin-bottom: 15px;
            background: #f8fafc;
            padding: 10px;
            border-radius: 8px;
            border: 1px dashed #cbd5e1;
        }

        .task-input, .name-input, .category-select {
            width: 100%;
            padding: 8px 10px;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            font-size: 0.85rem;
            outline: none;
        }
        .task-input:focus, .name-input:focus { border-color: #94a3b8; }

        .action-row {
            display: flex;
            gap: 6px;
        }
        .category-select { flex: 1; background: white; }

        .add-btn {
            background-color: #1e293b;
            color: white;
            border: none;
            padding: 0 15px;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
            font-size: 1.1rem;
        }
        .add-btn:hover { background-color: #0f172a; }

        /* Lista Elementi */
        .tasks-list {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 8px;
            overflow-y: auto;
            flex-grow: 1;
        }

        .task-item {
            display: flex;
            flex-direction: column;
            position: relative;
            padding: 10px;
            border-radius: 8px;
            color: white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.06);
            animation: fadeIn 0.2s ease;
        }

        .task-item.casa { background-color: var(--cat-casa); color: #451a03; } /* Testo scuro per leggibilità su giallo */
        .task-item.palestra { background-color: var(--cat-palestra); }
        .task-item.lavoro { background-color: var(--cat-lavoro); }
        .task-item.scuola { background-color: var(--cat-scuola); }
        .task-item.generale { background-color: var(--cat-generale); }

        .task-user {
            font-size: 0.75rem;
            text-transform: uppercase;
            font-weight: 800;
            letter-spacing: 0.5px;
            opacity: 0.9;
            margin-bottom: 2px;
        }

        .task-text {
            font-size: 0.95rem;
            font-weight: 500;
            word-break: break-word;
            padding-right: 20px;
        }

        .delete-btn {
            position: absolute;
            top: 8px;
            right: 8px;
            background: transparent;
            border: none;
            color: currentColor;
            opacity: 0.7;
            cursor: pointer;
            font-size: 1.1rem;
            line-height: 1;
        }
        .delete-btn:hover { opacity: 1; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(4px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @media (max-width: 768px) {
            .grid-container { grid-template-columns: 1fr; }
            .top-bar { flex-direction: column; align-items: stretch; }
            .legend { justify-content: center; }
        }
    </style>
</head>
<body>

    <header>
        <h1>Pianificatore Settimanale Familiare</h1>
        
        <div class="top-bar">
            <div class="legend">
                <div class="legend-item"><span class="dot casa"></span> Casa</div>
                <div class="legend-item"><span class="dot palestra"></span> Palestra</div>
                <div class="legend-item"><span class="dot lavoro"></span> Lavoro</div>
                <div class="legend-item"><span class="dot scuola"></span> Scuola</div>
            </div>
            <button class="share-btn" onclick="sharePlanner()">
                🔗 Condividi con la Famiglia
            </button>
        </div>
    </header>

    <div class="grid-container" id="week-grid"></div>

    <script>
        const giorni = ['Lunedì', 'Martedì', 'Mercoledì', 'Giovedì', 'Venerdì', 'Sabato', 'Domenica'];
        let plannerData = {};

        // Inizializzazione dati (Controlla prima l'URL per dati condivisi, poi il localStorage)
        function initData() {
            const urlParams = new URLSearchParams(window.location.search);
            const sharedData = urlParams.get('data');
            
            if (sharedData) {
                try {
                    // Decodifica i dati passati nel link
                    plannerData = JSON.parse(decodeURIComponent(atob(sharedData)));
                    localStorage.setItem('familyPlannerData', JSON.stringify(plannerData));
                    // Pulisce l'URL per evitare di sovrascrivere i dati futuri ricaricando la pagina
                    window.history.replaceState({}, document.title, window.location.pathname);
                } catch (e) {
                    console.error("Errore nel caricamento dei dati condivisi", e);
                    loadFromStorage();
                }
            } else {
                loadFromStorage();
            }
        }

        function loadFromStorage() {
            plannerData = JSON.parse(localStorage.getItem('familyPlannerData')) || {};
        }

        function saveToStorage() {
            localStorage.setItem('familyPlannerData', JSON.stringify(plannerData));
        }

        // Genera la struttura visiva
        function drawPlanner() {
            const gridContainer = document.getElementById('week-grid');
            gridContainer.innerHTML = '';

            giorni.forEach(giorno => {
                const dayKey = giorno.toLowerCase();
                if (!plannerData[dayKey]) plannerData[dayKey] = [];

                const dayCard = document.createElement('div');
                dayCard.className = 'day-card';

                dayCard.innerHTML = `
                    <div class="day-header">${giorno}</div>
                    <div class="input-group">
                        <input type="text" class="name-input" id="name-${dayKey}" placeholder="Chi? (es. Mamma, Luca)">
                        <input type="text" class="task-input" id="task-${dayKey}" placeholder="Cosa fa?">
                        <div class="action-row">
                            <select class="category-select" id="cat-${dayKey}">
                                <option value="casa">🏠 Casa</option>
                                <option value="palestra">💪 Palestra</option>
                                <option value="lavoro">💼 Lavoro</option>
                                <option value="scuola">📚 Scuola</option>
                                <option value="generale">📌 Generale</option>
                            </select>
                            <button class="add-btn" onclick="addTask('${dayKey}')">+</button>
                        </div>
                    </div>
                    <ul class="tasks-list" id="list-${dayKey}"></ul>
                `;

                gridContainer.appendChild(dayCard);
                renderTasks(dayKey);

                // Permetti l'invio premendo Invio sui campi di testo
                document.getElementById(`task-${dayKey}`).addEventListener('keypress', (e) => {
                    if (e.key === 'Enter') addTask(dayKey);
                });
            });
        }

        // Mostra i task di un giorno specifico
        function renderTasks(dayKey) {
            const list = document.getElementById(`list-${dayKey}`);
            list.innerHTML = '';

            plannerData[dayKey].forEach((task, index) => {
                const li = document.createElement('li');
                li.className = `task-item ${task.category}`;

                li.innerHTML = `
                    <div class="task-user">${task.name || 'Qualcuno'}</div>
                    <div class="task-text">${task.text}</div>
                    <button class="delete-btn" onclick="deleteTask('${dayKey}', ${index})">&times;</button>
                `;
                list.appendChild(li);
            });
        }

        // Aggiungi Attività
        function addTask(dayKey) {
            const nameInput = document.getElementById(`name-${dayKey}`);
            const taskInput = document.getElementById(`task-${dayKey}`);
            const catSelect = document.getElementById(`cat-${dayKey}`);

            const name = nameInput.value.trim();
            const text = taskInput.value.trim();
            const category = catSelect.value;

            if (text === '') return; // Il testo dell'attività è obbligatorio

            plannerData[dayKey].push({ name, text, category });
            saveToStorage();
            renderTasks(dayKey);

            // Resetta solo il campo attività, mantiene il nome per inserimenti multipli rapidi dello stesso utente
            taskInput.value = '';
            taskInput.focus();
        }

        // Rimuovi Attività
        function deleteTask(dayKey, index) {
            plannerData[dayKey].splice(index, 1);
            saveToStorage();
            renderTasks(dayKey);
        }

        // Funzione di Condivisione
        function sharePlanner() {
            // Converte i dati del calendario in una stringa codificata sicura per gli URL
            const base64Data = btoa(encodeURIComponent(JSON.stringify(plannerData)));
            const shareUrl = `${window.location.origin}${window.location.pathname}?data=${base64Data}`;

            // Copia il link negli appunti
            navigator.clipboard.writeText(shareUrl).then(() => {
                alert("🔗 Link di condivisione copiato negli appunti!\nInvialo su WhatsApp o per mail alla tua famiglia. Quando lo apriranno, vedranno questo tabellone aggiornato.");
            }).catch(err => {
                console.error("Impossibile copiare il link", err);
            });
        }

        // Avvio dell'app
        initData();
        drawPlanner();
    </script>
</body>
</html>
