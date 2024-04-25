# Especificar os Esquemas de Mensagens dos serviços
1. **Cadastro de Usuário**:
   - Entrada: Nome de usuário, endereço de e-mail, senha.
   - Saída: Confirmação de cadastro bem-sucedido ou mensagem de erro em caso de falha.

2. **Login de Usuário**:
   - Entrada: Credenciais de login (nome de usuário ou e-mail e senha).
   - Saída: Confirmação de login bem-sucedido ou mensagem de erro em caso de falha.

3. **Criar Grupo de Ciclismo**:
   - Entrada: Nome do grupo, descrição do grupo, localização do ponto de partida, nível de dificuldade do passeio, data e hora do passeio.
   - Saída: Confirmação de criação de grupo bem-sucedida ou mensagem de erro em caso de falha.

4. **Buscar Grupos Disponíveis**:
   - Entrada: Localização atual do usuário.
   - Saída: Lista de grupos disponíveis na área ou mensagem informando que nenhum grupo foi encontrado.

5. **Solicitar Participação em Grupo**:
   - Entrada: ID do grupo ao qual deseja participar.
   - Saída: Confirmação de solicitação enviada com sucesso.

6. **Aceitar/Recusar Solicitação de Participação em Grupo**:
   - Entrada: ID da solicitação, ação (aceitar ou recusar).
   - Saída: Confirmação da operação realizada com sucesso.

7. **Enviar Convite para Grupo**:
   - Entrada: ID do grupo, ID do usuário convidado.
   - Saída: Confirmação de convite enviado com sucesso.

8. **Aceitar/Recusar Convite para Grupo**:
   - Entrada: ID do convite, ação (aceitar ou recusar).
   - Saída: Confirmação da operação realizada com sucesso.

9. **Enviar Mensagem no Grupo**:
   - Entrada: ID do grupo, texto da mensagem.
   - Saída: Confirmação de mensagem enviada com sucesso.

10. **Visualizar Rota do Passeio**:
    - Entrada: ID do grupo.
    - Saída: Detalhes da rota do passeio ou mensagem informando que a rota não está disponível.