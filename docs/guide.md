# ARA 2981 — Organizer · Reading at Home: Detailed Usage Guide

## English
ARA 2981 is the Organizer for Reading at Home: a local-first, trilingual (EN/PT/ES) page for turning scattered books into a calm, findable home library. Open `index.html` or the GitHub Pages site; no account or build step is needed.

### Getting started
1. Choose EN, PT, or ES; the preference is stored only in this browser.
2. Answer the quiz about collection size, rooms, readers, and your biggest pain: duplicates, lending, unread piles, or finding a title quickly.
3. Pick one organising rule and keep it for a month: by genre, by reader, by mood, or by reading status. Mixed rules are allowed only between shelves, not within one shelf.

### Organising flow
- **Inventory:** work shelf by shelf; note title, author, location, status (unread/reading/finished/lent), and who borrowed it.
- **Sort:** create four temporary piles—keep here, move, lend/gift, repair. Photograph each shelf before and after if that helps you remember.
- **Reading queue:** keep a visible next-five list near your reading chair; refill it only when two slots are empty to avoid endless reshuffling.
- **Lending:** record borrower and date locally; set a gentle reminder interval and a return shelf by the door.
- **Maintenance:** ten minutes weekly—return strays, update statuses, dust spines, and check for leaning rows.

### Privacy and troubleshooting
Data stays in `localStorage` under `ara2981:`; export a backup before clearing browser data. If a shelf label disappears, reload and check the exported file. Verify the project with `node tests/run.mjs`.

## Português
O ARA 2981 é o Organizador de Leitura em Casa: página local-first e trilíngue (EN/PT/ES) para transformar livros espalhados em uma biblioteca doméstica calma e fácil de consultar. Abra `index.html` ou o GitHub Pages, sem conta ou build.

1. Escolha EN, PT ou ES; a preferência fica só neste navegador.
2. Responda ao quiz sobre tamanho da coleção, cômodos, leitores e maior dificuldade: duplicados, empréstimos, pilhas não lidas ou encontrar um título.
3. Escolha uma regra por um mês: gênero, leitor, clima ou status de leitura.

Faça o inventário prateleira por prateleira (título, autor, local, status e quem pegou emprestado). Separe em manter, mover, emprestar/doar e reparar. Mantenha uma fila visível dos próximos cinco livros e só a reponha quando dois espaços vagarem. Registre empréstimos localmente e reserve uma prateleira de devolução perto da porta. Dez minutos semanais bastam para devolver livros fora do lugar e atualizar status. Os dados ficam em `localStorage` no namespace `ara2981:`; exporte antes de limpar o navegador.

## Español
ARA 2981 es el Organizador de Lectura en Casa: página local-first y trilingüe (EN/PT/ES) para convertir libros dispersos en una biblioteca doméstica tranquila y fácil de consultar. Abre `index.html` o GitHub Pages, sin cuenta ni compilación.

1. Elige EN, PT o ES; la preferencia queda solo en este navegador.
2. Responde el cuestionario sobre tamaño de la colección, habitaciones, lectores y mayor dificultad: duplicados, préstamos, pilas sin leer o encontrar un título.
3. Elige una regla durante un mes: género, lector, ambiente o estado de lectura.

Haz el inventario estante por estante (título, autor, lugar, estado y quién lo tomó prestado). Separa en conservar, mover, prestar/regalar y reparar. Mantén una fila visible de los próximos cinco libros y reponla solo cuando dos espacios queden libres. Registra préstamos localmente y reserva un estante de devoluciones cerca de la puerta. Diez minutos semanales bastan para devolver libros fuera de sitio y actualizar estados. Los datos quedan en `localStorage` bajo `ara2981:`; expórtalos antes de limpiar el navegador.
