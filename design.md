# Especificar os Esquemas de Mensagens dos serviços
## Serviço Ciclista
![Captura de tela 2024-05-02 205012](https://github.com/yuripopic/Cycling_Match/assets/88105038/14ad3a62-5c5c-4b2a-a701-286afa9395a8)

## Serviço Organizador

![Captura de tela 2024-05-02 205111](https://github.com/yuripopic/Cycling_Match/assets/88105038/b274822b-34d5-423b-8a72-95b7278174ae)

## Serviço Lista


![Captura de tela 2024-05-02 205157](https://github.com/yuripopic/Cycling_Match/assets/88105038/a14d8a87-f656-4fff-a854-65bd55eb2e9f)


## Serviço Organizar grupo

![Captura de tela 2024-05-02 205304](https://github.com/yuripopic/Cycling_Match/assets/88105038/986571d9-9dc0-4c26-89bd-25923b99f6ec)

## Serviço Autenticar Ciclista

![Captura de tela 2024-05-02 205343](https://github.com/yuripopic/Cycling_Match/assets/88105038/0f1825be-a468-40ac-99c1-757a0161794e)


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

