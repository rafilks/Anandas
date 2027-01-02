# SPEC.md — Anandas em Natal 2027

Documento vivo de referência do aplicativo **Anandas em Natal 2027**. Use este arquivo junto com o `index.html` em qualquer conversa futura com IA para manter as regras de negócio, integrações e restrições sem regressões.

## 1. Visão Geral e Arquitetura
- **Tipo:** Single-Page Application (SPA) estática em um único arquivo `index.html`.
- **Hospedagem:** GitHub Pages (branch `main`, raiz `/`).
- **Interface:** Tailwind CSS (CDN `3.4.17`), Chart.js (`4.4.1`), Lucide Icons (`0.460.0`), tema praiano responsivo (azul-mar, turquesa, areia, coral e amarelo sol), imagem de capa embutida em Base64.
- **Persistência na nuvem:** Google Sheets (aba `PainelDB`) via **Google Apps Script Web App**.
  - **Leitura (`GET`):** pública em Modo Leitura (todos os viajantes veem sempre a última versão salva ao abrir o link).
  - **Escrita (`POST`):** protegida por `ADMIN_PIN` configurado **apenas** no Apps Script (nunca gravado no `index.html`). Requisições `POST` usam `Content-Type: text/plain;charset=utf-8` para evitar preflight CORS.
  - **Auto-save:** debounce de 900 ms após cada alteração quando conectado em Modo Editor.
  - **Fallback offline/local:** `localStorage` (`anandas_natal_2027_v1` e `anandas_natal_2027_sync_v1`) + modal **Backup / Enviar** (exportar/importar `.json`).
  - **URL da API embutida em `DEFAULT_SHEETS_API_URL`:** `https://script.google.com/macros/s/AKfycbzYeT1LttHcchzF9xdZeoxnmlZMX7_twkOiVkR3PZ_J11FCCGCy9Wl-cg_Vk6o9j7I/exec`.

## 2. Dados da Viagem
- **Grupo:** Anandas
- **Destino:** Natal, RN
- **Período:** 22/05/2027 a 29/05/2027 (8 dias)
- **Voos:**
  - **Ida (Sáb, 22/05/2027):** Azul 2400 (`AD2400` / `AZU2400`) — Campinas (VCP) → Natal (NAT)
  - **Volta (Sáb, 29/05/2027):** Azul 2401 (`AD2401` / `AZU2401`) — Natal (NAT) → Campinas (VCP)

### Viajantes (14 no total)
1. Rafael
2. Angelica
3. Eva
4. José
5. Marcelo
6. Elisangela
7. Dejanira
8. Luciane
9. Cicero
10. Lourdes
11. Renato
12. Sandra
13. Lucas *(criança)*
14. Lais *(criança)*

## 3. Regras de Negócio Inegociáveis
1. **Passagens (14 viajantes × 10 parcelas):**
   - Meses: `set/26`, `out/26`, `nov/26`, `dez/26`, `jan/27`, `fev/27`, `mar/27`, `abr/27`, `mai/27`, `jun/27`.
   - Valor unitário por parcela: `90.81644259094944` (exibido como **R$ 90,82**).
   - Total por pessoa: **R$ 908,16**.
   - Total do grupo: `12714.30196273292` (exibido como **R$ 12.714,30**).
   - Todos os **14 viajantes** aparecem na aba **Passagens** (incluindo Lucas e Lais).
   - Exportação em CSV disponível.
2. **Gastos e Acerto de Contas (apenas 12 adultos):**
   - **Lucas** e **Lais** são crianças e ficam **fora** de *Quem pagou*, *Quem dividiu*, *Acerto de contas* e *Saldo por viajante* (filtrados via constante `ADULTS`).
   - O algoritmo de **Acerto de contas** usa simplificação gulosa de dívidas para minimizar o número de Pix. Por isso, o valor devido por uma pessoa pode ser dividido em duas transferências para credores diferentes (ex.: `51,50 + 15,42 = 66,92`).
3. **Destaque da Tela Início:**
   - Durante a viagem (`22/05/2027` a `29/05/2027`), destaca automaticamente o cardápio e a escala do dia atual; fora desse período, exibe **22/05**.
4. **Demais abas:**
   - **Passeios:** sugestões com preço estimado/pessoa e grupo (14), votação, status (`ideia`, `reservado`, `pago`), atribuição de data e visão alternativa *Roteiro por Dia*.
   - **Cardápio:** café da manhã, almoço e jantar editáveis para cada um dos 8 dias.
   - **Escala:** tarefas de limpeza/apoio por data, com seleção múltipla entre os 14 viajantes e status de conclusão.
   - **Diário:** registros cronológicos da viagem por dia e autor.

## 4. Integrações Externas (sem chave de API)
- **Clima:** Open-Meteo HTTPS público (`latitude=-5.7945`, `longitude=-35.2110`, `forecast_days=16`, `timezone=America/Fortaleza`). Exibe o clima atual até maio e passa a mostrar os dias da viagem automaticamente quando entrarem na janela de 16 dias.
- **Liturgia Diária Católica (Evangelho do Dia no cabeçalho):**
  - Substitui a informação redundante dos voos no banner principal.
  - Consulta automática via APIs públicas CORS: `https://liturgia.up.railway.app/v2/` (principal) com fallback para `https://api-liturgia-diaria.vercel.app/` (CNBB) e fallback local de `01/01/2027` (`Lc 2,16-21`).
  - Exibe capítulo/intervalo de versículos, celebração litúrgica, frase central destacada e modal para ler a passagem completa.
- **Monitoramento de voos (links diretos nos cartões de voo):**
  - AD2400: `https://www.flightradar24.com/data/flights/ad2400` e `https://pt.flightaware.com/live/flight/AZU2400`
  - AD2401: `https://www.flightradar24.com/data/flights/ad2401` e `https://pt.flightaware.com/live/flight/AZU2401`
- **Analytics (Google Analytics 4):** Configurado via `GA4_MEASUREMENT_ID` no `<head>` do `index.html` (ativo quando preenchido com ID `G-...` válido), medindo `page_view` por aba (`switchTab`) e eventos de uso das funcionalidades (`trackEvent`).

## 5. O Que NÃO Deve Aparecer no App
- Custos de compra/aquisição de milhas (aba `Variaveis` da planilha original).
- Aviso ou destaque visual (`*`, cor coral, lembrete na tela Início ou pendência padrão) dizendo que `jun/27` vence após a viagem.
- Aviso na aba **Passagens** dizendo que as parcelas vieram importadas/marcadas da planilha.
- Lucas e Lais nas listas de divisão de gastos ou acerto de contas.
- Senha `ADMIN_PIN` dentro do arquivo `index.html`.

## 6. Template de Prompt para Novos Ajustes
Ao abrir uma nova conversa para evoluir o painel, anexe `index.html` e `SPEC.md` e envie:

```text
Contexto: App Anandas em Natal 2027 (index.html único + Google Sheets/Apps Script).
Siga integralmente o SPEC.md anexado sem quebrar as regras existentes nem a URL DEFAULT_SHEETS_API_URL.

Mudança pedida agora:
- [Descreva 1 ou 2 ajustes objetivos]

Entrega: faça edição pontual no index.html mantendo o layout praiano e todas as demais funções intactas.
```

## 7. Histórico Resumido (Changelog)
- **v1.0:** Criação do painel praiano com 7 abas, imagem de capa de Natal, dados iniciais da planilha (14 viajantes, `set/26`–`dez/26` pagos) e clima ao vivo via Open-Meteo.
- **v1.1:** Adicionada sincronização com Google Sheets + Apps Script (leitura pública, escrita protegida por `ADMIN_PIN` e auto-save), com URL `/exec` embutida.
- **v1.2:** Lucas e Lais removidos da divisão de gastos e acerto de contas (`ADULTS`); removidos todos os avisos sobre `jun/27` após a viagem.
- **v1.3:** Adicionados links diretos de monitoramento de voo (Flightradar24 e FlightAware) para `AD2400` e `AD2401`.
- **v1.4:** Removido o aviso de parcelas importadas da aba **Passagens**.
- **v1.5:** Adicionado cartão **Evangelho do Dia** (Liturgia Diária Católica) no cabeçalho no lugar dos voos, com capítulo/versículos, frase central em destaque e modal para leitura completa.
- **v1.6:** Adicionado tour guiado interativo **Como usar** (6 passos com navegação entre abas), exibido automaticamente apenas na primeira visita de cada navegador (`anandas_natal_2027_tour_seen_v1`).
- **v1.7:** Corrigido bug de voto múltiplo nos passeios — agora cada aparelho tem toggle **Votar / Votado** único salvo em `localStorage` (`anandas_natal_2027_voted_v1`), evitando soma infinita.
- **v1.8:** Adicionado **Feed de Atividades & Eventos em Natal, RN** na tela Início com links diretos para agendas oficiais (Visite Natal, Sympla Natal, Visit RN, Mapa Cultural), eventos recorrentes/destaques de maio e formulário colaborativo salvo na Planilha Google (`state.activities`).
- **v1.9:** Adicionado **Hub de Cotação de Veículos — Natal (NAT)** na tela Início com atalhos diretos para Rentcars, Rentalcars, Localiza, Movida, Unidas e Foco, além de quadro comparativo colaborativo (`state.carQuotes`) ordenado pelo menor preço, com cálculo automático de diária (÷7) e valor por adulto (÷12).
- **v1.10:** Ajustado o hub **Cotação de Veículos** para ser apenas informativo (removida a divisão de custo por adulto; exibe apenas **Total 7 dias** e **Por diária**).
- **v1.11:** Removido o **Feed de Atividades & Eventos** da tela Início para reduzir o scroll e manter a home enxuta.
- **v1.12:** Adicionada instrumentação de **Google Analytics 4 (GA4)** via `GA4_MEASUREMENT_ID`, medindo visualização de abas (`page_view`) e eventos de funcionalidades (`trackEvent`).
- **v1.13:** Corrigida a formatação dos versículos na **Liturgia Diária (Evangelho do Dia)** — números de versículos grudados no texto agora são separados e destacados em sobrescrito estilo bíblico, além de removidos da frase em destaque (`extractCentralQuote`).
