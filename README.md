# 🎹 Clavier Musical Interactif

Une webapp interactive qui transforme votre clavier d'ordinateur en instrument de musique complet avec synthèse audio en temps réel.

## 🚀 Démarrage Rapide

Ouvrez simplement le fichier `keyboard-music-app.html` dans votre navigateur web moderne (Chrome, Firefox, Safari, Edge).

```bash
# Ouvrir dans le navigateur par défaut
open keyboard-music-app.html  # macOS
xdg-open keyboard-music-app.html  # Linux
start keyboard-music-app.html  # Windows
```

Ou double-cliquez sur le fichier depuis votre explorateur de fichiers.

## ✨ Fonctionnalités

### 7 Instruments Disponibles

1. **Piano** - Son classique avec harmoniques
2. **Électronique** - Sons synthétiques avec filtres
3. **Basse** - Tonalités basses profondes
4. **Batterie** - 16 sons de percussion différents
5. **Saxophone** - Son cuivré et expressif
6. **Trompette** - Tonalité brillante et puissante
7. **Guitare** - Son acoustique avec harmoniques

### Contrôles Clavier

#### Navigation
- **Shift + Tab** : Cycler entre les instruments
- **1-5** : Sélectionner l'octave (1 = grave, 5 = aigu)

#### Jouer des Notes
- **Touches A-Z** : Jouer les notes musicales
  - Pression courte : Note brève
  - Maintien de touche : Sustain (note continue)
  - Plusieurs touches simultanées : Accords (polyphonie)

#### Mode Batterie
Quand la batterie est sélectionnée, chaque touche déclenche un son de percussion :
- Q : Kick (grosse caisse)
- W : Snare (caisse claire)
- E : Hi-Hat fermé
- R : Hi-Hat ouvert
- T/Y/U : Toms (aigu, moyen, grave)
- I : Crash
- O : Ride
- P : Clap
- Et plus encore...

### Support Multi-Layout

- **Bouton "Basculer Layout"** : Passer entre QWERTY et AZERTY
- La disposition des notes s'adapte automatiquement

### Effets Audio

#### Reverb (Réverbération)
- Slider 0-100% pour ajuster l'effet de salle
- Crée un effet d'espace et de profondeur

#### Delay (Écho)
- Slider 0-100% pour ajuster l'intensité de l'écho
- Délai de 300ms avec feedback réglable

### Métronome

- **Bouton Métronome** : Activer/désactiver
- **Slider Tempo** : 40-240 BPM
- Indicateur visuel qui clignote sur le temps
- Son distinct sur le temps fort (mesure à 4/4)

### Enregistrement

1. **Record** : Commencer/arrêter l'enregistrement
2. **Play** : Rejouer la séquence enregistrée
3. **Clear** : Effacer l'enregistrement
4. **Indicateur** : Affiche le temps écoulé et le nombre d'événements

## 🎨 Interface

### Panneau d'Information
- Affichage de l'instrument actuel (avec couleur distinctive)
- Octave courante
- Layout clavier (QWERTY/AZERTY)

### Clavier Virtuel
- Représentation visuelle de toutes les touches
- Feedback visuel en temps réel (touches qui s'illuminent)
- Distinction touches blanches/noires (dièses)
- Affichage de la note correspondante sur chaque touche
- Support clic souris et tactile

### Affichage Note Actuelle
- Grande zone centrale affichant la note jouée en temps réel
- Format : "C4", "F#3", etc.
- Pour la batterie : nom de l'instrument (ex: "Snare", "Kick")

## 🔧 Spécifications Techniques

### Technologies Utilisées
- **HTML5** : Structure de la page
- **CSS3** : Design moderne avec gradients et animations
- **JavaScript (Vanilla)** : Logique de l'application
- **Web Audio API** : Synthèse et traitement audio en temps réel

### Architecture Audio

#### Synthèse
- Oscillateurs multiples pour chaque instrument
- Enveloppes ADSR (Attack, Decay, Sustain, Release) personnalisées
- Filtres audio (lowpass, highpass, bandpass) selon l'instrument
- Générateurs de bruit pour les percussions

#### Chaîne de Traitement
```
Oscillateur(s) → Filtre(s) → Gain (ADSR) → Master Gain → Effets → Sortie
                                                     ├→ Reverb → Sortie
                                                     └→ Delay (feedback) → Sortie
```

#### Polyphonie
- Nombre illimité de notes simultanées
- Gestion individuelle de chaque note active
- Libération propre des ressources audio

### Performance
- Latence minimale entre pression de touche et son
- Optimisation des calculs audio
- Nettoyage automatique des nodes audio terminés

## 🎯 Mapping des Notes

Le clavier est organisé pour reproduire une disposition de type piano :

### Première Rangée (QWERTY)
```
Q(C)  W(C#) E(D)  R(D#) T(E)  Y(F)  U(F#) I(G)  O(G#) P(A)
```

### Deuxième Rangée
```
A(A#) S(B)  D(C+1) F(C#+1) G(D+1) H(D#+1) J(E+1) K(F+1) L(F#+1)
```

### Troisième Rangée
```
Z(G+1) X(G#+1) C(A+1) V(A#+1) B(B+1) N(C+2) M(C#+2)
```

Note : `+1` et `+2` indiquent un décalage d'octave par rapport à l'octave sélectionnée.

## 📱 Responsive Design

- Interface adaptée aux ordinateurs de bureau
- Optimisée pour tablettes
- Support tactile pour jouer avec les doigts
- Layout flexible qui s'adapte à la taille de l'écran

## 🎵 Caractéristiques des Instruments

### Piano
- **Type** : Sine + Triangle
- **ADSR** : Attack rapide, decay moyen, sustain faible, release long
- **Caractère** : Clair et brillant

### Électronique
- **Type** : Sawtooth avec filtre lowpass
- **ADSR** : Attack rapide, sustain élevé
- **Caractère** : Moderne et synthétique

### Basse
- **Type** : Sawtooth avec filtre lowpass résonant
- **ADSR** : Attack très rapide, sustain élevé
- **Caractère** : Profond et puissant

### Batterie
- **Type** : Générateurs de bruit + oscillateurs pour tonalités
- **Caractère** : Percussif et varié

### Saxophone
- **Type** : Sawtooth + Square désaccordés avec filtre bandpass
- **ADSR** : Attack moyen, sustain élevé
- **Caractère** : Chaleureux et expressif

### Trompette
- **Type** : Sawtooth avec filtre highpass
- **ADSR** : Attack moyen, sustain très élevé
- **Caractère** : Brillant et cuivré

### Guitare
- **Type** : Triangle + Sine
- **ADSR** : Attack très rapide, decay long, sustain faible
- **Caractère** : Doux et organique

## 🌐 Compatibilité Navigateurs

- ✅ Chrome/Chromium (recommandé)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ⚠️ Navigateurs mobiles (fonctionnel mais expérience limitée)

## 📝 Notes Importantes

1. **Première Interaction** : L'audio nécessite une interaction utilisateur (clic) pour s'initialiser (restriction des navigateurs)
2. **Permissions Audio** : Aucune permission spéciale requise
3. **Mode Hors Ligne** : Fonctionne complètement hors ligne (aucune dépendance externe)
4. **Fichiers Audio** : Aucun fichier audio externe requis, tout est généré dynamiquement

## 🎓 Conseils d'Utilisation

1. **Débutants** : Commencez avec le piano à l'octave 3
2. **Accords** : Essayez de jouer Q+E+G (accord de Do majeur)
3. **Batterie** : Utilisez Q (Kick) et W (Snare) pour créer un rythme de base
4. **Effets** : Ajoutez un peu de reverb (20-40%) pour un son plus riche
5. **Enregistrement** : Enregistrez vos créations et expérimentez !

## 🐛 Résolution de Problèmes

### Pas de son
- Vérifiez que le volume du navigateur n'est pas muet
- Cliquez sur la page pour initialiser l'audio
- Essayez de recharger la page

### Latence
- Fermez les autres applications audio
- Utilisez Chrome pour de meilleures performances
- Réduisez le nombre de notes simultanées

### Touches ne répondent pas
- Assurez-vous que le focus est sur la page web
- Vérifiez le layout clavier (QWERTY vs AZERTY)
- Essayez de cliquer sur la page avant d'utiliser le clavier

## 📄 Licence

Ce projet est fourni tel quel pour un usage éducatif et personnel.

## 🎉 Amusez-vous bien !

N'hésitez pas à expérimenter avec les différents instruments, effets et à créer vos propres mélodies !

---

Créé avec ❤️ en utilisant la Web Audio API
