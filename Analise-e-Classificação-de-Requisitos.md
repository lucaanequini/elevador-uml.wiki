# Requisitos do Sistema

## Requisitos Funcionais
* RF 01 - Cadastro de usuário  
* RF 02 - Login de usuário  
* RF 03 - Gerenciar níveis de acesso: Master, Controlador e Usuários Comuns  
* RF 04 - Centralizar todo o controle do sistema na Sala de Comando  
* RF 05 - Configurar a divisão de andares atendidos por cada elevador  
* RF 06 - Monitorar o status de todos os elevadores em tempo real  
* RF 07 - Emitir alerta  
* RF 08 - Descer todos os elevadores ao térreo e abrir as portas (emergência)  
* RF 09 - Parar no andar mais próximo, abrir as portas e desativar após evacuação (emergência)  
* RF 10 - Implementar controle de acesso a andares VIP utilizando câmeras nos elevadores  
* RF 11 - Detectar quando a carga máxima do elevador for excedida  
* RF 12 - Bloquear operação  
* RF 13 - Registrar todas as ações no sistema para auditoria  
* RF 14 - Garantir que os logs sejam acessíveis apenas a usuários autorizados  

## Requisitos Não Funcionais
* RNF 01 - Armazenar dados de forma criptografada  
* RNF 02 - Proteger o sistema contra acessos não autorizados  
* RNF 03 - Responder rapidamente às ações, especialmente em situações de emergência  
* RNF 04 - Gerenciar várias solicitações simultâneas sem sobrecarregar o sistema  
* RNF 05 - Suportar redes de hotéis de diferentes tamanhos, com variações na quantidade de elevadores e andares  
* RNF 06 - Garantir alta disponibilidade do sistema  
* RNF 07 - Implementar mecanismos de tolerância a falhas para evitar paradas inesperadas  
* RNF 08 - Interface intuitiva para os operadores na Sala de Comando  
* RNF 09 - Simplicidade na interação dos usuários com botoeiras e painéis  

## Regras de Negócio
* RN 01 - Apenas usuários Master podem cadastrar, alterar ou excluir outros usuários e modificar os níveis de acesso no sistema  
* RN 02 - Validar reconhecimento facial para andares VIP  
* RN 03 - Bloquear o funcionamento em caso de peso excedente  
* RN 04 - Permitir apenas usuários Controladores ou Master executarem comandos de emergência  
* RN 05 - Permitir apenas usuários Master visualizar os dados registrados em log  
