# Simulador de Investimentos em Fundos Imobiliários (Excel)

Ferramenta desenvolvida no Excel para simular o acúmulo de patrimônio e a geração de renda passiva mensal com Fundos de Investimento Imobiliário (FIIs). O projeto aplica conceitos de finanças e análise de dados em uma interface visual limpa, permitindo projeções de longo prazo e divisão automática de aportes por perfil de investidor.

---

## 1. Perguntas de Negócio Respondidas

Na aba principal (**`Simulador`**), o usuário preenche apenas as células editáveis (fundo branco) e obtém imediatamente as respostas para as cinco perguntas de negócio:

1. **Quanto investir por mês?** — Informado no campo de entrada **`aporte`** (painel *Parâmetros da Simulação*), com apoio da sugestão automática de 30% do salário no painel *Configurações*.
2. **Por quantos anos?** — Informado no campo de entrada **`anos`** (painel *Parâmetros da Simulação*).
3. **Qual a taxa de rendimento mensal?** — Informado no campo de entrada **`taxa_mensal`** (painel *Parâmetros da Simulação* / *Configurações*).
4. **Quanto de patrimônio vai acumular?** — Exibido no card principal de **Patrimônio Acumulado** e detalhado na tabela de **Projeção de Cenários (2, 5, 10, 20 e 30 anos)**.
5. **Quanto vai receber de dividendos por mês?** — Exibido no card principal de **Dividendos Mensais Estimados** e na coluna correspondente da tabela de cenários.

---

## 2. Como `VF` e `PROCV` Entram nos Cálculos

* **Função `VF` (Valor Futuro):** Utilizada para calcular o montante acumulado com juros compostos e aportes mensais constantes por meio da fórmula `=VF(taxa_mensal; anos*12; -aporte)`. O prazo em anos é multiplicado por `12` para alinhar a periodicidade mensal da taxa (`taxa_mensal`), e o `-aporte` entra negativo por representar uma saída de caixa mensal do investidor.
* **Função `PROCV` com Chave Composta:** Como cada perfil possui 6 categorias de FIIs, foi criada uma coluna auxiliar de chave única na aba **`Base_Perfis`** concatenando `Perfil` + `Tipo de Fundo` (`=B2&"-"&C2`). Na aba **`Simulador`**, o `PROCV` reconstrói essa chave dinamicamente para buscar o percentual exato sem ambiguidade usando `=PROCV(perfil_escolhido&"-"&B22; Base_Perfis!$A$2:$D$19; 4; FALSO)`.

---

## 3. Intervalos Nomeados Criados

Para tornar as fórmulas legíveis e evitar erros de referência ao arrastar cálculos, foram definidos os seguintes intervalos nomeados:

| Nome do Intervalo | Descrição |
| :--- | :--- |
| `salario` | Salário base fictício utilizado para calcular a meta de aporte de 30%. |
| `aporte` | Valor mensal destinado aos investimentos em FIIs. |
| `anos` | Prazo em anos da simulação principal. |
| `taxa_mensal` | Rentabilidade mensal estimada da carteira de FIIs. |
| `perfil_escolhido` | Célula com validação de dados em lista (`Conservador`, `Moderado`, `Arrojado`). |

---

## 4. Percentuais por Perfil de Investidor

Os percentuais cadastrados na aba **`Base_Perfis`** são **fictícios e exclusivamente didáticos** (não constituem recomendação de investimento). Foram estruturados para refletir diferentes graus de tolerância ao risco, somando **100%** em cada perfil:

| Tipo de Fundo Imobiliário | Conservador | Moderado | Arrojado |
| :--- | :---: | :---: | :---: |
| **Tijolo** | 35% | 30% | 20% |
| **Papel** | 30% | 25% | 20% |
| **Híbrido** | 15% | 15% | 15% |
| **FOF (Fundo de Fundos)** | 10% | 10% | 10% |
| **Fiagro** | 5% | 10% | 15% |
| **Desenvolvimento** | 5% | 10% | 20% |
| **Total** | **100%** | **100%** | **100%** |

---

## 5. Melhorias Implementadas em Relação à Ferramenta do Expert

* **Gráfico dinâmico de alocação:** Inclusão de gráfico de rosca/pizza conectado à tabela de divisão do aporte, atualizando automaticamente as fatias ao trocar o perfil na lista suspensa.
* **Simulação comparativa com meta de 30% do salário:** Bloco adicional que projeta o patrimônio caso o usuário siga a sugestão automática de aporte de 30% do salário base.
* **Padronização visual de aplicativo (UI):** Ocultação das linhas de grade, destaque por cores entre células de entrada (branco) e células calculadas/bloqueadas (cinza claro), além de formatação monetária e percentual padronizada.

---

## 6. Demonstração da Ferramenta

Abaixo está a comparação da mesma simulação aplicada a dois perfis diferentes de investidor:

### Perfil Conservador
![Simulação no Perfil Conservador](prints/simulacao-perfil-conservador.png)

### Perfil Arrojado
![Simulação no Perfil Arrojado](prints/simulacao-perfil-arrojado.png)
