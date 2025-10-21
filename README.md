# Faculdade
#1° 

lista = [1, 2, 3, 4, 5]
print(lista)

#2°

print(lista[0], lista[1], lista[-1])

#3°

lista[0] = 1.5
print(lista[0])

#4°

alterar = int(input("Digite um número para alterar o primeiro elemento da lista: "))
lista.append(alterar)

print(lista)

#5°

lista.remove(2)
print(lista)
