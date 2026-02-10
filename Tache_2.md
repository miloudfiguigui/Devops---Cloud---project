# Tâche 2 : Validation du routing Nginx

## Tests effectués

### Test 1 : Backend direct
```bash
curl http://localhost:8080/api/poll
```
**Résultat :** RAS

### Test 2 : Via Nginx (routing /api)
```bash
curl http://localhost/api/poll
```
**Résultat :** RAS

### Test 3 : Navigation dans l'application

**Action :** Création d'un sondage depuis l'interface web

**Résultat observé dans Network (F12) :**
```
POST http://localhost/api/polls
Status: 201 Created ✅
```
**Résultat : ** RAS
## Conclusion

Le serveur Nginx route correctement les requêtes `/api/*` vers le backend Quarkus sur le port 8080.

## Configuration validée

Fichier : `front/nginx.conf`
```nginx
location /api {
    proxy_pass http://backend:8080/api;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## Architecture fonctionnelle
```
Client → http://localhost/api/poll
           ↓
       Nginx (port 80)
           ↓
       Backend (port 8080)
           ↓
       MySQL (port 3306)
```

Date de validation : 2026-02-04

Retour vers le README_Projet : https://gitlab2.istic.univ-rennes1.fr/tlc_2026_camilli_fabrice/projet-camilli/-/blob/91de9f1152e4592d1c22a6264ed01fe7c1cb38c7/0.README_Projet.md
