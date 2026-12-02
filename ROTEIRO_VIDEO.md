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
| Participação e organização | 20% | Os dois falam, cada um se apresenta ao entrar; nomes na capa |

**Formato:** 11 slides, com a câmera de quem fala no canto. Os nomes estão na capa e cada um se apresenta ao começar a falar ("Eu sou o Arthur…", "Eu sou o Lucas…"), o que basta para a "parte identificada". As falas abaixo são as mesmas das notas do orador nos slides. Ritmo de ~140 palavras por minuto (~8:30 de fala).

## Visão geral

| # | Bloco | Quem | Tempo | Slides |
|---|---|---|---|---|
| 1 | Problema e pergunta | Arthur | 0:00–1:10 | 1–2 |
| 2 | Base e método | Arthur | 1:10–2:50 | 3–4 |
| 3 | Resultado principal | Lucas | 2:50–5:20 | 5–8 |
| 4 | Ameaças à validade + análise exploratória | Lucas | 5:20–8:10 | 9–10 |
| 5 | Conclusão | Arthur | 8:10–9:00 | 11 |
| – | Folga | – | 9:00–10:00 | – |

Divisão de fala: Arthur ~3:20, Lucas ~5:20. Se quiserem equilibrar, o Arthur pode apresentar o slide 10 (categorias) antes da conclusão.

---

## Bloco 1 – Problema e pergunta · Arthur · 0:00–1:10

**Slide 1 (capa):** logo da PUC-Campinas, título, subtítulo, os dois nomes, "MCEQ 12576 · Projeto Final · 2026".
**Slide 2:** a pergunta no formato GQM e as hipóteses:
- D = latência_cache − latência_sem_cache (por framework)
- H0: µ_D = 0 · H1 (unilateral): µ_D < 0

> "Oi, eu sou o Arthur, e com o Lucas a gente investigou uma recomendação que todo desenvolvedor já ouviu: 'coloca um cache que a API fica mais rápida'. O problema é que essa recomendação se apoia mais em relato do que em medição padronizada. Então a nossa pergunta foi: em frameworks web que leem dados de um banco, usar cache em memória está *associado* a menor latência média por requisição, comparado a consultar o banco direto?
>
> Para cada framework calculamos D, a latência com cache menos a latência sem cache. A hipótese nula diz que a média de D é zero. A alternativa diz que ela é menor que zero, ou seja, que com cache é mais rápido. O teste é unilateral porque ler da memória é ordens de grandeza mais rápido que ir ao banco pela rede, então só faz sentido teórico esperar redução."

## Bloco 2 – Base e método · Arthur · 1:10–2:50

**Slide 3 – A base:** seis cartões: proveniência (execução de 30/01/2025, Citrine, commit `523534bb61`) · medição (wrk, 15 s, após aquecimento) · licença BSD 3-cláusulas e acesso em 15/11/2026 · teste sem cache · teste com cache · estudo **observacional**.

**Slide 4 – O desenho:**
- Diagrama pareado: `framework X → [com cache] e [sem cache] → D`
- Funil: 121 com os dois testes → −8 com erros → −2 sem latência → **111 pares**
- Regra de decisão: Shapiro-Wilk → normal? t pareado : Wilcoxon (α = 0,05)

> *(slide 3)* "A regra do trabalho proíbe coleta própria. Por isso a ideia original da ficha, montar um Redis e medir com k6, virou uma análise de dados públicos: o TechEmpower Framework Benchmarks, Round 23. É um benchmark aberto que roda mais de cem frameworks no mesmo hardware, com a mesma ferramenta de carga, o wrk, e publica os dados brutos, com versão e commit fixos.
>
> O benchmark tem dois testes que servem exatamente para a nossa pergunta. No 'Multiple queries' o cache é proibido. No 'Cached queries' os objetos vêm de um cache em memória. Usamos o caso de 20 objetos por requisição.
>
> **Um ponto importante: isso é um estudo observacional.** Ninguém sorteou qual framework usa cache. Por isso a gente fala 'está associado a', nunca 'causa'.
>
> *(slide 4)* O desenho é pareado: cada framework é comparado com ele mesmo, então linguagem e maturidade do framework pesam pouco. Dos 121 frameworks com os dois testes, excluímos 10 por regras definidas antes da análise, 8 com erros de execução e 2 sem latência, e ficamos com 111 pares.
>
> O teste também foi definido antes, no protocolo: se as diferenças fossem normais, usaríamos o t pareado; se não fossem, o Wilcoxon de postos sinalizados. Com α de 5%, tamanho de efeito e intervalo de confiança por bootstrap." → passar a palavra para o Lucas.

## Bloco 3 – Resultado principal · Lucas · 2:50–5:20

**Slide 5 – Figura 1(a):** histograma de D (escala symlog) com mediana, média e IC 95% · ao lado, a decisão (Shapiro-Wilk → Wilcoxon, W = 674, p = 4 × 10⁻¹³) e como ler o eixo.

**Slide 6 – Figura 1(b):** diagrama de caixa com os 111 pontos · 19 outliers de Tukey em laranja, fora das cercas de −62,7 e 25,9 ms.

**Slide 7 – três números grandes:**
- **100/111** frameworks com latência menor com cache (rank-biserial = −0,78)
- **Mediana de D = −11 ms** (contra 14,5 ms de mediana sem cache)
- **IC 95% da média: [−105; −31] ms**

Rodapé: Wilcoxon p = 4 × 10⁻¹³ · t pareado p = 4,9 × 10⁻⁴, d_z = −0,32.

**Slide 8 – hipótese secundária:** barras da mediana de D por N: −0,8 ms (N = 1) → −6,5 ms (N = 10) → −11,2 ms (N = 20); Friedman p = 6 × 10⁻²⁹; aviso "ver ameaça 1".

> *(slide 5)* "Eu sou o Lucas e vou mostrar o que a gente encontrou. Primeiro, o teste de Shapiro-Wilk rejeitou a normalidade de D com folga, então, pela regra do protocolo, quem decide é o Wilcoxon. Ele rejeitou H0, com p da ordem de 10 elevado a menos 13. Mas o p-valor só diz que existe diferença. O que importa é o tamanho. Neste gráfico, cada barra conta frameworks. O eixo é em escala log simétrica porque D vai de menos mil a mais duzentos milissegundos." *(apontar mediana, média e faixa do IC)*
>
> *(slide 6)* "Aqui estão os mesmos 111 frameworks, cada ponto é um. A caixa mostra o miolo da distribuição, centrado perto de menos 11 milissegundos. Os círculos laranja são os 19 outliers pela regra de Tukey, fora das cercas de −62,7 e 25,9 ms. A maioria está à esquerda, em frameworks onde o cache tirou muito tempo. São eles que puxam a média para longe da mediana, e é por isso que, no próximo slide, a gente usa a mediana para o caso típico."
>
> *(slide 7)* "**Em 100 dos 111 frameworks, a latência foi menor com cache.** O rank-biserial de −0,78, numa escala de −1 a 1, confirma isso: quase todas as diferenças são negativas. Notem que a média de D, −65 ms, está longe da mediana, −11 ms. A média é puxada por uns sete frameworks em que o cache tirou mais de meio segundo. Para o framework típico, o número honesto é a mediana: **11 milissegundos a menos por requisição, quando sem cache a latência típica era de 14,5**. Na prática, é uma diferença grande para uma API de leitura. O intervalo de confiança da média, de −105 a −31 ms, não passa pelo zero."
>
> *(slide 8)* "Como hipótese secundária, a diferença cresce com o número de objetos por requisição: de quase zero com 1 objeto para 11 ms com 20. Já adianto que esse resultado tem uma pegadinha, que vou explicar agora nas ameaças."

## Bloco 4 – Ameaças à validade e análise exploratória · Lucas · 5:20–8:10

**Slide 9 – ameaças:** três cartões, com o que cada uma impede de concluir:
1. Efeito do lote (interna): não separa cache de busca em lote, principalmente no resultado sobre N
2. Estudo observacional (interna): implementações diferentes; 11 frameworks pioraram com cache
3. Métrica e ambiente (construção/externa): média por execução, reflete a vazão, sem p99; ambiente de benchmark

**Slide 10 – categorias A × B × C (exploratória, N = 20):** medianas de D: micro −15,7 ms (n = 53), fullstack −9,1 ms (n = 32), platform −8,7 ms (n = 25) · Kruskal-Wallis H = 13,86, p = 9,8 × 10⁻⁴, ε² = 0,13 · Holm: A × B p = 0,013, A × C p = 0,0024, B × C p = 0,64.

> *(slide 9)* "Três ameaças limitam o que dá para concluir.
>
> **Primeira: o efeito do lote.** A especificação do benchmark proíbe, no teste sem cache, buscar os 20 objetos numa consulta só: são 20 consultas separadas ao banco. Já no teste com cache, quando o cache é um processo separado, como o Redis, é permitido pegar os 20 numa única operação. Então, nesses casos, parte da diferença pode vir de buscar em lote, e não só de ler da memória, e isso pesa justamente no resultado sobre N. Quando o cache está dentro do próprio processo, essa diferença praticamente some. **Como a base não informa qual framework usou qual tipo de cache, não conseguimos separar as duas coisas.**
>
> **Segunda: o estudo é observacional.** Os frameworks com cache foram implementados por pessoas diferentes, de jeitos diferentes, alguns em processo e outros com Redis. Em 11 frameworks o cache foi até pior, e a base não diz por quê.
>
> **Terceira: a métrica.** É a latência média de cada rodada de 15 segundos, sob número fixo de conexões. Ela reflete também a vazão e não mostra a cauda, como o p99. E os frameworks são otimizados para o benchmark, em rede local. Isso não equivale a um sistema em produção.
>
> Um ponto menor: variantes do mesmo framework, como as quatro do officefloor, não são independentes, o que pode deixar os p-valores otimistas."
>
> *(slide 10)* "Antes de fechar, uma análise exploratória, fora do protocolo. Comparamos D, com N igual a 20, entre as três categorias do benchmark: microframeworks, fullstack e plataformas. O Kruskal-Wallis indicou diferença entre elas, com p perto de 0,001. No post hoc com correção de Holm, os microframeworks diferiram dos outros dois, mas fullstack e plataforma não diferiram entre si. Nos micro, a mediana de D foi de quase 16 milissegundos a menos, e 96% deles ficaram mais rápidos com cache. Uma explicação possível, que não testamos, é que os microframeworks já eram mais lentos sem cache, quase 19 ms contra 10,6 nas plataformas, e por isso tinham mais margem para ganhar. Como essa comparação não é pareada, ela também pode refletir linguagem e servidor web. Então isso gera uma hipótese, não confirma." → passar a palavra para o Arthur.

## Bloco 5 – Conclusão · Arthur · 8:10–9:00

**Slide 11:** a resposta em uma frase · 2 próximos passos.

> "Voltando à pergunta: no TechEmpower Round 23, **usar cache em memória está associado a menor latência**: 90% dos frameworks foram mais rápidos com cache, com 11 ms a menos no caso típico. Mas o tamanho varia muito entre frameworks, e o desenho não permite dizer que o cache, sozinho, *causou* isso.
>
> Para um estudo completo, o próximo passo é o experimento que estava na nossa ficha original: o mesmo código, ligando e desligando só o cache, separando o efeito do cache do efeito do lote e medindo percentis altos. Tudo o que mostramos, os dados, os scripts e as instruções, está no repositório, com o link no artigo. Obrigado."

---

## Fora do vídeo (de propósito)

A réplica no Round 22 e as comparações par a par entre os N são exploratórias e já estão no artigo. (O Kruskal-Wallis A × B × C entrou no vídeo, no slide 10, sempre apresentado como exploratório.) Se sobrar tempo, no máximo uma frase: *"Explorações adicionais estão no artigo e foram marcadas como exploratórias."*

## Perguntas para ensaiar (arguição, R8)

- **Por que Wilcoxon, se H0 é sobre a média?** A regra estava no protocolo antes da análise. O t, o IC da média por bootstrap e a contagem de 100/111 apontam todos na mesma direção.
- **Isso é latência ou throughput?** Com conexões fixas no wrk, a latência média ≈ conexões ÷ vazão (lei de Little). As duas medidas andam juntas, e isso está declarado como ameaça de construção.
- **Por que a média e a mediana são tão diferentes?** A cauda longa: 19 outliers pela regra de Tukey, e sete com D < −500 ms.
- **Por que não excluíram os outliers?** O protocolo não previa a exclusão, e o Wilcoxon, por usar postos, já é pouco sensível a eles.
- **Todos os objetos estavam no cache?** A especificação não exige 100% de acerto, e a base não mede a taxa de acerto. Mas são só 10.000 objetos, o cache pode ser preenchido no setup e há aquecimento antes da medição, então na prática quase todas as leituras devem acertar o cache. Isso também mostra uma diferença em relação à ficha: lá a taxa de acerto era a moderadora; aqui ela fica fixa perto de 100%.
- **Os dois testes rodaram com a mesma carga?** Sim. O código do TFB (`query.sh`) roda os dois com o mesmo número de conexões no wrk (o máximo dos níveis da rodada, 512 no Round 23).
- **O que mudou em relação à ficha?** A regra R4 proíbe coleta própria, então a base passou a ser pública, o estudo virou observacional e a moderadora mudou de Zipf para N. Tudo isso está registrado no protocolo.

## Checklist antes de entregar

- [ ] Os dois membros aparecem e falam, e cada um se apresenta ao entrar
- [ ] Duração final ≤ 10:00, conferida na página do YouTube
- [ ] Visibilidade **"não listado"**, não "privado"
- [ ] `SEU_LINK_DO_VIDEO` trocado nos **dois** lugares do artigo (nota do título e Disponibilidade) e PDF reexportado
- [ ] Link do vídeo aberto em janela anônima e tocando
- [ ] Repositório aberto em janela anônima, sem login
- [ ] Não apagar nem alterar o vídeo até a publicação das notas
