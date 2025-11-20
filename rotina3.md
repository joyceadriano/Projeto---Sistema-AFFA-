CASO DE USO 3 – Compra com Fornecedores
 1. Nome do Caso de Uso
UC03 – Gestão de Compra com Fornecedores
 2. Atores
•	Analista de Compras (ator principal)
•	Sistema ERP (secundário)
•	Módulo Financeiro / Contas a Pagar (envolvido)
•	Estoque (envolvido)
 3. Objetivo
Cadastrar fornecedor, gerar pedido de compra com itens, simular pagamento parcelado com pagamento total/parcial e atualizar estoque somente dos itens recebidos.
 4. Pré-condições
•	Usuário deve ter perfil de compras.
•	Fornecedor não deve existir previamente (para cadastro).
•	Itens devem estar cadastrados no sistema.
•	Caixa deve estar aberto para registrar pagamento.
 5. Pós-condições
•	Fornecedor cadastrado.
•	Pedido de compra criado com 10 itens.
•	Contas a pagar parceladas corretamente.
•	Primeira parcela paga totalmente e segunda parcialmente.
•	Estoque atualizado somente para itens recebidos.
•	Caixa atualizado com pagamento realizado.
-----------------------------------------------------------------------
 6. Fluxo Principal
Cadastro do Fornecedor
1.	O analista acessa o módulo Fornecedores.
2.	Seleciona Cadastrar Novo Fornecedor.
3.	Preenche os dados (nome, CNPJ, endereço etc.).
4.	O sistema valida os dados e salva o fornecedor.
Pedido de Compra
5.	O analista acessa Compras → Novo Pedido.
6.	Seleciona o fornecedor recém-cadastrado.
7.	Adiciona 10 itens ao pedido com quantidades e valores.
8.	O sistema calcula o valor total do pedido.
9.	O analista confirma o pedido.
10.	O sistema gera o número do pedido.
Parcelamento e Pagamento
11.	O analista define parcelamento em 5 vezes.
12.	O sistema cria automaticamente as 5 parcelas no Contas a Pagar.
13.	O analista paga a 1ª parcela integralmente.
14.	O analista paga a 2ª parcela parcialmente.
15.	O sistema registra os pagamentos no módulo financeiro.
Atualização de Estoque
16.	O analista informa quais itens foram recebidos.
17.	O sistema atualiza o estoque somente dos itens recebidos.
Fechamento
18.	O sistema registra as movimentações no caixa.
19.	Fluxo finalizado.
------------------------------------------------------------------------
 7. Fluxos Alternativos
FA01 – Fornecedor já existente
3a. O sistema identifica CNPJ duplicado.
•	Exibe: “Fornecedor já cadastrado.”
•	Usuário deve selecionar o existente.
FA02 – Item inválido no pedido
7a. Item sem preço ou cadastro incompleto:
•	Sistema bloqueia e exibe erro.
•	Retorna ao passo 7.
FA03 – Pagamento parcial maior que o permitido
14a. Se o valor parcial ultrapassar a parcela:
•	Sistema impede e exibe “Valor superior ao permitido.”
FA04 – Recebimento sem pedido
16a. Se tentar confirmar recebimento sem pedido aprovado:
•	Sistema bloqueia a operação.
----------------------------------------------------------------------------------
 8. Exceções
•	E01 – Falha ao gerar parcelas no financeiro
•	E02 – Queda de conexão no pagamento
•	E03 – Erro ao atualizar estoque (tabela bloqueada)
----------------------------------------------------------------------------------
 9. CRUD Relacionados
•	Create – Cadastro de fornecedor / criação de pedido / criação de parcelas
•	Read – Consulta de fornecedores e pedidos
•	Update – Pagamento das parcelas / atualização de estoque
•	Delete – Cancelamento da compra (se permitido pela empresa)
----------------------------------------------------------------------------------
 10. Casos de Teste
 Testes Positivos
TP01 – Cadastro de fornecedor válido
•	Dados completos e CNPJ válido → fornecedor criado.
TP02 – Pedido com 10 itens
•	Todos os itens adicionados corretamente; total calculado.
TP03 – Parcelamento em 5 vezes
•	Sistema cria as 5 parcelas no contas a pagar.
TP04 – Pagamento total da 1ª parcela
•	Parcela deve mudar status para PAGO.
TP05 – Pagamento parcial da 2ª parcela
•	Status → PAGO PARCIAL com valor pendente correto.
TP06 – Atualização de estoque apenas dos itens recebidos
•	Itens recebidos → adicionados ao estoque
•	Itens não recebidos → estoque permanece igual
---------------------------------------------------------------------------
 Testes Negativos
TN01 – Cadastrar fornecedor com CNPJ inválido
•	Erro: “CNPJ inválido.”
TN02 – Repetição de fornecedor
•	Sistema não permite duplicidade.
TN03 – Item sem preço no pedido
•	Pedido não pode ser confirmado.
TN04 – Pagamento parcial acima do valor real
•	Sistema bloqueia transação.
TN05 – Atualizar estoque sem itens recebidos
•	Não deve alterar estoque.
TN06 – Pagamento com caixa fechado
•	Sistema deve impedir operação.
---------------------------------------------------------------
 11. Validações de Banco de Dados
Após o fluxo completo:
Fornecedor
•	Tabela Fornecedores:
o	Registro criado com CNPJ único.
Pedido de Compra
•	Tabela PedidosCompra:
o	número do pedido, fornecedor e total gravados.
Itens do Pedido
•	Tabela ItensPedido:
o	10 itens registrados corretamente.
Parcelas
•	Tabela ContasPagar:
o	5 parcelas criadas com status e valores corretos.
o	Parcela 1 = pago total.
o	Parcela 2 = pago parcial.
Pagamentos
•	Tabela MovimentosFinanceiros:
o	Registros dos pagamentos realizados.
Estoque
•	Tabela Estoque:
o	Somente itens recebidos têm incremento.
-----------------------------------------------------------------------------------------
 12. Objetivo Final do Teste
Validar todo o fluxo da cadeia de suprimentos: cadastro de fornecedor, compra, pagamento parcelado, atualização de estoque e conciliação financeira.

<!-- video -->
https://drive.google.com/drive/folders/1v7vhDs2-iJxVW3AAMvSO9x-73TToA4hx?usp=drive_link