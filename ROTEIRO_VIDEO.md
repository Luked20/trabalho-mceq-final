# Roteiro do vídeo – Projeto Final MCEQ 12576

**Equipe:** Arthur Sebastian Guarniz de Castro · Lucas Anelli Bissi
**Duração-alvo:** ~9:00 (limite: 10:00; o que passar de 10:00 não é avaliado, R11)
**Publicação:** YouTube, **não listado**; link dentro do artigo (R5, R6)

Baseado no roteiro sugerido (Seção 7) e nos critérios de avaliação do vídeo (Seção 11):

| Critério | Peso | Como o roteiro atende |
|---|---|---|
| Clareza da mensagem | 30% | Uma pergunta, uma resposta, poucos números, todos interpretados |
| Domínio do método | 30% | Desenho, regra de decisão e leitura do efeito explicados, não só lidos |
| Honestidade sobre limitações | 20% | Bloco 4 inteiro para as ameaças, com o efeito do lote em destaque |
| Participação e organização | 20% | Divisão equilibrada (~4,5 min cada), nome na tela em cada bloco |

**Formato:** slides com a câmera de quem fala no canto. Durante cada bloco, mostrar na tela **o nome de quem está falando** (a regra exige "parte identificada"). Ritmo de ~140 palavras por minuto.

## Visão geral

| # | Bloco | Quem | Tempo | Slides |
|---|---|---|---|---|
| 1 | Problema e pergunta | Lucas | 0:00–1:00 | 1–2 |
| 2 | Base e método | Lucas | 1:00–3:30 | 3–4 |
| 3 | Resultado principal | Arthur | 3:30–6:30 | 5–7 |
| 4 | Ameaças à validade | Arthur | 6:30–8:00 | 8 |
| 5 | Conclusão | Lucas | 8:00–9:00 | 9 |
| – | Folga | – | 9:00–10:00 | – |

---

## Bloco 1 – Problema e pergunta · Lucas · 0:00–1:00

**Slide 1:** título do artigo, nomes, "MCEQ 12576 – PUC-Campinas, 2026".
**Slide 2:** a pergunta no formato GQM e as hipóteses:
- D = latência_cache − latência_sem_cache (por framework)
- H0: µ_D = 0 · H1 (unilateral): µ_D < 0

> "Oi, eu sou o Lucas, e com o Arthur a gente investigou uma recomendação que todo desenvolvedor já ouviu: 'coloca um cache que a API fica mais rápida'. O problema é que essa recomendação se apoia mais em relato do que em medição padronizada. Então a nossa pergunta foi: em frameworks web que leem dados de um banco, usar cache em memória está *associado* a menor latência média por requisição, comparado a consultar o banco direto?
>
> Para cada framework calculamos D, a latência com cache menos a latência sem cache. A hipótese nula diz que a média de D é zero. A alternativa diz que ela é menor que zero, ou seja, que com cache é mais rápido. O teste é unilateral porque ler da memória é ordens de grandeza mais rápido que ir ao banco pela rede, então só faz sentido teórico esperar redução."

## Bloco 2 – Base e método · Lucas · 1:00–3:30

**Slide 3 – A base:** TechEmpower Framework Benchmarks, Round 23 · hardware Citrine · commit `523534bb61` · licença BSD 3-cláusulas · acesso em 15/11/2026 · medido pelos mantenedores com o wrk (15 s, após aquecimento).

**Slide 4 – O desenho:**
- Diagrama pareado: `framework X → [com cache] e [sem cache] → D`
- Funil: 121 com os dois testes → −8 com erros → −2 sem latência → **111 pares**
- Regra de decisão: Shapiro-Wilk → normal? t pareado : Wilcoxon (α = 0,05)

> "A regra do trabalho proíbe coleta própria. Por isso a ideia original da ficha, montar um Redis e medir com k6, virou uma análise de dados públicos: o TechEmpower Framework Benchmarks, Round 23. É um benchmark aberto que roda mais de cem frameworks no mesmo hardware, com a mesma ferramenta de carga, o wrk, e publica os dados brutos, com versão e commit fixos.
>
> O benchmark tem dois testes que servem exatamente para a nossa pergunta. No 'Multiple queries' o cache é proibido. No 'Cached queries' os objetos vêm de um cache em memória. Usamos o caso de 20 objetos por requisição.
>
> **Um ponto importante: isso é um estudo observacional.** Ninguém sorteou qual framework usa cache. Por isso a gente fala 'está associado a', nunca 'causa'.
>
> O desenho é pareado: cada framework é comparado com ele mesmo, então linguagem e maturidade do framework pesam pouco. Dos 121 frameworks com os dois testes, excluímos 10 por regras definidas antes da análise, 8 com erros de execução e 2 sem latência, e ficamos com 111 pares.
>
> O teste também foi definido antes, no protocolo: se as diferenças fossem normais, usaríamos o t pareado; se não fossem, o Wilcoxon de postos sinalizados. Com α de 5%, tamanho de efeito e intervalo de confiança por bootstrap."

## Bloco 3 – Resultado principal · Arthur · 3:30–6:30

**Slide 5:** Figura 1(a) em tela cheia, com setas indicando a mediana, a média e o IC 95%.

**Slide 6 – três números grandes:**
- **100 de 111** frameworks com latência menor com cache
- **Mediana de D = −11 ms** (contra 14,5 ms de mediana sem cache)
- **IC 95% da média: [−105; −31] ms**

Embaixo, menor: Wilcoxon p = 4 × 10⁻¹³ · rank-biserial = −0,78.

**Slide 7 (rápido) – hipótese secundária:** mediana de D por N: −0,8 ms (N = 1) → −6,5 ms (N = 10) → −11,2 ms (N = 20); Friedman p = 6 × 10⁻²⁹.

> "Eu sou o Arthur e vou mostrar o que a gente encontrou. Primeiro, o teste de Shapiro-Wilk rejeitou a normalidade de D com folga, então, pela regra do protocolo, quem decide é o Wilcoxon. Ele rejeitou H0, com p da ordem de 10 elevado a menos 13.
>
> Mas o p-valor só diz que existe diferença. O que importa é o tamanho. Neste gráfico, cada barra conta frameworks. O eixo é em escala log simétrica porque D vai de menos mil a mais duzentos milissegundos. **Em 100 dos 111 frameworks, a latência foi menor com cache.** O rank-biserial de −0,78, numa escala de −1 a 1, confirma isso: quase todas as diferenças são negativas.
>
> Notem que a média de D, −65 ms, está longe da mediana, −11 ms. A média é puxada por uns sete frameworks em que o cache tirou mais de meio segundo. Para o framework típico, o número honesto é a mediana: **11 milissegundos a menos por requisição, quando sem cache a latência típica era de 14,5**. Na prática, é uma diferença grande para uma API de leitura. O intervalo de confiança da média, de −105 a −31 ms, não passa pelo zero.
>
> Como hipótese secundária, a diferença cresce com o número de objetos por requisição: de quase zero com 1 objeto para 11 ms com 20. Já adianto que esse resultado tem uma pegadinha, que vou explicar agora nas ameaças."

## Bloco 4 – Ameaças à validade · Arthur · 6:30–8:00

**Slide 8:** as três ameaças principais, uma linha cada, com o que cada uma impede de concluir:
1. Efeito do lote (interna): não separa cache de busca em lote, principalmente no resultado sobre N
2. Estudo observacional (interna): implementações diferentes; 11 frameworks pioraram com cache
3. Métrica (construção/externa): média por execução, reflete a vazão, sem p99; ambiente de benchmark

> "Três ameaças limitam o que dá para concluir.
>
> **Primeira: o efeito do lote.** A especificação do benchmark proíbe, no teste sem cache, buscar os 20 objetos numa consulta só: são 20 consultas separadas ao banco. Já no teste com cache, quando o cache é um processo separado, como o Redis, é permitido pegar os 20 numa única operação. Então, nesses casos, parte da diferença pode vir de buscar em lote, e não só de ler da memória, e isso pesa justamente no resultado sobre N. Quando o cache está dentro do próprio processo, essa diferença praticamente some. **Como a base não informa qual framework usou qual tipo de cache, não conseguimos separar as duas coisas.**
>
> **Segunda: o estudo é observacional.** Os frameworks com cache foram implementados por pessoas diferentes, de jeitos diferentes, alguns em processo e outros com Redis. Em 11 frameworks o cache foi até pior, e a base não diz por quê.
>
> **Terceira: a métrica.** É a latência média de cada rodada de 15 segundos, sob número fixo de conexões. Ela reflete também a vazão e não mostra a cauda, como o p99. E os frameworks são otimizados para o benchmark, em rede local. Isso não equivale a um sistema em produção.
>
> Um ponto menor: variantes do mesmo framework, como as quatro do officefloor, não são independentes, o que pode deixar os p-valores otimistas."

## Bloco 5 – Conclusão · Lucas · 8:00–9:00

**Slide 9:** a resposta em uma frase · 2 próximos passos · link do repositório.

> "Voltando à pergunta: no TechEmpower Round 23, **usar cache em memória está associado a menor latência**: 90% dos frameworks foram mais rápidos com cache, com 11 ms a menos no caso típico. Mas o tamanho varia muito entre frameworks, e o desenho não permite dizer que o cache, sozinho, *causou* isso.
>
> Para um estudo completo, o próximo passo é o experimento que estava na nossa ficha original: o mesmo código, ligando e desligando só o cache, separando o efeito do cache do efeito do lote e medindo percentis altos. Tudo o que mostramos, os dados, os scripts e as instruções, está no repositório, com o link no artigo. Obrigado."

---

## Fora do vídeo (de propósito)

O Kruskal-Wallis A×B×C, o post hoc com Holm e a réplica no Round 22 são exploratórios e já estão no artigo. Se sobrar tempo, no máximo uma frase: *"Explorações adicionais estão no artigo e foram marcadas como exploratórias."*

## Perguntas para ensaiar (arguição, R8)

- **Por que Wilcoxon, se H0 é sobre a média?** A regra estava no protocolo antes da análise. O t, o IC da média por bootstrap e a contagem de 100/111 apontam todos na mesma direção.
- **Isso é latência ou throughput?** Com conexões fixas no wrk, a latência média ≈ conexões ÷ vazão (lei de Little). As duas medidas andam juntas, e isso está declarado como ameaça de construção.
- **Por que a média e a mediana são tão diferentes?** A cauda longa: 19 outliers pela regra de Tukey, e sete com D < −500 ms.
- **Por que não excluíram os outliers?** O protocolo não previa a exclusão, e o Wilcoxon, por usar postos, já é pouco sensível a eles.
- **Todos os objetos estavam no cache?** A especificação não exige 100% de acerto, e a base não mede a taxa de acerto. Mas são só 10.000 objetos, o cache pode ser preenchido no setup e há aquecimento antes da medição, então na prática quase todas as leituras devem acertar o cache. Isso também mostra uma diferença em relação à ficha: lá a taxa de acerto era a moderadora; aqui ela fica fixa perto de 100%.
- **Os dois testes rodaram com a mesma carga?** Sim. O código do TFB (`query.sh`) roda os dois com o mesmo número de conexões no wrk (o máximo dos níveis da rodada, 512 no Round 23).
- **O que mudou em relação à ficha?** A regra R4 proíbe coleta própria, então a base passou a ser pública, o estudo virou observacional e a moderadora mudou de Zipf para N. Tudo isso está registrado no protocolo.

## Checklist antes de entregar

- [ ] Os dois membros aparecem e falam, com o nome na tela em cada bloco
- [ ] Duração final ≤ 10:00, conferida na página do YouTube
- [ ] Visibilidade **"não listado"**, não "privado"
- [ ] `SEU_LINK_DO_VIDEO` trocado nos **dois** lugares do artigo (nota do título e Disponibilidade) e PDF reexportado
- [ ] Link do vídeo aberto em janela anônima e tocando
- [ ] Repositório aberto em janela anônima, sem login
- [ ] Não apagar nem alterar o vídeo até a publicação das notas
