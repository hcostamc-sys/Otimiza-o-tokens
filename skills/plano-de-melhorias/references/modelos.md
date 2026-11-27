# Modelos dos arquivos

## MELHORIAS.md

```markdown
# Melhorias — <nome do projeto>

Atualizado em: <AAAA-MM-DD>
Status possíveis: aberto · feito · reaberto · descartado

| Nº | Prioridade | Tipo | Status |
|----|-----------|------|--------|
| M01 | alta | bug | aberto |
| M02 | média | visual | aberto |

## M01 — <título curto>
- **Onde:** <tela / arquivo / função / aba>
- **Hoje:** <o que acontece>
- **Esperado:** <o que deveria acontecer>
- **Evidência:** <print_login.png, trecho do log, "nenhuma">
- **Notas:** <suposição feita, [precisa esclarecer], "encontrado após Grupo 2">

## M02 — ...

## Dúvidas pendentes
1. M04: <pergunta objetiva, com as opções se houver>
```

A tabela no topo existe para que a sessão de correção saiba o estado geral lendo poucas linhas.

## PLANO.md

```markdown
# Plano — <nome do projeto>

Atualizado em: <AAAA-MM-DD>
Fonte dos itens: MELHORIAS.md

## Como usar
1. `/clear`
2. Cole o prompt do próximo grupo pendente.
3. Teste você mesmo antes do próximo grupo. Falha nova → item novo no MELHORIAS.md.

## Verificação do projeto
- Comando: `<comando com saída filtrada>`
- Se o comando falhar sem mostrar erro: `<mesmo comando> 2>&1 | tail -30`

## Visão geral
| Grupo | Itens | Área | Depende de | Risco | Status |
|-------|-------|------|-----------|-------|--------|
| 1 | M03, M07 | modelo de dados | — | alto | pendente |
| 2 | M01, M05, M09 | tela de login | 1 | médio | pendente |

---

## Grupo 1 — <área>
- **Itens:** M03, M07
- **Arquivos prováveis:** `app/src/main/java/.../Usuario.kt`, `.../UsuarioDao.kt`
- **Por que nesta ordem:** <ex.: o Grupo 2 usa o campo novo>
- **Cuidados:** <ex.: não apagar dados já salvos; fazer migração>

**Critérios de pronto**
- [ ] M03: <comportamento verificável pelo usuário>
- [ ] M07: <...>

**Prompt da sessão** (colar depois de `/clear`):
> Leia em PLANO.md apenas a seção "Grupo 1" e a seção "Verificação do projeto", e em MELHORIAS.md apenas os itens M03 e M07. Abra só os arquivos listados no grupo; se precisar de outro, procure com busca antes de ler inteiro. Faça os itens. Rode a verificação e me mostre só os erros, se houver. Ao terminar, marque os critérios cumpridos no PLANO.md, mude o status dos itens no MELHORIAS.md para "feito" e faça commit com a mensagem "Grupo 1: M03, M07". Não mexa em itens de outros grupos; se notar outro problema, anote como item novo no MELHORIAS.md.

## Grupo 2 — ...
```

## Comandos de verificação com saída enxuta

Adapte ao que o projeto realmente usa. Confirme o nome da tarefa/script no arquivo de configuração antes de escrever no plano.

- **Android (Gradle):** `./gradlew assembleDebug -q --console=plain 2>&1 | grep -E -A3 "^e: |error:|FAILURE|What went wrong" | head -60`
- **Node / web:** `npm run build --silent 2>&1 | grep -iE -A2 "error" | head -40`
- **Python:** `python -m pytest -q --tb=short 2>&1 | tail -30`
- **Flutter:** `flutter analyze --no-pub 2>&1 | grep -E "error" | head -40`
- **Sem build** (documento, planilha, CLP sem toolchain local): verificação manual descrita em passos curtos.

O `grep` esconde o código de saída do build. Por isso o plano sempre traz a segunda linha ("se falhar sem mostrar erro, `tail -30`").
