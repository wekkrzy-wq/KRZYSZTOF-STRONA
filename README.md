<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Moje Podpowiedzi</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent: #38bdf8;
            --accent-hover: #0284c7;
            --danger: #ef4444;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px 0;
            border-bottom: 1px solid #334155;
        }

        header h1 {
            font-size: 2.2rem;
            color: var(--accent);
            margin-bottom: 5px;
        }

        header p {
            color: var(--text-muted);
        }

        /* Formularz dodawania */
        .add-box {
            background-color: var(--card-bg);
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 30px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
        }

        .add-box h2 {
            font-size: 1.2rem;
            margin-bottom: 15px;
        }

        input, textarea, select {
            width: 100%;
            padding: 12px;
            margin-bottom: 12px;
            border-radius: 8px;
            border: 1px solid #334155;
            background-color: #0f172a;
            color: var(--text-main);
            font-size: 1rem;
        }

        input:focus, textarea:focus, select:focus {
            outline: none;
            border-color: var(--accent);
        }

        button.btn-add {
            width: 100%;
            padding: 12px;
            background-color: var(--accent);
            color: #0f172a;
            font-weight: bold;
            font-size: 1rem;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: background 0.2s;
        }

        button.btn-add:hover {
            background-color: var(--accent-hover);
            color: white;
        }

        /* Wyszukiwarka */
        .search-box {
            margin-bottom: 20px;
        }

        /* Lista podpowiedzi */
        .tips-grid {
            display: grid;
            gap: 15px;
        }

        .tip-card {
            background-color: var(--card-bg);
            padding: 20px;
            border-radius: 12px;
            border-left: 4px solid var(--accent);
            position: relative;
        }

        .tip-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .tip-category {
            background-color: rgba(56, 189, 248, 0.15);
            color: var(--accent);
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: bold;
        }

        .btn-delete {
            background: none;
            border: none;
            color: var(--text-muted);
            cursor: pointer;
            font-size: 0.9rem;
        }

        .btn-delete:hover {
            color: var(--danger);
        }

        .tip-title {
            font-size: 1.3rem;
            margin-bottom: 8px;
        }

        .tip-content {
            color: #cbd5e1;
            white-space: pre-wrap;
        }

        .info-banner {
            background-color: rgba(56, 189, 248, 0.1);
            border: 1px solid var(--accent);
            padding: 12px;
            border-radius: 8px;
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-top: 30px;
            text-align: center;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>⚡ Moja Baza Podpowiedzi</h1>
        <p>Wszystko w jednym miejscu – dodawaj, szukaj i zapisuj</p>
    </header>

    <!-- Sekcja dodawania nowej podpowiedzi -->
    <div class="add-box">
        <h2>➕ Dodaj nową podpowiedź</h2>
        <input type="text" id="titleInput" placeholder="Tytuł (np. Jak obliczyć rezystancję? / Trik w grze)">
        <select id="categoryInput">
            <option value="Szkoła">📚 Szkoła</option>
            <option value="Gry">🎮 Gry</option>
            <option value="Tech / Lifehacki">💻 Tech / Lifehacki</option>
            <option value="Inne">📌 Inne</option>
        </select>
        <textarea id="contentInput" rows="3" placeholder="Wpisz treść swojej podpowiedzi..."></textarea>
        <button class="btn-add" onclick="addTip()">Zapisz podpowiedź</button>
    </div>

    <!-- Wyszukiwarka -->
    <div class="search-box">
        <input type="text" id="searchInput" onkeyup="renderTips()" placeholder="🔍 Szukaj w podpowiedziach...">
    </div>

    <!-- Miejsce na kafelki z podpowiedziami -->
    <div class="tips-grid" id="tipsContainer"></div>

    <div class="info-banner">
        💡 <strong>Ważna informacja techniczna:</strong> Ponieważ to darmowa strona bez płatnego serwera, wpisane tutaj notatki zapisują się w pamięci Twojej przeglądarki (na tym urządzeniu). Jeśli chcesz, żeby inni widzieli Twoje nowe wpisy na swoich telefonach, dopisz je bezpośrednio w kodzie pliku <code>index.html</code> na GitHubie (w sekcji <code>defaultTips</code>).
    </div>
</div>

<script>
    // TUTAJ MOŻESZ WPISAĆ PODPOWIEDZI NA STAŁE (będą widoczne dla każdego w internecie):
    const defaultTips = [
        {
            id: 1,
            title: "Połączenie równoległe rezystorów",
            category: "Szkoła",
            content: "1/Rz = 1/R1 + 1/R2 + 1/R3.\nDla dwóch rezystorów szybki wzór: Rz = (R1 * R2) / (R1 + R2).\nWynik jest zawsze mniejszy niż najmniejszy rezystor!"
        },
        {
            id: 2,
            title: "Witaj na mojej stronie!",
            category: "Inne",
            content: "To jest przykładowa podpowiedź. Możesz ją usunąć klikając 'Usuń' w prawym górnym rogu karty i dodać własne."
        }
    ];

    // Ładowanie zapisanych podpowiedzi z pamięci przeglądarki lub domyślnych
    let tips = JSON.parse(localStorage.getItem('myCustomTips')) || defaultTips;

    function saveToStorage() {
        localStorage.setItem('myCustomTips', JSON.stringify(tips));
    }

    function addTip() {
        const title = document.getElementById('titleInput').value.trim();
        const category = document.getElementById('categoryInput').value;
        const content = document.getElementById('contentInput').value.trim();

        if (!title || !content) {
            alert("Wpisz tytuł oraz treść podpowiedzi!");
            return;
        }

        const newTip = {
            id: Date.now(),
            title: title,
            category: category,
            content: content
        };

        tips.unshift(newTip); // Dodaje na samą górę
        saveToStorage();
        renderTips();

        // Czyszczenie pól
        document.getElementById('titleInput').value = '';
        document.getElementById('contentInput').value = '';
    }

    function deleteTip(id) {
        if (confirm("Na pewno usunąć tę podpowiedź?")) {
            tips = tips.filter(tip => tip.id !== id);
            saveToStorage();
            renderTips();
        }
    }

    function renderTips() {
        const container = document.getElementById('tipsContainer');
        const searchQuery = document.getElementById('searchInput').value.toLowerCase();
        container.innerHTML = '';

        const filteredTips = tips.filter(tip => 
            tip.title.toLowerCase().includes(searchQuery) || 
            tip.content.toLowerCase().includes(searchQuery) ||
            tip.category.toLowerCase().includes(searchQuery)
        );

        if (filteredTips.length === 0) {
            container.innerHTML = '<p style="text-align:center; color:#94a3b8;">Brak podpowiedzi spełniających kryteria.</p>';
            return;
        }

        filteredTips.forEach(tip => {
            const card = document.createElement('div');
            card.className = 'tip-card';
            card.innerHTML = `
                <div class="tip-header">
                    <span class="tip-category">${tip.category}</span>
                    <button class="btn-delete" onclick="deleteTip(${tip.id})">🗑️ Usuń</button>
                </div>
                <div class="tip-title">${escapeHtml(tip.title)}</div>
                <div class="tip-content">${escapeHtml(tip.content)}</div>
            `;
            container.appendChild(card);
        });
    }

    // Zabezpieczenie tekstu
    function escapeHtml(text) {
        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    }

    // Uruchomienie przy starcie strony
    renderTips();
</script>

</body>
</html>
