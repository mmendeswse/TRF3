# Calculadora de remuneração do TRF3: Técnico e Analista Judiciário

Calculadora web para estimar a remuneração mensal de **Técnico Judiciário** e **Analista Judiciário** do Tribunal Regional Federal da 3ª Região (TRF3). Você informa cargo, padrão, adicionais e situação pessoal, e ela mostra o valor bruto, os descontos de previdência e imposto de renda e o líquido estimado.

**Acesse:** https://mmendeswse.github.io/TRF3/

É um único arquivo (`index.html`), sem instalação, sem servidor e sem cadastro. Funciona em computador e celular, em tema claro e escuro.

![Calculadora com Técnico no padrão A1](imagens/01-tecnico-a1.png)

> A calculadora é uma estimativa. Ela não substitui o contracheque nem informação oficial do tribunal. Veja a seção [Limites](#limites-e-avisos).

---

## Como usar

1. Escolha o **cargo** (Técnico ou Analista) e a **classe e padrão** (A1 a C13).
2. Informe o **adicional de qualificação** (pós-graduação, segunda graduação, certificações e treinamentos).
3. Se tiver, escolha a **função de confiança (FC)** ou o **cargo em comissão (CJ)**.
4. Marque o **regime previdenciário**, a contribuição ao **Funpresp-Jud** e o número de **dependentes**.
5. Confira os **auxílios** e preencha os que dependem do seu caso.
6. O resultado aparece na hora, à direita (ou abaixo, no celular). O botão **Copiar resumo** copia o resultado em texto e **Limpar campos** volta ao início.

Os campos preenchidos ficam salvos no navegador, para você encontrá-los na próxima visita.

---

## Explicação de cada bloco

### 1. Cargo e padrão

| Campo | O que faz |
|---|---|
| Cargo | Troca a tabela de vencimentos entre Técnico e Analista. |
| Classe e padrão | 13 padrões: classe A (A1 a A5), classe B (B6 a B10) e classe C (C11 a C13). É a progressão na carreira. |

Vencimento básico usado (tabela da Lei 15.293/2025, em vigor desde 1º/7/2026):

| Padrão | Técnico | Analista |
|---|---|---|
| A1 | R$ 4.073,63 | R$ 6.683,70 |
| B6 | R$ 4.846,27 | R$ 7.951,36 |
| C13 | R$ 6.116,55 | R$ 10.035,51 |

Os 13 valores de cada cargo estão no código, no início do `<script>`.

### 2. Formação e adicional de qualificação (AQ)

O AQ é calculado em **VR** (valor de referência), que é de R$ 771,55 (6,5% do CJ-1).

| Título | Valor | Limite |
|---|---|---|
| Doutorado | 5 VR | um título de pós stricto sensu |
| Mestrado | 3,5 VR | um título de pós stricto sensu |
| Especialização | 1 VR cada | até 2 |
| Segunda graduação | 1 VR | 1 |
| Certificação profissional | 0,5 VR cada | até 2 |
| Treinamento (120 h cada) | 0,2 VR cada | até 3, acumula com o resto |

Regras aplicadas: a graduação exigida no ingresso não conta; mestrado ou doutorado entram no lugar de especialização, segunda graduação e certificação; sem pós stricto sensu, a soma de especialização, segunda graduação e certificação fica limitada a 2 VR; o treinamento sempre soma por cima.

![Analista no B6 com mestrado e treinamentos](imagens/02-analista-mestrado.png)

### 3. Função de confiança (FC) ou cargo em comissão (CJ)

- **FC-01 a FC-06:** somam ao vencimento. Há uma opção para considerar ou não a GAJ junto com a FC, porque isso deve ser conferido no seu contracheque.
- **CJ-01 a CJ-04:** duas formas de pagamento. A primeira é manter o cargo efetivo e receber **65% do valor do CJ**. A segunda é receber o **valor integral do CJ**, caso em que a calculadora zera vencimento, GAJ e AQ do cargo efetivo e mostra um aviso.

### 4. Previdência e imposto de renda

| Campo | O que faz |
|---|---|
| Regime previdenciário | Ingresso até 13/10/2013: contribuição sobre toda a remuneração. Ingresso depois: contribuição limitada ao teto do RGPS. |
| Funpresp-Jud | Percentual de 6,5% a 8,5% aplicado **só sobre o que passa do teto** (só no regime novo). |
| Dependentes | Cada um reduz a base do imposto de renda em R$ 189,59. |
| FC/CJ na base | Opção para incluir a FC ou o CJ na base da previdência. |

![FC-04 com regime anterior de previdência](imagens/03-fc-regime-anterior.png)

### 5. Auxílios e outros descontos

| Item | Tratamento |
|---|---|
| Auxílio-alimentação | R$ 1.860,51 por mês. Somado ao líquido, fora da base de PSS e IR. |
| Assistência pré-escolar | R$ 1.288,47 por dependente. Somada ao líquido. |
| Auxílio-transporte e auxílio-saúde | Valores digitados por você. Somados ao líquido. |
| Plano de saúde | Valor digitado por você. Descontado do líquido. |

---

## Como o cálculo é feito

```
Vencimento básico (tabela do padrão)
+ GAJ (140% do vencimento básico)
+ AQ  (VR × pontos de titulação + 0,2 VR por treinamento)
+ FC ou CJ
= VALOR BRUTO

Previdência (PSS) = alíquotas progressivas sobre a base
IRRF = tabela progressiva - redutor, depois de deduções
LÍQUIDO = bruto - PSS - Funpresp - IRRF - plano de saúde + auxílios
```

**PSS 2026 (alíquotas progressivas por faixa):**

| Faixa (R$) | Alíquota |
|---|---|
| até 1.621,00 | 7,5% |
| até 2.902,84 | 9% |
| até 4.354,27 | 12% |
| até 8.475,55 | 14% |
| até 14.514,30 | 14,5% |
| até 29.028,57 | 16,5% |
| até 56.605,73 | 19% |
| acima | 22% |

No regime novo, a base para no teto do RGPS (R$ 8.475,55), o que dá no máximo cerca de R$ 988,09 de contribuição.

**Imposto de renda:** desconto simplificado de R$ 607,20 ou deduções legais (vale o maior), tabela progressiva mensal (7,5%, 15%, 22,5% e 27,5%), e redutor da Lei 15.270/2025 para rendimentos até R$ 7.350.

### Exemplo conferido: Técnico no A1, sem adicionais

| Item | Valor |
|---|---|
| Vencimento básico | R$ 4.073,63 |
| GAJ (140%) | R$ 5.703,08 |
| **Bruto** | **R$ 9.776,71** |
| PSS | R$ 988,09 |
| Imposto de renda | R$ 1.508,14 |
| Auxílio-alimentação | R$ 1.860,51 |
| **Líquido estimado** | **R$ 9.140,99** |

---

## No celular

A página se adapta à tela pequena: os campos ficam em uma coluna e o resultado vem abaixo.

![Versão para celular](imagens/04-celular.png)

---

## Limites e avisos

- Valores para **um mês cheio**, com a tabela vigente desde **1º/7/2026**.
- **Não entram** no cálculo: GAE e GAS, 13º salário, férias, pensão alimentícia, empréstimos e descontos de entidades.
- **Teto constitucional** não é verificado.
- Valores de **FC e CJ** vêm das tabelas da análise feita para este projeto e devem ser conferidos no contracheque.
- Se a **GAJ** é paga junto com a FC é uma opção que você deve confirmar no seu caso.
- O tratamento dos auxílios como isentos de PSS e IR segue a regra do auxílio-alimentação do servidor civil federal.

## Bases legais e fontes

- Lei 11.416/2006 (carreiras do Judiciário da União): GAJ, progressão, AQ, FC e CJ.
- Lei 15.293/2025: tabelas de vencimento a partir de 1º/7/2026.
- Portaria Interministerial MPS/MF 13/2026: alíquotas e teto do PSS e do RGPS.
- Lei 15.270/2025: imposto de renda, redutor e desconto simplificado.
- Portaria Conjunta CNJ 1/2026: auxílio-alimentação e assistência pré-escolar.
- Decreto 3.887/2001: natureza indenizatória do auxílio-alimentação.

## Estrutura do repositório

```
index.html   a calculadora (HTML, CSS e JavaScript em um só arquivo)
favicon.*    ícone da aba do navegador (svg, png e ico)
imagens/     capturas de tela usadas neste README
README.md    esta página
```

Para usar offline, baixe o `index.html` e abra no navegador.
