# Descrição

O Padrão Adapter, também conhecido como Wrapper, como o próprio nome diz, realiza a tradução (Adaptação) de uma interface em outra. Um padrão como este permite que vários componentes em um sistema (módulos do sistema, frameworks de terceiros, etc...) trabalhem juntos, mesmo tendo maneiras diferentes de trabalhar.

Outro caso onde um Adapter pode ser aplicado é durante a refatoração de um sistema, onde as partes de um programa são modificadas e ainda sim precisam continuar se comunicando adequadamente com os outros componentes do sistema.

Quando se modifica um componente, deve-se levar em consideração que outros componentes se comunicam com ele, portanto, qualquer modificação neste componente pode afetar na maneira com que os outros componentes se comunicam com ele. Para resolver este problema, um adaptador pode ser criado a fim de intermediar a comunicação entre estes componentes, i.e, traduzir uma requisição feita por um componente que usa o outro componente modificado (De um modo não mais suportado pelo componente modificado), em uma requisição aceita pelo componente então modificado.

# Exemplo

Um cenário é mostrado no nosso código, onde temos uma classe `Shipping` que implementa um método `request(zipStart, zipEnd, weight)` que é responsável por calcular o preço de um frete de um produto com peso `weight`, de uma cidade de código zip referido em `zipStart` para uma cidade de código zip referido em `zipEnd`.
Porém, após uma reunião com o cliente, foi decidido que o frete pode ser calculado obtendo a cidade de origem e destino automaticamente pelos dados salvos no login do usuário, ou não; também ficou decidido que o método `request` precisará mais receber os parâmetros `zipStart` , `zipEnd` e `weight`. Isso será definido chamando-se os métodos `setStart(start)`, `setDestination(destination)` e `calculate(weight)`.

Qualquer outro componente que utilize a classe `Shipping` irá chamar o método `request` passando os dados `zipStart` , `zipEnd` e `weight` para a função. Porém após essa modificação, isso não irá mais funcionar.

Para resolver isso, um adaptador `ShippingAdapter(credentials)` foi criado para realizar esta tradução do método antigo de requisição para o método novo.
Esta classe também implementa o método `request(zipStart, zipEnd, weight)` que receberá estes dados e irá preencher os dados `zipStart`, `zipEnd` e `weight` segundo o novo procedimento e realizar o cálculo.

Assim, os componentes que utilizam a classe `Shipping` não precisam ser modificados para acompanhar as mudanças feitas no sistema.

# Vantagens e Desvantagens

Pelo fato de o adaptador evitar modificações nos sistemas ao qual o componente modificado está acoplado, este padrão apoia a manutenibilidade do sistema, ou seja, o sistema pode passar por certas alterações sem prejudicar os outros componentes, facilitando a manutenção, etc...
Porém nem sempre se consegue utilizar um padrão como este. Em alguns casos, as modificações são grandes demais para que um adaptador seja o suficiente para solucionar o caso. Ainda sim, ele consegue reduzir bem o trabalho durante as modificações em um sistema.

O exemplo pode ser conferido em `http://your host/adapter/`.