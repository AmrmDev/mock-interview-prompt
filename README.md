# mock-interview-prompt

Prompt para mock interview **por voz** (ChatGPT ou qualquer agente com modo voz) que, enquanto entrevista, captura os gaps de quem responde:

- **Prolixidade**: resposta mais longa do que a pergunta pede, volta antes de responder, ideia repetida com outras palavras.
- **Shallow tech content (conteúdo raso)**: citar a tecnologia sem desenvolver. Sem o porquê, sem tradeoff, sem o que quebra, sem exemplo do que foi construído.
- **Estrutura**: começar pelo contexto em vez da resposta, resposta sem começo, meio e fim.
- **Precisão**: afirmação vaga, errada ou inventada, palavra de enchimento.
- **Inglês**: frase traduzida do português, palavra errada, pronúncia que atrapalha.

## Como usar

1. Copie o conteúdo de [`PROMPT.md`](PROMPT.md).
2. Cole nas instruções de um projeto do ChatGPT (ou no começo de um chat) e abra o **modo voz**.
3. Responda falando, em inglês. São 6 perguntas por sessão, uns 20 minutos.
4. No fim de cada pergunta você recebe nota, um acerto, o gap principal com a frase exata que você falou e a resposta modelo pra repetir em voz alta.
5. Diga **"encerra"** pra receber o relatório escrito: os 3 gaps que mais se repetiram, onde o conteúdo foi raso e um treino curto pra próxima sessão.

## Por que assim

Mock sem captura de gap vira só conversa. O ponto aqui é o entrevistador anotar em silêncio e provar cada gap com o que você falou de verdade, sem elogio genérico e sem sentença de dificuldade: gap vira plano.
