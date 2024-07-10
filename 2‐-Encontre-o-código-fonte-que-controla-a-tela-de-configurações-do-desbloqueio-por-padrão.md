### Explique como você descobriu os dois métodos.

Usando a query `"Choose a new screen lock" file:values/strings.xml`, encontramos a string
```xml
<string name="lock_settings_picker_update_lock_title">Choose a new screen lock</string>
```
no arquivo `packages/apps/Settings/res/values/strings.xml` linha 1591.

Utilizando essa tag encontrada em uma nova query `"lock_settings_picker_update_lock_title" file:.java` encontramos o arquivo `packages/apps/Settings/src/com/android/settings/password/ChooseLockGeneric.java`.

### Descreva qual é a função que faz a troca de activities

O método responsável pela troca de activities é o

```java
private Intent getIntentForUnlockMethod(int quality) {
    Intent intent = null;
    if (quality >= DevicePolicyManager.PASSWORD_QUALITY_MANAGED) {
        intent = getLockManagedPasswordIntent(mUserPassword);
    } else if (quality >= DevicePolicyManager.PASSWORD_QUALITY_NUMERIC) {
        intent = getLockPasswordIntent(quality);
    } else if (quality == DevicePolicyManager.PASSWORD_QUALITY_SOMETHING) {
        intent = getLockPatternIntent();
    }
    return intent;
}
```
definido na linha 862 do arquivo `packages/apps/Settings/src/com/android/settings/password/ChooseLockGeneric.java`.
Esse método utiliza um valor de quality para decidir qual activity será utilizada para a tela de desbloqueio.
O valor de quality é calculado a partir das opções de lockscreen definidos pelo usuário.

### Mostre um print e uma breve descrição da classe que controla a tela de configurações do método de desbloqueio padrão

A classe responsável pelo controle das telas de desbloqueio é a `packages/apps/Settings/src/com/android/settings/password/ChooseLockGeneric.java` e o principal objetivo dessa classe é definir qual activity será utilizada na tela de desbloqueio considerando várias condições como quais métodos de lockscreen o usuário cadastrou atualmente no sistema.

![image](https://github.com/erlonbie/Hands-On-Android/assets/57808599/2cccc398-045e-4ee2-98d0-e5d90785a10a)

### Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)

Autores: Andre e Erlon.

Andre: Criação de queries para encontrar a classe ChooseLockGeneric.java, escrita do relatório

Erlon: Revisão da classe ChooseLockGeneric.java, visando encontrar os métodos responsaveis pelo controle de activities.
