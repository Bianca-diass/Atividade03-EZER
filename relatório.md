### 1. As duas fases

**Fase 1 – Grassland:** O cenário é uma área aberta com natureza e vegetação. O jogador controla o pinguim, anda, pula e explora o caminho. Escolhi um cenário aberto para facilitar a exploração.

**Fase 2 – Forest:** O cenário é uma floresta com clima de outono. O jogador avança, pula plataformas e explora o ambiente. Escolhi diferentes camadas de cenário para deixar a fase mais interessante visualmente.

### 2. O parallax

Usei diferentes valores de `motion_scale` para criar a sensação de profundidade.

- Primeira fase: 0, 0.1, 0.2, 0.3 e 0.8.
- Segunda fase: 0.1, 0.2, 0.3, 0.4, 0.5 e 0.8.

Escolhi esses valores testando a movimentação das camadas. Os valores menores fazem o fundo se movimentar mais devagar, enquanto os maiores acompanham mais o jogador. Na versão final, ajustei as velocidades para melhorar a sensação de profundidade.

### 3. A área secreta

A área secreta fica na fase da floresta, em uma região separada do caminho principal. A entrada é uma área de colisão que leva o jogador até uma caverna. Não consegui identificar uma pista visual específica indicando a entrada.

### 4. A câmera

Escolhi utilizar uma câmera que acompanha o personagem por meio de um script. Assim, ela segue o jogador durante a movimentação. Com a configuração padrão, eu teria menos controle sobre o comportamento personalizado da câmera.

### 5. A transição

Não podemos trocar de fase diretamente durante a detecção da colisão porque o jogo ainda está processando a física. Por isso, utilizei `call_deferred()`, que espera o processamento terminar para carregar a próxima cena e evitar erros.

### 6. O que travou

Tive dificuldade com o posicionamento inicial da câmera. No começo, pensei que o problema estava na configuração do acompanhamento, mas percebi que era o posicionamento inicial da câmera. Descobri isso testando a movimentação e ajustando sua posição até conseguir acompanhar o personagem corretamente.
