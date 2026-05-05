# LAB 10 – Navigation Drawer et Fragments

## 📱 Description
Application Android développée en Java qui démontre l’utilisation :

- ✅ Navigation Drawer (menu latéral)
- ✅ Fragments
- ✅ ListFragment
- ✅ FragmentTransaction

Chaque élément du menu affiche un fragment différent dans la zone principale.

---

## 🛠 Technologies utilisées

- Java
- Android Studio
- Android SDK (Min SDK 24)
- DrawerLayout
- NavigationView
- Fragment & ListFragment

---

## 📂 Structure du projet

- `MainActivity.java` → Gestion du Navigation Drawer
- `BlankFragment.java` → Fragment 1 (fond rose)
- `BlankFragment2.java` → Fragment 2 (fond bleu)
- `FragmentList.java` → Fragment avec ListFragment
- `activity_main.xml` → Layout principal avec DrawerLayout
- `content_main.xml` → Conteneur des fragments (@+id/contenu)
- `activity_main_drawer.xml` → Menu du Navigation Drawer

---

## 🚀 Fonctionnement

1. Ouvrir le menu latéral
2. Sélectionner un élément :
   - **Fragment 1** → Fond rose
   - **Fragment 2** → Fond bleu
   - **Fragment List** → Liste de 10 éléments
3. Le fragment sélectionné est affiché dans le FrameLayout `@+id/contenu`.

---

## 📸 Aperçu

- Fragment : écran bleu
  <img width="320" height="701" alt="image" src="https://github.com/user-attachments/assets/3fee90fb-3f6d-4937-8b37-ad84dc6054c2" />
---

## 👨‍💻 Auteur

Projet réalisé dans le cadre du module :
**Programmation Mobile – Android**

---

## ✅ Résultat

✔ Navigation fonctionnelle  
✔ Fragments dynamiques  
✔ Drawer se ferme automatiquement après sélection  
✔ Aucune erreur d’exécution  
