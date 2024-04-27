# Estimativa baseada em Pontos de UC

| UC                   | Tipo de interação | Regras de negócio | Entidades | Tipo de manipulação | Total PNAS | PA  | DA  | PUC  |
|----------------------|-------------------|-------------------|-----------|---------------------|------------|-----|-----|------|
| UC1: Criar grupo     | 5                 | 3                 | 2         | 5                   | 15         | 15  | 23  | 9,58 |
| UC2: Pesquisar grupo | 3                 | 3                 | 2         | 1                   | 9          | 9   | 23  | 5,75 |
| UC3: Solicitar entrada | 3               | 3                 | 2         | 2                   | 10         | 10  | 23  | 6,39 |
| UC4: Confirmar presença | 3               | 3                 | 3         | 3                   | 12         | 12  | 23  | 7,67 |
| Total                | 14                | 12                | 9         | 11                  | 46         | 46  | 23  | 29,39|


## Legendas dos Itens:

- **UC1: Criar grupo**
  - **Tipo de interação**: Outro sistema acessado interagindo através da rede. (TCP/IP) e um usuário interagindo através de interface gráfica.
  - **Regras de negócio**: Mais de três.
  - **Entidades**: Grupo, Ciclista, Informações do passeio
  - **Tipo de manipulação**: Criar, Atualizar

- **UC2: Pesquisar grupo**
  - **Tipo de interação**: Um usuário interagindo através de interface gráfica.
  - **Regras de negócio**: Mais de três.
  - **Entidades**: Grupo, Ciclista, Informações do grupo
  - **Tipo de manipulação**: Ler, Excluir

- **UC3: Solicitar entrada**
  - **Tipo de interação**: Um usuário interagindo através de interface gráfica.
  - **Regras de negócio**: Mais de três.
  - **Entidades**: Ciclista, Perfil
  - **Tipo de manipulação**: Criar

- **UC4: Confirmar presença**
  - **Tipo de interação**: Um usuário interagindo através de interface gráfica.
  - **Regras de negócio**: Mais de três.
  - **Entidades**: Ciclista, Notificação, Informações do passeio, Lista de confirmados
  - **Tipo de manipulação**: Atualizar

## Estimar esforço, prazo e custo:

- Pontos por UC: 29,39
- A produtividade média da minha equipe: 20 horas por PUC
- Equipe de 3 pessoas: Yuri, Filipe, Lucas
- Jornada de 8 horas diárias
- Valor por hora de trabalho: R$70,00 por hora por pessoa

**Esforço: 29,39 pontos X 20 horas = 587,8 horas**

**Prazo: 587,8 horas / (3 pessoas X 8 horas) = 24,49 (25 dias)**

- Salario equipe: R$70,00 por pessoa
- Jornada: 8 horas por dia
- Prazo de entrega: 25 dias

 **Custo total: (3 pessoas X R$70,00) X 8 horas X 25 dias  = R$42.000,00**

## Distribuir esforço de acordo com a complexidade:

|CASOS DE USO             | PUC  | % PARTICIPAÇÃO |
|-------------------------|------|----------------|
|UC1: Criar grupo         | 9,58 | 32.55%         |
|UC2: Pesquisar grupo     | 5,75 | 19.57%         |
|UC3: Solicitar entrada   | 6,39 | 21.73%         |
|UC4: Confirmar presença  | 7,67 | 26.15%         |
| total PUC               | 29,39| 100%           |

## Distribuir esforço de acordo com a complexidade:

|CASOS DE USO             | % PARTICIPAÇÃO | Dias |
|-------------------------|----------------|------|
|UC1: Criar grupo         | 32.55%         |  8   |
|UC2: Pesquisar grupo     | 19.57%         |  5   |
|UC3: Solicitar entrada   | 21.73%         |  6   |
|UC4: Confirmar presença  | 26.15%         |  6   |
| total PUC               | 100%           | 25   |
