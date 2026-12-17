# Atay — Parle à un Mauritanien au hasard

Site statique (aucun build), en français et en arabe (bouton de langue, ou lien direct `?lang=ar`). Chat anonyme 1-à-1 via Supabase Realtime (presence + broadcast) : aucune table, aucun message stocké.

## Mise en route
1. Crée un projet sur supabase.com (gratuit). Realtime est activé par défaut.
2. Project Settings → API : copie l'URL et la clé `anon`.
3. Dans `index.html`, `SUPABASE_URL` et `SUPABASE_ANON_KEY` sont déjà remplis (projet Supabase « atay », Paris). La clé anon est publique par conception.
4. Déploie le dossier sur Vercel (`vercel` ou glisser-déposer). Sans clés, le site tourne en mode démo.

## Fonctionnement
- Tout le monde rejoint le canal `atay-lobby` (compteur « en ligne »).
- En recherche, on s'appaire avec une personne en attente dans le même salon + thème.
- La discussion passe par un canal privé `atay-chat-<id1>-<id2>` ; « Suivant », « Signaler » et la fermeture de l'onglet préviennent l'autre.

## À ajouter pour la prod
- Le bouton « Signaler » ne fait que couper la discussion : branche-le sur une table ou un webhook si tu veux modérer.
- Limitation de débit / anti-spam (Edge Function ou Realtime Authorization).
