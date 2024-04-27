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
## Interfaces do Serviço Ciclista
| Operação                         | Parâmetros de Entrada                                  | Saída                                      |
|----------------------------------|---------------------------------------------------------|--------------------------------------------|
| Obter Informações do Ciclista   | IDCiclista (Tipo: string)                              | InformacoesCiclista (Tipo: mensagem definida em algum esquema) |
| Pesquisar Grupos Próximos       | LocalizacaoAtual (Tipo: mensagem definida em algum esquema) | GruposProximos (Tipo: mensagem definida em algum esquema) |
| Escolher Grupo                  | IDGrupo (Tipo: string)                                 | ConfirmacaoEscolhaGrupo (Tipo: mensagem definida em algum esquema) |
| Solicitar Entrada no Grupo      | IDGrupo (Tipo: string), IDCiclista (Tipo: string)      | ConfirmacaoSolicitacaoEntrada (Tipo: mensagem definida em algum esquema) |
| Realizar Verificação do Perfil  | IDCiclista (Tipo: string)                              | ResultadoVerificacaoPerfil (Tipo: mensagem definida em algum esquema) |
| Verificar Informações do Passeio| IDGrupo (Tipo: string)                                 | InformacoesPasseio (Tipo: mensagem definida em algum esquema) |

## Interfaces do Serviço Organizador
| Operação                            | Parâmetros de Entrada                                             | Saída                                           |
|-------------------------------------|--------------------------------------------------------------------|-------------------------------------------------|
| Criar Grupo                        | NomeGrupo (Tipo: string), LocalizacaoPartida (Tipo: mensagem definida em algum esquema), HorarioPasseio (Tipo: string), NivelDificuldade (Tipo: string) | ConfirmacaoCriacaoGrupo (Tipo: mensagem definida em algum esquema) |
| Preencher Informações do Passeio   | IDGrupo (Tipo: string), InformacoesPasseio (Tipo: mensagem definida em algum esquema) | ConfirmacaoPreenchimentoInfoPasseio (Tipo: mensagem definida em algum esquema) |
| Aprovar Entrada dos Ciclistas       | IDGrupo (Tipo: string), IDCiclista (Tipo: string)                   | ConfirmacaoAprovacaoEntrada (Tipo: mensagem definida em algum esquema) |
| Confirmar o Passeio                | IDGrupo (Tipo: string)                                            | ConfirmacaoConfirmacaoPasseio (Tipo: mensagem definida em algum esquema) |

## Interfaces do Serviço Verificação
| Operação                            | Parâmetros de Entrada                                   | Saída                                                 |
|-------------------------------------|----------------------------------------------------------|-------------------------------------------------------|
| Verificar Informações do Grupo     | IDGrupo (Tipo: string)                                  | InformacoesGrupo (Tipo: mensagem definida em algum esquema) |
| Verificar Perfil do Ciclista       | IDCiclista (Tipo: string)                               | PerfilCiclista (Tipo: mensagem definida em algum esquema) |

## Interfaces do Serviço Grupo
| Operação                                   | Parâmetros de Entrada                                  | Saída                                                 |
|--------------------------------------------|---------------------------------------------------------|-------------------------------------------------------|
| Retorna Grupos Próximos ao Ciclista        | LocalizacaoAtual (Tipo: mensagem definida em algum esquema) | GruposProximos (Tipo: mensagem definida em algum esquema) |
| Insere o Ciclista na Lista de Participantes | IDGrupo (Tipo: string), IDCiclista (Tipo: string)        | ConfirmacaoInsercaoParticipante (Tipo: mensagem definida em algum esquema) |
| Retira o Ciclista da Lista de Participantes | IDGrupo (Tipo: string), IDCiclista (Tipo: string)        | ConfirmacaoRemocaoParticipante (Tipo: mensagem definida em algum esquema) |

## Interfaces do Serviço Mensagem
| Operação                              | Parâmetros de Entrada                                  | Saída                                                 |
|---------------------------------------|---------------------------------------------------------|-------------------------------------------------------|
| Envia Notificação ao Ciclista         | IDCiclista (Tipo: string), Mensagem (Tipo: string)      | ConfirmacaoEnvioNotificacaoCiclista (Tipo: mensagem definida em algum esquema) ou mensagem de erro em caso de falha |
| Envia Notificação ao Organizador      | IDOrganizador (Tipo: string), Mensagem (Tipo: string)   | ConfirmacaoEnvioNotificacaoOrganizador (Tipo: mensagem definida em algum esquema) ou mensagem de erro em caso de falha |
| Envia Mensagem                        | IDRemetente (Tipo: string), IDDestinatario (Tipo: string), Mensagem (Tipo: string) | ConfirmacaoEnvioMensagem (Tipo: mensagem definida em algum esquema) ou mensagem de erro em caso de falha |


# Especificar as Políticas e SLA's das Operações dos Serviços
## Políticas e SLAs do Serviço Ciclista
| Políticas de Serviço:                                | SLAs (Service Level Agreements):                            |
|------------------------------------------------------|--------------------------------------------------------------|
| **Segurança:**                                       | **Desempenho:**                                              |
| - Proteger dados sensíveis com criptografia.        | - Tempo de resposta médio: ≤ 500 ms                          |
| - Restringir acesso às informações autorizadas.     | - Tempo de resposta crítico: ≤ 200 ms                       |
|                                                      | **Confiabilidade:**                                          |
| **Registro de Auditorias:**                          | - Disponibilidade: 99,9% do tempo de operação mensal        |
| - Registrar todas as transações e interações.       | - Tolerância a picos de tráfego sem perda de disponibilidade|
| - Incluir detalhes como horário e identificador.    |                                                              |
|                                                      | **Disponibilidade:**                                         |
|                                                      | - Tempo máximo de inatividade mensal: ≤ 1 hora               |
|                                                      | - Manutenções preferencialmente em horários de baixo uso     |

## Políticas e SLAs do Serviço Organizador
| Políticas de Serviço:                                    | SLAs (Service Level Agreements):                            |
|----------------------------------------------------------|--------------------------------------------------------------|
| **Segurança:**                                           | **Desempenho:**                                              |
| - Garantir que apenas organizadores autorizados criem grupos. | - Tempo de resposta médio: ≤ 500 ms                        |
| - Proteger informações do passeio durante o preenchimento. | - Tempo de resposta crítico: ≤ 200 ms                     |
|                                                          | **Confiabilidade:**                                          |
| **Registro de Auditorias:**                              | - Disponibilidade: 99,9% do tempo de operação mensal        |
| - Registrar todas as operações realizadas pelos organizadores. | - Tolerância a picos de tráfego sem perda de disponibilidade|
|                                                          |                                                              |
| **Aprovação de Entrada dos Ciclistas:**                  | **Disponibilidade:**                                         |
| - Verificar perfil do ciclista antes de aprovar entrada. | - Tempo máximo de inatividade mensal: ≤ 1 hora               |
| - Garantir que apenas ciclistas aptos sejam aprovados.   | - Manutenções preferencialmente em horários de baixo uso     |

## Políticas e SLAs do Serviço Verificação
| Políticas de Serviço:                                | SLAs (Service Level Agreements):                            |
|------------------------------------------------------|--------------------------------------------------------------|
| **Segurança:**                                       | **Desempenho:**                                              |
| - Garantir acesso restrito às informações do grupo.  | - Tempo de resposta médio: ≤ 500 ms                          |
| - Proteger dados sensíveis durante a verificação.    | - Tempo de resposta crítico: ≤ 200 ms                       |
|                                                      | **Confiabilidade:**                                          |
| **Registro de Auditorias:**                          | - Disponibilidade: 99,9% do tempo de operação mensal        |
| - Registrar todas as verificações realizadas.       | - Tolerância a picos de tráfego sem perda de disponibilidade|
| - Incluir detalhes das operações realizadas.        |                                                              |
|                                                      | **Disponibilidade:**                                         |
|                                                      | - Tempo máximo de inatividade mensal: ≤ 1 hora               |
|                                                      | - Manutenções preferencialmente em horários de baixo uso     |

## Políticas e SLAs do Serviço Grupo
| Políticas de Serviço:                                | SLAs (Service Level Agreements):                            |
|------------------------------------------------------|--------------------------------------------------------------|
| **Segurança:**                                       | **Desempenho:**                                              |
| - Garantir que apenas grupos válidos sejam retornados. | - Tempo de resposta médio: ≤ 500 ms                        |
| - Proteger dados sensíveis durante as operações.    | - Tempo de resposta crítico: ≤ 200 ms                     |
|                                                      | **Confiabilidade:**                                          |
| **Registro de Auditorias:**                          | - Disponibilidade: 99,9% do tempo de operação mensal        |
| - Registrar todas as interações com os grupos.      | - Tolerância a picos de tráfego sem perda de disponibilidade|
|                                                      |                                                              |
| **Manipulação de Participantes:**                   | **Disponibilidade:**                                         |
| - Garantir que apenas usuários autorizados participem dos grupos. | - Tempo máximo de inatividade mensal: ≤ 1 hora               |
| - Assegurar que as operações de inserção e remoção sejam registradas. | - Manutenções preferencialmente em horários de baixo uso     |

## Políticas e SLAs do Serviço Mensagem
| Políticas de Serviço:                                     | SLAs (Service Level Agreements):                            |
|-----------------------------------------------------------|--------------------------------------------------------------|
| **Segurança:**                                            | **Desempenho:**                                              |
| - Garantir que apenas mensagens autorizadas sejam enviadas aos ciclistas. | - Tempo de resposta médio: ≤ 500 ms                        |
| - Proteger o conteúdo das mensagens durante o envio.      | - Tempo de resposta crítico: ≤ 200 ms                     |
|                                                           | **Confiabilidade:**                                          |
| **Registro de Auditorias:**                               | - Disponibilidade: 99,9% do tempo de operação mensal        |
| - Registrar todas as notificações e mensagens enviadas.  | - Tolerância a picos de tráfego sem perda de disponibilidade|
|                                                           |                                                              |
| **Envio de Notificações e Mensagens:**                   | **Disponibilidade:**                                         |
| - Garantir que as notificações sejam entregues aos ciclistas. | - Tempo máximo de inatividade mensal: ≤ 1 hora               |
| - Assegurar que as mensagens sejam entregues aos destinatários. | - Manutenções preferencialmente em horários de baixo uso     |

