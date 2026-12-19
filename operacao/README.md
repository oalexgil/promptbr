# Operação do AI Fidelity Pack

## Decisão de 21/11/2026

Priorizar a validação do pack existente por R$ 29. A home encaminha para uma amostra de revisão editorial. O cadastro pelo produto leva a uma inscrição gratuita na newsletter geral com a campanha ai-fidelity. A publicação dessas páginas não ativa cobrança. Os arquivos pagos ficam fora do site público.

Foram conferidos dois ZIPs v1. O pacote com nomes separados por sublinhados contém o manual PDF, 16 prompts em Markdown, guia rápido em Markdown, dois CSVs, licença e checker HTML. O outro tem conteúdo diferente. Na entrega, selecionar a versão que corresponde à página. Antes de ativar vendas, preparar um ZIP para clientes sem o arquivo interno Gumroad_Listing.txt, validar a licença e fazer uma compra, entrega e reembolso em modo de teste.

## Ordem de trabalho

| Ação | Impacto | Esforço | Risco | Dependência e evidência para avançar |
|---|---|---|---|---|
| Conferir atribuição e cadastro confirmado | Alto | Baixo | Baixo | Acesso aos dados agregados do Beehiiv e teste com endereço controlado. Conferir a campanha na exportação. |
| Medir visitas à oferta | Alto | Baixo | Baixo | Analytics com consentimento ou contagem agregada disponível. Confirmar visualizações na página de produto. |
| Homologar pagamento e entrega | Alto | Médio | Médio | Sandbox do provedor, arquivo final privado e confirmação de entrega. Cobrança real depende do proprietário. |
| Testar distribuição por um guia de design e um vídeo | Médio | Médio | Baixo | Medição pronta, fontes e licenças revisadas. Comparar visitantes e inscrições por origem. |
| Avaliar Mockup Vision com artes de controle | Médio | Médio | Médio | Cena plana e oblíqua, tipografia, logos e cor conhecidos. Comparar o PNG exportado ao original antes de vender acesso. |
| Reavaliar Creative-IA e Cérebro | Baixo agora | Médio | Médio | Integrar quando a distribuição manual ou a consolidação de indicadores consumir tempo mensurável. |

## Registro mensal

Copiar indicadores.csv para armazenamento privado. Usar um mês, produto e origem por linha. Preencher somente dados agregados com fonte e período. Célula vazia significa indisponível. Usar zero somente com medição. Para pedidos, usar transações confirmadas no provedor. Para contatos, usar cadastros confirmados no Beehiiv. Visitas vêm da ferramenta de aquisição. Para visitas únicas em múltiplas origens, usar o total deduplicado do provedor. Lançar custos compartilhados uma vez, sem replicá-los em cada origem.

Calcular conversão de cadastro e de compra dividindo, respectivamente, cadastros e pedidos pelos visitantes do mesmo período e escopo. Ticket médio = receita bruta / pedidos pagos. Receita líquida operacional aqui = bruta menos reembolsos, taxas e tributos. Deduzir infraestrutura, APIs e aquisição para estimar a contribuição antes de remuneração do trabalho. CAC pago = gasto de aquisição / novos compradores atribuídos à campanha paga. Divisor zero ou ausente deixa o indicador indefinido. MRR considera apenas assinaturas vigentes. Venda avulsa entra na receita do mês.

Para conteúdo, registrar visualizações e retenção no YouTube Analytics, custo de APIs por vídeo e minutos de revisão por peça. Para Mockup Vision, registrar tentativas, exportações aproveitáveis, custo de geração e falhas. Só calcular custo unitário com custo e volume do mesmo período.

## Critérios iniciais de decisão

Limiares escolhidos para o primeiro experimento. Antes de 200 visitantes qualificados com rastreamento verificado, considerar a amostra insuficiente. Com 200 visitantes e menos de 5 cadastros atribuídos, revisar proposta ou origem antes de produzir outro pack. Com 10 ou mais cadastros atribuídos, priorizar o piloto pago, sujeito à autorização. Entre esses limites, testar outra origem e reavaliar após mais 100 visitas. Expandir catálogo somente após pelo menos 5 compras confirmadas, entrega verificada e contribuição positiva. Registrar reembolsos e horas antes de reinvestir.

A R$ 29, 345 vendas somam R$ 10.005 brutos. Cenário ilustrativo com 1% de conversão exigiria cerca de 34.500 visitas qualificadas por mês. Ainda faltam medições para prever volume e prazo.

## Revisão de 28/11/2026

A oferta passa a medir visitas com a propriedade GA4 já usada no site e o evento fidelity_signup_click para o botão de cadastro. O controle de preferência fica junto da oferta. O código só carrega a tag com aceite explícito e usa a preferência já registrada no site. A URL enviada na configuração omite a consulta e a referência anterior. A contagem abrange visitantes que consentiram e pode sofrer bloqueio pelo navegador.

Validar recebimento na propriedade GA4 por página, evento e período. No Beehiiv, filtrar cadastros confirmados pela campanha ai-fidelity no mesmo intervalo, descontando inscrições de teste. Um clique não comprova inscrição. Sem totais agregados confirmados nos dois provedores, manter a oferta em validação. A homologação de pagamento depende de acesso Stripe em modo de teste.

### Distribuição orgânica — guia editorial

Publicado guia-mockup-capa-de-livro.html, com exemplo próprio, entrada pelo blog e pelo artigo de design. A inscrição direta pelo guia acrescenta utm_content=guia-capa à campanha ai-fidelity. Quem chega pelo guia e depois navega pela oferta usa a campanha geral. Confirmar o conteúdo atribuído em relatório privado antes de avaliar resultado. Priorizar distribuição gratuita e manutenção do conteúdo existente.

## 04/12/2026 — Distribuição pela página inicial

O destaque do pack na home também leva ao guia de capas. O caminho guia → amostra do pack → newsletter mantém a origem guia-capa. Somente esse valor editorial conhecido é encaminhado. Comparar cadastros confirmados no relatório privado antes de avaliar demanda.

### Homologação do checkout em sandbox

Em 04/12/2026, a página hospedada pela Stripe exibiu o pack e a indicação Sandbox. Uma compra com cartão de teste e dados fictícios chegou à confirmação de pagamento. A tela de confirmação não exibiu link de entrega. O proprietário confirmou ter efetuado o reembolso no painel de teste. Falta verificar se o comprador consegue receber e abrir o ZIP final por acesso privado. Manter a oferta pública na amostra gratuita e excluir a simulação dos indicadores comerciais.

## 05/12/2026 — Do briefing à prova de capa

O guia de engenharia de prompt passa a encaminhar o leitor da seção sobre briefing para as três provas do guia de mockup existente. O caminho público da amostra ao formulário Beehiiv respondeu, e os quatro testes de consentimento e funil passaram sobre os arquivos publicados. A campanha e a origem editorial chegam ao endereço do formulário. Confirmar inscrição atribuída ainda depende de relatório agregado do Beehiiv. Sem totais comparáveis de visitas consentidas e cadastros confirmados, manter a amostra gratuita. A entrega privada após pagamento continua pendente.

## 12/12/2026 — Exemplo acessível dentro da revisão gratuita

A revisão de capa pedia para comparar arquivos que um visitante novo poderia ainda não ter. Inserido no checklist um link para as três provas existentes de *Maré de dentro*, com um exercício de conferência dos acentos. Os quatro testes passaram na versão publicada e na proposta. Na rota guia → amostra → newsletter, o link direto e o formulário incorporado receberam a mesma campanha e origem. O formulário de destino exibiu o campo de e-mail. A contagem de inscrições atribuídas e a avaliação do limiar de visitantes seguem dependentes dos relatórios privados dos provedores. Manter distribuição orgânica da amostra e a entrega paga em validação.

## 19/12/2026 — Navegação entre as provas e o checklist

O guia agora aponta para o checklist dentro da amostra e o link de volta aponta para as três provas. Antes, ambos abriam o início da página. Validamos os destinos HTML, os quatro testes existentes e o caminho até o campo de e-mail do Beehiiv. A navegação pela amostra preserva campanha e origem no formulário e no link direto. A medição de demanda continua dependente dos totais privados de visitas consentidas e cadastros confirmados. A entrega privada após a compra de teste também aguarda comprovação.
