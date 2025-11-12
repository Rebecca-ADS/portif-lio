# portif-lio
Tabela de dados
 
São as concentrações (em µg/m³) medidas em 11 dias.
 
Servem de base para todas as contas.
 
Tipo de variável: quantitativa contínua (porque medem quantidade numa escala contínua).
 
 
2) Média (  )
 
O que é: valor típico/central dos dados.
Como calcula: soma todos os valores e divide por .
Por que importa: dá uma noção da concentração média do poluente.
No seu caso:
 
NOx ≈ 84,64
 
HC ≈ 86,27
Leitura: o HC tem média um pouco maior que o NOx.
 
 
3) Desvio-padrão amostral (sd, com ddof=1)
 
O que é: mede o quanto os dados se espalham ao redor da média.
Como calcula (ideia): raiz da variância amostral .
Por que “amostral” (ddof=1): estamos tratando os 11 dias como amostra, então usamos  no denominador.
No seu caso:
 
NOx ≈ 15,96
 
HC ≈ 15,41
Leitura: os dois têm dispersão parecida (espalhamento semelhante).
 
 
4) Coeficiente de variação (CV = sd/mean × 100%)
 
O que é: desvio-padrão relativo à média, em %.
Para que serve: comparar dispersão entre variáveis com médias diferentes.
Regras usuais:
 
CV < 10% → baixa dispersão
 
10%–20% → moderada
 
> 20% → alta
No seu caso:
 
 
 
NOx ≈ 18,85% → dispersão moderada
 
HC ≈ 17,87% → dispersão moderada
Leitura: variabilidade semelhante; NOx é um tiquinho mais variável (CV maior).
 
 
5) t crítico (Student) e Erro/Margem
 
Por que t e não z? A amostra é pequena (n=11) e o desvio-padrão é estimado da própria amostra ⇒ usamos a distribuição t de Student com .
t crítico: valor que delimita 95% da distribuição t (para IC de 95%).
Margem de erro: .
Leitura: diz o “raio” que somamos/subtraímos da média para montar o IC.
 
6) Intervalo de confiança de 95% (IC 95%)
 
O que é: faixa de valores plausíveis para a média verdadeira do poluente, com 95% de confiança.
Como calcula: .
No seu caso:
 
NOx: (73,92 ; 95,36)
 
HC: (75,92 ; 96,63)
Leitura importante: os ICs se sobrepõem bastante ⇒ não dá pra afirmar diferença estatisticamente significativa entre as médias só olhando os ICs (com n=11).
 
 
7) “Quem tem maior média?”
 
Comparando só as médias amostrais: HC é ligeiramente maior que NOx (86,27 vs 84,64).
 
Como os ICs se sobrepõem, não é uma diferença “forte” do ponto de vista inferencial com esse tamanho de amostra.
 
 
8) “Quem é mais variável?”
 
Você pode comparar sd (dispersão absoluta) ou CV (dispersão relativa).
 
Como as médias são diferentes, prefira o CV.
 
NOx tem CV um pouco maior ⇒ NOx é ligeiramente mais variável.
 
 
9) Classificação do nível de dispersão
 
Usando a regrinha do CV: ambos entre 10% e 20% ⇒ dispersão moderada.
 
 
10) Como escrever no relatório (modelinho pronto)
 
> Variáveis: Dia (índice temporal) e concentrações de NOx e HC (quantitativas contínuas, µg/m³).
Médias: NOx = 84,64; HC = 86,27 (HC ligeiramente maior).
Dispersão: sd(NOx)=15,96; sd(HC)=15,41. CVs: NOx=18,85%, HC=17,87% ⇒ dispersão moderada e variabilidade semelhante.
IC 95% da média: NOx (73,92; 95,36); HC (75,92; 96,63). Os intervalos se sobrepõem, indicando que não há evidência forte de diferença entre as médias com n=11.
Conclusão: HC apresenta média ligeiramente superior; a variabilidade é semelhante, com NOx um pouco mais variável (por CV).
 
