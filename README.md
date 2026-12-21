# Dio_Desafios

# Simulador de Investimentos em FIIs (Excel)

Repositório do desafio de projeto da DIO com a planilha **`Projeto Simulador - Ricardo Araujo.xlsx`**.

## Perguntas que a ferramenta responde e onde aparece cada resposta
- **Sugestão de investimento mensal com base no salário (30%):** `Simulador!D10`
- **Património acumulado e dividendos mensais do plano actual:** `Simulador!D16` e `Simulador!D17`
- **Projeções de património e dividendos em 2, 5, 10, 20 e 30 anos:** `Simulador!A20:D24`
- **Divisão do aporte mensal por tipo de FII conforme o perfil:** `Simulador!C30:D36` (com total conferido em `C36` e `D36`)

## Como `VF` (`FV`) e `PROCV` (`VLOOKUP`) entram nos cálculos
- **Património (`FV`):** calcula o valor futuro dos aportes mensais (`=FV(Taxa_mensal,Qtd_Ano*12,-Aporte)` em `D16` e `=FV($D$15,$A20*12,-$D$13)` nos cenários).
- **Dividendos:** multiplica o património estimado pelo rendimento da carteira (`Patrimonio*Rendimento_Carteira` em `D17` e `C20*Rendimento_Carteira` nos cenários).
- **Alocação por perfil (`VLOOKUP`):** combina perfil e segmento (`$C$26&"-"&$B30`) para buscar o percentual em `Suporte!A:D` e multiplica pelo valor mensal em `C27`.

## Intervalos nomeados criados
- `Salario` (`Simulador!$D$8`)
- `Rendimento_Carteira` (`Simulador!$D$9`)
- `Sugestao_investimento` (`Simulador!$D$10`)
- `Aporte` (`Simulador!$D$13`)
- `Qtd_Ano` (`Simulador!$D$14`)
- `Taxa_mensal` (`Simulador!$D$15`)
- `Patrimonio` (`Simulador!$D$16`)

## Percentuais de cada perfil e origem
Tabela de apoio na aba `Suporte` com os perfis **Conservador**, **Moderado** e **Agressivo** distribuídos entre **PAPEL**, **TIJOLO**, **HÍBRIDOS**, **FOFs**, **DESENVOLVIMENTO** e **HOTELARIA** (por exemplo, no **Moderado**: 32% Papel, 35% Tijolo, 8% Híbridos, 5% FOFs, 10% Desenvolvimento e 10% Hotelaria).
- *Origem:* *(indica aqui se foi premissa do gabarito/curso ou adaptação tua).*

## O que mudei em relação à ferramenta do Expert
- *(Descreve aqui as tuas alterações: estrutura das abas, nomes dos intervalos, segmentos adicionados ou ajustes visuais/de premissas.)*
