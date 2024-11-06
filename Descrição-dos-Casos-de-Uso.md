# UC-01 - Chamar elevador
| **Identificação** | UC-01 – Chamar elevador |
|-------------------|-------------------------|
| **Atores**        | Usuário                 |
| **Pré-condição**  | A porta do elevador deste andar deve estar fechada |
| **Pós-condição**  | Usuário está dentro do elevador e tem acesso a botoeira dos andares |
| **Fluxo principal** | 1. Usuário aperta o botão de chamar os elevadores. <br> 2. O sistema locomove o elevador mais próximo até o andar onde foi selecionado. [FS01] [FS02] <br> 3. O sistema abre a porta do elevador. <br> 4. Usuário entra no elevador. |
| **Fluxo secundário [FS01]** | 1. Caso esteja com a porta aberta e/ou obstruída, o sistema aguarda seu fechamento para começar a locomover o elevador. |
| **Fluxo secundário [FS02]** | 1. Caso o elevador mais próximo esteja se afastando do andar onde foi chamado, o sistema chamará outro elevador próximo. |

# UC-03 - Acionar Emergência

| Identificação   | UC-03 – Acionar Emergência                                                                                                                                                 |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Atores**      | Usuário, Sensor de Peso, Usuário Master                                                                                                                                    |
| **Pré-Condição** | O usuário estar dentro do elevador                                                                                                                                        |
| **Pós-Condição** | O elevador ficará parado até que seja destravado pelo Usuário Master                                                                                                      |

| **Fluxo Principal** |                                                                                      |
|---------------------|--------------------------------------------------------------------------------------|
| 1.                  | Usuário pressiona o botão de emergência.                                             |
| 2.                  | O sistema leva o elevador ao andar mais próximo abaixo do andar que ele está.        |
| 3.                  | O sistema abre as portas do elevador.                                                |
| 4.                  | O elevador se mantém aberto enquanto o sensor de peso não estiver marcando zero.     |
| 5.                  | O sensor de peso informa ao sistema do elevador que o elevador está vazio.           |
| 6.                  | O sistema fecha as portas do elevador.                                               |
| 7.                  | O sistema mantém o elevador parado até ser destravado pelo Usuário Master.           |


# UC-05 – Parar Elevador

| **Identificação**       | UC-05 – Parar Elevador                                         |
|-------------------------|---------------------------------------------------------------|
| **Atores**              | Usuário Master                                                |
| **Pré-condição**        | Elevador estar ligado e funcionando normalmente               |
| **Pós-condição**        | Elevador para de acordo com a vontade do Master               |
| **Fluxo principal**     | 1. Master dá o comando para o elevador parar. <br> 2. O sistema lança um aviso sonoro dentro do elevador. <br> 3. O sistema para o elevador, independentemente do andar que estiver e se estiver em movimento. <br> 4. O elevador só volta a funcionar com o comando do Master. |

# UC-06 – Acionar Protocolo de Incêndio

| **Identificação**       | UC-06 – Acionar Protocolo de Incêndio                            |
|-------------------------|------------------------------------------------------------------|
| **Atores**              | Sensor de incêndio                                              |
| **Pré-condição**        | Sensor de incêndio detectar fumaça ou acionarem o alarme de incêndio |
| **Pós-condição**        | Elevador para no andar mais próximo, abre as portas até todas as pessoas saírem e aciona os bombeiros |
| **Fluxo principal**     | 1. O sensor de incêndio detecta fumaça. [FS01] <br> 2. O sensor emite um alarme sonoro dentro do elevador. <br> 3. O elevador para no andar mais próximo. <br> 4. O elevador abre as portas, até que todas as pessoas evacuem. <br> 5. O sistema manda um alerta para os bombeiros. |
| **Fluxo secundário [FS01]** | 1. O alarme de incêndio foi acionado por alguma pessoa. |


# UC-07 - Sensor de Peso no Elevador

| **Identificação**  | UC-02 – Sensor de Peso no Elevador |
|--------------------|------------------------------------|
| **Atores**         | Sensor de Peso, Usuário            |
| **Pré-condição**   | Ter um usuário no elevador        |
| **Pós-condição**   | O elevador estará liberado ou bloqueado para uso, dependendo do peso detectado. |
| **Fluxo principal**| 1. Os usuários entram no elevador. <br> 2. O sensor calcula o peso total que está sobre o elevador. <br> 3. Caso o peso não exceda o limite de peso, o sistema do elevador continua a operação normalmente. |
| **Fluxo secundário [FS01]** | 1. Caso o limite de peso seja excedido, o sensor comunica o sistema do elevador. <br> 2. O sistema emite um alerta visual impossibilitando o elevador de ser usado. |

