<h2>Operações Candidatas projeto - Diagramas ToBe</h2>

| Operação                         | Tipo       |
|----------------------------------|------------|
| Cadastrar ciclista               | Entidade   |
|  Cadastrar organizador           | Entidade   |
| Incluir na lista                 | Entidade   |
| Escolher grupo                   | Tarefa     |
| Preencher informações do passeio | Tarefa     |
| Organizar grupo                  | Tarefa|
| Pesquisar grupo                  | Tarefa     |
| Solicitar entrada no grupo       | Tarefa     |
| Aprovar entrada no grupo         | Tarefa     |
| Confirmar presença               | Tarefa     |
| Obter rotas próximas             | Utilitário |
| Notificar ciclista               | Utilitário |
| Notificar organizador            | Utilitário |
| Obter informações do ciclista    | Utilitário |
| Retornar grupos próximos         | Utilitário |
| Realizar Verificação de perfil   | Utilitário |
| Enviar mensagem                  | Utilitário |



## Operações Candidatas projeto - Diagrama de casos de uso


### Criar Grupo
- **Função:** Permite aos organizadores criar um novo passeio de bicicleta com detalhes como localização, data e hora.
- **Atores:** Organizador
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

### Pesquisar Grupo
- **Função:** Permite aos ciclistas encontrar grupos de passeio de bicicleta.
- **Atores:** Ciclista
- **Fluxo Principal (Grupo escolhido):**
```
  1. Ciclista pesquisa por grupos disponíveis
  2 Sistema retorna grupos mais próximos do ciclista
  3. Ciclista verifica informações dos grupos
  4. Escolhe grupo
```

- **Fluxo Alternativo(Grupo não encontrado):**
```
  1. Ciclista pesquisa por grupos disponíveis
  2. Sistema retorna que não há grupos próximos do ciclista
  3. Ciclista pesquisa grupos em outra localização
```
________________________________________________________________________________________________________

### Solicitar entrada no grupo
- **Função:** Permite aos ciclistas solicitar entrada em passeios de bicicleta.
- **Atores:** Ciclista e Organizador 
- **Fluxo Principal (Ciclista é aprovado no grupo):**
```
  1. Ciclista solicita entrada em um grupo
  2. Sistema solicita verificação de perfil ao Ciclista
  3. Ciclista realiza verificação
  4. sistema aprova verificação
  5. Organizador recebe solicitação 
  6. Organizador aprova a entrada
```

- **Fluxo alternativo 1 (Verificação de perfil do ciclista é negado):**
```
  1. Ciclista solicita entrada em um grupo
  2. Sistema solicita verificação de perfil ao Ciclista
  3. Ciclista realiza verificação
  4. sistema não aprova verificação
```

- **Fluxo alternativo 2 (Organizador nega entrada do Ciclista no grupo):**
```
  1. Ciclista solicita entrada em um grupo
  2. Sistema solicita verificação de perfil ao Ciclista
  3. Ciclista realiza verificação
  4. sistema aprova verificação
  5. Organizador recebe solicitação 
  6. Organizador não aprova a entrada
  7. Ciclista solicita entrada de novo no mesmo ou em outro grupo
```

________________________________________________________________________________________________________

### Confirmar passeio/presença
- **Função:** Permite ao Organizador confirmar um passeio e aos ciclistas confirmarem presença.
- **Atores:** Ciclista e Organizador
- **Fluxo Principal (Presença confirmada):**
```
  1. Organizador confirma passeio
  2. Sistema notifica ciclista
  3. Ciclista verifica informações novamente antes de confirmar presença
  4. Ciclista confirma a presença
  5. Sistema notifica organizador 
  6. Sistema inclui o Ciclista na lista de confirmados
```

- **Fluxo alternativo (Presença não confirmada):**
```
  1. Organizador confirma passeio
  2. Sistema notifica ciclista
  3. Ciclista verifica informações novamente antes de confirmar presença
  4. Ciclista não confirma a presença
  5. Sistema notifica organizador 
  6. Sistema retira ciclista da lista
```

<h2>Operações candidatas FINAIS a serviço do projeto</h2>

| Serviço Ciclista         | Serviço Organizador    | Serviço Lista          | Serviço Organizar Grupo       | Serviço mensagens      |
|--------------------------|------------------------|------------------------|-------------------------------|----------------------- |
| Cadastrar ciclista       | Cadastrar organizador  | Listar confirmados     | Criar grupo                   | Notificar organizador  |
| Autenticar ciclista      |                        | Listar ciclistas       | Definir rotas                 | Notificar ciclista     |
| Aprovar entrada ciclista |                        | Listar organizadores   | Preencher requisitos do grupo |                        |
|                          |                        |                        |                               |                        |
|                          |                        |                        |                               |                        |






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
| Inserir Ciclista no grupo    | Desenvolver    |
| Obter rotas próximas         | Reutilizar     |
