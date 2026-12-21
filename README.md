![Samuel Andrei, Engenheiro Full Stack](./banner.png)

**Entro na operação, descubro onde o tempo e o dinheiro vazam, construo o software que resolve e volto com a conta do que foi economizado.**

Estudante de Engenharia de Software (UTFPR) · [LinkedIn](https://linkedin.com/in/samuel-andrei) · [E-mail](mailto:samuelandreit.teixeira@gmail.com)

**Aberto a:** vagas de Engenheiro Full Stack e Engenheiro de IA · projetos de software sob medida

---

## Resultados em clientes

### Sucatão Agrícola: dois sistemas viraram um
**Antes:** R$ 1.600 por mês num sistema de gestão, mais uma segunda ferramenta para emitir notas e colher a assinatura do cliente. Dois sistemas lentos e com funções faltando, e o tempo do motorista e de quem lança as notas se perdia entre eles.
**Construí:** um sistema sob medida que faz os dois fluxos.
**Resultado:**
- O sistema principal caiu de R$ 1.600 para R$ 800 por mês, e a segunda ferramenta deixou de existir. Juntos, **mais de R$ 15 mil por ano** em licenças.
- 4 a 5 pessoas usam todo dia.
- Estimativa de **240 a 330 horas por ano** poupadas em notas e digitação.

### TR Motors: o lead entra uma vez e chega sozinho onde precisa
**Antes:** o financeiro abria o sistema da revenda todo dia para exportar o mesmo relatório e atualizar uma planilha. O comercial controlava leads e vendas no Excel. Os donos não tinham visão geral do negócio, não havia CRM e os leads ficavam sem acompanhamento.
**Construí:** um CRM com painel de BI. O lead é cadastrado uma vez e segue automaticamente para o Revenda Mais.
**Resultado:**
- Acabaram o relatório manual diário e as planilhas de leads.
- Cerca de 16 pessoas usam: 3 SDRs, 10 vendedores e 2 a 3 donos.
- Estimativa de **375 a 700 horas por ano** poupadas. A assinatura do Revenda Mais continua, então aqui o ganho é tempo e visão do negócio.

**Somando os dois:** mais de **R$ 25 mil por ano** economizados (licenças e horas de trabalho) e mais de **600 horas por ano** poupadas.

### Assistente de documentação para ERP: GT Sistemas
Responde dúvidas do ERP com busca vetorial, reranking por LLM e resposta ancorada na documentação. [Código](https://github.com/Samuel-Drei/rag-gtsistemas) · [demo ao vivo](https://gtsistemas.streamlit.app/) · [vídeo](https://youtu.be/PCBBV0heSv8)
- Em uso diário por 4+ profissionais, principalmente de vendas, desde jun/2026.
- Tempo de resposta de **30 a 45 min para 1 a 2 min**, com cerca de 560 perguntas respondidas.
- Num teste com perguntas fixas: latência de **15,8 s para 5,2 s**, 67% menos tokens e 88% de acerto.

## Também em produção
- **Relatórios de Meta Ads no WhatsApp (n8n):** cerca de 8 h por semana de trabalho manual a menos e R$ 300 por mês a menos em plataforma de terceiros, para uma rede de revenda com 3 lojas. [Código](https://github.com/Samuel-Drei/ads_campaign-report-automation)
- **Pipeline de prospecção B2B:** mais de 10 mil e-mails processados. [Código](https://github.com/Samuel-Drei/email-scraper-automation)
- **Hardening de VPS:** portas expostas de 16 para 3, com firewall, fail2ban e SSH por chave.
- **15+ sites em Next.js** com SEO técnico para clientes reais.

---

## 12 sistemas em produção

| Sistema | O que é |
|---|---|
| TR CRM | CRM e acompanhamento de leads de uma concessionária |
| Baú do End | Memória compartilhada entre agentes de IA, via MCP |
| Realiza | Aplicativo mobile, iOS e Android |
| Acerta Mais | Sistema de promoções: app mobile e painel web |
| Help Me | Plataforma para prestadores de serviço, com painel administrativo |
| Media Hub | Sistema para agências de marketing |
| Quantex | Sistema de gestão de produtos dentro do site |
| Physiotech | Sistema de gestão |
| Plenos | Site com back-end |
| Tezla Hotel | Site com tracking e analytics |
| GT Sistemas | Assistente RAG e hardening da infraestrutura |
| Assistente RAG | Busca em documentos com resposta gerada por LLM |

## Como trabalho

1. **Mapeio o processo** com quem executa e anoto o ponto de partida: minutos, erros e custo.
2. **Coloco uma versão funcionando na mão do time**, não uma demonstração.
3. **Meço contra o ponto de partida.** Se o número não se mexe, eu digo.
4. **Documento e entrego**, para o time não depender de mim.

**O que eu não faço:** publicar resultado que não sei explicar como foi medido, apresentar estimativa como medição (estimativas vêm marcadas) e deixar servidor com porta aberta sem necessidade.

## Stack

Python · JavaScript · API REST · LLM · prompt engineering · RAG · agentes · MCP · n8n · PostgreSQL · Docker · hardening de servidores

---

<sub>**Como estimei os números.** Licenças: R$ 1.600 para R$ 800 por mês no Sucatão é o valor real do cliente, e a segunda ferramenta vem da conta dele. Horas: TR Motors, 20 a 30 min por dia no financeiro e 5 a 10 min por dia para cada um dos 13 vendedores e SDRs; Sucatão, 45 a 60 min por dia de quem lança notas e 10 a 15 min por dia do motorista; 22 dias úteis por mês. Em reais, usei R$ 25 por hora como premissa. São estimativas, e os tempos reais virão nas próximas versões.</sub>
