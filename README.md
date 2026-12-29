# MarketFaesa

Programa desktop em Java e JavaFX para alunos da FAESA anunciarem serviços, como monitoria, aula particular, freela e design. Trabalho do curso de Análise e Desenvolvimento de Sistemas (2026).

Depois do login dá para cadastrar, buscar, editar e remover serviços.

## Como rodar

Precisa do JDK 25. Dentro de `MarketFaesa-main/Market Faesa Main`:

```bash
mvnw.cmd clean javafx:run      # Windows
./mvnw clean javafx:run        # Linux e macOS
```

No IntelliJ, abra essa mesma pasta e execute a classe `ServicoApp`.

## Como funciona

`Servico` é uma classe abstrata com duas filhas: `ServicoDigital`, que tem a plataforma (Zoom, Discord), e `ServicoPresencial`, que tem o local. Cada uma implementa `getTipo()` e `getDetalhesExtras()`, e a tabela usa esses métodos para preencher as colunas.

Não há banco de dados. Os serviços e os usuários são salvos em `servicos.dat` e `usuarios.dat` por serialização. O contador de IDs é `static` e não vai para o arquivo, por isso o `sincronizarContador()` ajusta o valor quando o programa abre.

## Limitações

- As senhas são salvas em texto puro. Não use uma senha real.
- Os serviços não têm dono, então qualquer usuário edita qualquer um.
- Não há testes.

## Autores

- Igor Hermann Salgado
- Enzo Ceglias Coutinho
- Isaque Novaes
- Arthur Nunes Berti Xavier
- Tiago Cleto de Azeredo
- Lucas de Souza Barboza
- Daniel Stieg Radaelle
