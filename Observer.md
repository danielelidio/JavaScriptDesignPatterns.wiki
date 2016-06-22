# Descrição

O Padrão de Projeto Observer é um padrão de projeto comportamental que tem como objetivo fazer com que um objeto observe o comportamento e as ações de outro.
O padrão funciona da seguinte maneira:
* Um objeto A, chamado observador é instanciado e diz que quer observar uma classe B.
* Toda vez que a classe B mudar de estado, ela pode notificar as classes que a observam dizendo: "Ei! Mudei de estado!".

Esse tipo de padrão apoia o baixo acoplamento pois tanto o objeto observador quanto o objeto observado pode ter seu acoplamento desfeito em tempo de execução.

Um objeto observável deve implementar basicamente 3 métodos: `subscribe` que cadastra uma função/método para ser disparado quando o objeto observável muda de estado; `unsubscribe` que desvincula o objeto observador do observado em tempo de execução; e `fire` que executa a função/método cadastrado posteriormente quando o objeto observável muda de estado.

# Exemplo

O exemplo provido no código fonte mostra uma classe `Click` que diz ser observável, portanto ela implementa os métodos `subscribe`, `unsubscribe` e `fire`.

Uma outra classe `run` - que no caso da Linguagem Java Script, pode ser visto como uma classe também - cadastra uma função `clickHandler` para que seja executada toda vez que a classe `Click` mudar de estado.

O exemplo pode ser conferido em `http://your host/observer/`.

