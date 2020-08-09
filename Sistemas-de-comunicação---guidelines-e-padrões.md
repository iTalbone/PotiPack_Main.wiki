_esta página está em constante construção e qualquer aspecto do sistema pode ser discutido e alterado._

### ⚠IMPORTANTE⚠
### Para que seja possível construirmos nossos conteúdos crossover com o [Launcher] será necessário que TODOS OS PROJETOS implementem TODOS OS SISTEMAS DESCRITOS A SEGUIR, seguindo os padrões e guidelines aqui descritos.


***


# GLD - Game Listening Directory

O sistema de GLDs permitirá que o [Launcher] saiba quando e qual jogo está aberto, evitando problemas de autoridade com saves e possibilitando o controle condicional da janela do [Launcher] com base nesses fatores, dentre outras funções relevantes para o nosso metagame (O Sebo do Entremundo).

## Funcionamento

Utilizaremos o caminho padrão para dados de aplicações no Windows `%appdata%` para realizar nossas comunicações por meio do [Launcher], que em sua inicialização, checa o caminho `%appdata%/PotiPack/GLD`, criando os diretórios caso não existam. 

A frequência de checagem dos GLDs pelo [Launcher] é de 0.33Hz - aproximadamente uma vez a cada 3 segundos. _(Valor não é final)_
 
## Implementação

Para implementar o sistema no seu projeto, siga os seguintes passos: 

### Passo 1 - Inicialização

Nas funções de inicialização cheque a existência do diretório `%appdata%/PotiPack/GLD/`. 

**Caso A: Diretório não existe**

Exiba uma mensagem de aviso ao usuário. A ausência do diretório pode significar que o jogo foi executado antes do launcher, ou que foi distribuído separadamente do pack, ou que o [Launcher] não tem autoridades de escrita e leitura no sistema do usuário, etc.

O conteúdo da mensagem é de critério de cada equipe, mas ela deve conter informações sobre a causa do erro (`A pasta %appdata%/PotiPack/GLD não foi encontrada`) e possíveis soluções (`Executar o jogo através do Launcher`).

**Caso B: Diretório existe**

Dentro do diretório `%appdata%/PotiPack/GLD` crie um arquivo vazio de nome 