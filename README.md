# Stroop por Voz — Teste digital de interferência cor‑palavra

Aplicação web de **arquivo único** (HTML/JS/CSS, sem dependências de build) para administração do **Teste de Stroop** com **resposta vocal**, cronometria por *voice key* digital e exportação de dados prontos para análise. Funciona como **PWA** e pode ser hospedada no GitHub Pages ou aberta localmente.

O tempo de reação (RT) é medido por detecção do início da fala via Web Audio (energia do microfone), de forma **independente da nuvem e funcional offline**. A codificação da resposta (qual cor foi falada) usa reconhecimento de fala do navegador apenas para o **conteúdo**, nunca para o tempo.

---

## Sumário

- [Recursos](#recursos)
- [Como usar](#como-usar)
- [Compatibilidade de navegadores](#compatibilidade-de-navegadores)
- [Paradigma e estímulos](#paradigma-e-estímulos)
- [Parâmetros configuráveis](#parâmetros-configuráveis)
- [Cronometria e nota metodológica](#cronometria-e-nota-metodológica)
- [Métricas calculadas](#métricas-calculadas)
- [Exportação de dados](#exportação-de-dados)
- [Dicionário de dados (CSV de tentativas)](#dicionário-de-dados-csv-de-tentativas)
- [Análise em R](#análise-em-r)
- [Limitações](#limitações)
- [Referências](#referências)
- [Licença](#licença)
- [Como citar](#como-citar)

---

## Recursos

- **Arquivo único** `stroop-voz.html` — sem servidor, sem instalação, sem dependências em tempo de execução (a geração de PDF carrega `jsPDF` sob demanda, com *fallback* para impressão do navegador quando offline).
- **Resposta por voz** com *voice key* digital (Web Audio / `AnalyserNode`, RMS) para o RT, e **Web Speech API** para codificar a cor falada.
- **Modo teclado/toque** como alternativa (teclas `1`–`4`) para navegadores sem reconhecimento de fala ou sem microfone — preserva a cronometria.
- **Três condições**: congruente, incongruente e neutra (controle de características de baixo nível).
- **Calibração de ruído** de fundo e **sensibilidade ajustável** do disparo de voz.
- **Revisão manual** das tentativas (reclassificação de acerto/erro/omissão) antes de exportar.
- **Exportação** em PDF (laudo), JSON (completo), CSV de tentativas (formato *long*) e CSV de métricas.
- Interface bilíngue de estímulos (PT‑BR, PT‑PT, EN‑US, ES‑ES) e palco de teste *distraction‑free*.
- Respeita `prefers-reduced-motion` e foco visível (acessibilidade).

---

## Como usar

### Online (GitHub Pages)

1. Faça *fork* ou *clone* deste repositório.
2. Em **Settings → Pages**, publique a partir do *branch* desejado.
3. Acesse a URL gerada. O reconhecimento de fala e o microfone exigem **HTTPS** — o GitHub Pages já fornece.

### Local

- Abrir `stroop-voz.html` diretamente no navegador funciona para o **modo teclado**.
- Para **microfone/voz**, é necessário um contexto seguro (HTTPS ou `localhost`). Exemplo:

```bash
# Python 3
python3 -m http.server 8000
# depois acesse http://localhost:8000/stroop-voz.html
```

### Fluxo de administração

1. **Configuração** — dados do participante e parâmetros do teste.
2. **Calibração** — medição do ruído de fundo em silêncio e teste de voz.
3. **Prática** — tentativas de aquecimento (com *feedback* opcional).
4. **Teste** — palco escuro com medidor de voz ao vivo e leitura de RT.
5. **Resultados** — métricas, gráfico, revisão manual e exportação.

---

## Compatibilidade de navegadores

| Recurso | Chrome / Edge | Firefox | Safari |
|---|:---:|:---:|:---:|
| RT por voz (Web Audio) | ✅ | ✅ | ✅ |
| Codificação da cor por fala (Web Speech API) | ✅ (requer internet) | ❌ | ⚠️ limitado |
| Modo teclado/toque | ✅ | ✅ | ✅ |

> O reconhecimento de fala da Web Speech API é processado na nuvem no Chrome/Edge e **exige conexão com a internet**. Em navegadores sem suporte, o RT por voz continua funcionando, mas a acurácia não é codificada automaticamente — use o **modo teclado** ou revise as tentativas manualmente.

---

## Paradigma e estímulos

- **Quatro cores‑tinta:** vermelho (`#ff5252`), azul (`#5b8cff`), verde (`#2fd27a`), amarelo (`#ffd43b`).
- **Condições:**
  - **Congruente** — a palavra nomeia a própria cor da tinta (ex.: *azul* em tinta azul).
  - **Incongruente** — a palavra nomeia outra cor (ex.: *azul* em tinta vermelha).
  - **Neutra** — sequência de `X` com comprimento equiparado ao de uma palavra de cor, controlando características visuais de baixo nível.
- A tarefa do participante é **nomear a cor da tinta**, ignorando a palavra.
- A ordem é embaralhada com restrição de **no máximo 2 tentativas consecutivas** da mesma cor‑tinta; a condição anterior é registrada para o cálculo do efeito Gratton.

---

## Parâmetros configuráveis

| Parâmetro | Padrão | Faixa |
|---|---:|---|
| Tentativas por condição | 20 | 4–80 |
| Tentativas de prática (total) | 12 | 0–36 |
| Fixação (ms) | 500 | 0–2000 |
| Janela máxima de resposta (ms) | 2000 | 600–6000 |
| Intervalo entre estímulos – ISI (ms) | 500 | 0–2000 |
| Piso de RT válido (ms) | 200 | 0–800 |
| Sensibilidade da detecção de voz | 4,0× | 2–10× |
| *Feedback* de acerto na prática | ligado | — |
| Idioma do reconhecimento | pt‑BR | pt‑BR, pt‑PT, en‑US, es‑ES |

Com os valores padrão, o protocolo tem **60 tentativas de teste** (20 × 3 condições) mais **12 de prática**, alinhado às recomendações de versões digitais trial‑by‑trial.

---

## Cronometria e nota metodológica

O RT é estimado pelo **cruzamento de um limiar de energia do microfone** (*voice key* digital):

```
limiar = max( ruídoBase × sensibilidade ,  ruídoBase + 4·σ ,  0.008 )
```

O *loop* de detecção roda em `requestAnimationFrame`, com resolução temporal de ~1 quadro (**≈16 ms**).

> **Atenção metodológica.** *Voice keys* de amplitude podem antecipar ou atrasar o início acústico real em dezenas de milissegundos, especialmente em fonemas de baixa energia inicial (Kessler et al., 2002; Vogel et al., 2007). Há também um limite inferior de efeito detectável fora do laboratório. Recomenda‑se ambiente silencioso, calibração cuidadosa e **revisão manual das tentativas** antes de usar os escores para fins clínicos ou de pesquisa.

A **acurácia** depende do acerto do reconhecedor de fala; tentativas não codificadas são sinalizadas e podem ser reclassificadas manualmente na tela de resultados.

---

## Métricas calculadas

Calculadas sobre tentativas **corretas, válidas e acima do piso de RT**:

- **RT médio e desvio‑padrão** por condição.
- **Efeito de interferência** = RT(incongruente) − RT(neutro).
- **Efeito de facilitação** = RT(neutro) − RT(congruente).
- **Acurácia** por condição.
- **Escore de interferência de acurácia** = acurácia(neutra) − acurácia(incongruente).
- **Efeito Gratton / *Conflict Adaptation* (CSE)** — matriz 2×2 condição‑anterior × condição‑atual (cC, cI, iC, iI).
- **Inverse Efficiency Score (IES)** = RT / acurácia, por condição.
- **Distribuição de RT** — quantis P10, P25, P50, P75, P90.

---

## Exportação de dados

Os arquivos são nomeados `stroop_<id>_<carimbo-de-data>`:

| Formato | Arquivo | Conteúdo |
|---|---|---|
| **PDF** | `stroop_<id>_<data>.pdf` | Laudo com identificação, métricas e efeitos. |
| **JSON** | `stroop_<id>_<data>.json` | Objeto completo: participante, configuração, calibração de áudio, todas as tentativas e métricas. |
| **CSV — tentativas** | `stroop_<id>_<data>_tentativas.csv` | Formato *long*, uma linha por tentativa. |
| **CSV — métricas** | `stroop_<id>_<data>_metricas.csv` | Agregado por condição. |

---

## Dicionário de dados (CSV de tentativas)

| Coluna | Descrição |
|---|---|
| `participant_id` | Identificador do participante. |
| `session_datetime` | Data e hora da sessão (ISO). |
| `block` | Bloco (`practice` ou `test`). |
| `local_index` | Índice da tentativa dentro do bloco. |
| `trial_index` | Índice global da tentativa. |
| `condition` | `congruent`, `incongruent` ou `neutral`. |
| `word` | Palavra apresentada (ou sequência de `X` na condição neutra). |
| `ink_color` | Cor da tinta apresentada. |
| `expected_color` | Resposta correta esperada (= `ink_color`). |
| `detected_color` | Cor inferida a partir da fala/tecla. |
| `transcript` | Transcrição bruta do reconhecedor (quando aplicável). |
| `response_source` | Origem da resposta (`voice` ou `keyboard`). |
| `onset_method` | Método de detecção do início da resposta. |
| `rt_ms` | Tempo de reação em milissegundos. |
| `correct` | Acerto (`1`/`0`). |
| `omission` | Omissão / sem resposta na janela (`1`/`0`). |
| `prev_condition` | Condição da tentativa anterior (para o efeito Gratton). |
| `excluded_rt` | RT excluído da agregação (`1`/`0`). |
| `exclude_reason` | Motivo da exclusão (piso, omissão, erro etc.). |
| `manual_edit` | Tentativa reclassificada manualmente (`1`/`0`). |

---

## Análise em R

Exemplo mínimo para reproduzir os principais efeitos a partir do CSV de tentativas:

```r
library(dplyr)

df <- read.csv("stroop_part_2026.csv", stringsAsFactors = FALSE)

validas <- df %>%
  filter(block == "test", correct == 1, excluded_rt == 0)

# RT médio por condição
rt <- validas %>%
  group_by(condition) %>%
  summarise(n = n(), rt_medio = mean(rt_ms), dp = sd(rt_ms), .groups = "drop")

# Efeitos clássicos
interferencia <- with(rt, rt_medio[condition == "incongruent"] -
                            rt_medio[condition == "neutral"])
facilitacao   <- with(rt, rt_medio[condition == "neutral"] -
                            rt_medio[condition == "congruent"])

cat(sprintf("Interferência: %.0f ms | Facilitação: %.0f ms\n",
            interferencia, facilitacao))
```

> Para intervalos de confiança por *bootstrap* e o efeito Gratton (CSE) com modelo misto, recomenda‑se complementar com `boot`/`afex` usando a coluna `prev_condition`.

---

## Limitações

- O *voice key* de amplitude tem viés conhecido na estimativa do início acústico; trate o RT absoluto com cautela e privilegie **contrastes intra‑sujeito** entre condições.
- A codificação automática da resposta exige Chrome/Edge **com internet**; em outros contextos, use o modo teclado ou a revisão manual.
- Como **PWA de arquivo único**, a instalação básica funciona, mas o *cache* offline pleno exige um `service worker` (`sw.js`) hospedado — não registrável a partir de *blob*. Em hospedagem HTTPS (ex.: GitHub Pages) isso é facilmente resolvido.
- Não substitui instrumentos normatizados nem laudo profissional; destina‑se a pesquisa e uso clínico assistido por avaliação humana.

---

## Referências

- Stroop JR. Studies of interference in serial verbal reactions. *J Exp Psychol.* 1935;18(6):643–662.
- Golden CJ. *Stroop Color and Word Test.* Stoelting; 1978.
- Regard M, Strauss E, Knapp P. (Victoria version, 1981).
- Kessler B, Treiman R, Mullennix J. Phonetic biases in voice key response time measurements. *J Mem Lang.* 2002.
- Vogel AP, Maruff P, Snyder PJ, Mundt JC. Standardization of pitch‑range settings in voice acoustic analysis. *Behav Res Methods.* 2007.

---

## Licença

Sugestão: **MIT** (ou a licença de sua preferência). Crie um arquivo `LICENSE` na raiz do repositório.

---

## Como citar

> Brandão PRP. *Stroop por Voz — teste digital de interferência cor‑palavra* (v1.0). Disponível em: \<URL do repositório\>. ORCID: 0000‑0002‑1191‑2078.

*(Ajuste autoria, ano e URL conforme necessário.)*
