# GameBook

Site pessoal em clima de fliperama para quem cresceu com cartucho, fita cassete e os jogos dos anos 80, 90 e 2000.

🌐 **Site:** [https://gamebook-one.vercel.app/](https://gamebook-one.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Gamebook](https://github.com/JorgeRamalho/Gamebook)

## Sobre

O GameBook é o canto de Jorge na internet: um arquivo de memórias das eras 8-bit, 16-bit e do começo dos jogos online. A página imita um gabinete de fliperama, com o mascote BitBook, placar, cartuchos e o slogan “Onde cada save vira história”.

## Funcionalidades

- Tela de inicialização com barra de progresso, tecla, Esc ou botão para pular a intro
- Seções de marca, sobre, linha do tempo (anos 80, 90 e 2000), clássicos e equipamento
- Cartuchos clicáveis na sala de troféus, com mensagem e pontuação
- Placar, recorde e vidas salvos no navegador, além de inserir moeda, PRESS START e CONTINUE
- Código Konami (↑↑↓↓←→←→BA) que soma pontos, aumenta as vidas e troca o nome do jogador para LEGEND
- Sons em onda quadrada, visual de televisão de tubo e navegação que marca a seção atual
- Botão de voltar ao topo e menos animação quando o navegador pede movimento reduzido

## Tecnologias

- HTML, CSS e JavaScript
- Fontes Press Start 2P e VT323
- Node.js 18 ou superior, para os scripts npm de servir e verificar o site
- Publicação estática na Vercel

## Como executar

É preciso ter o Node.js 18 ou superior instalado.

```bash
git clone https://github.com/JorgeRamalho/Gamebook.git
cd Gamebook
npm install
npm run serve
```

O site abre em `http://localhost:5502`.

## Estrutura do projeto

A documentação extra está em [`docs/`](docs/00-indice.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página única do site |
| `css/` | Estilos |
| `js/` | Inicialização, placar, cartuchos, Konami e áudio |
| `assets/` | Marca, ícones e imagem de compartilhamento |
| `docs/` | Documentação extra |
| `package.json` | Scripts para servir e validar o site |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
