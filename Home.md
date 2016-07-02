# Exercícios - Programming Patterns

## Factory

Ao utilizar o pattern factory, temos a intenção de "definir uma interface para criar um objeto, mas deixar as subclasses decidirem que classe instanciar. O Factory Method permite adiar a instanciação para subclasses".

No nosso projeto, criamos uma interface fruta - com um método para impressão de informações no console -, uma interface fruitFactory - que irá tratar da instanciação de novas frutas -, além de três classes que representam 3 tipos de frutas distintos. O arquivo factoryExer.java é quem mostra o funcionamento dessas classes.

##Bridge

A ponte (bridge) é utilizada com a intenção de separar a abstração da sua implementação, de modo que as duas possam variar independentemente.

Desta forma, podemos projetar uma ponte para fazer diferentes implementações de um objeto em um ambiente multiplataforma.

##Mediator

O mediador é utilizado quando é preciso definir um objeto que encapsula a forma como um conjunto de objetos interage. O Mediator promove o acoplamento fraco ao evitar que os objetos se refiram uns aos outros explicitamente e permitir variar suas interações independentemente.

Podemos pensar no caso em que precisamos mandar mensagens entre diferentes dispositivos: Windows, IOS, Android... No entanto a forma como cada qual recebe e ler estas mensagens é diferente. Disso, surge a necessidade de um mediador para as comunicações.


