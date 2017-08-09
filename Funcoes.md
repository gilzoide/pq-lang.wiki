Funções
=======
_Pq_ é uma linguagem funcional, e há várias formas que essas funções podem
tomar. Os seguintes tipos de função podem ser usados em _pq_:


Funções do PQ
-------------
Funções definidas em código _pq_, com tipagem estática opcional.
São compiladas usando _LLVM_ e estarão no código objeto final. Se não houver
anotação de tipo, a função será instanciada para cada tipo que precisar, a la
_C++ templates_. Podem receber argumentos variáveis por `va_args`.


Macros do PQ
------------
Como um bom _Lisp_, _pq_ terá macros, que são funções que recebem símbolos e
constroem novas funções retornando uma lista de símbolos. São executadas em
tempo de compilação/interpretação, e podem utilizar quaisquer funções ou macros
que precisar para isso. Podem receber argumentos variáveis em uma lista dinâmica.


Tipos do PQ
-----------
Tipos em _pq_ podem ser usados como função para converter um valor para esse
tipo. É útil para inicialização de _structs_, para que estas não
sejam confundidas com uma tupla com os mesmos campos, por exemplo.
São executadas em tempo de compilação/interpretação.


Funções nativas
---------------
Funções já compiladas pra código de máquina nativo.
Precisam ter a tipagem definida pelo programador antes de poderem ser usadas
(código objeto não sabe quem é que tipo), e é necessária _linkagem_ com a
biblioteca utilizada.


Funções _LLVM_
--------------
Funções definidas em módulos do _LLVM IR_, tanto textual (arquivos `.ll`) quanto
_bitcode_ (arquivos `.bc`). A tipagem já é garantida, e otimizações podem ser
executadas em tempo de _linkagem_. É bacana que dá pra compilar códigos de outras
linguagens (tipo _C_ com _clang_) e usar diretão no _pq_.


Funções de interpretador
------------------------
Funções definidas em código _C_ que recebe informações sobre o contexto de
interpretação. Podem ser usadas pros mais diversos propósitos, um importante sendo
o gerenciamento de escopos(`let`, `var`, `set`, `import`...).


Macros _LLVM_
-------------
Funções em _C_ que, além das informações sobre o contexto de interpretação,
recebem um `LLVMBuilder` já posicionado corretamente e a lista de argumentos
passados e realizam geração de código _LLVM_ interno à função que a chama,
utilizadas para construções básicas como `if` e `while`, por exemplo.

Note que isso torna _pq_ uma linguagem independente de palavras reservadas,
simplificando a gramática e possibilitando uma infinidade de construções
interessantes através da metaprogramação, além de permitir _sandboxing_ em
diversos níveis.