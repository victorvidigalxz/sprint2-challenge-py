# ChargeGrid Intelligence

GoodWe Challenge · FIAP · 2026 — Sprint 2

## Sobre o Projeto

O ChargeGrid Intelligence é uma solução para gerenciar estações de recarga de veículos elétricos em ambientes comerciais, otimizando o uso de energia, controlando a demanda e integrando geração solar.

Na Sprint 1, identificamos 5 problemas críticos da recarga comercial de EVs (sobrecarga em horários de pico, fragmentação de protocolos, monetização complexa, experiência fragmentada e desperdício de energia solar) e propusemos soluções para cada um.

Na Sprint 2, desenvolvemos uma prova de conceito em Python que simula, de forma integrada, três dessas soluções:

- **Controle de Demanda**: um algoritmo de balanceamento de carga que redistribui a potência entre 8 carregadores para não ultrapassar o limite de energia contratado.
- **Eficiência Energética**: a geração de energia solar é somada ao sistema, reduzindo a quantidade de energia que precisa vir da rede elétrica.
- **Dashboard**: um painel comparando a demanda "antes" e "depois" do balanceamento, com indicadores de impacto (redução de picos, energia economizada, participação solar).

Na simulação de um dia, o sistema reduziu em 65% os momentos em que o limite de energia seria excedido e cortou o pico máximo de demanda em 37%, enquanto 23% da energia total foi suprida por geração solar.

## Equipe

| Nome | RM |
|---|---|
| Victor Vidigal | 571318 |
| Gabriel Savoy | 568991 |
| Luigi Borgheti | 569958 |
| Raphael Tien | 570261 |
