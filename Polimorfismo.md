El polimorfismo permite a las clases derivadas ser tratadas como su clase base. Es decir, diferentes clases pueden ser utilizadas de manera intercambiable a través de una interfaz común.

# Conceptos
## Polimorfismo a través de Herencia
Objetos de diferentes clases derivadas pueden ser tratados como objetos de una clase base.

### Ejemplo
def hacer_sonido_animal(animal):
    print(animal.hacer_sonido())

hacer_sonido_animal(perro)  # Guau
hacer_sonido_animal(gato)   # Miau
## Polimorfismo a través de Interfaces
Definición de métodos que deben ser implementados por cualquier clase que implemente la interfaz.

### Ejemplo
class Animal:
    def hacer_sonido(self):
        raise NotImplementedError("Debe implementar este método")
## Polimorfismo a través de Duck Typing
La idea de que si un objeto "camina como un pato y suena como un pato", entonces es un pato.

### Ejemplo
class Pato:
    def hacer_sonido(self):
        return "Quack"

class Ganso:
    def hacer_sonido(self):
        return "Honk"

def hacer_sonido_ave(ave):
    print(ave.hacer_sonido())

pato = Pato()
ganso = Ganso()

hacer_sonido_ave(pato)  # Quack
hacer_sonido_ave(ganso)  # Honk

## Métodos Especiales (__str__, __repr__, etc.)
Métodos que permiten personalizar el comportamiento de las clases.

### Ejemplo
class Animal:
    def __str__(self):
        return f"Animal llamado {self.nombre}"
## Clases Abstractas
Clases que no pueden ser instanciadas y que a menudo contienen métodos abstractos que deben ser implementados por las subclases.

### Ejemplo
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def hacer_sonido(self):
        pass

class Perro(Animal):
    def hacer_sonido(self):
        return "Guau"
