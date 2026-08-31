# JavaScript Mimo

<p align="center">
    <a href="https://developer.mozilla.org/pt-BR/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript"></a>
    <a href="https://developer.mozilla.org/pt-BR/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5"></a>
    <a href="https://developer.mozilla.org/pt-BR/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3"></a>
    <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white" alt="Node.js"></a>
    <a href="#"><img alt="Status" src="https://img.shields.io/badge/status-concluído-brightgreen" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licença-MIT-blue?logo=github&logoColor=white" alt="Licença"></a>
    <a href="https://github.com/GiovanniJorge/javascript-mimo"><img src="https://img.shields.io/badge/Projetos-8-4A90E2?logo=github&logoColor=white" alt="Projetos"></a>
</p>

Coleção de exercícios e projetos desenvolvidos durante o curso de JavaScript da Mimo. O repositório reúne exemplos práticos de lógica de programação, manipulação do DOM, eventos, armazenamento local, classes ES6 e criação de APIs REST com Express.

## Sumário

- [Visualização](#visualização)
- [Descrição do projeto](#descrição-do-projeto)
- [Arquitetura e estrutura do repositório](#arquitetura-e-estrutura-do-repositório)
- [Como executar localmente](#como-executar-localmente)
- [Uso e exemplos](#uso-e-exemplos)
- [Troubleshooting e FAQ](#troubleshooting-e-faq)
- [Contribuição](#contribuição)
- [Autor](#autor)
- [Licença](#licença)

## Visualização

### Comedian Bot

![Preview do Comedian Bot](projetos-gerais/comedian-bot/preview.png)

### Pixel Paws

![Preview do Pixel Paws](projetos-gerais/pixel-paws/preview.png)

## Descrição do projeto

Este repositório contém pequenos programas e aplicações criados para praticar conceitos fundamentais de JavaScript. Os exemplos variam desde scripts executados no terminal até interfaces interativas executadas diretamente no navegador.

Os projetos web utilizam HTML, CSS e JavaScript vanilla. Os exercícios de terminal utilizam Node.js e o pacote de entrada da Mimo. Também existem exemplos de APIs HTTP construídas com Express, incluindo endpoints para geração de números aleatórios e consulta de filmes.

## Arquitetura e estrutura do repositório

Os projetos são independentes entre si. Cada aplicação possui seus próprios arquivos e pode ser estudada ou executada separadamente.

```text
.
├── LICENSE
├── README.md
└── projetos-gerais/
    ├── codigos-express/
    │   ├── media-library.js
    │   └── random-numbers.js
    ├── codigos-gerais/
    │   ├── blackjack.js
    │   ├── light-switch-program.js
    │   ├── odd-or-even.js
    │   └── task-list.js
    ├── comedian-bot/
    │   ├── index.html
    │   ├── README.md
    │   ├── preview.png
    │   ├── script.js
    │   └── style.css
    └── pixel-paws/
        ├── index.html
        ├── README.md
        ├── preview.png
        ├── script.js
        └── style.css
```

### Principais diretórios

- `codigos-express/`: exemplos de APIs REST usando Express.
- `codigos-gerais/`: exercícios de lógica e programas interativos executados no terminal.
- `comedian-bot/`: interface web de um bot de piadas.
- `pixel-paws/`: jogo web de cuidado de animais virtuais.

### Fluxo de dados

- Nos projetos web, o navegador carrega o `index.html`, aplica os estilos de `style.css` e executa a lógica de `script.js`.
- O `comedian-bot` utiliza uma lista local de piadas e atualiza o DOM conforme o usuário interage.
- O `pixel-paws` mantém o estado dos animais em instâncias da classe `Pet` e atualiza seus níveis de saciedade com eventos e `setInterval`.
- Nos exemplos Express, o servidor recebe requisições HTTP e retorna respostas JSON.
- Os exercícios de terminal recebem dados usando `@mimo-org/input` e exibem os resultados no console.

## Como executar localmente

### Pré-requisitos

- Navegador moderno, como Chrome, Firefox, Edge ou Safari.
- Node.js 18 ou superior para os scripts de terminal e exemplos Express.
- npm, instalado junto com o Node.js.
- Python 3 é opcional e pode ser usado para iniciar um servidor HTTP local.

### Configuração de ambiente

O repositório não utiliza variáveis de ambiente nem arquivos `.env`.

### Executar os projetos web

É possível abrir diretamente um dos arquivos `index.html` no navegador:

```text
projetos-gerais/comedian-bot/index.html
projetos-gerais/pixel-paws/index.html
```

Para usar um servidor HTTP local, navegue até a pasta do projeto e execute:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

### Instalar dependências Node.js

Como o repositório não possui `package.json`, instale as dependências necessárias manualmente:

```bash
npm install express @mimo-org/input
```

### Executar exercícios de terminal

```bash
node projetos-gerais/codigos-gerais/blackjack.js
node projetos-gerais/codigos-gerais/odd-or-even.js
node projetos-gerais/codigos-gerais/task-list.js
node projetos-gerais/codigos-gerais/light-switch-program.js
```

Os três primeiros exercícios solicitam entradas interativas no terminal. O programa `light-switch-program.js` executa diretamente e imprime os estados calculados.

### Executar a API de números aleatórios

```bash
node projetos-gerais/codigos-express/random-numbers.js
```

A API ficará disponível em `http://localhost:3000`.

### Executar a API de filmes

```bash
node projetos-gerais/codigos-express/media-library.js
```

Esse exemplo depende do módulo local `./Library`, que não está presente na estrutura atual do repositório. É necessário adicionar esse módulo antes da execução funcionar.

## Uso e exemplos

### Comedian Bot

Abra o projeto no navegador e clique em `Tell me a joke!`. O bot exibirá mensagens de conversa e apresentará as piadas disponíveis em sequência.

### Pixel Paws

Abra o projeto no navegador, selecione um animal e clique no osso ou na carne para alimentá-lo. O nível de saciedade diminui automaticamente a cada 5 segundos.

### API de números aleatórios

Com o servidor em execução, exemplos de requisições:

```text
GET http://localhost:3000/coinFlip
GET http://localhost:3000/coinFlip?times=5
GET http://localhost:3000/diceRoll?times=3
GET http://localhost:3000/randomNumber?min=10&max=50
```

As respostas são retornadas no formato JSON.

## Troubleshooting e FAQ

### O navegador não carrega os estilos

Verifique se o arquivo `style.css` está na mesma pasta do `index.html` e se o projeto foi aberto a partir da pasta correta.

### O script interativo não inicia

Confirme se o Node.js está instalado e instale as dependências:

```bash
node --version
npm install express @mimo-org/input
```

### A API retorna erro de porta em uso

A porta padrão dos exemplos Express é a `3000`. Encerre outro processo que esteja utilizando essa porta antes de iniciar o servidor.

### A API de filmes não inicia

O arquivo `media-library.js` importa `./Library`, mas esse módulo não está presente no repositório atual. Crie ou restaure o módulo responsável pela biblioteca de filmes.

### O servidor HTTP não é encontrado

Verifique se o Python 3 está instalado:

```bash
python --version
```

Como alternativa, abra o `index.html` diretamente no navegador.

## Contribuição

1. Faça um fork do repositório.
2. Crie uma branch para sua alteração:

```bash
git checkout -b feature/novo-exercicio
```

3. Faça a alteração seguindo o padrão dos projetos existentes.
4. Faça um commit descritivo:

```bash
git commit -m "Adiciona novo exercício de JavaScript"
```

5. Envie a branch para o seu fork.
6. Abra um Pull Request descrevendo as alterações.

## Autor

- **Nome:** Giovanni Jorge
- **GitHub:** [@GiovanniJorge](https://github.com/GiovanniJorge)

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para obter o texto completo da licença.
