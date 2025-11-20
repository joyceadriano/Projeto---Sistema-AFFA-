1. Nome do Caso de Uso
UC01 – Inventário de Estoque
2. Atores
•	Operador de Estoque (principal)
•	Sistema ERP (secundário)
3. Objetivo
Realizar inventário físico, importar produtos via XML, ajustar os saldos e gerar relatórios de reconciliação entre estoque físico e o sistema.
4. Pré-condições
•	Sistema deve estar funcionando normalmente.
•	Usuário deve estar logado com permissão de estoque.
•	Arquivo XML de produtos deve estar disponível.
 5. Pós-condições
•	Estoque atualizado com diferenças ajustadas.
•	Registro de inventário salvo.
•	Relatório de ajustes gerado.

 video: https://drive.google.com/file/d/1DBmnY6-ifev92RVGhkp4zR0H9J20lGG6/view?usp=drive_link


6. Fluxo Principal
1.	O operador acessa o módulo Inventário de Estoque.
2.	O operador seleciona a opção Importar Produtos (XML).
3.	O sistema valida o XML e cadastra os produtos fictícios automaticamente.
4.	O operador inicia a Contagem Física Simulada.
5.	O operador registra a quantidade encontrada de cada item.
6.	O sistema compara o saldo encontrado com o saldo do sistema.
7.	O operador confirma os ajustes.
8.	O sistema grava o Inventário.
9.	O sistema gera o Relatório de Ajustes com divergências.
10.	O sistema atualiza o estoque para os valores ajustados.

  Fluxos Alternativos
FA01 – XML inválido
3a. Se o XML estiver corrompido ou com tags inválidas:
•	O sistema exibe mensagem: “Arquivo XML inválido. Verifique o arquivo e tente novamente.”
•	O fluxo retorna ao passo 2.
FA02 – Diferença muito alta
6a. Se houver divergências superiores ao limite permitido pela política da empresa:
•	O sistema solicita justificativa obrigatória.
•	O operador informa a justificativa.
•	O fluxo retorna ao passo 7.

video:https://drive.google.com/file/d/1DBmnY6-ifev92RVGhkp4zR0H9J20lGG6/view?usp=drive_link
-----------------------------------------------------------
 8. Exceções
•	E01 – Falha ao gravar inventário no banco
o	O sistema exibe mensagem de erro e não finaliza o processo.
•	E02 – Produto inexistente no XML
o	Sistema ignora e registra no log.
-----------------------------------------------------------
 9. CRUD Relacionados
•	Create – Importar produtos via XML
•	Read – Consultar produtos para contagem
•	Update – Ajustar saldo de estoque
•	Delete – Excluir inventário gerado incorretamente (se o sistema permitir)
--------------------------------------------------------------------------------
 10. Casos de Teste
 Testes Positivos
TP01 – Importação de XML válida
•	Entrada: arquivo XML válido com produtos.
•	Resultado esperado: produtos criados com sucesso.
TP02 – Contagem física com divergências pequenas
•	Entrada: contagem diferente em até 5%.
•	Resultado esperado: ajuste aplicado sem justificativa.
TP03 – Geração correta do relatório
•	Resultado esperado: relatório lista somente produtos divergentes.
TP04 – Atualização correta do saldo
•	Sistema atualiza o estoque com o saldo físico.
--------------------------------------------------------------------------------
 Testes Negativos
TN01 – XML inválido
•	Entrada: XML sem tags obrigatórias.
•	Resultado: erro impedindo importação.
TN02 – Falha no banco ao salvar inventário
•	Simular queda de conexão.
•	Resultado: inventário não gravado + log de falha.
TN03 – Contagem negativa
•	Entrada: −5 unidades.
•	Resultado: sistema não permite registrar.
TN04 – Quantidade muito acima do esperado
•	Entrada: quantidade 10x maior que o saldo do BD.
•	Resultado: sistema exige justificativa.
--------------------------------------------------------------------------------
11. Validações de Banco de Dados
Após salvar o inventário:
•	Verificar tabela Estoque:
o	saldo_atual == saldo_fisico_ajustado
•	Verificar tabela Inventario:
o	Registro criado com data/hora e usuário
•	Verificar tabela AjustesInventario:
o	Cada produto com divergência armazenado corretamente
•	Validar que não existam discrepâncias entre saldo contábil e saldo ajustado.
---------------------------------------------------------------------------------------
12. Objetivo Final do Teste
Garantir que o sistema reconcilia corretamente o estoque físico com o estoque lógico, atualizando todos os registros e mantendo integridade no banco.

video: https://drive.google.com/drive/folders/1kTatOCk2LN5PBSsiFbulbzmQTkM2-1bi?usp=drive_link