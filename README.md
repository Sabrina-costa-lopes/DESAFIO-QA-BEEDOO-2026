# DESAFIO-QA-BEEDOO-2026
Desafio técnico de QA - análise da aplicação, criação de cenários de teste, execução de testes e registro de bugs.

Aplicação analisada:
https://creative-sherbet-a51eac.netlify.app

***
# 1. Objetivo da aplicação

A aplicação tem como objetivo permitir o gerenciamento de cursos em uma plataforma simples. O sistema possibilita que usuários cadastrem novos cursos e visualizem os cursos já cadastrados.

O fluxo principal envolve o cadastro de cursos com informações como nome, descrição, instrutor, datas, número de vagas e link de inscrição.
***

# 2. Principais fluxos da aplicação

Durante a exploração da aplicação foram identificados os seguintes fluxos principais:

• Cadastro de curso  
• Listagem de cursos  
• Exclusão de curso  
• Validação de campos do formulário  
***

# 3. Pontos críticos para teste

Os pontos mais críticos identificados no sistema são:

• Validação de campos obrigatórios no cadastro de cursos  
• Validação de datas (data inicial e final)  
• Validação do número de vagas  
• Validação de campos textuais  
• Funcionamento da exclusão de cursos  
• Persistência e exibição correta dos dados cadastrados  
***

# 4. Casos de teste

Os cenários e casos de teste foram documentados em uma planilha Google Sheets:

(https://docs.google.com/spreadsheets/d/1Ktao9x3C95L0oAUf57b3uQmXmAUKAriHydR99FS8vXY/edit?usp=sharing)

Os testes contemplam:

• Fluxo principal de cadastro de curso  
• Listagem de cursos  
• Cenários negativos  
• Validações de campos  
• Comportamentos inesperados  
***

# 5. Evidências de execução

As evidências da execução dos testes (prints das telas e resultados obtidos) estão disponíveis no link abaixo:

(https://drive.google.com/drive/folders/1LLEnwfQOy49EgUCWFAqRMd59BnwlG4Ul?usp=sharing)
***

# 6. Bugs encontrados

Durante a execução dos testes foram encontrados alguns problemas no sistema, como:

• Sistema permite cadastro com campos obrigatórios vazios  
• Sistema aceita datas inválidas (data final menor que a inicial)  
• Campo número de vagas aceita valores negativos  
• Campos textuais aceitam apenas números  
• Funcionalidade de exclusão de cursos não funciona corretamente  

Os detalhes dos bugs estão documentados na pasta:
/Bugs

***

# 7. Ferramentas utilizadas

• Testes manuais  
• Google Sheets (documentação de casos de teste)  
• Google Drive (armazenamento de evidências)  
• GitHub (versionamento e documentação)
