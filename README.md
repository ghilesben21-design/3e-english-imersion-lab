# 3E English Immersion Lab

Prototype PWA fonctionnel, prêt à être testé localement.

## Démarrage PC
1. Décompressez l'archive.
2. Ouvrez un terminal dans le dossier.
3. Lancez `python -m http.server 8080`.
4. Ouvrez `http://localhost:8080` dans Microsoft Edge.
5. Dans Edge, utilisez **Applications > Installer ce site en tant qu’application** si proposé.

## Fonctions
- Flashcards EN/FR et rappel actif
- Audio via la synthèse vocale du navigateur
- Bibliothèque avec recherche
- Progression sauvegardée localement
- Emma: simulations Migration, Pricing, Discovery, Product, Internal prep
- Saisie vocale quand le navigateur expose Web Speech Recognition
- PWA/offline après première mise en cache

## Données
Le pack contient un corpus de démarrage de business English, sans données client confidentielles. Il n’invente pas 6 000 expressions 3E. La bibliothèque est extensible via `data.json` lorsque la Master Library validée sera prête.

## Important
La partie Emma est un prototype local à règles simples. Pour une Emma pleinement conversationnelle (LLM), il faudra connecter un backend/agent approuvé par l’IT 3E. Ne placez pas de transcriptions ou données clients internes dans une version personnelle/non approuvée.
