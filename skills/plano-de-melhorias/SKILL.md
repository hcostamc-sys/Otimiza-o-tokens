---
name: plano-de-melhorias
description: Transforma uma lista de críticas, bugs ou pedidos de melhoria de qualquer projeto (app APK, site, script, CLP, planilha, documento) em MELHORIAS.md e PLANO.md, agrupando os itens por área ou arquivo, ordenando por dependência e risco e gerando um prompt pronto para cada sessão de correção, para economizar tokens. Use sempre que o usuário listar vários problemas ou melhorias para corrigir num projeto, disser "tenho várias críticas", "muitas correções", "monta o MELHORIAS.md", "faz o PLANO.md", "organiza essas melhorias", "como dividir as correções em sessões", ou quiser registrar falhas novas encontradas no teste, mesmo que não cite a skill.
---

# Plano de melhorias

Esta skill organiza muitas correções de um projeto em grupos pequenos, cada um resolvido numa sessão curta. O motivo é custo e qualidade:

- **Tudo de uma vez** incha a sessão, a qualidade cai no fim e um erro contamina o resto.
- **Um item por sessão** faz o Claude reler os mesmos arquivos toda vez.
- **Em grupos por área** cada grupo lê os arquivos uma vez e resolve vários itens.

O `PLANO.md` funciona como memória entre sessões: cada sessão começa com `/clear`, lê o plano e já sabe o que fazer, sem explorar o projeto do zero.

Nesta skill você **não altera código**. Só escreve `MELHORIAS.md` e `PLANO.md`. As correções acontecem depois, em sessões separadas, usando os prompts que você gerar.

## Escolha o modo

Veja o que o usuário trouxe e siga o modo correspondente. Se ele pediu tudo de uma vez, faça A e depois B.

| Situação | Modo |
|---|---|
| Críticas soltas no chat, num print, num áudio transcrito, num arquivo qualquer | **A: montar MELHORIAS.md** |
| Já existe MELHORIAS.md e falta o plano | **B: montar PLANO.md** |
| Testou depois de um grupo e achou falhas novas, ou quer acrescentar itens | **C: atualizar** |

Os modelos exatos dos dois arquivos estão em `references/modelos.md`. Leia esse arquivo antes de escrever qualquer um deles.

## Modo A: montar MELHORIAS.md

1. Separe cada crítica em um item próprio. Uma frase com dois problemas vira dois itens, porque cada item precisa poder ser marcado como feito sozinho.
2. Reescreva cada item de forma objetiva: **onde** (tela, arquivo, função, aba), **o que acontece hoje** e **o que deveria acontecer**. Mantenha as palavras do usuário quando forem claras; não invente comportamento que ele não descreveu.
3. Classifique: tipo (bug, visual, texto, desempenho, nova função, segurança) e prioridade (alta = trava, perde dado, risco de segurança ou impede uso; média = atrapalha; baixa = estética ou conforto).
4. Se houver print ou anexo, registre o nome do arquivo no item (campo Evidência).
5. O que estiver ambíguo a ponto de mudar a correção, marque `[precisa esclarecer]` e reúna **todas** as dúvidas numa única pergunta no fim, numeradas. Perguntar item por item gasta mais idas e vindas. Ambiguidade pequena: declare a suposição no próprio item e siga.
6. Numere os itens em sequência (M01, M02...). Esses números nunca mudam, mesmo que itens sejam removidos, para o plano e os commits continuarem apontando para o item certo.

## Modo B: montar PLANO.md

Este é o trabalho que corresponderia à "sessão de planejamento". Se o ambiente tiver modo plano (Shift+Tab no Claude Code), sugira usá-lo, mas não dependa disso.

### 1. Conheça a estrutura gastando pouco

Você precisa saber quais arquivos cada item toca, não entender o projeto inteiro. Use, nesta ordem, e pare assim que souber o bastante:

- listagem de pastas limitada (ex.: `git ls-files | head -200`, ou `find . -maxdepth 3 -type f` excluindo `build/`, `node_modules/`, `.gradle/`, `dist/`, `.git/`);
- busca por nomes de telas, textos visíveis ou mensagens de erro citados nos itens (`grep -rl "texto do botão" src/`);
- leitura só de trechos curtos quando a busca não bastar.

Evite ler arquivos inteiros, rodar build e abrir logs nesta etapa. Se não houver acesso ao código (o usuário só descreveu o app), agrupe por tela ou funcionalidade e avise que os arquivos ficam "a confirmar" na sessão do grupo.

### 2. Agrupe

- Junte itens que mexem nos **mesmos arquivos ou na mesma tela**. Esse é o critério principal, porque é o que evita releitura.
- Tamanho alvo: 3 a 6 itens ou o que caiba numa sessão sem inchar. Um item grande (refatoração, nova função extensa) pode ser um grupo sozinho.
- Itens de natureza perigosa (banco de dados, migração, permissões, pagamentos, segurança, lógica que comanda máquina) ficam em grupo próprio, mesmo que pequenos, para serem testados isoladamente.

### 3. Ordene

1. Primeiro o que **outros itens dependem** (ex.: corrigir o modelo de dados antes das telas que o usam).
2. Depois bugs de prioridade alta.
3. Depois mudanças de risco alto, cedo, enquanto o restante do código ainda está estável e é fácil isolar a causa se algo quebrar.
4. Por último visual, texto e conforto.

Registre a dependência explicitamente ("depende do Grupo 1") para a sessão saber que não pode começar antes.

### 4. Critérios de pronto

Para cada item, escreva um critério verificável por quem testa o app/projeto, não pelo Claude: "ao girar a tela, o formulário mantém os dados digitados". Evite "funcionar corretamente".

### 5. Verificação com saída enxuta

Descubra como o projeto é verificado (build, testes, lint, compilação) olhando arquivos de configuração (`build.gradle`, `package.json`, `pyproject.toml`, `Makefile`...). Escreva no plano o comando com a saída filtrada, porque logs de build (principalmente Gradle) têm milhares de linhas e cada linha que entra no histórico custa token em todas as mensagens seguintes. Exemplos em `references/modelos.md`. Se não houver build (documento, planilha, projeto de CLP sem toolchain local), escreva qual é a verificação manual.

### 6. Prompts por grupo

Para cada grupo gere o prompt pronto para colar após `/clear`, no formato do modelo. O prompt deve mandar: ler só a seção do grupo no PLANO.md e os arquivos listados, fazer os itens, rodar a verificação mostrando só erros, marcar os itens como feitos e fazer commit com os números dos itens.

## Modo C: atualizar

- Falha nova encontrada no teste vira item novo no MELHORIAS.md com o próximo número livre e uma nota "encontrado após Grupo N".
- Item que voltou a falhar: não crie outro número. Mude o status para `reaberto` e descreva o que ainda falha.
- No PLANO.md, encaixe itens novos num grupo ainda não feito da mesma área. Se todos os grupos daquela área já foram feitos, crie um grupo novo no fim. Não reescreva grupos já concluídos; o histórico ajuda a achar a causa se algo regredir.

## Ao terminar

Responda curto no chat: quantos itens, quantos grupos, a ordem com uma linha de motivo cada, e as dúvidas pendentes (se houver). Não repita o conteúdo dos arquivos no chat, porque isso dobra o custo sem acrescentar nada.

Lembre o usuário do ciclo, em uma ou duas linhas: `/clear` → colar o prompt do grupo → testar ele mesmo → falhas voltam via modo C.
