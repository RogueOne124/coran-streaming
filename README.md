# 🕌 Coran Streaming
<p align="center">
  <a href="https://github.com/RogueOne124/coran-streaming/releases/latest" style="display: inline-block; padding: 10px 20px; background-color: #2ea44f; color: white; font-weight: bold; border-radius: 6px; text-decoration: none; font-family: sans-serif;">
    ⬇️ Télécharger l'APK (v0.4.8)
  </a>
</p>
<p align="center">
  <a href="https://fanciful-tulumba-a92aba.netlify.app" style="display: inline-block; padding: 10px 20px; background-color: #0366d6; color: white; font-weight: bold; border-radius: 6px; text-decoration: none; font-family: sans-serif;">
    🌐 Essayer la version Web (PWA)
  </a>
</p>
**Écoute du Coran, rien d'autre — et, autour, les voix qui l'expliquent.**

[![Flutter](https://img.shields.io/badge/Flutter-3.47.7-blue.svg?logo=flutter)](https://flutter.dev)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Web%20%7C%20iOS-lightgrey.svg)]()
[![License](https://img.shields.io/badge/License-GPL%20v3-orange.svg)]()

🇫🇷 **Français** | 🇬🇧 [English](README.en.md)

## 📱 À propos

**Coran Streaming** est une application mobile et web développée en Flutter, dédiée exclusivement à l'écoute du Coran : sourates récitées, podcasts islamiques et radios coraniques en direct. 

Pensez-y comme à un **Spotify dédié au Coran** : aucune musique, aucune publicité, aucun compte, aucun paywall. Juste la parole divine et les voix qui l'expliquent.

> ⚠️ *L'application ne réhéberge ni ne modifie aucun contenu. L'audio est streamé depuis mp3quran.net, et les podcasts appartiennent à leurs auteurs respectifs.*

## ✨ Fonctionnalités

- **Catalogue intégré** : 114 sourates, 37 récitateurs, 41 collections (riwaya + style), soit 4 674 pistes potentielles.
- **Voix algériennes** : Yassine Al-Jazairi (Warsh, 114 sourates), Rachid Belalia (Warsh, 114), Zakaria Hamama (Hafs, 7) et Abdelaziz Saheim (Warsh, 16).
- **Mode Khatma** : lecture complète du Coran avec progression reprise à la seconde près.
- **Lecteur complet** : file de lecture, aléatoire, répétition (file / sourate), minuteur de sommeil, vitesse de 0,75× à 2×, favoris et téléchargements.
- **Lecture en arrière-plan** : notification système, commandes du casque, pochette et couleur extraites de l'illustration sur Android.
- **Podcasts** : 180 émissions vérifiées (français, arabe, anglais), lues à la demande depuis le flux RSS de chaque éditeur.
- **Radios** : sélection algérienne épinglée (Radio Coran — Radio Algérienne, Jow Islam — Alger) complétée par l'annuaire Radio Browser.
- **Recherche tolérante** : accents, diacritiques arabes et chiffres arabo-indiens normalisés ; filtres par type de contenu.
- **Bibliothèque** : favoris, téléchargements, playlists personnelles et suivi des récitateurs.
- **Hors ligne** : catalogue embarqué, aucune requête de métadonnées au démarrage ; l'application web fonctionne également sans réseau après le premier chargement.

## 🎨 Design
Interface « Arabesque nocturne » : fond émeraude profond, or, ivoire, typographie Marcellus pour les titres latins et Amiri pour les noms arabes. Les pochettes sont générées par code (dégradé, étoile à huit branches, numéro de sourate en chiffres arabo-indiens), sans dépendance image ni appel réseau.

## 🛠️ Technique & Plateformes
- **Android** : `minSdk 24`, `targetSdk 36`.
- **Web** : PWA installable, service worker et ouverture hors ligne vérifiée.
- **iOS** : projet natif prêt pour Xcode ; installation simplifiée via la PWA.
- **Stack** : Flutter 3.47.7 / Dart 3.13.5. `just_audio`, `audio_service`, `shared_preferences`, `path_provider`. Catalogue et podcasts générés par des scripts Python reproductibles (`tool/`).
- **Qualité** : 76 tests, `flutter analyze` sans avertissement.

## 🗺️ Feuille de route (Roadmap)
- [ ] Écoute verset par verset avec traduction et tafsir
- [ ] Mode Hifz (répétition d'un verset ou d'un intervalle)
- [ ] Horaires de prière et qibla
- [ ] Widgets d'écran d'accueil
- [ ] Android Auto et CarPlay
- [ ] File de téléchargement par collection

## ☕ Soutenir le projet
Coran Streaming est **100% gratuit, sans publicité et sans paywall**. Si vous aimez l'application et souhaitez soutenir son développement (et le paiement des serveurs), vous pouvez faire un don :
- 🎁 [Faire un don via GitHub Sponsors](https://github.com/sponsors/RogueOne124)
- ☕ [Offrez-moi un café sur Ko-fi](https://ko-fi.com/rogueone124)

---
*Développé avec ❤️ par [RogueOne124](https://github.com/RogueOne124)*
