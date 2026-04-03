# typescript-estudos

Repositório para estudos de TypeScript.

## Sumário

1. Visão geral
2. Pré-requisitos
3. Instalar Node.js (Windows)
4. Instalar Visual Studio Code
5. Instalar extensão Code Runner
6. Configurar execução TypeScript
7. Estrutura do repositório
8. Glossário de tópicos

---

## 1. Visão geral

Este projeto reúne exemplos de TypeScript organizados por tema, desde conceitos básicos (tipos primitivos e variáveis) até recursos avançados (generics, decoradores, namespaces, etc.).

## 2. Pré-requisitos

- Ter conexão com internet.
- Editor de código (recomendado: Visual Studio Code).
- Node.js instalado.

## 3. Instalar Node.js (Windows)

1. Acesse https://nodejs.org/.
2. Clique em "LTS" (recomendado) para baixar.
3. Execute o instalador e mantenha as opções padrão (inclui npm).
4. Verifique no terminal:
   - `node -v`
   - `npm -v`

## 4. Instalar Visual Studio Code

1. Acesse https://code.visualstudio.com/.
2. Baixe e instale a versão para Windows.
3. Abra o projeto no VS Code (`File > Open Folder...`).

## 5. Instalar extensão Code Runner

1. No VS Code, abra a aba de extensões (`Ctrl+Shift+X`).
2. Busque por `Code Runner` (autor: Jun Han) e instale.
3. Uma vez instalada, você pode rodar um arquivo com o botão de "Run Code" ou `Ctrl+Alt+N`.

## 6. Configurar execução TypeScript no Code Runner

1. Crie a pasta `.vscode` na raiz do projeto, se necessário.
2. Crie/edite `.vscode/settings.json` com:

```json
{
  "code-runner.executorMap": {
    "typescript": "npx sucrase-node"
  },
  "code-runner.runInTerminal": true
}
```

3. Instale dependências do projeto (pasta raiz):

```bash
npm install -D typescript sucrase
npx tsc --init
```

4. Para rodar um arquivo TS direto no Code Runner, abra o arquivo `*.ts` e clique em "Run Code".

## 7. Estrutura do repositório

- `1. Tipos primitivos/` - exemplos de number, string, boolean, null, undefined, symbol
- `2.tipos typescript/` - topics como annotation, array, tuple, enum, any, unknown, void, never
- `3.laços de iteração/` - if/else, switch, loops
- `4.Funções/` - funções, parâmetros opcionais, parâmetros padrão, retorno, rest
- `5.Classes/` - classes, modificadores, herança, static, abstract
- `6.Interfaces/` - interface básica e extends
- `7.tipos avançados/` - intersection, type guards, type assertion, etc.

## 8. Glossário de tópicos

1. Tipos primitivos:
  - 1.1. Number
  - 1.2. String
  - 1.3. Boolean
  - 1.4. Null
  - 1.5. Undefined
  - 1.6. Symbol

2. Tipos de variáveis e operadores:
  - 2.1. variáveis
    - 2.1.1. var
    - 2.1.2. let
    - 2.1.3. const
  - 2.2. Operadores:
    - 2.2.1. Aritméticos
    - 2.2.2. Lógicos
    - 2.2.3. De comparação
    - 2.2.4. Ternários

3. Estruturas de controle:
  - 3.1. Condicionais:
    - 3.1.1. if
    - 3.1.2. else
    - 3.1.3. else if
    - 3.1.4. switch
  - 3.2. loops:
    - 3.2.1. For
    - 3.2.2. while
    - 3.2.3. do...while

4. Funções:
  - 1.7.1. Declaração
  - 1.7.2. Parâmetros opcionais
  - 1.7.3. Parâmetros padrão
  - 1.7.4. Retorno de tipos

5. Tipo de dados e Estruturas de dados.
  - 5.1. Tipos primitivos:
    - 5.1. number
    - 5.2. string
    - 5.3. boolean
    - 5.4. null
    - 5.5. undefined
    - 5.6. symbol
  - 5.2. Arrays:
    - 5.2.1. Criação
    - 5.2.2. Acesso
    - 5.2.3. Iteração
    - 5.2.4. Métodos úteis
  - 5.3. Tuplas:
    - 5.3.1. Criação
    - 5.3.2. Acesso
    - 5.3.3. Iteração
  - 5.4. Enums:
    - 5.4.1. Criação
    - 5.4.2. Uso em switch/case
    - 5.4.3. Acesso às chaves e valores
  - 5.5. Any:
    - 2.5.1. Uso para valores dinâmicos ou desconhecidos
  - 5.6. Void:
    - 2.6.1. Uso em funções sem retorno
  - 5.7. Never:
    - 2.7.1. Uso em funções que nunca terminam

6. Funções, arrow functions e callbacks.
  - 3.1. Tipos de função:
    - 3.1.1. Declaração
    - 3.1.2. Expressão
    - 3.1.3. Arrow function
  - 3.2. Arrow functions:
    - 3.2.1. Declaração
    - 3.2.2. Uso do this
    - 3.2.3. Parâmetros opcionais
  - 3.3. Callbacks:
    - 3.3.1. Uso em funções assíncronas

7. Programação Orientada a Objetos
  - 7.1. Classes e Objetos:
    - 7.1.1. Declaração
    - 7.1.2. Construtores
    - 7.1.3. Métodos
    - 7.1.4. Propriedades
    - 7.1.5. Modificadores de acesso
  - 7.2. Herança:
    - 7.2.1. Declaração
    - 7.2.2. Uso do super
    - 7.2.3. Modificadores de acesso
  - 7.3. Polimorfismo:
    - 7.3.1. Declaração
    - 7.3.2. Uso em funções
  - 7.4. Interfaces:
    - 7.4.1. Declaração
    - 7.4.2. Implementação
    - 7.4.3. Extensão
    - 7.4.4. Propriedades opcionais
    - 7.4.5. Somente leitura
  - 7.5. Módulos e namespaces.
    - 7.5.1. Módulos:
      - 7.5.1.1. Exportação
      - 7.5.1.2. Importação
      - 7.5.1.3. Exportação padrão
    - 7.5.2. Namespaces:
      - 7.5.2.1. Declaração
      - 7.5.2.2. Uso de namespaces aninhados
    - 7.5.3. Importação e exportação de módulos:
      - 7.5.3.1. Import
      - 7.5.3.2. Export
      - 7.5.3.3. Importação dinâmica
    - 7.5.4. Modificadores de visibilidade:
      - 7.5.4.1. public
      - 7.5.4.2. private
      - 7.5.4.3. protected

8. Tipagem avançada
  - 8.1. Tipos genéricos:
    - 8.1.1. Declaração
    - 8.1.2. Uso em funções e classes
  - 8.2. Union types:
    - 8.2.1. Declaração
    - 8.2.2. Uso em parâmetros e variáveis
  - 8.3. Intersection types:
    - 8.3.1. Declaração
    - 8.3.2. Uso em tipos compostos
  - 8.4. Type aliases:
    - 8.4.1. Declaração
    - 8.4.2. Uso em tipos complexos
    - 8.4.3. Modificadores de acesso
  - 8.5. Type inference:
    - 8.5.1. inferência de tipos implícita em declarações de variáveis
  - 8.6. Type Guards e Type Assertion
    - 8.6.1. Type Guards: Declaração, uso com typeof, instanceof, in
    - 8.6.2. Type Assertion: Declaração, uso em tipos desconhecidos ou genéricos
  - 8.7. Type Casting
    - 8.7.1. Declaração
    - 8.7.2. Converter tipos explicitamente
  - 8.8. Conditional Types
  - 8.9. Mapped Types
  - 8.10. Satisfies Operator

9. Decoradores e metadados.
  - 9.1. Decoradores
    - 9.1.1. Declaração
    - 9.1.2. Uso em classes
    - 9.1.3. Métodos e propriedades

10. Metadados:
  - 10.1. Criação
  - 10.2. Acesso aos metadados em tempo de execução
  - 10.3. Uso de decoradores em classes
  - 10.4. Métodos e propriedades: exemplos práticos 8.Type Guards e Type Assertion.

---

## Como usar

1. Abra cada pasta/demostrações e execute o arquivo correspondente com Code Runner.
2. Teste e modifique para entender o comportamento do TypeScript.
3. Consulte a documentação oficial em https://www.typescriptlang.org/docs/ para aprofundar.

