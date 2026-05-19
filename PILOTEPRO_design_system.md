# Pilote Pro — Design System
> Version 1.0 · Comunica 360 · 2026 · Confidentiel

---

## Identité

**Produit** : Suite SaaS de gestion pour TPE/PME · Enseigne & Décoration  
**Logo** : Fichier officiel `Pilote_Pro.png` — icône hélice orange + wordmark bicolore  
**Typographie logotype** : Barlow Condensed Bold — `PILOTE` marine · `PRO` acier

---

## Palette officielle

| Nom | Hex | Usage |
|-----|-----|-------|
| Orange | `#EC5E28` | Action primaire, CTA, alertes, accent |
| Blanc | `#F0F5F0` | Fond clair, surfaces secondaires |
| Ciel | `#A8CDD6` | Neutre doux, icônes Stock, gradient |
| Acier | `#2E6E8E` | Navigation active, liens, info |
| Marine | `#1A2D44` | Topbar, titres, fonds sombres |

### Dégradé charte (rainbow)
```css
linear-gradient(135deg, #EC5E28 0%, #A8CDD6 35%, #2E6E8E 65%, #1A2D44 100%)
```
Utilisé sur : contours cards, glow hover, bordures inputs, logo fond blanc

### Couleurs sémantiques
| État | Fond | Texte |
|------|------|-------|
| Succès / Validé | `#E6F4EC` | `#1A6B3A` |
| Attente | `#FFF3DC` | `#7A5500` |
| Erreur / Refus | `#FDECEA` | `#B83232` |
| Info / Nouveau | `#EAF2FB` | `#2E6E8E` |

### Neutres UI
| Token | Valeur | Usage |
|-------|--------|-------|
| `--bg` | `#F4F5F6` | Fond page |
| `--surface` | `#FFFFFF` | Fond cards |
| `--border` | `#E2E4E8` | Séparateurs |
| `--muted` | `#7A8290` | Labels, texte secondaire |
| `--text` | `#18181A` | Corps texte |

---

## Typographie

### Hiérarchie
| Rôle | Fonte | Poids | Taille |
|------|-------|-------|--------|
| Grand titre / Hero | Barlow Condensed | 700 Bold | 44–48px |
| Titre section | Barlow Condensed | 700 Bold | 22px |
| Sous-titre | Barlow Condensed | 500 Medium | 18px |
| Interface corps | DM Sans | 500 / 400 | 14px |
| Labels caps | DM Sans | 600 | 10px + letter-spacing 0.12em |
| Chiffres / données | DM Mono | 500 | 24–28px |
| Codes / références | DM Mono | 400 | 12px |

### Règle couleur titres
> Tous les grands titres Barlow Condensed Bold sont en **`#18181A` (noir)** — jamais en couleur de charte sauf exception éditoriale.

---

## Composants

### Cards — contour rainbow + glow hover
```css
/* Structure */
.pp-card {
  border-radius: 14px;
  padding: 2px; /* épaisseur du contour */
  background: linear-gradient(135deg, #EC5E28 0%, #A8CDD6 35%, #2E6E8E 65%, #1A2D44 100%);
  transition: box-shadow 0.35s ease, transform 0.25s ease;
}

.pp-card-inner {
  background: #FFFFFF;
  border-radius: 12px;
  padding: 1.25rem;
}

/* Hover glow */
.pp-card:hover {
  transform: translateY(-3px);
  box-shadow:
    0  4px 20px rgba(236, 94,  40, 0.18),
    0  8px 36px rgba( 46,110, 142, 0.16),
    0 16px 52px rgba(168,205, 214, 0.14),
    0 28px 64px rgba( 26, 45,  68, 0.10);
}
```

### Boutons
| Classe | Fond | Texte | Usage |
|--------|------|-------|-------|
| `.btn-marine` | `#1A2D44` | `#fff` | Action principale neutre |
| `.btn-orange` | `#EC5E28` | `#fff` | CTA fort, action critique |
| `.btn-acier` | `#2E6E8E` | `#fff` | Action secondaire |
| `.btn-outline` | transparent | `#18181A` | Contour rainbow, export |
| `.btn-ghost` | `#F4F5F6` | `#7A8290` | Annuler, actions faibles |

```css
.btn {
  height: 38px;
  padding: 0 18px;
  border-radius: 8px;
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
  font-weight: 500;
}

/* Outline rainbow */
.btn-outline::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 8px;
  padding: 1.5px;
  background: var(--pp-grad);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
}
```

### Badges
```css
.badge { padding: 4px 11px; border-radius: 5px; font-size: 10px; font-weight: 600; letter-spacing: 0.07em; text-transform: uppercase; }
```

### Inputs
```css
.field input {
  height: 38px;
  padding: 0 12px;
  border: 1.5px solid #E2E4E8;
  border-radius: 8px;
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
}

/* Focus état */
.field input:focus {
  border-color: #2E6E8E;
  box-shadow: 0 0 0 3px rgba(46,110,142,0.12);
}

/* Input rainbow border */
.field-rainbow input {
  border: 1.5px solid transparent;
  background: linear-gradient(white, white) padding-box,
              var(--pp-grad) border-box;
}
```

---

## Navigation

### Topbar (desktop)
- Fond : `#1A2D44` (marine)
- Hauteur : 54px
- Logo blanc filtré à gauche
- Tabs : couleur `rgba(255,255,255,0.45)` · actif fond `#2E6E8E`
- CTA droit : bouton orange `#EC5E28`

### Mobile (bottom nav)
- Même fond marine
- 5 onglets icône + label
- Actif : couleur orange `#EC5E28`
- Safe-area inset bottom respecté

---

## Modules — codes couleur icônes

| Module | Fond icône | Couleur icône |
|--------|-----------|---------------|
| Devis & Facturation | `#FEF0EB` | `#EC5E28` orange |
| CalcPro | `#EAF2FB` | `#2E6E8E` acier |
| Gestion Chantiers | `#EAF0F5` | `#1A2D44` marine |
| Stock & Matières | `#EBF5F7` | `#A8CDD6` ciel |
| RH & Direction | `#F4F5F6` | `#B0B8C4` grisé |

---

## Espacements (héritage Dispatch)

| Token | Valeur |
|-------|--------|
| Header height | 54px |
| Card padding | 1.25rem |
| Card border-radius | 14px (outer) / 12px (inner) |
| Input height | 38px |
| Button height | 38px |
| Grid gap | 12px |
| Section margin | 3rem |
| Contour rainbow | 2px |

---

## Variables CSS racine

```css
:root {
  --orange:  #EC5E28;
  --ciel:    #A8CDD6;
  --acier:   #2E6E8E;
  --marine:  #1A2D44;
  --blanc:   #F0F5F0;
  --bg:      #F4F5F6;
  --surface: #FFFFFF;
  --border:  #E2E4E8;
  --muted:   #7A8290;
  --text:    #18181A;
  --pp-grad: linear-gradient(135deg, #EC5E28 0%, #A8CDD6 35%, #2E6E8E 65%, #1A2D44 100%);
  --ok-bg:   #E6F4EC; --ok-text:   #1A6B3A;
  --warn-bg: #FFF3DC; --warn-text: #7A5500;
  --err-bg:  #FDECEA; --err-text:  #B83232;
  --info-bg: #EAF2FB; --info-text: #2E6E8E;
}
```

---

## Fichiers de référence

| Fichier | Description |
|---------|-------------|
| `Pilote_Pro.png` | Logo principal fond transparent |
| `Pilote_Pro_Charte_Logo.png` | Déclinaisons logo (fond noir, orange, marine) |
| `Pilote_Pro_.png` | Version fond sombre |
| `PILOTEPRO_charte_v5.html` | Design system interactif complet |
| `PILOTEPRO_design_system.md` | Ce fichier — référence texte |
| `Gabriel-Sans-Font-Family.zip` | Fontes Barlow Condensed (non-commercial) |

---

*Pilote Pro · Design System V1.0 · Comunica 360 · 2026*

---

## Note typographie

**Barlow Condensed** (Google Fonts — libre commercial) remplace Gabriel Sans Trial.  
Import : `https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;500;600;700&display=swap`  
Swap Gabriel Sans → quand licence Fontfabric achetée, remplacer uniquement `@font-face` + `font-family`.
