# Serviço de Tarefa - Métricas de Funcionamento: Serviço Lista

## Taxa de atualização das informações:

* Descrição: Mede a frequência com que as informações na lista são atualizadas para garantir que sejam as mais recentes, refletindo adições e remoções em tempo real pelos organizadores ou pelo sistema.

* Alerta: Se a taxa de atualização cair abaixo de 300 ms, sinalizar à equipe de DEVOPS para investigar possíveis problemas de sincronização ou de desempenho do sistema de atualização.
* SLA de atualização periódica: 2 horas
* SLA de resolução do problema: 4 horas - Alta prioridade

* Incidência: Atrasos na atualização podem resultar em informações desatualizadas, causando confusão na visualização das listas.

* Ações corretivas: Implementar técnicas de cache inteligente, otimização de consultas de banco de dados e monitoramento contínuo do sistema de atualização.


## Mapeamento da atividade dos usuários:

* Descrição: Acompanha as atividades dos usuários, permitindo apresentar dados precisos sobre o número de passeios nos quais um usuário se inscreveu ou organizou, em comparação com a taxa de passeios realmente realizados, bem como o tempo de participação.

* Alerta: Caso esteja acontecendo incorretamente o cálculo da taxa de grupos em atividade do usuário pela sua frequência de confirmação, emitir um alerta para a equipe de DEVOPS para análise e correção.
* SLA de atualização periódica: 2 horas
* SLA de resolução do problema: 6 horas - Média prioridade

* Incidência: Inconsistências nos dados de participação podem afetar diretamente na integridade do grupo, tanto pelos ciclistas, quanto pelos organizadores.

## Tempo médio de confirmação da presença:

* Descrição: Calcula o tempo médio que os participantes levam para confirmar sua presença em um passeio, permitindo a remoção automática dos não confirmados da lista e atualizando a lista de confirmados apenas com respostas positivas.

* Alerta: Se o tempo médio de confirmação ultrapassar um limite definido pelo organizador do grupo (limite de 7 dias), acionar um alerta para a equipe de DEVOPS para investigar possíveis problemas de comunicação ou de desempenho do sistema de confirmação.
* SLA de atualização periódica: 2 horas
* SLA de resolução do problema: 6 horas - Média prioridade

* Incidência: Atrasos na confirmação podem resultar em listas desatualizadas e afetar a organização do passeio.

* Ações corretivas: Fornecer lembretes automáticos aos participantes e ajustar a interface do usuário para facilitar a confirmação.

***

# Métricas de negócio 