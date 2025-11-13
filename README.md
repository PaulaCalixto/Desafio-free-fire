# 🎮 Desafio Free Fire – Tema 2 (Nível Novato)

**Autora:** Paula Cecília Calixto Vieira  
**Faculdade:** Estácio  
**Curso:** Análise e Desenvolvimento de Sistemas  
**Disciplina:** Estrutura de Dados  
**Data:** 12/11/2025  

---

## 📝 Descrição do Projeto

Este projeto é uma implementação em linguagem **C** de um **sistema de inventário** inspirado no jogo **Free Fire**.  
O objetivo é aplicar conceitos de **estrutura de dados**, manipulação de **vetores estáticos** e **busca sequencial**.  

O sistema permite ao jogador gerenciar sua **mochila de itens**, com capacidade para até **10 elementos**, incluindo operações de:

- Inserir novos itens  
- Remover itens por nome  
- Listar todos os itens cadastrados  
- Buscar itens pelo nome  

---

## ⚙️ Funcionalidades

| Função | Descrição |
|--------|------------|
| `inserirItem()` | Adiciona um novo item à mochila (ou atualiza a quantidade se já existir). |
| `removerItem()` | Remove um item com base no nome informado. |
| `listarItens()` | Exibe todos os itens armazenados na mochila. |
| `buscarItem()` | Realiza busca sequencial por nome e mostra as informações do item. |
| `menu()` | Exibe o menu principal com as opções do sistema. |

---

## 🧱 Estrutura de Dados

O programa utiliza um **vetor estático** de tamanho fixo (`MAX_ITENS = 10`), contendo estruturas do tipo `Item`:

```c
typedef struct {
    char nome[MAX_NOME];
    char tipo[MAX_TIPO];
    int quantidade;
} Item;
🖥️ Execução do Programa
🔹 Compilar

No terminal (VS Code ou CMD), dentro da pasta do projeto:

gcc main.c -o freefire

🔹 Executar
./freefire

🔹 Exemplo de uso
=== DESAFIO FREE FIRE - MENU (Nível Novato) ===
1 - Inserir item
2 - Remover item por nome
3 - Listar itens
4 - Buscar item por nome
0 - Sair
Escolha: 1
Digite o nome do item: Kit Médico
Digite o tipo do item (arma, municao, cura, etc): cura
Digite a quantidade: 2
Item inserido com sucesso!

🧩 Tecnologias Utilizadas

Linguagem C

Compilador GCC

Ambiente de desenvolvimento: VS Code / Dev-C++

Sistema de controle de versão Git e GitHub

💡 Conceitos Envolvidos

Estruturas (struct)

Vetores estáticos

Funções e passagem de parâmetros

Entrada e saída de dados com fgets e scanf

Busca sequencial

Manipulação de strings

Controle de fluxo com switch-case

## 🏁 Conclusão

Este projeto foi desenvolvido como parte da disciplina Estrutura de Dados com o objetivo de reforçar o uso de estruturas, vetores e funções em C.
A autora aplicou boas práticas de programação, organização e documentação do código, tornando o programa simples, eficiente e didático.

✨ Desenvolvido por:

Paula Cecília Calixto Vieira
Estácio – Desenvolvimento DE SOFTWARE