CASO DE USO 6— FECHAMENTO DE CAIXA
1. Identificação
Nome: UC006 – Fechamento de Caixa
Ator Principal: Operador de Caixa / Gerente
Atores Secundários: Sistema de Loja (ERP), Banco de Dados
Objetivo: Garantir o fechamento financeiro diário com integridade dos valores e documentos.
------------------------------------------------------------------------------------------

2. Descrição
O caso de uso permite simular operações financeiras em 3 caixas simultâneos, gerar vendas com diferentes tipos de documentos, realizar retiradas, fechar o caixa, conferir valores, validar totais com o relatório de vendas e verificar o equilíbrio financeiro no banco de dados.
------------------------------------------------------------------------------------------

3. Pré-Condições
•	Os caixas devem estar abertos.
•	O operador deve estar logado no sistema.
•	Existe configuração de meios de pagamento e documentos fiscais.
•	Há conexão ativa com o banco.
------------------------------------------------------------------------------------------

4. Pós-Condições
•	O caixa deve estar fechado, com status “Encerrado”.
•	Totais financeiros devem estar gravados e consolidados no BD.
•	Relatório final disponível para auditoria.
------------------------------------------------------------------------------------------

5. Fluxo Principal (Happy Path)
5.1 Simulação de 3 caixas
1.	O operador abre o sistema e acessa o módulo “Caixa”.
2.	O sistema exibe os 3 caixas disponíveis.
3.	O operador inicia a simulação ativando cada caixa (1, 2 e 3).
4.	O sistema inicializa os totais de cada caixa com valor inicial zero.
5.2 Geração de vendas
5.	Em cada caixa, o operador registra vendas.
6.	O sistema exibe opções de tipos de documentos (Cupom Fiscal, Nota, NFC-e).
7.	O operador confirma o tipo de documento para cada venda.
8.	O sistema registra a venda, atualiza o total do caixa e grava no BD.
5.3 Realização de retiradas
9.	O operador acessa a função “Retirada de Valores”.
10.	Informa o valor e motivo.
11.	O sistema registra a retirada, reduz o saldo do caixa e grava no BD.
5.4 Fechamento do caixa
12.	O operador acessa a função Fechar Caixa.
13.	O sistema exibe:
•	Total em dinheiro
•	Total em cartão
•	Total por tipo de documento
•	Total retirado
14.	O operador confirma o fechamento.
15.	O sistema bloqueia o caixa, grava o fechamento no BD e gera o resumo.
5.5 Conciliação com relatório de vendas
16.	O sistema gera automaticamente o Relatório de Vendas do Dia.
17.	O operador confronta os totais do relatório com os totais do fechamento.
18.	Se tudo estiver igual, o sistema finaliza com status Fechado com sucesso.
------------------------------------------------------------------------------------------
 6. Fluxos Alternativos
A1 – Diferença encontrada no fechamento
•	No passo 17, se houver divergência:
1.	O sistema exibe mensagem:
“Diferença encontrada entre caixa e relatório. Deseja revisar?”
2.	Operador revisa vendas, pagamentos e retiradas.
3.	Retorna ao passo 14 para refazer o fechamento.
------------------------------------------------------------------------------------------
 7. Exceções
E1 – Caixa não aberto
•	Ao tentar iniciar a rotina, o sistema exibe:
“Caixa não está aberto. Abra o caixa para continuar.”
•	Fluxo retorna ao início.
E2 – Falha ao gravar no banco
•	Durante qualquer operação o BD não responde.
•	O sistema exibe:
“Erro ao gravar operação. Verifique conexão.”
•	Operação é cancelada.
E3 – Tipo de documento inválido
•	No passo 6, se o documento não estiver configurado:
o	Sistema exibe: “Documento não disponível para esse caixa.”
--------------------------------------------------------------------------------------
 8. Validação de Banco de Dados
Após o fechamento, validar:
1.	Total de vendas = Soma de todos os pagamentos + saldo inicial – retiradas
2.	Cada tipo de documento deve ter:
o	Quantidade correta
o	Valor total igual ao registrado no módulo fiscal
3.	O saldo do caixa deve bater com:
o	movimentos_financeiros
o	saldo_contábil
4.	Todos os registros devem estar com status:
o	Venda → “Finalizada”
o	Caixa → “Fechado”
-----------------------------------------------------------------------------------------
 9. Objetivo Final
Garantir a integridade financeira diária, evitando divergências entre vendas, documentos fiscais e valores físicos.


<!-- video -->
https://drive.google.com/drive/folders/1h8yAvSiIAWZtDTJwqhUdgDnMHxzGK6_Y?usp=drive_link