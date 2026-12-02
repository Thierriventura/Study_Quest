# Study Quest

Aplicação de apoio aos estudos com gamificação estilo RPG desenvolvida em Java. O jogador enfrenta chefes (bosses) respondendo a perguntas de múltipla escolha sobre programação — cada acerto causa dano ao inimigo e cada erro reduz a vida do personagem.

> **Status do projeto:** MVP funcional em linha de comando (CLI), com evolução planejada para interface web e banco de dados.

## O que já está implementado (MVP CLI)

No código atual (`Main.java`):

- **Modelagem orientada a objetos:** classe `Personagem` com controle de `nome`, `vida` e verificação de estado (`estaVivo()`).
- **Sistema de batalha por turnos:** o jogador (`Aventureiro`, 100 de vida) enfrenta o boss `Dragao de Java` (50 de vida).
- **Mecânica de quiz:** perguntas de múltipla escolha sobre fundamentos de Java (objetos, herança e tipos de dados).
  - Resposta correta: causa `50` de dano ao boss.
  - Resposta incorreta: o boss causa `30` de dano ao jogador.
- **Feedback por rodada e encerramento:** exibição da vida restante a cada turno e mensagem final de vitória, derrota (*Game Over*) ou fim das perguntas.

## Tecnologias

- **Atual (neste repositório):** Java (JDK) e `Scanner` para interação via terminal.
- **Em desenvolvimento / arquitetura planejada:** Angular, HTML e PostgreSQL (além de futura integração com API de IA para geração dinâmica de perguntas).

## Como executar localmente

### Pré-requisitos

- Java JDK instalado (com `javac` e `java` disponíveis no terminal).

### Passo a passo

1. Clone o repositório:

```bash
git clone https://github.com/Thierriventura/Study_Quest.git
cd Study_Quest
```

2. Compile o projeto:

```bash
javac Main.java
```

3. Execute no terminal:

```bash
java Main
```

## Exemplo de uso no terminal

```text
=== BATALHA INICIADA ===

Para derrotar o Dragao de Java voce precisa acertar a pergunta.

--- Rodada 1 ---
Pergunta: O que e um objeto em Java?
1) Instancia de uma classe
2) Um tipo primitivo de dado
Sua resposta (1 ou 2): 1

Acertou! Voce causou 50 de dano ao dragao.
Sua vida: 100
Vida do dragao: 0

--- STATUS FINAL ---
Parabens! Voce derrotou o Dragao de Java e venceu a partida!
```

## Estrutura atual

```text
Study_Quest/
└── Main.java   # Classes Personagem e Main (loop da batalha e quiz no terminal)
```

## Próximos passos

- [ ] Separar classes de domínio e lógica do jogo em pacotes/arquivos próprios.
- [ ] Persistir banco de perguntas, histórico de partidas e pontuação no PostgreSQL.
- [ ] Integrar as telas em Angular e HTML a uma API REST em Java.
- [ ] Adicionar sistema de níveis, pontuação e novos bosses.
- [ ] Integrar API de IA para gerar perguntas personalizadas por tema.

## Autor

**Thierri Lopes** — [GitHub](https://github.com/Thierriventura) · [LinkedIn](https://www.linkedin.com/in/thierri-lopes-a41189180/)
