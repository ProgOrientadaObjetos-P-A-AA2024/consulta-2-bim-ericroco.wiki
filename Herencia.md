La herencia es un principio fundamental de la programación orientada a objetos (OOP) que permite a una clase (llamada subclase o clase hija) heredar atributos y métodos de otra clase (llamada superclase o clase padre). Esto promueve la reutilización del código y la creación de una jerarquía de clases.
# Conceptos
## Clase Base (Superclase)
La clase de la cual se heredan atributos y métodos.

### Ejemplo
class Animal:
    def __init__(self, nombre):
        self.nombre = nombre
## Clase Derivada (Subclase)
La clase que hereda de otra clase.

### Ejemplo
class Perro(Animal):
    def ladrar(self):
        return "Guau"
## Herencia Simple
Cuando una clase hereda de una sola clase base.

### Ejemplo
class Gato(Animal):
    def maullar(self):
        return "Miau"
## Herencia Múltiple
Python también soporta la herencia múltiple, lo que permite a una clase derivada heredar de múltiples clases base.

### Ejemplo
class Volador:
    def volar(self):
        return "Estoy volando!"
class Pez:
    def nadar(self):
        return "Estoy nadando!"
class Pato(Volador, Pez):
    pass
pato = Pato()
print(pato.volar())  # Estoy volando!
print(pato.nadar())  # Estoy nadando!
## Métodos y Atributos Heredados
Métodos y atributos que son heredados de la clase base.

### Ejemplo
pato = Pato()
print(pato.volar())  # Estoy volando!
print(pato.nadar())  # Estoy nadando!
## Sobreescritura de Métodos
Redefinir un método en la subclase que ya existe en la superclase.

### Ejemplo
class Perro(Animal):
    def hacer_sonido(self):
        return "Guau"
## Uso de super()
Llamar a métodos de la clase base desde la subclase.

### Ejemplo
class Perro(Animal):
    def __init__(self, nombre, raza):
        super().__init__(nombre)
        self.raza = raza
