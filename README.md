# Câncer de ovário nos Registros Hospitalares de Câncer (2008–2022)

Painel interativo com o perfil, o estadiamento, o tempo até o tratamento, o tratamento inicial, o deslocamento e o desfecho de mulheres com câncer de ovário atendidas nos hospitais que integram os Registros Hospitalares de Câncer (RHC) do Instituto Nacional de Câncer (INCA).

**Acesse o painel:** https://dnksaraiva.github.io/painel-cancer-ovario/

O painel é o produto do Trabalho de Conclusão de Curso *Análise descritiva do câncer de ovário nos Registros Hospitalares de Câncer do Brasil: um recorte de 2008 a 2022*, de Danikelle Saraiva da Silva, no curso de graduação em Estatística da Universidade Federal do Ceará (UFC), sob orientação de Rafael Braz Azevedo Farias (2026). Todos os números do painel são os mesmos do trabalho escrito.

## O que o painel responde

| Seção | Pergunta | O que mostra |
|---|---|---|
| Perfil | Quem são as pacientes? | Idade na primeira consulta e tipo histológico |
| Estádio | Em que estádio o câncer é descoberto? | Distribuição por estádio e proporção de estádio III–IV por ano |
| Tempo | Quanto tempo leva até começar o tratamento? | Mediana de dias e proporção acima de 60 dias, por ano, região, caminho da paciente e período |
| Tratamento | Qual é o primeiro tratamento? | Primeiro tratamento por estádio e uso de quimioterapia neoadjuvante |
| Onde se tratam | Onde as pacientes se tratam? | Tratamento fora do estado de residência e comparação entre as UFs |
| Desfecho | Como estão ao fim do primeiro tratamento? Quantas estão vivas após o diagnóstico? | Estado ao fim do primeiro tratamento por estádio e sobrevida aparente (Kaplan-Meier) |

## Dados

- **Fonte:** Registros Hospitalares de Câncer (RHC/INCA), dados públicos.
- **População:** casos analíticos de neoplasia maligna de ovário e anexos (CID-O C56–C57), diagnosticados de 2008 a 2022, em 343 hospitais.
- **Seleção:** dos 58.344 registros extraídos, foram analisados 38.467 casos, após manter apenas os casos analíticos, o período de 2008 a 2022, o comportamento maligno e a idade válida.

O painel mostra apenas números agregados. Nenhum dado individual de paciente é publicado.

## Definições

- **Caso analítico:** caso em que o planejamento do tratamento é feito pelo próprio hospital que registra a paciente, ainda que alguma etapa seja realizada em outro serviço (INCA, 2010). Os casos não analíticos ficam de fora para que a mesma paciente não seja contada mais de uma vez.
- **Estádio:** estádio clínico ao diagnóstico. As proporções por estádio são calculadas entre os casos com estádio informado.
- **Tempo até o tratamento:** dias entre o diagnóstico e o início do primeiro tratamento, considerando intervalos de 0 a 240 dias (o limite de oito meses do manual do RHC). Ficam de fora as pacientes que chegaram ao hospital com o tratamento já iniciado em outro serviço. Intervalos negativos de até 60 dias, quase sempre cirurgias com laudo posterior, foram recodificados para zero. O prazo de 60 dias segue a Lei nº 12.732/2012.
- **Tratadas fora da UF:** pacientes tratadas em hospital de unidade da federação diferente da de residência.
- **Sobrevida aparente:** estimativa de Kaplan-Meier com os óbitos registrados no RHC e seguimento até 31/12/2022.

## Limitações

- O RHC reúne os hospitais que enviam dados ao INCA. As contagens refletem a cobertura do registro e não devem ser lidas como incidência.
- O estádio não foi informado em 37,6% dos casos, e outras variáveis, como raça/cor e escolaridade, também têm completude baixa.
- A sobrevida aparente superestima a sobrevida real, porque o RHC não capta todos os óbitos. Ela deve ser lida como diferença entre estádios, e não como sobrevida da população.
- Em UFs com cobertura parcial do RHC, a proporção de pacientes tratadas fora do estado pode aparecer inflada.

## Como usar

- Os cartões do topo levam à seção correspondente.
- Passe o mouse (ou toque) nos gráficos para ver os valores.
- Cada gráfico tem a opção **Ver dados em tabela**, com os números exatos.
- Na seção "Onde as pacientes se tratam?", filtre por região e escolha o indicador.

## Arquivos

- `index.html`: o painel completo em um único arquivo, com os dados e a fonte embutidos. Funciona também sem internet, abrindo o arquivo direto no navegador.

## Como citar

SILVA, Danikelle Saraiva da. **Análise descritiva do câncer de ovário nos Registros Hospitalares de Câncer do Brasil**: um recorte de 2008 a 2022. 2026. Trabalho de Conclusão de Curso (Graduação em Estatística) – Universidade Federal do Ceará, Fortaleza, 2026.
