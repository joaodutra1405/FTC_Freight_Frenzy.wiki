**Princípios básicos do Java:**
- // ou /* */ significa comentário, ou seja, texto no programa que não alteram em nada o código.
- O Java funciona por CLASSES, elementos que representam algo. Neste código, a classe principal é definida na linha 64 como uma _public class_ e começa a ser utilizada na linha 65, onde todas as informações seguintes pertencem a classe Opmode_inicial.
    - _extends_ é quando uma classe "puxa" dados de outra, desde que esses dados não sejam privados.
    - Uma classe ser privada ou publica significa se os membros da classe definidos podem ou não ser acessados ou usados por outra classe.
- Da linha 30 até a 48, são importados dados de outros arquivos que já são fornecidos pela FTC, facilitando o nosso serviço.
- TODA DECLARAÇÃO ACABA EM **;** , NÃO SE ESQUEÇAM (exceto quando é um início de uma classe).
- Telemetria (no código, _telemetry_) é a interface que aparece na Driver Station, onde aparecem os dados que nós queremos saber.

**Declaração de Variáveis**
- Existem diversos "tipos" de variáveis. Algumas delas:
  - int -> Valores inteiros;
  - double -> Valores "com vírgula";
  - boolean -> A variável só pode ser verdadeira ou falsa (true ou false).
- Das linhas 71 a 100, os motores, servos e informações relevantes são definidos.
- Quando as variáveis definidas são motores, eles normalmente são definidos como _DcMotorEx_, e o seu valor é _null_ porque não vai ser atribuido nenhum valor ao motor, mas a sua velocidade, posição, etc.
  - Diversos recursos que utilizamos neste código, como as definições dos motores, são provenientes dos arquivos importados, não estando presente no Java padrão.

**Hardware Map e Motores**
- Na linha 101, o _@Override_ é uma forma de garantir que não será criado um novo método, pois caso seja, o código vai dar erro.
  - MÉTODO é uma coleção de códigos para realizar uma tarefa específica, e divesos deles são usados durante todo o código.
- Na linha 102, o método _runOpMode_ é declarado, onde todo o código vai acontecer de fato.
- A telemetria é reiniciada toda vez que o código é iniciado graças as linhas 104 a 106.
- No Hardware Map, quando vamos definir um motor, nós digitamos o seu nome no código, declaramos que ele pertence a _DcMotorEx.class_ e escrevemos o nome que vai aparecer na configuração feita no HUB.
  - Além disso, nós definimos o MODO como os motores vão atuar. Para os motores das rodas, por exemplo, eles utilizam o encoder para saber as suas posições.
- Ainda, nós definimos a velocidade dos motores do cotovelo e do ombro nesta parte do código, junto com o PID e o seu modo de atuação (se movimentar para posições determinadas).
- Após as linhas 166 e 167, o código se inicia, sendo que a partir de agora, ocorrerá comandos para o robô, e não informações para ele entender os comandos, como foi até agora.

**OpMode de Fato**
- O PosX, Pos Y e phi são as posições inicias do braço.
- No Java, existe a função _if_, que testa uma condição e executa o código se aquilo for verdadeiro. A função _else_ ocorre após o _if_ e significa "senão", ou seja, se a condição não for verdadeira, esta função é executada.
  - Das linhas 178 a 185, o que o código diz é: Se o botão X do controle 1 estiver pressionado, a velocidade do motor do carrossel será de 2800. Se esta condição não for verdadeira, o código vai analisar se o botão B está pressionado. Se sim, a velocidade do motor será de -2800. Se não, a velocidade do motor será 0.
- 

**Telemetria**