# Linguagem dProg

Interpretador simples para uma linguagem de programação minimalista com sintaxe própria, implementado em Python.

## Sobre o projeto

Este repositório contém um interpretador baseado em um pequeno compilador/interpréte para uma linguagem de script chamada RM. O projeto resolve o problema de executar programas escritos em uma linguagem customizada, com suporte a expressões aritméticas, variáveis, impressão de resultados e uma estrutura de controle `SWITCH`.

O objetivo é demonstrar a construção de um analisador léxico, parser, árvore de sintaxe abstrata (AST) e avaliador em Python, além de um shell de execução de arquivos `.rm`.

## Tecnologias utilizadas

- Python 3

## Arquitetura / Estrutura do projeto

A organização do projeto é simples e concentrada em um único módulo de compilação e um shell de execução.

Estrutura principal:

```text
.
├── Compiler
│   ├── rpm.py
│   ├── shell.py
│   └── switch.rm
```

- `Compiler/rpm.py`: implementa o analisador léxico (lexer), parser, estrutura de nós da AST e avaliador.
- `Compiler/shell.py`: script de execução de arquivos `.rm`, lê o arquivo linha a linha e executa cada linha não vazia.
- `Compiler/switch.rm`: exemplo de script que demonstra variáveis, `SWITCH`, `CASE`, `DEFAULT` e `PRINT`.

## Funcionalidades implementadas

- Leitura e tokenização de operadores básicos: `+`, `-`, `*`, `/`, `(`, `)` e `=`.
- Suporte a números inteiros e ponto flutuante.
- Variáveis com atribuição e acesso em expressões.
- Impressão de valores com `PRINT <expressão>`.
- Estrutura condicional `SWITCH <expressão> CASE <valor> <statement> ... DEFAULT <statement>`.
- Tratamento de erros de caractere inválido, sintaxe e execução.

## Pré-requisitos

- Python 3 instalado no sistema.

## Instalação

Não há dependências externas além do próprio Python.

1. Clone o repositório:

```bash
git clone <url-do-repositorio>
```

2. Navegue até a pasta do projeto:

```bash
cd Linguagem-dProg
```

## Configuração

Não há variáveis de ambiente ou arquivos de configuração necessários.

## Execução

Execute o interpretador com um arquivo `.rm` como argumento.

```bash
python Compiler\shell.py Compiler\switch.rm
```

No Linux/macOS, o comando equivalente é:

```bash
python3 Compiler/shell.py Compiler/switch.rm
```

O script `shell.py` processa cada linha não vazia do arquivo de entrada de forma sequencial.

## Build

Não existe processo de build neste projeto. O interpretador é executado diretamente via Python.

## Testes

Não foram encontrados testes automatizados no repositório.

## API / Backend

Não há backend ou API implementados neste projeto.

## Banco de dados

Não há integração com banco de dados.

## Autenticação

Não há autenticação implementada.

## Desenvolvimento

Para modificar ou estender o projeto, edite `Compiler/rpm.py` para alterar a gramática, a AST ou o avaliador. O arquivo `Compiler/shell.py` pode ser ajustado para melhorar o modo de leitura e execução de scripts.

### Pontos de extensão possíveis

- suporte a blocos multi-line e delimitação de escopo;
- inclusão de mais comandos além de `PRINT` e `SWITCH`;
- suporte a comentários e estruturas de repetição.

## Status do projeto

Projeto funcional como um interpretador minimalista de linguagem RM, com execução de scripts linha a linha e suporte a expressões, variáveis e `SWITCH`.

## Licença

Não foi possível identificar uma licença no repositório.
