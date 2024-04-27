# Especificar os Esquemas de Mensagens dos serviços
## Serviço Ciclista
| Operação                      | Entrada                            | Saída                                                                |
|-------------------------------|------------------------------------|----------------------------------------------------------------------|
| Obter Informações do Ciclista| ID do ciclista ou informações de autenticação do usuário | Dados do perfil do ciclista (nome, idade, nível de habilidade, preferências de ciclismo, histórico de passeios, etc.) |
| Pesquisar Grupos Próximos    | Localização atual do ciclista     | Lista de grupos de ciclismo disponíveis próximos (nome do grupo, localização do ponto de partida, horário do passeio, nível de dificuldade, etc.) |
| Escolher Grupo                | ID do grupo escolhido              | Confirmação da seleção do grupo ou mensagem de erro em caso de falha |
| Solicitar Entrada no Grupo   | ID do grupo ao qual deseja entrar | Confirmação de solicitação enviada com sucesso ou mensagem de erro em caso de falha |
| Realizar Verificação do Perfil| Dados do perfil do ciclista       | Confirmação de que o perfil do ciclista foi verificado com sucesso ou mensagem indicando que alguma informação está faltando ou incorreta |
| Verificar Informações do Passeio| ID do grupo ou ID do passeio    | Detalhes do passeio (rota, distância, altitude, pontos de interesse, previsão do tempo, etc.) |

## Serviço Organizador
| Operação                      | Entrada                            | Saída                                                                |
|-------------------------------|------------------------------------|----------------------------------------------------------------------|
| Criar Grupo                   | Nome do grupo, descrição do grupo, localização do ponto de partida, nível de dificuldade do passeio, data e hora do passeio | Confirmação de criação de grupo bem-sucedida ou mensagem de erro em caso de falha |
| Preencher Informações do Passeio | ID do grupo, informações da rota (rota, distância, altitude, pontos de interesse, etc.) | Confirmação de informações do passeio preenchidas com sucesso ou mensagem de erro em caso de falha |
| Aprovar Entrada dos Ciclistas | ID do grupo, ID da solicitação de entrada, ação (aprovar ou recusar) | Confirmação de entrada de ciclistas aprovada ou recusada com sucesso ou mensagem de erro em caso de falha |
| Confirmar o Passeio           | ID do grupo                       | Confirmação de que o passeio foi confirmado ou mensagem de erro em caso de falha |

## Serviço Verificação
| Operação                           | Entrada                            | Saída                                                                |
|------------------------------------|------------------------------------|----------------------------------------------------------------------|
| Verificar Informações do Grupo Criado | ID do grupo                    | Dados do grupo (nome, descrição, localização, data e hora do passeio, etc.) ou mensagem de erro em caso de falha |
| Solicitar Verificação do Perfil ao Ciclista | ID do ciclista             | Confirmação de solicitação de verificação enviada com sucesso ou mensagem de erro em caso de falha |
| Enviar Notificações ao Ciclista   | ID do ciclista, mensagem          | Confirmação de notificação enviada com sucesso ou mensagem de erro em caso de falha |
| Enviar Notificações ao Organizador | ID do organizador, mensagem      | Confirmação de notificação enviada com sucesso ou mensagem de erro em caso de falha |

## Serviço Grupo
| Operação                                     | Entrada                            | Saída                                                                |
|----------------------------------------------|------------------------------------|----------------------------------------------------------------------|
| Retorna Grupos Próximos ao Ciclista          | Localização atual do ciclista     | Lista de grupos de ciclismo disponíveis próximos (nome do grupo, localização do ponto de partida, horário do passeio, nível de dificuldade, etc.) ou mensagem indicando que nenhum grupo foi encontrado |
| Insere o Ciclista na Lista de Participantes  | ID do grupo, ID do ciclista       | Confirmação de inserção do ciclista na lista de participantes do grupo ou mensagem de erro em caso de falha |
| Retira o Ciclista da Lista de Participantes  | ID do grupo, ID do ciclista       | Confirmação de remoção do ciclista da lista de participantes do grupo ou mensagem de erro em caso de falha |

## Serviço Mensagem
| Operação                           | Entrada                                                                       | Saída                                                                             |
|-----------------------------------|-------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Envio de Notificação ao Ciclista  | Identificador único do ciclista, Mensagem                                    | Confirmação de entrega da notificação ou mensagem de erro em caso de falha        |
| Envio de Notificação ao Organizador | Identificador único do organizador do grupo, Mensagem                        | Confirmação de entrega da notificação ou mensagem de erro em caso de falha        |
| Envio de Mensagem                  | Identificador único do remetente, Identificador único do destinatário, Mensagem | Confirmação de entrega da mensagem ou mensagem de erro em caso de falha           |


# Especificar as Interfaces dos Serviços