# Hybride

App web perso d'entraînement et de nutrition (programmes Hybride et Recomposition, mode Ramadan, suivi des séances, du poids et des repas).

- Front : un seul fichier `index.html` (HTML, CSS, JS), images dans `ex/` et `img/`.
- Données et comptes : Supabase (table `public.docs`, une ligne par document et par utilisateur, protégée par RLS).
- Hébergement : Vercel (site statique, déploiement à chaque push sur `main`).

La clé Supabase présente dans `index.html` est la clé publiable, faite pour être côté client : la sécurité repose sur la RLS.
