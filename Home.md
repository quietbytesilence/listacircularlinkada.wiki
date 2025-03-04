_Welcome to the listacircularlinkada wiki!_

Explicando os dois arquivos principais (`listas_feitas_com_listas.py` e `Script.py`), suas funcionalidades e como eles funcionam internamente.

---

# Wiki do Projeto: Lista Circular Simplesmente Encadeada Não Ordenada

Esta Wiki fornece uma visão detalhada sobre os arquivos do projeto, suas funcionalidades e como eles operam. O projeto consiste em dois arquivos principais:

1. **`listas_feitas_com_listas.py`**: Uma implementação básica de uma lista usando a estrutura de lista do Python, com funcionalidades para adicionar, remover e exibir elementos.
2. **`Script.py`**: Uma implementação mais avançada de uma lista circular simplesmente encadeada não ordenada, com um menu interativo para manipulação da lista.

---

## 1. Arquivo: `listas_feitas_com_listas.py`

Este arquivo é uma implementação simples de uma lista usando a estrutura de lista do Python. Ele serve como uma introdução ao conceito de listas e operações básicas, como adicionar, remover e exibir elementos.

### Funcionalidades

1. **Adicionar no Início**:
   - **Função**: `adicionar_inicio(valor)`
   - **Descrição**: Adiciona um elemento no início da lista.
   - **Implementação**: Usa o método `insert(0, valor)` da lista do Python para inserir o valor na primeira posição.

2. **Adicionar no Fim**:
   - **Função**: `adicionar_fim(valor)`
   - **Descrição**: Adiciona um elemento no fim da lista.
   - **Implementação**: Usa o método `append(valor)` da lista do Python para adicionar o valor ao final da lista.

3. **Remover Item**:
   - **Função**: `remover_item(valor)`
   - **Descrição**: Remove um elemento específico da lista, se ele existir.
   - **Implementação**: Usa o método `remove(valor)` da lista do Python. Se o valor não for encontrado, exibe uma mensagem de erro.

4. **Esvaziar Lista**:
   - **Função**: `esvaziar_lista()`
   - **Descrição**: Remove todos os elementos da lista.
   - **Implementação**: Usa o método `clear()` da lista do Python para esvaziar a lista.

5. **Exibir Lista**:
   - **Função**: `mostrar()`
   - **Descrição**: Exibe todos os elementos da lista, juntamente com seus endereços de memória e o endereço do próximo elemento.
   - **Implementação**: Usa a função `hex(id(i))` para obter o endereço de memória de cada elemento e exibe as informações formatadas.

### Como Funciona Internamente

- **Lista de Dados**: A lista `data` armazena os elementos.
- **Endereços de Memória**: A função `mostrar()` calcula os endereços de memória de cada elemento e exibe o endereço do próximo elemento, simulando uma lista encadeada.
- **Loop Principal**: O programa entra em um loop infinito, onde o usuário pode escolher entre as opções do menu para manipular a lista.

---

## 2. Arquivo: `Script.py`

Este arquivo implementa uma **lista circular simplesmente encadeada não ordenada** usando uma estrutura de nós (`Node`). Ele oferece funcionalidades avançadas, como adicionar no início e no fim, remover elementos por valor, esvaziar a lista e exibir a lista.

### Funcionalidades

1. **Adicionar no Fim**:
   - **Função**: `add_at_end(data)`
   - **Descrição**: Adiciona um novo nó com o valor fornecido no final da lista.
   - **Implementação**:
     - Se a lista estiver vazia, o novo nó é o último e aponta para si mesmo.
     - Caso contrário, o novo nó é inserido após o último nó e se torna o novo último nó.

2. **Adicionar no Início**:
   - **Função**: `add_at_start(data)`
   - **Descrição**: Adiciona um novo nó com o valor fornecido no início da lista.
   - **Implementação**:
     - Se a lista estiver vazia, o novo nó é o último e aponta para si mesmo.
     - Caso contrário, o novo nó é inserido antes do primeiro nó e o último nó aponta para ele.

3. **Remover Elemento por Valor**:
   - **Função**: `remove(data)`
   - **Descrição**: Remove todos os nós que contêm o valor especificado.
   - **Implementação**:
     - Percorre a lista circular, removendo os nós que correspondem ao valor.
     - Atualiza os ponteiros `next` dos nós adjacentes para manter a integridade da lista.

4. **Esvaziar Lista**:
   - **Função**: `clear()`
   - **Descrição**: Remove todos os nós da lista.
   - **Implementação**: Define o último nó como `None`, efetivamente esvaziando a lista.

5. **Exibir Lista**:
   - **Função**: `display()`
   - **Descrição**: Exibe todos os nós da lista, mostrando o endereço de memória, o valor e o endereço do próximo nó.
   - **Implementação**: Percorre a lista circular a partir do primeiro nó e exibe as informações de cada nó.

### Como Funciona Internamente

- **Classe `Node`**:
  - Cada nó contém dois atributos:
    - `data`: O valor armazenado no nó.
    - `next`: Um ponteiro para o próximo nó na lista.
  - O último nó da lista aponta para o primeiro nó, formando um ciclo.

- **Classe `ListaCircularSimplesmenteEncadeadaNaoOrdenada`**:
  - Mantém uma referência para o último nó da lista (`self.last`).
  - Implementa métodos para adicionar, remover, esvaziar e exibir a lista.

- **Menu Interativo**:
  - O menu permite ao usuário interagir com a lista circular, escolhendo entre as opções disponíveis.
  - O terminal é limpo após cada operação para melhorar a experiência do usuário.

---

## Comparação entre os Dois Arquivos

| Característica                     | `listas_feitas_com_listas.py`                          | `Script.py`                                           |
|------------------------------------|-------------------------------------------------------|------------------------------------------------------|
| **Estrutura de Dados**             | Lista do Python                                       | Lista Circular Simplesmente Encadeada                |
| **Adicionar no Início**            | Usa `insert(0, valor)`                                | Implementação manual com nós                         |
| **Adicionar no Fim**               | Usa `append(valor)`                                   | Implementação manual com nós                         |
| **Remover Elemento**               | Usa `remove(valor)`                                   | Implementação manual com atualização de ponteiros    |
| **Esvaziar Lista**                 | Usa `clear()`                                         | Define `self.last = None`                            |
| **Exibir Lista**                   | Exibe endereços de memória simulados                  | Exibe endereços de memória reais e ponteiros         |
| **Complexidade**                   | Simples, usando estruturas nativas do Python          | Complexa, com implementação manual de nós e ponteiros|

---

## Conclusão

O projeto demonstra duas abordagens diferentes para trabalhar com listas:
1. **Usando Listas do Python**: Uma implementação simples e direta, ideal para entender operações básicas.
2. **Usando Lista Circular Simplesmente Encadeada**: Uma implementação mais complexa e eficiente, que simula o comportamento de uma lista encadeada em baixo nível.

Ambas as implementações são úteis para entender conceitos fundamentais de estruturas de dados e manipulação de listas em Python.