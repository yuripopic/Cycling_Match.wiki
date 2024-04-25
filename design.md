# Especificar os Esquemas de Mensagens dos serviços
| Operação                      | Entrada                            | Saída                                                                |
|-------------------------------|------------------------------------|----------------------------------------------------------------------|
| Obter Informações do Ciclista| ID do ciclista ou informações de autenticação do usuário | Dados do perfil do ciclista (nome, idade, nível de habilidade, preferências de ciclismo, histórico de passeios, etc.) |
| Pesquisar Grupos Próximos    | Localização atual do ciclista     | Lista de grupos de ciclismo disponíveis próximos (nome do grupo, localização do ponto de partida, horário do passeio, nível de dificuldade, etc.) |
| Escolher Grupo                | ID do grupo escolhido              | Confirmação da seleção do grupo ou mensagem de erro em caso de falha |
| Solicitar Entrada no Grupo   | ID do grupo ao qual deseja entrar | Confirmação de solicitação enviada com sucesso ou mensagem de erro em caso de falha |
| Realizar Verificação do Perfil| Dados do perfil do ciclista       | Confirmação de que o perfil do ciclista foi verificado com sucesso ou mensagem indicando que alguma informação está faltando ou incorreta |
| Verificar Informações do Passeio| ID do grupo ou ID do passeio    | Detalhes do passeio (rota, distância, altitude, pontos de interesse, previsão do tempo, etc.) |
