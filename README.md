# 🚌 Mundo SENAI 2026: Missão Dev

> Página interativa criada para o evento Mundo SENAI, no SENAI CT Gurupi.

🔗 **No ar:** https://mundo-senai-2026.vercel.app

O visitante chega de ônibus a um mapa da unidade vista de cima e entra na **Missão Dev**: três jogos rápidos sobre programação, feitos para grupos de até quatro alunos que se revezam nas jogadas. No fim, a equipe conquista um brinde.

## 📸 Telas

> Prints feitos com a página rodando localmente.

**Mapa interativo do SENAI CT Gurupi**

![Mapa interativo do SENAI CT Gurupi](docs/screenshots/01-mapa.png)

<table>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/02-monte-o-app.png" alt="Monte o App: a equipe escolhe os blocos que formam um aplicativo"><br><sub>Monte o App: a equipe escolhe os blocos que formam um aplicativo</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/03-robo-onibus.png" alt="Programe o Robô-Ônibus: sequência de comandos até o galpão"><br><sub>Programe o Robô-Ônibus: sequência de comandos até o galpão</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/04-chefao-bug.png" alt="Chefão Bug: perguntas para derrotar o Bug Gigante"><br><sub>Chefão Bug: perguntas para derrotar o Bug Gigante</sub></td>
</tr>
</table>

## ✨ Funcionalidades

- **Mapa da unidade**, com os galpões de cada área, tela cheia e som.
- **Monte o App:** quebra-cabeça de código em 4 fases, do visual ao banco de dados.
- **Programe o Robô-Ônibus:** lógica em equipe, com blocos de andar e virar.
- **Chefão Bug:** o Instrutor Max e a equipe enfrentam o Bug Gigante respondendo perguntas.
- Vez de cada aluno, pontos, cronômetro e curiosidades sobre a profissão.

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Página | HTML, CSS e JavaScript em um único arquivo |
| Estilo | Tailwind CSS por CDN |
| Ícones e fontes | Lucide e Google Fonts |

## 🚀 Como rodar

Não há nada para instalar. Baixe o projeto e abra o `index.html` no navegador:

```bash
git clone https://github.com/maxpowernet/mundo-senai-2026.git
```

É preciso internet na primeira abertura, porque estilos, ícones e fontes vêm de CDN.

## 🗄️ Dados

Não usa banco de dados. O que precisa ser lembrado fica no próprio navegador (`localStorage`).

## 📁 Estrutura

```text
mundo-senai-2026/
├── index.html    página, estilos e jogos
└── *.png         logotipos e imagens do evento
```

## 👤 Autor

Desenvolvido por **[Max Eldon](https://github.com/maxpowernet)**.
