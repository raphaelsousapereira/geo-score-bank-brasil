# Bancos fecham a porta para robôs: o que o bloqueio tem a ver com GEO e SEO

Estudo complementar ao GEO Score Bank Brasil. Coleta em 08/12/2026, mesma lista de 35 bancos da edição de dezembro.
Matéria: https://raphaelsousapereira.com.br/bancos-bloqueiam-robos-de-ia-geo-seo/

## Achados

1. **O bloqueio cresceu.** Bancos cuja home responde HTTP 403 ao robô identificado do estudo: 10 em outubro e novembro, 13 em dezembro de 2026 (entraram Bradesco, Caixa e Next).
2. **Nenhum banco proíbe robôs de IA no robots.txt.** Dos 19 bancos com robots.txt legível (ou sem robots.txt), nenhum tem `Disallow: /` para GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended, CCBot e similares. O Safra libera vários deles por nome com `Allow: /`.
3. **Nos 13 que bloqueiam, o próprio robots.txt responde 403.** A regra não é declarada: está na borda da rede (CDN e firewall de aplicação), antes do site.
4. **A borda é quase sempre a mesma.** Akamai aparece em 10 dos 13 bloqueios (cabeçalhos ou página "Access Denied … Reference #"); Cloudflare em 1 (C6 Bank), Azion em 1 (Caixa); o Banco ABC devolve página própria. Outros 4 bancos usam Akamai e não bloquearam o robô (BTG Pactual, Banestes, Citi Brasil, Safra): o resultado depende da configuração de cada banco, não do fornecedor.
5. **O Google continua entrando.** Os 13 domínios que bloqueiam têm páginas indexadas no Google (busca `site:` em 08/12/2026): o buscador verificado passa, o robô desconhecido não.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`dados/bancos.csv`](dados/bancos.csv) | Por banco: situação nas três edições, camada de borda, status do robots.txt, se o robots.txt bloqueia IA, se está indexado no Google |
| [`dados/2026-12-08/sonda.json`](dados/2026-12-08/sonda.json) | Coleta bruta: status e camada da home, robots.txt (texto até 6.000 caracteres) e regras para robôs de IA |
| [`dados/2026-12-08/indexacao-google.json`](dados/2026-12-08/indexacao-google.json) | Resultado da busca `site:` para os 13 bancos que bloqueiam |

## Como foi feito e limites

- Uma requisição ao `robots.txt` e uma à home por banco, com o robô identificado `PANDORA-Audit/1.0`, a partir de rede de nuvem (datacenter). Não nos passamos por navegador nem por robôs de IA.
- A camada de borda é inferida pelos cabeçalhos (`Server`, `cf-ray`, `x-amz-cf-id`, cookies `_abck`/`bm_sz`, `X-Azion-*`) e pela página de erro. Pode haver camadas que não se identificam.
- **Não testamos os robôs reais das empresas de IA.** Firewalls costumam liberar robôs verificados por IP (como o Googlebot) e barrar o resto. O 403 ao nosso robô mostra que a home não está aberta a leitores automáticos desconhecidos; não prova que o OAI-SearchBot ou o ClaudeBot reais sejam barrados.
- Indexação no Google: busca `site:dominio` pela API Serper (gl=br), 10 resultados. Mostra que há páginas no índice, não quantas.

Dados: CC BY 4.0. Autoria e declaração de interesse: ver o [README principal](../../README.md).
