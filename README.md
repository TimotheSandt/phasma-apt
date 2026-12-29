# Dépôt apt de PHASMA

Paquets de PHASMA pour **Pop!_OS 26.04** (base Ubuntu 26.04 « resolute »), construits et signés par la CI du projet. Ce dépôt ne contient que les paquets : pas de code source.

- `phasma` : le bureau PHASMA pour COSMIC (fond en couches de profondeur animé en parallax, accueil, lanceur, Screen States, veille, démarrage, mises à jour automatiques) ;
- `phasma-model` : le modèle de profondeur MiDaS v2.1 small (licence MIT).

L'ISO PHASMA configure déjà ce dépôt. Sur un Pop!_OS 26.04 existant :

```bash
sudo curl -fsSLo /usr/share/keyrings/phasma-archive-keyring.asc https://timothesandt.github.io/phasma-apt/phasma-archive-keyring.asc
printf 'Types: deb\nURIs: https://timothesandt.github.io/phasma-apt\nSuites: resolute\nComponents: main\nSigned-By: /usr/share/keyrings/phasma-archive-keyring.asc\n' | sudo tee /etc/apt/sources.list.d/phasma.sources
sudo apt update && sudo apt install phasma
```

Clé de signature : `PHASMA archive (dépôt apt)`, empreinte `5CE437DD88DE1B4DFDBD61081810078FA2DE7C85`. Le paquet `phasma` installe lui-même la source et la clé, et les mises à jour arrivent ensuite par `phasma-update`.

Contenu publié automatiquement : ne pas modifier à la main.
