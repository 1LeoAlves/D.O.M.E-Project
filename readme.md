# D.O.M.E — Jogo Empresarial de Gestão e Sobrevivência

## Descrição

D.O.M.E é um jogo empresarial 2D desenvolvido como projeto acadêmico de Engenharia de Software.

O sistema simula um ambiente de sobrevivência em outro planeta, onde o jogador deve administrar recursos, estruturas e sistemas defensivos para manter uma base operacional.

O projeto aplica conceitos de:
- Gestão de recursos
- Simulação empresarial
- Progressão de dificuldade
- Arquitetura orientada a objetos
- Engenharia de Software aplicada a jogos digitais

---

# Objetivo

Desenvolver uma aplicação interativa capaz de simular processos de gerenciamento estratégico em ambiente hostil, utilizando mecânicas de gameplay voltadas à tomada de decisão e administração de recursos limitados.

---

# Tecnologias Utilizadas

| Tecnologia | Finalidade |
|---|---|
| Unity | Engine principal |
| C# | Lógica do sistema |
| GitHub | Versionamento |
| Figma | Prototipação |
| Windows Build | Plataforma alvo |

---

# Funcionalidades

## Sistema de Recursos
- Controle de oxigênio
- Gerenciamento de energia
- Coleta de metal
- Captação de água

## Sistema de Agricultura
- Plantio
- Irrigação
- Produção de oxigênio

## Sistema de Defesa
- Torreta automática
- Reparação do domo
- Progressão de inimigos

## Sistema de Progressão
- Rodadas incrementais
- Escalonamento de dificuldade
- Eventos aleatórios

## Sistema de Persistência
- Save/Load local
- Controle de progresso

---

# Arquitetura do Sistema

O projeto foi desenvolvido utilizando arquitetura modular baseada em orientação a objetos.

## Principais módulos:
- GameManager
- ResourceManager
- EnemyManager
- WaveSystem
- PlantSystem
- DefenseSystem
- UIManager
- SaveSystem

Cada módulo possui responsabilidade isolada, reduzindo acoplamento e facilitando manutenção do código.

---

# Requisitos Funcionais

- Coletar recursos
- Construir estruturas
- Gerenciar oxigênio
- Defender a base
- Controlar progressão por rodadas
- Salvar e carregar partidas

---

# Requisitos Não Funcionais

- Desenvolvimento em Unity + C#
- Execução offline
- Arquitetura orientada a objetos
- Interface responsiva
- Persistência local
- Compatibilidade com Windows

---

# Modelagem

O sistema possui documentação de Engenharia de Software contendo:
- Casos de Uso
- Diagrama de Casos de Uso
- Diagrama de Classes
- DER / MER
- DFD Nível 0
- DFD por Evento
- Diagrama de Atividades
- Diagrama de Contexto
- Dicionário de Dados

---

# Processo de Testes

## Testes realizados
- Testes funcionais
- Testes internos
- Testes de estabilidade
- Testes de gameplay
- Testes de regressão

---

# Implantação

O jogo foi exportado em formato standalone para Windows.

## Processo
1. Build gerada na Unity
2. Versionamento via GitHub
3. Publicação em nuvem
4. Distribuição do executável

itch.io: https://ileonrd.itch.io/dome

---

# Estrutura do Projeto

```plaintext
DOME/
│
├── Assets/
├── Scripts/
├── Scenes/
├── Prefabs/
├── UI/
├── Sprites/
├── Saves/
└── Documentation/
