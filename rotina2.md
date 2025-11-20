CASO DE USO 2 – Processamento de Venda (PDV)

 1. Nome do Caso de Uso
UC02 – Processamento Completo de Venda no PDV
 2. Atores
•	Caixa/Operador de PDV (principal)
•	Sistema PDV (secundário)
•	Módulo Financeiro / Caixa (envolvido)
 3. Objetivo
Registrar uma venda contendo múltiplos itens, aplicar desconto promocional, finalizar com pagamento misto e validar o fechamento do caixa.
 4. Pré-condições
•	Operador deve estar logado no PDV.
•	Caixa deve estar aberto.
•	Produtos devem existir no cadastro.
•	Descontos promocionais devem estar configurados.
 5. Pós-condições
•	Venda registrada com itens e descontos corretos.
•	Pagamento gravado (cartão + dinheiro).
•	Caixa atualizado.
•	Documento fiscal emitido (se aplicável).
•	Registros financeiros corretos no BD.
---------------------------------------------------------------------------------------------
6. Fluxo Principal
1.	O operador acessa o PDV e inicia uma Nova Venda.
2.	O operador adiciona 5 itens ao carrinho.
3.	O operador seleciona um item e aplica desconto promocional.
4.	O sistema recalcula automaticamente o valor total.
5.	O operador escolhe Pagamento Misto.
6.	O operador informa 70% em cartão.
7.	O operador informa 30% em dinheiro.
8.	O sistema valida se o total do pagamento fecha o valor da venda.
9.	O operador confirma o pagamento.
10.	O sistema registra a venda.
11.	O sistema atualiza estoque e movimentações financeiras.
12.	O operador aciona a função Fechar Caixa.
13.	O sistema exibe os totais por tipo de documento (dinheiro, cartão, pix etc.).
14.	O sistema valida que os totais do caixa batem com as vendas registradas.
15.	O caixa é fechado com sucesso.
------------------------------------------------------------------------------------
 7. Fluxos Alternativos
FA01 – Item com preço inválido
2a. Se algum item tiver preço zerado ou negativo:
•	Sistema alerta: “Preço do item inválido.”
•	Operador deve corrigir antes de continuar.
FA02 – Desconto não permitido
3a. Se o desconto promocional não estiver ativo:
•	Sistema exibe mensagem: “Desconto não autorizado.”
•	Fluxo retorna para passo 3.
FA03 – Pagamento misto insuficiente
8a. Se o somatório do cartão + dinheiro for menor que o total:
•	Sistema bloqueia e exibe: “Valor insuficiente para pagamento.”
•	Operador deve ajustar.
FA04 – Diferente na conferência de caixa
14a. Se houver diferença entre o total de vendas e o total do caixa:
•	Sistema alerta: “Divergência encontrada no fechamento.”
•	Requer justificativa do operador.
----------------------------------------------------------------------------------------
 8. Exceções
•	E01 – Falha ao processar pagamento do cartão
o	Venda não finaliza; gera log de erro.
•	E02 – Queda de conexão durante fechamento de caixa
o	Caixa permanece aberto; requer reabertura do PDV.
-----------------------------------------------------------------------------------------
 9. CRUD Relacionados
•	Create – Criação da venda e dos pagamentos
•	Read – Consulta de itens e promoções
•	Update – Ajuste de estoque e totais do caixa
•	Delete – Cancelamento da venda (se permitido)
-------------------------------------------------------------------------------
 10. Casos de Teste
✔ Testes Positivos
TP01 – Venda com 5 itens
•	Esperado: todos os itens somados corretamente.
TP02 – Aplicação de desconto promocional
•	Esperado: sistema recalcula o total corretamente.
TP03 – Pagamento misto válido
•	Entrada: 70% cartão + 30% dinheiro.
•	Esperado: venda confirmada.
TP04 – Fechamento de caixa bem-sucedido
•	Esperado: totais por tipo de pagamento iguais aos registros da venda.
--------------------------------------------------------------------------------
 Testes Negativos
TN01 – Preço de item inválido
•	Resultado esperado: operação bloqueada.
TN02 – Desconto maior que o permitido
•	Resultado esperado: mensagem de erro.
TN03 – Pagamento misto insuficiente
•	Resultado esperado: sistema impede finalizar.
TN04 – Diferença no fechamento de caixa
•	Cenário: operador digita valor de conferência divergente.
•	Resultado: sistema exige justificativa.
------------------------------------------------------------------------------------
 11. Validações de Banco de Dados
Após registrar a venda:
•	Tabela Vendas
o	Registro criado com data/hora, total bruto, total líquido, descontos.
•	Tabela ItensVenda
o	5 itens gravados com quantidade, preço, desconto.
•	Tabela Estoque
o	Quantidades baixadas corretamente.
•	Tabela PagamentosVenda
o	Dois registros:
	tipo = cartão, valor = 70%
	tipo = dinheiro, valor = 30%
Após fechamento:
•	Tabela CaixaMovimentos
o	Entradas por tipo de documento devem somar exatamente o total das vendas.
---------------------------------------------------------------------------------------------
12. Objetivo Final do Teste
Garantir que o fluxo completo de venda, pagamento misto, atualização de estoque e fechamento de caixa seja realizado sem falhas, mantendo integridade financeira e fiscal.

video:

https://drive.google.com/drive/folders/14xFYUMFwL6Qfge1wKiSmTBphBOlZgVl2?usp=drive_link