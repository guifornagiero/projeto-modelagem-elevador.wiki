# UC-01 - Chamar elevador
| **Identificação** | UC-01 – Chamar elevador |
|-------------------|-------------------------|
| **Atores**        | Usuário                 |
| **Pré-condição**  | A porta do elevador deste andar deve estar fechada |
| **Pós-condição**  | Usuário está dentro do elevador e tem acesso a botoeira dos andares |
| **Fluxo principal** | 1. Usuário aperta o botão de chamar os elevadores. <br> 2. O sistema locomove o elevador mais próximo até o andar onde foi selecionado. [FS01] [FS02] <br> 3. O sistema abre a porta do elevador. <br> 4. Usuário entra no elevador. |
| **Fluxo secundário [FS01]** | 1. Caso esteja com a porta aberta e/ou obstruída, o sistema aguarda seu fechamento para começar a locomover o elevador. |
| **Fluxo secundário [FS02]** | 1. Caso o elevador mais próximo esteja se afastando do andar onde foi chamado, o sistema chamará outro elevador próximo. |

# UC-05 – Parar Elevador

| **Identificação**       | UC-05 – Parar Elevador                                         |
|-------------------------|---------------------------------------------------------------|
| **Atores**              | Usuário Master                                                |
| **Pré-condição**        | Elevador estar ligado e funcionando normalmente               |
| **Pós-condição**        | Elevador para de acordo com a vontade do Master               |
| **Fluxo principal**     | 1. Master dá o comando para o elevador parar. <br> 2. O sistema lança um aviso sonoro dentro do elevador. <br> 3. O sistema para o elevador, independentemente do andar que estiver e se estiver em movimento. <br> 4. O elevador só volta a funcionar com o comando do Master. |
| **Fluxo secundário [FS01]** | 1. Caso haja falha no sistema de comunicação, o elevador pode não parar, e um aviso de erro será exibido. |
| **Fluxo secundário [FS02]** | 1. Caso o elevador esteja em movimento e a parada não seja segura, o sistema ativará um procedimento de segurança, como a desaceleração gradual ou travamento no andar mais próximo. |

