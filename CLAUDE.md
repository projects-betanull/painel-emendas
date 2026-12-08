# Painel Público — contexto para o Claude Code

Site público **Painel Público** (https://painel-emendas.pages.dev; o endereço antigo continua) com dados abertos do Brasil: quanto cada município recebeu em emendas parlamentares federais, de quem e para quem, acompanhamento parlamentar e outros painéis. Custo zero: GitHub Actions + Cloudflare Pages. Sem login. Cobrança via Lightning (lizard43@coinos.io): no MCP e no site (passe de 24 h: tabela completa e CSV no Explorar, relatório em PDF do município).

## Como funciona
- `.github/workflows/etl.yml` roda todo dia 06:17 (Brasília): baixa os dados, testa, gera `site/` e publica no Cloudflare Pages (com `functions/`).
- `etl/download.py`: Portal da Transparência (ZIP com 3 CSVs, novas tentativas se vier HTML), municípios (IBGE; cai para cópia kelvins no GitHub, pois o IBGE bloqueia o runner), população (IBGE/SIDRA).
- `etl/normalize.py`: colunas, valores BR, localidade → código IBGE; `normalizar_favorecidos` (fonte dos totais por município, porque 83% do arquivo principal vem como "MÚLTIPLO").
- `etl/build.py`: orquestra; `etl/site.py`: páginas estáticas (município e `/uf/xx/`, com link canônico e JSON-LD Dataset), Sobre (fontes, base legal, LGPD), Apoie, JSON da API e sitemap/llms.txt; `etl/cubo.py`: cubo do Explorar (+ um por UF com favorecidos); `etl/bancadas.py`: membros das bancadas (Câmara e Senado).
- `etl/layout.py`: template comum (nome do site, cabeçalho com menu, rodapé, atalhos dos painéis). Páginas geradas usam `site.pagina()`; HTML de `site_static/` usa os marcadores `<!--#cabecalho sub="..."-->` e `<!--#rodape-->`, trocados no build. Painel novo: some uma linha em `MENU`/`PAINEIS` (aparece só quando a pasta dele existe em site_static). Nome também em `MARCA` de lib/og.js (teste confere).
- `etl/site_static/`: CSS, `motor.js` (pivô compartilhado), `explorar/`, `painel/`, `gestao/`, `ia/`.
- `lib/mcp.js` + `functions/mcp.js`: servidor MCP (Streamable HTTP) em /mcp. Grátis: buscar_municipio, resumo_municipio. Pago (passe 24 h, 1000 sats): detalhes e ranking. Fatura via LNURL do endereço Lightning; conferência pela API pública de faturas do coinos; token HMAC com TOKEN_SECRET.
- `functions/api/passe.js` + `etl/site_static/passe.js`: compra do passe no navegador (fatura, QR via qrcode.js baixado do unpkg no build, conferência a cada 3 s, token no localStorage; o token do MCP também vale).
- `functions/og/[[caminho]].js` + `lib/og.js`: cartão de prévia (Open Graph, PNG 1200x630) em /og/<chave>.png, desenhado sob demanda e guardado no cache da Cloudflare; chave = `site`, UF (`sp`) ou UF-código IBGE (`sp-3509502`). Textos em `/og-dados/<uf>.json` (ETL, um arquivo por UF para não estourar o limite de 20 mil arquivos do Pages). Glifos da fonte Inter pré-rasterizados em `lib/og_fonte.js` (gerado por `tools/og_fonte.py`; rodar de novo só se mudar fonte, tamanho ou caracteres).
- `functions/api/gestao.js`: dados da página /gestao/, exige cabeçalho X-Admin-Key = ADMIN_KEY.
- `functions/api/_middleware.js`: bloqueia acesso direto a /api/m e /api/ranking (só o MCP lê, via env.ASSETS).
- `server.json` + `.github/workflows/mcp-registry.yml`: publicação no registro oficial de MCP (OIDC). Suba a versão em server.json a cada mudança relevante do MCP.
- `.github/workflows/pncp.yml` + `etl/pncp.py`: todo dia 05:41 mantém os contratos municipais do PNCP dos últimos 12 meses (`contratos.parquet` na release `pncp-dados`; consulta nacional por data, que é rápida; filtrar por órgão leva 15–40 s). Pessoa física guardada só como contagem. O ETL baixa esse arquivo e põe os contratos prontos na página do município e em /api/m (MCP). Sem a base completa, cai para `/api/contratos` (lib/pncp.js) pelo navegador.
- `etl/ongs.py` (seção /ongs/, chamada no fim do etl.build): cadastro de todas as OSCs do Mapa das OSCs (IPEA; CSV ~344 MB, nome do arquivo lido da página, texto com trechos UTF-8 duplicados que `consertar` desfaz), ligado pela raiz do CNPJ a emendas (favorecidos), convênios e CEPIM (Portal da Transparência; a URL usa a data publicada na página, datas chutadas dão 403) e checagem de estrangeiras do IPEA. Projetos IATI de doadores estrangeiros (d-portal) ficam à parte em `ongs/internacional/`, com o nome como o doador escreveu e SEM vínculo a CNPJ ou ficha: o dono proibiu vínculos sem confirmação oficial ou governamental (risco jurídico). Gera `ongs/index.html`, `ongs/d/<3 dígitos>.json` (fichas), `ongs/l/<UF>.json` (busca por estado) e `ongs/destaques.json`; ficha em `ongs/o/?c=<cnpj8>` (site_static/ongs/). Fonte opcional que falhar só gera aviso; erro na seção não derruba o ETL.
- `etl/parlamento.py` + `etl/site_static/parlamento/`: acompanhamento parlamentar em /parlamento/ (Senado em cúpula, Câmara em tigela; cor por partido, bloco, presença ou voto; discursos; link para as emendas do parlamentar no painel). Fontes: arquivos anuais da Câmara (eventos, presença, votações, votos, proposições) + API v2 (deputados, blocos, discursos); Senado: agenda do Plenário, /votacao, discursos, senadores, blocos. O Senado não publica presença por sessão: vem das votações nominais. Um JSON por casa e mês em /parlamento/dados/ (~95 arquivos). Meses com mais de 45 dias são reaproveitados do site publicado (PARLAMENTO_SEM_CACHE=1 força tudo; leva ~7 min). Comissões (`comissoes.json`: Câmara pelo arquivo orgaosDeputados-L57, Senado por /senador/{cod}/comissoes) e reuniões do dia em cada mês (Câmara: eventos + eventosOrgaos, com presença por reunião; Senado: /comissao/agenda). Discursos do Senado saem ~3 semanas depois: até lá, quem usou a palavra (/plenario/encontro, oradores) com o vídeo. Subir VERSAO em parlamento.py ao mudar o formato dos meses (o cache do site é descartado). Roda dentro do build; falha não derruba o site.
- IndexNow: depois de publicar, o etl.yml manda as URLs do sitemap para api.indexnow.org (Bing e outros); chave pública em `etl/site_static/90b297d481548244aa4eaf83583d3202.txt`. Google: só pelo sitemap no Search Console.
- Visitas: medidas pelo Cloudflare Web Analytics, que o dono ativa no painel do Pages (o Cloudflare injeta o script; não há script no repositório).
- `.github/workflows/verificar.yml`: após cada ETL, testa site, MCP, bloqueios e fatura Lightning no ar.

## Segredos (GitHub → Settings → Secrets → Actions)
CLOUDFLARE_API_TOKEN, CLOUDFLARE_ACCOUNT_ID, ADMIN_KEY. TOKEN_SECRET é derivado da ADMIN_KEY no workflow.

## Variáveis (GitHub → Settings → Variables → Actions)
GOOGLE_SITE_VERIFICATION e BING_SITE_VERIFICATION: código da tag de verificação do Search Console e do Bing; o ETL põe em todas as páginas.

## Regras do projeto
- Dados sempre com fonte oficial citada e "valores reproduzidos como publicados"; nada de juízo sobre legalidade.
- CPF sempre mascarado; nenhuma página dedicada a pessoa física.
- Mudanças rápidas e econômicas; testar com `python -m pytest -q` (inclui testes em Node do motor e do MCP).
- Ambiente sandbox não acessa portais do governo: valide no GitHub Actions (`gh workflow run etl.yml`, depois ver `verificar.yml`).

## Próximos passos em aberto
- Compra de teste real do passe MCP (pagar 1000 sats e chamar ativar_acesso).
- Cadastro em diretórios de MCP com formulário (Smithery, mcp.so, Glama) e divulgação.
- PNCP feito: base diária (pncp.yml), /api/contratos como reserva e ferramenta contratos_prefeitura.
- Apoiadores (portaldatransparencia.gov.br/emendas/adpf854, página em JavaScript) e emendas 2002–2013: pendentes.
