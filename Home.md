**Princípios básicos do Java:**
- // ou /* */ significa comentário, ou seja, texto no programa que não alteram em nada o código.
- O Java funciona por CLASSES, elementos que representam algo. Neste código, a classe principal é definida na linha 64 como uma _public class_ e começa a ser utilizada na linha 65, onde todas as informações seguintes pertencem a classe Opmode_inicial.
    - _extends_ é quando uma classe "puxa" dados de outra, desde que esses dados não sejam privados.
    - Uma classe ser privada ou publica significa se os membros da classe definidos podem ou não ser acessados ou usados por outra classe.
- Da linha 30 até a 48, são importados dados de outros arquivos que já são fornecidos pela FTC, facilitando o nosso serviço.
- TODA DECLARAÇÃO ACABA EM **;**, NÃO SE ESQUEÇAM (exceto quando é um início de uma classe).
- Telemetria (no código, _telemetry_) é a interface que aparece na Driver Station, onde aparecem os dados que nós queremos saber.

**Declaração de Variáveis**
- Existem diversos "tipos" de variáveis. Algumas delas:
  - int -> Valores inteiros;
  - double -> Valores "com vírgula";
  - boolean -> A variável só pode ser verdadeira ou falsa (true ou false).
- Das linhas 71 a 100, os motores, servos e informações relevantes são definidos.
- Quando as variáveis definidas são motores, eles normalmente são definidos como _DcMotorEx_, e o seu valor é _null_ porque não vai ser atribuido nenhum valor ao motor, mas a sua velocidade, posição, etc.
