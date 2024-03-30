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


***


## Pesquisar grupo
![Pesquisa grupo](https://github.com/yuripopic/Cycling_Match/assets/88105038/cecd2b4a-a662-496a-8639-4be99ea5e597)

### Detalhamento de Tarefas


***


## Solicitar entrada
![Solicita entrada](https://github.com/yuripopic/Cycling_Match/assets/88105038/c40e8f68-5667-4d6a-93f2-3a9bbe9ce9be)


### Detalhamento de Tarefas

***


## Confirmar presença
![Confirmar Presença](https://github.com/yuripopic/Cycling_Match/assets/88105038/f551d510-ac1a-43e1-b608-66791fddd723)

### Detalhamento de Tarefas


***


# Especificação de Casos de Uso

![Casos de uso](https://github.com/yuripopic/Cycling_Match/assets/88105038/e7ba6dd3-4048-4ddf-b9af-75da4595251b)

## Criar Grupo

### Função:
Permite aos organizadores criarem um novo passeio de bicicleta e definir os detalhes relevantes, como localização, data, hora e descrição.

### Atores:
Organizador registrado no aplicativo.

### Prioridade:
Alta prioridade, pois é uma funcionalidade central do aplicativo.

### Pré-condições:

O Organizador deve estar logado na sua conta do Bycling Match.
O aplicativo deve ter acesso à localização do Organizador (se necessário para definir a rota do passeio).

### Fluxo Principal:

* O organizador acessa a seção "Criar Passeio" no menu principal do aplicativo.
* O aplicativo exibe um formulário para inserção dos detalhes do passeio, como título, descrição, localização, data e hora.
* O Organizador preenche os campos do formulário.
* O Organizador confirma os detalhes e seleciona a opção para criar o passeio.
* O aplicativo salva as informações do passeio no banco de dados.

### Pós-condições:
Um novo passeio de bicicleta é criado e exibido na lista de passeios disponíveis para os usuários se inscreverem.

## Pesquisar grupo
### Função:
Permite aos ciclistas pesquisar por grupos de passeio de bicicleta com base em critérios específicos, como localização, data, nível de dificuldade, ou interesses compartilhados.

### Atores:
Ciclista registrado no aplicativo.

### Prioridade:
Alta prioridade, pois é uma funcionalidade essencial para conectar os ciclistas com grupos de passeio relevantes.

### Pré-condições:

O ciclista deve estar logado na sua conta do Bycling Match.

### Fluxo Principal:

* O ciclista acessa a seção "Pesquisar Grupos" no menu principal do aplicativo.
* O aplicativo exibe um formulário de pesquisa com campos para inserir critérios de busca, como localização, data, nível de dificuldade, ou interesses compartilhados.
* O ciclista preenche os campos de busca de acordo com suas preferências.
* O ciclista confirma os critérios de busca e seleciona a opção para iniciar a pesquisa.
* O aplicativo retorna uma lista de grupos de passeio de bicicleta que correspondem aos critérios de busca fornecidos.
* O ciclista examina os resultados da pesquisa e seleciona um grupo de interesse para ver mais detalhes.

### Pós-condições:
O ciclista pode visualizar os detalhes dos grupos de passeio de bicicleta encontrados e decidir se deseja se inscrever em algum deles.

## Solicitar entrada no grupo

### Função:
Permite aos ciclistas solicitar entrada em um passeio de bicicleta organizado por um grupo específico.

### Atores:
Ciclista registrado no aplicativo, Organizador do Grupo de Passeio.

### Prioridade:
Alta prioridade, pois é uma funcionalidade crucial para que os ciclistas possam participar dos passeios organizados pelos grupos.

### Pré-condições:

* O ciclista deve estar logado na sua conta do Bycling Match.
* O ciclista deve ter encontrado um grupo e um passeio de bicicleta de seu interesse.
### Fluxo Principal:

* O ciclista visualiza os detalhes do passeio de bicicleta desejado dentro do grupo.
* O aplicativo exibe uma opção para solicitar entrada no passeio.
* O ciclista seleciona a opção para solicitar entrada.
* O aplicativo envia a solicitação para o Organizador do Grupo de Passeio.
* O Organizador do Grupo de Passeio recebe a solicitação e pode revisá-la.
* O Organizador do Grupo de Passeio decide aprovar ou rejeitar a solicitação.
* Se a solicitação for aprovada, o ciclista recebe uma notificação confirmando sua entrada no passeio.
* Se a solicitação for rejeitada, o ciclista recebe uma notificação informando que sua solicitação foi negada.
### Pós-condições:

* Se a solicitação for aprovada, o ciclista está registrado para participar do passeio de bicicleta.
* Se a solicitação for rejeitada, o ciclista não está registrado para participar do passeio de bicicleta e pode procurar outros passeios disponíveis.

## Confirmar passeio/presença

### Função:
Permite ao Organizador do Grupo de Passeio confirmar a realização de um passeio planejado e aos ciclistas confirmarem suas presenças neste passeio.

### Atores:
Organizador do Grupo de Passeio, Ciclista registrado no aplicativo.

### Prioridade:
Alta prioridade, pois é essencial para garantir a organização e a participação adequada nos passeios de bicicleta.

### Pré-condições:

* O Organizador do Grupo de Passeio deve estar logado na sua conta do Bycling Match.
* Os ciclistas interessados devem ter solicitado entrada no passeio.
### Fluxo Principal: Organizador do Grupo de Passeio:

* O Organizador do Grupo de Passeio acessa a seção de gerenciamento de passeios.
* O aplicativo exibe uma lista dos passeios planejados pelo grupo, incluindo os que têm solicitações pendentes de confirmação.
* O Organizador do Grupo de Passeio seleciona o passeio desejado para confirmar.
* O Organizador do Grupo de Passeio revisa as solicitações pendentes de entrada no passeio.
* O Organizador do Grupo de Passeio aprova as solicitações apropriadas.
* O Organizador do Grupo de Passeio confirma a realização do passeio.
* O aplicativo notifica os ciclistas aprovados sobre a confirmação do passeio.
### Fluxo Principal: Ciclista:

* O ciclista recebe uma notificação informando que sua solicitação para participar de um passeio foi aprovada.
* O ciclista acessa a seção de passeios confirmados no aplicativo.
* O aplicativo exibe uma lista dos passeios de bicicleta confirmados em que o ciclista está inscrito.
* O ciclista seleciona o passeio desejado para confirmar sua presença.
* O ciclista confirma sua presença no passeio.
* O aplicativo registra a presença do ciclista no passeio confirmado.
### Pós-condições:

O passeio de bicicleta é confirmado pelo Organizador do Grupo de Passeio.
Os ciclistas confirmam suas presenças nos passeios de bicicleta confirmados.
