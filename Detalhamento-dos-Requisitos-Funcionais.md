## Diagrama de Casos de Uso (Diagrama de Contexto)

## Descrição em Alto Nível dos Casos de Uso

| #| Código e Nome | Descrição |
| --- | --- | --- |
| 1 | CSU01 - Jogar e Revisar | Um estudante abre o app, inicia o jogo e revisa sua pontuação. |
| 2 | CSU02 - Cadastrar | Um estudante cadastra um conta no app. |
| 3 | CSU03 - Alterar os Dados | Um estudante altera seus dados da sua conta. |
| 4 | CSU04 - Gerenciar Amizades | Um estudante realiza pedidos ou cancela amizades com outros estudantes cadastrados. |
| 5 | CSU05 - Jogar o modo Versus | Um estudante convida um amigo a jogar contra ela a um mesmo modo de jogo. |
| 6 | CSU06 - Olhar o Ranking | Um estudante tem acesso a um ranking global e de amizades baseado na sua precisão de acertos. |

## Detalhamento Essencial do Caso de uso <Jogar e Revisar>

> Precondições: O estudante deve estar autenticado a uma conta.

> Fluxo normal:
> 1. O estudante escolhe um dos modos de jogo disponíveis;
> 2. O estudante joga escolhendo as respostas da questões que foi dadas a ele;
> 3. O estudante termina e vê a revisão das suas escolhas;
> 4. O estudante retorna a tela principal;

> Extensões:
> 1. a Caso o estudante escolhe um modo de jogo que precise de configurações dele, ele escolhe-as pela sua preferência;
> 1. b O estudante não escolhe um jogo disponível;
> 2. a O estudante sai do questionário e fica salvo no dispositivo as questões marcadas para quando ele voltar;
> 4. a O estudante sai e não vê a revisão;

## Detalhamento Essencial do Caso de uso <Jogar e Revisar>

> Precondições: O estudante deve estar autenticado a uma conta.

> Fluxo normal:
> 1. O estudante escolhe um dos modos de jogo disponíveis;
> 2. O estudante joga escolhendo as respostas da questões que foi dadas a ele;
> 3. O estudante termina e vê a revisão das suas escolhas;
> 4. O estudante retorna a tela principal;

> Extensões:
> 1. a Caso o estudante escolhe um modo de jogo que precise de configurações dele, ele escolhe-as pela sua preferência;
> 1. b O estudante não escolhe um jogo disponível;
> 2. a O estudante sai do questionário e fica salvo no dispositivo as questões marcadas para quando ele voltar;
> 4. a O estudante sai e não vê a revisão;

## Detalhamento Essencial do Caso de uso <Cadastrar>

> Precondições: Nenhuma.

> Fluxo normal:
> 1. Ao entrar pela primeira vez, o Estudante escolhe criar conta;
> 2. O estudante informa os dados da nova conta, como email, senha, foto de perfil e nome;
> 3. O sistema autentica o estudante;
> 4. O estudante é redirecionado para tela principal;

> Extensões:
> 1. a Se o Estudante já possuir um conta, ele poderá apenas realizar o login;
> 3. a Se o email já estiver associado a outra conta, pedir outro email;
> 3. b Se a senha não seguir o padrão exigido pelo aplicativo, pedir nova senha;
> 3. c Se o nome de usuário já existir, pedir novo nome de usuário;

## Detalhamento Essencial do Caso de uso <Alterar os Dados>

> Precondições: O estudante deve estar autenticado a uma conta.

> Fluxo normal:
> 1. O Estudante entra na tela de alterar os seus dados;
> 2. O Estudante edita o dado que deseja;
> 3. O Estudante informa a sua senha;
> 4. O Sistema autentica a senha do Estudante;
> 5. O Sistema informa que as modificações foram salvas;

> Extensões:
> 2. a Se o Estudante quiser alterar o seu e-mail, ele deve confirmá-lo antes de salvar;
> 2. b Se o Estudante quiser alterar a foto de seu perfil, ele deve realizar o upload da foto na tela de alterar os dados;
> 4. a Se a senha informada é incorreta, os dados modificados não são salvos e o Estudante deve fornecer a sua senha novamente;

## Detalhamento Essencial do Caso de uso <Gerenciar Amizades>

> Precondições: O estudante deve estar autenticado a uma conta.

> Fluxo normal:
> 1. O Estudante entra na tela de amizades;
> 2. O Estudante envia um pedido de amizade;
> 3. O outro Estudante aceita o pedido de amizade;

> Extensões:
> 2. a O Estudante poderá aceitar pedido feitos a ele;
> 2. b O Estudante poderá recusar pedido feitos a ele;
> 3. a O outro Estudante poderá recusar o pedido; 

## Detalhamento Essencial do Caso de uso <Jogar o modo Versus>

> Precondições: O estudante deve estar autenticado a uma conta.

> Fluxo normal:
> 1. O Estudante escolhe o modo de jogo Versus;
> 2. O Estudante cria uma sala do jogo e envia um pedido chamando o amigo para jogar contra;
> 3. O Amigo aceita o pedido e entra na sala.
> 4. O Estudante pode iniciar o jogo escolhendo as configurações desejada;
> 5. Os dois respondem o questionário;
> 6. Quando os dois finalizarem, os resultados são mostrados e é revelado quem ganhou;
> 7. Depois de terminado é possível fazer uma revanche ou sair do modo de jogo;

> Extensões:
> 4. a Há a opção de transferir a posse de dono da sala para o amigo;
> 4. b O modo só será iniciado se os dois estiverem prontos;
> 6. a O modo versus só terminará caso os dois finalizem a prova ou, se houver, o tempo limite for excedido;
> 7. a Caso o estudante dono da sala saia da mesma, a posse é transferida para quem permanecer na sala;

## Detalhamento Essencial do Caso de uso <Olhar o Ranking>

> Precondições: O estudante deve estar autenticado a uma conta.

> Fluxo normal:
> 1. O Estudante entra na tela de ranking;
> 2. O Estudante olha o ranking de amizades;
> 3. O Estudante troca de ranking e vê o global.

> Extensões:
> 2. a Se o Estudante não tiver amigos, ele verá no Rank de Amizades apenas o nome dele;