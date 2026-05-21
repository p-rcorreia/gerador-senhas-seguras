# Gerador de Senhas Seguras

Aplicacao de terminal em Java para gerar senhas aleatorias com alto nivel de entropia, usando `SecureRandom` do pacote `java.security`.

![Demonstracao do gerador de senhas](./assets/gerador-de-senhas.gif)

## Repositorio

[gerador-senhas-seguras](https://github.com/p-rcorreia/gerador-senhas-seguras.git)

## Objetivo

Criar um gerador de senhas seguras com tamanho definido pelo usuario, aplicando uma classe apropriada para cenarios de seguranca da informacao.

## Conceitos praticados

- `SecureRandom` para numeros aleatorios criptograficamente fortes
- Entropia na geracao de senhas
- `StringBuilder` para montagem eficiente da senha
- `Scanner` para leitura de dados via terminal
- Validacao de parametro para evitar tamanho invalido
- Encapsulamento dos caracteres disponiveis em uma constante `private static final`

## Funcionalidades

- Solicita o comprimento da senha pelo terminal
- Gera senhas com letras maiusculas e minusculas
- Inclui numeros e simbolos especiais
- Usa `SecureRandom` para reduzir previsibilidade
- Rejeita comprimentos menores ou iguais a zero

## Como executar

No terminal, dentro desta pasta:

```bash
javac GeradorDeSenhas.java
java GeradorDeSenhas
```

Depois informe o tamanho desejado, por exemplo:

```txt
Digite o comprimento da senha desejada: 12
Senha Gerada: k9#Qa>1mZ@p2
```

## Aprendizado principal

Este projeto conecta Java com seguranca da informacao. A classe `SecureRandom` e indicada quando a aleatoriedade precisa ser mais forte do que a fornecida por geradores comuns, como em senhas, tokens e chaves.

A ideia de entropia aparece aqui como o nivel de imprevisibilidade da senha: quanto maior o conjunto de caracteres e o comprimento escolhido, mais dificil tende a ser descobrir a senha por tentativa.

## Aplicacao futura

Este conhecimento sera reutilizado no projeto [Front-end para Gerador de Senhas Seguras](../04-frontend-gerador-senhas), onde a regra de negocio de geracao segura sera conectada a uma interface grafica.

## Status

Concluido.
