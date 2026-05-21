# Gerador de Senhas Seguras

Aplicação de terminal em Java para gerar senhas aleatórias com alto nível de entropia, usando `SecureRandom` do pacote `java.security`.

![Demonstração do gerador de senhas](./assets/gerador-de-senhas.gif)

## Repositório

[gerador-senhas-seguras](https://github.com/p-rcorreia/gerador-senhas-seguras.git)

## Objetivo

Criar um gerador de senhas seguras com tamanho definido pelo usuário, aplicando uma classe apropriada para cenários de segurança da informação.

## Conceitos praticados

- `SecureRandom` para números aleatórios criptograficamente fortes
- Entropia na geração de senhas
- `StringBuilder` para montagem eficiente da senha
- `Scanner` para leitura de dados via terminal
- Validação de parâmetro para evitar tamanho inválido
- Encapsulamento dos caracteres disponíveis em uma constante `private static final`

## Funcionalidades

- Solicita o comprimento da senha pelo terminal
- Gera senhas com letras maiúsculas e minúsculas
- Inclui números e símbolos especiais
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

Este projeto conecta Java com segurança da informação. A classe `SecureRandom` é indicada quando a aleatoriedade precisa ser mais forte do que a fornecida por geradores comuns, como em senhas, tokens e chaves.

A ideia de entropia aparece aqui como o nível de imprevisibilidade da senha: quanto maior o conjunto de caracteres e o comprimento escolhido, mais difícil tende a ser descobrir a senha por tentativa.

## Aplicação futura

Este conhecimento será reutilizado no projeto [Front-end para Gerador de Senhas Seguras](../04-frontend-gerador-senhas), onde a regra de negócio de geração segura será conectada a uma interface gráfica.

## Status

Concluído.
