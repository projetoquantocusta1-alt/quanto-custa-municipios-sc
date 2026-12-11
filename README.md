# Projeto Quanto Custa — Prefeituras e câmaras de Santa Catarina

Quanto custam as câmaras municipais e as prefeituras dos 295 municípios de Santa Catarina, desde 2017, corrigido pela
inflação. Endereço: https://quantocustaum.com/quanto-custa-municipios-sc/

## Fontes
- **SICONFI (Tesouro Nacional)**: RREO, Anexo 2 (despesa por função), de cada prefeitura, a cada bimestre.
  A câmara é a função "Legislativa". Começamos pelo SICONFI porque ele recebe o mesmo relatório de todas as
  prefeituras do país e o robô já o lê todos os dias (o TCE-SC tem os dados nota a nota, mas o robô ainda não foi
  testado no site dele). Conferido com o TCE-CE (Fortaleza e Sobral, 2025): a Legislativa (com a parte
  intraorçamentária) é igual ao gasto da câmara, e o total sem a parte intraorçamentária é igual ao gasto total da prefeitura.
- **TSE**: eleitos de 2016, 2020 e 2024 (ligados ao IBGE pelo nome do município).
- **IBGE**: população. **Banco Central**: IPCA.

## Limitações (explicadas também no site, em "Como calculamos")
- Sem nota a nota, fornecedores e gabinetes do prefeito e do vice (por enquanto; o TCE-SC ainda vai ser testado pelo robô).
- O RREO traz o empenhado e o liquidado por função, não o pago.
- Prefeituras que não entregam o relatório ao Tesouro ficam fora do ano e são listadas no site.

## Robô
`python atualizar.py` (todo dia, GitHub Actions). `--semanal` também baixa TSE, IBGE e IPCA. `--so-montar` só refaz o site.
Uma consulta por segundo ao SICONFI.
