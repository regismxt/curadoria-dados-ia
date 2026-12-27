# Guia de anotação de mensagens de atendimento

**Versão 1.1**  
**Objetivo** — Direcionar uma mensagem para a fila que resolve a solicitação atual.  
**Unidade** — Uma mensagem por registro. Atribua um único rótulo por ID.

## Categorias

| Rótulo | Quando usar | Exemplo |
|---|---|---|
| Entrega | Rastreamento, expedição, endereço, prazo ou tentativa de entrega. | “A previsão era ontem. Quando o pacote chega?” |
| Pagamento | Cobrança, Pix, boleto, parcelamento ou reembolso pendente após cancelamento ou devolução já concluídos. | “Cancelei ontem e já confirmaram. Quando aparece o crédito?” |
| Cancelamento | Pedido explícito de encerrar uma compra ainda não recebida ou consultar um cancelamento em andamento. | “Ainda está em separação. Quero cancelar.” |
| Troca/devolução | Trocar ou devolver item já recebido, obter código de postagem ou consultar uma devolução em andamento. | “O produto chegou quebrado. Quero devolver.” |
| Informações sobre produto | Características, compatibilidade, estoque, acessórios ou garantia antes da compra. | “Esse modelo cabe numa mochila de 15 litros?” |
| Encaminhar para revisão | Falta contexto ou existem dois pedidos independentes e o cliente não define prioridade. É um encaminhamento operacional. | “Podem resolver aquele problema que falei ontem?” |

## Regras para decidir

1. **Identifique a ação atual.** Separe o que a pessoa pede do motivo que trouxe na mensagem. “Atrasou e quero cancelar” segue para **Cancelamento**. “Se atrasar, talvez eu cancele. Qual é o prazo?” segue para **Entrega**.
2. **Confirme o estágio do pedido.** Se a mercadoria já chegou e o cliente quer enviá-la de volta, use **Troca/devolução**, mesmo que ele escreva “cancelar”. Se a troca ou devolução ainda está em andamento, use a mesma categoria para dúvidas sobre postagem.
3. **Confira se a etapa anterior terminou.** Quando cancelamento ou devolução já foi concluído e a única pendência é o crédito, use **Pagamento**. Use **Pagamento** também para estornar somente uma cobrança duplicada quando a compra continua.
4. **Use a prioridade explícita.** Se há duas solicitações independentes, siga a que a pessoa declara prioritária. Sem prioridade, encaminhe para revisão e descreva as duas ações.
5. **Registre incertezas de forma objetiva.** Informe a frase decisiva, a regra aplicada ou a informação ausente. Preserve o rótulo inicial. Se a decisão mudar, registre o novo rótulo e a versão do guia.

## Revisão

Sorteie 20 IDs, sem reposição, dos 80 registros. Reclassifique a amostra sem consultar a anotação original. Só depois compare as duas passagens. Registre a quantidade de pares comparáveis, concordâncias e divergências. A concordância é a quantidade de classificações iguais dividida pelos pares comparáveis. Ela descreve a consistência entre passagens ou pessoas, conforme o procedimento usado.

Confira também todos os casos sinalizados como ambíguos. Use IDs para evitar dupla contagem quando um caso cair na amostra e na revisão dirigida. Se mudar uma regra, procure todos os registros afetados, inclusive fora da amostra, e registre a correção.

## Dados e privacidade

As mensagens são inteiramente fictícias e foram criadas para a simulação. O exercício usa texto sem nomes, identificadores de clientes ou dados bancários. Num fluxo real, ao encontrar dados pessoais inesperados, registre a exceção pelo canal autorizado e evite copiar o conteúdo para a planilha de revisão ou para ferramentas externas.
