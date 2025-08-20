# **Tutorial Atividade Migrate 2**

- Abra o arquivo `php.ini` que está em `xampp/php/php.ini`;
- Procure pelas linhas: `;extension=ftp` `;extension=ffi` `;extension=zip`;
- Remova o ponto e vírgula (`;`) no início de cada uma para ativar as extensões;
- No diretório `xampp/htdocs`, crie uma nova pasta onde ficará seu projeto Laravel.
  
Abra o VisualStudio, selecione a pasta criada, abra o terminal e execute os comandos de instalação do Laravel conforme mostrado  a seguir:

**Passo 1:**  
<img width="505" height="20" alt="pw 1" src="https://github.com/user-attachments/assets/7970e97b-624c-49eb-b5fd-8350bfcdb0e0" />



**Passo 2:** 

<img width="383" height="20" alt="pw 2" src="https://github.com/user-attachments/assets/b5808003-225b-42b6-b256-3dbd5036700b" />


**Passo 3:** 


<img width="379" height="208" alt="pw 3" src="https://github.com/user-attachments/assets/ea21e0fb-35f0-47d7-bb10-31bc99461582" />

**Passo 4:** 

<img width="544" height="206" alt="pw 4" src="https://github.com/user-attachments/assets/61d43cdd-d3ad-4b30-bba4-d31b7dc95cf2" />



**Passo 5:** 

<img width="512" height="41" alt="pw 5" src="https://github.com/user-attachments/assets/fcf6f450-6062-4759-a7c7-d2d4e14d8a0b" />


**Passo 6:** 

<img width="429" height="24" alt="composer run dev" src="https://github.com/user-attachments/assets/a75849ae-ca35-4ef5-ad97-039f9dd91f76" />

<p>
  
Agora vamos seguir para a etapa das migrações no banco de dados (MySQL), criando as tabelas.
</p>

- O comando a seguir cria a tabela CADASTRO:
  
  <img width="551" height="19" alt="coamndo cadstsro" src="https://github.com/user-attachments/assets/21b98f45-84a2-4757-be43-1b9acb0d6edb" />

- O arquivo foi criado no seguinte caminho (fornecedores/database/migrations):
  
<img width="278" height="152" alt="cadastro printm" src="https://github.com/user-attachments/assets/207411bd-ffbe-4401-9fe0-2ec331747d8e" />


- Agora, configuramos os campos da tabela CADASTRO:
  
<img width="591" height="539" alt="cod cadastro" src="https://github.com/user-attachments/assets/8369128d-db45-4d9b-8b2f-3a350fa4bf1b" />


- O comando a seguir cria a tabela ESTOQUE:
  
  <img width="540" height="20" alt="CEDRIC" src="https://github.com/user-attachments/assets/14025151-c3e5-495a-a11b-3919e6359ab3" />


- O arquivo foi criado no seguinte caminho (fornecedores/database/migrations):
 
<img width="263" height="151" alt="esroque print" src="https://github.com/user-attachments/assets/a500298e-2f06-438f-ab1c-96f51f4ccb95" />

 - Em seguida, configuramos os campos da tabela ESTOQUE:
   
   <img width="614" height="576" alt="cod estoque " src="https://github.com/user-attachments/assets/7a28e5d3-d527-411d-8bee-ede3c77d3761" />

- Com o comando a seguir, publicamos as migrações:

<img width="437" height="20" alt="comando de publicar" src="https://github.com/user-attachments/assets/22ce93d4-dfee-44b9-a11b-79d046bb495c" />

- Tabela CADASTRO criada no PHPmyAdmin:
  
  <img width="310" height="253" alt="cadastro table " src="https://github.com/user-attachments/assets/59fcb122-2401-448f-8b90-843949769a5c" />

- Tabela ESTOQUE criada no PHPmyAdmin:

 <img width="308" height="197" alt="estoque table " src="https://github.com/user-attachments/assets/5f8b9b65-5261-4384-8836-1c2fdad26767" />


 <p>
   

  Agora, vamos realizar uma alteração na tabela CADASTRO, e adicionar dois campos novos: Razão Social e Nome Fantasia.
</p>

 - Para isso, vamos criar uma nova tabela para a alteração, a tabela ALTER_CADASTRO_TABLE:
   
<img width="628" height="25" alt="comando alteração" src="https://github.com/user-attachments/assets/fedc3f98-5b1d-4390-b410-4ae2d86edad4" />


 - O arquivo foi criado no seguinte caminho (fornecedores/database/migrations):


   <img width="324" height="159" alt="alte   tbale " src="https://github.com/user-attachments/assets/bf87f66d-e544-4dc8-bb8d-8523b48ca2b8" />

 - Agora é só adicionar os campos novos na tabela ALTER_CADASTRO_TABLE:

<img width="657" height="587" alt="cod alter table" src="https://github.com/user-attachments/assets/0ef66c55-bf18-44e7-9e09-630432e2a658" />

- Com o comando a seguir, publicamos a nova migração:

<img width="437" height="20" alt="comando de publicar" src="https://github.com/user-attachments/assets/22ce93d4-dfee-44b9-a11b-79d046bb495c" />

- E pronto, tabela CADASTRO alterada no PHPmyAdmin:

  <img width="502" height="206" alt="alter table cadastro" src="https://github.com/user-attachments/assets/69700bd9-3e02-4b47-ae08-f07ba91c7dd1" />
