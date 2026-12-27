# Curadoria e anotação de dados para IA

Estudo de caso de triagem de atendimento com 80 mensagens fictícias. O objetivo é aplicar um rótulo por mensagem, documentar dúvidas e verificar a consistência das decisões em uma segunda passagem.

## Método

1. Classifiquei as 80 mensagens conforme o guia de anotação, versão 1.1.
2. Reclassifiquei uma amostra de 20 mensagens selecionadas sem reposição.
3. Comparei o rótulo inicial com o da segunda passagem pelo ID da mensagem e documentei a decisão no caso divergente.

## Resultados

| Indicador | Resultado |
| --- | ---: |
| Mensagens classificadas | 80 |
| Mensagens comparadas na amostra | 20 |
| Rótulos iguais | 19 |
| Divergências | 1 |
| Concordância entre as duas passagens na amostra | 95% (19/20) |

A concordância mede a consistência entre as duas passagens da mesma pessoa na amostra de 20 mensagens.

## Caso AT-072

> O pedido ainda está em trânsito. Quero parar a compra agora.

| Rótulo inicial | Segunda passagem | Decisão final |
| --- | --- | --- |
| Encaminhar para revisão | Cancelamento | Cancelamento |

A frase “quero parar a compra agora” indica a ação solicitada. A informação de que o pedido está em trânsito descreve a situação do pedido e pode influenciar o procedimento de atendimento.

## Como acompanhar a análise

Abra a [planilha preenchida](Curadoria_Dados_IA.xlsm) na aba **Resumo** para ver os indicadores. A primeira passagem está na aba **Anotação**, e a comparação por ID está na aba **Revisão**. O [guia 1.1](GUIA_DE_ANOTACAO.md) descreve os critérios usados para classificar as mensagens.
