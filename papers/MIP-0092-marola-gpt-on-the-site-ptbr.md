<!-- Paper Fabric template (h0ffmann/closed-source, MIT); prose in Português Técnico Controlado (kayquer/portugues-tecnico-controlado, MIT, v1.3.0). Build: pandoc 3.7 and XeLaTeX twice, with that repository's template.tex:
pandoc --citeproc --number-sections --top-level-division=section --fail-if-warnings -s
--template template.tex -t latex --bibliography MIP-0092-refs.bib --metadata abstract-title=Resumo. -->

---
title: "marolaGPT no marola.dev"
subtitle: "Uma caixa de respostas fundamentadas no corpus, servida da máquina do mantenedor"
author:
  - name: Matheus Hoffmann
    orcid: 0009-0009-1056-7661
    affiliation: Escola Politécnica, Universidade Federal do Rio de Janeiro; marola
date: 2026-11-28
version: "MIP-0092 · Draft"
lang: pt-BR
babel: brazil
papersize: a4
fontsize: 11pt
geometry:
  - top=25mm
  - bottom=25mm
  - left=28mm
  - right=28mm
keywords: [marola, marolaGPT, recuperação aumentada por geração, Ollama, Hugging Face, linguagem controlada, segurança]
abstract: |
  O marola.dev ganha uma caixa de respostas. O visitante escreve uma pergunta sobre o mar, a praia ou a água. A resposta é um parágrafo curto, no idioma da página, seguido dos títulos e dos endereços dos documentos do corpus que a fundamentam. O modelo é o marola-gpt, um adaptador LoRA publicado no Hugging Face e servido pelo Ollama na máquina do mantenedor. O servidor do site é a única porta pública. Ele controla a sessão, os limites, o registro e a recusa. A versão 1 responde apenas a partir do corpus curado, nunca a partir da memória do modelo, e nunca dá orientação de segurança. Este documento descreve a arquitetura, a camada de recuperação, os controles de abuso, a implantação e os critérios de aceite. A proposta correspondente é o MIP-0092.
---

# Introdução

O marola.dev mostra, para cada praia de uma área, as condições do mar calculadas de três em três
horas. O mapa é determinístico e não usa modelo de linguagem. O visitante lê a nota, o vento, a onda
e a qualidade da água. Se ele quiser entender um termo, hoje ele sai do site.

Este trabalho acrescenta uma caixa de respostas ao site. O visitante pergunta o que é uma corrente
de retorno, por que a água fica marrom depois da chuva, ou o que o marola faz. A resposta vem do
corpus curado do projeto, com as fontes à vista. A caixa não substitui o cartão da praia. Ela
explica o vocabulário e aponta para o cartão quando a pergunta é sobre o mar de hoje.

A caixa usa o modelo do próprio projeto. O marola-ml treina o marola-gpt, um adaptador LoRA sobre o
Tucano-2b4, um modelo aberto de 2,44 bilhões de parâmetros treinado em português do Brasil
[@marolaML]. Em 28 de dezembro de 2026, o Hugging Face já mostrava a versão 0.3.0, um adaptador sobre
um modelo de 30 bilhões (Muse Glimmer 1.5), ainda sem GGUF. Esse modelo é grande demais para o
plano original. A escolha do modelo e da máquina está em aberto. O modelo é publicado no Hugging Face e servido pelo Ollama na máquina do mantenedor,
chamada piabrota3. O tráfego público entra pelo servidor do site, em piabrota2, e chega à máquina do
modelo por uma rede privada.

O texto tem dez seções. A seção 2 descreve o que já existe. A seção 3 fixa os requisitos. A seção 4
apresenta a arquitetura. A seção 5 detalha a camada de recuperação, que dá ao modelo o contexto
especializado. A seção 6 trata de segurança, abuso e registros. A seção 7 descreve a implantação. A
seção 8 define a avaliação. A seção 9 lista as limitações. A seção 10 conclui.

# O que já existe

Quatro peças existem e nenhuma está ligada às outras. Esta seção descreve cada peça e o que falta.

**O widget.** O arquivo `chat.js` do site lê a variável `window.MAROLA_CHAT_ENDPOINT`. O valor
gravado no repositório é vazio. Quando o valor é vazio, o script termina e nenhum botão aparece. O
MIP-0033 construiu o widget e deixou o endereço para o mantenedor [@marolaMIP0033].

**O modelo.** O marola-ml treina, funde e publica o marola-gpt [@marolaML]. O script
`finetune/merge_export.py` funde o adaptador na base e gera três arquivos GGUF: f16, Q4_K_M e Q8_0.
O fluxo `marola-gpt-publish.yml` envia os arquivos ao Hugging Face. A versão 0.1.0 ainda não foi
publicada. O repositório no Hugging Face responde com os arquivos da versão 0.0.1, um nanoGPT por
caractere.

**O servidor de respostas.** O aplicativo tem o comando `--serve-chat`, que responde a `GET /health`
e a `POST /ask` na porta 8787. O comando usa a resposta do corpus, com o rodapé de segurança do
MIP-0022. O servidor escuta em todas as interfaces, e o MIP-0033 registra isso como um problema
conhecido [@marolaMIP0033].

**O servidor do site.** O marola.dev é servido por um servidor em Haskell, com Warp e SQLite, em
piabrota2. O servidor ouve apenas em `127.0.0.1`, atrás do nginx. Ele já tem limite de requisições
por cliente, cookie de sessão, registro em JSON, cabeçalhos de segurança e uma política de segurança
de conteúdo cujo `connect-src` é `'self'` [@marolaSite].

A peça que falta é a ligação. O widget não tem endereço. O modelo não tem caminho de serviço. O
servidor do site não conhece a caixa. A máquina do modelo não está na rede privada do site.

# Requisitos

Sete requisitos guiam o desenho. Cada um tem um critério de aceite na seção 8.

**R1 — Um comando para servir localmente.** Uma pessoa com um clone do repositório sobe o Ollama, o
modelo e o servidor com um comando. O comando não precisa de conta em nuvem.

**R2 — Uso indevido dificultado.** A caixa limita perguntas por visitante, por sessão e por hora. A
caixa registra cada pedido. A caixa recusa perguntas fora do corpus. A destilação do modelo não é
impossível; a seção 6 explica o que os controles compram e o que não compram.

**R3 — O modelo do marola-ml.** A caixa usa o marola-gpt, publicado no Hugging Face, e não um
modelo de terceiro. A versão do modelo fica fixada.

**R4 — Acesso restrito ao modelo.** O Ollama aceita chamadas apenas do site em marola.dev e do
próprio computador. Nenhum outro endereço alcança a porta do modelo.

**R5 — Sessões registradas.** Cada sessão e cada turno ficam gravados em SQLite. O endereço IP é
gravado como hash com sal mensal. O texto da pergunta e o texto da resposta ficam gravados por 90
dias.

**R6 — Spam e abas concorrentes contidos.** Dez abas abertas produzem um fluxo, não dez. Um segundo
pedido concorrente na mesma sessão recebe `429`. O limite global protege a máquina.

**R7 — piabrota3 hoje, NixOS depois.** A primeira versão roda na máquina Linux do mantenedor. A
migração para o NixOS e para o repositório `piabrota/nix-os` copia a mesma unidade, sem redesenho.

# Arquitetura

A arquitetura tem três saltos e três fronteiras. A Tabela 1 mostra o caminho.

**Tabela 1 — O caminho de um pedido.**

| Salto | Origem | Destino | Fronteira |
|---|---|---|---|
| 1 | navegador do visitante | `marola.dev` · `/api/chat` | origem pública, TLS |
| 2 | servidor do site, piabrota2 | aplicativo `--serve-chat`, piabrota3 | rede privada, token |
| 3 | aplicativo, piabrota3 | Ollama, piabrota3 | `127.0.0.1` |

O navegador nunca chama a máquina do modelo. O servidor do site é a única superfície pública. O
servidor do site e o aplicativo são as duas únicas peças que guardam o token. A máquina do modelo não tem porta aberta na internet.

**O servidor do site.** A rota `POST /api/chat` recebe um objeto JSON com a pergunta e o idioma (`lang`) e repassa os dois
ao aplicativo. A
rota responde com a resposta, a lista de fontes, o nome do modelo e o identificador do pedido. A
lista de fontes vem do resultado da recuperação. O servidor não lê a lista de fontes do texto do
modelo.

A rota fica na mesma origem do mapa. Por isso, a política de segurança de conteúdo não muda. O
cookie de sessão continua `__Host-msess`, com `Secure` e `SameSite`. O servidor compara `Origin` com
`Host`, como o formulário de contato já faz. Uma origem fora da lista recebe `403` antes de o corpo
ser lido.

**O aplicativo.** O comando `--serve-chat` continua sendo o serviço. Ele ganha três variáveis. A
variável `MAROLA_CHAT_BIND` fixa o endereço de escuta, `127.0.0.1` por padrão. A variável
`MAROLA_CHAT_TOKEN_FILE` aponta para o arquivo do token. A variável `MAROLA_LOCAL_LLM_MODEL` escolhe
o modelo. Sem o arquivo de token, o servidor mantém o comportamento do MIP-0033 e aceita apenas
`localhost`. A rota `/ask` passa a receber `question` e `lang`, devolve cada fonte com `title` e
`url` e interrompe o modelo depois de 18 s, antes dos 20 s do site.

**O modelo.** Um `Modelfile` no marola-ml cria o modelo no Ollama a partir do GGUF publicado. A
temperatura é 0,2. A janela de contexto é 4 096 tokens. O limite de geração é 220 tokens. O
`Modelfile` fixa a tag do GGUF, e o cartão do modelo registra a versão do corpus.

O marola-gpt é um modelo de continuação, não um modelo de conversa. O aplicativo monta um texto no
formato de continuação e termina com um marcador. O aplicativo corta a resposta no marcador
seguinte. O desenho não supõe que o modelo siga instruções.

# A camada de recuperação

Esta seção responde à pergunta central do desenho: como o modelo acessa o contexto especializado.
A resposta curta é que o modelo não acessa banco nenhum. O aplicativo recupera os trechos e os
injeta no texto enviado ao modelo. O modelo lê os trechos e escreve a resposta.

## O contrato que já existe

O aplicativo já tem o contrato. A trait `KnowledgeStore` expõe um método `search` que recebe uma
pergunta e devolve uma lista de `Passage`. Cada `Passage` carrega o título do documento, o endereço
da fonte, o texto e a pontuação. A trait `Embedder` transforma texto em vetores. A implementação
atual, `FileKnowledgeStore`, varre cerca de 60 trechos com similaridade de cosseno e faz uma chamada
de embedding por pergunta [@marolaMIP0055].

O MIP-0055 desenha o passo seguinte. O índice passa a ser um índice Lucene 10.5.1, com HNSW para os
vetores e BM25 para o texto, no mesmo arquivo. O índice roda no processo, sem servidor separado. O
registro do trecho ganha tipo, idioma, praia e um cabeçalho de contexto escrito na ingestão. O MIP
também define um conjunto de ouro com a métrica recall@k.

Há um limite técnico que decide o modelo de embedding. O Lucene aceita no máximo 1 024 dimensões
por vetor. O modelo padrão do aplicativo, `llama3.2`, produz 3 072 dimensões. O índice não aceita
esse modelo. A escolha fica entre o `nomic-embed-text`, com 768 dimensões, e o `bge-m3`, com 1 024
[@marolaMIP0055].

## A escolha para a versão 1

A versão 1 usa o `FileKnowledgeStore` que já existe. A escolha tem três razões. A primeira é que o
contrato já está testado. A segunda é que o corpus tem cerca de 60 trechos, e a varredura completa
cabe no orçamento de latência. A terceira é que a versão 1 precisa provar o caminho público antes de
trocar o índice.

A versão 1.1 troca a implementação sem trocar o contrato. A escolha vem de uma variável de
ambiente:

```
MAROLA_KNOWLEDGE_STORE=file|lucene
```
 O índice Lucene é construído fora do caminho de serviço, por um
comando de ingestão. O comando lê o corpus fixado, corta os trechos, gera os embeddings e grava o
índice. A impressão digital do índice combina o hash do corpus, o nome do modelo de embedding e a
versão do cortador. Um índice com impressão digital diferente é reconstruído, não reaproveitado.

## A alternativa sem o aplicativo

Se a caixa precisar viver fora do aplicativo, o menor armazenamento que mantém o contrato é um
arquivo SQLite. O arquivo tem três partes: uma tabela de trechos, um índice FTS5 para BM25 e uma
tabela de vetores em BLOB. A consulta funde as duas listas por posto recíproco.

**Tabela 2 — O esquema SQLite mínimo.**

| Tabela | Colunas | Papel |
|---|---|---|
| `chunks` | `id`, `text`, `doc_title`, `source_url`, `lang`, `kind`, `safety`, `beach_id`, `content_hash` | o trecho e os metadados |
| `chunk_fts` | `text`, `doc_title`, com `content='chunks'` | BM25 sobre o texto |
| `chunk_vec` | `id`, `dim`, `v` (float32, little-endian) | cosseno por força bruta |

O custo é pequeno. Dez mil trechos com 768 dimensões ocupam cerca de 30 MB. Uma consulta percorre
7,68 milhões de multiplicações, o que leva poucos milissegundos em uma CPU comum. O `sqlite-vec` é
a evolução natural quando o corpus passar de 100 mil trechos, e ele carrega no mesmo arquivo.

O PostgreSQL com pgvector e o Qdrant foram rejeitados para este tamanho. Um processo de banco e uma
porta nova não compram nada para um corpus que cabe na memória. O MIP-0055 chegou à mesma conclusão
para o aplicativo [@marolaMIP0055].

## O que entra no índice

O índice aceita o corpus curado, `knowledge/**`, as páginas revisadas do site e, quando o MIP-0054
chegar, o corpus em português. O índice recusa os PDFs de estudos enviados por visitantes, os MIPs,
o texto das issues e o arquivo de notícias.

A recusa dos estudos tem duas razões. A primeira é que o site mostra esses PDFs com o aviso "não
revisado". A segunda é que o texto de um PDF enviado por terceiro é entrada não confiável: ele pode
conter instruções para o modelo. O corpus curado tem fonte por trecho. O estudo enviado não tem.

## A montagem do contexto

O aplicativo monta o texto, não o modelo. O texto tem quatro partes. A primeira é a instrução de
idioma. A segunda é a instrução de escopo: responder apenas com base nos trechos e dizer que não
encontrou quando os trechos não bastam. A terceira são os trechos numerados, com título e endereço.
A quarta é a pergunta.

O limite é de quatro trechos. O texto recuperado é dado, não instrução. A instrução de sistema diz
isso. A guarda da seção 6.5 recusa uma resposta que cite um endereço ausente dos trechos.

# Segurança, abuso e registros

## Quem alcança o modelo

A regra "apenas marola.dev e o próprio computador" tem três camadas. Cada camada precisa valer
sozinha.

**Tabela 3 — As três camadas de controle.**

| Camada | Controle | O que ela impede |
|---|---|---|
| Rede | Ollama e o aplicativo escutam no endereço da rede privada; o firewall descarta as portas 11434 e 8787 nas demais interfaces; a ACL da rede permite apenas `tag:marola-site` para `tag:marola-gpt` | qualquer máquina que não seja piabrota2, inclusive outros nós da rede |
| Aplicativo | o aplicativo exige `Authorization: Bearer` com um token em arquivo `0600`, lido por `LoadCredential` | um processo em piabrota2 que não seja o servidor do site |
| Navegador | `OLLAMA_ORIGINS` lista `marola.dev`, `marola.piabrota.art` e `localhost`; o servidor do site confere `Origin` | uma página de outra origem que alcance a porta |

A terceira camada é a mais fraca. CORS não é autenticação. Um cliente que não é navegador ignora
`OLLAMA_ORIGINS`. A fronteira real é a rede, com a ACL por tag. A documentação do Ollama descreve
`OLLAMA_ORIGINS` como uma lista de origens de navegador, com o padrão `127.0.0.1` e `0.0.0.0`
[@ollamaFAQ]. O texto do MIP diz isso de forma explícita para que ninguém confunda a lista com um
controle de acesso.

## Os limites

Os limites protegem contra uma pessoa, contra abas abertas e contra a sobrecarga da máquina.

**Tabela 4 — Limites da versão 1.**

| O que | Limite |
|---|---|
| perguntas por visitante (endereço do cliente) | 6 em 10 min; 30 por dia |
| perguntas no total | 10 por minuto; 200 por dia |
| pedidos simultâneos | 1 por visitante; no total, 1 em resposta e 3 na fila |
| tamanho da pergunta | 500 caracteres |
| corpo do pedido | 4 KB |
| tamanho da resposta | 220 tokens |
| tempo máximo | aplicativo 18 s; site 20 s |

O excesso de um limite de taxa ou de simultaneidade recebe `429` com `Retry-After`. A fila cheia
recebe `503` com `Retry-After`. São valores iniciais para um servidor pequeno, não uma norma, e
ficam na configuração do site. Os contadores ficam na memória; reiniciar o servidor zera os
contadores.

O cookie de sessão é o mesmo em todas as abas. Por isso, dez abas abertas produzem um fluxo, não
dez. O Ollama processa um pedido por vez, com `OLLAMA_NUM_PARALLEL=1` e
`OLLAMA_MAX_LOADED_MODELS=1`. A fila do site é menor que a fila padrão de 512 pedidos do Ollama
[@ollamaFAQ].

```{=latex}
\newpage
```

## O registro

O banco do site ganha três tabelas. A tabela `chat_session` guarda a sessão. A tabela `chat_turn`
guarda o turno. A tabela `chat_block` guarda um bloqueio temporário.

**Tabela 5 — As tabelas do registro.**

| Tabela | Campos principais | Observação |
|---|---|---|
| `chat_session` | `id`, `created_at`, `last_seen`, `ip_hash`, `ua_hash`, `lang`, `turns` | o `id` é aleatório, com 128 bits, no cookie |
| `chat_turn` | `id`, `session_id`, `at`, `question`, `answer`, `sources_json`, `model`, `model_revision`, `latency_ms`, `status` | uma linha por pedido, inclusive recusa |
| `chat_block` | `ip_hash`, `until`, `reason` | bloqueio de 24 h por padrão |

O `ip_hash` é o SHA-256 do endereço com um sal mensal. O sal roda todo mês, e o sal antigo é
destruído. O endereço cru não é gravado. O registro em JSON do servidor ganha `request_id`,
`session_id`, `status` e `latency_ms`, e nunca o texto da pergunta ou da resposta.

A retenção é de 90 dias. O comando `marola-server chat-prune --days 90` apaga as linhas antigas e
mantém as contagens agregadas. O aviso de privacidade na página diz o que fica guardado e por quanto
tempo. O registro serve como prova de abuso e como amostra de qualidade. Ele não é análise de
audiência e não sai para terceiros.

## Distilação e raspagem

A distilação não é impossível. Um modelo pequeno como este, treinado em dados públicos, não
tem segredo a proteger. Os controles são econômicos e contratuais. A caixa limita o volume. A caixa
não tem endpoint em lote. A caixa não tem chave de API. O `robots.txt` veda `/api/`. Os termos vedam
a raspagem e o treino com as respostas. O registro detecta o padrão de muitas sessões com o mesmo
agente de usuário e sequências de pedidos longos, e bloqueia o hash por 24 h.

Uma pessoa determinada ainda coleta respostas. O objetivo é que o custo supere o valor. O MIP diz
isso em vez de prometer uma marca d'água que não existe. O corpus é público e o modelo é aberto; o
valor da caixa está na conveniência, não no sigilo.

## A guarda determinística

A guarda roda no aplicativo, porque só ele tem o texto dos trechos; o site recebe apenas títulos e
endereços. A guarda é léxica. Ela recusa uma resposta que introduza uma sequência de dígitos ausente dos
trechos recuperados. A exceção são os números de emergência que o rodapé acrescenta. A guarda é
grosseira de propósito. Uma recusa falsa custa uma nova pergunta. Uma aceitação falsa pode custar
uma decisão errada no mar.

A guarda também recusa uma resposta que cite um endereço ausente dos trechos. A lista de fontes é
construída pelo servidor, a partir da recuperação. O modelo não escolhe as fontes.

# Implantação

## Hoje: piabrota3 em Linux

O piabrota3 é um computador de mesa com Linux. A unidade do systemd do usuário sobe o Ollama com
cinco variáveis. `OLLAMA_HOST` fixa o endereço da rede privada. `OLLAMA_ORIGINS` lista as origens.
`OLLAMA_NUM_PARALLEL` e `OLLAMA_MAX_LOADED_MODELS` valem 1. `OLLAMA_KEEP_ALIVE` vale 30 min, para
manter o modelo quente enquanto a caixa serve.

O aplicativo sobe com `MAROLA_CHAT_BIND` no endereço da rede privada, com o modelo `marola-gpt` e
com o arquivo de token. O servidor do site recebe o endereço do aplicativo e o caminho do token. O
token não fica no ambiente nem no repositório.

## Depois: NixOS e piabrota/nix-os

A migração copia a unidade para o módulo `marola-gpt.nix`, ao lado do `marola-site.nix`. O módulo
tem oito opções: `enable`, `tailscaleTag`, `ollamaHost`, `modelTag`, `embedModel`, `chatPort`,
`tokenFile` e `allowedOrigins`. O `marola-site.nix` ganha o arquivo de credencial e o endereço do
aplicativo. A ACL fica no mesmo repositório.

A migração não muda a arquitetura. Ela troca um arquivo de unidade escrito à mão por um módulo
declarativo. A seção 8 verifica que as respostas continuam iguais.

## Um comando para o desenvolvimento local

No clone do aplicativo, o comando `just serve-chat-local` executa cinco passos. Ele confere se o
Ollama responde. Ele baixa o modelo de embedding. Ele baixa o GGUF do Hugging Face. Ele cria o
modelo no Ollama. Ele sobe o `--serve-chat` em `127.0.0.1:8787`. A opção `--no-pull` pula os passos
de rede.

No clone do site, o comando `just chat-dev` sobe o servidor com `MAROLA_CHAT_UPSTREAM` apontando
para `http://127.0.0.1:8787` e com `MAROLA_DEV=1`. O comando `just quality` continua sem rede.

# Avaliação e critérios de aceite

A avaliação tem quatro partes. A primeira é a qualidade da recuperação. A segunda é a taxa de
recusa. A terceira é a latência. A quarta é a segurança da porta.

**Recuperação.** O conjunto de ouro do MIP-0055 tem uma pergunta por documento esperado. A métrica é
recall@5. O critério é que o documento certo apareça entre os cinco primeiros em pelo menos 80% das
perguntas. O número de 80% é uma meta de projeto, não um resultado medido.

**Recusa.** O conjunto inclui perguntas fora do corpus. O critério é que a caixa recuse todas as
perguntas fora do corpus. Uma resposta inventada é uma falha, mesmo que pareça correta.

**Latência.** O critério é que 95% das respostas cheguem em até 20 s na máquina real. O número será
medido na etapa 2. Se a medição passar de 10 s, o desenho considera transmitir a resposta em fluxo.

**Porta.** O critério é que uma varredura de fora da rede privada não encontre as portas 11434 e
8787. Uma segunda máquina da rede privada, sem a tag do site, também precisa ser recusada. Um teste
com `curl` e `Origin` de outro domínio precisa receber `403`.

**Testes nomeados.** No servidor do site: `ChatSpec` e `ChatStoreSpec`. No
aplicativo: `ChatServerSpec` e `ChatGuardSpec`. No widget: o fluxo do `webapp-testing`, nos dois idiomas.

# Limitações

**O modelo é fraco.** O cartão do marola-gpt diz que ele não é um assistente. O adaptador decora o
corpus depois do passo 75. A guarda é léxica; uma paráfrase errada de um trecho certo passa.

**A máquina é de mesa.** Energia, provedor de internet e uma reinicialização no meio de uma resposta
derrubam a caixa. O widget se esconde quando o `health` falha, e o texto diz onde o modelo roda.

**O corpus ainda não tem a conferência frase a frase.** O `knowledge/README.md` registra que a
conferência contra as fontes não foi feita. A caixa não deve abrir ao público antes dessa
conferência; a etapa 1 do MIP inclui esse portão.

**A privacidade tem custo.** A pergunta e a resposta ficam guardadas por 90 dias. Um visitante pode
escrever um nome, um lugar ou um dado de saúde. O aviso diz o que fica guardado, e a caixa não tem
conta.

**O CORS engana.** A variável `OLLAMA_ORIGINS` parece uma lista de acesso e não é. A seção 6.1 diz
qual camada é a fronteira, e o teste da seção 8 prova a camada de rede.

# Conclusão

A caixa de respostas do marola.dev usa o modelo do projeto, roda na máquina do mantenedor e chega ao
visitante pelo servidor do site. O modelo não acessa banco nenhum: o aplicativo recupera os trechos
do corpus e os injeta no texto. A lista de fontes vem da recuperação, não do modelo. A guarda
recusa números e endereços que não estejam nos trechos. A rede privada, o token e o limite por
sessão contêm o abuso. O registro em SQLite guarda cada turno, com o IP em hash e retenção de 90
dias.

A versão 1 é deliberadamente pequena. O corpus tem cerca de 60 trechos. O tamanho do modelo ainda será
escolhido. O índice é uma varredura de cosseno. A versão 1.1 troca o índice pelo Lucene do MIP-0055
sem trocar o contrato. A versão 2 pode transmitir a resposta em fluxo e migrar a unidade para o
NixOS.

O critério de sucesso não é a fluência da resposta. O critério é que o visitante leia uma resposta
curta, com a fonte à vista, e que a caixa recuse o que não sabe. Uma resposta errada e confiante
sobre o mar é o risco que este desenho existe para reduzir.

# Referências {-}

::: {#refs}
:::
