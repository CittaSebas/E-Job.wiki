# E-Job

E-Job é uma plataforma para encontrar trabalho temporário.

## Requisitos de Software e Protótipos

Primeiramente escolhemos o Modelo de Processo de Software. Decidimos utilizar do modelo Incremental para ter uma entrega gradual das funcionalidades esperadas, para ter maior flexibilidade e poder trabalhar com o feedback dos usuários da plataforma. Acreditamos ser muito valioso poder desenvolver aos poucos um aplicativo, que está de acordo com as necessidades e vontades dos usuários desde o princípio.

Definimos 5 atores como os stakeholders do software. Os trabalhadores temporários, as empresas contratantes, os administradores da plataforma e as entidades governamentais.

Os requisitos foram coletados através de Brainstorming feito no grupo e analisando documentos sobre a legislação do trabalho temporário no Brasil. O nosso grupo contou com a experiência pessoal dos integrantes com plataformas de vagas de emprego como 99Jobs ou Mission Brasil.

**Requisitos funcionais:**
* RF1: O sistema deve permitir o usuário se cadastrar informando seu nome, data de nascimento, CPF com comprovante, grau de formação com comprovante e currículo.
* RF2: O sistema deve permitir o cliente cadastrar sua vaga, informando o local e horário do trabalho, salário, tipo de trabalho, requisitos do trabalhador (vestimenta/CNH/curso).
* RF3: O sistema deve enviar as vagas disponíveis para trabalhadores, que atendem as especificações requisitadas pela vaga.
* RF4: O sistema deve agendar o Contratado para a vaga e enviar as informações do trabalhador ao cliente.
* RF5:O sistema deve fechar a vagas depois da confirmação do interesse de um candidato.
* RF6: O sistema deve receber os horários que a empresa cliente informou para a plataforma e confirmar que são condizentes com os que o usuário informou.
* RF7: O sistema deve receber e registrar feedbacks das empresas clientes sobre os trabalhadores.
* RF8: O sistema deve aplicar punições, caso a empresa cliente não ter recebido a carga horária desejada ou por alguma insatisfação válida.

**Requisitos não funcionais:**
* RNF1: O tempo médio de resposta será até 2 segundos.
* RNF2: Os usuários do sistema deverão acessar com login e senha.
* RNF3: Os dados dos clientes e usuários serão criptografados.
* RNF4: O sistema estará 99% do tempo disponível.
* RNF5: O cliente deverá se candidatar a uma vaga com 2 clicks.
* RNF6: O sistema deverá ser escalável, para aguentar picos de tráfego e alto número de usuários.
* RNF7: O sistema deverá ser projetado para ser compatível com dispositivos móveis.

**Regras de negócio:**
* RN01 - As vagas devem atender às leis trabalhistas e regulamentações vigentes
* RN02 - Empresas clientes devem fornecer informações corretas e completas das vagas
* RN03 - Trabalhadores temporários precisam enviar documentos comprobatórios válidos no cadastro
* RN04 - Feedbacks das empresas serão armazenados e vinculados ao histórico do trabalhador
* RN06 - Punições às empresas por descumprimento de contrato incluirão alertas e bloqueios
* RN07 - Dados dos usuários e clientes deverão ser protegidos por criptografia 



As histórias de usuário foram feitas baseado nos requisitos e nos modelos de processo, que ditaram o que o software deve fazer inicialmente. Assim como os protótipos.

Para mais informações acessar o Word linkado na página.

[Template_Requisitos de Software VF.pdf](https://github.com/user-attachments/files/19397893/Template_Requisitos.de.Software.VF.pdf)
