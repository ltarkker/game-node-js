# 🃏 Gringo — Multiplayer Card Game Server

> Servidor backend em Node.js para jogo de cartas multiplayer em tempo real com WebSockets (Socket.IO).

---

## 📁 Estrutura do Repositório

```
server-node-js-master/
│
├── game.js              # Classe Game — lógica do jogo (baralho, turnos, timer, estados)
├── gameManager.js       # Classe GameManager — gestão de salas e partidas
├── server.js            # Servidor Express + Socket.IO — eventos e comunicação em tempo real
├── package.json         # Dependências e scripts npm
├── package-lock.json    # Lock de versões
├── .gitignore           # Exclusões (node_modules)
│
└── README.md
```

---

## ⚙️ Tecnologias

- **Node.js** + **Express** — servidor HTTP
- **Socket.IO** — comunicação bidirecional em tempo real (WebSockets)
- **uuid** — geração de identificadores únicos
- **nodemon** — hot-reload em desenvolvimento

---

## 🧠 Arquitetura

### `game.js` — Lógica do Jogo
- Classe `Player`: nome, socketId, mão de cartas, pontuação, estado ready
- Classe `Game`: gestão completa de uma partida — baralho de 52 cartas (4 naipes × 13 valores), distribuição de 4 cartas por jogador, sistema de turnos com timer de 30 segundos, 3 estados de jogo (normal, putCard, gringo), ação automática por timeout
- Métodos principais: `playCard()`, `exchangeCard()`, `getDeckCard()`, `callGringo()`, `nextTurn()`

### `gameManager.js` — Gestão de Salas
- Criação de partidas com ID alfanumérico de 6 caracteres
- Join com validação (máximo 4 jogadores, sem duplicados, partida não iniciada)
- Limpeza automática de salas vazias na desconexão

### `server.js` — Servidor e Eventos
- Eventos Socket.IO: `createGame`, `joinGame`, `playerReady`, `startGame`, `playCard`, `getDeckCard`, `exchangeCard`, `callGringo`
- Timer global com broadcast do tempo restante a cada segundo
- CORS aberto para desenvolvimento

---

## 🚀 Utilização

```bash
npm install
npm run dev     # desenvolvimento (nodemon)
npm start       # produção
```

O servidor arranca em `http://localhost:3000`.

---

## 📬 Contacto

**Gonçalo Lopes Fernandes**
📧 goncalo.fernandes.2022148@my.istec.pt
