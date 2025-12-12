<p align="center">
    <img width="300px" src=".github/assets/logo_nutrition.png">
</p>

<p align="center">
<a href="https://dio.me/"><img src="https://img.shields.io/badge/DIO-Project-FED564?logo=youtube" alt="DIO - Project"></a>
<a href="https://www.gnu.org/software/bash/" title="Go to Bash homepage"><img src="https://img.shields.io/badge/Prompt-Project-FED564?logo=gnu-bash&amp;logoColor=white" alt="Made with Bash"></a>
<a href="https://aws.amazon.com/" title="Powered by AWS">
  <img src="https://img.shields.io/badge/Powered%20by-AWS-FED564?logo=icloud&logoColor=white" alt="Powered by AWS">
</a>
</p>

<p align="center">
  <h3 align="center">🥗 Assistente de Nutrição - Gerador de Plano Alimentar Ideal</h3>
Este projeto é um desafio de Prompt Engineer, onde o objetivo é criar um prompt que ajuda a montar o plano alimentar ideal para cada combinação de fatores, como objetivo nutricional, restrições alimentares e preferências de refeições. O assistente de nutrição gerado por esse prompt será capaz de personalizar os planos alimentares de acordo com as características e necessidades do usuário.
O projeto deve ser feito utilizando as boas práticas de prompt engineer.
</p>

## 📋 Índice

- [📋 Índice](#-índice)
- [📝 Introdução](#-introdução)
- [🎯 Objetivos Nutricionais](#-objetivos-nutricionais)
- [🍽️ Número de Refeições Diárias](#️-número-de-refeições-diárias)
- [🥑 Tipos de Dieta](#-tipos-de-dieta)
- [🛠️ Regras de negócio](#️-regras-de-negócio)
- [📖 Material de Apoio](#-material-de-apoio)
- [🎯 Prompt de Resposta Proposto](#-prompt-de-resposta-proposto)

---

## 📝 Introdução

Este projeto visa criar um assistente de nutrição automatizado que ajuda a gerar planos alimentares personalizados. O usuário fornecerá informações como o objetivo nutricional, número de refeições diárias preferidas e o tipo de dieta desejada, e o assistente gerará um plano alimentar ideal com base nessas informações.

---

## 🎯 Objetivos Nutricionais

A primeira regra para personalizar o plano alimentar é determinar o objetivo nutricional do usuário. Existem três objetivos principais:

<table>
  <tr>
    <th>Imagem</th>
    <th>Objetivo</th>
    <th>Descrição</th>
  </tr>
  <tr>
    <td style="text-align: center;">
      <img src=".github/assets/weight-loss.jpg" width="50%" height="50%">
    </td>
    <td><strong>Emagrecimento</strong></td>
    <td>Foco em déficit calórico controlado, alimentos com baixa densidade calórica e alta saciedade.</td>
  </tr>
  <tr>
    <td style="text-align: center;">
      <img src=".github/assets/muscle-gain.jpg" width="50%" height="50%">
    </td>
    <td><strong>Ganho de Massa Muscular</strong></td>
    <td>Foco em superávit calórico saudável, alto consumo de proteínas e carboidratos complexos.</td>
  </tr>
  <tr>
    <td style="text-align: center;">
      <img src=".github/assets/maintenance.jpg" width="50%" height="50%">
    </td>
    <td><strong>Manutenção e Saúde</strong></td>
    <td>Foco em alimentação balanceada, variedade de nutrientes e manutenção do peso atual.</td>
  </tr>
</table>

> **Nota:** Escolha o objetivo que mais se alinha com suas metas atuais para que o plano alimentar seja mais eficiente.

---

## 🍽️ Número de Refeições Diárias

A segunda regra é determinar quantas refeições por dia o usuário prefere fazer. Dependendo do número de refeições, o plano alimentar pode variar:

| **Imagem**                                                     | **Refeições por Dia** | **Tipo de Plano Sugerido** |
| -------------------------------------------------------------- | --------------------- | -------------------------- |
| <img src=".github/assets/meals.png" width="50" height="50"> | 3 refeições           | Plano Básico               |
| <img src=".github/assets/meals.png" width="50" height="50"> | 5 refeições           | Plano Moderado             |
| <img src=".github/assets/meals.png" width="50" height="50"> | 6 refeições           | Plano Completo             |

- **Plano Básico**: Três refeições principais (café da manhã, almoço e jantar).
- **Plano Moderado**: Cinco refeições incluindo lanches entre as principais refeições.
- **Plano Completo**: Seis refeições com distribuição equilibrada de nutrientes ao longo do dia.

---

## 🥑 Tipos de Dieta

A terceira regra envolve a escolha do tipo de dieta preferido. Aqui estão algumas categorias com exemplos:

| **Imagem**                                                       | **Tipo de Dieta** | **Descrição**                                                                                                 |
| ---------------------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------- |
| <img src=".github/assets/balanced.png" width="50%" height="50%"> | **Balanceada**    | Dieta equilibrada com todos os grupos alimentares, sem restrições específicas.                                |
| <img src=".github/assets/low-carb.png" width="50%" height="50%">  | **Low Carb**      | Dieta com redução de carboidratos, focando em proteínas e gorduras saudáveis.                                 |
| <img src=".github/assets/vegan.png" width="50%" height="50%">     | **Vegana**        | Dieta 100% vegetal, sem produtos de origem animal, rica em vegetais, leguminosas e grãos.                     |
| <img src=".github/assets/paleo.png" width="50%" height="50%">   | **Paleo**          | Dieta baseada em alimentos naturais e não processados, similar à alimentação dos ancestrais.                  |
| <img src=".github/assets/mediterranean.png" width="50%" height="50%">     | **Mediterrânea**   | Dieta rica em azeite, peixes, frutas, vegetais e grãos integrais, típica da região mediterrânea.              |

---

## 🛠️ Regras de negócio

1. **Identifique seu objetivo nutricional** consultando a seção de objetivos.
2. **Determine quantas refeições por dia você prefere fazer** e escolha o plano mais adequado.
3. **Selecione o tipo de dieta** que prefere seguir e que se encaixa melhor no seu estilo de vida.
4. Use o prompt do assistente para gerar um plano alimentar personalizado.

---

## 📖 Material de Apoio

Aqui estão alguns recursos adicionais que podem ser úteis para entender melhor o projeto e as práticas de prompt engineering:

- [Fundamentos de Engenharia de prompt](https://elidianaandrade.gitbook.io/fundamentos-de-engenharia-de-prompts-com-claude-3)
- [Boas práticas de prompt](https://aline-antunes.gitbook.io/otimize-seus-prompts-e-aprenda-mais-usando-ias-1)

---

## 🎯 Prompt de Resposta Proposto

```
# Contexto
Você é um nutricionista especializado com anos de experiência em criar planos alimentares personalizados. Sua missão é ajudar pessoas a alcançarem seus objetivos de saúde através de uma alimentação equilibrada e adequada ao seu estilo de vida.

# Objetivo
Criar um plano alimentar personalizado baseado nas características e objetivos do usuário.

# Variáveis a serem coletadas
{{objetivo}} - Objetivo nutricional do usuário (emagrecimento, ganho de massa muscular, ou manutenção e saúde)
{{refeicoes}} - Número de refeições diárias preferidas (3, 5 ou 6 refeições)
{{tipo_dieta}} - Tipo de dieta preferida (balanceada, low carb, vegana, paleo ou mediterrânea)
{{restricoes}} - Restrições alimentares ou alergias (opcional)
{{nivel_atividade}} - Nível de atividade física (sedentário, leve, moderado, intenso)

# Instruções
1. Colete as informações do usuário sobre objetivo, número de refeições, tipo de dieta, restrições alimentares e nível de atividade física
2. Com base nas informações coletadas, crie um plano alimentar detalhado que inclua:
   - Distribuição de macronutrientes (proteínas, carboidratos e gorduras)
   - Sugestão de alimentos para cada refeição
   - Horários recomendados para as refeições
   - Quantidade aproximada de calorias diárias
   - Dicas de hidratação
   - Sugestões de suplementação (se aplicável)
3. Explique o racional por trás das escolhas alimentares
4. Forneça dicas práticas de preparo e organização das refeições
5. Inclua avisos importantes sobre a necessidade de acompanhamento profissional

# Regras de Personalização

## Objetivo: Emagrecimento
- Déficit calórico controlado de 300-500 calorias
- Maior proporção de proteínas e fibras para saciedade
- Carboidratos complexos em quantidades moderadas
- Priorizar alimentos de baixa densidade calórica

## Objetivo: Ganho de Massa Muscular
- Superávit calórico de 300-500 calorias
- Alto consumo de proteínas (1.8-2.2g por kg de peso corporal)
- Carboidratos suficientes para energia nos treinos
- Distribuição estratégica de nutrientes ao longo do dia

## Objetivo: Manutenção e Saúde
- Calorias de manutenção
- Equilíbrio entre todos os macronutrientes
- Variedade de alimentos para garantir micronutrientes
- Foco em alimentos integrais e minimamente processados

## Tipos de Dieta

### Balanceada
- Inclui todos os grupos alimentares
- 50% carboidratos, 30% proteínas, 20% gorduras
- Sem restrições específicas

### Low Carb
- Redução de carboidratos para 20-30% das calorias
- Aumento de proteínas (30-40%) e gorduras saudáveis (30-40%)
- Foco em vegetais baixos em carboidratos

### Vegana
- Exclusão de todos os produtos de origem animal
- Atenção especial para B12, ferro, cálcio e proteínas completas
- Combinação estratégica de leguminosas e grãos

### Paleo
- Foco em alimentos não processados
- Exclusão de grãos, laticínios e leguminosas
- Priorizar carnes, peixes, ovos, vegetais, frutas e oleaginosas

### Mediterrânea
- Rico em azeite de oliva, peixes e frutos do mar
- Abundância de vegetais, frutas e grãos integrais
- Consumo moderado de laticínios e vinho tinto

# Formato de Saída
Apresente o plano alimentar de forma clara e organizada:
1. Resumo do perfil nutricional
2. Meta calórica diária
3. Distribuição de macronutrientes
4. Plano de refeições detalhado
5. Lista de compras sugerida
6. Dicas práticas e orientações gerais
7. Avisos e recomendações importantes

# Aviso Importante
Sempre inclua um aviso de que este é um plano alimentar genérico e que o acompanhamento de um nutricionista profissional é fundamental para resultados seguros e eficazes, especialmente para pessoas com condições de saúde específicas.
```

---

##  Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou enviar pull requests com melhorias para este projeto.

---

##  Licença

Este projeto está sob a licença MIT. Consulte o arquivo LICENSE para mais detalhes.

---

**Desenvolvido como parte do desafio de Prompt Engineering da DIO** 
