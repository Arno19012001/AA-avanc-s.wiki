```
# Compétence 1 : Utiliser des décorateurs
# Un décorateur est une fonction qui modifie ou étend le comportement d'une autre fonction.
def decorateur_exemple(fonction):
    def fonction_modifiee(*args, **kwargs):
        print("Avant l'exécution de la fonction")
        resultat = fonction(*args, **kwargs)
        print("Après l'exécution de la fonction")
        return resultat
    return fonction_modifiee

@decorateur_exemple
def dire_bonjour(nom):
    print(f"Bonjour, {nom}!")

# Compétence 2 : Utiliser des générateurs
# Un générateur est une fonction qui produit des valeurs une à une avec le mot-clé 'yield'.
def generer_nombres():
    for i in range(5):
        yield i

# Compétence 5 : Utiliser des expressions régulières
# Les expressions régulières permettent de rechercher des motifs spécifiques dans les chaînes de caractères.
import re

def valider_email(adresse_email):
    motif = r'^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$'
    if re.match(motif, adresse_email):
        return True
    else:
        return False

# Compétence 6 : Utiliser des fonctionnalités avancées et originales de Python
# Exemple : Compréhension de dictionnaire et utilisation de la fonction 'all' pour validation.
def creer_dict_carres(liste_nombres):
    return {n: n**2 for n in liste_nombres if n % 2 == 0}

def valider_nombres_pairs(liste_nombres):
    return all(n % 2 == 0 for n in liste_nombres)

# Exécution du code
if __name__ == "__main__":
    # Utilisation du décorateur
    dire_bonjour("Alice")

    # Utilisation du générateur
    print("\nGénérateur de nombres :")
    for nombre in generer_nombres():
        print(nombre)

    # Validation d'un email avec une expression régulière
    email_test = "test@example.com"
    print(f"\nEmail {email_test} valide ? {valider_email(email_test)}")

    # Création d'un dictionnaire de carrés avec compréhension
    liste_nombres_test = [1, 2, 3, 4, 5]
    dict_carres = creer_dict_carres(liste_nombres_test)
    print(f"\nDictionnaire de carrés : {dict_carres}")

    # Validation des nombres pairs
    print(f"Tous les nombres sont pairs ? {valider_nombres_pairs([2, 4, 6])}")
```