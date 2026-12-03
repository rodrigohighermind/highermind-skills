# Playbook · build

Feature ou refactor autorizado. Do pedido ao diff comprovado, sem cerimônia e sem perder o fio em trabalho longo.

## 1. Tamanho decide o processo

| Tamanho | Processo |
|---|---|
| Até ~1 hora, 1 a 3 arquivos | Critério + implementar + provar, inline. Sem plano escrito. |
| Várias fatias, várias horas | Plano curto no repo (`docs/plans/<slug>.md`), execução fatia a fatia. |
| Plano grande e estável, fatias independentes | Plano + um subagente por fatia + review em dois estágios (seção 4). |

Cerimônia proporcional. Plano para mudança de 20 linhas é desperdício; trabalho de 6 horas sem plano perde o fio na compactação.

## 2. Plano

Escrito para um executor competente sem nenhum contexto do projeto. Cada fatia tem:

```text
### Fatia N · <nome>
Arquivos:  path exato (criar | alterar)
Faz:       o que muda, em 1 a 3 linhas
Teste:     qual teste nasce ou muda (seguir a regra de testes da skill)
verify:    comando exato + resultado esperado
```

Regras:

- Fatia é uma mudança coerente e verificável sozinha. Se o `verify:` dela não consegue falhar de forma útil, está grande ou vaga demais.
- Fatia vertical: entrega comportamento observável, não "camada".
- Ordem por dependência e risco: o que pode invalidar o plano vai primeiro.
- Nada de "tratar erros adequadamente" ou "adicionar validação": dizer qual erro, qual validação.
- Decisão de produto que aparece no plano vai para o Owner antes de executar, não no meio.

## 3. Execução inline

Uma fatia por vez: implementar, rodar o `verify:`, ler a saída. Commit quando a mudança é coerente e verificada, não por cronômetro, mensagem `tipo(escopo): descrição`. Fatia que falha não avança: corrigir e rodar o `verify:` de novo, sozinho; se a mesma falha resiste a três tentativas com hipóteses diferentes, aplicar o playbook debug ou replanejar, nunca devolver o erro ao Owner como se fosse decisão dele. Desvio do plano é declarado e registrado no próprio plano.

**Bruto pesado se ignora pela pasta, e o stage se confere antes do commit.** Repo que recebe arquivo grande de fora (vídeo, áudio, download, dump, modelo) ignora a pasta de entrada inteira, e a lista de extensões é só a segunda barreira: todo contêiner de vídeo e de áudio (`mkv`, `mp4`, `webm`, `mov`, `m4a`, `wav`) mais os parciais de download (`*.part` e afins). Antes de `git add -A` ou `git add .` nesse repo, conferir o que vai entrar: `git status --short` sem nenhum arquivo dessas classes e, depois do add, o maior arquivo do stage abaixo do teto do projeto. Porquê: lista de extensões está sempre um formato atrás da próxima ferramenta, e um único bruto no stage trava o empacotamento e fica no histórico mesmo depois de apagado. Prova: um arquivo de extensão que a lista não conhece, criado na pasta de entrada, não aparece em `git status --short`; e `git diff --cached --name-only -z | xargs -0 du -k | sort -n | tail -1` mostra o maior arquivo do stage antes de cada commit. Bruto que já entrou em commit não publicado sai refazendo o commit, não com um commit de remoção por cima.

## 4. Execução com subagentes

Usar quando o plano é grande, as fatias são independentes e o contexto principal precisa ficar limpo para coordenar.

**Brief do subagente** (é o único contexto que ele terá):

```text
Objetivo:     a fatia, com o critério de sucesso
Contexto:     paths relevantes, convenções do repo, o que já foi decidido
Limites:      arquivos que pode tocar; o que é proibido (escopo, destrutivo, deps novas)
Prova:        o verify: exato que precisa rodar e colar no relatório
Relatório:    arquivos alterados, saída do verify, desvios, dúvidas
```

**Review em dois estágios**, nesta ordem, depois de cada fatia:

1. **Conformidade com a spec:** o diff faz exatamente o que a fatia pede? Nada a menos, nada a mais? Linha fora do escopo é defeito.
2. **Qualidade:** correção, segurança, simplicidade, padrões do repo, testes reais (não teste que passa sem exercitar o código).

O revisor recebe o diff e a fatia, não a conclusão do implementador. Problema crítico volta para correção antes da próxima fatia.

**Nunca confiar no relatório.** `git diff` + rodar o `verify:` no contexto principal. "Subagente disse que passou" não é evidência.

Paralelismo só para fatias que não compartilham arquivo nem estado. Na dúvida, sequencial.

**Várias sessões no mesmo repo.** Cada repo tem uma sessão dona. A sessão visitante (outro agente, outro projeto que precisa de um ajuste ali) deixa a mudança no working tree, sem commit, sem install e sem deploy, e avisa a dona com os arquivos e os trechos que tocou. A dona faz commits separados por autor: primeiro só os próprios trechos, selecionados por hunk (`git add -p`, ou `git diff -U0` filtrado e `git apply --cached --unidiff-zero` quando os trechos estão no mesmo arquivo), depois os da visitante em commit próprio, com a autoria declarada. Porquê: commit que mistura dois autores não se reverte nem se revisa por intenção, e install feito pela visitante publica trabalho pela metade da dona. Prova: `git diff --cached` antes de cada commit mostra só os trechos de um autor, e `git status` limpo no fim mostra que nada da outra sessão se perdeu.

## 4b. Trabalho em segundo plano

Vale para qualquer produto com fila, job ou processamento longo.

- **Lote nunca bloqueia o que é ao vivo.** Filas separadas por prioridade (ao vivo, interativo, lote). O lote cede a cada unidade de trabalho, nunca segura o recurso pela tarefa inteira. A prioridade se prova sob carga: com o lote cheio, a tarefa ao vivo começa no tempo prometido.
- **Job longo tem checkpoint e retomada.** Progresso persistido por unidade; reinício (deploy, install, crash) retoma do último checkpoint, não do zero. Matar o processo no meio do job e conferir a retomada faz parte do aceite.
- **Simular tempo real quando o real não está disponível.** Sem permissão ou hardware (microfone, câmera, sensor), um produtor simulado reproduz exatamente o formato e a cadência do real (arquivo crescendo em tempo real, eventos no ritmo do dispositivo) e mede atraso, prioridade sob carga e tempo até o resultado final. O teste remove só o que criou, por id ou sufixo próprio, conferindo o conjunto de arquivos antes de apagar. A simulação mede o pipeline, não prova a captura: feature de captura só é declarada pronta depois de abrir o dispositivo real no app instalado (regra em `ship.md` §3 · Desktop · Callback de tempo real).
- **Parse de formato externo é estrutural.** Importador de texto, log ou export de terceiro acha a estrutura (onde começa o corpo: primeiro carimbo de tempo, seção que nomeia o corpo) e é testado com amostras reais de cada fonte. Lista de palavras proibidas para filtrar cabeçalho é caso, não causa: o próximo cabeçalho tem a mesma forma do conteúdo.
- **Opção de ferramenta externa não prova o efeito, e o deslocamento se mede na saída.** Filtro ou flag de ferramenta de mídia e dados pode ser ignorado em silêncio para um formato ou codec (no `ffprobe`, `-skip_frame nokey` não filtra em todo codec e lista todo quadro como se fosse chave). A propriedade se lê do campo que o próprio dado carrega (quadro-chave pelo flag `K` em `-show_entries packet=pts_time,flags`), e operação que pode deslocar a saída (recorte com `-c copy`, que começa no quadro-chave anterior) tem o início real medido no arquivo gerado antes de mapear qualquer tempo sobre ele. Porquê: um deslocamento não medido no começo propaga para cada marcação seguinte, e o resultado parece certo até alguém conferir o conteúdo. Prova: rodar a detecção em amostras de cada codec que o pipeline recebe e conferir que só os pacotes com flag `K` voltam; no arquivo recortado, o primeiro `pts_time` (ou a retranscrição do trecho inicial) bate com o tempo pedido dentro da tolerância declarada, ou o deslocamento medido entra no mapeamento.

## 4c. Um pipeline, uma função

Duas entradas para o mesmo resultado (ao vivo e reprocessar, import e edição, API e CLI) chamam **a mesma função** de pipeline, nunca cópias que divergem. O e2e exercita as duas entradas com o mesmo insumo e exige saída igual; foi assim que um reprocessamento sem uma etapa de formatação apareceu.

**Quem regera um artefato atualiza, no mesmo passo, toda cópia que outro estágio consome.** Passo que regrava um derivado (vídeo recortado, bundle, índice, modelo exportado) também atualiza a cópia ou o link que a prévia, o render ou o gate leem, ou esses estágios passam a ler o original direto. Cópia feita só no script de preparação inicial é bug latente: a primeira regeração deixa o consumidor no arquivo velho, e a prévia e o gate aprovam o que não é mais o produto. Porquê: o erro é silencioso, porque tudo roda verde contra o artefato antigo. Prova: depois de regerar, o hash (ou mtime e tamanho) da fonte e de cada cópia consumida batem; o gate falha se a cópia for mais antiga que a fonte.

## 5. Fechamento

- Achado do `floor_guard` (supressão `noqa`, `type: ignore`, gambiarra de `sys.path`) se corrige na causa, nunca com outra supressão. Import quebrado em script ou bench se resolve rodando com o ambiente do projeto e o pacote instalado em modo editável (`pip install -e .`, `uv run`), não editando o caminho de import.
- `floor_guard.py` mede desde o SHA do início da sessão (o hook grava em `.git/orbit-base`); sem hook, anotar `git rev-parse HEAD` antes da primeira mudança e passar `--since`.
- Reler o plano e checar fatia por fatia contra o diff final.
- Rodar o gate completo (`scripts/hm_gate.py`) e o smoke do fluxo principal.
- Plano concluído: mover decisões duráveis para `MEMORY.md`/ADR; o arquivo de plano pode ser apagado ou arquivado.
- Branch e worktree só quando o repo tem colaborador ou o Owner quer ver o diff em PR. Default é commit disciplinado na `main`.
