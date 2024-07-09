## Print da enum responsável pelas variações
### enumeração dos estados

A enumeração que define os vários estados durante a configuração do padrão de bloqueio está localizada no arquivo ChooseLockPattern.java. Esta enumeração é essencial para entender como o aplicativo diferencia as etapas do processo de configuração do padrão de bloqueio.

![Image](https://github.com/users/erlonbie/projects/4/assets/86542604/0b5eee2f-8cd8-4c62-a12c-5a8bfca1b82e)

Path: `packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java`

### Função de Transição de Estado

A função responsável por gerenciar as transições entre esses estados é a updateStage(Stage stage). Esta função atualiza as mensagens e botões de acordo com o estágio atual do processo de configuração do padrão de bloqueio.

![Image](https://github.com/users/erlonbie/projects/4/assets/86542604/7e33b10a-b3e1-4c47-bbff-9c384472acb4)

Path: `packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java`

## Maquina de estado

![image](https://github.com/erlonbie/Hands-On-Android/assets/86542604/a880f4f9-df2e-4e3c-a911-bd1658e8682c)


## Autores: 
Evandro Salvador: Identificou a enumeração dos estados, a função de transição, fez a máquina de estados e o relatorio.

Wadrian Araujo: Ajudou a entender o conceito de enumeração e verificou se função de transição estavá correta.