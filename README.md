# Site de agendamento — Dra. Dandara Villena

Página única para a Dra. Dandara Villena, enfermeira esteta em Brasília. A cliente escolhe procedimento, dia e horário, e o pedido é enviado como mensagem pronta no WhatsApp.

## Como editar

Abra `index.html` e procure o bloco `CONFIGURAÇÃO` no início do script:

- `WHATS`: número do WhatsApp (com 55 e DDD)
- `SERVICOS`: procedimentos e descrições
- `AGENDA`: horários por dia da semana (0 = domingo, 6 = sábado)
- `FECHADO`: feriados e folgas (AAAA-MM-DD)

Textos marcados com a classe `todo` (aparecem em laranja) ainda precisam ser preenchidos: COREN, endereço, valores e formação.

## Publicação

Publicado pelo GitHub Pages a partir da branch `main`. Para usar um domínio próprio, configure em Settings → Pages → Custom domain.
