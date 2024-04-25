# Diagrama As Is

![as is](https://github.com/yuripopic/Cycling_Match/assets/88105038/90702213-db2b-45d9-8157-e5e9511e31ee)

## Melhorias

1. Otimização na introdução do ciclista à algum grupo;
2. Mostrar grupos com rotas perto do ciclista de acordo com sua localização;
3. Promover uma maior segurança.


***


# Diagrama To Be 
## Criar grupo
![Criar grupo](https://github.com/yuripopic/Cycling_Match/assets/88105038/f6f17f23-f275-4d94-9cff-3e44cca7e722)

### Detalhamento de Tarefas

<table>
  <thead>
    <tr>
      <th>Tarefa</th>
      <th>Nome</th>
      <th>Dados de Entrada</th>
      <th>Detalhamento</th>
      <th>Dados de Saída</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Criar grupo para ciclistas</td>
      <td>Login no CyclingMatch</td>
      <td>Organizador acessa a seção "Criar Passeio" no menu principal.</td>
      <td>Solicitação de acesso ao formulário para criar o grupo</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Preencher informações do passeio</td>
      <td>Sistema exibe um formulário para inserção dos detalhes do passeio</td>
      <td>O organizador preenche as informações do novo grupo (título, descrição, localização, data, hora)</td>
      <td>Formulário preenchido para verificação</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Verifica informações</td>
      <td>Detalhes do passeio (título, descrição, localização, data, hora)</td>
      <td>O sistema do CyclingMatch verifica as informações</td>
      <td>Confirmação de que o passeio foi criado com sucesso.</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Grupo criado</td>
      <td>Confirmação da criação do grupo de passeio</td>
      <td>O organizador recebe a confirmação da criação do grupo</td>
      <td>Grupo criado</td>
    </tr>
  </tbody>
</table>

***


## Pesquisar grupo
![Pesquisa grupo](https://github.com/yuripopic/Cycling_Match/assets/88105038/b8954e99-f4ce-4557-842f-a7f9b8e93d06)

### Detalhamento de Tarefas
<table>
  <tr>
    <th>Tarefa</th>
    <th>Nome</th>
    <th>Dados de Entrada</th>
    <th>Detalhamento</th>
    <th>Dados de Saída</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Pesquisar por grupos disponíveis</td>
    <td>Localização atual do ciclista</td>
    <td>O ciclista abre o aplicativo CyclingMatch e acessa a função de pesquisa de grupos disponíveis. O aplicativo utiliza a localização atual do ciclista para encontrar grupos de ciclistas nas proximidades.</td>
    <td>Lista de grupos disponíveis próximos à localização do ciclista.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Retornar grupos mais próximos ao ciclista</td>
    <td>Lista de grupos disponíveis, Localização atual do ciclista</td>
    <td>O CyclingMatch processa a lista de grupos disponíveis e a localização atual do ciclista para determinar os grupos mais próximos. Ele realiza cálculos de distância e classifica os grupos com base na proximidade.</td>
    <td>Lista de grupos classificados por proximidade ao ciclista.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Verificar informações dos grupos</td>
    <td>Lista de grupos classificados por proximidade ao ciclista</td>
    <td>O ciclista revisa as informações dos grupos, incluindo descrição, rota planejada, nível de dificuldade, horário de partida, número de membros, etc., para decidir qual grupo deseja se juntar.</td>
    <td>Informações detalhadas do grupo selecionado.</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Escolher grupo</td>
    <td>Informações detalhadas do grupo selecionado</td>
    <td>O ciclista seleciona um grupo específico com base nas informações fornecidas, indicando sua escolha de participação.</td>
    <td>Confirmação da escolha do grupo.</td>
  </tr>
</table>


***


## Solicitar entrada
![Solicita entrada](https://github.com/yuripopic/Cycling_Match/assets/88105038/c40e8f68-5667-4d6a-93f2-3a9bbe9ce9be)


### Detalhamento de Tarefas

<table>
  <tr>
    <th>Tarefa</th>
    <th>Nome da Tarefa</th>
    <th>Dados de Entrada</th>
    <th>Detalhamento</th>
    <th>Dados de Saída</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Solicita entrada</td>
    <td>Confirmação da escolha do grupo</td>
    <td>O ciclista solicita formalmente a entrada no grupo selecionado.</td>
    <td>Solicitação de entrada enviada ao organizador do grupo.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Solicita ao ciclista a verificação do perfil</td>
    <td>Solicitação de entrada do ciclista</td>
    <td>O CyclingMatch envia uma notificação ao ciclista solicitando a verificação do perfil antes de enviar a solicitação de entrada ao organizador do grupo.</td>
    <td>Notificação de verificação de perfil enviada ao ciclista.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Realiza verificação</td>
    <td>Notificação de verificação de perfil</td>
    <td>O ciclista realiza a verificação do perfil conforme solicitado pelo CyclingMatch.</td>
    <td>Verificação de perfil concluída.</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Recebe informações com a solicitação do ciclista</td>
    <td>Solicitação de entrada do ciclista</td>
    <td>O organizador do grupo recebe a solicitação de entrada do ciclista, juntamente com as informações de perfil verificadas.</td>
    <td>Notificação de solicitação de entrada recebida.</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Aprova entrada</td>
    <td>Notificação de solicitação de entrada recebida</td>
    <td>O organizador do grupo revisa a solicitação de entrada e decide aprovar ou rejeitar.</td>
    <td>Aprovação de entrada enviada ao ciclista.</td>
  </tr>
</table>



## Confirmar presença
![Confirmar Presença](https://github.com/yuripopic/Cycling_Match/assets/88105038/f551d510-ac1a-43e1-b608-66791fddd723)

### Detalhamento de Tarefas


<table>
  <tr>
    <th>Tarefa</th>
    <th>Nome da Tarefa</th>
    <th>Dados de Entrada</th>
    <th>Detalhamento</th>
    <th>Dados de Saída</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Confirmar o passeio</td>
    <td>Confirmação do passeio</td>
    <td>O organizador confirma que o passeio está ocorrendo.</td>
    <td>Confirmação do passeio registrada.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Notifica o ciclista</td>
    <td>Confirmação do passeio</td>
    <td>O CyclingMatch envia uma notificação ao ciclista informando sobre o passeio confirmado.</td>
    <td>Notificação enviada ao ciclista.</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Verifica informações do passeio</td>
    <td>Informações do passeio</td>
    <td>O ciclista verifica as informações detalhadas do passeio antes de confirmar a presença.</td>
    <td>Informações do passeio verificadas.</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Confirma a presença</td>
    <td>Informações do passeio</td>
    <td>O ciclista confirma sua presença no passeio.</td>
    <td>Presença confirmada pelo ciclista.</td>
  </tr>
  <tr>
    <td>5.1</td>
    <td>Presença não confirmada</td>
    <td>Informações do passeio</td>
    <td>O CyclingMatch remove o ciclista da lista de confirmados e encerra o fluxo.</td>
    <td>Ciclista removido da lista de confirmados.</td>
  </tr>
  <tr>
    <td>5.2</td>
    <td>Presença confirmada</td>
    <td>Informações do passeio</td>
    <td>O CyclingMatch inclui o ciclista na lista de confirmados.</td>
    <td>Ciclista incluído na lista de confirmados.</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Notifica o organizador</td>
    <td>Informações do passeio</td>
    <td>O CyclingMatch envia uma notificação ao organizador informando sobre a presença confirmada do ciclista.</td>
    <td>Notificação enviada ao organizador.</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Inclui na lista de confirmados</td>
    <td>Informações do passeio</td>
    <td>O CyclingMatch atualiza a lista de confirmados com a presença do ciclista.</td>
    <td>Ciclista incluído na lista de confirmados.</td>
  </tr>
  <tr>
    <td>8</td>
    <td>Realiza o passeio</td>
    <td>Informações do passeio</td>
    <td>O ciclista participa do passeio confirmado.</td>
    <td>Passeio realizado pelo ciclista.</td>
  </tr>
</table>



# Especificação de Casos de Uso

![Casos de uso](https://github.com/yuripopic/Cycling_Match/assets/88105038/73bb1a7c-7698-479a-a28f-38b1556e07fa)

# Especificações do Cycling Match

## Criar Grupo
- **Função:** Permite aos organizadores criar um novo passeio de bicicleta com detalhes como localização, data e hora.
- **Atores:** Organizador registrado no aplicativo.
- **Prioridade:** Alta prioridade.
- **Pré-condições:** Organizador logado na sua conta do Cycling Match.
- **Pós-condições:** Novo passeio é criado e exibido na lista.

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

## Pesquisar Grupo
- **Função:** Permite aos ciclistas encontrar grupos de passeio de bicicleta.
- **Atores:** Ciclista registrado no aplicativo.
- **Prioridade:** Alta prioridade.
- **Pré-condições:** Ciclista logado na sua conta do Cycling Match.
- **Pós-condições:** Ciclista pode visualizar detalhes dos grupos encontrados.
- **Fluxo Principal (Grupo escolhido):**
```
  1. Ciclista pesquisa por grupos disponíveis
  2 Sistema retorna grupos mais próximos do ciclista
  3. Ciclista verifica informações dos grupos
  4. Escolhe grupo
```
## Solicitar entrada no grupo
- **Função:** Permite aos ciclistas solicitar entrada em passeios de bicicleta.
- **Atores:** Ciclista, Organizador do Grupo de Passeio.
- **Prioridade:** Alta prioridade.
- **Pré-condições:** Ciclista logado, encontrou grupo e passeio de interesse.
- **Pós-condições:** Ciclista é registrado para o passeio se aprovado.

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

## Confirmar passeio/presença
- **Função:** Permite ao Organizador confirmar um passeio e aos ciclistas confirmarem presença.
- **Atores:** Organizador, Ciclista.
- **Prioridade:** Alta prioridade.
- **Pré-condições:** Organizador logado, ciclistas solicitaram entrada no passeio.
- **Pós-condições:** Passeio é confirmado e presença dos ciclistas registrada.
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

