# UC-01 - Chamar elevador
| **Identificação** | UC-01 – Chamar elevador |
|-------------------|-------------------------|
| **Atores**        | Usuário                 |
| **Pré-condição**  | A porta do elevador deste andar deve estar fechada |
| **Pós-condição**  | Usuário está dentro do elevador e tem acesso a botoeira dos andares |
| **Fluxo principal** | 1. Usuário aperta o botão de chamar os elevadores. <br> 2. O sistema armazena um log da chamada de elevador para o andar X. <br> 3. O sistema locomove o elevador mais próximo até o andar onde foi selecionado. [FS01] [FS02] <br> 4. O sistema abre a porta do elevador. <br> 5. Usuário entra no elevador. |
| **Fluxo secundário [FS01]** | 1. Caso esteja com a porta aberta e/ou obstruída, o sistema aguarda seu fechamento para começar a locomover o elevador. |
| **Fluxo secundário [FS02]** | 1. Caso o elevador mais próximo esteja se afastando do andar onde foi chamado, o sistema chamará outro elevador próximo. |

# UC-02 - Selecionar andar
| **Identificação**             | **UC-2 – Selecionar andar**                                                                 |
|-----------------------|-------------------------------------------------------------------------------|
| **Atores**             | Usuário, Câmera, Sensor de Peso                                               |
| **Pré-condição**       | Elevador ter sido chamado e usuário estar dentro do elevador                  |
| **Pós-condição**       | Usuário estará no andar selecionado                                          |
| **Fluxo principal**    | 1. Ao entrar no elevador, o sistema exibe o andar atual e os andares onde o elevador vai parar no display interno. <br> 2. Usuário seleciona o andar escolhido na botoeira. [FS01] <br> 3. O sensor de peso executa o caso de uso UC-07. <br> 4. O sistema armazena um log da seleção de andar X. <br> 5. O elevador fecha a porta. <br> 6. O elevador inicia seu movimento até o andar selecionado. [FS02] <br> 7. O elevador chega ao seu destino e abre a porta por alguns segundos. <br> 8. O elevador fecha a porta. |
| **Fluxo secundário [FS01]** | Caso o andar escolhido seja classificado como VIP, a câmera executa o caso de uso UC-08. |
| **Fluxo secundário [FS02]** | Caso o andar escolhido esteja no fluxo contrário do atual movimento do elevador, ele terminará de atender a fila de requisições antes de atender a escolha atual. |

# UC-03 - Acionar Emergência

| Identificação       | UC-03 – Acionar Emergência                                                |
|---------------------|---------------------------------------------------------------------------|
| Atores              | Usuário, Sensor de Peso, Usuário Master                                   |
| Pré-Condição        | O usuário estar dentro do elevador                                       |
| Pós-Condição        | O elevador ficará parado até que seja destravado pelo Usuário master      |
| **Fluxo Principal** | 1. Usuário pressiona o botão de emergência <br> 2. O sistema leva o elevador ao andar mais próximo abaixo do andar que ele está. <br> 3. O sistema abre as portas do elevador.<br> 4. O elevador se mantém aberto enquanto o sensor de peso não estar marcando zero<br>5. O sensor de peso informa ao sistema do elevador que o elevador está vazio<br>6. O sistema fecha as portas do elevador<br> 7. O sistema grava um log que o elevador teve uma situação de emergência <br> 8. O sistema mantém o elevador parado até ser destravado pelo usuário master |

# UC-04 – Definir andar VIP

| Identificação       | UC-04 – Definir andar VIP                                                  |
|---------------------|---------------------------------------------------------------------------|
| Atores              | Usuário Master                                                           |
| Pré-Condição        | O usuário master estar logado                                            |
| Pós-Condição        | O sistema guarda os andares que estão marcados como VIP                  |
| **Fluxo Principal** | 1. O usuário master seleciona o hotel que deseja definir os andares VIP<br> 2. O usuário master define o/os andares VIP<br> 3. O usuário master clica em salvar<br> 4. O sistema guarda os andares VIP desse hotel<br> 5. O sistema registra um log que os andares foram definidos como VIP para o hotel selecionado |


# UC-05 – Parar Elevador

| **Identificação**       | UC-05 – Parar Elevador                                         |
|-------------------------|---------------------------------------------------------------|
| **Atores**              | Usuário Master                                                |
| **Pré-condição**        | Elevador estar ligado e funcionando normalmente e usuário master estar logado           |
| **Pós-condição**        | Elevador para de acordo com a vontade do Master               |
| **Fluxo principal**     | 1. Master escolhe o hotel e elevador que deseja parar.<br> 2. Master da o comando para o elevador parar. <br> 3. O sistema lança um aviso sonoro dentro do elevador. <br> 4. O sistema para o elevador, independentemente do andar que estiver e se estiver em movimento. <br> 5. O elevador só volta a funcionar com o comando do Master. <br> 6. O sistema armazena um log da função executada.|

# UC-06 – Acionar Protocolo de Incêndio

| **Identificação**       | UC-06 – Acionar Protocolo de Incêndio                            |
|-------------------------|------------------------------------------------------------------|
| **Atores**              | Sensor de incêndio                                              |
| **Pré-condição**        | Sensor de incêndio detectar fumaça ou acionarem o alarme de incêndio |
| **Pós-condição**        | Elevador vai para o térreo, abre as portas até todas as pessoas saírem e aciona os bombeiros |
| **Fluxo principal**     | 1. O sensor de incêndio detecta fumaça. [FS01] <br> 2. O sensor emite um alarme sonoro dentro do elevador. <br> 3. O elevador vai para o térreo. <br> 4. O elevador abre as portas, até que todas as pessoas evacuem. <br> 5. O sistema manda um alerta para os bombeiros. <br> 6. O sistema armazena um log da função executada.|
| **Fluxo secundário [FS01]** | 1. O alarme de incêndio foi acionado por alguma pessoa. |


# UC-07 - Pesar Carga

| **Identificação**  | UC-07 – Pesar Carga |
|--------------------|------------------------------------|
| **Atores**         | Sensor de Peso            |
| **Pré-condição**   | Ter um usuário no elevador        |
| **Pós-condição**   | O elevador estará liberado ou bloqueado para uso, dependendo do peso detectado. |
| **Fluxo principal**| 1. O sensor calcula o peso total que está sobre o elevador. <br> 2. Caso o peso não exceda o limite de peso, o sistema do elevador continua a operação normalmente.[FS01] |
| **Fluxo secundário [FS01]** | 1. Caso o limite de peso seja excedido, o sensor comunica o sistema do elevador. <br> 2. O sistema emite um alerta visual impossibilitando o elevador de ser usado. <br> 3. O sistema armazena um log da função executada. |

# UC-08 - Reconhecer VIP

| **Identificação**  | UC-08 – Reconhecer VIP |
|--------------------|------------------------|
| **Atores**         | Câmera        |
| **Pré-condição**   | Ter um usuário VIP no elevador |
| **Pós-condição**   | O elevador conduz o usuário ao andar VIP |
| **Fluxo principal**| 1. O usuário seleciona o andar VIP desejado. <br> 2. A câmera do elevador é ativada. <br> 3. A câmera solicita ao usuário que se aproxime para realizar o reconhecimento. <br> 4. O sistema verifica se as informações do usuário estão na base de dados. <br> 5. O sistema confirma que o usuário está registrado e permite que ele prossiga. <br> 6. O usuário é conduzido até o andar desejado.[FS01] |
| **Fluxo secundário [FS01]** | 1. Caso o usuário não seja VIP, o sistema emite um alerta visual informando que o acesso foi negado. <br> 2. O sistema armazena um log da função executada. |


