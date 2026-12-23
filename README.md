# Sobrevida de pacientes com câncer de pulmão avançado

**Pergunta principal:** quanto tempo sobrevivem pacientes com câncer de pulmão avançado, e a sobrevida difere entre homens e mulheres depois de considerar a idade e o estado funcional do paciente?

Este é um exemplo de **análise descritiva e inferencial** (serviços A e B): perfil dos pacientes, curvas de sobrevida, teste de hipótese e regressão.

📄 **Relatório completo:** [relatorio_sobrevida_cancer_pulmao.pdf](relatorio_sobrevida_cancer_pulmao.pdf)

## Principais resultados

- **Pacientes:** 228, dos quais 165 (72,4%) morreram durante o acompanhamento. O restante estava vivo ao fim do estudo (dados censurados).
- **Sobrevida mediana:** 10,2 meses no total (IC 95%: 9,4 a 11,9). Entre os homens, 8,9 meses; entre as mulheres, 14,0 meses.
- **Teste log-rank:** há evidência de diferença entre as curvas de homens e mulheres (valor-p 0,001).
- **Regressão de Cox (ajustada por idade, sexo e estado funcional ECOG), com 227 pacientes e 164 óbitos:**
  - Mulheres: razão de riscos de 0,58 (IC 95%: 0,41 a 0,80), ou seja, risco estimado de óbito 42% menor que o dos homens.
  - ECOG: razão de riscos de 1,59 por ponto a mais (IC 95%: 1,27 a 1,99).
  - Idade: sem evidência de associação (razão de riscos de 1,01 por ano; valor-p 0,232).
- **Pressuposto de riscos proporcionais:** não indicou violação (valor-p 0,216).

## O que a análise faz

- Descreve o perfil dos pacientes (sexo, idade e estado funcional) e o acompanhamento.
- Estima as curvas de sobrevida de Kaplan-Meier, geral e por sexo, com medianas e probabilidades em 6 e 12 meses.
- Compara homens e mulheres com o teste log-rank.
- Ajusta uma regressão de Cox e verifica o pressuposto de riscos proporcionais.
- Explica em linguagem simples o que é censura e o que é a razão de riscos.

## Limitações

- Estudo observacional, de uma época e de centros específicos: os resultados são **associações**, não causas.
- Amostra pequena, com intervalos de confiança largos.
- O ECOG foi tratado como variável numérica, e há apenas 1 paciente com ECOG 3.
- Um paciente sem ECOG ficou fora do modelo.
- Exemplo de análise, não conclusão clínica: não deve orientar decisões de tratamento.

## Dados e como reproduzir

Os dados são do conjunto `lung` do pacote `survival` do R (pacientes com câncer de pulmão avançado do North Central Cancer Treatment Group).

Para reproduzir: instale o R, o RStudio e o Quarto, instale os pacotes `dplyr`, `ggplot2` e `knitr` (o `survival` já vem com o R), abra `relatorio_sobrevida_cancer_pulmao.qmd` e clique em **Render**.

## Arquivos

- `relatorio_sobrevida_cancer_pulmao.qmd`: código e texto do relatório.
- `relatorio_sobrevida_cancer_pulmao.pdf`: relatório pronto.

Feito por Víctor Marcellus, graduando em Estatística. Outros exemplos: [github.com/Victor-Marcellus](https://github.com/Victor-Marcellus).
