Ambiente: Navegador Chrome
Data do teste: 11/03/2026

# Relatório de Bugs

## Bug 1 – Sistema permite cadastro de curso com campos vazios

**Severidade:** Alta

**Descrição:**  
O sistema permite cadastrar um curso mesmo quando todos os campos do formulário estão em branco.

**Passos para reproduzir:**

1. Acessar a página "Cadastrar Curso"
2. Deixar todos os campos vazios
3. Clicar em "Cadastrar Curso"

**Resultado atual:**  
O sistema permite o cadastro do curso mesmo sem preenchimento dos campos.

**Resultado esperado:**  
O sistema deveria impedir o cadastro e apresentar mensagens de validação informando que os campos são obrigatórios.

**Evidência:**  
Print disponível na pasta de evidências.

***

## Bug 2 – Sistema aceita data final anterior à data inicial

**Severidade:** Alta

**Descrição:**  
O sistema permite cadastrar um curso com data de término anterior à data de início.

**Passos para reproduzir:**

1. Acessar "Cadastrar Curso"
2. Preencher os campos
3. Inserir data de início: 2025
4. Inserir data de fim: 2024
5. Clicar em cadastrar

**Resultado atual:**  
O sistema aceita o cadastro normalmente.

**Resultado esperado:**  
O sistema deveria validar as datas e impedir cadastro quando a data final for menor que a inicial.

***

## Bug 3 – Campo número de vagas aceita valores negativos

**Severidade:** Média

**Descrição:**  
O campo número de vagas permite inserir valores negativos.

**Passos para reproduzir:**

1. Acessar página de cadastro
2. Inserir -20 no campo número de vagas
3. Clicar em cadastrar

**Resultado atual:**  
O sistema aceita o valor negativo e cadastra o curso.

**Resultado esperado:**  
O sistema deveria aceitar apenas números positivos.

***

## Bug 4 – Função excluir curso não funciona

**Severidade:** Alta

**Descrição:**  
A funcionalidade de excluir curso não remove o curso da lista.

**Passos para reproduzir:**

1. Acessar página "Listar Cursos"
2. Clicar no botão "Excluir"

**Resultado atual:**  
O curso permanece na lista.

**Resultado esperado:**  
O curso deveria ser removido da listagem.
