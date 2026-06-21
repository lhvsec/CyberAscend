# 🛡️ CyberAscend

> Plataforma gamificada de estudo de cibersegurança — estilo Duolingo/TryHackMe — focada em fundamentos e _blue team_.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-0-success)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)

CyberAscend transforma o estudo de segurança da informação numa jornada com XP, patentes, ofensiva (_streak_), missões diárias e simulados. Tudo roda em **um único arquivo HTML**, sem _build_, sem frameworks e sem backend — abre direto no navegador.

---

## ✨ Demo

🔗 **Acesse:** `https://SEU-USUARIO.github.io/cyberascend/`
_(substitua `SEU-USUARIO` pelo seu usuário do GitHub após o deploy abaixo)_

> 💡 **Modo demonstração:** adicione `?demo=1` à URL para ver o app com um perfil já populado (XP, ofensiva e lições concluídas) — ideal para apresentações e portfólio. O modo demo **não interfere** no seu progresso real.

---

## 🎯 Funcionalidades

- **6 trilhas de estudo** equilibradas (5 lições cada, 25 questões por trilha): Fundamentos, Redes & Protocolos, SOC & Blue Team, Linux Essencial, Threat Intelligence e Cloud Security.
- **Dificuldade adaptativa:** a ordem das questões se ajusta à sua patente atual.
- **Simulado CompTIA Security+** em **3 níveis** (Básico → Intermediário → Avançado) com desbloqueio progressivo: é preciso atingir a nota de corte (750/900) de um nível para liberar o próximo.
- **Sistema de XP com 10 patentes** (Iron → Cyber Legend) e uma tela de **ascensão de rank**.
- **Gamificação:** ofensiva diária, missões do dia, conquistas e ranking.
- **Feedback pedagógico:** cada alternativa traz uma explicação (por que está certa ou errada). Alternativas embaralhadas a cada tentativa.
- **Onboarding real** com estado zerado para novos usuários e persistência via `localStorage`.
- **Visual cyberpunk** dark com glassmorphism, aurora animada, microinterações e _boot sequence_ pulável.
- **Acessibilidade:** respeita `prefers-reduced-motion`.

---

## 🧱 Stack

- **HTML5 + CSS3 + JavaScript (vanilla)** — sem React/Vue, sem bibliotecas de animação.
- **Google Fonts:** Orbitron, Space Grotesk e JetBrains Mono.
- **Persistência:** `localStorage` (sem servidor).
- **Zero dependências e zero _build step_.**

---

## 🚀 Como rodar localmente

Por ser um arquivo estático, basta abrir o `index.html` no navegador.

Opcionalmente, para servir via HTTP local:

```bash
# Python 3
python -m http.server 8000
# depois acesse http://localhost:8000
```

---

## 📦 Deploy no GitHub Pages

1. Crie um repositório no GitHub (ex.: `cyberascend`) e suba estes arquivos:
   ```bash
   git init
   git add .
   git commit -m "CyberAscend: versão inicial"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/cyberascend.git
   git push -u origin main
   ```
2. No repositório, vá em **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, selecione a branch **`main`** e a pasta **`/ (root)`**.
4. Salve. Em alguns instantes o site estará disponível em `https://SEU-USUARIO.github.io/cyberascend/`.

Como o arquivo de entrada se chama **`index.html`**, o GitHub Pages o serve automaticamente na raiz.

---

## 🗂️ Estrutura

```
.
├── index.html      # Aplicação completa (HTML + CSS + JS em um só arquivo)
├── README.md       # Este arquivo
├── LICENSE         # Licença MIT
└── .gitignore
```

---

## 📸 Screenshots

> Adicione capturas de tela aqui (ex.: crie uma pasta `screenshots/` e referencie as imagens).
>
> Sugestões de telas para capturar: dashboard, uma lição, a tela de ascensão de rank e o simulado Security+.

---

## 🧭 Roadmap (ideias futuras)

- Ampliar o banco de questões por nível em cada trilha.
- _Empty states_ ilustrados e paleta diferenciada por trilha.
- Exportar/importar progresso.
- Mais simulados e certificações.

---

## 📄 Licença

Distribuído sob a licença **MIT**. Veja o arquivo [`LICENSE`](LICENSE) para mais detalhes.

---

<p align="center"><i>Projeto de portfólio • feito com HTML/CSS/JS puro.</i></p>
