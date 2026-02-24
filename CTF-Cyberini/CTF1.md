# 🕵️ OSINT CTF Write-Up

## Challenge: Recherche d'une personne

------------------------------------------------------------------------

## 🧩 Description: TUTORIEL OSINT

Une personne vous ajoute en tant qu'amie sur un réseau social. Elle se fait appeler Maria Malinowski. Voici la photo
### Image
![L'image de la personne](Write-Up-CTF\CTF-Cyberini\image.jpeg)

Sauriez-vous trouver quel est le vrai nom de cette personne? (il n'est pas nécessaire de donner le prénom)

**Hint:**\
\> "Moteur de recherche d'images."

Flag format: `FLAG{...}`

------------------------------------------------------------------------

## 🔎 Step 1: Initial Analysis

### Google Search

Chercher si la photo existe sur Internet. En utilisant Tineye.com
Je trouve imédiatement l'image sur internet

------------------------------------------------------------------------


## 🌐 Step 2: Basic OSINT Research

En cliquant sur l'image, nous avons son adresse URL
Et dans l'adresse nous avons le nom de la personne.

### Capture de l'URL

![L'image de la personne](Write-Up-CTF\CTF-Cyberini\url.jpeg)


Après analyse on trouve que l'URL est un fichier html et contient le 

------------------------------------------------------------------------

## 🚩 Final Flag

    FLAG{Zaharia}

------------------------------------------------------------------------


## 🧠 Methodology Summary

1.  Analyser l'image 
2.  Vérifier si l'image existe sur internet
3.  Oui ! Analyser les informations trouver de façon stricte
4. Vérifier l'URL de l'image ou inspecté l'image pour des analyse 

------------------------------------------------------------------------


## 🛠️ Tools Used

- Tineye (Outile de recherche d'image)

## 🎓 Lessons Learned

- De petits indices peuvent être cruciaux

------------------------------------------------------------------------

## 📌 Conclusion

Ce défi démontre comment les informations peuvent être cachés

*Author roothack*


