# UC-01 - Chamar elevador
| **Identificação** | UC-01 – Chamar elevador |
|-------------------|-------------------------|
| **Atores**        | Usuário                 |
| **Pré-condição**  | A porta do elevador deste andar deve estar fechada |
| **Pós-condição**  | Usuário está dentro do elevador e tem acesso a botoeira dos andares |
| **Fluxo principal** | 1. Usuário aperta o botão de chamar os elevadores. <br> 2. O sistema locomove o elevador mais próximo até o andar onde foi selecionado. [FS01] [FS02] <br> 3. O sistema abre a porta do elevador. <br> 4. Usuário entra no elevador. |
| **Fluxo secundário [FS01]** | 1. Caso esteja com a porta aberta e/ou obstruída, o sistema aguarda seu fechamento para começar a locomover o elevador. |
| **Fluxo secundário [FS02]** | 1. Caso o elevador mais próximo esteja se afastando do andar onde foi chamado, o sistema chamará outro elevador próximo. |
