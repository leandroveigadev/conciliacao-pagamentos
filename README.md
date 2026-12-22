# Conciliação de Pagamentos

## O que é

Conciliação de pagamentos é o processo de comparar os pagamentos que o meu
sistema registrou com o que realmente entrou na conta (extrato do banco,
adquirente ou gateway). O objetivo é achar diferenças: pagamento registrado e
não recebido, valor divergente, lançamento duplicado ou recebimento sem
registro correspondente.

## Por que Rust

Escolhi Rust pela segurança de tipos e pelo controle de erros. Em conciliação,
um erro de tipo ou de arredondamento vira dinheiro errado, e o compilador me
ajuda a evitar esse tipo de falha antes de executar o código.

## Estado atual

Honestamente: o projeto está no começo.

- Existe a estrutura inicial (projeto Cargo, edição 2024).
- A CLI está em construção. Hoje o `main.rs` só imprime "Hello, world!".
- Ainda **não** existe leitura de arquivos, regra de conciliação ou relatório.

Nada além disso deve ser considerado pronto.

## Como rodar

```bash
cargo run
```

## Como testar

```bash
cargo test
```

Antes de abrir um PR, também rodo `cargo fmt` e `cargo clippy`, os mesmos
passos da CI.
