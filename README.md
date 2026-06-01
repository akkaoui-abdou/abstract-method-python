# Classes Abstraites en Python

## Qu'est-ce qu'une classe abstraite ?

Une **classe abstraite** est une classe qui sert de modèle pour d'autres classes.

Elle permet de définir des méthodes que toutes les classes dérivées devront obligatoirement implémenter.

En Python, les classes abstraites sont fournies par le module `abc` (*Abstract Base Classes*).

---

## Pourquoi utiliser une classe abstraite ?

### 1. Imposer une interface commune

Toutes les sous-classes doivent implémenter certaines méthodes.

### 2. Éviter les objets incomplets

Une classe abstraite ne peut pas être instanciée directement.

### 3. Faciliter le polymorphisme

On peut manipuler plusieurs types d'objets différents via la même interface.

---

## Exemple simple

Imaginons que tous les animaux doivent savoir faire un son.

```python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def crier(self):
        pass


class Chien(Animal):
    def crier(self):
        return "Wouf !"


class Chat(Animal):
    def crier(self):
        return "Miaou !"


chien = Chien()
chat = Chat()

print(chien.crier())
print(chat.crier())
```

### Résultat

```text
Wouf !
Miaou !
```

---

## Impossible d'instancier une classe abstraite

```python
animal = Animal()
```

### Erreur

```text
TypeError: Can't instantiate abstract class Animal
```

---

## Une sous-classe doit implémenter toutes les méthodes abstraites

```python
class Oiseau(Animal):
    pass

oiseau = Oiseau()
```

### Erreur

```text
TypeError: Can't instantiate abstract class Oiseau with abstract method crier
```

---

## Cas d'usage concret : système de paiement

```python
from abc import ABC, abstractmethod

class MoyenPaiement(ABC):

    @abstractmethod
    def payer(self, montant):
        pass


class CarteBancaire(MoyenPaiement):
    def payer(self, montant):
        print(f"Paiement de {montant}€ par carte bancaire")


class PayPal(MoyenPaiement):
    def payer(self, montant):
        print(f"Paiement de {montant}€ via PayPal")
```

Utilisation :

```python
def effectuer_paiement(moyen_paiement, montant):
    moyen_paiement.payer(montant)


effectuer_paiement(CarteBancaire(), 100)
effectuer_paiement(PayPal(), 50)
```

### Résultat

```text
Paiement de 100€ par carte bancaire
Paiement de 50€ via PayPal
```

---

## Résumé

Les classes abstraites permettent de :

- Définir un contrat commun entre plusieurs classes.
- Forcer l'implémentation de certaines méthodes.
- Empêcher l'instanciation d'une classe incomplète.
- Améliorer la maintenabilité et la cohérence du code.

Elles sont particulièrement utiles dans les projets orientés objet de taille moyenne ou grande.
