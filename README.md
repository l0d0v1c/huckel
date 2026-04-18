# Hückel

Application web de calcul d'orbitales moleculaires pi par la methode de Hückel simple, avec support des heteroatomes.

**Demo : [l0d0v1c.github.io/huckel](https://l0d0v1c.github.io/huckel)**

![Capture](assets/screenshot.png)

## Fonctionnalites

- **Saisie SMILES** avec parsing via RDKit.js (WASM)
- **Calcul Hückel simple** : diagonalisation de la matrice de Hückel (algorithme de Jacobi)
- **Heteroatomes** : N (pyrrole/pyridine), O (furane/carbonyle), S (thiophene) avec parametres h_X et k_CX
- **Resultats affiches** :
  - Structure moleculaire 2D
  - Diagramme des niveaux d'energie avec remplissage electronique
  - Identification HOMO / LUMO
  - Energie pi totale et energie de delocalisation
  - Densites electroniques pi par atome
  - Ordres de liaison pi
  - Coefficients des orbitales moleculaires
  - Indices de Fukui (sites electrophile, nucleophile, radicalaire)
  - Descripteurs globaux de reactivite (durete, mollesse, potentiel chimique, electrophilicite)
  - Detection d'aromaticite (regle 4n+2 pour les monocycles)

## Utilisation

Un serveur HTTP local est necessaire (le WASM ne se charge pas depuis `file://`) :

```bash
python3 -m http.server 8000
```

Puis ouvrir `http://localhost:8000/index.html`.

## Exemples inclus

Butadiene, benzene, pyridine, pyrrole, furane, thiophene, naphtalene, hexatriene, quinoleine, glutaconaldehyde, nitrobenzene, 1,3,5-trinitrobenzene.

## Dependances

- **RDKit.js 2025.3.4-1.0.0** : inclus dans `lib/` (JS + WASM, ~6,7 Mo). Aucun CDN, aucun build step.
- Navigateur moderne avec support WebAssembly.

## Methode

La matrice de Hückel est construite a partir du graphe moleculaire pi :

- Diagonale : `H_ii = h_X` (parametre d'heteroatome, 0 pour C)
- Hors-diagonale : `H_ij = k_CX` si i et j sont lies, 0 sinon
- Energies : `E_k = alpha + m_k * beta` ou m_k sont les valeurs propres

Les parametres d'heteroatomes suivent Streitwieser (1961) et Yates (1978).

| Atome | Type | h_X | k_CX |
|-------|------|-----|------|
| C | sp2 | 0.0 | 1.0 |
| N | pyrrole | 1.5 | 0.8 |
| N | pyridine | 0.5 | 1.0 |
| O | furane | 2.0 | 0.8 |
| O | carbonyle | 1.0 | 1.0 |
| S | thiophene | 1.0 | 0.7 |

## Indices de reactivite

- **Fukui f-** = |c_HOMO,i|^2 : sensibilite a l'attaque electrophile
- **Fukui f+** = |c_LUMO,i|^2 : sensibilite a l'attaque nucleophile
- **Fukui f0** = (f+ + f-) / 2 : sensibilite a l'attaque radicalaire
- **Durete** eta = (E_HOMO - E_LUMO) / 2
- **Mollesse** S = 1 / (2 eta)
- **Potentiel chimique** mu = (E_HOMO + E_LUMO) / 2
- **Electrophilicite** omega = mu^2 / (2 eta)

## Licence

MIT
