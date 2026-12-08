# Anamnese EliteTeam

Página da anamnese online da EliteTeam Consultoria Premium.

- `index.html` é gerado pelo projeto da anamnese (`build.py`); não editar à mão.
- As respostas não ficam neste repositório: o formulário envia para o Google Apps Script da consultoria, que grava na planilha "EliteTeam - Anamneses" e salva as fotos no Google Drive.

- `ficha.html` é a ficha de lead (1 minuto). Use `ficha.html?origem=bio` (ou `stories`, `direct`...) para marcar de onde a pessoa veio. O envio grava na aba "Leads" da mesma planilha e mostra o botão de chamar no WhatsApp.
- `index.html?lead=ID` abre a anamnese já preenchida com os dados da ficha (o link fica na aba "Leads").
- `avaliacao.html` é a avaliação mensal (check mensal). Grava na aba "Avaliações mensais", compara com a avaliação anterior da mesma pessoa (pelo WhatsApp) ou com a anamnese, e salva as fotos na pasta da aluna. Nome e WhatsApp ficam salvos no celular dela para o mês seguinte; também dá para abrir com `avaliacao.html?nome=...&whats=...`.
