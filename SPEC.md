# SPEC.md

# Projeto: Megamania Modernized

## Visão Geral

Desenvolver um jogo de tiro espacial (*fixed shooter/shmup*) inspirado no clássico **Megamania (Atari 2600)**, preservando suas mecânicas principais e identidade arcade, enquanto incorpora melhorias visuais, de jogabilidade e experiência do usuário compatíveis com dispositivos modernos.

---

# Objetivo do Projeto

## Requisitos Gerais

- Implementação em um único arquivo `index.html`.
- HTML, CSS e JavaScript incorporados no mesmo arquivo.
- Nenhuma dependência externa.
- Compatível com navegadores modernos.
- Execução direta no navegador.
- Otimizado para desktop, smartphones e tablets.

---

# Conceito do Jogo

O jogador controla uma nave posicionada na parte inferior da tela e deve sobreviver a ondas sucessivas de inimigos que avançam do topo.

O jogo deve transmitir a sensação dos arcades dos anos 80 com controles responsivos, animações suaves e feedback visual moderno.

---

# Mecânicas Principais

## Controle da Nave

### Desktop

- ← Mover para esquerda
- → Mover para direita
- Espaço: Atirar

### Mobile

Botões virtuais:

- Esquerda
- Direita
- Disparo

### Requisitos

- Movimento horizontal suave
- Controle responsivo
- Suporte a botão pressionado continuamente
- Taxa de disparo balanceada

---

# Sistema de Disparo

## Requisitos

- Projéteis rápidos
- Visual claramente identificável
- Efeito luminoso estilo laser retrô
- Animação de disparo
- Som eletrônico arcade

---

# Sistema de Energia / Combustível

## Funcionalidade

A nave possui uma barra de energia que:

- Diminui continuamente durante a partida
- Representa combustível/energia
- Permanece visível na interface

## Recuperação

Ao eliminar todos os inimigos de uma onda:

- Recuperar quantidade significativa de energia

## Mudança de Fase

Ao iniciar uma nova fase:

- Restaurar energia para 100%

## Penalidade

Quando a energia atingir zero:

- Perder uma vida
- Restaurar energia
- Executar animação de destruição da nave

---

# Sistema de Vidas

## Regras

- Quantidade inicial: 3 vidas
- Exibir vidas restantes no HUD
- Game Over ao perder todas as vidas

---

# Sistema de Inimigos

## Comportamento

Os inimigos devem:

- Surgir na parte superior da tela
- Movimentar-se em zigue-zague
- Descer lentamente em formação
- Possuir padrões variados de movimentação
- Aumentar dificuldade progressivamente

## Ataques

- Disparos ocasionais
- Poucos projéteis simultâneos
- Incentivar esquiva e posicionamento estratégico

## Colisão

Contato entre:

- Nave e inimigo
- Nave e projétil inimigo

Resultado:

- Destruição da nave

O sistema de colisão deve ser preciso e confiável.

---

# Progressão de Fases

## Regras

A cada fase concluída:

- Aumentar velocidade dos inimigos
- Aumentar frequência de movimentação
- Escalar dificuldade

## Tela de Transição

Exibir:

- Número da fase
- Bônus recebidos
- Pontuação atual

---

# Temas dos Inimigos

## Fase 1

🍔 Hambúrgueres Voadores

## Fase 2

🍪 Bolachas / Biscoitos

## Fase 3

🧺 Ferros de Passar Roupa

## Fase 4

🎀 Gravatas Borboleta

## Fase 5

💎 Diamantes

## Após a Fase 5

- Repetir temas
- Continuar escalando dificuldade

---

# Modernização Visual

## Direção de Arte

- Pixel Art 8-bit
- Fundo animado com naves aliadas contribuindo para a batalha
- Paleta vibrante
- Sprites animados
- Visual inspirado em arcades modernos

## Efeitos Visuais

Implementar:

- Partículas de explosão
- Flash ao destruir inimigos
- Brilho nos disparos
- Screen shake leve
- Transições suaves

---

# Interface (HUD)

## Topo da Tela

Exibir:

- Score
- Fase atual
- Vidas

## Base da Tela

Exibir:

- Barra de energia/combustível

## Extras

- High Score
- Indicador visual de avanço de fase

---

# Sistema de Pontuação

## Pontos Concedidos

- Destruição de inimigos
- Conclusão de ondas
- Conclusão de fases

## Feedback Visual

- Animações de pontuação flutuante ao eliminar inimigos

---

# Áudio

## Tecnologia

Utilizar Web Audio API.

## Sons

### Disparo

- Laser agudo estilo arcade

### Explosão

- Som eletrônico "crushing"

### Eventos

Adicionar sons para:

- Mudança de fase
- Perda de vida
- Game Over
- Recuperação de energia

## Configurações

Permitir:

- Ativar/desativar áudio
- Controle de volume

---

# Responsividade

## Plataformas

- Desktop
- Smartphones
- Tablets

## Requisitos

- Canvas responsivo
- Escala automática
- Interface adaptável
- Controles touch otimizados

---

# Telas do Jogo

## Tela Inicial

Exibir:

- Logo do jogo
- Botão Jogar
- Botão Som
- Instruções rápidas

## Tela de Pause

Opções:

- Continuar
- Reiniciar
- Voltar ao menu

## Tela de Game Over

Exibir:

- Pontuação final
- Melhor pontuação
- Botão Jogar Novamente

---

# Qualidade Técnica

## Requisitos

- Código organizado
- Código comentado
- Arquitetura modular
- Evitar duplicação de código
- Alta performance
- Sem dependências externas

---

# Entrega

Gerar um único arquivo:

```text
index.html
```

Conteúdo:

- HTML
- CSS
- JavaScript

Tudo incorporado no mesmo arquivo e pronto para execução imediata no navegador.
