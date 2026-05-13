# Miniguia de Estudos: Fundamentos e Conceitos do Docker 🐳

## 🎯 Contexto e Objetivos
Este repositório foi criado para o desafio da DIO sobre Inteligência Ativa. O objetivo é utilizar o **NotebookLM** para sintetizar conceitos de Docker, focando em arquitetura de containers e comandos básicos.

## 📚 Curadoria de Fontes
Utilizei as seguintes fontes para alimentar a IA:
*   [Red Hat - O que é Docker?](https://www.redhat.com/pt-br/topics/containers/what-is-docker)
*   [Playlist YouTube - Curso de Docker](https://www.youtube.com/playlist?list=PLg7nVxv7fa6dxsV1ftKI8FAm4YD6iZuI4)
*   [Green Tecnologia - Guia Docker](https://www.green.com.br/blog/docker/)

## 🧠 Engenharia de Prompts e Aprendizados
Aqui registrei como interagi com o NotebookLM:

1. **Prompt:** "Explique a diferença entre Imagem e Container usando uma analogia."
   - *Resultado:* A IA comparou a Imagem a uma receita de bolo e o Container ao bolo pronto. Foi muito eficaz.
2. **Prompt:** "Liste os comandos de rede do Docker citados na playlist do YouTube."
   - *Dificuldade:* Inicialmente a IA confundiu com comandos de Linux puro. Precisei refinar o prompt pedindo especificamente por `docker network`.

## 📖 Miniguia de Estudo (Entrega Final)

### Resumo Estruturado
O Docker resolve o problema do "na minha máquina funciona". Ele empacota a aplicação e suas dependências em um container leve.
[Imagem de Docker Architecture]

### Glossário
- **Imagem:** Snapshot estático do ambiente.
- **Container:** Instância viva da imagem.
- **Volume:** Onde os dados são salvos para não sumirem.

### Prompts Úteis para Revisão
- "Crie um quiz de 5 perguntas sobre Docker Compose baseado nas fontes."
