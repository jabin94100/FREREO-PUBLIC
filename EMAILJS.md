# Formulaire de devis : EmailJS + Brevo

Le site est statique (GitHub Pages) : le formulaire de `index.html` appelle l’API EmailJS,
qui envoie le mail **par le relais SMTP de Brevo**. Aucun secret n’est dans le dépôt :
la clé SMTP Brevo est stockée uniquement dans le compte EmailJS.

```
navigateur ──► api.emailjs.com ──► smtp-relay.brevo.com ──► contact@frer-o.com
```

> Pourquoi pas Brevo directement depuis la page ? La clé API Brevo est secrète (elle donne accès
> à tout le compte, contacts compris) : elle ne peut pas être mise dans un site public.

## 1. Brevo

1. **Senders, Domains & Dedicated IPs > Domains** : authentifier `frer-o.com`
   (enregistrements DNS DKIM / DMARC fournis par Brevo).
2. **Senders** : ajouter `contact@frer-o.com` comme expéditeur.
3. **SMTP & API > onglet SMTP** : noter le **login SMTP** (de la forme `xxxx@smtp-brevo.com`)
   et générer une **clé SMTP** dédiée au site (ex. `site-frero`).

Paramètres SMTP : serveur `smtp-relay.brevo.com`, port `587` (STARTTLS) ou `465` (SSL).

## 2. EmailJS

1. **Email Services > Add New Service > SMTP server**
   - Host `smtp-relay.brevo.com`, port `587` (ou `465` avec SSL)
   - Utilisateur : le login SMTP Brevo — Mot de passe : la clé SMTP
   - Adresse d’envoi : `contact@frer-o.com` (expéditeur validé dans Brevo)
   - Noter le **Service ID**.
2. **Email Templates > Create New Template**
   - **To Email : `contact@frer-o.com` écrit en dur** (jamais une variable, sinon n’importe qui
     pourrait utiliser la clé publique pour écrire à d’autres adresses).
   - From Name : `Site Les Frér'O` — From Email : `contact@frer-o.com`
   - Reply To : `{{reply_to}}`
   - Subject : `Demande de devis - {{besoin}}`
   - Content : coller le HTML de `emailjs-template.html` (éditeur en mode code), ou à défaut ce texte :
     ```
     Nouvelle demande depuis le site Les Frér’O

     Nom : {{nom}}
     E-mail : {{email}}
     Téléphone : {{tel}}
     Commune : {{ville}}
     Prestation : {{besoin}}

     Description :
     {{message}}
     ```
   - Noter le **Template ID**.
3. **Account > General** : noter la **Public Key**.
4. **Account > Security** (selon l’offre) :
   - restreindre les domaines autorisés à `www.frer-o.com` et `frer-o.com` ;
   - activer une limite de débit (ex. 1 envoi / 10 s) ;
   - laisser désactivé l’accès API pour les applications hors navigateur.

## 3. Brancher le site

Dans `index.html`, bloc `QUOTE (EmailJS -> Brevo)`, remplir :

```js
var EMAILJS={publicKey:'...', serviceId:'...', templateId:'...'};
```

Ces trois valeurs sont **publiques par conception** (elles seraient lisibles dans le navigateur de
toute façon) : on peut les committer. La clé SMTP Brevo, elle, ne va jamais dans le dépôt.

## 4. Tester

Ouvrir https://www.frer-o.com, envoyer une demande, vérifier la réception, puis l’activité
dans Brevo (**Transactional > Logs**) et dans EmailJS (**History**).

## Limites à connaître

- Pas de pièces jointes : le client est invité à envoyer ses photos en réponse au mail.
- Protections : champ piège, destinataire fixe, domaines autorisés et limite de débit EmailJS,
  délai d’une minute par appareil. Pas de validation serveur comme l’ancien `envoyer-devis.php`.
  En cas de spam, activer le reCAPTCHA d’EmailJS (nécessite une petite modification du formulaire).
- Quotas gratuits : environ 200 envois / mois chez EmailJS, 300 / jour chez Brevo (à vérifier).
- Mentions de confidentialité : citer EmailJS et Brevo comme prestataires d’envoi.
