# Auditoria Konnexy — Master Nails, 24/12/2026

Base: main 7d257e6e680ec68993bbd51d4513451a6f5bfdd6. Produção `https://landing-page-master-nails.vercel.app/`: HTTP 200, conteúdo pré-renderizado e canonical existente; robots.txt e sitemap.xml HTTP 404. Rota inexistente retornou 404.

| Item | Estado na proposta | Evidência |
|---|---|---|
| Canonical/URL oficial/HTTPS | OK | Canonical único preservado; URL pública HTTPS respondeu 200. |
| Robots e sitemap | Corrigido em código | Novos arquivos estáticos; uma URL canônica. |
| Título, descrição, OG e imagens | Corrigido em código | Curso online e conteúdo programático, alt text para as imagens sociais. |
| Conteúdo humano/SEO/GEO/AEO | Corrigido em código | H1 de curso e marca, seis dúvidas diretas, conteúdo pré-renderizado. Sem promessa de ranking ou citações. |
| Dados estruturados | Corrigido em código | WebSite, WebPage, Course e identificação do provider. Sem oferta estruturada não reconfirmada nem avaliações sem prova. |
| SEO local | Não aplicável nesta página | Oferta online; não inserir localidade/horário/telefone físicos como se fossem confirmados para o curso. |
| CTA | Corrigido em código | Link sem JavaScript usa URL configurada; evento de clique com JavaScript mantém medição. Nenhum pagamento iniciado. |
| Depoimentos e alegações | Aguardando confirmação | Divergência entre sales-page.html e courseConfig.ts: não reproduzir notas/nomes, preço riscado, número de aulas, suporte, material, atualizações nem garantia não confirmados. Preservado valor já marcado como confirmado no código; conferir valor atual diretamente com a responsável, sem alterar cotação. |
| Acesso ao Search Console / indexação / PageSpeed de produção | Não verificado | Sem acesso confirmado; a versão proposta ainda não foi publicada. |
| Revisão da identidade | Preservada | Mesmos assets e layout; cartões antes ocupados por depoimentos exibem perfil de público e benefícios de estudo, não comentários atribuídos. |

Após a autorização de produção, reconferir o checkout e os termos comerciais com a responsável, as URLs públicas, compartilhamento, desempenho mobile, e solicitar indexação se houver acesso ao Search Console. Não enviar dados ou iniciar pagamentos durante a auditoria.

## Homologação local da proposta

- npm ci e npm run build: concluídos (TypeScript, Vite, SSR e pré-renderização).
- git diff --check: sem erros de whitespace.
- Playwright/Chromium emulado (320, 390, 768, 1024 e 1440 px): um H1; sem overflow horizontal; imagem hero decodificada; seis FAQs, abertura de FAQ, âncoras internas válidas; três links de inscrição; navegação de teste interceptada localmente sem requisitar checkout externo; sem erros de JavaScript. Fontes externas bloqueadas neste teste.
- JavaScript desativado: H1, seis FAQs, link de inscrição, canonical, JSON-LD, robots/sitemap locais (200). Não representa teste em dispositivo físico nem métricas de desempenho reais.
