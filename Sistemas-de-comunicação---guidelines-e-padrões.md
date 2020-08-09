_esta página está em constante construção e qualquer aspecto do sistema pode ser discutido e alterado._

### ⚠IMPORTANTE⚠
### Para que seja possível construirmos nossos conteúdos crossover com o [Launcher] será necessário que TODOS OS PROJETOS implementem TODOS OS SISTEMAS DESCRITOS A SEGUIR, seguindo os padrões e guidelines aqui descritos.


***


# GLD - Game Listening Directory

O sistema de GLDs permitirá que o [Launcher] saiba quando e qual jogo está aberto, evitando problemas de autoridade com saves e possibilitando o controle condicional da janela do [Launcher] com base nesses fatores, dentre outras funções relevantes para o nosso metagame (O Sebo do Entremundo).

## Funcionamento

Utilizaremos o caminho padrão para dados de aplicações no Windows `%appdata%` para realizar nossas comunicações por meio do [Launcher], que em sua inicialização, checa o caminho `%appdata%/PotiPack/GLD`, criando os diretórios caso não existam. 

A frequência de checagem dos GLDs pelo [Launcher] é de uma vez a cada 3 segundos, ou seja, 0.75Hz. _(Valor não é final)_
 
## Implementação

Para implementar o sistema no seu projeto, siga os seguintes passos: 

### Passo 1 - Inicialização



`%appdata%/PotiPack/CHAVE/`



