🔢 Contador de Pontos Dinâmico (Score Counter)

Este é um aplicativo web simples e totalmente responsivo projetado para funcionar como um contador de pontos rápido e intuitivo, ideal para jogos de mesa, cartas ou qualquer atividade que exija um controle de pontuação básico e decrescente.

Desenvolvido em HTML, CSS e JavaScript puros, garante alto desempenho e fácil portabilidade.

✨ Funcionalidades

Contagem Decrescente: Um toque/clique em qualquer divisão ativa reduz a pontuação em 1.

Configuração Inicial: Modal de configuração que permite definir o número de jogadores e a pontuação inicial.

Nomes Personalizados: Permite inserir nomes para cada jogador.

Layout Dinâmico e Fixo (2x2): O layout da área de jogo se adapta automaticamente ao número de jogadores (2, 3 ou 4) mantendo a estrutura 2x2 sempre que possível.

📐 Regras de Layout

A área de jogo é dividida de forma dinâmica para otimizar o espaço e respeitar as seguintes regras:

Nº de Jogadores

Configuração de Tela

Observações

2

Layout 50/50 Vertical (Flex Column)

A tela é dividida em duas grandes áreas verticais iguais.

3

Layout Grid 2x2

Três segmentos ativos e um slot cinza não clicável ("Slot Vazio") para manter a simetria de 4 quadrados.

4

Layout Grid 2x2

Quatro segmentos ativos, utilizando todo o espaço em grade.

⚙️ Configuração (Como Usar)

Ao abrir o aplicativo, o modal de configuração é exibido:

Número de Jogadores: Selecione o número de jogadores (2, 3 ou 4). A visibilidade dos campos de nome se ajusta automaticamente.

Nomes dos Jogadores: Insira os nomes. Estes serão exibidos na área de jogo.

Pontuação Inicial: Defina o valor inicial de onde a contagem começará a decrementar (Mínimo 1).

Clique em "Iniciar Jogo".

Durante o jogo, basta tocar (ou clicar) no segmento de um jogador para subtrair 1 ponto. Use o botão "Reiniciar" no canto superior do placar para voltar à tela de configuração.

🛠️ Tecnologias

Este projeto é 100% desenvolvido com:

HTML5 (Estrutura)

CSS Puro (Estilização e Responsividade com Flexbox/Grid)

JavaScript Puro (Lógica de contagem e gestão de estado)

🚀 Instalação e Uso

Como o projeto é um arquivo HTML único e autocontido, você pode executá-lo de duas formas:

Localmente: Basta salvar o código como index.html e abrir o arquivo em qualquer navegador web moderno (Chrome, Firefox, Safari, etc.).

Hospedagem: Faça upload do arquivo index.html para um serviço de hospedagem estática, como GitHub Pages ou Netlify.
