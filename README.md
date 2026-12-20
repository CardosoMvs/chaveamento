# Pontos Corridos — Chaveamento

Página única (HTML + CSS + JavaScript, sem dependências) para organizar o campeonato de pontos corridos entre amigos.

## Como funciona

- **Jogadores padrão:** Marcos, Eduardo, Gustavo, Kayo, Luiz e João (os nomes podem ser editados na página).
- **Ida e volta por padrão:** 10 rodadas e 30 jogos, todos contra todos. O returno repete os confrontos com os mandos invertidos.
- **Rodadas automáticas:** geradas pelo método do círculo — cada time enfrenta todos, uma vez em cada mando.
- **Placares:** preencha os campos `×` de cada jogo; a classificação é recalculada na hora.
- **Classificação:** pontos, vitórias, empates, derrotas, gols pró, gols contra, saldo e PTS.
- **Critérios de desempate:** PTS, vitórias, saldo de gols, gols pró e nome.
- **Salvamento automático:** tudo fica guardado no navegador usado (localStorage). O botão **Zerar placares** limpa os resultados.
- **Extras:** de 2 a 12 jogadores, opção de turno único e layout responsivo para celular.

## Como usar

1. Abra o site (ou o `index.html` no computador).
2. Confira os nomes dos jogadores (edite se precisar).
3. Depois de cada jogo, digite o placar nos dois campos ao lado dos nomes.
4. A tabela de classificação atualiza sozinha. Os dados continuam salvos ao fechar a página.

## Publicar no GitHub Pages

1. Envie o `index.html` (e este `README.md`) para a raiz do repositório `CardosoMvs/chaveamento`, na branch `main`.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`. Salve.
4. Em cerca de 1 minuto o site fica disponível em:

   `https://cardosomvs.github.io/chaveamento/`

O arquivo precisa se chamar `index.html` para abrir direto na raiz do site.

## Observações

- Os placares ficam salvos apenas no navegador/dispositivo em que foram preenchidos. Para ver em outro celular, é preciso preencher de novo (ou seria necessário um backend ou um link compartilhável).
- Não há servidor, banco de dados nem dependências externas: é só o `index.html`.
