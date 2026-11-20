# Pesquisa 2026-11-20

Pesquisador: primeiro ciclo BPG. Janela de notícias: 20/10/2026 a 20/11/2026 (dado estrutural sinalizado quando for o caso).

## Status das ferramentas

- WebSearch e TinyFish (search e fetch_content): funcionaram.
- vidIQ (`vidiq_instagram_tiktok_outlier_search`, `vidiq_trending_videos`, `vidiq_keyword_research`): **falharam, "Not enough credits" (5 créditos por chamada, nenhum cobrado)**. Por isso a seção de hooks em performance está vazia e não há pesquisa de dúvidas por keyword. Nada foi inventado no lugar. Ação para o Felipe: recarregar créditos vidIQ (https://app.vidiq.com/upgrade/mcp/claude) e rodar de novo a parte 2 do papel.
- Não há perfis de concorrentes nesta etapa (é do `analista-concorrentes`).
- Porto Belo não aparece como cidade individual no FipeZAP nas fontes lidas. Qualquer comparação de m² entre Porto Belo (DWV, preço de venda de lançamentos) e Itapema/BC (FipeZAP, preço anunciado) mistura metodologias e precisa dessa ressalva na peça.

## Pautas

### P1. A taxa subiu: quanto a parcela de um financiamento de R$ 400 mil mudou em 15 dias
- Gancho: Bradesco passou a taxa principal de 11,99% para 15% + TR ao ano; Itaú foi a 12,95% (mínima); Santander foi de 11,69% para 12,49%. A Caixa admitiu que estuda subir. Quem está fechando compra na planta com repasse para banco sente isso na entrega.
- Pilar: Erros do comprador (financiamento e fluxo de pagamento)
- Persona: investidor patrimonial e família de segunda moradia
- Dado-chave: Bradesco 11,99% para 15% + TR, vigência 26/10/2026; Itaú mínima 12,95% desde 29/10; Santander a partir de 12,49% desde 30/10 (fonte: https://g1.globo.com/economia/noticia/2026/10/30/financiamento-imobiliario-taxas.ghtml, 30/10/2026). Caixa "estuda" reajuste, carteira de R$ 1,043 tri e 68,2% do mercado (fonte: https://www.infomoney.com.br/minhas-financas/caixa-estuda-aumentar-juros-do-financiamento-imobiliario-diz-vice-presidente/, 13/11/2026).
- Tipo do dado: **fato** (taxas e declaração da Caixa). Simulação da parcela é **estimativa própria**: financiamento de R$ 400 mil, 360 meses, tabela Price, taxa tratada como efetiva anual, sem TR, seguros e taxas, dá cerca de R$ 3.924/mês a 11,99% contra cerca de R$ 4.758/mês a 15% (+21%, cerca de R$ 834). Mostrar as premissas na tela e rotular "simulação ilustrativa, não inclui TR, seguros e tarifas". O roteirista deve refazer a conta e conferir.
- Formato sugerido: vídeo falado (com cartela da comparação)
- Força: 5. Notícia fresca (menos de 3 semanas), afeta diretamente quem trava na hora de pagar a entrega, e o ângulo "compare CET e simule em mais de um banco" é consultivo e honesto. A Caixa não anunciou alta ainda, então não afirmar que subiu.

### P2. Porto Belo vendeu mais unidades que Itapema e Balneário Camboriú no semestre. Quem comprou o quê?
- Gancho: cidade de 31 mil habitantes à frente de BC e Itapema em unidades vendidas, e mais da metade das vendas são de 1 dormitório. Dá para mostrar o perfil real do que está sendo comprado.
- Pilar: Mercado em números
- Persona: investidor de renda
- Dado-chave: 2.850 unidades e R$ 2,5 bi de vendas de imóveis novos e lançamentos no 1S26; tíquete médio R$ 875,7 mil; m² médio das unidades vendidas R$ 14.712, 9,7% acima do m² médio dos imóveis ainda disponíveis; 1 dormitório responde por mais da metade das vendas; absorção de 16% no semestre (fonte: https://www.nsctotal.com.br/cotidiano/cidade-com-apenas-31-mil-habitantes-movimentou-r-25-bilhoes-em-imoveis-em-seis-meses-em-sc, 27/07/2026, dados DWV). Atenção: a matéria tem mais de 30 dias, mas é o dado semestral mais recente e estrutural do mercado local; usar com "1º semestre de 2026, DWV".
- Tipo do dado: **fato** (DWV via NSC). A projeção de "valorização média de 20% nos próximos 12 meses" na mesma matéria é **opinião do fundador da Poti S/A**, nunca usar como promessa.
- Formato sugerido: carrossel (dado em imagem na capa)
- Força: 4. Número de topo de funil e específico de Porto Belo. Perde um ponto porque é de julho e a comparação com vizinhas é por volume, não por preço.

### P3. Itapema passou BC no m² em junho. Em outubro, BC voltou à frente por R$ 93
- Gancho: a manchete "Itapema ultrapassa BC" circulou em novembro, mas o dado de outubro mostra BC na frente de novo, e a diferença é minúscula. O investidor aprende a desconfiar de manchete de ranking.
- Pilar: Mercado em números
- Persona: investidor patrimonial
- Dado-chave: FipeZAP junho/2026, Itapema R$ 15.226 contra BC R$ 15.215 (fonte: https://folhadoestadosc.com.br/itapema-supera-bc-por-r-11-no-metro-quadrado-e-encerra-sequencia-de-quatro-anos-de-balneario-camboriu-no-topo-do-ranking-nacional/, 10/11/2026). FipeZAP outubro/2026, BC R$ 15.325 e Itapema R$ 15.232 (fonte: https://www.nsctotal.com.br/economia/cidade-que-tera-megaobra-de-alargamento-de-5-km-de-praia-encantou-neymar-e-disputa-com-balneario-camboriu-valorizacao-de-imoveis, 13/11/2026; confirmado também em https://www.blogdoprisco.com.br/mercado-imobiliario-do-litoral-catarinense-aposta-na-forca-regional-para-crescer-em-2027/, 16/11/2026). Variação 12 meses até maio/2026: BC +2,94%, Itapema +6,35% (Folha do Estado SC, 10/11/2026, citando FipeZAP).
- Tipo do dado: **fato** (preço anunciado FipeZAP). Atenção: a matéria da Folha diz que Itapema "supera" e a do NSC diz que BC ocupa o 2º lugar nacional com Itapema em 3º (atrás de Vitória, segundo o NSC). Há inconsistência entre veículos sobre a posição no ranking; usar apenas os valores em R$/m² e o mês de cada um, sem afirmar posição nacional até checar o PDF/site do FipeZAP.
- Formato sugerido: dado em imagem (duas barras, junho e outubro) ou vídeo curto
- Força: 4. Hook de comparação com virada, útil para o Felipe se posicionar como quem checa o dado. Gancho para citar Porto Belo como "ainda fora desse patamar" só com DWV ressalvado.

### P4. Porto Belo tem 15 mil imóveis novos à venda. O número que o investidor patrimonial deveria olhar é outro
- Gancho: estoque grande assusta, mas a conta que importa é quanto tempo leva para vender. Ensina a ler absorção em vez de manchete de VGV.
- Pilar: Mercado em números
- Persona: investidor patrimonial
- Dado-chave: estoque de 15.017 imóveis novos e lançamentos, R$ 17,6 bi; 2.850 unidades vendidas em seis meses, absorção de 16% (fonte: NSC Total, 27/07/2026, DWV, link em P2). Na comparação de julho/2026, estoque de Itajaí 3.219, Itapema 6.515 e Porto Belo 11.331 (fonte: https://www.nsctotal.com.br/economia/com-alta-de-209-nas-vendas-cidade-do-litoral-norte-de-sc-vira-novo-diamante-do-mercado-imobiliario, 23/10/2026, DWV).
- Tipo do dado: **fato**, mas **os dois números de estoque de Porto Belo divergem (15.017 e 11.331)**, provavelmente por recorte (novos e lançamentos x unidades disponíveis) ou mês. Antes de gravar, o roteirista deve usar só uma fonte e citá-la, ou pedir ao Felipe a base DWV. Conclusão "excesso de oferta" é **opinião**; os dados não provam bolha.
- Formato sugerido: vídeo falado
- Força: 3. Tema forte para o público patrimonial (trava de "excesso de oferta"), mas a divergência de números pede cuidado antes de virar roteiro.

### P5. Litoral catarinense em 2027: o que os próprios incorporadores admitem
- Gancho: um diretor de incorporadora diz que "não descarta uma entressafra" em 2027, enquanto o presidente do Sinduscon da região fala em expansão. Honestidade gera autoridade: a BPG mostra os dois lados.
- Pilar: Mercado em números
- Persona: investidor patrimonial
- Dado-chave: vendas de residenciais novos no Brasil +5,4% no 1S26 (CBIC); FIESC projeta +2,47% para a construção civil de SC em 2027 no cenário-base (fonte: https://www.blogdoprisco.com.br/mercado-imobiliario-do-litoral-catarinense-aposta-na-forca-regional-para-crescer-em-2027/, 16/11/2026; também em https://visornoticias.com.br/litoral-de-sc-mantem-forca-imobiliaria-e-projeta-crescimento-em-2027/, 16/11/2026).
- Tipo do dado: CBIC e FIESC são **fato/projeção** de entidades; a frase da "entressafra" é **opinião** de Arthur Freitas Rasmussen (AG Santé), e a de Hasckel (Sinduscon) sobre Porto Belo é **opinião** de entidade setorial com interesse. Sempre atribuir pelo nome.
- Formato sugerido: carrossel com citações atribuídas
- Força: 3. Útil para credibilidade, mas é matéria de opinião de setor. Funciona melhor como complemento de P1 e P4.

### P6. Distrato: o que acontece com sua compra na planta se o banco negar o financiamento
- Gancho: distratos das incorporadoras listadas subiram 43% no 3T. Pouca gente na planta pensa no plano B de pagar a entrega se o crédito não sair.
- Pilar: Erros do comprador
- Persona: família de segunda moradia e investidor de renda
- Dado-chave: contratos cancelados das 11 incorporadoras listadas na B3 analisadas somaram R$ 1,75 bi no 3T26, +43% em um ano, puxados por empresas de Minha Casa Minha Vida; distratos totais em SP em 4,6% em 12 meses até agosto, contra pico de 23,5% em 2016 (Secovi-SP) (fonte: https://pipelinevalor.globo.com/mercado/noticia/distratos-disparam-e-bancos-acumulam-imoveis.ghtml, 17/11/2026, atualizada 19/11).
- Tipo do dado: **fato**, mas **não é Porto Belo nem médio/alto padrão**. O próprio texto diz que o salto vem do MCMV e que não há risco sistêmico. A peça não pode sugerir que Porto Belo tem distrato alto. Ângulo certo: checklist do comprador (repasse, aprovação prévia de crédito, reserva para diferença, regra do distrato no contrato).
- Formato sugerido: vídeo falado ou carrossel "5 perguntas antes de assinar"
- Força: 4. Alta utilidade e aderência ao pilar "erros do comprador". Risco: tom alarmista; manter o tom consultivo e citar os 4,6%.

### P7. Reforma tributária e aluguel: em 2027 quem tem mais de 3 imóveis precisa olhar uma conta
- Gancho: o novo imposto sobre aluguel (CBS) começa em 2027 e só alcança o proprietário pessoa física em dois gatilhos juntos. A maioria dos donos de 1 studio não entra, mas quem planeja ter 3 unidades precisa saber.
- Pilar: Erros do comprador (estratégia de carteira)
- Persona: investidor de renda e patrimonial
- Dado-chave: gatilhos para pessoa física: receita de aluguel acima de R$ 240 mil/ano (R$ 20 mil/mês) **e** 3 ou mais imóveis locados; CBS em 2027 e IBS em 2029; redução de 70% na base e redutor de R$ 600/mês por unidade residencial; holdings (pessoa jurídica) tributadas sobre a receita de aluguel (fonte: https://g1.globo.com/economia/noticia/2026/11/10/reforma-tributaria-muda-regras-para-renda-com-aluguel-veja-como-fica-para-pessoas-fisicas-e-juridicas.ghtml, 10/11/2026). Coluna do NSC (20/11/2026) fala em fechar até 31/12 a soma recebida por CPF (fonte: https://www.nsctotal.com.br/colunista/antonio-noboa/reforma-tributaria-novo-imposto-sobre-aluguel-comeca-em-2027-e-exige-conta-ate-31-de-dezembro-para-quem-tem-mais-de-tres-imoveis/, só resumo lido).
- Tipo do dado: **fato** (regras como descritas na reportagem), mas legislação e regulamentação mudam. **Confirmar com contador/tributarista antes de gravar** e incluir aviso "não é orientação tributária". Não está claro nas fontes lidas como a locação por temporada via plataforma entra nisso; não afirmar.
- Formato sugerido: vídeo falado
- Força: 4. Tema novo, de interesse direto do investidor de renda, pouco explorado por corretores. Exige revisão externa.

### P8. Studio para temporada ou aluguel fixo: quantas noites por ano o studio precisa vender para empatar
- Gancho: a conta que desmonta a ideia de "diária de verão paga tudo". Em uma simulação didática, a temporada só iguala o aluguel tradicional perto de 174 noites reservadas por ano.
- Pilar: Erros do comprador
- Persona: investidor de renda
- Dado-chave: simulação didática (apartamento de R$ 800 mil, diária R$ 450, taxa da plataforma de 16% e administração de 15%): aluguel tradicional rende cerca de 3,68% ao ano, temporada cerca de 3,65% com 180 noites; ponto de empate em cerca de 174 noites em reais e cerca de 181 noites em retorno percentual. Ocupação em curta temporada em outubro: Florianópolis ~57%, Balneário Camboriú e Bombinhas ~52%, Itapema ~51%, Piçarras ~45% (fonte: https://desc.com.br/artigo/11821/imovel-de-temporada-ou-aluguel-tradicional-qual-rende-mais-no-litoral-de-sc, 29/10/2026). Taxa Airbnb de 16% descontada do anfitrião segundo a mesma fonte.
- Tipo do dado: os números da simulação são **hipóteses didáticas**, não média de mercado (o próprio texto diz). Ocupação é **estimativa** de anúncios, sem origem nomeada na matéria. A fonte é conteúdo de imobiliária de Balneário Camboriú (parceria com outra imobiliária); **não há dado de ocupação de Porto Belo**. A BPG deve montar a conta com suas próprias premissas e rotular como simulação. Não citar os "3,68% e 3,65%" como rentabilidade de Porto Belo.
- Formato sugerido: vídeo falado, com cartela da conta
- Força: 5. Responde direto à trava do investidor de renda (vacância e taxa de administração), é específico do produto studio e permite ao Felipe usar números reais de Porto Belo da operação dele **[CONFIRMAR: Felipe tem ocupação e diária reais de unidades em Porto Belo?]**.

### P9. Como analisar um megaprojeto: Lagom Perequê e a pergunta sobre os 74% de área ligada à preservação
- Gancho: um masterplan de R$ 3,5 bi em que cerca de 74% dos 123 mil m² estão ligados à preservação ambiental. O investidor aprende a ler masterplan: o que é torre, o que é lazer e o que é preservação.
- Pilar: Análise de empreendimento
- Persona: investidor patrimonial e família de segunda moradia
- Dado-chave: VGV total estimado em R$ 3,5 bi, masterplan de 123 mil m², seis torres residenciais e uma de uso misto, cerca de 90,7 mil m² ligados à preservação junto à Lagoa do Perequê, 32 mil m² de lazer em 57 ambientes; nova fase com mais de R$ 700 mi de VGV e unidades de 80 m², 2 suítes e 2 vagas; mais de R$ 800 mi já vendidos (fonte: https://www.em.com.br/mundo-corporativo/2026/11/7539757-lagom-pereque-lanca-mais-rs700-mi-em-vgv.html, 17/11/2026). Percentual de 74% é cálculo próprio (90,7 / 123).
- Tipo do dado: **conteúdo patrocinado da incorporadora (DINO, release)**: todos os números são **declaração da empresa**, não verificados de forma independente. O dado da DWV de que não havia, em outubro, outra unidade de 70 a 95 m² até 100 m do mar no Perequê e em Itapema também vem do release. Para ser pauta da BPG, só com análise própria do Felipe e sem copiar o material de venda. **[CONFIRMAR: BPG comercializa o Lagom? Se sim, é peça de oferta e exige CRECI e "perspectiva ilustrativa"; se não, é análise editorial.]**
- Formato sugerido: vídeo falado (análise), nunca repost do release
- Força: 3. Tema quente no bairro-alvo, mas dependente de fonte única interessada. Só vira post com ressalvas claras.

### P10. A praia de Itapema vai ganhar em média 20 m de areia a partir do Molhe do Perequê. E a de Porto Belo?
- Gancho: obra de R$ 55,5 mi começa na divisa com Porto Belo (Rio Perequê). Mostra como infraestrutura de orla entra na conta de valorização, sem prometer que vai valorizar Porto Belo.
- Pilar: Vida em Porto Belo (infraestrutura) / Mercado em números
- Persona: família de segunda moradia e investidor patrimonial
- Dado-chave: alargamento de cerca de 4,75 km entre o Molhe do Rio Perequê e o Molhe do Rio Taboleiro das Oliveiras; R$ 55,5 mi (Estado e município); edital publicado em 12/11/2026, abertura das propostas em 22/12/2026, prazo de 180 dias; alargamento médio de 20 m, até 60 m em trechos; 416 a 498 mil m³ de areia (fonte: https://www.nsctotal.com.br/economia/cidade-que-tera-megaobra-de-alargamento-de-5-km-de-praia-encantou-neymar-e-disputa-com-balneario-camboriu-valorizacao-de-imoveis, 13/11/2026).
- Tipo do dado: **fato** (edital); efeito em preço seria **especulação**, não afirmar. A obra é em Itapema, não em Porto Belo, e não encontrei nas buscas desta rodada obra de orla equivalente aprovada em Porto Belo; não sugerir que existe.
- Formato sugerido: vídeo falado curto ou imagem com mapa simples
- Força: 3. Boa para pilar de cidade e comparação regional, mas o elo com o investidor de Porto Belo é indireto.

## Hooks que estão performando no nicho

**Indisponível neste ciclo.** `vidiq_instagram_tiktok_outlier_search` e `vidiq_trending_videos` retornaram "Not enough credits". Nenhum hook, perfil, view ou link de vídeo foi levantado, e nenhum foi inventado. Rodar de novo quando os créditos forem repostos, com os termos: "investimento imobiliário", "Porto Belo", "apartamento na planta", "Itapema", "litoral SC", "aluguel de temporada".

Hooks candidatos para **teste** (são hipóteses minhas a partir das pautas, **não** dados de performance):
- "A parcela do mesmo financiamento ficou R$ 834 mais cara em duas semanas." (P1, conferir a conta)
- "Porto Belo vendeu mais apartamento que Itapema. Mas quase ninguém compra o que você imagina." (P2)
- "Studio para temporada só empata com aluguel fixo se vender cerca de 174 noites por ano." (P8, rotular como simulação)
- "Se você pretende ter três imóveis alugados, olhe isso antes de 31 de dezembro." (P7, depois de revisão tributária)

## Sem confirmação (não publicar)

- **Valorização de 87% em cinco anos no litoral norte / 2,3 mil obras em andamento**: só vi o título/trecho de busca (Sinduscon Foz do Rio Itajaí via snippet do Terra). Não abri a fonte. Não usar.
- **"Porto Belo lidera SC com R$ 15,6 bi" e "R$ 3,8 bi de VGV" (Jornal de Brasília, Jornal do Brás)** e **"2.568 imóveis lançados e R$ 3,4 bi de VGV em 2026"**: apareceram só em resumo de busca, sem abrir a fonte. Números divergem entre si e dos R$ 2,5 bi do semestre. Resolver com Brain, DWV ou Secovi antes de qualquer uso.
- **"Porto Belo lidera lançamentos em SC pelo terceiro ano seguido (Brain)"**: aparece no release patrocinado do Lagom (17/11/2026). Não há fonte primária lida.
- **"Santa Catarina vive uma bolha no mercado imobiliário?" (Rádio Cidade SC)**: página bloqueada (bot_blocked), não foi lida. Sem dado. Tema de bolha também em Gazeta do Povo (20/11/2026, opinião), não aberta.
- **IDI Brasil (Porto Belo em 7º lugar, nota 6,85; Itajaí 11º, Itapema 51º, BC 60º)**: fonte Portas, 14/05/2026, referente ao 1º trimestre. Mais de 30 dias e não estrutural; não usar como notícia. Pode servir como contexto citando "1T26".
- **Decisão do STJ sobre locação por plataformas em condomínio (rito dos repetitivos em setembro/2026)**: citada só como menção dentro de texto de imobiliária (desc.com.br). Não verifiquei em fonte jurídica. Não usar.
- **Rentabilidade de Porto Belo para temporada, ocupação, diária média**: **sem dado público confiável levantado**. Depende de dados reais do Felipe ou de pesquisa específica.
- **Plano Diretor, IPTU, regras de Airbnb em Porto Belo e obras públicas de Porto Belo**: duas buscas não trouxeram fonte relevante e recente (apenas aviso do SAMAE sobre desligamento de água em 4 e 5/11 por ligação de novo reservatório, lido só em trecho de busca em portobelo.sc.gov.br). Lacuna de pesquisa para o próximo ciclo; tentar o site da prefeitura e a Câmara de Vereadores.
- **Valorização projetada de 20% em 12 meses (Poti S/A)** e **"imóvel valoriza 37% em três meses" (Itapema)**: declarações de incorporadoras/marketing. Não publicar como dado.
- **Aluguéis sobem acima da inflação (EM, 16/11/2026)** e **Crédito imobiliário R$ 180,9 bi no 1S26 (Portas, 17/11/2026)**: vi só trechos de busca. Podem render pauta se abertos e confirmados.

## Complemento: temporada em Porto Belo (adicionado em 20/11, a pedido do Felipe)

| Fonte | Ocupação anual | Diária média (ADR) | RevPAR | Anúncios ativos |
|---|---|---|---|---|
| AirDNA (atualizado 05/07/2026) | 41% (+10,3% em 12 meses) | US$ 102 (-4,4% em 12 meses) | US$ 39 | 1.267 |
| AirROI (relatório 2026) | 30,6% | US$ 118 | US$ 39 | n/d |

Fontes: https://www.airdna.co/vacation-rental-data/app/br/santa-catarina/porto-belo/overview e https://www.airroi.com/airbnb-data/brazil/santa-catarina/porto-belo

- Tipo: **estimativa de mercado** (scraping de anúncios, metodologias diferentes). Sempre citar a fonte e "média do mercado, não garantia".
- Leitura para a P8: 41% de ocupação equivale a cerca de 150 noites por ano (30,6% equivale a cerca de 112). Fica abaixo das cerca de 174 noites do exemplo da P8, mas aquele exemplo usa premissas de BC (R$ 800 mil, diária R$ 450). O roteirista precisa refazer a conta com premissas de Porto Belo (diária em reais pelo câmbio da data, preço de studio da praça) antes de afirmar qualquer comparação.
- Hook candidato (fato): "Em média, um Airbnb em Porto Belo fica vazio 59% do ano. O seu não precisa ser a média." (AirDNA, jul/2026)
- Média esconde dispersão: unidade bem localizada e bem gerida fica muito acima. O ângulo consultivo é "o que separa o studio que aluga do que fica parado".
