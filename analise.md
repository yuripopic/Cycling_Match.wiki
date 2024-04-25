<h2>Operações Candidatas projeto - Diagramas ToBe</h2>

| Operação                         | Tipo       |
|----------------------------------|------------|
| Realizar Verificação de perfil   | Utilitário |
| Preencher informações do passeio | Entidade   |
| Obter informações do ciclista    | Entidade   |
| Criar grupo                      | Entidade   |
| Pesquisar grupo                  | Tarefa     |
| Solicitar entrada no grupo       | Tarefa     |
| Aprovar entrada no grupo         | Tarefa     |
| Obter rotas próximas             | Utilitário |
| Notificar ciclista               | Utilitário |
| Notificar organizador            | Utilitário |
| Confirmar presença               | Tarefa     |
| Incluir na lista                 | Entidade   |
| Retornar grupos próximos         | Utilitário |
| Escolher grupo                   | Tarefa     |
| Enviar mensagem                  | Utilitário |



## Operações Candidatas projeto - Diagrama de casos de uso


### Criar Grupo
- **Função:** Permite aos organizadores criar um novo passeio de bicicleta com detalhes como localização, data e hora.
- **Atores:** Organizador registrado no aplicativo.
- **Fluxo Principal (Grupo aprovado):**
```
1. Organizador cria o grupo para ciclistas
2. Organizador preenche as informações do passeio
3. Sistema verifica as informações 
3.1. Sistema aprova criação 
4. Organizador recebe aprovação
5. Grupo é criado
```
- **Fluxo Alternativo (Grupo negada):**
```
  1. Organizador cria o grupo para ciclistas
  2. Organizador preenche as informações do passeio
  3. Sistema verifica as informações 
  3.1. Sistema reprova criação 
  4. Organizador revisa as informações e faz ajustes necessários
  5. Sistema verifica novamente as informações corrigidas
  5.1. Sistema aprova criação
  6. Organizador recebe aprovação
  7. Grupo é criado
```
________________________________________________________________________________________________________

<h2>Operações candidatas FINAIS a serviço do projeto</h2>

| Operação                   | Tipo      |
|----------------------------|-----------|
| Exibir mensagens           | Utilitário|
| Obter informações do passeio | Entidade |
| Obter informações do ciclista | Entidade|
| Inserir Ciclista no grupo  | Tarefa    |
| Obter rotas próximas       | Entidade  |
| Obter informações de clima | Entidade  |
| Pesquisar grupo            | Tarefa    |
| Solicitar entrada no grupo | Tarefa    |
| Confirma passeio/presença  | Tarefa    |

## Análise de gaps identificando quais serviços serão desenvolvidos e quais poderão ser reusados

| Operações                    | Classificações |
|------------------------------|----------------|
| Autenticar ciclista          | Desenvolver    |
| Criar grupo                  | Reutilizar     |
| Exibir mensagens             | Reutilizar     |
| Obter informações de clima   | Reutilizar     |
| Pesquisar grupo              | Reutilizar     |
| Solicitar entrada no grupo   | Reutilizar     |
| Confirma passeio/presença    | Reutilizar     |
| Obter informações do passeio | Desenvolver    |
| Obter informações do ciclista| Desenvolver    |
| Obter localização do ciclista| Reutilizar    |
| Inserir Ciclista no grupo   | Desenvolver    |
| Obter rotas próximas        | Reutilizar     |
