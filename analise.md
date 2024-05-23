<h2>Operações Candidatas projeto - Diagramas ToBe</h2>

| Operação                         | Tipo       |
|----------------------------------|------------|
| Cadastrar ciclista               | Entidade   |
|  Cadastrar organizador           | Entidade   |
| Incluir na lista                 | Tarefa     |
| Escolher grupo                   | Tarefa     |
| Preencher informações do passeio | Tarefa     |
| Organizar grupo                  | Tarefa     |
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




![Captura de tela 2024-05-02 202256](https://github.com/yuripopic/Cycling_Match/assets/88105038/e5c1c3aa-29c9-41eb-852f-f46800f23453)



![Captura de tela 2024-05-02 202333](https://github.com/yuripopic/Cycling_Match/assets/88105038/60df9bf7-8627-48a6-8f54-898045a3e603)

![Captura de tela 2024-05-02 202410](https://github.com/yuripopic/Cycling_Match/assets/88105038/2e998ce2-32ce-4eae-a038-78836e68c2ae)


<img width="152" alt="serviço organizar grupo" src="https://github.com/yuripopic/Cycling_Match/assets/85034429/f7cb7f65-815a-4fec-bdd7-d5c2186ae654">


<img width="256" alt="serviço autenticar" src="https://github.com/yuripopic/Cycling_Match/assets/85034429/6afa5d29-b681-4c68-82a9-b0f3df9362c1">


## Análise de gaps identificando quais serviços serão desenvolvidos e quais poderão ser reusados

| Operações                   | Classificações | Justificativa e Método de Desenvolvimento/Reutilização                                   |
|-----------------------------|----------------|------------------------------------------------------------------------------------------|
| Autenticar                  | Desenvolver    | **Justificativa:** Necessário para garantir segurança específica do app. <br> **Método:** Desenvolver uma API segura com suporte a OAuth 2.0 e tokens. |
| Criar grupo                 | Desenvolver    | **Justificativa:** Função central do app, precisa de características específicas. <br> **Método:** Desenvolver funcionalidade para criação e gerenciamento de grupos. |
| Exibir mensagens            | Desenvolver    | **Justificativa:** Sistema de mensagens adaptado para ciclistas e notificações. <br> **Método:** Desenvolver sistema de mensagens em tempo real com WebSockets. |
| Inserir Ciclista no grupo   | Desenvolver    | **Justificativa:** Essencial para administração dos grupos com lógica de verificação. <br> **Método:** Criar API para inserção de ciclistas com validação e notificações. |
| Pesquisar grupo             | Desenvolver    | **Justificativa:** Pesquisa personalizada de grupos por filtros específicos. <br> **Método:** Implementar mecanismo de pesquisa com filtros por localização e tipo de passeio. |
| Solicitar entrada no grupo  | Desenvolver    | **Justificativa:** Facilitar pedidos de entrada nos grupos com lógica de aprovação. <br> **Método:** Desenvolver interface de solicitação com backend para gerenciar pedidos. |
| Confirma passeio/presença   | Desenvolver    | **Justificativa:** Importante para planejamento dos passeios com confirmação de presença. <br> **Método:** Criar sistema de RSVP com lembretes e confirmações. |
| Obter informações do passeio| Desenvolver    | **Justificativa:** Detalhes específicos sobre passeios organizados pelos grupos. <br> **Método:** Desenvolver APIs para fornecer informações detalhadas dos passeios. |
| Obter informações do ciclista| Desenvolver    | **Justificativa:** Informação personalizada do ciclista para melhor integração. <br> **Método:** Implementar sistema de perfil com estatísticas e histórico. |
| Obter localização do ciclista| Reutilizar     | **Justificativa:** APIs confiáveis já fornecem serviços de localização. <br> **Método:** Integrar com APIs de localização como Google Maps. |
| Obter informações de clima  | Reutilizar     | **Justificativa:** Serviços de previsão do tempo já existem e são confiáveis. <br> **Método:** Usar APIs de clima como OpenWeatherMap. |
| Obter rotas próximas        | Reutilizar     | **Justificativa:** Serviços existentes já oferecem dados precisos de rotas. <br> **Método:** Integrar com APIs como Google Maps ou Strava. |





