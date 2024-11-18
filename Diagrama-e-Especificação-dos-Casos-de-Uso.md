# Diagrama UML
![image](https://github.com/user-attachments/assets/c7c64a6f-36d3-4a85-855a-6773133c5642)

# Especificação casos de uso
Caso de Uso: Gerenciar Usuários
Ator Principal: Usuário Master.
Descrição: Permite adicionar, editar e remover usuários, além de configurar níveis de acesso.
Fluxo Principal:
Usuário Master realiza login no sistema.
Seleciona a opção de Gerenciamento de Usuários.
Adiciona, edita ou remove usuários conforme necessário.
O sistema registra as ações em um log.
Fluxo Alternativo: Em caso de falha na autenticação, o sistema exibe um erro.


| **Identificação**  | UC-01: Gerenciar Usuários |
|-------------------|-----------------|
| **Função**        | Adicionar, editar e remover usuários, além de configurar níveis de acesso. |
| **Atores**        | Usuário Master |
| **Pré-condição**  | O usuário Master possuir login. |
| **Pós-condição**  | O usuário estará registrado no sistema |
| **Fluxo principal** | 1- Usuário Master realiza login no sistema. <br> 2- Seleciona a opção de Gerenciamento de Usuários. <br> 3- Adiciona, edita ou remove usuários conforme necessário. <br> 4- O sistema registra as ações em um log. |
| **Fluxo Alternativo** | 2a- Se o e-mail já estiver registrado, o sistema informa o usuário e solicita que ele use outro e-mail ou recupere a senha. |
| **Fluxo Exceção** | 3a- Se ocorrer um erro no servidor durante a criação da conta, o sistema informa o usuário e solicita que tente novamente mais tarde. |


***

| **Identificação**  | UC-02: Registrar Logs |
|-------------------|-----------------|
| **Função**        | Registrar logs do sistema para auditoria |
| **Atores**        | Usuário Master e Usuário Controlador |
| **Pré-condição**  | O usuário Master ou controlador possuir login. |
| **Pós-condição**  | Os logs estarão armazenados para possível auditoria futura |
| **Fluxo principal** | 1- O sistema identifica qualquer ação realizada. <br> 2- Armazena os detalhes em um log auditável. |
| **Fluxo Alternativo** | N/A |
| **Fluxo Exceção** | N/A |


***

| **Identificação**  | UC-03: Configurar Elevadores |
|-------------------|-----------------|
| **Função**        | Configurar a divisão de andares para cada elevador |
| **Atores**        | Usuário Master |
| **Pré-condição**  | O usuário Master possuir login |
| **Pós-condição**  | Os elevadores estarão configurados |
| **Fluxo principal** | 1- Usuário Master acessa a Sala de Comando <br> 2- Seleciona as configurações de elevadores <br> 3- Define a divisão de andares e salva as alterações <br> 4- O sistema registra as configurações em um log |
| **Fluxo Alternativo** | N/A |
| **Fluxo Exceção** | N/A |


***

| **Identificação**  | UC-04: Controlar Acesso VIP |
|-------------------|-----------------|
| **Função**        | Permitir acesso a andares VIP mediante validação facial |
| **Atores**        | Sistema de Reconhecimento Facial |
| **Pré-condição**  | O usuário Master possuir login |
| **Pós-condição**  | Os elevadores estarão configurados |
| **Fluxo principal** | 1- O usuário entra no elevador <br> 2- O sistema valida a identidade usando reconhecimento facial <br> 3- Se autorizado, permite o acesso ao andar VIP <br> 4- Registra a ação em um log|
| **Fluxo Alternativo** | N/A |
| **Fluxo Exceção** | N/A |


***

| **Identificação**  | UC-04: Gerenciar Emergências |
|-------------------|-----------------|
| **Função**        | Gerenciar o comportamento dos elevadores em situações críticas |
| **Atores**        | Sistema de Emergência |
| **Pré-condição**  | O usuário Master possuir login |
| **Pós-condição**  | Os elevadores estarão configurados |
| **Fluxo principal** |  1- Sistema detecta uma emergência (incêndio ou outra situação) <br> 2- Aciona os protocolos definidos: <br>
2a- Incêndio: Elevadores descem ao térreo e abrem as portas <br>
2b- Outras emergências: Elevadores param no andar mais próximo <br>
<br>
3- Registra o evento no log.
| **Fluxo Alternativo** | N/A |
| **Fluxo Exceção** | N/A |


***

| **Identificação**  | UC-05: Emitir Avisos de Carga |
|-------------------|-----------------|
| **Função**        | Monitorar a carga e emite alerta quando a capacidade máxima é excedida |
| **Atores**        | Elevador |
| **Pré-condição**  | O usuário Master possuir login |
| **Pós-condição**  | Os elevadores estarão configurados |
| **Fluxo principal** |  1- O sistema monitora o peso dentro do elevador <br> 2- Quando o limite é atingido, emite um alerta e bloqueia a operação <br> 3- Registra o evento no log
| **Fluxo Alternativo** | N/A |
| **Fluxo Exceção** | N/A |


***

| **Identificação**  | UC-06: Exibir Informações |
|-------------------|-----------------|
| **Função**        | Mostrar o andar atual, a direção e as próximas paradas no display |
| **Atores**        | Usuário Comum |
| **Pré-condição**  | O usuário Master possuir login |
| **Pós-condição**  | Os elevadores estarão configurados |
| **Fluxo principal** |  1- O sistema monitora o peso dentro do elevador <br> 2- Quando o limite é atingido, emite um alerta e bloqueia a operação <br> 2- Registra o evento no log
| **Fluxo Alternativo** | N/A |
| **Fluxo Exceção** | N/A |


***