CASO DE USO 4 – Gestão de Clientes

 1. Nome do Caso de Uso
UC04 – Gestão Completa de Clientes, Limite de Crédito e Dependentes
 2. Atores
•	Atendente / Analista Comercial (principal)
•	Sistema ERP / Módulo de Clientes (secundário)
•	Módulo Financeiro (Contas a Receber)
•	Módulo de Vendas
 3. Objetivo
Cadastrar clientes, gerenciar limites de crédito, adicionar dependentes, registrar compras, controlar compras dentro e fora do limite e gerar relatório de contas a receber.
 4. Pré-condições
•	Operador com permissão de cadastro de clientes.
•	Clientes não devem existir previamente (para cadastro).
•	Limites de crédito configuráveis no sistema.
•	Produtos devem estar cadastrados.
•	Caixa aberto para registrar vendas.
5. Pós-condições
•	6 clientes cadastrados (PF e PJ).
•	2 clientes com limite de crédito habilitado.
•	2 clientes com dependentes vinculados.
•	Compras registradas para todos os clientes.
•	Para os clientes com limite:
o	1 compra dentro do limite (aprovada)
o	1 compra acima do limite (bloqueada)
•	Limite de crédito atualizado.
•	Relatório de contas a receber gerado.
----------------------------------------------------------------------------------------

6. Fluxo Principal
Cadastro de Clientes
1.	O atendente acessa o módulo Clientes → Novo Cliente.
2.	Cadastra 6 clientes (PF e PJ).
3.	O sistema valida CPF/CNPJ e salva cada cliente.
Habilitação de Limite de Crédito
4.	O atendente seleciona 2 clientes e habilita limite de crédito.
5.	Informa valor do limite.
6.	O sistema grava o valor e habilita controle de crédito.
Cadastro de Dependentes
7.	O atendente seleciona 2 clientes e adiciona 1 dependente para cada.
8.	O sistema grava o dependente e vincula ao cliente titular.
Registro de Compras
9.	O atendente registra compras para os 6 clientes.
10.	Para os 2 clientes com dependentes:
o	Registra compras em nome do cliente
o	Registra compras em nome do dependente
11.	Para os 2 clientes com limite de crédito:
o	Cliente A → compra dentro do limite (aprovada)
o	Cliente B → compra excede o limite (bloqueada pelo sistema)
Atualização de Limite
12.	O atendente atualiza o limite de crédito dos clientes (ex.: aumento ou redução).
13.	Sistema recalcula saldo devedor + novo limite disponível.
Geração de Relatório
14.	O atendente gera o relatório Contas a Receber.
15.	Sistema lista:
o	compras dos clientes
o	compras dos dependentes
o	saldos
o	bloqueios por limite
o	vencimentos
Fluxo finalizado.
----------------------------------------------------------------------------------------

 7. Fluxos Alternativos
FA01 – CPF/CNPJ inválido
3a. Sistema identifica CPF/CNPJ inválido:
•	Exibe mensagem de erro.
•	Usuário deve corrigir.
FA02 – Limite de crédito abaixo do mínimo
5a. Se limite informado for inferior ao permitido:
•	Sistema bloqueia operação.
FA03 – Dependente maior que limite permitido
7a. Se a política do sistema permitir apenas 1 dependente e usuário tentar cadastrar mais:
•	Sistema exibe: “Número máximo de dependentes excedido.”
FA04 – Compra acima do limite
11b. Sistema identifica estouro do limite:
•	Compra é barrada.
•	Sistema exige aprovação manual do gerente (se existir esse papel).
FA05 – Cliente inativo
9a. Se tentar registrar compra para cliente inativo:
•	Sistema bloqueia.
----------------------------------------------------------------------------------------

 8. Exceções
•	E01 – Falha ao atualizar limite
o	Sistema não salva alterações; deve manter limite anterior.
•	E02 – Erro ao registrar compra por problema financeiro
•	E03 – Conflito de chave no cadastro de cliente (CPF/CNPJ duplicado no BD)
----------------------------------------------------------------------------------------

 9. CRUD Relacionados
•	Create – Cadastrar clientes e dependentes
•	Read – Consultar limites, compras e contas a receber
•	Update – Atualizar limite de crédito
•	Delete – Excluir dependente ou cliente (caso permitido)
----------------------------------------------------------------------------------------

 10. Casos de Teste
Testes Positivos
TP01 – Cadastro de 6 clientes válidos
•	Esperado: todos salvos com CPF/CNPJ válidos.
TP02 – Habilitar limite para 2 clientes
•	Limite salvo e disponível para compras.
TP03 – Cadastro de dependentes
•	Dependente vinculado corretamente ao titular.
TP04 – Compra dentro do limite
•	Resultado: venda aprovada.
TP05 – Compra excedendo limite
•	Resultado: venda bloqueada (como esperado).
TP06 – Atualização de limite de crédito
•	Novo limite registrado e recalculado.
TP07 – Relatório de contas a receber
•	Lista clientes, dependentes, compras, limites e saldos.
----------------------------------------------------------------------------------------

 Testes Negativos
TN01 – CPF/CNPJ inválido
•	Sistema impede cadastro.
TN02 – Cadastro duplicado
•	Inserção bloqueada por duplicidade.
TN03 – Limite de crédito menor que o mínimo
•	Sistema exibe erro e não salva.
TN04 – Dependente com idade inválida
(Se existir regra de idade mínima/máxima)
•	Cadastro rejeitado.
TN05 – Compra acima do limite
•	Sistema impede venda e exibe motivo.
TN06 – Compra em nome de dependente não vinculado
•	Sistema bloqueia operação.
TN07 – Cliente inativo realizando compra
•	Sistema impede operação.
----------------------------------------------------------------------------------------

 11. Validações de Banco de Dados
Cliente
•	Tabela Clientes:
o	6 registros PF/PJ com CPF/CNPJ únicos
Dependentes
•	Tabela Dependentes:
o	2 registros corretamente vinculados
Limite de Crédito
•	Tabela LimiteCredito:
o	2 clientes com limite inicial
o	Limite atualizado em operação posterior
Vendas
•	Tabela Vendas e ItensVenda:
o	Compras normais → registradas
o	Compras de dependentes → vinculadas ao titular pelo ID
o	Compra acima do limite → não deve gerar registro
Financeiro
•	Tabela ContasReceber:
o	Registros criados apenas para compras aprovadas
Relatório
•	Geração correta consultando tabelas de vendas e clientes.
----------------------------------------------------------------------------------------
12. Objetivo Final do Teste
Garantir que o sistema gerencie corretamente clientes, limites de crédito, dependentes e restrições de compra, mantendo integridade financeira e evitando vendas não permitidas.

video: 
https://drive.google.com/drive/folders/1dcSJ8GyUlATsdF6lD_qGRcQNgSKrY2sm?usp=drive_link