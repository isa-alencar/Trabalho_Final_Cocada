# Iluminação de Boyd usando mínimos quadrados e mínimos quadrados regularizados
Implementação do problema de luminosidade do livro Applied Linear Algebra do Boyd na página 234, cujo objetivo é encontrar potências de lâmpadas para que a iluminação de uma área se aproxime de um padrão desejado, usando **mínimos quadrados**. 

## O problema
Com `n` lâmpadas iluminando `m` regiões, o vetor de iluminação é linear nas potências: `l = A p`, em que `Aᵢⱼ = 1/dᵢⱼ²` (lei do inverso do quadrado, com `d` a distância 3D da região `i` à lâmpada `j`). Buscamos `p` tal que `A p ≈ l_des`.

## Parte 1: problema original do livro

- Área de 25 × 25 m (625 regiões de 1 m²) e 10 lâmpadas, com alvo uniforme `l_des = 1`.
- Solução por mínimos quadrados: `p = A \ l_des`.
- Resultado: RMS de 0,24 com `p = 1` e de 0,14 com `p̂`, como no livro.

## Parte 2: versão natalina
Uma árvore de 177 cm de altura e 220 cm de diâmetro, no centro de um cômodo de 16 m² (400 × 400 cm), com 14 lâmpadas pisca-pisca dispostas numa **espiral cônica** em volta dela (desenhada no GeoGebra).

### Dificuldades e soluções

| Problema | Causa | Solução |
|---|---|---|
| Potências muito altas | A sem normalização | `A ← A / mean(A·1)` |
| Potências enormes, com sinais trocados | Lâmpadas altas e próximas geram colunas quase iguais em A (mal-condicionamento) | **Mínimos quadrados regularizados** |
| Alvo uniforme incompatível com a geometria | Lâmpadas em anel em volta do tronco | Alvo em forma de **aura gaussiana** |

### Método

- Aura desejada: `l_des(ρ) = exp(−ρ² / 2σ²)`, com `ρ` a distância horizontal ao tronco e `σ = 120 cm`, normalizada para média 1.
- Mínimos quadrados regularizados: minimiza `‖Ap − l_des‖² + λ‖p‖²`, com `λ = 0,03`.
- Em Julia: `p = [A; √λ·I] \ [l_des; 0]`, equivalente a `(AᵀA + λI) p = Aᵀ l_des`.
- Erro medido de forma relativa: `‖Ap − l_des‖ / ‖l_des‖`.

### Resultados (grade 8×8, regiões de 50 cm)

| Configuração | Faixa das potências | Erro relativo | Potências negativas |
|---|---|---|---|
| Sem regularização (λ = 0) | −12 a +16 | ~6% | 3 |
| **Com regularização (λ = 0,03)** | **0,19 a 1,95** | **~5,7%** | **0** |

A regularização elimina as potências negativas e absurdas, com um pequeno custo em erro.

## Estrutura do código

- `calcula_d`: distâncias 3D entre cada região e cada lâmpada.
- `calcula_A`: matriz de iluminação, já normalizada.
- `cria_heatmap`: heatmap da iluminação com as posições das lâmpadas.

## Como rodar

A versão do jupyter notebook deste repositório é o **rascunho** do trabalho, como um diário para meu desenvolvimento. Para encontrar o trabalho pronto a ser apresentado, acesse https://colab.research.google.com/drive/1iT2RD-ugahqyYL70wtSjoP3-r9b71d-2?usp=sharing com seu email **@ic.ufrj**.
