# CRM Temporada

CRM para gerir hóspedes, imóveis e reservas de aluguel por temporada, em uma única página HTML.

## O que faz

- **Hoje**: lista do que fazer no dia (orçamentos, cobranças de saldo, check-ins, avaliações, aniversários)
- **Funil**: reservas por etapa, com arrastar e soltar
- **Agenda**: ocupação mensal por imóvel; clicar num dia livre cria uma reserva
- **Reservas, Hóspedes e Imóveis**: cadastro, busca, filtros e histórico
- **Mensagens**: modelos de WhatsApp editáveis

## Como roda

O `index.html` é publicado como artefato no claude.ai e guarda os dados no banco do próprio artefato
(coleções `clientes`, `imoveis`, `reservas` e o documento `config/modelos`).

Aberto direto do computador, funciona em modo de prévia: dá para testar, mas nada é salvo.

Os dados de hóspedes e reservas **não** ficam neste repositório, só o código.
