# Pontos Corridos — Chaveamento

Página única (HTML + CSS + JavaScript, sem bibliotecas externas) com duas abas: **Pontos Corridos** e **Mata-Mata**. Os placares são compartilhados via Firebase (opcional) para aparecerem para todos.

## Como funciona

- **Jogadores padrão e clubes:** Marcos (Bayern de Munique), Eduardo (FC Barcelona), Gustavo (Manchester City), Kayo (Real Madrid), Luiz (Arsenal) e João (Paris Saint-Germain). Os nomes podem ser editados na página.
- **Escudos:** os logos dos seis clubes aparecem nos cartões dos jogadores, nas partidas e na classificação.
- **Ida e volta por padrão:** 10 rodadas e 30 jogos, todos contra todos. O returno repete os confrontos com os mandos invertidos.
- **Rodadas automáticas:** geradas pelo método do círculo — cada time enfrenta todos, uma vez em cada mando.
- **Placares:** preencha os campos `×` de cada jogo; a classificação é recalculada na hora.
- **Classificação:** pontos, vitórias, empates, derrotas, gols pró, gols contra, saldo e PTS.
- **Critérios de desempate:** PTS, vitórias, saldo de gols, gols pró e nome.
- **Salvamento automático:** os dados ficam no navegador (localStorage) e, se o Firebase estiver configurado, também no banco compartilhado.
- **Zerar com senha:** o botão **Zerar placares** pede a senha `zero`. Antes de limpar, o campeonato atual é salvo em **Campeonatos anteriores**.
- **Histórico:** a seção no fim da página mostra data, formato, campeão (ou líder, se o campeonato não terminou) e a classificação final de cada campeonato encerrado.
- **Sincronização:** com a URL do Firebase preenchida, um placar lançado em um aparelho aparece nos outros em poucos segundos — inclusive o histórico.
- **Extras:** de 2 a 12 jogadores, opção de turno único e layout responsivo para celular.

## Aba Mata-Mata

- **Participantes fixos:** Kayo (Espanha), Marcos (França), Gustavo (Argentina), Eduardo (Portugal) e Luiz (Alemanha). João está fora desta chave.
- **Sorteio aleatório:** o botão **Sortear confrontos** embaralha as cinco seleções. Quatro jogam a primeira fase (dois confrontos) e uma avança direto às semifinais.
- **Ida e volta:** primeira fase, semifinais e final têm jogo de ida e jogo de volta (mando invertido). O **agregado** dos dois jogos decide quem avança; se empatar, aparecem os campos de **pênaltis**.
- **Repescagem em jogo único:** os dois perdedores da primeira fase jogam entre si uma única partida. O vencedor entra na semifinal no lugar do João; empate na repescagem também vai para os pênaltis.
- **Chave:** primeira fase/repescagem → semifinais → final (6 confrontos, 11 jogos). As vagas de quem ainda não se classificou aparecem como **“A definir”**.
- **Campeão:** ao preencher os dois jogos da final (e os pênaltis, se precisar), o campeão aparece no topo da chave.
- **Zerar / sortear de novo:** pedem a senha `zero` quando já existe placar. Sortear de novo apaga os placares e monta outra chave.
- **Sincronização:** o mata-mata usa o mesmo banco do pontos corridos, dentro da chave `cup` do documento `chaveamento` — as regras do Firebase continuam as mesmas.

## Como usar

1. Abra o site (ou o `index.html` no computador).
2. Use as abas **Pontos Corridos** e **Mata-Mata** para alternar entre os campeonatos.
3. Confira os nomes dos jogadores na aba Pontos Corridos (edite se precisar).
4. Depois de cada jogo, digite o placar nos dois campos ao lado dos nomes.
5. A tabela de classificação (e a chave do mata-mata) atualiza sozinha. Os dados continuam salvos ao fechar a página.

## Zerar e campeonatos anteriores

- A senha do botão **Zerar placares** é **`zero`** (definida em `RESET_PASSWORD` no `index.html`).
- Ao zerar, o campeonato atual é salvo em **Campeonatos anteriores** antes de os placares serem limpos.
- Se o campeonato não tiver todos os jogos, ele é arquivado como parcial e o histórico mostra **“Líder”** ou **“Sem jogos concluídos”**.
- Mudar a quantidade de jogadores ou o turno/returno também pede a senha e arquiva o campeonato atual, se houver placares.
- O **Zerar placares** do mata-mata é independente do pontos corridos: cada aba tem seus próprios placares.
- O histórico fica no mesmo banco do Firebase (quando configurado), então todos veem os campeonatos anteriores.
- A senha é uma proteção simples contra clique acidental: ela fica visível no código da página, não é autenticação de verdade.

## Placares para todos (Firebase) — recomendado

O GitHub Pages só entrega arquivos: ele não guarda dados. Para que um placar lançado em um celular apareça em todos os outros, a página usa um **Realtime Database** gratuito do Firebase. Sem essa configuração, ela funciona normalmente, mas salva só no navegador de quem preencheu.

> **Status:** já configurado para o projeto Firebase `chave-f5150` (`https://chave-f5150-default-rtdb.firebaseio.com`). Os passos abaixo ficam como referência e para o caso de trocar de projeto.

Configuração (uma vez, cerca de 3 minutos):

1. Acesse <https://console.firebase.google.com/> e entre com sua conta Google.
2. Clique em **Criar projeto**, dê um nome (ex.: `chaveamento`) e continue. Pode desativar o Google Analytics.
3. No menu lateral, abra **Build → Realtime Database → Criar banco de dados**.
4. Escolha a localização (ex.: Estados Unidos) e inicie em **modo de teste**.
5. Copie a URL que aparece no topo, parecida com:
   `https://chaveamento-abc12-default-rtdb.firebaseio.com`

   **Essa URL é só um exemplo.** A sua será diferente, com o ID do seu projeto no lugar de `abc12` (não use `xxx`). Ela só existe depois de criar o banco no passo 3. Não é para abrir essa URL no navegador: quem conversa com o banco é o site.

6. No `index.html`, procure a linha:
   ```js
   const FIREBASE_URL = "";
   ```
   e cole a URL entre as aspas, sem barra no final:
   ```js
   const FIREBASE_URL = "https://chaveamento-abc12-default-rtdb.firebaseio.com";
   ```
7. No Firebase, abra a aba **Regras** (Rules), use as regras abaixo e clique em **Publicar**:
   ```json
   {
     "rules": {
       "chaveamento": {
         ".read": true,
         ".write": true
       }
     }
   }
   ```
8. Envie o `index.html` atualizado para o GitHub. No rodapé do site deve aparecer **“Sincronizado para todos”**.

Como funciona depois de configurado:

- Quem preenche um placar envia para o banco em menos de 1 segundo.
- Os outros aparelhos buscam novidades a cada ~4 segundos (e também ao voltar para a aba).
- Se ninguém estiver com um campo em edição, a tabela se atualiza sozinha.
- O rodapé mostra **“Somente neste navegador”** quando o Firebase ainda não foi configurado e **“Sem conexão”** se o banco estiver indisponível.
- Evitem lançar placares em dois aparelhos ao mesmo tempo: a última atualização enviada prevalece.

**Atenção:** com essas regras, qualquer pessoa que tenha a URL (ela fica visível no código da página) pode ler e alterar os placares. É adequado para um campeonato entre amigos; não use para dados sensíveis.

### Se o rodapé não ficar “Sincronizado para todos”

- **“Somente neste navegador”**: a `FIREBASE_URL` ainda está vazia no `index.html` ou a versão nova ainda não foi enviada ao GitHub.
- **“Sem conexão com o Firebase — salvando aqui”**: confira se copiou a URL inteira (sem barra no final), se o banco foi realmente criado e se publicou as regras.
- Abrir a URL do banco direto no navegador não mostra o campeonato e pode exibir “Firebase error” — isso é normal. Para conferir o banco, abra `SUA_URL/chaveamento.json` (com o sufixo `.json`); deve aparecer o JSON dos placares ou `null`.
- Se você criou o projeto mas não encontra a URL: no console do Firebase, abra **Realtime Database**; ela fica no topo da árvore de dados.

## Publicar no GitHub Pages

1. Envie o `index.html`, este `README.md` e a pasta `assets/` (com os escudos) para a raiz do repositório `CardosoMvs/chaveamento`, na branch `main`.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`. Salve.
4. Em cerca de 1 minuto o site fica disponível em:

   `https://cardosomvs.github.io/chaveamento/`

O arquivo precisa se chamar `index.html` para abrir direto na raiz do site.

## Observações

- Sem a URL do Firebase, os placares ficam salvos apenas no navegador/dispositivo em que foram preenchidos.
- Com Firebase configurado, os dados ficam no banco do seu projeto e todos que abrirem o site veem os mesmos placares.
- A página não usa bibliotecas externas: é o `index.html`, os escudos em `assets/logos/` e, quando configurado, o Realtime Database do Firebase via REST.
- Os escudos foram obtidos do football-data.org e são marcas dos respectivos clubes, usados aqui apenas para identificar os times do campeonato entre amigos.
