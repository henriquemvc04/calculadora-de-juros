# Calculadora de Juros

Simulador de investimentos em juros compostos, feito em HTML, CSS e JavaScript puro. É a funcionalidade de simulação financeira do projeto em grupo **Finance Academy** (plataforma de educação financeira), separada em um repositório próprio.

O código fica na pasta [`calculadora-juros`](./calculadora-juros).

## O que faz

- Calcula o montante final de um investimento com juros compostos.
- Três tipos de aplicação: **Poupança** (taxa mensal), **CDB / Tesouro Direto** (percentual do CDI) e **LCI / LCA** (taxa anual convertida em mensal).
- Valida aporte, taxa e tempo (de 1 a 60 meses) e marca os campos inválidos.
- Guarda o histórico de simulações no navegador com `localStorage` e permite limpar os campos e o histórico.

## Como executar

1. Clone ou baixe este repositório.
2. Abra o arquivo `calculadora-juros/index.html` no navegador.
3. Escolha o tipo de investimento, informe o aporte, o tempo e a taxa.
4. Clique em **Calcular rendimento**.

Não precisa instalar nada.

## Tecnologias

HTML5, CSS3, JavaScript e Bootstrap 5.

## Observações

- A taxa mensal do CDI está fixa no código (`TAXA_CDI_MENSAL = 0,83%`), então o resultado de CDB / Tesouro é uma estimativa e não usa o CDI atual.
- O histórico fica no armazenamento local do navegador usado.
